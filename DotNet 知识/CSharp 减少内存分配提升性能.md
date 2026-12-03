---
Id: 7f3c9d1a5b2e4c8fa1d6e0b7c9345def
Description: 从GC三代的代价出发，用JSON序列化、字符串、LINQ和缓冲池的具体代码，说明减少分配如何消除周期性延迟毛刺并提升吞吐。
Slug: csharp-reduce-allocation-boost-performance
TagRefs:
  - "[[Tags/后端|后端]]"
SubTags:
  - "[[SubTags/CSharp|CSharp]]"
Published: false
Recommend: false
MeechoPolished: false
---

接口的P99延迟每隔一两秒就冒一个尖，CPU却只有25%，线程池、连接池都正常。抓了一整天的锁和SQL，最后定位到`Gen 2 GC Count`每分钟十几次，每次停顿三十多毫秒。

这类问题很难从代码里"看出来"，因为分配是免费的语法——`new`、字符串拼接、`Select`、装箱，写起来都不费劲。但每一次分配都是一笔要还的账，还款时间由GC决定，而不是你。

这篇从GC的账算起，然后给出四个场景的具体改法：JSON序列化、字符串与日志、LINQ与闭包、缓冲池。所有改动都能用`alloc-rate`和P99验证。

## 一、先算清GC的账

GC分三代，代价差了两个数量级：

| 代 | 装什么 | 触发时机 | 代价 |
| --- | --- | --- | --- |
| Gen0 | 新分配的小对象，预算自适应（几百KB到几MB） | 预算填满，在分配线程上原地执行 | 微秒到毫秒 |
| Gen1 | 活过Gen0的对象 | 通常与Gen0合并 | 毫秒级 |
| Gen2 | 活过两轮的老对象 | 晋升填满、LOH超预算、内存压力 | 几十到几百毫秒 |
| LOH | 大于等于85,000字节的对象 | 有自己的预算，超出会触发Gen2 | 大对象搬运与压缩，最贵 |

由此得到一条因果链：

```text
分配速率高 → Gen0频繁 → 每次都有对象晋升 → Gen1/Gen2更快填满 → Gen2停顿 → 周期性毛刺
```

**"周期性"这个形状本身就是GC的签名。**如果延迟是逐渐变差，去查连接池和数据库；如果是一波一波的尖峰，先怀疑GC。

一个细节值得记住：Gen0回收是在**分配线程上原地执行**的。也就是说，分配最猛的那条线程会被自己的分配卡住，这在高并发下会放大抖动。

对象大于等于85,000字节就进LOH。一条20万个字符的字符串、一个200KB的`byte[]`、一次`ToList()`出来的大数组，都是LOH的常客。LOH默认不压缩，分配次数一多，碎片和Gen2就跟着来。

## 二、该盯哪些指标

`Gen0 GC 次数`不是指标。Gen0预算是自适应的：分配越快，运行时会把预算调大，次数并不会线性上涨。盯着它只会得到"看起来还好"的错觉。

真正该看四个数：

| 指标 | 含义 | 参考线 |
| --- | --- | --- |
| `alloc-rate` | 分配速率（字节/秒） | 根因指标，结合业务量看 |
| `time-in-gc` | GC占CPU时间比 | 低于10%健康，20%~30%要查 |
| `gen-2-gc-count` | 完整回收次数 | 每分钟几十次就要警觉 |
| 单次暂停时长 | GCStart到GCEnd | Gen2几百毫秒就是事故 |

用`dotnet-counters`可以直接看：

```bash
dotnet-counters monitor -p <pid> --counters System.Runtime
```

需要把毛刺和GC对齐时，抓一份trace看`GCStart`/`GCEnd`事件：

```bash
dotnet-trace collect -p <pid> --profile gc-verbose
```

**验证方法**：把P99毛刺的时间戳和GC暂停的时间戳摆在一起。对得上就是GC，对不上就回去找锁、连接池和慢SQL。证据要对时间轴，不要凭感觉。

写代码时还有个更轻的办法，能直接在单元测试里卡住分配预算：

```csharp
var before = GC.GetAllocatedBytesForCurrentThread();
Handle(request);
var after = GC.GetAllocatedBytesForCurrentThread();

Assert.True(after - before < 4096, $"单次请求分配了 {after - before} 字节");
```

这行断言一旦进了CI，后来的人想偷偷加个`ToList()`都会被抓出来。

## 三、分配都藏在哪

优化之前先知道敌人在哪。高频出现的有这么几类：

| 来源 | 典型写法 | 每次分配的对象 |
| --- | --- | --- |
| 序列化中间对象 | `JsonSerializer.Serialize(obj)`后再`GetBytes` | 字符串 + 字节数组 |
| 字符串拼接 | `sql + " where id=" + id`、循环里`+=` | 每步一个字符串 |
| 装箱 | `string.Format`、`Dictionary<int, object>`、`params object[]` | 值类型的包装对象 |
| 闭包 | 捕获局部变量的lambda | 一个闭包类 |
| LINQ | `Where().Select().ToList()` | 迭代器 + 结果集合 |
| 日志 | `_logger.LogDebug($"...")` | 参数未开启也先拼串 |
| 集合扩容 | `new List<T>()`不带容量 | 倍增过程中的旧数组 |

