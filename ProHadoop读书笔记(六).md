## I/O

### Compression
在MapReduce过程中, Mapper输出, Reduce输出等文件可能都比较大, 这样采用压缩的方式对于网络IO传输效率会比较高. 但同时, 压缩对于CPU使用也是非常多的. 因此是否采用压缩方式是个策略选择的平衡. 

另外, 我们需要看不同的压缩格式是否支持Splittable. 如果不支持, 则一个Map只能处理一个文件, 而不是一个Block, 不利于Mapper并行处理. 

![压缩格式比较](attachment/img/6/compression-comparison.png)

要在MapReduce过程中使用压缩, 需要设置:
- io.compression.codecs: 配置压缩算法. 如果配置的话, Mapper Input启动使用压缩
- mapreduce.output.fileoutputformat.compress: Reduce输出
- mapreduce.map.output.compress: Mapper输出的临时文件
- mapreduce.output.fileoutputformat.compress.codec: Reduce输出的压缩算法. 默认为org.apache.hadoop.io.compress.DefaultCodec
- mapreduce.map.output.compress.codec: Mapper输出的临时文件.

### InputSplit
InputSplit和Block的区别:
- Block是个物理概念,表示一个文件可由几个Block组成
- InputSplit是个逻辑概念, 表示Mapper中对于输入数据如何分割,从而触发map()方法调用. InputSplit可以跨Block

### FileInputFormat
FileInputFormat的isSplitable()方法默认为true, 表示文件可被分割, 组成文件的Block可并发被多个Mapper处理. 如果这个方法的返回值为false, 则组成这个文件的block只能被一个block处理. 并发的数量控制有下面的配置值决定:
- mapreduce.input.fileinputformat.split.minsize: 可被分割的最小值. 默认为1
- mapreduce.input.fileinputformat.split.maxsize: 可被分割的最大值. 默认为Long.MAX_VALUE
- dfs.blocksize: 块大小. 决定一个文件可被分割成几块

因此: mapreduce.input.fileinputformat.split.minsize&lt; dfs.blocksize&lt;mapreduce.input.fileinputformat.split.maxsize

通常情况下, 一个Block对应一个Split. 但如果mapreduce.input.fileinputformat.split.minsize大于文件对应的块数量或mapreduce.input.fileinputformat.split.maxsize小于文件对应的块数量, 则会导致一个Split会跨块. 这并不是一种最优设计, 因为跨块数据处理对网络IO影响比较大. 


### TextInputFormat
TextInputFormat继承自FileInputFormat, 其isSplitable()方法实现逻辑为:
- 如果文件未压缩, 则返回true
- 如果文件压缩, 则返回根据压缩算法是否支持Splittable
 
### RecordReader和RecordWriter
RecordReader用于读取文件数据并转换为key-value对给Mapper使用; RecordWriter用于将key-value对写入输出文件. 

#### SequenceFile
SequenceFile类似于Log文件中的记录. 所不同的在于Log文件记录是文本, 而SequenceFile为二进制数据.

SequenceFile是一个由二进制序列化过的key/value的字节流组成的文本存储文件，它可以在map/reduce过程中的input/output 的format时被使用。在map/reduce过程中，map处理文件的临时输出就是使用SequenceFile处理过的。 所以一般的SequenceFile均是在FileSystem中生成，供map调用的原始文件

SequenceFile是 Hadoop 的一个重要数据文件类型，它提供key-value的存储，但与传统key-value存储（比如hash表，btree）不同的是，它是append only的，于是你不能对已存在的key进行写操作。 SequenceFile可以作为小文件的容器，可以通过它将小文件包装起来传递给MapReduce进行处理。

SequenceFile提供了两种定位文件位置的方法
- seek(long poisitiuion):poisition必须是记录的边界，否则调用next()方法时会报错
- sync(long poisition):Poisition可以不是记录的边界，如果不是边界，会定位到下一个同步点，如果Poisition之后没有同步点了，会跳转到文件的结尾位置

 SequenceFile 有三种压缩态：

