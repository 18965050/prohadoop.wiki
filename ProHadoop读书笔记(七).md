## Testing

### MRUnit
```
<!-- Start MR Unit -->
<dependency>
<groupId>junit</groupId>
<artifactId>junit</artifactId>
<version>4.10</version>
</dependency>
<dependency>
<groupId>org.apache.mrunit</groupId>
<artifactId>mrunit</artifactId>
<version>1.0.0</version>
<classifier>hadoop2</classifier>
</dependency>
<!-- End MR Unit -->
```

核心接口:
- MapDriver: 用于测试Mapper接口
- ReduceDriver: 用于测试Reducer接口
- MapReduceDriver: 用于测试Mapper和Reducer接口

由于MapReduce现在有两个版本, 因此 *org.apache.hadoop.mrunit* 包对应的是Old API, *org.apache.hadoop.mrunit.mapreduce* 对应的是New API

可以用PipelineMapReduceDriver来实现MapReduce的链式操作

```
PipelineMapReduceDriver<Text, Text, Text, Text> driver =PipelineMapReduceDriver.newPipelineMapReduceDriver();
driver.withMapReduce(new IdentityMapper<Text, Text>(),new IdentityReducer<Text, Text>())
.withMapReduce(new IdentityMapper<Text, Text>(),new IdentityReducer<Text, Text>())
.withMapReduce(new IdentityMapper<Text, Text>(),new IdentityReducer<Text, Text>())
.withInput(new Text("one"), new Text("two"))
.withOutput(new Text("one"), new Text("two")).runTest();
```
 
MRUnit不能测试自定义的InputFormat和OutputFormat. 另外, 关于多线程和多进程, 比如partition等也不能测试. 

### LocalJobRunner
使用Hadoop的local模式来进行测试.

```
Configuration conf = new Configuration();
conf.set("mapred.job.tracker", "local");
conf.set("fs.default.name", "file:////");

FileSystem fs = FileSystem.getLocal(conf);
```

注意: LocalJobRunner不像MRUnit完全在内存中进行操作, 因此测试效率比MRUnit要低. 同时, 也只能测试一个Reducer,不支持Partition. 但可测试自定义的InputFormat和OutputFormat
