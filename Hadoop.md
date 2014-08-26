EMR = Elastic Map Reduce from Amazon (Cloud Solution) 

### Hadoop Technology Stack:

- Hadoop Core
    - HDFS
    - Mapreduce
    - Yarn 2.0 
- Data Acess 
    - Pig
    - Hive (HiveQL)
- Data Storage 
    - HBase (Base on Google's Big Table)
    - Cassandra 
    - Mongodb
- Interaction Visualizatoin Execution Development
    - HCatalog (Meta Table - Shared Schema)
    - Lucene (Full Text Searching)
    - Hama  (Books Synchronize)
    - Crunch (Map reduce pipelines)
- Data Serialization
    - Avro
    - Thrift
- Data Intelligence 
    - Drill
    - Mahout
- Data Integration
    - Sqoop
    - Flume
    - Chukwa
- Management, Monitoring, Orchestration
    - Zookeeper
    - Ambari
    - Oozie

### Incubator Projects:

    http://incubator.apache.org/projects/ 


### To browse name node:

    hnname:50070

### A simple Mapreducer example

    $ hadoop/bin/hadoop fs -mkdir /data
    $ hadoop/bin/hadoop fs -copyFromLocal words.txt /data
    $ hadoop/bin/hadoop jar hadoop/hadoop*examples*.jar wordcount /data/words.txt /data/resuts

### Installation Single Node Cluster
   
    $ sudo apt-get install openssh-server
    $ ssh hnname

    @ Name Node
    // Authorize and create ssh keys

    $ ssh-keygen
    $ cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
    $ ssh localhost 

    // Copy keys to our client server
    $ ssh-copy-id -i ~/.ssh/id_rsa.pub web@hncclient
    $ ssh hnclient









    



    







