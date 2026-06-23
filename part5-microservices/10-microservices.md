# 10. 微服务

到这里，你已经掌握了：

```text
MySQL
↓
Redis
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
Saga/TCC
```

接下来进入：

```text
微服务（Microservice）
```

很多人学微服务时，上来就是：

- Spring Cloud
- Dubbo
- Nacos
- Istio
- Kubernetes

结果学了一堆组件，却不知道为什么会出现这些东西。

我们继续从第一性原理出发。

## 第一性原理：为什么需要微服务

先回到最初。

### 单体应用（Monolith）

一家创业公司。

业务：

```text
用户
订单
库存
支付
```

代码：

```text
app
├── user
├── order
├── stock
└── payment
```

部署：

```text
一台服务器
```

调用：

```java
orderService.create();

stockService.deduct();

paymentService.pay();
```

都是函数调用。

非常简单。

### 单体为什么好

第一性原理：

```text
同一个进程
```

意味着：

```text
内存共享
```

调用：

```java
funcA()
```

成本：

```text
纳秒级
```

事务：

```text
MySQL事务
```

直接解决。

因此：

```text
开发效率极高
```

### 单体什么时候出问题

假设公司成功了。

从：

```text
100用户
```

变：

```text
1000万用户
```

订单压力：

```text
10万QPS
```

支付压力：

```text
1万QPS
```

用户中心：

```text
500QPS
```

问题来了。

#### 扩容失效

订单需要：

```text
10台机器
```

支付：

```text
1台机器
```

但单体：

```text
只能整体复制
```

变成：

```text
订单代码 ×10
支付代码 ×10
用户代码 ×10
```

大量浪费。

#### 团队冲突

10个人开发：

```text
还能协作
```

100个人开发：

```text
天天冲突
```

因为：

```text
一个仓库
一个发布流程
```

张三改订单：

```text
需要整体发布
```

李四改支付：

```text
也要整体发布
```

于是：

```text
发布越来越慢
```

## 微服务的本质

很多人认为：

```text
微服务
=
拆系统
```

不准确。

第一性原理：

> 微服务本质是组织结构的映射。

著名的：

**Conway's Law**（康威定律）

指出：

```text
组织结构
决定系统结构
```

例如：

```text
订单团队
支付团队
库存团队
```

最终：

```text
订单服务
支付服务
库存服务
```

自然形成。

## 微服务架构

拆分：

```text
Order Service
Payment Service
Stock Service
User Service
```

每个服务：

```text
独立代码
独立数据库
独立部署
```

变成：

```text
OrderDB
PaymentDB
StockDB
```

好处：

```text
独立扩容
独立发布
独立开发
```

## 微服务带来的代价

注意。

架构世界没有免费的午餐。

单体：

```text
函数调用
```

微服务：

```text
网络调用
```

原来：

```java
stockService.deduct()
```

现在：

```http
POST /stock/deduct
```

成本增加：

```text
网络延迟
超时
重试
熔断
限流
```

所有问题都来了。

## 为什么需要服务注册中心

假设：

```text
Stock Service
```

扩容：

```text
10.0.0.1
10.0.0.2
10.0.0.3
```

Order Service怎么知道？

于是需要：

```text
服务发现
```

这就是我们前面学的：

- etcd
- Nacos

作用：

```text
记录服务在哪里
```

## 为什么需要网关

现在有：

```text
50个服务
```

客户端：

```text
根本不知道调用谁
```

于是出现：

```text
API Gateway
```

统一入口。

结构：

```text
Client
   ↓
Gateway
   ↓
Services
```

网关负责：

```text
认证
鉴权
限流
路由
```

## 为什么需要熔断

假设：

```text
订单服务
 ↓
库存服务
```

库存挂了。

订单继续请求：

```text
超时
超时
超时
```

线程全部堵死。

整个系统雪崩。

因此需要：

```text
Circuit Breaker
```

熔断器。

思想：

```text
既然已经坏了
先别打了
```

这是控制论思想。

## 为什么需要限流

假设：

```text
100万请求
```

瞬间进入。

数据库只能：

```text
1万QPS
```

怎么办？

直接拒绝部分请求：

```text
保护系统
```

这叫：

```text
Rate Limit
```

## 微服务发展到后面的问题

当服务数量：

```text
10个
```

还好。

变成：

```text
500个
```

系统变：

```text
服务调用服务
服务调用服务
服务调用服务
```

形成：

```text
蜘蛛网
```

运维崩溃。

于是出现下一代架构：

```text
Service Mesh
```

## 一页纸理解微服务

```text
单体应用
│
├── 简单
├── 高效率
└── 难扩展

微服务
│
├── 独立部署
├── 独立扩容
├── 团队自治
└── 网络通信

带来新问题
│
├── 服务发现
├── 网关
├── 熔断
├── 限流
└── 分布式事务

解决方案
│
├── Etcd/Nacos
├── Gateway
├── Kafka
├── Saga/TCC
└── Mesh
```

## 现在你已经走到哪里了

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
↓
Kafka
↓
最终一致性
↓
Saga/TCC
↓
微服务
```

下一步最关键的知识不是 Kubernetes。

而是：

```text
Service Mesh（服务网格）
```

因为它回答一个核心问题：

> 当系统有几百个微服务时，如何管理服务之间的通信？

理解 Service Mesh 后，再进入 Kubernetes，就会发现：

```text
Kubernetes
其实是在管理服务

Service Mesh
其实是在管理服务之间的关系
```

这时整个现代云原生架构才会真正串起来。
