# 从第一性原理学后端架构

> **Backend Architecture from First Principles**

这是一套从第一性原理出发，系统讲解现代后端架构的学习教程。

从 CPU 到 Kubernetes，一条完整主线串起：

```
CPU → 操作系统 → 网络 → MySQL → Redis → CAP → Raft → Etcd → Kafka → 最终一致性 → Saga/TCC → 微服务 → Service Mesh → Kubernetes
```

---

## 适合谁读

- 有 **3-5 年以上后端开发经验**，想系统理解架构的工程师
- 会用 Redis/Kafka/K8s，但想知道"为什么这样设计"的人
- 准备架构师面试，需要打通分布式理论体系的人
- 从第一性原理出发学习，而不是死记硬背概念的工程师

---

## 目录

### 第一部分：Redis（数据访问）
1. [Redis 第一性原理](./part1-redis/01-redis-essence.md) — 为什么需要 Redis、为什么快、数据结构本质
2. [Redis 高级应用](./part1-redis/02-redis-advanced.md) — 缓存穿透/击穿/雪崩、分布式锁、延迟队列、排行榜

### 第二部分：分布式理论（共识与一致性）
3. [Redis 高可用与集群](./part2-distributed/03-redis-ha.md) — 主从复制、Sentinel、Cluster、缓存一致性
4. [CAP 理论](./part2-distributed/04-cap-theory.md) — 为什么有 CAP、CP vs AP、Redis vs MySQL
5. [Raft 共识算法](./part2-distributed/05-raft.md) — 选举、日志复制、为什么多数票、本质是把分布式变单机

### 第三部分：基础设施（状态与事件）
6. [Etcd](./part3-infrastructure/06-etcd.md) — 服务发现、Watch 机制、Lease、为什么 K8s 选 Etcd
7. [Kafka](./part3-infrastructure/07-kafka.md) — 事件驱动、Topic/Partition、为什么快、Append Only Log
8. [最终一致性](./part3-infrastructure/08-eventual-consistency.md) — 分布式事务难题、Outbox 模式、幂等性

### 第四部分：分布式事务
9. [Saga & TCC](./part4-transactions/09-saga-tcc.md) — 分布式事务两种模式、补偿事务、适用场景

### 第五部分：微服务架构
10. [微服务](./part5-microservices/10-microservices.md) — 单体 vs 微服务、服务注册、网关、熔断、限流
11. [Service Mesh](./part5-microservices/11-service-mesh.md) — Sidecar 模式、Istio/Envoy、流量治理、为什么降温

### 第六部分：云原生终点
12. [Kubernetes](./part6-kubernetes/12-kubernetes.md) — 容器、Pod/Deployment/Service、声明式、控制论本质

---

## 学习路线

推荐按顺序阅读，每章都是前一章的自然延续：

```text
Redis 本质 → Redis 高级 → 高可用 → CAP → Raft → Etcd → Kafka → 最终一致性 → Saga/TCC → 微服务 → Service Mesh → Kubernetes
```

---

## 特点

- **第一性原理驱动**：每个概念都从"为什么需要它"开始，不是从定义开始
- **知识串成主线**：你会看到 Redis 的主从复制如何引出 CAP，CAP 如何引出 Raft，Raft 如何引出 Etcd……
- **对话式教学**：用比喻和自然语言解释复杂概念，不是枯燥的教科书

---

## 许可证

本作品采用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) 许可协议。

欢迎：
- 分享、转载（需署名）
- 用于个人学习

禁止：
- 未经许可的商业用途
