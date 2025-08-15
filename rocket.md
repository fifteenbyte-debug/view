## NameServer的作用是什么
NameServer是一个Broker与Topic路由的注册中心，支持Broker的动态注册与发现。
> 主要包括两个功能：
>1. Broker管理：接受Broker集群的注册信息并且保存下来作为路由信息的基本数据；提供心跳检测机制，检查Broker是否还存活。
>2. 路由信息管理：每个NameServer中都保存着Broker集群的整个路由信息和队列信息。Producer和Consumer通过NameServer可以获取整个Broker集群的路由信息，然后进行消息的投递和消费。

## Producer和NameServer的路由注册
1. NameServer通常也是以集群的方式部署，不过，NameServer是无状态的，NameServer集群中的各个节点间是无差异的，各节点间相互不进行信息通讯。那各节点中的数据是不同步的，在Broker节点启动时，轮询NameServer列表，与每个NameServer节点建立长连接，发起注册请求。在
NameServer内部维护着⼀个Broker列表，用来动态存储Broker的信息。
2. Broker节点为了证明自己是活着的，为了维护与NameServer间的长连接，会将最新的信息以心跳包的
方式上报给NameServer，每30秒发送一次心跳。
3. 这个NameServer的设计有一个缺点，就是NameServer并不能随便扩容。因为，若Broker不重新配置，新增的NameServer对于Broker来说是不可见的，其不会向这个NameServer进行注册。

## Consumer和NameServer的路由发现
1. RocketMQ的路由发现采用的是Pull模型。当Topic路由信息出现变化时，NameServer不会主动推送给客户端，而是客户端定时拉取主题最新的路由。默认客户端每30秒会拉取一次最新的路由。
2. 客户端在配置时必须要写上NameServer集群的地址，客户端首先会生产一个随机数，然后再与NameServer节点数量取模，此时得到的就是所要连接的节点索引，然后就会进行连接。如果连接失败，则会采用随机策略，逐个尝试着去连接其它节
点。也就是说Consumer和NameServer的连接首先采用的是随机策略进行的选择，失败后采用的是轮询策略。

## Broker的作用是什么
Broker充当着消息中转角色，负责存储消息、转发消息。Broker在RocketMQ系统中负责接收并存储从生产者发送来的消息，同时为消费者的拉取请求作准备。Broker同时也存储着消息相关的元数据，包括
消费者组消费进度偏移offset、主题、队列等。

## 说一下Broker的模块都有哪些
1. Remoting Module：整个Broker的实体，负责处理来自clients端的请求。而这个Broker实体则由以下模块构成。
2. Client Manager：客户端管理器。负责接收、解析客户端(Producer/Consumer)请求，管理客户端。例如，维护Consumer的Topic订阅信息
3. Store Service：存储服务。提供方便简单的API接口，处理消息存储到物理硬盘和消息查询功能。
4. HA Service：高可用服务，提供Master Broker 和 Slave Broker之间的数据同步功能。
5. Index Service：索引服务。根据特定的Message key，对投递到Broker的消息进行索引服务，同时也提供根据Message Key对消息进行快速查询的功能。

## 说一下Broker的集群
Broker节点集群是一个主从集群，即集群中具有Master与Slave两种角色。Master负责处理读写操作请求，Slave负责对Master中的数据进行备份。当Master挂掉了，Slave则会自动切换为Master去工作。所
以这个Broker集群是主备集群。一个Master可以包含多个Slave，但一个Slave只能隶属于一个Master。Master与Slave 的对应关系是通过指定相同的BrokerName、不同的BrokerId 来确定的。每个Broker与NameServer集群中的所有节点建立长连接，定时注册Topic信
息到所有NameServer。 


## 说一下RocketMQ的工作流程
1. 启动NameServer，NameServer启动后开始监听端口，等待Broker、Producer、Consumer连接。
2. 启动Broker时，Broker会与所有的NameServer建立并保持长连接，然后每30秒向NameServer定时发送心跳包。
3. 发送消息前，可以先创建Topic，创建Topic时需要指定该Topic要存储在哪些Broker上，当然，在创建Topic时也会将Topic与Broker的关系写入到NameServer中。不过，这步是可选的，也可以在发送消息时自动创建Topic。
4. Producer发送消息，启动时先跟NameServer集群中的其中一台建立长连接，并从NameServer中获取路由信息，即当前发送的Topic消息的Queue与Broker的地址（IP+Port）的映射关系。然后根据算法
策略从队选择一个Queue，与队列所在的Broker建立长连接从而向Broker发消息。当然，在获取到路由信息后，Producer会首先将路由信息缓存到本地，再每30秒从NameServer更新一次路由信息。
5. Consumer跟Producer类似，跟其中一台NameServer建立长连接，获取其所订阅Topic的路由信息，然后根据算法策略从路由信息中获取到其所要消费的Queue，然后直接跟Broker建立长连接，开始消费其中的消息。Consumer在获取到路由信息后，同样也会每30秒从NameServer更新一次路由信息。不过
不同于Producer的是，Consumer还会向Broker发送心跳，以确保Broker的存活状态。

## Topic的创建模式
手动创建Topic时，有两种模式：
>1. 集群模式：该模式下创建的Topic在该集群中，所有Broker中的Queue数量是相同的。
>2. Broker模式：该模式下创建的Topic在该集群中，每个Broker中的Queue数量可以不同。

自动创建Topic时，默认采用的是Broker模式，会为每个Broker默认创建4个Queue

## 说一下RocketMQ的读写队列
1. 从物理上来讲，读/写队列是同一个队列。读/写队列是逻辑上进行区分的概念。一般情况下，读/写队列数量是相同的。
2. 但是也是可以设置读写队列不同，比如，创建Topic时设置的写队列数量为8，读队列数量为4，此时系统会创建8个Queue，Producer会将消息写入到这8个队列，但Consumer只会消费前4个队列中的消息，
后4个队列中的消息是不会被消费到的。
3. 在比如，创建Topic时设置的写队列数量为4，读队列数量为8，此时系统会创建8个Queue。Producer会将消息写入到前4个队列，但Consumer会消费8个队列中的数据。但是后4个队列中是没有消息的。

