Welcome to the hadoop wiki!


### Important Commands

**Session 1**
- ssh root@127.0.0.1 -p 2222
- Password - I@11
- sudo su - hdfs
- hadoop fs -mkdir /user/hdfs
- hadoop fs -ls /user/hdfs
- hadoop fs -put testing.txt /user/hdfs
- hadoop fs -ls /user/hdfs
- hadoop fs -cat /user/hdfs/testing.txt

**Session 2**
- [root@sandbox ~]# find / -name "*examples*.jar" [list all files that have examples in name and extension as .jar]
- jar tvf /usr/hdp/2.6.0.3-8/hadoop-mapreduce/hadoop-mapreduce-examples.jar [list all classes within the jar file]
- jar tvf /usr/hdp/2.6.0.3-8/hadoop-mapreduce/hadoop-mapreduce-examples.jar|grep -i wordcount [list all classes within the jar file that have wordcount in the name]
- hadoop jar /usr/hdp/2.6.0.3-8/hadoop-mapreduce/hadoop-mapreduce-examples.jar wordcount /user/hdfs/testing.txt /user/hdfs/output [running an executable jar]
- hadoop fs -ls /user/hdfs/output
- hadoop fs -cat /user/hdfs/output/part-r-00000

**Hive**
- create table testing_again (t int);
- [root@sandbox ~]# hive [run hive]
- hive> show databases;[list all the hive databases]
- hive> use foodmart; [switch database to foodmart]
- hive> use xademo;
- hive> show tables; [show all the tables in the database]
- hive> select count(*) from customer_details;

**File transfer**
- scp -P2222 deckofcards.txt root@127.0.0.1:/root [file transfer]
- scp -P2222 -r decks/ root@127.0.0.1:/root [folder transfer]

**Running Code on Cluster**
- hadoop jar hadoop-0.0.1-SNAPSHOT.jar com/edu/abhi/hadoop/itversity/RecordCountCustomMapper2 /user/root/input/nyse_2009.csv /user/root/outputdeckRecordCount
- hadoop jar hadoop-0.0.1-SNAPSHOT.jar com/edu/abhi/hadoop/itversity/RecordCountCustomMapper2 /user/root/input/largedeck.txt /user/root/outputdeckRecordCount


**Counters**
- FileSystem Counters -  It tells you all about I/O. How much data is read, how much data is returned. How much data is read from HDFS and how much data is written to HDFS.
- Job Counters
- Map-Reduce Frameworks

**Configuration XML's**
- /etc/hadoop/conf
- ls -ltr *-site.xml
- core-site.xml - params impacting both HDFS and MapReduce execution framework.
- hdfs-site.xml - params exclusively for HDFS.
- mapred-site.xml and yarn-site.xml - params exclusively for MapReduce execution framework.

**Hadoop Commands**

- hadoop fsck /user/root/input/largedeck.txt -files -blocks [tells how the file is actually stored in hdfs.] - DEPRECATED.
- hdfs fsck /user/root/input/largedeck.txt -files -blocks [tells how the file is actually stored in hdfs. ] 
- hadoop fs -rm -R /user/root/outputdeckRecordCount [-rm - delete a file in hdfs and -R to delete a directory recursively in hdfs]
- hadoop fs -put nyse_data.tar.gz /user/root/input/ [copy file from local to HDFS]
- mapred job -list [tells you about all the Map Reduce job running on the machine]
- mapred job -kill <process id> [kill an existing Map Reduce job]

**YARN**
- yarn classpath
- yarn top
- yarn jar hadoop-0.0.1-SNAPSHOT.jar com/edu/abhi/hadoop/itversity/RecordCountCustomMapper2 /user/root/input/largedeck.txt /user/root/outputdeckRecordCount
- yarn application --list[list all the running jobs]
- yarn application -list all [list all the jobs since the VM was started]
- yarn application -kill <applicaton id>
- yarn application -status <applicaton id> [status of the application, note it uses application id and not job id]

- **Map Reduce Process**
1. Mappers work on the Input
2. Shuffle & Sort Process -  Partitioning, Grouping and Sorting.
3. Reducer work on the Shuffle and Sorted Result.

**Cluster Information**
- http://sandbox.hortonworks.com:8088/cluster
- Update the /etc/hosts file with {127.0.0.1       sandbox.hortonworks.com}

**Combiner**

- hadoop jar hadoop-0.0.1-SNAPSHOT.jar com/edu/abhi/hadoop/itversity/CardCountBySuit /user/root/input/largedeck.txt /user/root/outputCardCountNoCombiner
- hadoop jar hadoop-0.0.1-SNAPSHOT.jar com/edu/abhi/hadoop/itversity/CardCountBySuit **-Dmapreduce.job.combine.class=org.apache.hadoop.mapreduce.lib.reduce.LongSumReducer** /user/root/input/largedeck.txt /user/root/outputCardCountCombiner

**Partitioner**


**Filter**
- hadoop jar hadoop-0.0.1-SNAPSHOT.jar com.edu.abhi.hadoop.itversity.nyse.avgstockvolpermonth.AvgStockVolumePerMonthDriverV2 -Dfilter.by.stockticker=BAC,APL /user/root/input/NYSE/ /user/root/input/NYSE/output





### Notes
- The Hadoop API is divided into 3 parts :
1. Common - <i>org.apache.hadoop.fs</i> [An abstract file system API, it has implementation for hdfs related stuff].Package <i>org.apache.hadoop.fs</i> is for everything releated to HDFS file system and other 3rd party file systems. Package <i>org.apache.hadoop.io</i> is for api's that are used to write and read data from HDFS. It also has api's that are used to transfer data from one task to another. Package <i>org.apache.hadoop.util</i> is for configurations and tools.
2. MapReduce - Package <i>org.apache.hadoop.mapred</i> - Old MapReduce API now deprecated. Package <i>org.apache.hadoop.mapreduce</i> is the new API and is used to develop Map Reduce applications
3. Yarn - Is for Advance usage for application optimization.

- The Hadoop API has <i>org.apache.hadoop</i> as the base package. 
-  <u>Hadoop fs</u> - is mainly to manage hadoop file system.