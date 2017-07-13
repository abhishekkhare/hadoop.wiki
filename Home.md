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
- scp -P2222 deckofcards.txt root@127.0.0.1:/root

**Running Code on Cluster**
- hadoop jar hadoop-0.0.1-SNAPSHOT.jar com/edu/abhi/hadoop/itversity/RecordCountCustomMapper2 /user/root/input/largedeck.txt /user/root/outputdeckRecordCount

