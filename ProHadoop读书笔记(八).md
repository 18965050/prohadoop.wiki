## Monitoring

### Log
我们在写MapReduce代码的时候, 可以借用第三方的日志工具来进行日志打印. 打印日志可以在 `http://<hadoop-domainname>:19888/jobhistory`中根据JobId来查看. 

在此任务监控平台中, 日志分为三类:
- stderr: 对应System.err.print()
- stdout: 对应System.out.print()
- syslog: 对应第三方的日志组件使用

一些关于日志配置的参数有:
- mapred.userlog.retain.hours / mapreduce.job.userlog.retain.hours: 用户日志保留时间间隔. 前一个是MapReduce-1的配置项, 后一个是MapReduce-2的配置项. 默认24小时
- mapred.userlog.limit.kb: 限制日志文件大小
- mapreduce.cluster.map.userlog.retain-size: Mapper日志保留大小
- yarn.log-aggregation-enable: false时日志保留在NodeManager上, true时日志会在任务完成后在HDFS上移动和合并.
- yarn.nodemanager.log-dirs: NodeManager的日志路径. 默认为${yarn.log.dir}/userlogs

日志的层级结构为:
![日志结构](attachment/img/8/log-hierarchy.png)