- Uncompressed – 未进行压缩的状
- record compressed - 对每一条记录的value值进行了压缩（文件头中包含上使用哪种压缩算法的信息）
- block compressed – 当数据量达到一定大小后，将停止写入进行整体压缩，整体压缩的方法是把所有的keylength,key,vlength,value 分别合在一起进行整体压缩，块的压缩效率要比记录的压缩效率高

每一个SequenceFile都包含一个“头”（header)。Header包含了以下几部分。

1. SEQ三个魔术字母的byte数组

2. Version number的byte，目前为数字3的byte(?)

3. Key和Value的类名

4. 压缩相关的信息

5. 其他用户定义的元数据

6. 同步标记，sync marker

![SequenceFile Header](attachment/img/6/sequence-file-header.png)

对于每一条记录（K-V），其内部格式根据是否压缩而不同。SequenceFile的压缩方式有两种，“记录压缩”（record compression）和“块压缩”（block compression）。如果是记录压缩，则只压缩Value的值。如果是块压缩，则将多条记录一并压缩，包括Key和Value。具体格式如下面两图所示：

![不压缩或记录压缩](attachment/img/6/sequence-file-no-compression-or-record-compression.png)

![块压缩](attachment/img/6/sequence-file-block-compression.png)

#### MapFile
MapFile是排序后的SequenceFile,通过观察其目录结构可以看到MapFile由两部分组成，分别是data和index。

index作为文件的数据索引，主要记录了每个Record的key值，以及该Record在文件中的偏移位置。在MapFile被访问的时候,索引文件会被加载到内存，通过索引映射关系可迅速定位到指定Record所在文件位置，因此，相对SequenceFile而言，MapFile的检索效率是高效的，缺点是会消耗一部分内存来存储index数据。

需注意的是，MapFile并不会把所有Record都记录到index中去，默认情况下每隔128条记录存储一个索引映射。当然，记录间隔可人为修改，通过MapFIle.Writer的setIndexInterval()方法，或修改io.map.index.interval属性；

另外，与SequenceFile不同的是，MapFile的KeyClass一定要实现WritableComparable接口,即Key值是可比较的。

![MapFile 结构](attachment/img/6/map-file-structure.png)

### Avro
SequenceFile只能用于Java语言, 而Avro则可跨语言使用. 
使用步骤:
- 定义.avsc文件

	```
	{"namespace": "org.apress.prohadoop.avro",
	 "type": "record",
	 "name": "FlightDelay",
	 "fields": [
	     {"name": "year", "type": "int"},
	     {"name": "month",  "type": "int"},
	     {"name": "date", "type": "int"},
	     {"name": "dayOfWeek", "type": "int"},
	     {"name": "depDelay", "type": ["int", "null"]},
	     {"name": "arrDelay", "type": ["int", "null"]},
	     {"name": "origin", "type": "string"},
	     {"name": "destination", "type": "string"},
	     {"name": "carrier", "type": "string"}
	 ]
	}
	```

- 可通过 avro-maven-plugin 生成Java源码

	```
    <plugin>
        <groupId>org.apache.avro</groupId>
        <artifactId>avro-maven-plugin</artifactId>
        <version>1.7.6</version>
        <executions>
            <execution>
                <phase>generate-sources</phase>
                <goals>
                    <goal>schema</goal>
                </goals>
                <configuration>
                    <sourceDirectory>${project.basedir}/src/main/resources/avro/</sourceDirectory>
                    <outputDirectory>${project.basedir}/src/main/java/</outputDirectory>
                </configuration>
            </execution>
        </executions>
    </plugin>
	```

- 对于Avro输出,比如Mapper输出为AVRO文件, KEYOUT和VALUEOUT使用AvroKey和AvroValue 

	```
	FlightDelay.Builder fd =  FlightDelay.newBuilder();
	fd.setYear(year);
	fd.setMonth(month);
	
	context.write(new AvroKey<NullWritable>(NullWritable.get()), new AvroValue<FlightDelay>(fd.build()));
	```

- 对于Avro输入, 比如Mapper读取文件为Avro文件,KEYIN和VALUEIN使用AvroKey和AvroValue

	```
	FlightDelay fd = value.datum();
	```