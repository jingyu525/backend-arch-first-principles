# 1. Redis 第一性原理

如果用**第一性原理**拆解 Redis，不应该从「数据结构」开始，而应该先问：

> 为什么世界上需要 Redis？

## 一、问题的本质

先看没有 Redis 的世界。

一个互联网系统：

```text
用户
 ↓
应用程序
 ↓
MySQL
 ↓
磁盘
```

用户访问：

```sql
select * from user where id=100
```

过程：

```text
CPU
 ↓
内存
 ↓
磁盘
 ↓
返回结果
```

最慢的是：

```text
磁盘IO
```

### 第一性原理 1

计算机里：

```text
CPU最快
内存次之
SSD更慢
机械硬盘最慢
```

大约速度级别：

```text
CPU缓存     纳秒(ns)
内存        百纳秒(ns)
SSD         百微秒(us)
机械盘      毫秒(ms)
```

差距：

```text
内存 ≈ 磁盘的1000~10000倍
```

> **💡 教学假设**：以上为数量级估算，具体倍数因硬件代际而异。例如 NVMe SSD 的随机读延迟已接近 100 微秒级，与内存的差距远小于万倍。

所以得到第一个结论：

> 如果数据能直接在内存中获取，就不要访问磁盘。

Redis的诞生原因：

```text
把热点数据放进内存
```

## 二、Redis本质是什么

一句话：

```text
Redis = 内存中的 Key-Value 数据库
```

本质：

```text
HashMap
```

例如：

```go
map[string]string
```

```go
user:100 -> 张三
user:101 -> 李四
```

Redis最原始形态：

```text
Key
 ↓
Hash
 ↓
Value
```

类似：

```java
ConcurrentHashMap
```

只是：

```text
支持网络访问
支持持久化
支持复制
支持高可用
支持复杂数据结构
```

## 三、Redis为什么快

这是面试最喜欢问的问题。

很多人背：

```text
内存
单线程
IO多路复用
```

其实没有抓住本质。

### 第一性原理 2

系统性能：

```text
CPU时间
+
IO等待时间
```

Redis优化目标：

```text
尽量减少IO等待
```

### 第一层：数据在内存

传统数据库：

```text
查询
 ↓
磁盘读取
 ↓
返回
```

Redis：

```text
查询
 ↓
内存读取
 ↓
返回
```

直接省掉：

```text
磁盘IO
```

### 第二层：高效数据结构

Redis内部大量使用：

```text
HashTable
SkipList
QuickList
RadixTree
```

目标：

```text
O(1)
O(logN)
```

避免：

```text
O(N)
```

### 第三层：避免线程切换

多线程：

```text
锁竞争
上下文切换
缓存失效
```

Redis核心命令执行：

```text
单线程
```

因此：

```text
无锁
```

## 四、Redis为什么是单线程

很多人认为：

```text
Redis单线程所以快
```

实际上：

```text
Redis快，所以可以单线程
```

逻辑顺序不能搞反。

第一性原理：

Redis瓶颈不是CPU。

而是：

```text
网络IO
```

假设：

```text
get user:100
```

CPU耗时：

```text
0.1微秒
```

网络：

```text
100微秒
```

> **💡 教学假设**：以上延迟数值为典型数量级示例，具体值取决于硬件配置（CPU 型号、网络拓扑、网卡类型）。

CPU只占：

```text
0.1%
```

加100个线程意义不大。

反而增加：

```text
锁
切换
调度
```

成本。

## 五、Redis核心架构

可以画成：

```text
             Client
                │
 ┌──────────────┼──────────────┐
 │              │              │
Client1      Client2      Client3
 │              │              │
 └──────────────┼──────────────┘
                │
          Event Loop
                │
          Command Exec
                │
            Memory
```

核心：

```text
Event Loop
```

即：

```text
事件循环
```

## 六、IO多路复用

这是Redis最重要的技术。

传统服务器：

```text
一个连接
一个线程
```

10000连接：

```text
10000线程
```

崩溃。

Redis：

```text
一个线程
管理10000连接
```

原理：

```text
epoll
```

Linux内核告诉Redis：

```text
连接3有数据
连接8有数据
连接20有数据
```

Redis只处理这些连接。

于是：

```text
CPU利用率极高
```

## 七、Redis数据结构的本质

Redis不是简单KV。

而是：

```text
数据结构服务器
```

### String

本质：

```text
字节数组
```

```text
name = Tom
```

### List

本质：

```text
链表
```

后来：

```text
QuickList
```

优化内存。

### Hash

本质：

```text
HashTable
```

例如：

```text
user:100

name=Tom
age=18
city=Beijing
```

### Set

本质：

```text
HashTable
```

特点：

```text
去重
```

### Sorted Set

Redis最经典结构。

本质：

```text
HashTable
+
SkipList
```

目的：

既要：

```text
O(1)查找
```

又要：

```text
排序
```

例如：

```text
游戏排行榜
```

```text
张三 1000
李四 900
王五 800
```

## 八、Redis持久化

问题：

```text
Redis在内存里
```

服务器断电：

```text
全部消失
```

怎么办？

### RDB

快照

```text
某时刻
 ↓
把内存全部写入磁盘
```

类似：

```text
游戏存档
```

### AOF

日志

记录：

```text
SET name Tom
SET age 18
INCR count
```

重启：

```text
重新执行
```

恢复数据。

## 九、Redis主从复制

本质：

```text
数据复制
```

```text
Master
   ↓
Replica1
Replica2
Replica3
```

读请求：

```text
从节点
```

写请求：

```text
主节点
```

实现：

```text
读写分离
```

## 十、Redis集群

继续思考。

假设：

```text
Redis只有一台
```

内存：

```text
128GB
```

总会装满。

怎么办？

第一性原理：

```text
数据拆分
```

即：

```text
分片(Sharding)
```

Redis Cluster：

```text
16384个槽位
```

```text
key
 ↓
CRC16
 ↓
slot
 ↓
节点
```

例如：

```text
user:1 -> 节点A
user:2 -> 节点B
user:3 -> 节点C
```

> **阅读提示**：本章对主从复制和集群分片的介绍聚焦于「本质思想」。完整的生产级细节——全量/增量复制、replication buffer、槽位迁移（resharding）、MOVED/ASK 重定向、集群 Gossip 协议等——请参考 Redis 官方文档。本书的目标是帮你建立心智模型，而非替代操作手册。

---

## 十一、一页纸理解Redis

```text
为什么有Redis？
    ↓
磁盘太慢
    ↓
热点数据放内存
    ↓
Redis出现

Redis如何快？
    ↓
内存
    ↓
高效数据结构
    ↓
IO多路复用
    ↓
单线程执行

数据安全吗？
    ↓
RDB
    ↓
AOF

单机不够？
    ↓
主从复制
    ↓
哨兵
    ↓
Cluster

数据越来越多？
    ↓
16384 Slot
    ↓
分片存储
```

如果你是后端工程师，可以把 Redis 看成一个逐层演化的系统：

```text
HashMap
    ↓
网络化
    ↓
持久化
    ↓
复制
    ↓
高可用
    ↓
分布式
```

这条演化路径，就是 Redis 从第一性原理出发的完整技术主线。掌握这条主线后，再学习缓存穿透、缓存雪崩、分布式锁、延迟队列、排行榜等高级应用，会非常自然。
