## Apache 

[Video](https://www.youtube.com/watch?v=47w66qKY-4k)

    $ sudo apt-get install apache2-utils
 
Things to note  

`n` Number of request to perform  
`c` Number of multiple request to make

Lets start testing

    $ ab -n 100 -c 1 http://groovey.dev/post

Most Important stats.

```bash
Requests per second:    1812.49 [#/sec] (mean)
Time per request:       55.173 [ms] (mean)

Percentage of the requests served within a certain time (ms)
  50%     54
  66%     57
  75%     61
  80%     63
  90%     67
  95%     70
  98%     73
  99%     76
 100%     91 (longest request)

``` 

## Siege

    $ sudo apt-get install siege

    $ siege -c50 -t10s http://127.0.0.1

Multiple urls

    $ vim urls.txt
        http://127.0.0.1/index.php
        http://127.0.0.1/index.php
        http://127.0.0.1/index.php

    $ siege -c50 -t10s -i -f urls.txt


## Sysbench

Careful to run on your machine, This might shoot your bill.

[Tutorial](http://www.howtoforge.com/how-to-benchmark-your-system-cpu-file-io-mysql-with-sysbench)

A tool to test cpu, memory, disk

    $ sudo apt-get install sysbench


Test CPU

    $ sysbench --test=cpu --cpu-max-prime=20000 run


Test FileIO

    $ sysbench --test=fileio --file-total-size=150G prepare
    $ sysbench --test=fileio --file-total-size=150G --file-test-mode=rndrw --init-rng=on --max-time=300 --max-requests=0 run
    $ sysbench --test=fileio --file-total-size=150G cleanup

Test Mysql

    $ sysbench --test=oltp --oltp-table-size=1000000 --mysql-db=test --mysql-user=root --mysql-password=webdevel prepare
    $ sysbench --test=oltp --oltp-table-size=1000000 --mysql-db=test --mysql-user=root --mysql-password=webdevel --max-time=60 --oltp-read-only=on --max-requests=0 --num-threads=8 run
    $ sysbench --test=oltp --mysql-db=test --mysql-user=root --mysql-password=webdevel cleanup
   

  
    
