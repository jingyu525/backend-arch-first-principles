# 6. Etcd

到这里我们已经完成了第一阶段：

```text
计算机
↓
操作系统
↓
网络
↓
MySQL
↓
Redis
↓
CAP
↓
Raft
```

很多程序员到这里会产生一个疑问：

```text
Raft我懂了

但是：

生产环境到底谁在用Raft？

Raft解决了什么实际问题？
```

答案就是：

```text
Etcd
```

## 第一性原理：为什么需要Etcd

先不要看Etcd是什么。

先看互联网系统会遇到什么问题。

假设有三个服务：

```text
订单服务
库存服务
支付服务
```

部署如下：

```text
10.0.0.1
10.0.0.2
10.0.0.3
```

订单服务需要调用库存服务：

```go
http://10.0.0.2:8080/deduct
```

运行正常。

某天扩容：

```text
库存服务
↓
3台机器
```

变成：

```text
10.0.0.2
10.0.0.4
10.0.0.5
```

订单服务怎么办？

难道每次扩容：

```text
修改代码
重新发布
```

？

显然不行。

### 本质问题

问题并不是：

```text
如何调用库存服务
```

而是：

```text
如何知道库存服务在哪里
```

即：

```text
服务发现(Service Discovery)
```

第一性原理：

任何分布式系统都需要：

```text
知道谁活着
知道谁死了
知道谁在哪里
```

这时候需要一个东西：

```text
全局状态中心
```

## 什么是Etcd

一句话：

```text
Etcd = 分布式配置数据库
```

本质：

```text
一个高可靠KV存储
```

例如：

```text
/service/order
/service/inventory
/service/payment
```

存储：

```text
/service/order
→ 10.0.0.1

/service/inventory
→ 10.0.0.2
```

看起来：

```text
Redis也能干啊？
```

没错。

但关键区别来了。

## Redis为什么不适合

假设：

```text
Redis Master挂掉
```

主从切换期间：

```text
5秒不可用
```

> **💡 教学假设**：5 秒为典型估算值，实际时间取决于 `sentinel down-after-milliseconds` 配置、网络延迟和 Sentinel 数量。

对于缓存：

```text
没事
```

对于服务注册中心：

```text
灾难
```

因为：

```text
整个系统找不到服务
```

因此：

注册中心要求：

```text
强一致性
```

Redis：

```text
AP倾向
```

Etcd：

```text
CP倾向
```

这就是Etcd诞生原因。

## Etcd内部架构

Etcd其实很简单。

内部：

```text
Etcd
│
├── KV存储
├── Raft
└── Watch机制
```

核心：

```text
Raft
```

例如：

```text
Etcd1
Etcd2
Etcd3
```

组成：

```text
Raft集群
```

结构：

```text
Leader
Follower
Follower
```

## 写数据流程

客户端：

```text
PUT
/service/order
10.0.0.1
```

发送给：

```text
Leader
```

Leader：

```text
写日志
```

同步：

```text
Follower1
Follower2
```

超过半数：

```text
Commit
```

返回成功。

所以：

```text
任何时候
集群状态一致
```

> **💡 教学假设**：这里的「状态一致」指 committed state（已通过多数确认并提交的状态）。在 Raft 日志复制过程中，未 commit 的 log entry 在各节点间可能存在短暂的不一致窗口。

## 为什么Kubernetes选择Etcd

看看K8s。

里面有：

```text
Pod
Deployment
Service
ConfigMap
Secret
```

所有这些对象：

```text
最终都存Etcd
```

例如：

```yaml
apiVersion: apps/v1
kind: Deployment
replicas: 3
```

本质：

```text
一个KV记录
```

存入Etcd。

Etcd：

```text
记录当前状态
```

K8s控制器：

```text
不断观察Etcd
```

发现：

```text
期望3个Pod
实际2个Pod
```

于是：

```text
创建新Pod
```

## Watch机制

这是Etcd最厉害的地方。

普通数据库：

```text
查询
查询
查询
```

不停轮询。

Etcd：

```text
Watch
```

例如：

```text
Watch:
/service/inventory
```

当库存服务变化：

```text
10.0.0.2
↓
10.0.0.8
```

Etcd主动通知：

```text
发生变化
```

客户端立即更新。

第一性原理：

```text
轮询
↓
浪费资源

通知
↓
实时同步
```

## 租约（Lease）

又来了一个问题。

假设：

```text
库存服务注册成功
```

Etcd：

```text
/service/inventory
→ 10.0.0.2
```

突然：

```text
服务器断电
```

Etcd不知道。

还保留：

```text
10.0.0.2
```

订单服务调用：

```text
失败
```

怎么办？

Etcd设计：

```text
Lease
```

租约。

注册时：

```text
30秒租约
```

服务不断续约：

```text
KeepAlive
```

如果：

```text
服务挂了
```

续约停止。

30秒后：

```text
自动删除
```

这就是服务发现的核心。

## 服务注册中心完整模型

```text
库存服务启动
        │
        ▼
注册Etcd
        │
        ▼
获得Lease
        │
        ▼
持续KeepAlive
        │
        ▼
服务挂掉
        │
        ▼
Lease过期
        │
        ▼
自动删除
```

## 为什么面试总问Etcd

因为它把前面所有知识串起来了：

```text
Redis
↓
高可用
↓
CAP
↓
Raft
↓
Etcd
```

Etcd是：

```text
Raft理论
↓
工程实现
```

的最佳案例。

## 一页纸地图

```text
Etcd
│
├── KV存储
│
├── Raft
│    ├── Leader
│    ├── Election
│    └── Log Replication
│
├── Watch
│    └── 事件通知
│
├── Lease
│    └── 自动过期
│
└── Service Discovery
     ├── 服务注册
     ├── 服务发现
     └── 健康检查
```

## 现在你的位置

```text
计算机
↓
操作系统
↓
网络
↓
MySQL
↓
Redis
↓
CAP
↓
Raft
↓
Etcd
```

下一步应该学习的是：

```text
Etcd
↓
消息队列(MQ)
↓
Kafka
↓
最终一致性
↓
分布式事务
↓
微服务架构
```

因为接下来会进入另一个核心问题：

```text
Raft解决的是：

多个节点如何达成一致

Kafka解决的是：

多个系统如何协同工作
```

这是现代互联网架构的第二条主线。

## 后端架构师完整学习路线（一页纸）

```text
单机程序
│
├── CPU
├── 内存
├── 文件
└── 网络
      ↓
MySQL
      ↓
Redis
      ↓
高可用
      ↓
CAP
      ↓
Raft
      ↓
Etcd
      ↓
Kafka
      ↓
最终一致性
      ↓
分布式事务
      ↓
微服务
      ↓
云原生(Kubernetes)
```

下一站建议直接进入：

```text
Kafka 第一性原理
```

因为 Kafka 会把你从"状态同步"带入"事件驱动架构"，这是现代大型系统（电商、支付、推荐、日志平台）的核心思想。