## 为什么读写队列可以设置的不同，这样设计的意义是什么
其这样设计的目的是为了，方便Topic的Queue的缩容.例如，原来创建的Topic中包含16个Queue，如何能够使其Queue缩容为8个，还不会丢失消息？可以动态修改写队列数量为8，读队列数量不变。此时新的消息只能写入到前8个队列，而消费都消费的却是
16个队列中的数据。当发现后8个Queue中的消息消费完毕后，就可以再将读队列数量动态设置为8。整个缩容过程，没有丢失任何消息。

## perm的作用是什么
perm用于设置对当前创建Topic的操作权限：2表示只写，4表示只读，6表示读写

## 说一下Broker的主从的复制策略
1. 同步复制：消息写入master后，master会等待slave同步数据成功后才向producer返回成功ACK
2. 异步复制：消息写入master后，master立即向producer返回成功ACK，无需等待slave同步数据成功。异步复制策略会降低系统的写入延迟，RT变小，提高了系统的吞吐量。
但是异步复制有一个缺点就是当master宕机后slave能够自动切换为master。不过由于slave从master的同步具有短暂的延迟（毫秒级），所以当master宕机后，这种异步复制方式可能会存在少量消息的丢失问题。

## 说一下Broker的同步双写
指的是消息写入master成功后，master会等待slave同步数据成功后才向producer返回成功ACK，即master与slave都要写入成功后才会返回成功ACK，这就是双写。
这个模式与异步复制模式相比，优点是消息的安全性更高，不存在消息丢失的情况。但单个消息的RT略高，从而导致性能要略低（大约低10%）。

## 说一下Broker的刷盘策略
1. 同步刷盘：当消息持久化到broker的磁盘后才算是消息写入成功。
2. 异步刷盘：当消息写入到broker的内存后即表示消息写入成功，不需要等待消息持久化到磁盘。异步刷盘策略会降低系统的写入延迟，RT变小，提高了系统的吞吐量。
消息写入到Broker的内存，一般是写入到了PageCache。对于异步刷盘策略，消息会写入到PageCache后立即返回成功ACK。但并不会立即做落盘操作，而是当PageCache到达一定量时会自动进行落盘。
异步刷盘策略有一个缺点就是，当消息写入到了PageCache，但是还没有刷盘到磁盘，这个时候，服务器宕机了，这部分数据就丢失了。

## 消息的生产过程
1. Producer发送消息之前，会先向NameServer发出获取消息Topic的路由信息的请求
2. NameServer返回该Topic的路由表及Broker列表
3. Producer根据代码中指定的Queue选择策略，从Queue列表中选出一个队列，用于后续存储消息
4. Producer对消息做一些特殊处理，例如，消息本身超过4M，则会对其进行压缩
5. Producer向选择出的Queue所在的Broker发出RPC请求，将消息发送到选择出的Queue

## 路由表包含什么
实际是一个Map，key为Topic名称，value是一个QueueData实例列表。QueueData并不是一个Queue对应一个QueueData，而是一个Broker中该Topic的所有Queue对应一个QueueData。即，只要涉及到该Topic的Broker，一个Broker对应一个QueueData。QueueData中
包含brokerName。简单来说，路由表的key为Topic名称，value则为所有涉及该Topic的BrokerName列表。

## broker列表中包含什么
实际是一个Map。key为brokerName，value为BrokerData。这个设计不是一个Broker对应一个BrokerData实例，一套brokerName名称相同的Master-Slave小集群对应一个
BrokerData。BrokerData中包含brokerName及一个map。该map的key为brokerId，value为该broker对应的地址。brokerId为0表示该broker为Master，非0表示Slave。

## Queue选择算法
对于无序消息，其Queue选择算法，也就是消息投递算法，常见的有两种：
>1. 轮询算法:默认选择算法。该算法保证了每个Queue中可以均匀的获取到消息。这个算法存在一个问题：由于某些原因，在某些Broker上的Queue可能投递延迟较严重。从而导致
    Producer的缓存队列中出现较大的消息积压，影响消息的投递性能。
>2. 最小投递延迟算法：该算法会统计每次消息投递的时间延迟，然后根据统计出的结果将消息投递到时间延迟最小的Queue。 如果延迟相同，则采用轮询算法投递。该算法可以有效提升消息的投递性能。
这个算法也存在一个问题：消息在Queue上的分配不均匀。投递延迟小的Queue其可能会存在大量的消息。而对该Queue的消费者压力会增大，降低消息的消费能力，可能会导致MQ中消息的堆积。

## broker的消息存储在哪里
RocketMQ中的消息存储在本地文件系统中，这些相关文件默认在当前用户主目录下的store目录中。这个目录下面包含的文件包括
1. abort：该文件在Broker启动后会自动创建，正常关闭Broker，该文件会自动消失。若在没有启动Broker的情况下，发现这个文件是存在的，则说明之前Broker的关闭是非正常关闭。
2. checkpoint：其中存储着commitlog、consumequeue、index文件的最后刷盘时间戳
3. commitlog：其中存放着commitlog文件，而消息是写在commitlog文件中的
4. config：存放着Broker运行期间的一些配置数据
5. consumequeue：其中存放着consumequeue文件，队列就存放在这个目录中
6. index：其中存放着消息索引文件indexFile
7. lock：运行期间使用到的全局资源锁

## 说一下commitlog文件
1. commitlog目录中存放着很多的mappedFile文件，当前Broker中的所有消息都是落盘到这些mappedFile文件中的。mappedFile文件大小 小于等于1G，文件名由20位十进制数构成，表示当前文件的第一条消息的起始位移偏移量。
2. 需要注意的是，一个Broker中仅包含一个commitlog目录，所有的mappedFile文件都是存放在该目录中的。即无论当前Broker中存放着多少Topic的消息，这些消息都是被顺序写入到了mappedFile文件中的。也就是说，这些消息在Broker中存放时并没有被按照Topic进行分类存放。

## 说一下mappedFile
mappedFile文件是顺序读写的文件，所以访问效率很高。mappedFile文件内容由一个个的消息单元构成。每个消息单元中包含消息总长度、消息的物理位置、消息体内容Body、消息体长度、消息主题、Topic长度、消息所在的队列QueueId、消
息在Queue中存储的偏移量等内容。

