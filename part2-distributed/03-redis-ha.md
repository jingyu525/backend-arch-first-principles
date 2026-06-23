# 3. Redis 高可用与集群

前面你已经掌握了：

```text
Redis是什么
↓
为什么快
↓
缓存
↓
锁
↓
延迟队列
↓
排行榜
```

接下来应该进入：

```text
Redis高可用
↓
Redis集群
↓
缓存一致性
↓
分布式系统
```

这部分才是真正的互联网架构核心。

因为现实世界的问题已经变了：

```text
不是 Redis 会不会用

而是：

Redis 挂了怎么办？
数据丢了怎么办？
数据越来越多怎么办？
MySQL 和 Redis 不一致怎么办？
```

这些问题才推动 Redis 架构不断演化。

## 从单机到分布式：心智模型转变

前面我们一直在谈**单台 Redis**。

但现实世界有一条铁律：

```text
机器一定会坏
```

所以你必须转变思维方式：

| 单机思维 | 分布式思维 |
|---------|-----------|
| 数据只有一份 | 数据有多份副本 |
| 操作必然成功 | 网络可能断开 |
| 结果立即可见 | 同步有延迟 |
| 不需要协调 | 需要选主/投票 |

分布式系统的所有复杂性，归根结底来自两个词：

```text
副本（Replica）
分区（Partition）
```

**副本**意味着数据在多个地方 → 一致性问题。
**分区**意味着数据被拆分到多台机器 → 路由/扩容问题。

理解了这两点，接下来 Redis 高可用 → CAP 理论 → Raft 算法就串成了一条线。

---

## 第一章 Redis高可用

先问一个问题：

```text
Redis运行在哪？
```

答案：

```text
一台服务器
```

例如：

```text
Redis
IP:10.0.0.1
```

如果：

```text
机器断电
硬盘损坏
机房故障
```

结果：

```text
Redis不可用
```

整个系统崩溃。

第一性原理：

```text
任何机器都会坏
```

> **💡 教学假设**：将「机器一定会坏」称为「分布式系统第一定律」是一种教学修辞，用于强调冗余设计的必要性。严格来说这是概率性的工程现实，而非物理定律——但实践中，在足够大的集群和足够长的时间尺度上，硬件故障是必然事件。

所以：

```text
不要相信机器
```

而要：

```text
复制机器
```

### 主从复制

结构：

```text
          Master
             │
      ┌──────┼──────┐
      │      │      │
      ▼      ▼      ▼
   Slave1 Slave2 Slave3
```

Master：

```text
负责写
```

Slave：

```text
负责读
```

例如：

```text
SET user:1 Tom
```

Master执行：

```text
内存修改
```

同时：

```text
发送给Slave
```

Slave同步。

结果：

```text
一份数据
多份副本
```

第一性原理：

```text
冗余
=
可靠性
```

### 为什么不能多主

很多新人会问：

```text
两个Master不行吗？
```

例如：

```text
MasterA
MasterB
```

同时：

```text
user:1 = Tom

user:1 = Jack
```

谁是正确的？

不知道。

这叫：

```text
写冲突
```

所以Redis选择：

```text
单主
```

保证：

```text
写入顺序唯一
```

### 主从的问题

假设：

```text
Master挂了
```

结构：

```text
Master(X)

Slave1
Slave2
```

虽然数据还在：

```text
Slave
```

但客户端：

```text
仍然访问Master
```

于是：

```text
服务不可用
```

问题来了：

```text
谁来发现Master挂了？
```

### Sentinel（哨兵）

Sentinel本质：

```text
Redis监控系统
```

例如：

```text
Sentinel1
Sentinel2
Sentinel3
```

持续：

```text
PING Master
```

正常：

```text
PONG
```

异常：

```text
无响应
```

于是：

```text
投票
```

例如：

```text
3个Sentinel

2个认为挂了
```

那么：

```text
Master死亡
```

成立。

### 自动故障转移

原来：

```text
Master
│
├─ Slave1
└─ Slave2
```

Master挂掉。

Sentinel选举：

```text
Slave1
```

成为新Master。

结果：

```text
Master(X)

Slave1 -> Master

Slave2 -> Slave
```

