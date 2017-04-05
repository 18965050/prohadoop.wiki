## Administration
Hadoop配置文件分为两类:
- *-default.xml: 默认配置文件. 只读, 在jar包中
- *-site.xml: 可自定义, 会覆盖非final的属性

![Hadoop默认配置文件](attachment/img/3/hadoop-default-config-file.png)

![Hadoop特性配置文件](attachment/img/3/hadoop-site-config-file.png)

Hadoop中还有一些以 *-env.sh结尾的脚本, 用于配置环境变量.不同节点对于的环境变量分别为:
![实例环境变量](attachment/img/3/daemon-config-variables.png)

### 配置属性加载顺序
优先级顺序从高到底为:

1. 从JobConf或Job中设定的配置

2. client node的*-site.xml文件配置

3. slave node的*-site.xml文件配置

4. *-default.xml文件配置

注意: 如果配置项设置
```
<final>true</final>
```
则不可被覆盖

### core-site.xml
- hadoop-tmp-dir: 配置其他临时目录的基础目录.默认值为 */tmp/hadoop-${user.name}*
- fs.defaultFS: HDFS访问路径前缀
- io.file.buffer-size: HDFS文件读写的缓冲区大小. 必须是Page Size(Intel x86为4096)的倍数
- io.bytes.per.checksum: 多少个字节进行checksum计算. 默认为512. 注意, 此配置项值不能大于io.file.buffer-size配置值
- io.compression.codecs: 逗号分隔的支持的压缩算法. 默认为org.apache.hadoop.io.compress.DefaultCodec, org.apache.hadoop.io.compress.GzipCodec, org.apapache.hadoop.io.compress.BZip2Codec,org.apache.hadoop.io.compress.DeflateCodec,org.apache.hadoop.io.compress.SnappyCodec

### hdfs-site.xml
- dfs.namenode.name.dir: NameNode对应的本地路径
- dfs.namenode.edits.dir: NameNode edits 文件存放的本地路径
- dfs.namenode.checkpoint.dir: Secondary NameNode存放临时合并前的image路径. 默认为 file://${hadoop.tmp.dir}/dfs/namesecondary
- dfs.namenode.checkpoint.edits.dir: Secondary NameNode存放临时合并前的edits路径. 默认为 dfs.namenode.checkpoint.dir配置值
- dfs.namenode.checkpoint.period: Secondary NameNode两次checkpoint时间间隔. 
- dfs.blocksize:Block大小. 默认值为128M
- dfs.replication: 复制因子. 默认值为3
- dfs.namenode.handler.count: NameNode和DataNode通信的线程数. 默认为10. 但推荐为节点数的10%, 最小为10
- dfs.datanode.du.reserved: DataNode保留空间. 默认为0, 但推荐设置10GB或整个磁盘空间的25%
- dfs.hosts: 允许DataNode连接NameNode的权限定路径名. 如果未设置的话, 所有DataNode都可连接NameNode

### mapred-site.xml
- mapreduce.framework.name: yarn表示使用YARN集群; local表示使用LocalJobRunner
- mapred.child.java.opts: Map或Reduce Task运行的JVM堆大小. 默认为-Xmx200m. 这个值配置的要比mapreduce.map.memory.mb或mapreduce.reduce.memory.mb小, 因为后两个值是ApplicationMaster向ResourceManager要求的值.
- mapreduce.map.memory.mb: Container运行Map Task的JVM堆大小. 默认为1024M
- mapreduce.reduce.memory.mb: Container运行Reduce Task的JVM堆大小. 默认为1024M
- mapreduce.cluster.local.dir: MapReduce在本地存储临时数据文件的路径. 默认值为${hadoop.tmp.dir}/mapred/local
- mapreduce.jobtracker.handler.count: JobTracker和TaskTracker连接线程数.默认值10. 应该配置成slave node总数的4%,最小值为10.
- mapreduce.job.reduce.slowstart.completedmaps:百分之多少的Map任务执行结束后再开始Reduce任务. 默认为0.5, 但推荐值为0.5~0.8之间
- mapreduce.jobtracker.taskscheduler: 任务调度策略的权限定名. 默认为org.apache.hadoop.mapred.JobQueueTaskScheduler.但建议使用Fair Scheduler和Capacity Scheduler
- mapreduce.map.maxattempts:Map任务执行最大尝试次数. 默认值为4
- mapreduce.reduce.maxattempts:Reduce任务执行最大尝试次数. 默认值为4 

