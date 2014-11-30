## Dependencies

Most common package I used.

    $ sudo apt-get install tcpdump 
    $ sudo apt-get install htop
    $ sudo apt-get install tree
    $ sudo apt-get install vim
    $ sudo apt-get install vnstat

## Tuning For Network Heavy Load

    $ sudo sysctl -w net.core.somaxconn=100000
    $ sudo sysctl -w net.ipv4.ip_local_port_range="10000 65535"
    $ sudo sysctl -w net.ipv4.tcp_tw_reuse=1
    $ sudo sysctl -w net.ipv4.netfilter.ip_conntrack_tcp_timeout_time_wait=1

 