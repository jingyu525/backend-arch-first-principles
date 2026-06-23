# 7. Kafka

到这里你已经掌握了一条非常重要的主线：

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
```

这条主线解决的是：

```text
状态（State）如何存储
```

但是互联网系统还有另一类问题：

## 第一性原理：为什么需要Kafka

先看一个最简单的系统。

电商下单：

```text
用户下单
    ↓
订单服务
    ↓
MySQL
```

很简单。

后来业务增长。

下单后需要：

```text
扣库存
发优惠券
发送短信
增加积分
风控审核
生成物流单
数据分析
```

变成：

```text
             库存服务
                  ↑
                  │
用户 → 订单服务 ───┼──→ 积分服务
                  │
                  ├──→ 短信服务
                  │
                  ├──→ 优惠券服务
                  │
                  └──→ 风控服务
```

订单服务变成：

```java
createOrder();

deductStock();

sendSms();

addPoint();

sendCoupon();

riskControl();
```

问题出现。

如果：

```text
短信服务挂了
```

那么：

```text
整个下单失败
```

### 问题的本质

很多人认为：

```text
服务调用太多
```

其实不是。

第一性原理：

> 一个系统不应该直接控制另一个系统。

因为：

```text
耦合(Coupling)
```

产生了。

订单服务实际上只关心：

```text
订单已创建
```

这个事实。

它不应该关心：

```text
谁发短信
谁发优惠券
谁加积分
```

于是出现一种思想：

```text
Event（事件）
```

## 事件驱动思想

订单服务：

```text
创建订单成功
```

之后：

```text
发布一个事件
```

例如：

```json
{
  "event":"OrderCreated",
  "orderId":"1001"
}
```

订单服务到此结束。

谁关心这个事件？

```text
库存服务
积分服务
短信服务
优惠券服务
```

自己处理。

变成：

```text
                 Kafka

                   ▲
                   │

订单服务 ──────────┘

      │
      │
      ▼

 ┌──────────────┐
 │ OrderCreated │
 └──────────────┘

      ▲
      ▲
      ▲

库存服务
积分服务
短信服务
```

系统突然松耦合了。

## Kafka到底是什么

一句话：

```text
超高性能事件总线
```

或者：

```text
分布式日志系统
```

很多人第一次学Kafka：

```text
Topic
Partition
Broker
Consumer
```

记不住。

因为没有抓住本质。

Kafka本质：

```text
超大号追加日志文件
```

例如：

```text
订单创建
订单支付
订单取消
```

不断追加：

```text
Event1
Event2
Event3
Event4
...
```

像这样：

```text
┌──────────────────┐
│ Event1           │
│ Event2           │
│ Event3           │
│ Event4           │
└──────────────────┘
```

永远向后写。

不修改。

不删除。

这叫：

```text
Append Only Log
```

追加日志。

## 为什么Kafka快

回到第一性原理。

传统数据库：

```text
随机读
随机写
随机更新
随机删除
```

磁盘不断跳转。

Kafka：

```text
顺序写
顺序写
顺序写
```

磁盘最喜欢：

```text
连续写
```

因此：

```text
Kafka吞吐量极高
```

## Topic是什么

Topic不是表。

不要理解成MySQL表。

更准确：

```text
日志分类
```

例如：

```text
OrderTopic
PaymentTopic
UserTopic
```

订单事件：

```text
OrderCreated
OrderPaid
OrderCanceled
```

进入：

```text
OrderTopic
```

## Partition是什么

假设：

```text
一天100亿订单
```

> **💡 教学假设**：一天 100 亿订单为极端规模示例，用于说明 Partition 分片的必要性。

一个日志文件扛不住。

怎么办？

Redis告诉过我们：

```text
单机不够
↓
分片
```

Kafka一样。

一个Topic：

```text
OrderTopic
```

拆成：

```text
Partition0
Partition1
Partition2
Partition3
```

结构：

```text
OrderTopic

├── P0
├── P1
├── P2
└── P3
```

订单：

```text
order1
```

进入：

```text
P0
```

订单：

```text
order2
```

进入：

```text
P3
```

本质：

```text
水平扩展
```

## Consumer Group是什么

再思考。

如果：

```text
短信服务
```

处理速度：

```text
100条/秒
```

订单：

```text
100万条/秒
```

> **💡 教学假设**：100 万条/秒为示例吞吐量，用于说明 Consumer Group 并行消费的必要性。

处理不过来。

增加机器：

```text
Sms1
Sms2
Sms3
```

共同消费：

```text
OrderTopic
```

这就是：

```text
Consumer Group
```

本质：

```text
并行消费
```

## Kafka与Etcd区别

这是架构师面试经典题。

Etcd：

```text
存状态
```

例如：

```text
库存=100
```

当前状态。

Kafka：

```text
存事件
```

例如：

```text
库存从101变100
```

变化过程。

一句话：

```text
Etcd保存真相

Kafka保存历史
```

## 为什么Kafka改变了架构

传统：

```text
订单服务
 ↓
库存服务
 ↓
短信服务
 ↓
积分服务
```

同步调用。

Kafka之后：

```text
订单服务
    ↓
 Kafka
 ↓  ↓  ↓
库存
短信
积分
```

系统解耦。

这就是：

```text
EDA
```

Event Driven Architecture

事件驱动架构。

## Kafka之后的新问题

看到这里。

新的问题又出现。

订单服务：

```text
订单创建成功
```

发送：

```text
OrderCreated
```

到Kafka。

突然：

```text
Kafka挂了
```

订单已经写MySQL。

事件没发送。

出现：

```text
数据不一致
```

于是进入下一阶段：

```text
最终一致性
```

## 架构演化主线

你会发现整个架构世界其实只有一条线：

```text
单机
 ↓
数据库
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
分布式事务
 ↓
微服务
 ↓
Kubernetes
```

## 下一站（最关键的一站）

接下来必须学习：

```text
最终一致性
```

因为：

```text
Etcd
解决状态一致

Kafka
解决事件传播

最终一致性
解决状态和事件如何统一
```

而：

- 电商订单
- 支付系统
- 银行转账
- 库存扣减
- 消息通知

本质上都是在解决：

```text
多个系统之间如何最终达成一致
```

这也是从高级工程师走向架构师最重要的一道门槛。