## 说一下consumequeue
1. 为了提高效率，会为每个Topic在~/store/consumequeue中创建一个目录，目录名为Topic名称。在该Topic目录下，会再为每个该Topic的Queue建立一个目录，目录名为queueId。每个目录中存放着若干
consumequeue文件，consumequeue文件是commitlog的索引文件，可以根据consumequeue定位到具体的消息。
2. consumequeue文件名也由20位数字构成，表示当前文件的第一个索引条目的起始位移偏移量。与mappedFile文件名不同的是，其后续文件名是固定的。因为consumequeue文件大小是固定不变的。
3. 每个consumequeue文件可以包含30w个索引条目，每个索引条目包含了三个消息重要属性：消息在mappedFile文件中的偏移量CommitLog Offset、消息长度、消息Tag的hashcode值。这三个属性占20
个字节，所以每个文件的大小是固定的30w * 20字节。一个consumequeue文件中所有消息的Topic一定是相同的。但每条消息的Tag可能是不同的

## broker消息的写入过程
1. Broker根据queueId，获取到该消息对应索引条目要在consumequeue目录中的写入偏移量，即QueueOffset
2. 将queueId、queueOffset等数据，与消息一起封装为消息单元
3. 将消息单元写入到commitlog，同时，形成消息索引条目，将消息索引条目分发到相应的consumequeue

## 消息拉取的过程
1. Consumer获取到其要消费消息所在Queue的已经消费消息偏移量offset，计算出其要消费消息的消息offset。也就是已经消费消息偏移量offset+1
2. Consumer向Broker发送拉取请求，其中会包含其要拉取消息的Queue、消息offset及消息Tag。
3. Broker计算在该consumequeue中的queueOffset。queueOffset = 消息offset * 20字节
4. 从该queueOffset处开始向后查找第一个指定Tag的索引条目。
5. 解析该索引条目的前8个字节，即可定位到该消息在commitlog中的commitlog offset
6. 从对应commitlog offset中读取消息单元，并发送给Consumer

## RocketMQ中，无论是消息本身还是消息索引，都是存储在磁盘上的。其不会影响消息的消费吗？
1. 首先，RocketMQ对文件的读写操作是通过mmap零拷贝进行的，将对文件的操作转化为直接对内存地址进行操作，从而极大地提高了文件的读写效率。
2. 其次，consumequeue中的数据是顺序存放的，还引入了PageCache的预读取机制，使得对consumequeue文件的读取几乎接近于内存读取，即使在有消息堆积情况下也不会影响性能。
3. RocketMQ中可能会影响性能的是对commitlog文件的读取。因为对commitlog文件来说，读取消息时会产生大量的随机访问，而随机访问会严重影响性能。不过，如果选择合适的系统IO调度算法，随机读的性能也会有所提升。

## 说一下PageCache机制
PageCache机制，页缓存机制，是OS对文件的缓存机制，用于加速对文件的读写操作。一般来说，程序对文件进行顺序读写的速度几乎接近于内存读写速度。
>1. 写操作：OS会先将数据写入到PageCache中，随后会以异步方式由pdflush（page dirty flush)内核线程将Cache中的数据刷盘到物理磁盘
>2. 读操作：若用户要读取数据，其首先会从PageCache中读取，若没有命中，则OS在从物理磁盘上加载该数据到PageCache的同时，也会顺序对其相邻数据块中的数据进行预读取。

## rocketmq和kafka的对比
RocketMQ的很多思想来源于Kafka，其中commitlog与consumequeue就是。RocketMQ中的commitlog目录与consumequeue的结合就类似于Kafka中的partition分区目录。
mappedFile文件就类似于Kafka中的segment段。
>1. Kafka中的Topic的消息被分割为一个或多个partition。partition是一个物理概念，对应到系统上就是topic目录下的一个或多个目录。每个partition中包含的文件称为segment，是具体存放消息
的文件。
>2. Kafka中消息存放的目录结构是：topic目录下有partition目录，partition目录下有segment文件
>3. Kafka中没有二级分类标签Tag这个概念
>4. Kafka中无需索引文件。因为生产者是将消息直接写在了partition中的，消费者也是直接从partition中读取数据的

## 说一下indexFile
除了通过通常的指定Topic进行消息消费外，RocketMQ还提供了根据key进行消息查询的功能。该查询是通过store目录中的index子目录中的indexFile进行索引实现的快速查询。当然，这个indexFile中的索
引数据是在包含了key的消息被发送到Broker时写入的。如果消息中没有包含key，则不会写入。

## indexFile的文件名为当前文件被创建时的时间戳。这个时间戳有什么用处呢？
根据业务key进行查询时，查询条件除了key之外，还需要指定一个要查询的时间戳，表示要查询不大于该时间戳的最新的消息，即查询指定时间戳之前存储的最新消息。这个时间戳文件名可以简化查询，提高查询效率。

## indexFile文件是什么时候创建的
1. 当第一条带key的消息发送来后，系统发现没有indexFile，此时会创建第一个indexFile文件
2. 当一个indexFile中挂载的index索引单元数量超出2000w个时，会创建新的indexFile。当带key的消息发送到来后，系统会找到最新的indexFile，并从其indexHeader的最后4字节中读取到
indexCount。若indexCount >= 2000w时，会创建新的indexFile。

## 消费模式都有哪些
1. 广播消费模式下，相同Consumer Group的每个Consumer实例都接收同一个Topic的全量消息。也就是说每条消息都会被发送到Consumer Group中的每个Consumer。
2. 集群消费模式下，相同Consumer Group的每个Consumer实例平均分摊同一个Topic的消息。也就是说每条消息只会被发送到Consumer Group中的某个Consumer。

## 不同的消费模式消息保存进度有什么区别
1. 广播模式：消费进度保存在consumer端。因为广播模式下consumer group中每个consumer都会
消费所有消息，但它们的消费进度是不同。所以consumer各自保存各自的消费进度。
2. 集群模式：消费进度保存在broker中。consumer group中的所有consumer共同消费同一个Topic中的消息，同一条消息只会被消费一次。消费进度会参与到了消费的负载均衡中，所以消费进度是
需要共享的。下图是broker中存放的各个Topic的各个Queue的消费进度。

