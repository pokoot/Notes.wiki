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


### Browse Hadoop Common URL's

    (Name Node) http://hnname:50070
    (Job Tracker) http://hnname:50030
    (Task Tracker) http://hnname:50060

### Mapreducer Example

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

    // Install Java 7 (Prefered)
    $ sudo apt-get install openjdk-7-jdk
    $ java -version

    // Install Java 7 SE (Optional)
    $ sudo add-apt-repository ppa:webupd8team/java
    $ sudo apt-get udpate
    $ sudo apt-get install oracle-java7-installer

    // Download hadoop   
    $ wget http://mirror.nus.edu.sg/apache/hadoop/common/hadoop-1.2.1/hadoop-1.2.1-bin.tar.gz
    $ tar -zxvf hadoop-1.2.1-bin.tar.gz
    $ sudo cp -r hadoop-1.2.1 /usr/local/hadoop

    // Edit .bashrc
    $ sudo vi $HOME/.bashrc

    export HADOOP_PREFIX=/usr/local/hadoop
    export PATH=$PATH:$HADOOP_PREFIX/bin
 
    save it.

    // Execute and check Path
    $ exec bash
    $ $PATH

    // Change hadoop configuration file
    $ sudo vim /user/local/hadoop/conf/hadoop-env.sh

    export JAVA_HOME=/usr/lib/jvm/java-1.7.0-openjdk-amd64
    export HADOOP_OPTS=-Djava.net.preferIPv4Stack=True

    Save it

    // Disable Ipv6
    $ sudo vi /etc/sysctl.conf
    
    net.ipv6.conf.alldisable_upv6 = 1
    net.ipv6.conf.default.disable_ipv6 = 1
    net.ipv6.conf.Io.disable_ipv6 = 1 
  
     Save it.

    // Edit Core Site
    $ sudo vim /user/local/hadoop/conf/core-site.xml

    <configuration>
        <property>  
            <name>fs.default.name</name>
            <value>hdfs://HNName:10001</value>
        </property>
        <property>  
            <name>hadoop.tmp.dir</name>
            <value>/usr/local/hadoop/tmp</value>
        </property>
    </configuration>

    // Edit Mapred-site.xml

    $ sudo vim /user/local/hadoop/conf/mapred-site.xml

    <configuration>
        <property>  
            <name>mapred.job.tracker</name>
            <value>HNName:10002</value>
        </property>      
    </configuration>
    
    Save it

    // Create the tmp directory
    $ sudo mkdir /usr/local/hadoop/tmp    
    $ sudo chown web /usr/local/hadoop/tmp 
      
    // Format name node
    $ hadoop namenode -format

    // Fire hadoop
    $ start-all.sh 
   
    // Check if node is working
    $ jps 

    // Hadoop administration commands
    $ stop-all.sh
    $ hadoop-daemons.sh start namenode 

 
### Installing Hadoop Multi Node 

     // Assumtions
     - HNName (Name Node and Job Tracker)
     - HN2ndName (Secondary Node)
     - HNData1
     - HNData2
     - HNData3
    
     
###  @HNName 

     // Copy Ssh keys
     $ ssh-copy-id i $HOME/.ssh/id_rsa.pub web@HNData1
     $ ssh-copy-id i $HOME/.ssh/id_rsa.pub web@HNData2
     $ ssh-copy-id i $HOME/.ssh/id_rsa.pub web@HNData3
     $ ssh-copy-id i $HOME/.ssh/id_rsa.pub web@HN2ndName

     // Test keys from HNName
     $ ssh HNData1
     $ ssh HNData2
     $ ssh HNData3
     $ ssh HN2ndName

     // Edit masters and Slave
     
     $ sudo vi /usr/local/hadoop/conf/masters

     HN2ndName    

     $ sudo vi /usr/local/hadoop/conf/slaves
 
     HNData1
     HNData2
     HNData3


    $ hadoop namenode -format  
    $ start-dfs.sh
    $ start-mapred.sh









### @HNData1, @HNData2, @HNData3 

     // Point task tracker to job tracker (mapred.site.xml)
     // Point data nodes to name nodes (core-site.xml)
     
     $ sudo vi /usr/local/hadoop/conf/core-site.xml 
   
     <configuratoin>
         <property>
             <name>fs.default.name</name>
             <value>hdfs://HNName:10001</value>
         </property>
         <property>
             <name>hadoop.tmp.dir</name>
             <value>/usr/local/hadoop/tmp</value>
         </property> 
     </configuration>


     $ sudo vi /usr/local/hadoop/conf/mapred-site.xml 

     <configuratoin>
         <property>
             <name>mapred.job.tracker</name>
             <value>HNNAME:10002</value>
         </property>
     </configuration>
     
 
### Decommission A Node 

    $ sudo touch /usr/local/hadoop/excludes
    $ sudo vi /usr/local/hadoop/excludes
   
    HNData3

    $ sudo vi /usr/local/hadoop/conf/core-site.xml

    Add the following : 
    ...
    <property>
      <name>dfs.hosts.exclude</name>
      <value>/usr/local/hadoop/exludes/</value>
    </propery>

    $ hadoop dfsadmin -refreshNodes 

    // Validate the decommissioned node

    http://hnname:50070/dfshealth.jsp

    // Start the balancer
    $ start-balancer.sh 

