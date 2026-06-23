# 目录

## 第一部分：Redis（数据访问层）

### 1. [Redis 第一性原理](./part1-redis/01-redis-essence.md)
- 问题的本质：磁盘太慢
- Redis 本质是什么：内存中的 HashMap
- Redis 为什么快：内存 + 高效数据结构 + 单线程 + IO 多路复用
- Redis 核心架构：Event Loop
- 数据结构本质：String、List、Hash、Set、Sorted Set
- 持久化：RDB 与 AOF
- 主从复制与集群分片
- 一页纸理解 Redis

### 2. [Redis 高级应用](./part1-redis/02-redis-advanced.md)
- 缓存：空间换时间
- 缓存穿透：不存在的 Key 永远打数据库 → 布隆过滤器
- 缓存击穿：热点 Key 失效 → 互斥锁重建
- 缓存雪崩：大量 Key 同时失效 → TTL 随机化
- 分布式锁：SETNX 实现资源竞争
- 延迟队列：Sorted Set 实现时间调度
- 排行榜：ZSET 与 SkipList

## 第二部分：分布式理论（共识与一致性）

### 3. [Redis 高可用与集群](./part2-distributed/03-redis-ha.md)
- 高可用：主从复制（读写分离）
- 为什么不能多主：写冲突
- Sentinel 哨兵：故障检测与自动转移
- Redis Cluster：16384 Slot 数据分片
- 缓存一致性：Cache Aside 模式、延迟双删
- 分布式系统核心思想

### 4. [CAP 理论](./part2-distributed/04-cap-theory.md)
- 为什么会有 CAP：从单机到分布式
- 第一性原理：只要有副本，就一定有同步问题
- CAP 到底是什么：Consistency、Availability、Partition Tolerance
- 为什么 CAP 只能选两个
- 为什么 P 必须选
- Redis 为什么是 AP 倾向
- MySQL 为什么更偏 CP
- CAP 之后出现的新问题

### 5. [Raft 共识算法](./part2-distributed/05-raft.md)
- 为什么需要共识：多个节点如何形成唯一真相
- Raft 核心思想：民主选举
- 三种状态：Follower、Candidate、Leader
- 选举过程：心跳、超时、投票、多数票
- 为什么一定是多数票：两个多数集合一定重叠
- 日志复制：先写日志再提交
- Raft 本质：把分布式系统变回单机系统
- 一页纸理解 Raft

## 第三部分：基础设施（状态与事件）

### 6. [Etcd](./part3-infrastructure/06-etcd.md)
- 为什么需要 Etcd：服务发现问题
- Etcd 是什么：分布式配置数据库
- Redis 为什么不适合做注册中心：AP vs CP
- Etcd 内部架构：KV 存储 + Raft + Watch
- 写数据流程：Raft 日志复制
- Watch 机制：从轮询到事件通知
- 租约（Lease）：自动过期与服务健康检查
- 为什么 Kubernetes 选 Etcd

### 7. [Kafka](./part3-infrastructure/07-kafka.md)
- 为什么需要 Kafka：事件驱动思想
- Kafka 本质：超大号 Append Only Log
- 为什么 Kafka 快：顺序写
- Topic 是什么：日志分类
- Partition 是什么：水平扩展（分片）
- Consumer Group 是什么：并行消费
- Kafka vs Etcd：事件 vs 状态
- 事件驱动架构（EDA）
- 新问题：消息丢失 → 最终一致性

### 8. [最终一致性](./part3-infrastructure/08-eventual-consistency.md)
- 为什么会出现最终一致性：分布式事务困境
- 单机 ACID → 分布式无法事务
- 强一致方案的代价：2PC 阻塞问题
- 互联网的选择：允许短暂不一致
- Outbox Pattern：订单与事件原子写入
- At Least Once：宁可重复，不要丢失
- 幂等性：重复执行结果相同
- Saga 模式：每一步都有补偿动作
- 一页纸理解最终一致性

## 第四部分：分布式事务

### 9. [Saga & TCC](./part4-transactions/09-saga-tcc.md)
- 事务本质：要么全部成功，要么全部失败
- 单机事务为什么简单：一个数据库、一个日志
- 分布式为什么困难：多个自治系统
- 2PC 及其局限：强一致 = 低可用
- Saga：大事务拆小事务，补偿事务
- Saga 本质：承认失败，而不是保证永远不失败
- TCC：Try → Confirm → Cancel，事前锁定
- Saga vs TCC：事后纠错 vs 事前锁定
- 电商案例与选型建议
- 一页纸地图

## 第五部分：微服务架构

### 10. [微服务](./part5-microservices/10-microservices.md)
- 单体应用为什么好：同一进程，内存共享
- 单体什么时候出问题：扩容失效、团队冲突
- 康威定律：组织结构决定系统结构
- 微服务的代价：网络调用替代函数调用
- 为什么需要服务注册中心：Etcd/Nacos
- 为什么需要网关：API Gateway 统一入口
- 为什么需要熔断：Circuit Breaker 防雪崩
- 为什么需要限流：Rate Limit 保护系统
- 一页纸理解微服务

### 11. [Service Mesh](./part5-microservices/11-service-mesh.md)
- 第一性原理：复杂度来自关系，不是对象
- 微服务的隐藏成本：基础设施代码越来越多
- Sidecar 模式：把通信能力从业务代码中剥离
- Service Mesh = 服务通信操作系统
- 数据平面（Data Plane）vs 控制平面（Control Plane）
- Istio + Envoy：最著名的实现
- 流量治理：金丝雀发布
- 熔断、可观测性、安全通信
- 为什么 Service Mesh 后来降温
- 本质回归：抽离通信层

## 第六部分：云原生终点

### 12. [Kubernetes](./part6-kubernetes/12-kubernetes.md)
- 为什么需要 K8s：管理 1000 台机器
- K8s 本质：数据中心操作系统
- 操作系统 vs K8s 类比
- 核心思想：期望状态 = 实际状态（声明式）
- 为什么需要容器：Docker 进程隔离
- Pod：最小运行单元
- Deployment：保证 Pod 数量
- Service：固定入口 + 负载均衡
- K8s 内部结构：API Server、Etcd、Scheduler、Controller、Kubelet
- K8s 是控制论系统：负反馈控制
- 从微服务到 AI Agent 的演化路径
