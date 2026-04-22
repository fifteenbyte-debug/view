# Disruptor 面试题

## 1. 什么是 Disruptor
Disruptor 是 LMAX 公司开发的一个高性能内存队列框架，单线程能处理每秒 600 万订单。它通过环形数组、无锁设计、内存屏障等技术，极大提升了并发性能。

## 2. 为什么 Disruptor 性能这么高
主要有五个原因：
1. 环形数组结构：预先分配好固定大小的数组，数据循环使用，避免频繁 GC
2. 无锁设计：使用 CAS 操作代替锁，避免线程阻塞和上下文切换
3. 内存屏障：通过写入屏障和读取屏障，保证数据可见性和顺序性
4. 批量处理：消费者可以批量处理多个事件，减少系统调用开销
5. 缓存行填充：解决伪共享问题，提高 CPU 缓存命中率

## 3. 什么是 RingBuffer
RingBuffer 是 Disruptor 的核心数据结构，是一个环形数组。它预先分配固定大小的数组，通过序列号来标识读写位置。数据循环使用，不会真正删除，只是移动序列号。这种设计避免了频繁的内存分配和 GC。

## 4. 什么是伪共享，Disruptor 怎么解决
伪共享是指多个线程修改同一缓存行上的不同变量，虽然逻辑上没有共享，但物理上共享了缓存行，导致缓存失效，性能下降。

Disruptor 通过缓存行填充来解决，在变量前后添加无用字段，让每个变量独占一个缓存行（64 字节），避免伪共享。

## 5. 什么是 Memory Barrier，Disruptor 怎么用
Memory Barrier 是 CPU 或编译器提供的指令，保证内存操作的顺序性和可见性。

Disruptor 在 RingBuffer 的发布和消费过程中使用内存屏障：
1. 写入屏障：生产者写入数据后，发布屏障保证数据对消费者可见
2. 读取屏障：消费者读取数据前，获取屏障保证读到最新数据

## 6. Disruptor 的无锁设计是怎么实现的
Disruptor 使用 CAS（Compare And Swap）操作代替锁。生产者通过 CAS 竞争序列号，成功后才能写入数据。消费者通过 CAS 检查序列号，判断是否有新数据可读。整个过程没有锁竞争，只有自旋等待。

## 7. Sequence 在 Disruptor 中有什么作用
Sequence 是 Disruptor 中的序列号，用于追踪 RingBuffer 的读写进度。每个生产者和消费者都有自己的 Sequence，通过 Sequence 来判断是否可以写入或读取，协调生产消费进度，避免冲突。

## 8. Disruptor 的生产者消费者模型是怎样的
Disruptor 支持多种生产消费模式：
1. 单生产者单消费者：最简单，性能最高
2. 单生产者多消费者：消费者可以串行或并行处理
3. 多生产者单消费者：多个生产者写入，单消费者处理
4. 多生产者多消费者：最复杂，需要协调多个生产者和消费者

## 9. EventHandler 和 WorkHandler 有什么区别
EventHandler 是事件处理器，用于单线程处理事件，每个消费者绑定一个 EventHandler。

WorkHandler 是工作处理器，用于多线程处理事件，多个 WorkHandler 可以组成 WorkerPool，并行消费同一个 RingBuffer。

## 10. WaitStrategy 有哪些策略
Disruptor 提供多种等待策略：
1. Blocking：阻塞等待，使用锁和 Condition，适合低并发场景
2. Sleeping：自旋 + 短暂休眠，CPU 占用适中，适合一般场景
3. Yielding：自旋 + Thread.yield，CPU 占用较高，适合高并发低延迟场景
4. BusySpin：纯自旋，CPU 占用最高，延迟最低，适合极致性能场景

## 11. Disruptor 与 Kafka、RocketMQ 有什么区别
1. 存储位置：Disruptor 是内存队列，Kafka/RocketMQ 是磁盘持久化
2. 数据可靠性：Disruptor 进程重启数据丢失，Kafka/RocketMQ 数据持久化不丢失
3. 吞吐量：Disruptor 单机吞吐量更高，Kafka/RocketMQ 支持分布式扩展
4. 适用场景：Disruptor 适合单机高性能内部通信，Kafka/RocketMQ 适合跨系统消息传递

## 12. Disruptor 适合哪些应用场景
1. 高性能交易系统：如证券交易、订单处理
2. 日志收集：高性能日志聚合
3. 事件驱动架构：内部组件通信
4. 网络框架：如 Netty 事件处理
5. 异步任务处理：高性能任务队列

## 13. Disruptor 怎么保证消息不丢失
Disruptor 本身不持久化，进程崩溃数据会丢失。要保证不丢失需要：
1. 消费者处理完后发送确认
2. 生产者缓存未确认的消息，超时重发
3. 结合外部持久化机制，如写入数据库后再删除

## 14. Disruptor 怎么处理消息积压
Disruptor RingBuffer 大小固定，如果消费者处理慢，生产者会阻塞等待。处理方式：
1. 增大 RingBuffer 容量
2. 增加消费者数量并行处理
3. 消费者批量处理提高效率
4. 使用异步处理解耦

## 15. RingBuffer 大小怎么设置
RingBuffer 大小必须是 2 的 N 次方，如 1024、2048、4096。设置太小会导致频繁阻塞，设置太大会浪费内存。一般根据生产消费速度差和容忍的积压量来设置，建议 1024 到 8192 之间。

## 16. Disruptor 能做分布式消息队列吗
不能。Disruptor 是单机内存队列，不支持跨进程、跨机器通信。分布式场景需要用 Kafka、RocketMQ 等中间件。Disruptor 可以作为这些中间件的内部组件，提高单机性能。

## 17. Disruptor 的依赖怎么引入
Maven 引入：
```xml
<dependency>
    <groupId>com.lmax</groupId>
    <artifactId>disruptor</artifactId>
    <version>3.4.4</version>
</dependency>
```

## 18. Disruptor 的基本使用流程是什么
1. 定义 Event 类：承载业务数据
2. 创建 EventFactory：用于预分配 Event
3. 创建 EventHandler：处理事件逻辑
4. 创建 Disruptor：指定 RingBuffer 大小、生产者类型、等待策略
5. 启动 Disruptor：开始处理事件
6. 发布事件：生产者获取序列号，写入数据，发布事件