## 四、实战一：JSON序列化

最典型的浪费是"先序列化成字符串，再转成字节数组"。

```csharp
// ❌ 一次序列化，三次大分配
app.MapGet("/api/skus", async (SkuService svc) =>
{
    var list = await svc.GetAsync(2000);
    var json = JsonSerializer.Serialize(list);      // ① string，LOH
    var bytes = Encoding.UTF8.GetBytes(json);       // ② byte[]，再编码一遍
    return Results.Bytes(bytes, "application/json");
});
```

`Serialize`返回的`string`在.NET里是UTF-16，一个字符两字节。2000条SKU大约20万字符，等于400KB，直接进LOH；紧接着`GetBytes`又复制一份20万字节。为了返回一份JSON，堆上多扛了600KB。

第一步，换成直接产出UTF-8字节：

```csharp
var bytes = JsonSerializer.SerializeToUtf8Bytes(list);   // 只剩 ③
return Results.Bytes(bytes, "application/json");
```

第二步，跳过中间字节数组，直接写响应体：

```csharp
app.MapGet("/api/skus", async (HttpContext ctx, SkuService svc) =>
{
    var list = await svc.GetAsync(2000);
    ctx.Response.ContentType = "application/json; charset=utf-8";
    await JsonSerializer.SerializeAsync(ctx.Response.Body, list);
});
```

第三步，用源生成去掉反射开销。反射本身不是分配大户，但它会缓存类型元数据、创建委托，启动期和首次调用期都有额外成本：

```csharp
[JsonSourceGenerationOptions(PropertyNamingPolicy = JsonKnownNamingPolicy.CamelCase)]
[JsonSerializable(typeof(List<SkuDto>))]
internal partial class SkuJsonContext : JsonSerializerContext
{
}
```

```csharp
var bytes = JsonSerializer.SerializeToUtf8Bytes(list, SkuJsonContext.Default.ListSkuDto);
await JsonSerializer.SerializeAsync(ctx.Response.Body, list, SkuJsonContext.Default.ListSkuDto);
```

第四步，需要自己控制缓冲时，用`Utf8JsonWriter`直接往`IBufferWriter`写，完全不给序列化器留中间缓冲：

```csharp
using var writer = new Utf8JsonWriter(ctx.Response.BodyWriter);
JsonSerializer.Serialize(writer, list, SkuJsonContext.Default.ListSkuDto);
await writer.FlushAsync(ctx.RequestAborted);
```

用`BenchmarkDotNet`的`MemoryDiagnoser`对比三种写法（2000条SKU，数字是示意，随数据形状变化）：

```csharp
[MemoryDiagnoser]
public class JsonSerializeBench
{
    private List<SkuDto> _data = default!;

    [GlobalSetup]
    public void Setup() => _data = Enumerable.Range(0, 2000)
        .Select(i => new SkuDto(i, $"SKU-{i}", 9.9m, i % 10))
        .ToList();

    [Benchmark(Baseline = true)]
    public byte[] StringThenBytes()
    {
        var json = JsonSerializer.Serialize(_data);
        return Encoding.UTF8.GetBytes(json);
    }

    [Benchmark]
    public byte[] Utf8Direct() => JsonSerializer.SerializeToUtf8Bytes(_data);

    [Benchmark]
    public byte[] SourceGen() =>
        JsonSerializer.SerializeToUtf8Bytes(_data, SkuJsonContext.Default.ListSkuDto);
}
```

| 方法 | 平均耗时 | 分配量 | 峰值代 |
| --- | --- | --- | --- |
| StringThenBytes | 620 µs | 1.2 MB | LOH |
| Utf8Direct | 410 µs | 620 KB | Gen0 |
| SourceGen | 330 µs | 380 KB | Gen0 |

耗时只降了一半，但**峰值代从LOH降到Gen0**——这才是消除毛刺的关键。序列化本身还是要产出字节，分配不可能归零，能做的是别把大对象塞进LOH。

## 五、实战二：字符串与日志

字符串是不可变的，每一次"修改"都是一个新对象。

```csharp
// ❌ 循环里拼接，n次分配，n次拷贝
var result = "";
foreach (var item in items)
    result += item.Name + ",";
```

```csharp
// ✅ 预分配容量，一次扩容都不发生
var sb = new StringBuilder(capacity: items.Count * 16);
foreach (var item in items)
{
    sb.Append(item.Name).Append(',');
}
var result = sb.ToString();
```

拼接次数不确定时，宁可估大一点：`StringBuilder`扩容意味着分配新数组并复制旧内容，容量给足就没有这笔开销。

日志是另一个隐蔽的分配源。下面这行的字符串在**日志级别没开启时也会被拼出来**：

```csharp
_logger.LogDebug($"query={sql}, elapsed={sw.ElapsedMilliseconds}ms");
```

正确写法是让框架先判断级别，参数只在需要时格式化。`LoggerMessage`源生成器还能顺带避免装箱：