### yarn-site.xml
- yarn.resourcemanager.hostname: ResourceManager的主机名
- yarn.resourcemanager.address: ResourceManager的主机名和端口号. 默认值为http://${yarn.resourcemanager.hostname}:8032
- yarn.nodemanager.local-dirs: NodeManager启动Container生成文件存放的本地路径. 多个以逗号分隔. 
- yarn.nodemanager.aux-services: NodeManager执行的辅助服务. 多个以逗号分隔. 默认为空.
- yarn.nodemanager.resource.memory-mb:NodeManger在节点上能获取到的内存大小. 默认为8192
- yarn.nodemanager.vmem-pmem-ratio: 给Container分配物理内存和虚拟内存的比率
- yarn.scheduler.minimum-allocation-mb: 给Container分配的最小内存. 默认为1024
- yarn.scheduler.maximum-allocation-mb: 给Container分配的最大内存. 默认为8192  
- yarn.scheduler.minimum-allocation-vcores:给Container分配的最小CPU核数. 默认为为1
- yarn.scheduler.maximum-allocation-vcores: 给Container分配最大CPU核数. 默认为为32

### Container和Map/Reduce Task的内存分配
![Container和Map/Reduce内存分配](attachment/img/3/container-mapred-memory-alloc.png)

### Schuduler
Hadoop中任务默认的调度策略是FIFO策略. 这会造成排在后面的小任务需等待前面大任务执行完成才能执行.任务的优先级可通过 `mapred.job.priority` 配置项来设置, 但这并不能阻止上面问题的解决. 

#### FIFO
一个调度队列. 串行任务调度

![YARN FIFO Scheduler](attachment/img/3/yarn-fifo-scheduler.png)

#### Capacity
将调度队列分成多个, 这个可以并发调度

![YARN Capacity Scheduler](attachment/img/3/yarn-capacity-scheduler.png)

```
<?xml version="1.0"?>
<configuration>
  <property>
    <name>yarn.scheduler.capacity.root.queues</name>
    <value>prod,dev</value>
  </property>
  <property>
    <name>yarn.scheduler.capacity.root.dev.queues</name>
    <value>eng,science</value>
  </property>
  <property>
    <name>yarn.scheduler.capacity.root.prod.capacity</name>
    <value>40</value>
  </property>
  <property>
    <name>yarn.scheduler.capacity.root.dev.capacity</name>
    <value>60</value>
  </property>
  <property>
    <name>yarn.scheduler.capacity.root.dev.maximum-capacity</name>
    <value>75</value>
  </property>
  <property>
    <name>yarn.scheduler.capacity.root.dev.eng.capacity</name>
    <value>50</value>
  </property>
  <property>
    <name>yarn.scheduler.capacity.root.dev.science.capacity</name>
    <value>50</value>
  </property>
</configuration>
```

#### Fair
在分配全部资源给第一个启动的任务, 当第二个任务启动后, 从第一个任务资源中再分配部分资源给第二个任务. 当第三个任务启动时, 再从第二个任务资源中分配部分资源给第三个.

![YARN Fair Scheduler](attachment/img/3/yarn-fair-scheduler.png)

```
<?xml version="1.0"?>
<allocations>
  <defaultQueueSchedulingPolicy>fair</defaultQueueSchedulingPolicy>

  <queue name="prod">
    <weight>40</weight>
    <schedulingPolicy>fifo</schedulingPolicy>
  </queue>

  <queue name="dev">
    <weight>60</weight>
    <queue name="eng" />
    <queue name="science" />
  </queue>

  <queuePlacementPolicy>
    <rule name="specified" create="false" />
    <rule name="primaryGroup" create="false" />
    <rule name="default" queue="dev.eng" />
  </queuePlacementPolicy>
</allocations>
```

### Rack察觉
默认情况下, hadoop是不知道节点对应的机架位置的. 它认为所有节点在同一个机架内: /defalut-rack.

要让Hadoop察觉出Rack, 我们需要在core-site.xml文件中调整如下选项:
- topology.node.switch.mapping.impl: 用于Rack察觉的Java类权限定名. 默认为org.apache.hadoop.net.ScriptBasedMapping 
- net.topology.script.file.name: ScriptBasedMapping对应的脚本文件名称
- net.topology.script.number.args: 上述脚本文件的最大参数个数. 每个参数应该是域名或IP地址. 默认值100

### 集群管理工具 
通用格式为:
hdfs [--config confdir] [COMMAND] [GENERIC_OPTIONS][COMMAND_OPTIONS]
- -config confdir:配置文件路径.会覆盖默认配置
- COMMAND: 命令
- GENERIC_OPTIONS: 通用选项. 比如 -D &lt;property&gt;=&lt;value&gt;
- COMMAND_OPTIONS: 命令选项

略...
