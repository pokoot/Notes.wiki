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



   

    



   
















   
     






    


 

    






 


 




   


    


    

  







    



    




