## 安装Hadoop
- 确保JDK安装
```
[root@server26 sbin]# java -version
java version "1.6.0_38-ea"
Java(TM) SE Runtime Environment (build 1.6.0_38-ea-b04)
Java HotSpot(TM) 64-Bit Server VM (build 20.13-b02, mixed mode)
```
- 确保主机名(hostname 或uname -n)在hosts文件中有配置.

- 下载并解压相应的Hadoop 安装包(这里使用的是hadoop-2.5.2.tar.gz)

- 设置环境变量JAVA_HOME, HADOOP_HOME, 并将bin路径设置到PATH中
```
export JAVA_HOME=/opt/soft/jdk1.6.0_38
export HADOOP_HOME=/opt/software/hadoop-2.5.2
export PATH=$JAVA_HOME/bin:$HADOOP_HOME/bin:$HADOOP_HOME/sbin:
```

- Hadoop配置分为三种方式: StandAlone(Local)模式, 伪集群(Pseudodistributed)模式和集群(Distributed)模式. 配置区别如下:
	![3中模式配置区别](attachment/img/2/three-modes-config-diff.png)

### 伪集群(Pseudo)方式安装Hadoop
- 新建HDFS的namenode和datanode目录
```bash
mkdir -p /home/hadoop/data/hdfs/namenode
mkdir -p /home/hadoop/data/hdfs/datanode
```

- 在$HADOOP_HOME/etc/hadoop目录下, 拷贝core-site.xml为core-site.xml.ori, 并修改core-site.xml文件内容:
```xml
<configuration>
        <property>
                <name>fs.defaultFS</name>
                <value>hdfs://localhost/</value>
        </property>
</configuration>
```

- 拷贝hdfs-site.xml为hdfs-site.xml.ori, 并修改hdfs-site.xml文件内容:
```xml
<configuration>
        <property>
                <name>dfs.replication</name>
                <value>1</value>
        </property>
        <property>
                <name>dfs.namenode.name.dir</name>
                <value>/home/hadoop/data/hdfs/namenode</value>
        </property>

        <property>
                <name>dfs.datanode.data.dir</name>
                <value>/home/hadoop/data/hdfs/datanode</value>
        </property>
</configuration>
``` 

- 拷贝yarn-site.xml为yarn-site.xml.ori, 并修改yarn-site.xml文件内容:
```xml
<configuration>
        <property>
                <name>yarn.resourcemanager.hostname</name>
                <value>localhost</value>
        </property>

        <property>
                <name>yarn.nodemanager.aux-services</name>
                <value>mapreduce_shuffle</value>
        </property>
</configuration>
```

- 新生成mapred-site.xml文件, 内容:
```xml
<configuration>
        <property>
                <name>mapreduce.framework.name</name>
                <value>yarn</value>
        </property>
</configuration>
```

- 由于伪集群安装slave会通过ssh连接master节点, 因此需要安装ssh. 简单起见, 我们生成一个无秘钥的秘钥对, 并添加到授信库中.
```bash
ssh-keygen -t rsa -P '' -f ~/.ssh/id_rsa
cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
```

- 格式化namenode:
```bash
hdfs namenode -format
```

- 分别启动hdfs, yarn和mapred:
```bash
start-dfs.sh
start-yarn.sh
mr-jobhistory-daemon.sh start historyserver
```

- 启动完成, 可以通过jps命令查看
![jps启动结果查看](attachment/img/2/start-hadoop-jps.png)

上图中, 蓝色为hdfs的进程, 红色为yarn进程, 绿色为mapred进程

- 我们也可以通过浏览器访问 http://localhost:50070/ (namenode), http://localhost:8088/ (ResourceManager), http://localhost:19888/ (mapred) 来确定使用成功

- 停止hdfs, yarn和mapred命令如下:
```bash
mr-jobhistory-daemon.sh stop historyserver
stop-yarn.sh
stop-dfs.sh
```

### 分布式集群安装(NameNode,ResourceManager存在单点, 完全分布式可参考HADOOP HA)
- 规划机器

| 主机 | namenode | datanode | resourcemanager | nodemanager |
| ------- |-------:| -------:|-------:|-------:|
| centOS1 | Y | Y | Y | Y |
| centOS2 | N | Y | N | Y |
| centOS2 | N | Y | N | Y |

- 环境配置
	- `/etc/hosts`中配置三台主机的域名
	- `/etc/hostname`配置主机名
	- `/etc/profile`配置`${HADOOP_HOME}`,`${HADOOP_PREFIX}`,`${PATH}`环境变量. **注意${HADOOP_PREFIX}需要设置为${HADOOP_HOME},否则启动yarn(运行start-yarn.sh会启动不了ResourceManager)**
	- jdk安装,`${JAVA_HOME}`环境变量配置

- ssh相互连通. 由于master连接slave时需要走ssh
	```shell
	ssh-keygen -t rsa
	```
	为保证master ssh另两台slave不需要输入账号密码. 可以将slave的`id_rsa.pub`文件内存拷贝到master的`authorized_keys`文件中

