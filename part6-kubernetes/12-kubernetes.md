# 12. Kubernetes

如果把前面学过的内容串起来：

```text
MySQL
解决数据存储

Redis
解决访问性能

Kafka
解决事件流

Etcd
解决系统状态

微服务
解决业务拆分

Service Mesh
解决服务通信
```

那么最后一个问题来了：

> 这些服务到底运行在哪里？

答案就是：

```text
Kubernetes（K8s）
```

## 第一性原理：为什么需要 Kubernetes

不要先学 Pod、Deployment、Ingress。

先看问题。

### 第一阶段：单机部署

早期互联网：

```text
服务器
   │
   └── Java程序
```

启动：

```bash
java -jar app.jar
```

结束。

很简单。

### 第二阶段：机器变多

业务增长：

```text
机器1
机器2
机器3
```

问题出现：

```text
部署
升级
扩容
监控
```

全部手工。

例如：

```text
登录机器
上传jar
重启进程
```

10台还能接受。

1000台：

```text
人类无法管理
```

## 第一性原理

思考：

操作系统管理什么？

```text
CPU
内存
磁盘
进程
```

那1000台机器呢？

需要一个：

```text
数据中心操作系统
```

这就是 Kubernetes。

## Kubernetes 本质是什么

一句话：

> Kubernetes = 数据中心操作系统。

操作系统管理：

```text
单机资源
```

Kubernetes管理：

```text
集群资源
```

类比：

| 操作系统 | Kubernetes |
| ---- | ---------- |
| CPU  | Node       |
| 进程   | Pod        |
| 调度器  | Scheduler  |
| 文件系统 | Volume     |
| 网络   | Service    |

所以：

```text
K8s不是部署工具
```

而是：

```text
集群操作系统
```

## Kubernetes解决什么问题

核心其实只有一个：

```text
期望状态
=
实际状态
```

例如：

你说：

```yaml
replicas: 3
```

意思：

```text
我要3个服务实例
```

Kubernetes不断检查：

```text
当前只有2个
```

于是：

```text
自动创建第3个
```

如果：

```text
某台机器宕机
```

Pod消失。

Kubernetes：

```text
重新拉起
```

第一性原理：

> 人描述目标，系统负责实现。

## 为什么需要容器

这里必须讲 Docker。

过去：

```text
服务器
 ├── Java8
 ├── Python3.6
 └── MySQL5.7
```

应用A需要：

```text
Java8
```

应用B需要：

```text
Java17
```

冲突。

解决：

```text
虚拟机
```

但：

```text
太重
```

于是出现：

**Docker**

思想：

```text
进程隔离
```

容器：

```text
应用
+
运行环境
```

打包一起。

结果：

```text
到哪都能跑
```

## Pod是什么

很多人误以为：

```text
Pod = 容器
```

其实不是。

Kubernetes管理的最小单位：

```text
Pod
```

一个Pod里面：

```text
多个容器
```

也可以。

例如：

```text
Nginx
+
日志采集器
```

一起运行。

本质：

```text
运行单元
```

## Deployment是什么

问题：

Pod会挂。

怎么办？

不能手工重建。

于是：

```text
Deployment
```

出现。

你声明：

```yaml
replicas: 3
```

Deployment保证：

```text
永远有3个Pod
```

Pod死：

```text
自动重建
```

## Service是什么

Pod有个问题。

Pod IP：

```text
经常变化
```

客户端：

```text
无法直接访问
```

于是：

```text
Service
```

出现。

作用：

```text
固定入口
```

结构：

```text
Client
   ↓
Service
   ↓
Pod
```

本质：

```text
服务发现
+
负载均衡
```

是不是很熟悉？

因为底层：

```text
Etcd
```

就在干这个。

## Kubernetes最核心思想

其实只有一个：

```text
声明式
```

过去：

```bash
启动服务
重启服务
扩容服务
```

人操作。

K8s：

```yaml
我要3个实例
```

系统负责：

```text
创建
维护
恢复
```

这叫：

```text
Desired State
```

期望状态。

## Kubernetes内部结构

最简化理解：

```text
          API Server
                │
                ▼
             Etcd
                │
       ┌────────┼────────┐
       ▼        ▼        ▼
 Scheduler Controller Kubelet
```

核心：

### API Server

入口。

所有请求：

```text
kubectl
```

最终到这里。

### Etcd

保存：

```text
集群状态
```

例如：

```text
Pod数量
Service
Deployment
```

### Scheduler

决定：

```text
Pod放哪台机器
```

### Controller

负责：

```text
实际状态
=
期望状态
```

### Kubelet

运行在每台机器。

负责：

```text
真正启动容器
```

## 为什么说K8s是控制论系统

你前面学过控制论。

这里终于出现了。

目标：

```text
3个Pod
```

现实：

```text
2个Pod
```

误差：

```text
1个Pod
```

Controller检测：

```text
发现误差
```

执行：

```text
创建Pod
```

恢复：

```text
3个Pod
```

这就是：

```text
负反馈控制
```

所以：

Kubernetes本质上是：

```text
控制论
+
分布式系统
+
容器技术
```

的工程化实现。

## 一页纸地图

```text
Kubernetes
│
├── 容器(Docker)
│
├── Pod
│
├── Deployment
│
├── Service
│
├── Scheduler
│
├── Controller
│
├── API Server
│
└── Etcd
```

## 到这里你已经完成什么

实际上，你已经走完了现代互联网基础设施的主干：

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
↓
Kubernetes
```

这条线对应的是：

```text
现代互联网架构师
```

的核心知识地图。

对于你这样的后端工程师，下一阶段最值得学习的已经不再是单个技术组件，而是：

```text
控制论
↓
Kubernetes
↓
Agent系统
↓
AI Native Architecture
```

因为 AI Agent 本质上正在重演一遍：

```text
微服务 → Agent
Service Registry → Agent Registry
Kafka → Event Bus
Kubernetes → Agent Runtime
Controller → AI Orchestrator
```

的演化过程。

也就是说，你前面学的这整条架构主线，会直接迁移到下一代 AI 系统设计中。