## 什么是Rebalance机制
1. Rebalance就是 再均衡的意思，指的是，将⼀个Topic下的多个Queue在同⼀个Consumer Group中的多个Consumer间进行重新分配的过程。
Rebalance机制的本意是为了提升消息的并行消费能力。例如，⼀个Topic下5个队列，在只有1个消费者的情况下，这个消费者将负责消费这5个队列的消息。如果此时我们增加⼀个消费者，那么就可以给
其中⼀个消费者分配2个队列，给另⼀个分配3个队列，从而提升消息的并行消费能力。
2. 由于⼀个队列最多分配给⼀个消费者，因此当某个消费者组下的消费者实例数量大于队列的数量时，多余的消费者实例将分配不到任何队列。
3. Rebalance的在提升消费能力的同时，也带来一些问题： 
>1. 消费暂停：在只有一个Consumer时，其负责消费所有队列；在新增了一个Consumer后会触发
Rebalance的发生。此时原Consumer就需要暂停部分队列的消费，等到这些队列分配给新的Consumer
后，这些暂停消费的队列才能继续被消费。
>2. 消费重复：Consumer 在消费新分配给自己的队列时，必须接着之前Consumer 提交的消费进度的offset
继续消费。然而默认情况下，offset是异步提交的，这个异步性导致提交到Broker的offset与Consumer
实际消费的消息并不一致。这个不一致的差值就是可能会重复消费的消息。
>3. 消费突刺：由于Rebalance可能导致重复消费，如果需要重复消费的消息过多，或者因为Rebalance暂停时间过长从而导致积压了部分消息。那么有可能会导致在Rebalance结束之后瞬间需要消费很多消息。

## 什么情况下会产生rebalance
导致Rebalance产生的原因，无非就两个：消费者所订阅Topic的Queue数量发生变化，或消费者组中消费者的数量发生变化。
1. Queue数量发生变化的场景：
- Broker扩容或缩容
- Broker升级运维
- Broker与NameServer间的网络异常
- Queue扩容或缩容
2. 消费者数量发生变化的场景：
- Consumer Group扩容或缩容
- Consumer升级运维
- Consumer与NameServer间网络异常

## rebalance的过程
在Broker中维护着多个Map集合，这些集合中动态存放着当前Topic中Queue的信息、Consumer Group中Consumer实例的信息。一旦发现消费者所订阅的Queue数量发生变化，或消费者组中消费者的数量
发生变化，立即向Consumer Group中的每个实例发出Rebalance通知。Consumer实例在接收到通知后会采用Queue分配算法自己获取到相应的Queue，即由Consumer实例自主进行Rebalance。

## Queue分配算法包含哪些
1. 平均分配策略：这个算法是要根据avg = QueueCount / ConsumerCount 的计算结果进行分配的。如果能够整除，则按顺序将avg个Queue逐个分配Consumer；如果不能整除，则将多余出的Queue按照Consumer顺序逐个分配。这个算法要先计算好每个Consumer应该分得几个Queue，然后再依次将这些数量的Queue逐个
   分配个Consumer。
2. 环形平均策略：环形平均算法是指，根据消费者的顺序，依次在由queue队列组成的环形图中逐个分配。这个算法不用事先计算每个Consumer需要分配几个Queue，直接一个一个分就行。
3. 一致性hash策略：这个算法会将consumer的hash值作为Node节点存放到hash环上，然后将queue的hash值也放到hash环上，通过顺时针方向，距离queue最近的那个consumer就是该queue要分配的consumer。这个算法会导致消息分配不均匀。
4. 同机房策略：这个算法会根据queue的部署机房位置和consumer的位置，过滤出当前consumer相同机房的queue。然后按照平均分配策略或环形平均策略对同机房queue进行分配。如果没有同机房queue，则按照平均分配策略或环形平均策略对所有queue进行分配。

## 一致性hash算法的优缺点
1. 缺点：两种平均分配策略的分配效率较高，一致性hash策略的较低。因为一致性hash算法较复杂。另外，一致性hash策略分配的结果也很大可能上存在不平均的情况。
2. 优点：可以有效减少由于消费者组扩容或缩容所带来的大量的Rebalance。比较适合Consumer数量变化较频繁的场景。但实际上我们的Consumer数量变化不会很频繁。

## rebalance在rocketmq和kafka中的区别
Kafka中的Rebalance是由Consumer Leader完成的。而RocketMQ中的Rebalance是由每个Consumer自身完成的，Group中不存在Leader。
> 在Kafka中，一旦发现出现了Rebalance条件，Broker会调用Group Coordinator来完成Rebalance。Coordinator是Broker中的一个进程。Coordinator会在Consumer Group中选出一个Group Leader。由
这个Leader根据自己本身组情况完成Partition分区的再分配。这个再分配结果会上报给Coordinator，并由Coordinator同步给Group中的所有Consumer实例。


## 说一下 至少一次原则
RocketMQ有一个原则：每条消息必须要被成功消费一次。Consumer在消费完消息后会向其消费进度记录器提交其消费消息的offset，
offset被成功记录到记录器中，那么这条消费就被成功消费了。

## 那消息一直没被消费岂不是就违反至少一次原则了？？？？

## 什么是消费进度记录器
1. 对于广播消费模式来说，Consumer本身就是消费进度记录器。
2. 对于集群消费模式来说，Broker是消费进度记录器。

## 订阅关系的一致性。 ？？？？为啥？不一样为什么会出现问题
订阅关系的一致性指的是，同一个消费者组（Group ID相同）下所有Consumer实例所订阅的Topic与Tag及对消息的处理逻辑必须完全一致。否则，消息消费的逻辑就会混乱，甚至导致消息丢失。

## 说一下offset的管理
消费进度offset是用来记录每个Queue的不同消费组的消费进度的。根据消费进度记录器的不同，可以分为两种模式：本地模式和远程模式。
>1. offset本地管理模式
>- 当消费模式为广播消费时，offset使用本地模式存储。因为每条消息会被所有的消费者消费，每个消费者管理自己的消费进度，各个消费者之间不存在消费进度的交集。
>- Consumer在广播消费模式下offset相关数据以json的形式持久化到Consumer本地磁盘文件中，默认文件路径为当前用户主目录下的.rocketmq_offsets/${clientId}/${group}/Offsets.json 。其中${clientId}为当前消费者id，默认为ip@DEFAULT；${group}为消费者组名称。
>2. offset远程管理模式
>- 当消费模式为集群消费时，offset使用远程模式管理。因为所有Cosnumer实例对消息采用的是均衡消费，所有Consumer共享Queue的消费进度。
>- Consumer在集群消费模式下offset相关数据以json的形式持久化到Broker磁盘文件中，文件路径为当前用户主目录下的store/config/consumerOffset.json 。
>- Broker启动时会加载这个文件，当发生Rebalance时，新的Consumer会从这个文件的记录中中获取到相应的数据来继续消费。集群模式下offset采用远程管理模式，主要是为了保证Rebalance机制