```csharp
public partial class SkuRepository
{
    [LoggerMessage(EventId = 1001, Level = LogLevel.Debug, Message = "query={Sql}, elapsed={ElapsedMs}ms")]
    private static partial void LogQuery(ILogger logger, string sql, long elapsedMs);
}
```

如果确实要落字符串，优先用`string.Join`或`string.Create`，别手写循环拼接。

## 六、实战三：LINQ与闭包

LINQ可读性好，但每条链都会产生迭代器对象和结果集合。在请求级热路径上前提是有多少对象就有多少次分配。

```csharp
// ❌ 迭代器 + 闭包（捕获了 maxPrice）+ 结果列表
var hits = items
    .Where(x => x.Stock > 0 && x.Price < maxPrice)
    .Select(x => x.Id)
    .ToList();
```

```csharp
// ✅ 一次预分配，零中间对象
var hits = new List<int>(items.Count);
foreach (var x in items)
{
    if (x.Stock > 0 && x.Price < maxPrice)
        hits.Add(x.Id);
}
```

有个容易搞错的细节：**非捕获**的lambda会被编译器缓存成静态单例，每次调用并不分配；只有捕获了外部变量的lambda才需要新建闭包对象。所以`items.Where(x => x.Stock > 0)`这种写法本身不贵，贵的是`x.Price < maxPrice`这种捕获。要判断到底谁在分配，看`alloc-rate`比看代码靠谱。

另外，`ToList()`和`ToArray()`会再复制一份。如果下游只是遍历，`IEnumerable<T>`就够了。

## 七、实战四：缓冲池

临时缓冲区该借不该建：

```csharp
var buffer = ArrayPool<byte>.Shared.Rent(64 * 1024);
try
{
    var written = 0;
    // 写入 buffer，累加 written
    await stream.WriteAsync(buffer.AsMemory(0, written));
}
finally
{
    ArrayPool<byte>.Shared.Return(buffer);   // 敏感数据用 clearArray: true
}
```

三个必须记住的点：

1. `Rent`返回的数组长度**大于等于**请求值，只能使用`[0, written)`这一段。
2. `Return`默认不清零。缓存的是用户数据就要传`clearArray: true`，否则下一个借到的人能读到你的旧内存。
3. **必须放`finally`**。漏还一次，池里就少一块，这问题在高并发下会慢慢变成内存泄漏。

`IBufferWriter<byte>`和`RecyclableMemoryStream`是同类工具，后者适合需要多次`Seek`和`GetBuffer`的场景。

对象池要谨慎。池化对象活得更久，容易晋升到Gen2，反而增加完整回收的成本；复用前还必须把每个字段重置干净，否则就是脏数据bug。**池化不是免费的，它用正确性风险换分配量。**

## 八、怎么证明优化有效

三层验证，缺一层都不算数：

1. **微基准**：`BenchmarkDotNet`的`MemoryDiagnoser`看单次调用的分配量和耗时。
2. **断言**：`GC.GetAllocatedBytesForCurrentThread()`卡住单次请求的分配预算，进CI防止回退。
3. **端到端**：压测下看`alloc-rate`是否下降、`gen-2-gc-count`是否归零、**P99是否平稳**。

前两层证明"我改对了"，第三层证明"业务真的变好了"。很多优化在微基准上漂亮，到端到端毫无变化——因为那段代码根本不在热路径上。

## 九、边界：什么时候别优化

- **先测再改**。没有`alloc-rate`和P99做依据的"优化"是猜测，而且会引入bug。
- **可读性是有价值的**。一个`Select`换来的清晰，往往比省下的几百字节值钱。
- **只在热路径动手**。每秒几次的管理接口，写得再"贵"也无所谓。
- **注意85,000字节这条线**。避免一次性构造大字符串或大数组，比事后调GC参数有效得多。
- **Server GC不是万能药**。`<ServerGarbageCollection>true</ServerGarbageCollection>`能提升吞吐，代价是更大的内存占用和更长的单次停顿，适合吞吐优先的后端服务，不适合配置低的容器。
- **改完必须回归**。分配量下降不等于延迟下降，指标说话。

## 小结

1. 判断GC压力看`alloc-rate`、`time-in-gc`、`gen-2-gc-count`和暂停时长，不看Gen0次数。
2. 周期性P99毛刺先怀疑GC，用时间戳对齐验证。
3. 序列化避免"对象→字符串→字节数组"，直接写UTF-8和响应体，大对象远离LOH。
4. 字符串与日志用源生成，别在循环里拼接。
5. 热路径的手写循环能省掉迭代器和闭包，但先确认谁在分配。
6. 缓冲区借`ArrayPool`，还的时候别忘清零和`finally`。
7. 优化必须有微基准、CI断言和端到端三层证据。

参考：[Microsoft：垃圾回收的基础知识](https://learn.microsoft.com/zh-cn/dotnet/standard/garbage-collection/fundamentals)、[Microsoft：大对象堆](https://learn.microsoft.com/zh-cn/dotnet/standard/garbage-collection/large-object-heap)、[Microsoft：JSON 源生成](https://learn.microsoft.com/zh-cn/dotnet/standard/serialization/system-text-json/source-generation)
