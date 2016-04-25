## Advanced MapReduce

### 序列化和反序列化
- MapReduce中的key和value类需要指出序列化和反序列化 (Writable)
- Reducer中的key要能支持排序 (WritableComparable)

![MapReduce序列化和反序列化](attachment/img/5/mapreduce-serialization-deserialization.png)

因此, 一般来说, Mapper输出key和Reducer输入key要实现WritebleComparable接口, 而Mapper输入key和value, Mapper输出value,Reducer输出接口只要求实现Writable接口.


### Sorting

#### Total Sorting
全排序的问题: MapReduce框架能保证Reducer的输入数据是经过排序的. 因此, 如果我们使用单个Reducer,这个问题可以保证. 但如果使用多个Reducer, 则每个Reducer内部是排序的. 但Reducer之间不能保证. 

全排序实现要点:
- Mapper输出key要求实现WritableComparable接口(或使用RawComparator结合Job.setSortComparatorClass()方法)
- Mapper Partition时根据Mapper输出key的比较规则,确定分配至哪个Reducer中

#### Secondary Sorting
二级排序是指针对Mapper输出key为组合key的情况下,会对其中一个字段进行分组,这样Reducer的一个方法调用就是分组后的所有数据. 示例说明:
```
#原始数据
symbol time price
a      1    10
a      2    20
b      3    30

#Mapper输出
symbol-time time-price
a-1         1-10
a-2         2-20
b-3         3-30

#对symbol进行partition, partition只有第一个Reducer收到
(a-1,{1-10})
(a-2,{2-20})

#如果使用GroupingComparator,则一个Reducer 方法调用会收到
(a,{1-10,2-20})
```



```
job.setPartitionerClass(ArrivalFlightKeyBasedPartioner.class);			# 相同的dest code分配到相同的reducer
job.setGroupingComparatorClass(ArrivalFlightKeyGroupingComparator.class);	# 字段排序
job.setSortComparatorClass(ArrivalFlightKeySortingComparator.class);	# group字段排序

```

### Join
通过MultiInputs来实现多个Mapper数据源的加载.需要注意不同Mapper的输出key要相同. 否则对应的Reducer不好处理
```
MultipleInputs.addInputPath(job, new Path(args[0]),
        TextInputFormat.class, FlightDataMapper.class);
MultipleInputs.addInputPath(job, new Path(args[1]),
        TextInputFormat.class, CarrierMasterMapper.class);
FileOutputFormat.setOutputPath(job, new Path(args[2]));
job.setReducerClass(JoinReducer.class);
```
#### Mapper Side Join
对于数据量很小的Mapper操作, 可以直接将数据源存储在Cache中, 通过Map-Only的方式来完成Join
```
FileInputFormat.setInputPaths(job, new Path(args[0]));
job.addCacheFile((new File(args[2])).toURI());
job.addCacheFile((new File(args[3])).toURI());

#全局缓存
private Map<String, String[]> carriers = new HashMap<String, String[]>();

#Mapper setup()方法
URI[] uris = context.getCacheFiles();
carriers=parseuri(uri[0])
```

#### 单个MR Job输出到多个文件中
通过MultipleOutputs