## 消费者是如何从最开始持续消费消息的
在Consumer启动后，其要消费的第一条消息的起始位置常用的有三种，这三种位置可以通过枚举类型常量设置。这个枚举类型为ConsumeFromWhere。
1. CONSUME_FROM_LAST_OFFSET：从queue的当前最后一条消息开始消费
2. CONSUME_FROM_FIRST_OFFSET：从queue的第一条消息开始消费
3. CONSUME_FROM_TIMESTAMP：从指定的具体时间戳位置的消息开始消费。这个具体时间戳是通过另外一个语句指定的 。
当消费完一批消息后，Consumer会提交其消费进度offset给Broker，Broker在收到消费进度后会将其更新到consumerOffset.json文件中。然后向该Consumer进行ACK， 
而ACK内容中包含三项数据：当前消费队列的最小offset、最大offset、及下次消费的起始offset。

## 说一下重试队列
当rocketMQ对消息的消费出现异常时，会将发生异常的消息的offset提交到Broker中的重试队列。系统在发生消息消费异常时会为当前的topic@group创建一个重试队列，该队列以%RETRY%开头，到达重试时间后进行消费重试。

## 同步提交和异步提交是什么
1. 同步提交：消费者在消费完一批消息后会向broker提交这些消息的offset，然后等待broker的成功响应。若在等待超时之前收到了成功响应，则继续读取下一批消息进行消费（从ACK中获取nextBeginOffset）。若没有收到响应，则会重新提交，直到获取到响应。而在这个等待过程中，消费者是阻塞的。其严重影响了消费者的吞吐量。
2. 异步提交：消费者在消费完一批消息后向broker提交offset，但无需等待Broker的成功响应，可以继续读取并消费下一批消息。这种方式增加了消费者的吞吐量。但需要注意，broker在收到提交的offset后，还是会向消费者进行响应的。可能还没有收到ACK，此时Consumer会从Broker中直接获取nextBeginOffset。

## 什么是消费幂等
当出现消费者对某条消息重复消费的情况时，重复消费的结果与消费一次的结果是相同的，并且多次消费并未对业务系统产生任何负面影响，那么这个消费过程就是消费幂等的。尤其在网络不稳定的情况下，消息很有可能会出现重复发送或重复消费。如果重复的
消息可能会影响业务处理，那么就应该对消息做幂等处理。

## 消息重复的场景有哪些
1. 发送时消息重复：当一条消息已被成功发送到Broker并完成持久化，此时出现了网络闪断，从而导致Broker对Producer应答失败。如果此时Producer意识到消息发送失败并尝试再次发送消息，此时Broker中就可能会出现两条内容相同并且Message ID也相同的消息，那么后续Consumer就一定会消费两次该消息。
2. 消费时消息重复：消息已投递到Consumer并完成业务处理，当Consumer给Broker反馈应答时网络闪断，Broker没有接收到消费成功响应。为了保证消息至少被消费一次的原则，Broker将在网络恢复后再次尝试投递之前已被处理过的消息。此时消费者就会收到与之前处理过的内容相同、Message ID也相同的消息。
3. Rebalance时消息重复：当Consumer Group中的Consumer数量发生变化时，或其订阅的Topic的Queue数量发生变化时，会触发Rebalance，此时Consumer可能会收到曾经被消费过的消息。

## 消息重复的解决方案有哪些
幂等解决方案的设计中涉及到两项要素：幂等令牌和唯一性处理。
1. 幂等令牌：是生产者和消费者两者中的既定协议，通常指具备唯⼀业务标识的字符串。例如，订单号、流水号。一般由Producer随着消息一同发送来的。
2. 唯一性处理：服务端通过采用⼀定的算法策略，保证同⼀个业务逻辑不会被重复执行成功多次。例如，对同一笔订单的多次支付操作，只会成功一次。

## 说一下消息重复的具体解决方案
1. 首先通过缓存去重。在缓存中如果已经存在了某幂等令牌，则说明本次操作是重复性操作；若缓存没有命中，则进入下一步。
2. 在唯一性处理之前，先在数据库中查询幂等令牌作为索引的数据是否存在。若存在，则说明本次操作为重复性操作；若不存在，则进入下一步。
3. 在同一事务中完成三项操作：唯一性处理后，将幂等令牌写入到缓存，并将幂等令牌作为唯一索引的数据写入到DB中。

## 第1步已经判断过是否是重复性操作了，为什么第2步还要再次判断？能够进入第2步，说明已经不是重复操作了，第2次判断是否重复？
不重复。一般缓存中的数据是具有有效期的。缓存中数据的有效期一旦过期，就是发生缓存穿透，使请求直接就到达了DBMS。而且进行两次内存校验是因为缓存效率高，通过缓存就可以过滤掉一大部分数据，避免所有的校验都请求到数据库。

## 以支付场景为例子，说一下解决方案
1. 当支付请求到达后，首先在Redis缓存中却获取key为支付流水号的缓存value。若value不空，则说明本次支付是重复操作，业务系统直接返回调用侧重复支付标识；若value为空，则进入下一步操作
2. 到DBMS中根据支付流水号查询是否存在相应实例。若存在，则说明本次支付是重复操作，业务系统直接返回调用侧重复支付标识；若不存在，则说明本次操作是首次操作，进入下一步完成唯一性处理
3. 完成支付任务，将当前支付流水号作为key，任意字符串作为value，写入到Redis缓存。将当前支付流水号作为主键，与其它相关数据共同写入到数据库中

## 消息堆积与消费延迟的原因
1. 消息处理流程中，如果Consumer的消费速度跟不上Producer的发送速度，MQ中未处理的消息会越来越多（进的多出的少），这部分消息就被称为堆积消息。消息出现堆积进而会造成消息的消费延迟。
2. 消息堆积的主要瓶颈在于客户端的消费能力，而消费能力由消费耗时和消费并发度决定。注意，消费耗时的优先级要高于消费并发度。即在保证了消费耗时的合理性前提下，再考虑消费并发度问题。

## 影响消费耗时的原因有哪些
影响消息处理时长的主要因素是代码逻辑。而代码逻辑中可能会影响处理时长代码主要有两种类型：CPU内部计算型代码和外部I/O操作型代码。通常情况下代码中如果没有复杂的递归和循环的话，内部计算耗时相对外部I/O操作来说几乎可以忽
略。所以外部IO型代码是影响消息处理时长的主要症结所在。外部IO操作型代码举例：
>- 读写外部数据库，例如对远程MySQL的访问
>- 读写外部缓存系统，例如对远程Redis的访问
>- 下游系统调用，例如Dubbo的RPC远程调用，Spring Cloud的对下游系统的Http接口调用

