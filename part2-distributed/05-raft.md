# 5. Raft 共识算法

到这里，我们正式离开 Redis、MySQL 这些具体产品。

开始学习：

```text
分布式共识（Consensus）
```

这是现代互联网架构最核心的问题之一。

## 第一性原理：为什么需要共识（Consensus）

先思考一个问题：

### 单机系统

```text
CPU
 ↓
Memory
 ↓
Disk
```

只有一个状态：

```text
库存 = 100
```

修改：

```text
库存 = 99
```

不存在争议。

因为：

```text
只有一个大脑
```

### 分布式系统

变成：

```text
NodeA
NodeB
NodeC
```

每个节点都有数据副本：

```text
库存 = 100
```

此时：

NodeA收到请求：

```text
库存 = 99
```

NodeB收到请求：

```text
库存 = 98
```

问题来了：

```text
到底谁说了算？
```

第一性原理：

> 多个节点存在时，必须决定谁代表"真相"。

这就是：

```text
Consensus（共识）
```

## 共识到底在解决什么

实际上只有一个问题：

```text
多个节点
↓
如何达成一致
↓
形成唯一真相
```

例如：

银行账户：

```text
100元
```

同时：

```text
北京扣10元
上海扣20元
```

不能：

```text
北京认为90
上海认为80
```

必须：

```text
所有节点最终一致
```

## 为什么不用Redis主从那种同步

Redis：

```text
Master
 ↓
Slave
```

简单。

但如果：

```text
Master挂了
```

新的Master是谁？

```text
Slave1？
Slave2？
Slave3？
```

如果大家都认为自己是Master：

```text
脑裂（Split Brain）
```

出现。

例如：

```text
北京Master
上海Master
```

同时写数据。

最终：

```text
数据损坏
```

所以需要：

```text
一种规则
```

保证：

```text
任何时候
只能有一个Leader
```

## Raft诞生

2014年

Diego Ongaro 和 John Ousterhout 提出：

```text
Raft
```

目标：

```text
比Paxos更容易理解
```

## Raft核心思想

一句话：

```text
民主选举
```

节点：

```text
A
B
C
```

状态：

```text
Follower
Candidate
Leader
```

只有三个。

## 第一阶段：Follower

默认：

```text
A Follower
B Follower
C Follower
```

Follower干什么？

```text
听Leader的话
```

例如：

```text
Leader发心跳
```

```text
我还活着
```

Follower：

```text
收到
```

继续等待。

## 第二阶段：Leader挂掉

假设：

```text
Leader=A
```

突然：

```text
A断电
```

B和C发现：

```text
很久没收到心跳
```

于是：

```text
开始竞选
```

状态变：

```text
Follower
 ↓
Candidate
```

## 第三阶段：选举

B发起投票：

```text
Vote For Me
```

C收到：

```text
同意
```

结果：

```text
B获得2票
```

超过半数。

成为：

```text
Leader
```

此时：

```text
B Leader
C Follower
```

## 为什么一定是多数票

思考：

```text
A
B
C
```

总共：

```text
3票
```

获得：

```text
2票
```

才能成功。

因为：

```text
2 > 3/2
```

第一性原理：

```text
两个多数集合
一定重叠
```

例如：

```text
ABC
```

多数：

```text
AB
```

和：

```text
BC
```

一定有：

```text
B
```

重叠。

因此：

```text
不会出现两个合法Leader
```

## 日志复制

Leader出现后：

```text
客户端
 ↓
Leader
```

写入：

```text
SET stock 99
```

Leader先记录：

```text
Log1
```

然后发送：

```text
Follower1
Follower2
```

收到后：

```text
ACK
```

超过半数：

```text
成功
```

Leader提交：

```text
Commit
```

最终：

```text
所有节点一致
```

## 为什么必须先写日志

很多人第一次学Raft都会疑惑。

直接改内存不行吗？

假设：

```text
库存=100
```

Leader改：

```text
99
```

刚改完：

```text
断电
```

Follower仍然：

```text
100
```

谁是正确的？

不知道。

所以：

```text
先记录日志
```

例如：

```text
Log1:
SET stock=99
```

日志同步成功：

```text
再提交
```

这样：

```text
任何节点重启
```

都能恢复。

## Raft 能解决什么问题（以及不能解决什么）

这里有一个非常重要的边界需要理解。

### CFT vs BFT

分布式系统中的故障分为两类：

| 类型 | 全称 | 含义 | 例子 |
|------|------|------|------|
| **CFT** | Crash Fault Tolerance | 节点可能崩溃、断网、超时，但**不会撒谎** | 机器断电、进程 OOM、网络延迟 |
| **BFT** | Byzantine Fault Tolerance | 节点可能**恶意行为**，发送错误消息 | 被黑客控制、软件 bug 导致错误数据 |

Raft 是 **CFT 共识算法**。

这意味着 Raft 假设：
- 节点不会故意发送假数据
- 节点不会伪造投票
- 节点不会篡改日志

Raft 只处理「节点不响应」的情况，不处理「节点说谎」的情况。

### 如果需要 BFT？

拜占庭容错场景（如区块链、跨组织联盟链）需要更复杂的算法：

```text
PBFT（Practical Byzantine Fault Tolerance）
```

它要求 `3f+1` 个节点才能容忍 `f` 个拜占庭节点（Raft 只需要 `2f+1`），性能也远低于 Raft。

### 为什么互联网后端很少用 BFT？

因为在一个公司内部：

```text
所有机器由同一团队管理
→ 没有恶意节点
→ 只需要处理崩溃故障
→ CFT 足够
```

所以 Raft（和基于 Raft 的 Etcd）是互联网后端基础设施的标准选择。

> **关键认知**：选择 CFT 而非 BFT，不是因为技术上做不到，而是因为**信任边界**不同。公司内部是可信环境，不需要防范恶意节点。

## Raft本质是什么

很多人学Raft：

```text
Follower
Candidate
Leader
```

背完结束。

实际上没理解。

Raft本质：

```text
选一个唯一Leader
 ↓
所有写请求进入Leader
 ↓
Leader复制日志
 ↓
多数节点确认
 ↓
提交
```

即：

```text
把分布式系统
变回单机系统
```

这是Raft最伟大的思想。

## 一页纸理解Raft

```text
多个节点
 ↓
必须形成唯一真相
 ↓
Raft

Raft
│
├── Follower
├── Candidate
└── Leader

Leader挂掉
 ↓
发起选举
 ↓
多数投票
 ↓
新Leader

客户端写入
 ↓
Leader日志
 ↓
同步Follower
 ↓
多数确认
 ↓
Commit
```

## 学完Raft后应该学什么

你现在已经掌握：

```text
单机系统
↓
Redis
↓
MySQL
↓
缓存一致性
↓
CAP
↓
Raft
```

下一步不要急着学微服务。

应该进入：

```text
Raft
 ↓
Etcd
 ↓
服务发现
 ↓
配置中心
 ↓
Kafka
 ↓
消息队列
 ↓
最终一致性
 ↓
分布式事务
```

因为 Raft 是理论。

而真正把 Raft 落地到生产环境、每天都在使用它的典型系统，就是 etcd。

如果继续沿着第一性原理学习，下一站最合适的是：

```text
Raft → Etcd
```

你会看到：

```text
Raft算法
是如何变成一个真正可用的分布式系统的。
```

这也是 Kubernetes、服务注册中心、配置中心背后的核心基础设施。