- 修改hadoop配置文件(`${HADOOP_HOME}/etc/hadoop`目录下)
	- core-site.xml
	```xml
	<configuration>
	      <property>
	              <name>fs.defaultFS</name>
	              <value>hdfs://centOS1:9000/</value>
	              <description>same as fs.default.name</description>
	      </property>
	
	      <property>
	        <name>hadoop.tmp.dir</name>
	        <value>/home/hadoop/tmp</value>
	        <description>A base for other temporary directories.</description>
	     </property>
	</configuration>
	```
	
	- hdfs-site.xml
	```xml
	<configuration>
	      <property>
	              <name>dfs.replication</name>
	              <value>3</value>
	              <description>same as old frame,recommend set the value as the cluster DataNode host numbers!</description>
	      </property>
	
	      <property>
	              <name>dfs.namenode.name.dir</name>
	              <value>/home/hadoop/data/hdfs/namenode</value>
	              <description>same as dfs.name.dir</description>
	      </property>
	
	      <property>
	              <name>dfs.datanode.data.dir</name>
	              <value>/home/hadoop/data/hdfs/datanode</value>
	              <description>Comma separated list of paths on the local filesystem of a DataNode where it should store its blocks.If this is a
	 comma-delimited list of directories, then data will be stored in all named directories, typically on different devices.</description>
	      </property>
	
	     <property>
	        <name>dfs.blocksize</name>
	        <value>134217728</value>
	        <description>HDFS blocksize of 256MB for large file-systems.</description>
	     </property>
	
	     <property>
	        <name>dfs.namenode.http-address</name>
	        <value>centOS1:50070</value>
	        <description>The address and the base port where the dfs namenode web ui will listen on.</description>
	     </property>
	
	     <property>
	        <name>dfs.namenode.secondary.http-address</name>
	        <value>centOS1:50090</value>
	        <description>The secondary namenode http server address and port.</description>
	     </property>
	</configuration>
	```	

	- mapred-site.xml
	```xml
	<configuration>
	      <property>
	              <name>mapreduce.framework.name</name>
	              <value>yarn</value>
	              <description>Execution framework set to Hadoop YARN.</description>
	      </property>
	
	    <property>
	        <name>mapreduce.jobhistory.address</name>
	        <value>centOS1:10020</value>
	        <description>MapReduce JobHistory Server host:port.Default port is 10020.</description>
	    </property>
	
	    <property>
	        <name>mapreduce.jobhistory.webapp.address</name>
	        <value>centOS1:19888</value>
	        <description>MapReduce JobHistory Server Web UI host:port.Default port is 19888.</description>
	    </property>
	</configuration>
	```

	- yarn-site.xml
	```xml
	<configuration>
	
	 <!-- Configurations for ResourceManager -->
	  <property>
	        <name>yarn.resourcemanager.address</name>
	        <value>centOS1:8032</value>
	 </property>
	
	  <property>
	        <name>yarn.resourcemanager.scheduler.address</name>
	        <value>centOS1:8030</value>
	  </property>
	
	  <property>
	        <name>yarn.resourcemanager.resource-tracker.address</name>
	        <value>centOS1:8031</value>
	  </property>
	
	  <property>
	        <name>yarn.resourcemanager.admin.address</name>
	        <value>centOS1:8033</value>
	  </property>
	
	  <property>
	        <name>yarn.resourcemanager.webapp.address</name>
	        <value>centOS1:8088</value>
	  </property>
	
	 <!-- Configurations for NodeManager -->
	  <property>
	        <name>yarn.nodemanager.aux-services</name>
	        <value>mapreduce_shuffle</value>
	        <description>Configuration to enable or disable log aggregation.Shuffle service that needs to be set for Map Reduce applications.</d
	escription>
	  </property>
	
	  <property>
	         <name>yarn.nodemanager.aux-services.mapreduce_shuffle.class</name>
	         <value>org.apache.hadoop.mapred.ShuffleHandler</value>
	  </property>
	
	<!--
	      <property>
	              <name>yarn.resourcemanager.hostname</name>
	              <value>centOS1</value>
	      </property>
	-->
	</configuration>
	```

- 修改`hadoop-env.sh`,export `${JAVA_HOME}`.(这点很奇怪, `${JAVA_HOME}`已经被export了, 为什么还需要再export下?)
- 修改`${HADOOP_HOME}/etc/hadoop/slaves`文件, 将slave机器主机名添加进去
	```
	centOS1
	centOS2
	centOS3
	```
- 新建如下路径`/home/hadoop/tmp`,`/home/hadoop/data/hdfs/namenode`,`/home/hadoop/data/hdfs/datanode`

- format namenode
	```shell
	hdfs namenode -format
	```

- 启动
	- HDFS:
	```shell
	start-dfs.sh
	```
	在master机器可看到如下进程:
	![hdfs-master-processes](attachment/img/2/hdfs-master-processes.png)
	在slave机器可看到如下进程:
	![hdfs-slave-processes](attachment/img/2/hdfs-slave-processes.png)

	- YARN:
	```shell
	start-yarn.sh
	```
	在master机器可看到如下进程:
	![yarn-master-processes](attachment/img/2/yarn-master-processes.png)
	在slave机器可看到如下进程:
	![yarn-slave-processes](attachment/img/2/yarn-slave-processes.png)

	- MAPRED:
	```shell
	mr-jobhistory-daemon.sh start historyserver
	```
	在master机器可看到如下进程:
	![mapred-master-processes](attachment/img/2/mapred-master-processes.png)