关于下游系统调用逻辑需要进行提前梳理，掌握每个调用操作预期的耗时，这样做是为了能够判断消费逻辑中IO操作的耗时是否合理。通常消息堆积是由于下游系统出现了服务异常或达到了数据库容量限制，导致消费耗时增加。

## 消息并发度说一下
1. 一般情况下，对于普通消息、延时消息、事务消息，消费者端的消费并发度由单个Consumer所包含的线程数量和Consumer Group所包含的Consumer数量共同决定，其值为单个Consumer所包含的线程数量*Consumer Group所包含的Consumer数量。不过，通常需要优先调整单节点的线程数，若单机硬件资源达到了上限，则需要通过横向扩展来提高消费并发度。
2. 对于顺序消息，顺序消息的消费并发度等于Topic的Queue分区数量。
- 全局顺序消息：该类型消息的Topic只有一个Queue分区。其可以保证该Topic的所有消息被顺序消费。为了保证这个全局顺序性，Consumer Group中在同一时刻只能有一个Consumer的一个线程进行消费。所以其并发度为1。
- 分区顺序消息：该类型消息的Topic有多个Queue分区。其仅可以保证该Topic的每个Queue分区中的消息被顺序消费，不能保证整个Topic中消息的顺序消费。为了保证这个分区顺序性，每个Queue分区中的消息在Consumer Group中的同一时刻只能有一个Consumer的一个线程进行消费。所以其并发度为Topic的分区数量。

## 单机线程数线计算
- 最优线程数 = CPU内核数 *（CPU内部逻辑计算耗时 + 外部IO操作耗时）/ CPU内部逻辑计算耗时 = CPU内核数 + CPU内核数 * 外部IO操作耗时/CPU内部逻辑计算耗时
- 注意，该计算出的数值是理想状态下的理论数据，在生产环境中，不建议直接使用。而是根据当前环境，先设置一个比该值小的数值然后观察其压测效果，然后再根据效果逐步调大线程数，直至找到在该环境中性能最佳时的值。

## 如何避免消息堆积和消费延迟的问题
1. 梳理消息的消费耗时：通过压测获取消息的消费耗时，并对耗时较高的操作的代码逻辑进行分析。梳理消息的消费耗时需要关注以下信息：
- 消息消费逻辑的计算复杂度是否过高，代码是否存在无限循环和递归等缺陷
- 消息消费逻辑中的I/O操作是否是必须的，能否用本地缓存等方案规避。
- 消费逻辑中的复杂耗时的操作是否可以做异步化处理。如果可以，是否会造成逻辑错乱。
2. 设置消费并发度：对于消息消费并发度的计算，可以通过以下两步实施：
- 逐步调大单个Consumer节点的线程数，并观测节点的系统指标，得到单个节点最优的消费线程数和消息吞吐量。
- 根据上下游链路的流量峰值计算出需要设置的节点数

## 消息被消费过后会被清理掉吗
1. 不会的，消息是被顺序存储在commitlog文件的，且消息大小不定长，所以消息的清理是不可能以消息为单位进行清理的，而是以commitlog文件为单位进行清理的。否则会急剧下降清理效率，并实现逻辑复杂。
2. commitlog文件存在一个过期时间，默认为72小时，即三天。除了用户手动清理外，在以下情况下也会被自动清理，无论文件中的消息是否被消费过：
- 文件过期，且到达清理时间点（默认为凌晨4点）后，自动清理过期文件
- 文件过期，且磁盘空间占用率已达过期清理警戒线（默认75%）后，无论是否达到清理时间点，都会自动清理过期文件
- 磁盘占用率达到清理警戒线（默认85%）后，开始按照设定好的规则清理文件，无论是否过期。默认会从最老的文件开始清理
- 磁盘占用率达到系统危险警戒线（默认90%）后，Broker将拒绝消息写入

## rocketmq支持几种消息类型
1. 普通消息
2. 顺序消息
3. 延时消息
4. 事务消息

## 消息发送的分类包含什么
1. 同步发送消息：同步发送消息是指，Producer发出⼀条消息后，会在收到MQ返回的ACK之后才发下⼀条消息。该方式的消息可靠性最高，但消息发送效率太低。
2. 异步发送消息：异步发送消息是指，Producer发出消息后无需等待MQ返回ACK，直接发送下⼀条消息。该方式的消息可靠性可以得到保障，消息发送效率也可以。
3. 单向发送消息：单向发送消息是指，Producer仅负责发送消息，不等待、不处理MQ的ACK。该发送方式时MQ也不返回ACK。该方式的消息发送效率最高，但消息可靠性较差。

## 消息发送的状态包含什么
1. 发送成功
2. 刷盘超时。当Broker设置的刷盘策略为同步刷盘时才可能出现这种异常状态。异步刷盘不会出现
3. Slave同步超时。当Broker集群设置的Master-Slave的复制方式为同步复制时才可能出现这种异常状态。异步复制不会出现
4. 没有可用的Slave。当Broker集群设置为Master-Slave的复制方式为同步复制时才可能出现这种异常状态。异步复制不会出现

## 什么是顺序消息
1. 顺序消息指的是，严格按照消息的发送顺序进行消费的消息，先进先出
2. 默认情况下生产者会把消息以轮询方式发送到不同的Queue分区队列；而消费消息时会从多个Queue上拉取消息，这种情况下的发送和消费是不能保证顺序的。如果将消息仅发送到同一个Queue中，消费时也只从这个Queue上拉取消息，就严格保证了消息的顺序性。

## 为什么需要顺序消息
1. 比如说订单，订单中有订单状态。比如说未支付和已支付两种状态吧。如果采用普通消息的方式，那么未支付状态的消息可能被放到了队列A中。已支付状态的消息可能被发送到队列B中。如果消费B队列的消费者可能比消费A队列的消费者快。那么程序就会先读到已支付，再会读到未支付。如果程序没有做幂等处理的话，就可能会有问题。如果想要保证对同一个订单的状态是顺序的，就需要使用顺序消息了。
2. 针对需要有序性的情况，可以对于相同订单号的消息，通过一定的策略，将其放置在一个Queue中，然后消费者再采用一定的策略（例如，一个线程独立处理一个queue，保证处理消息的顺序性），能够保证消费的顺序性。

