# 4. CAP 理论

既然已经走到：

```text
单机程序
↓
Redis
↓
MySQL
↓
缓存一致性
```

下一步最应该学习的不是 Kafka，也不是微服务。

而是：

```text
CAP理论
```

因为后面的：

```text
Redis Cluster
Kafka
Raft
Etcd
ZooKeeper
分布式事务
微服务
```

全部建立在 CAP 之上。

如果不理解 CAP，会发现：

```text
为什么Redis Cluster这样设计？
为什么Kafka会丢消息？
为什么分布式事务这么难？
```

永远是碎片知识。

## 前置：为什么网络不可靠

CAP 理论建立在一个简单事实上：

```text
网络一定会断
```

这不是「可能断」，是「一定会断」。原因包括：

- 交换机故障
- 光缆被挖断
- 机房断电
- 网络拥塞导致超时

在分布式系统中，你**无法区分**「对方挂了」和「网络断了」——两者看起来一模一样：**没有响应**。

这个现象叫 **网络分区（Network Partition）**。

CAP 的 P（分区容错）就是承认这个事实：**网络分区一定会发生，系统必须在分区发生时做出选择。**

---

## 第一性原理：为什么会有CAP

先回到最简单的系统。

### 单机系统

```text
        CPU
         │
      Memory
         │
       Disk
```

特点：

```text
数据只有一份
```

例如：

```text
库存 = 100
```

修改：

```text
库存 = 99
```

整个系统只有一个真相（Single Source of Truth）。

不存在一致性问题。

## 问题从哪里开始

当系统变大：

```text
      NodeA
        │
        │
      NodeB
```

两台机器都保存：

```text
库存 = 100
```

此时：

```text
数据出现副本
```

第一性原理：

> 只要有副本，就一定有同步问题。

> **💡 教学假设**：将「只要有副本就一定有同步问题」称为「分布式系统第一定律」是一种教学修辞。严格来说这不是物理定律，而是网络不可靠 + 多副本这两个前提下的必然推论——当我们承认网络一定会断（见本章前提），多副本必然导致同步问题。

例如：

```text
NodeA:
库存=99
```

消息发给NodeB。

结果：

```text
网络断了
```

NodeB：

```text
库存=100
```

此时：

```text
NodeA认为99
NodeB认为100
```

谁是正确的？

不知道。

## CAP到底是什么

2000年

Eric Brewer 提出：

```text
Consistency
Availability
Partition Tolerance
```

### C（一致性）

所有节点看到的数据一致。

例如：

```text
NodeA = 99
NodeB = 99
NodeC = 99
```

任何机器查询：

```text
结果相同
```

### A（可用性）

每个请求都能得到响应。

例如：

```text
用户访问
```

系统必须返回：

```text
成功
失败
数据
```

不能：

```text
一直等待
```

### P（分区容错）

网络断开后系统还能运行。

例如：

```text
NodeA   X   NodeB
```

网络中断。

系统仍然工作。

## 为什么CAP只能选两个

这是CAP最核心的地方。

假设：

```text
NodeA = 北京
NodeB = 上海
```

数据：

```text
库存=100
```

此时网络断开：

```text
NodeA   X   NodeB
```

用户访问NodeA：

```text
扣减库存
```

变成：

```text
99
```

这时出现选择题。

### 方案1：保证一致性(C)

NodeA说：

```text
我联系不到NodeB
```

所以：

```text
拒绝写入
```

等待网络恢复。

结果：

```text
一致
```

因为谁都没改。

但是：

```text
用户无法下单
```

可用性丢失。

得到：

```text
CP
```

### 方案2：保证可用性(A)

NodeA说：

```text
先卖再说
```

库存：

```text
99
```

NodeB：

```text
100
```

结果：

```text
服务可用
```

但：

```text
数据不一致
```

得到：

```text
AP
```

## 为什么P必须选

很多教材写：

```text
CAP三选二
```

容易误解。

实际上：

```text
P必须选
```

因为现实世界：

```text
网络一定会故障
```

所以真实世界是：

```text
CP
或者
AP
```

选择。

## Redis为什么是AP倾向

> **💡 教学假设**：将 Redis 归类为「AP 倾向」、MySQL 归类为「CP 倾向」，是基于默认配置下的行为倾向。这并非绝对属性——Redis Cluster 配合 `WAIT` 命令可变为 CP 行为，MySQL Group Replication 在特定配置下可偏向 AP。面试中常以此考察对 CAP 的深层理解。

```text
Master
  │
  ├── Slave1
  └── Slave2
```

Master写入：

```text
SET stock 99
```

Slave同步需要时间：

```text
毫秒级
```

甚至：

```text
秒级
```

此时读取Slave：

```text
stock=100
```

可能发生。

Redis允许吗？

允许。

因为Redis选择：

```text
优先可用
```

即：

```text
AP倾向
```

## MySQL为什么更偏CP

事务：

```sql
BEGIN;
UPDATE;
COMMIT;
```

要求：

```text
提交成功
=
所有人看到一致结果
```

因此：

```text
宁可等待
```

也不能：

```text
返回错误数据
```

属于：

```text
CP倾向
```

## CAP之后出现的新问题

既然：

```text
AP
会不一致
```

那么问题来了：

```text
如何最终一致？
```

于是出现：

```text
Paxos
Raft
```

既然：

```text
CP
性能差
```

那么：

```text
如何提高吞吐？
```

于是出现：

```text
Kafka
MQ
异步化
```

既然：

```text
多个数据库
```

同时修改。

那么：

```text
如何保持一致？
```

于是出现：

```text
分布式事务
```

## 下一阶段路线图

你现在的位置：

```text
√ MySQL
√ Redis
√ 缓存
√ 高可用
√ Cluster
√ 一致性
√ CAP
```

下一阶段应该进入：

```text
CAP
 ↓
分布式共识
 ↓
Paxos
 ↓
Raft
 ↓
Etcd
 ↓
Kafka
 ↓
分布式事务
 ↓
微服务架构
```

其中最值得优先学习的是：

```text
Raft
```

因为它是目前互联网工程实践里最容易理解、最常见的分布式共识算法，也是理解：

- etcd
- Consul
- TiKV
- CockroachDB

这些系统的核心钥匙。

学习 Raft 后，你会第一次真正理解：

```text
为什么分布式系统能在机器故障、
网络分区、
节点重启的情况下，

仍然保证数据正确。
```

这才是从 Redis 进入现代分布式系统世界的分水岭。