整个过程：

```text
Failover
```

故障转移。

第一性原理：

```text
消除单点故障
```

## 第二章 Redis Cluster

主从解决了：

```text
可用性
```

问题。

但还有：

```text
容量问题
```

假设：

```text
Redis内存
256GB
```

> **💡 教学假设**：256GB 为任意示例值，用于说明单机容量上限的问题。

最终：

```text
装满
```

怎么办？

继续买机器？

没意义。

因为：

```text
单机总有上限
```

第一性原理：

```text
一台机器放不下
↓
拆开
```

### 数据分片

例如：

```text
100亿数据
```

拆成：

```text
节点A
节点B
节点C
```

变成：

```text
user:1
user:2
```

放A

```text
user:3
user:4
```

放B

```text
user:5
user:6
```

放C

本质：

```text
数据水平切分
```

### Redis Cluster

Redis选择：

```text
16384 Slot
```

槽位机制。

例如：

```text
user:1
```

计算：

```text
CRC16(user:1)
```

得到：

```text
Slot 1200
```

Slot属于：

```text
节点A
```

那么：

```text
存储到A
```

再来：

```text
user:2
```

可能：

```text
Slot 9000
```

属于：

```text
节点B
```

结果：

```text
数据自动分布
```

### 为什么是16384

不是重点。

重点是：

```text
建立统一映射规则
```

即：

```text
Key
↓
Hash
↓
Slot
↓
Node
```

这就是：

```text
一致性映射思想
```

## 第三章 缓存一致性

真正的大厂面试核心。

系统：

```text
MySQL
Redis
```

读取：

```text
Redis
```

写入：

```text
MySQL
```

问题：

```text
数据改了
缓存没改
```

例如：

数据库：

```text
Tom
```

改成：

```text
Jack
```

Redis还是：

```text
Tom
```

用户看到：

```text
错误数据
```

### 为什么会发生

因为：

```text
两个地方存储同一份数据
```

第一性原理：

```text
副本一定会产生一致性问题
```

这是整个分布式系统最重要的规律之一。

### Cache Aside

互联网最常见方案。

读取：

```text
先查Redis
```

没有：

```text
查MySQL
```

再：

```text
回填Redis
```

写入：

```text
更新MySQL
```

然后：

```text
删除Redis
```

不是更新Redis。

流程：

```text
Update MySQL
↓
Delete Redis
```

为什么删除？

因为：

```text
缓存只是副本
```

下次读取：

```text
重新构建
```

即可。

### 延迟双删

极端情况：

```text
更新MySQL
↓
删除Redis
```

同时：

```text
某个线程读取旧数据
```

又写回缓存。

出现脏数据。

解决：

```text
更新MySQL
↓
删除Redis
↓
Sleep
↓
再删一次Redis
```

这叫：

```text
延迟双删
```

## 第四章 分布式系统核心思想

到这里你会发现：

Redis已经不重要了。

真正重要的是：

```text
分布式系统规律
```

所有架构最终都在解决：

```text
复制
同步
故障
一致性
扩容
```

无论：

```text
Redis
MySQL
Kafka
ES
```

都一样。

## 一页纸地图

```text
Redis
│
├── 数据存储
│
├── 高性能
│     ├── 内存
│     ├── Hash
│     └── EventLoop
│
├── 高可用
│     ├── 主从复制
│     ├── Sentinel
│     └── Failover
│
├── 高扩展
│     ├── Cluster
│     ├── Slot
│     └── Sharding
│
├── 一致性
│     ├── Cache Aside
│     ├── 双删
│     └── 回填
│
└── 分布式系统
      ├── CAP
      ├── Paxos
      ├── Raft
      ├── MQ
      ├── Kafka
      └── 微服务
```

对于你这样的后端工程师（10年以上开发经验），下一条最有价值的学习主线已经不是 Redis 本身，而是：

```text
单机程序
↓
Redis
↓
MySQL
↓
缓存一致性
↓
CAP理论
↓
分布式事务
↓
Raft
↓
Kafka
↓
现代互联网架构
```

这是一条从"会写业务代码"成长到"能设计千万级系统架构"的完整路线。
