## 大数据时代

大数据关键技术:
- 数据是分布式的
- 应用向数据靠拢, 而不是数据向应用靠拢
- 数据在本地节点处理
- 序列化读而不是随机读

大数据编程模型:
- 大规模并行处理数据库系统(Massively Parallel Processing Database System)
- 内存数据库系统(In-Memory Database System)
- MapReduce模型系统
- 块同步并行处理系统(Bulk Synchronous Parallel System)

大数据的特性:
- 容量(Volumn)
- 速度(Velocity)
- 变化(Variety)

## Hadoop 概念

MapReduce模型:
![MapReduce模型](attachment/img/1/mapreduce-model.png)

### Hadoop 1.x 组件
- NameNode: 保存存储在HDFS文件的元数据信息, 比如DataNode包含哪些Block等. NameNode元数据信息保存在内存中. 如果是Hadoop系统启动的话, NameNode从image文件中读取文件的元数据信息, 并合并在启动过程中的变化日志(edit log) . 在Hadoop1.x中, NameNode存在单点故障,但到了YARN中, 做了Replica HA. 

![NameNode文件](attachment/img/1/namenode-files.png)

- Secondary NameNode: 并不是NameNode的备份. 只是周期性的合并edit log到image中. 其步骤如下:
	- 要求主节点生成一个新的edits文件,文件名为edits.new
	- 从主节点获取fsimage文件和edits文件
	- 合并fsimage文件和edits文件到一个新的fsimage文件
	- 传递给NameNode用于替换原先的fsimage文件. 并将edits.new文件替换为edits文件
	- 更新fstime文件,记录checkpoint操作

- DataNode: 存放数据Block

- JobTracker: 管理和执行任务(Job). 包括任务调度,task和node的执行检查,失败任务重新调度等等 

- TaskTracker: 运行在DataNode上, 用于启动和管理每个任务, 并与JobTracker通信,告知任务运行情况. TaskTracker上会配置Slot,用于任务资源分配. 一个新的任务TaskTracker会启动一个JVM用于执行

上述组件中, NameNode, Secondary NameNode和JobTracker是master node, DataNode和TaskTracker是slave node

### Block
HDFS中, Block是最小的存储单位. 典型值是64M或128M(当然, 此值也可配置. 甚至可依据每个文件进行配置). 如果文件大小小于Block大小, 则Block中剩余的空间并不会被浪费. Block存放在DataNode中,并默认复制3块(防止磁盘崩溃或不可读). 在HDFS系统中, 第一块放入本地机架(Rack)中, 第二块和第三块放在本机框不同机架上

![HDFS数据复制](attachment/img/1/data-replica.png)

HDFS系统适用于一次写入, 多次读出的情况.

HDFS适用于存放大文件的一个例证为: NameNode需要存储Block的元数据信息. 对于1GB的文件来说. 如果block大小为64M, 则存放这个文件供需要 *1024/64x3=48* 块. 假设每个block元数据为100个字节. 则NameNode共需要 *48x100=4.8M* 内存来存储数据. 但如果每个块为1M, 则NameNode需要 *1024/1x3x100=300M* 内存来存储数据.  

### HDFS 写
![HDFS写](attachment/img/1/hdfs-write.png)

上述步骤三需要注意: 
- 当第一个DataNode收到数据包(packet)的时候并写入本地磁盘后, 它就开始往第二个DataNode复制发送数据了; 同样, 当第二个DataNode收到数据包并存入本地磁盘后, 就开始往第三个DataNode发送数据了.
- 每个DataNode都对前一个DataNode发送数据包的ACK消息. 第一个DataNode最终会对Client Node发送ACK消息. Client Node收到ACK消息后, 认为数据在DataNode复制完成, 向NameNode发最终ACK消息
- 如果有任意一个DataNode数据保存失败,则pipeline关闭. 但数据仍会留在剩余的DataNode中. NameNode会得知数据没有完全复制成功并会重新复制数据到一个新的DataNode中. 
- 每个block都会计算checksum来保证数据的完整性.checksum会保存在HDFS中的一个单独的隐藏文件中.

### HDFS 读
![HDFS读](attachment/img/1/hdfs-read.png)

### HDFS 删除
hadoop中数据删除会将删除文件保存到 /trash 目录中, 并被保留一段时间. 在这段时间内, 数据可以被恢复.  


### YARN 组件
![YARN架构](attachment/img/1/yarn-archetecture.png)

- Container: Container代表一个计算单元. 类似于一个Task. Container和node的区别在于: 一个Node可运行多个Container,且一个Container不能跨Node边界

- NodeManager: NodeManager运行在集群中的单个Node上,是个slave节点.它从ResourceManager接收请求并分配Container给应用, 并向ResourceManager汇报使用情况. 当其启动时, 其向ResourceManager汇报其拥有的资源, 编译ResourceManger资源统一管理和分配

- ResourceManager: 这是主要的调度器, 负责资源的优化使用

- ApplicationMaster: 这是MapReduce-1和YARN主要区别的一个组件. 它和ResourceManger协商分配资源并从NodeManager获取资源来执行任务.

### MapReduce-1和YARN的区别
- MapReduce-1中, JobTracker干了太多的事, 它既要协调资源调用,又要监控任务执行情况,在YARN中, JobTracker被分解为ResourceManager和ApplicationMaster
- MapReduce-1只能执行MapReduce任务, YARN可执行更加通用的任务.

![YARN工作流程](attachment/img/1/yarn-work-flow-1.png)
![YARN工作流程](attachment/img/1/yarn-work-flow-2.png)