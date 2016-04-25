## MapReduce

### Map-Only

#### Select从句
- 只实现Mapper接口

	```
    public static class SelectClauseMapper extends
            Mapper<LongWritable, Text, NullWritable, Text> {

        public void map(LongWritable key, Text value, Context context)
                throws IOException, InterruptedException {
            if (!AirlineDataUtils.isHeader(value)) {
                StringBuilder output = AirlineDataUtils.mergeStringArray(
                        AirlineDataUtils.getSelectResultsPerRow(value), ",");
                context.write(NullWritable.get(), new Text(output.toString()));
            }

        }
    }
	```

- Job中只设定MapperClass, 不设定ReduceClass.同时ReduceTasks设置为0

	```
    job.setMapperClass(SelectClauseMapper.class);
    job.setNumReduceTasks(0);	
	```

#### where从句
where从句是在Mapper中进行筛选
```
    if (iDepDel >= this.delayInMinutes
            && iArrDel >= this.delayInMinutes) {
        out.append(",").append("B");
        context.write(NullWritable.get(), new Text(out.toString()));
    } else if (iDepDel >= this.delayInMinutes) {
        out.append(",").append("O");
        context.write(NullWritable.get(), new Text(out.toString()));
    } else if (iArrDel >= this.delayInMinutes) {
        out.append(",").append("D");
        context.write(NullWritable.get(), new Text(out.toString()));
    }
```

### Map and Reduce (Aggregation Query)
```
job.setMapperClass(AggregationMapper.class);
job.setReducerClass(AggregationReducer.class);
job.setNumReduceTasks(1);
```

### 使用combiner
combiner在Mapper阶段可合并数据, 优化传输给reduce的数据量. 但需要注意的是, combine并不适用任何MapReduce操作. 比如当Reduce取平均值时:
```
# 没有Combiner时
mean(0, 20, 10, 25, 15) = 14

# 有Combiner时
mean(mean(0, 20, 10), mean(25, 15)) = mean(10, 20) = 15

# 设置方式
job.setCombinerClass(AggregationCombiner.class);
```

### 使用Partitioner
Partitioner Class可用来确定Mapper结果分配到哪个Reducer中. 
```
job.setPartitionerClass(MonthPartioner.class);
job.setNumReduceTasks(12);	#注意: 实际对应的Reducer区间为0~11
```

注意: 
- 上述配置会生成12个Reducer输出文件. part-r-00000~part-r-00011. 但由于输入数据只有1月份和12月份的数据, 因此只有part-r-00000和part-r-00011两个文件有数据, 其他文件是没有数据的.
```
[root@ins-test target]# hadoop fs -ls /user/hdfs/c5/partitioner
16/04/22 11:14:44 WARN util.NativeCodeLoader: Unable to load native-hadoop library for your platform... using builtin-java classes where applicable
Found 13 items
-rw-r--r--   1 root supergroup          0 2016-04-22 11:13 /user/hdfs/c5/partitioner/_SUCCESS
-rw-r--r--   1 root supergroup       2875 2016-04-22 11:13 /user/hdfs/c5/partitioner/part-r-00000
-rw-r--r--   1 root supergroup          0 2016-04-22 11:13 /user/hdfs/c5/partitioner/part-r-00001
-rw-r--r--   1 root supergroup          0 2016-04-22 11:13 /user/hdfs/c5/partitioner/part-r-00002
-rw-r--r--   1 root supergroup          0 2016-04-22 11:13 /user/hdfs/c5/partitioner/part-r-00003
-rw-r--r--   1 root supergroup          0 2016-04-22 11:13 /user/hdfs/c5/partitioner/part-r-00004
-rw-r--r--   1 root supergroup          0 2016-04-22 11:13 /user/hdfs/c5/partitioner/part-r-00005
-rw-r--r--   1 root supergroup          0 2016-04-22 11:13 /user/hdfs/c5/partitioner/part-r-00006
-rw-r--r--   1 root supergroup          0 2016-04-22 11:13 /user/hdfs/c5/partitioner/part-r-00007
-rw-r--r--   1 root supergroup          0 2016-04-22 11:13 /user/hdfs/c5/partitioner/part-r-00008
-rw-r--r--   1 root supergroup          0 2016-04-22 11:13 /user/hdfs/c5/partitioner/part-r-00009
-rw-r--r--   1 root supergroup          0 2016-04-22 11:13 /user/hdfs/c5/partitioner/part-r-00010
-rw-r--r--   1 root supergroup       2533 2016-04-22 11:13 /user/hdfs/c5/partitioner/part-r-00011
```
- Partitioner生成多个Reducer输出只能在伪集群或集群下使用. Local模式只会有一个Reducer运行, 也只能生成一个文件

### 总结

![MapReduce整体流程](attachment/img/4/mapreduce-word-flow.png)

一些在MapReduce过程中的配置:
- mapreduce.task.io.sort.mb: Mapper排序的缓存大小. 默认512m
- mapreduce.map.sort.spill.percent: 排序时, 当内存使用超过这个比率, 则使用磁盘. 默认值为0.8
- mapreduce.reduce.shuffle.input.buffer.percent:在shuffle阶段,用于存储map输出的内存比率
- mapreduce.reduce.shuffle.merge.percent: reduce归并接收map的输出数据可占用的内存配置百分比。 
- mapreduce.reduce.merge.inmem.threshold: 内存中合并文件数