## 有序性分类有哪些
根据有序范围的不同，RocketMQ可以严格地保证两种消息的有序性：分区有序与全局有序。
1. 全局有序：当发送和消费参与的Queue只有一个时所保证的有序是整个Topic中消息的顺序， 称为全局有序。
2. 分区有序：如果有多个Queue参与，其仅可保证在该Queue分区队列上的消息顺序，则称为分区有序。

## 如何实现Queue的选择？
1. 在定义Producer时我们可以指定消息队列选择器，而这个选择器是我们自己实现了MessageQueueSelector接口定义的。
2. 在定义选择器的选择算法时，一般需要使用选择key。这个选择key可以是消息key也可以是其它数据。但无论谁做选择key，都不能重复，都是唯一的。
3. 一般性的选择算法是，让选择key（或其hash值）与该Topic所包含的Queue的数量取模，其结果即为选择出的Queue的QueueId。

## 什么是延时消息
1. 当消息写入到Broker后，在指定的时长后才可被消费处理的消息，称为延时消息。
2. 延时消息的延迟时长不支持随意时长的延迟，是通过特定的延迟等级来指定的。如果需要自定义的延时等级，可以通过在broker加载的配置中新增如下配置（例如下面增加了1
天这个等级1d）。配置文件在RocketMQ安装目录下的conf目录中。
3. Producer将消息发送到Broker后，Broker会首先将消息写入到commitlog文件，然后需要将其分发到相应的consumequeue。不过，在分发之前，系统会先判断消息中是否带有延时等级。若没有，则直接正
常分发；若有则需要经历一个复杂的过程：
- 修改消息的Topic为SCHEDULE_TOPIC_XXXX
- 根据延时等级，在consumequeue目录中SCHEDULE_TOPIC_XXXX主题下创建出相应的queueId目录与consumequeue文件（如果没有这些目录与文件的话）。
- 修改消息内容，增加投递时间。投递时间 = 消息存储时间 + 延时等级时间。
- 将消息索引写入到SCHEDULE_TOPIC_XXXX主题下相应的consumequeue中
4. Broker内部有⼀个延迟消息服务类ScheuleMessageService，其会消费SCHEDULE_TOPIC_XXXX中的消息，即按照每条消息的投递时间，将延时消息投递到⽬标Topic中。不过，在投递之前会从commitlog
中将原来写入的消息再次读出，并将其原来的延时等级设置为0，即原消息变为了一条不延迟的普通消息。然后再次将消息投递到目标Topic中。

## rocketmq是怎么检测延时消息到期了的
ScheuleMessageService在Broker启动时，会创建并启动一个定时器TImer，用于执行相应的定时任务。系统会根据延时等级的个数，定义相应数量的TimerTask，每个TimerTask负责一个延迟
等级消息的消费与投递。每个TimerTask都会检测相应Queue队列的第一条消息是否到期。若第一条消息未到期，则后面的所有消息更不会到期（消息是按照投递时间排序的）；若第一条消息到期了，则将该消息投递到目标Topic，即消费该消息

## SCHEDULE_TOPIC_XXXX目录中各个延时等级Queue中的消息是如何排序的？
是按照消息投递时间排序的。一个Broker中同一等级的所有延时消息会被写入到consumequeue目录中SCHEDULE_TOPIC_XXXX目录下相同Queue中。即一个Queue中消息投递时间的延迟等
级时间是相同的。那么投递时间就取决于于消息存储时间了。即按照消息被发送到Broker的时间进行排序的。

## 说一下批量发送消息
1. 发送限制：生产者进行消息发送时可以一次发送多条消息，这可以大大提升Producer的发送效率。不过要注意：
- 批量发送的消息必须具有相同的Topic
- 批量发送的消息必须具有相同的刷盘策略
- 批量发送的消息不能是延时消息与事务消息
2. 批量发送大小：默认情况下，一批发送的消息总大小不能超过4MB字节。如果想超出该值，有两种解决方案：
- 将批量消息进行拆分，拆分为若干不大于4M的消息集合分多次批量发送
- 在Producer端与Broker端修改属性。Producer端需要在发送之前设置Producer的maxMessageSize属性。Broker端需要修改其加载的配置文件中的maxMessageSize属性。

## 说一下批量消费消息
Consumer的MessageListenerConcurrently监听接口的consumeMessage()方法的第一个参数为消息列表，但默认情况下每次只能消费一条消息。若要使其一次可以消费多条消息，则可以通过修改
Consumer的consumeMessageBatchMaxSize属性来指定。不过，该值不能超过32。因为默认情况下消费者每次可以拉取的消息最多是32条。若要修改一次拉取的最大值，则可通过修改Consumer的
pullBatchSize属性来指定。

## Consumer的pullBatchSize属性与consumeMessageBatchMaxSize属性是否设置的越大越好
不是。
1. pullBatchSize值设置的越大，Consumer每拉取一次需要的时间就会越长，且在网络上传输出现问题的可能性就越高。若在拉取过程中若出现了问题，那么本批次所有消息都需要全部重新拉取。
2. consumeMessageBatchMaxSize值设置的越大，Consumer的消息并发消费能力越低，且这批被消费的消息具有相同的消费结果。因为consumeMessageBatchMaxSize指定的一批消息只会使用一个线程进行处理，且在处理过程中只要有一个消息处理异常，则这批消息需要全部重新再次消费处理。

## 说一下消息过滤
消息者在进行消息订阅时，除了可以指定要订阅消息的Topic外，还可以对指定Topic中的消息根据指定条件进行过滤，即可以订阅比Topic更加细粒度的消息类型。对于指定Topic消息的过滤有两种过滤方式：Tag过滤与SQL过滤。
1. Tag过滤：通过consumer的subscribe()方法指定要订阅消息的Tag。如果订阅多个Tag的消息，Tag间使用或运算符(双竖线||)连接。
2. SQL过滤：SQL过滤是一种通过特定表达式对事先埋入到消息中的用户属性进行筛选过滤的方式。通过SQL过滤，可以实现对消息的复杂过滤。不过，只有使用PUSH模式的消费者才能使用SQL过滤。
默认情况下Broker没有开启消息的SQL过滤功能，需要在Broker加载的配置文件中配置开启。

