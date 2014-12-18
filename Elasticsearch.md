## Tutorial

[Video 1](https://www.youtube.com/watch?v=FvMdcqQGmCA)  
[Video 2](https://www.youtube.com/watch?v=3xb1dHLg-Lk)  
[Tutorial 1](http://www.elasticsearchtutorial.com/elasticsearch-in-5-minutes.html)  


## Installation

    $ cd /tmp
    $ sudo apt-get update
    $ sudo apt-get install openjdk-7-jre-headless -y 
    $ wget https://download.elasticsearch.org/elasticsearch/elasticsearch/elasticsearch-1.4.1.deb
    $ sudo dpkg -i elasticsearch-1.4.1.deb

    $ sudo service elasticsearch start
     
    $ curl localhost:9200

```json
{
  "status" : 200,
  "name" : "Bob",
  "cluster_name" : "elasticsearch",
  "version" : {
    "number" : "1.4.1",
    "build_hash" : "89d3241d670db65f994242c8e8383b169779e2d4",
    "build_timestamp" : "2014-11-26T15:49:29Z",
    "build_snapshot" : false,
    "lucene_version" : "4.10.2"
  },
  "tagline" : "You Know, for Search"
}
```

## Securing Elastic Search

http://brudtkuhl.com/securing-elasticsearch/

## Adding (PUT & POST)

     http://localhost:9200/twitter/user/user-1

     {
         "name" : "User One"  
     }


## Retrieving (GET)

     http://localhost:9200/twitter/user/user-1

## Delete (DELETE)

     http://localhost:9200/twitter/user/user-1


## Searching      

     




