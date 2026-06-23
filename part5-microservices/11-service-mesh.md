# 11. Service Mesh

如果说：

```text
MySQL
管理数据

Redis
管理热点数据

Etcd
管理系统状态

Kafka
管理事件流

微服务
管理业务边界
```

那么接下来：

```text
Service Mesh
```

管理的是：

> 服务与服务之间的通信。

这是现代云原生架构的核心转折点。

## 第一性原理：微服务最终为什么会失控

刚开始：

```text
订单服务
库存服务
支付服务
```

三个服务。

调用关系：

```text
订单
 ↓
库存

订单
 ↓
支付
```

非常简单。

后来业务增长。

变成：

```text
用户服务
订单服务
库存服务
支付服务
物流服务
营销服务
搜索服务
推荐服务
风控服务
...
```

100多个服务。

调用关系变成：

```text
A → B
A → C
A → D

B → E
B → F

C → G
C → H

...
```

形成：

```text
服务网络
```

而不是：

```text
服务列表
```

## 真正复杂的不是服务

很多人以为：

```text
服务多
所以复杂
```

其实不是。

第一性原理：

复杂度来自：

```text
关系（Relationship）
```

而不是：

```text
对象（Object）
```

举例：

```text
3个服务
```

连接：

```text
3条
```

100个服务：

```text
接近10000条关系
```

> **💡 教学假设**：10000 条关系是假设所有服务全连接（N × N−1）的理论上限。实际系统中调用图通常非常稀疏，每个服务只调用少数下游，真实连接数远小于此值。此处用全连接上限来说明「关系爆炸」的本质。

复杂度爆炸。

## 微服务的隐藏成本

假设：

订单调用库存。

代码：

```go
client.Call(stock)
```

但实际上背后隐藏：

```text
服务发现
负载均衡
超时控制
重试
熔断
限流
认证
监控
日志
链路追踪
```

业务代码：

```go
DeductStock()
```

外围代码：

```go
2000行
```

> **💡 教学假设**：2000 行为任意估计示例，实际基础设施代码量与框架选择和业务复杂度相关。

于是出现问题：

```text
业务代码越来越少

基础设施代码越来越多
```

## 第一性原理思考

程序员在写什么？

真正关心：

```text
扣库存
创建订单
完成支付
```

不关心：

```text
重试3次
超时2秒
熔断30秒
```

所以产生一个思想：

> 把通信能力从业务代码中剥离出来。

## Sidecar模式

这是Service Mesh的起点。

原来：

```text
Order Service
```

直接调用：

```text
Stock Service
```

变成：

```text
Order Service
      │
      ▼
   Proxy
      │
      ▼
   Proxy
      │
      ▼
Stock Service
```

每个服务旁边：

```text
增加代理
```

这个代理：

```text
Proxy
```

负责：

```text
负载均衡
熔断
限流
重试
TLS
监控
```

业务服务只做：

```text
业务逻辑
```

## Service Mesh是什么

一句话：

```text
Service Mesh
=
服务通信操作系统
```

管理：

```text
服务与服务之间的流量
```

而不是：

```text
业务逻辑
```

## 数据平面（Data Plane）

所有代理组成：

```text
Data Plane
```

例如：

```text
Proxy1
Proxy2
Proxy3
...
```

负责：

```text
真实流量
```

可以理解成：

```text
高速公路
```

## 控制平面（Control Plane）

问题来了。

1000个代理。

谁管理？

于是：

```text
Control Plane
```

出现。

负责：

```text
路由规则
流量策略
安全策略
```

例如：

```text
支付服务
```

升级。

只让：

```text
10%流量
```

进入新版本。

控制平面下发：

```text
流量规则
```

即可。

## 为什么出现Istio

最著名实现：

**Istio**

本质：

```text
管理Envoy代理
```

Envoy负责：

```text
实际流量
```

Istio负责：

```text
配置Envoy
```

关系：

```text
Istio
   ↓
Envoy
   ↓
Service
```

## Service Mesh解决什么

### 1. 流量治理

例如：

```text
v1
v2
```

两个版本。

发布：

```text
10%
90%
```

流量。

这叫：

```text
金丝雀发布
```

Canary Release。

### 2. 熔断

库存服务挂掉。

自动：

```text
停止请求
```

保护系统。

### 3. 可观测性

自动记录：

```text
延迟
错误率
吞吐量
```

无需业务代码。

### 4. 安全通信

自动：

```text
TLS
证书
加密
```

服务之间：

```text
零信任通信
```

## 为什么Service Mesh后来降温

> **💡 教学假设**：以下关于「很多公司发现 Istio 太复杂」「选择 Kubernetes + Gateway API」的描述，是基于行业观察的趋势判断，并非统计数据。Service Mesh 的适用性取决于服务规模和团队成熟度，20 个服务的小团队可能不需要，但 200 个服务的中大型团队仍可能是合理选择。

这是近几年最大的变化之一。

社区有声音反映：

```text
Istio 学习曲线陡峭
```

增加：

```text
学习成本
运维成本
资源消耗
```

小规模团队：

```text
20个服务
```

可能不需要完整的 Mesh。

于是出现趋势：

```text
回归简单
```

部分团队选择：

```text
Kubernetes
+
Gateway API
```

而非完整 Mesh。

## 第一性原理总结

Service Mesh本质不是：

```text
Istio
```

本质是：

> 将通信能力从业务代码中抽离。

就像：

```text
操作系统
把硬件管理抽离
```

Service Mesh：

```text
把网络通信抽离
```

## 一页纸地图

```text
微服务
│
├── 服务越来越多
│
├── 通信越来越复杂
│
└── 基础设施代码爆炸
        │
        ▼

Service Mesh

│
├── Sidecar
├── Envoy
├── Istio
├── 流量治理
├── 熔断
├── 限流
├── TLS
└── 可观测性
```

## 现在你的位置

你已经掌握：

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
↓
Service Mesh
```

下一步进入整个现代基础设施的终点：

```text
Kubernetes
```

因为：

```text
微服务
解决如何拆系统

Service Mesh
解决如何连接系统

Kubernetes
解决如何运行系统
```

到 Kubernetes 这里，你会看到前面所有知识如何汇聚成一个完整的现代云原生平台。
