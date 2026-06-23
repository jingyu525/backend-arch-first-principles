# 8. 最终一致性

如果说：

```text
Redis
解决的是缓存

Raft
解决的是共识

Kafka
解决的是事件传播
```

那么接下来要学习的：

```text
最终一致性（Eventual Consistency）
```

解决的是：

> 多个系统修改多个数据时，如何保证最终结果正确。

这是整个分布式系统最核心的问题之一。

## 第一性原理：为什么会出现最终一致性

先看单机时代。

### 场景：下单

```text
订单表
库存表
```

用户购买：

```text
商品A
库存=10
```

下单：

```sql
begin;

insert order;

update stock
set count=count-1;

commit;
```

结果：

```text
订单成功
库存减少
```

同时完成。

为什么能做到？

因为：

```text
一个数据库
一个事务
```

数据库保证：

```text
ACID
```

即：

```text
Atomicity
Consistency
Isolation
Durability
```

原子性、一致性、隔离性、持久性。

## 分布式时代发生了什么

现在：

```text
订单服务
库存服务
积分服务
```

分别有自己的数据库：

```text
OrderDB
StockDB
PointDB
```

下单变成：

```text
创建订单
↓
扣库存
↓
加积分
```

问题来了。

订单成功：

```text
OrderDB
```

已经提交。

此时：

```text
库存服务挂了
```

结果：

```text
订单存在

库存未扣减
```

数据不一致。

### 本质原因

第一性原理：

> 一个事务无法跨越多个独立系统。

单机时代：

```text
一个数据库
```

只有一个大脑。

分布式时代：

```text
多个数据库
```

多个大脑。

因此：

```text
全局事务
```

变得极其困难。

## 为什么不用强一致

很多人第一反应：

```text
那就全部成功才提交
```

这就是：

```text
分布式事务
```

例如：

```text
2PC
Two Phase Commit
```

两阶段提交。

流程：

```text
订单服务
库存服务
积分服务
```

全部询问：

```text
准备好了吗？
```

全部回答：

```text
YES
```

才提交。

看起来很好。

问题：

如果：

```text
库存服务
```

卡住：

```text
30秒
```

整个系统：

```text
全部等待
```

吞吐量暴跌。

所以互联网系统发现：

```text
强一致
≈
低性能
```

## 互联网的选择

淘宝

京东

美团

拼多多

大部分场景：

```text
不要立即一致
```

而是：

```text
最终一致
```

什么意思？

允许：

```text
短时间不一致
```

例如：

```text
1秒
5秒
10秒
```

但最终：

```text
必须一致
```

这就是：

```text
Eventual Consistency
```

## 如何做到最终一致

答案：

```text
事件(Event)
```

下单：

```text
订单服务
```

先完成：

```text
Order Created
```

然后：

```text
发送事件
```

到 Kafka：

```json
{
  "event":"OrderCreated",
  "orderId":1001
}
```

库存服务：

```text
监听事件
```

收到：

```text
OrderCreated
```

执行：

```text
扣库存
```

积分服务：

```text
监听事件
```

执行：

```text
加积分
```

结果：

```text
订单
库存
积分
```

逐步一致。

## 新问题：消息丢失

现在又来了。

订单成功：

```text
OrderDB
```

准备发送：

```text
OrderCreated
```

突然：

```text
服务器断电
```

结果：

```text
订单存在

Kafka没有消息
```

库存永远不扣。

一致性再次破坏。

## Outbox Pattern

这是大厂最常见方案。

订单事务：

```sql
begin;

insert order;

insert outbox_event;

commit;
```

一起提交。

变成：

```text
OrderDB

订单
事件
```

同时保存。

之后：

```text
后台任务
```

扫描：

```text
outbox_event
```

发送Kafka。

成功：

```text
标记已发送
```

这样：

```text
订单存在
=
事件一定存在
```

不会丢失。

## 为什么允许重复发送

又出现新问题。

发送Kafka成功。

刚准备更新：

```text
已发送
```

机器断电。

重启后：

```text
再次发送
```

消息重复。

怎么办？

互联网架构经典思想：

```text
宁可重复
不要丢失
```

因此：

```text
At Least Once
```

至少一次投递。

## 幂等性（Idempotent）

于是消费者必须支持：

```text
重复执行
```

例如：

```text
订单1001
扣库存
```

第一次：

```text
成功
```

第二次：

```text
发现已处理
```

直接忽略。

结果：

```text
库存只扣一次
```

这叫：

```text
幂等性
```

## Saga模式

再进一步。

场景：

```text
订单
库存
支付
物流
```

执行：

```text
订单成功
库存成功
支付失败
```

怎么办？

Saga思想：

```text
每一步
都有补偿动作
```

例如：

```text
创建订单
```

补偿：

```text
取消订单
```

例如：

```text
扣库存
```

补偿：

```text
恢复库存
```

如果：

```text
支付失败
```

自动执行：

```text
恢复库存
取消订单
```

最终恢复一致。

## 一页纸理解最终一致性

```text
单机事务
│
├── ACID
└── 强一致

分布式系统
│
├── 多数据库
├── 多服务
└── 无法直接事务

解决方案
│
├── Kafka
├── Event
├── Outbox
├── 幂等
└── Saga

目标
│
├── 短暂不一致
└── 最终一致
```

## 现在你的位置

你已经走完了现代后端架构最重要的一条理论链：

```text
CPU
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
```

接下来有两条路线：

### 路线A（架构师主线）

```text
最终一致性
↓
分布式事务
↓
Saga
↓
TCC
↓
微服务架构
↓
Service Mesh
↓
Kubernetes
```

### 路线B（大厂基础设施主线）

```text
最终一致性
↓
Kafka源码
↓
存储引擎
↓
LSM Tree
↓
RocksDB
↓
TiKV
↓
分布式数据库
```

更推荐先走路线A，因为这条线更接近业务架构设计，也是大多数互联网公司高级工程师、架构师面试和实际工作的核心内容。