### Troubleshooting Hadoop  

    $HADOOP_PREFIX/logs

    .out file are startup information
    .log file are log file information

    On web browser:
    hndata3:50075/logs

    Check for corruption
    $ fsck

### Data Data Data, Sample datas

* http://www.gutenberg.org
* http://aws.amazon.com/datasets
* http://en.wikipedia.org/wiki/Wikipedia:Database_download
* http://www.infochimps.com/


### Pig Latin

High level data flow scripting language

Load -> Transform -> Result

    custs = LOAD `/data/big/customers` AS (cust_id, region, name);
    sales = LOAD `/data/big/sales` AS (sale_id, cust_id, date, amount);
    salesNA = FILTER custs BY region == 'NORTH AMERICA'
    joined = JOIN custs BY cust_id, salesNA by cust_id;
    grouped = GROUP joined by cust_id;
    summed = FOREACH grouped GENERATE GROUP, 
             SUM(joined.salesNA::amount)
    bigSpenders = FILTER summed BY $1 > 100000;
    sorted = ORDER bigSpender BY $1 DESC
    DUMP sorted;

### Hive

Installation
    
    wget http://www.motorlogy.com/apache/hive/hive-0.13.1/apache-hive-0.13.1-bin.tar.gz
    tar -zxvf apache-hive-0.13.1-bin.tar.gz
    sudo mv apache-hive-0.13.1 /usr/local/hive
    export HIVE_PREFIX=/usr/local/hive
    export PATH=$PATH:$HIVE_PREFIX/bin
    hive    

Example

    hive > CREATE TABLE book(word STRING)
         > ROW FORMAT DELIMITED
         > FIELDS TERMINATED BY ' ' 
         > LINES TERMINATED BY '\n';

    hive > LOAD DATA INPATH 'hdfs:/data/small/data.txt' INTO TABLE book;

    hive > describe book;

    hive > select * from book;
    hive > select count(*) from book;
    hive > select lower(word), count(*) as count 
           from book 
           where lower(substring(word, 1, 1)) = 'w'
           group by word
           having count > 50 
           sort by count desc;


### HBASE

Installation 
    
    wget http://mirrors.advancedhosters.com/apache/hbase/hbase-0.98.6/hbase-0.98.6-hadoop1-bin.tar.gz
    tar -zxvf hbase-0.98.6-hadoop1-bin.tar.gz
    sudo mv hbase-0.98.6-hadoop1-bin
    export HBASE_PREFIX=/usr/local/hbase
    export PATH=$PATH:$HBASE_PREFIX/bin

Configuration

    Change java path
    sudo vi $HBASE_PREFIX/conf/hbase-env.sh

    
    sudo vi $HBASE_PREFIX/conf/hbase-site.xml

    <configuration>
       <property>
           <name>hbase.rootdir</name>
           <value>hdfs://HNName:10001/hbase</value>
       </property>
       <property>
           <name>hbase.zookeeper.quorum</name>
           <value>HNZookeeper,HNZookeeper2</value>
       </property>
       <property>
           <name>hbase.cluster.distributed</name>
           <value>false</value>
       </property>
    </configuration>


Running

     http://hnhnmaster:60010

     start-hbase.sh
     local-regionservers.sh start 1 2 3 

     hbase shell

     create 'htest', 'cf'
     put 'htest', 'r1' , 'cf:c1', 'v1'
     put 'htest', 'r2' , 'cf:c2', 'v2'
     put 'htest', 'r3' , 'cf:c3', 'v3'

     scan 'htest
 
     get 'htest', 'r2'

     // update 
     put 'htest', 'r2' 'cf:c2' , 'v2updated' 

     // delete
     delete 'htest', 'r3', 'cf:c3'

     // drop table
     disable 'htest'
     drop 'htest' 

### Sqoop

A transferring tool from HDFS data to SQl or the other way around. 

     sqoop list-databases --connect "jdbc:mysql://localhost" -username root --password root 

     //importing from relational to hdfs
     sqoop import --connect jdbc:mysql://hnclient/demodb --username root --password root --table Movies --target-dir /data/small/movies 

     // importing from relational > hdfs > hive 
     sqoop import --connect "jdbc:sqlserver://192.168.0.12:14323;database=demodb" --username sa --password root --table Movies --hive-import  --columns "Name, Year, Rating" -m 1

     // Export
     sqoop export --connect "jdbc:sqlserver://192.168.0.12:1433;database=demodb" --username sa --password root --export-dir /data/big/output/part-00000 --table HadoopResults --input-fields-terminated-by '\t'

### Cloudera 

     http://www.cloudera.com/content/support/en/downloads.html

     http://www.cloudera.com/content/support/en/downloads/quickstart_vms/cdh-5-1-x1.html


### Amazon EMR

     EC2 for processing
     S3 for data storage
     EMR Elastic Map Reduce

     http://aws.amazon.com

### Microsoft HDInsight

    HD - Hadoop Distribution


    https://azure.microsoft.com/en-us/pricing/free-trial/




     





   







     

 












     
    
 
     
    

 








    


     






   

    


  

    
    




    





         








    