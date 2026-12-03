---
Id: d4b9d41090e74d1b9dfd718fd3ebab3b
Description: 用订单写入和误删的例子，讲清PostgreSQL同步复制、WAL归档与pgBackRest时间点恢复，并比较PostgreSQL和Oracle两台、三台部署与RPO=0的关系。
Slug: postgresql-ha-pgbackrest-point-in-time-recovery
TagRefs:
  - "[[Tags/数据库|数据库]]"
SubTags:
  - "[[SubTags/PostgreSQL|PostgreSQL]]"
  - "[[SubTags/High Availability|High Availability]]"
  - "[[SubTags/Oracle Database|Oracle Database]]"
Published: true
Recommend: false
MeechoPolished: true
---

高可用管的是故障后服务还能不能接上，备份恢复管的是数据没了还能不能找回来。

PostgreSQL的流复制（WAL）负责前者，pgBackRest负责后者。两条流程都准备好，节点故障和误操作才都有退路。

## WAL复制

PostgreSQL先把每次修改写进WAL，再发给备库。备库收到后重放，数据就一步步跟主库对齐。

```text
主库产生WAL
    ↓
WAL Sender发送日志
    ↓ 网络传输
备用库的WAL Receiver接收并保存
    ↓
备用库重放日志，更新自己的数据
```

连接是备库主动发起的。账号、地址和权限配好之后，传日志就是PostgreSQL进程自己的事。

一台主库可以同时连多台备库，也可以让B1转发给B2、B3，后者叫级联复制。级联的下游是异步的，B1收到日志，不代表B2、B3也收到了。[PostgreSQL备库与复制](https://www.postgresql.org/docs/current/warm-standby.html)

## RPO为零的条件

用户下单，数据库返回成功，下一秒主库挂了。RPO=0的意思是，接管之后这笔订单还得在。

RPO管的是丢不丢数据，不管服务停了多久。停了多久是RTO的事。

| 复制方式 | 提交成功前的等待 |
| --- | --- |
| 异步复制 | 无需等待备库持久保存对应日志 |
| 同步复制并等待备库落盘 | 等待指定备库将对应WAL保存到持久存储 |

想让已确认的事务在故障后不丢，就得让提交等备库确认，并且接管的那台备库手里要有完整日志。

如果要求每次提交都有两份持久副本，同步备库一失联，主库就只能等。选择降级、只写主库，新的提交就不再满足这个要求了。[PostgreSQL同步复制](https://www.postgresql.org/docs/current/warm-standby.html#SYNCHRONOUS-REPLICATION)

## 两台与三台

一主一备，只要主库挂了备库还在，已确认的事务就能保住。三台不是RPO=0的硬门槛。

两台够不够，得看故障之后还剩什么：

- 备库失效，主库失去同步写入的第二份副本。
- 主库失效，备库接管后只剩一个数据节点。若仍要求两份持久副本，就要先补回另一台。

一主两备就多了一层余量。复制跟得上、切换规则也清楚时，坏掉一台，剩下两台还能继续同步写入。Patroni建议至少三个数据节点，看中的就是故障之后还能不能写。[Patroni复制模式](https://patroni.readthedocs.io/en/latest/replication_modes.html)

但节点多不等于配置对了。三台全走异步复制，最新的事务照样可能丢；主库和最新的同步备库一起坏掉，也不能随手把落后的第三台提上来。

## Oracle的保护模式

Oracle Data Guard也能一主一备，同步传redo，等备库落盘之后再算提交成功。

唯一备库失联后，主库还能不能继续跑，取决于保护模式：

| 模式 | 无法取得同步备库确认时 |
| --- | --- |
| 最大可用性 | 主库可以继续运行，期间新事务可能缺少同步副本 |
| 最大保护 | 主库停止运行，避免继续提交缺少备库保护的事务 |

为了不让一个备库失联就把主库拖停，Oracle在最大保护模式下也建议至少两个备库，也就是一主两备。[Oracle Data Guard保护模式](https://docs.oracle.com/en/database/oracle/oracle-database/19/sbydb/oracle-data-guard-protection-modes.html)

自动故障转移FSFO还要一个Observer进程。它只参与判断故障，不存业务数据，官方建议放在主备之外的机器上。[Oracle Observer](https://docs.oracle.com/en/database/oracle/oracle-database/19/dgbkr/using-data-guard-broker-to-manage-switchovers-failovers.html)

## WAL归档

流复制让备库跟上现在，归档负责留住过去。

```text
PostgreSQL主库
    ├── 流复制 → 备用库
    └── WAL归档 → pgBackRest仓库

定期数据库备份 ──→ pgBackRest仓库
```

pg_wal里的旧日志会被回收，不能当长期备份用。归档会把写完的WAL段送进仓库，留着以后恢复。

时间点恢复需要两样东西：一份基础备份，和从这份备份推到目标时刻的连续WAL。比如还原上午的备份，再重放到下午两点。[PostgreSQL连续归档与恢复](https://www.postgresql.org/docs/current/continuous-archiving.html)

归档进度和备库进度不是一回事。备库已经收到这笔订单的日志，仓库那边可能还没归档到包含它的完整段。

## pgBackRest配置

pgBackRest支持完整、差异和增量备份，也负责归档WAL、取回恢复需要的日志。仓库可以放在它支持的S3对象存储里。

stanza是一套数据库备份配置的名字。下面用app举例，假设程序、数据目录、仓库和权限都已经准备好。[pgBackRest使用指南](https://pgbackrest.org/user-guide.html)

PostgreSQL归档配置示例：

```ini
wal_level = replica
archive_mode = on
archive_command = 'pgbackrest --stanza=app archive-push %p'
```

有完整的WAL段要归档时，PostgreSQL会调用archive_command，让pgBackRest把它送进仓库。

检查、备份和查看信息的命令如下：

```bash
# 检查配置和归档等条件
pgbackrest --stanza=app check

# 创建完整备份
pgbackrest --stanza=app --type=full backup

# 查看备份信息
pgbackrest --stanza=app info
```

这些命令只管备份和检查。主库挂了之后怎么判断、怎么隔离旧主、怎么选新主，是另一套高可用流程的事。[pgBackRest命令](https://pgbackrest.org/command.html)、[PostgreSQL故障转移](https://www.postgresql.org/docs/current/warm-standby-failover.html)

## 误删后的恢复

假设下午2点有人误删了订单，1点55分的数据还是好的。恢复不要直接盖生产，先还原到独立环境，方便检查，也方便把数据挑出来。

1. 明确目标时间及其时区。
2. 选定适用备份，检查恢复所需的WAL是否完整。
3. 用pgBackRest还原到独立数据目录，指定时间恢复目标。
4. 启动恢复实例，重放日志至目标位置。
5. 检查订单，决定补回误删数据，还是安排整体切换。

时间恢复要用--type=time和--target这类参数。目标可以写成2026-09-12 13:55:00+08，还要说清楚到达之后是暂停，还是直接转成可写。[pgBackRest时间点恢复](https://pgbackrest.org/user-guide.html#pitr)

恢复出来的数据停在目标时刻。1点55分之后正常新增的订单同样不在里面，所以核对之前，别直接盖回生产。

## 恢复验证

备库接管之后，归档和备份不能停，新写进来的数据也得有恢复来源。

演练要分开看两件事：切换花了多久，历史数据能不能恢复出来。备份任务显示成功，不能代替一次实际恢复，我觉得这一步最容易被省略。

跨区域恢复还要多确认一步：生产区域整个没了，备用区域还能不能拿到备份、WAL和解密凭据。业务侧怎么配合，见[[AWS 异地灾备与业务恢复指南]]。