## 说一下消息发送重试机制
Producer对发送失败的消息进行重新发送的机制，称为消息发送重试机制，也称为消息重投机制。对于消息重投，需要注意以下几点：
1. 生产者在发送消息时，若采用同步或异步发送方式，发送失败会重试，但oneway消息发送方式发送失败是没有重试机制的
2. 只有普通消息具有发送重试机制，顺序消息是没有的
3. 消息重投机制可以保证消息尽可能发送成功、不丢失，但可能会造成消息重复。消息重复在RocketMQ中是无法避免的问题
4. 消息重复在一般情况下不会发生，当出现消息量大、网络抖动，消息重复就会成为大概率事件
5. 消息发送重试有三种策略可以选择：同步发送失败策略、异步发送失败策略、消息刷盘失败策略

## 说一下消息发送重试的三种策略
1. 同步发送失败策略：对于普通消息，消息发送默认采用round-robin策略来选择所发送到的队列。如果发送失败，默认重试2次。但在重试时是不会选择上次发送失败的Broker，而是选择其它Broker。当然，若只有一个Broker其也只能发送到该Broker，但其会尽量发送到该Broker上的其它Queue。
同时，Broker还具有失败隔离功能，使Producer尽量选择未发生过发送失败的Broker作为目标Broker。其可以保证其它消息尽量不发送到问题Broker，为了提升消息发送效率，降低消息发送耗时。如果超过重试次数，则抛出异常，由Producer去保证消息不丢。
2. 异步发送失败策略：异步发送失败重试时，异步重试不会选择其他broker，仅在同一个broker上做重试，所以该策略无法保证消息不丢。
3. 消息刷盘失败策略：消息刷盘超时（Master或Slave）或slave不可用，默认是不会将消息尝试发送到其他Broker的。不过，对于重要消息可以通过在Broker的配置文件中修改配置来开启。

## 消息消费重试机制
1. 对于顺序消息，当Consumer消费消息失败后，为了保证消息的顺序性，其会自动不断地进行消息重试，直到消费成功。消费重试默认间隔时间为1000毫秒。重试期间应用会出现消息消费被阻塞的情况。由于对顺序消息的重试是无休止的，不间断的，直至消费成功，所以，对于顺序消息的消费，
务必要保证应用能够及时监控并处理消费失败的情况，避免消费被永久性阻塞。注意，顺序消息没有发送失败重试机制，但具有消费失败重试机制
2. 无序消息的消费重试：对于无序消息（普通消息、延时消息、事务消息），当Consumer消费消息失败时，可以通过设置返回状态达到消息重试的效果。不过需要注意，无序消息的重试只对集群消费方式生效，广播消费方式不提供失败重试特性。即对于广播消费，消费失败后，失败消息不再重试，继续消费后续消息。
3. 消费重试次数与间隔：对于无序消息集群消费下的重试消费，每条消息默认最多重试16次，但每次重试的间隔时间是不同的，会逐渐变长。如果重试次数到达上限后仍然消费是吧，则将消息投递到死信队列
4. 对于需要重试消费的消息，并不是Consumer在等待了指定时长后再次去拉取原来的消息进行消费，而是将这些需要重试消费的消息放入到了一个特殊Topic的队列中，而后进行再次消费的。这个特殊的队列就是重试队列。
5. Broker对于重试消息的处理是通过延时消息实现的。先将消息保存到SCHEDULE_TOPIC_XXXX延迟队列中，延迟时间到后，会将消息投递到%RETRY%consumerGroup@consumerGroup重试队列中
6. 集群消费方式下，消息消费失败后若希望消费重试，则需要在消息监听器接口的实现中明确进行如下三种方式之一的配置：
- 方式1：返回ConsumeConcurrentlyStatus.RECONSUME_LATER（推荐）
- 方式2：返回Null
- 方式3：抛出异常
7. 集群消费方式下，消息消费失败后若不希望消费重试，则在捕获到异常后同样也返回与消费成功后的相同的结果，即ConsumeConcurrentlyStatus.CONSUME_SUCCESS，则不进行消费重试。

## 修改过的重试次数，策略会发生改变吗？
1. 若修改值小于16，则按照指定间隔进行重试
2. 若修改值大于16，则超过16次的重试时间间隔均为2小时
3. 对于Consumer Group，若仅修改了一个Consumer的消费重试次数，则会应用到该Group中所有其它Consumer实例。若出现多个Consumer均做了修改的情况，则采用覆盖方式生效。即最后被修改的值会覆盖前面设置的值。

## 说一下死信队列
1. 死信队列：当一条消息初次消费失败，消息队列会自动进行消费重试；达到最大重试次数后，若消费依然失败，则表明消费者在正常情况下无法正确地消费该消息，此时，消息队列不会立刻将消息丢弃，而是将其发送到该消费者对应的特殊队列中。这个队列就是死信队列。，而其中的消息则称为死信消息
2. 死信队列的特征：
- 死信队列对于消费者是不可见的，也就是说死信队列中的消息不会再被消费者正常消费
- 死信存储有效期与正常消息相同，均为 3 天（commitlog文件的过期时间），3 天后会被自动删除
- 死信队列就是一个特殊的Topic，名称为%DLQ%consumerGroup@consumerGroup ，即每个消费者组都有一个死信队列
- 如果⼀个消费者组未产生死信消息，则不会为其创建相应的死信队列

## 死信消息怎么处理
实际上，当⼀条消息进入死信队列，就意味着系统中某些地方出现了问题，从而导致消费者无法正常消费该消息，比如代码中原本就存在Bug。因此，对于死信消息，通常需要开发人员进行特殊处理。最关
键的步骤是要排查可疑因素，解决代码中可能存在的Bug，然后再将原来的死信消息再次进行投递消费。


## 自己实现失败隔离功能，如何来做？
1. Producer中维护某JUC的Map集合，其key是发生失败的时间戳，value为Broker实例。Producer中还维护着一个Set集合，其中存放着所有未发生发送异常的Broker实例。选择目
标Broker是从该Set集合中选择的。再定义一个定时任务，定期从Map集合中将长期未发生发送异常的Broker清理出去，并添加到Set集合。
2. 为Producer中的Broker实例添加一个标识，例如是一个AtomicBoolean属性。只要该Broker上发生过发送异常，就将其置为true。选择目标Broker就是选择该属性值为false的Broker。再定义一个定时任务，定期将Broker的该属性置为false。
3. 为Producer中的Broker实例添加一个标识，例如是一个AtomicLong属性。只要该Broker上发生过发送异常，就使其值增一。选择目标Broker就是选择该属性值最小的Broker。若该值相同，采用轮询方式选择。