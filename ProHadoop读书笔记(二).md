### 安装Hadoop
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

下面说明以伪集群(Pseudo)方式安装Hadoop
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