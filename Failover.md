## Automatic Failover With Keepalived

The setup

* virtual ip
* loadbalancer.sandbox.com
* loadbalancerspare.sandbox.com

When the primary `loadbalancer.sandbox.com` dies. The spare part goes up automatically.

    $ apt-get install keepalived

    // Configure settings (LoadBalancer.example.com)  

    $ vi /etc/keepalived/keepalived.conf
    vrrp_instance VI_1 {
        interface eth0
        state MASTER
        virtual_router_id 51
        priority 101
        virtual_ipaddress {
            192.168.56.200
        }
    }

    // Configure settings (LoadBalancerSpare.example.com)  
    $ vi /etc/keepalived/keepalived.conf
    vrrp_instance VI_1 {
        interface eth0
        state MASTER
        virtual_router_id 51
        priority 100
        virtual_ipaddress {
            192.168.56.200
        }
    }

    $ sudo service keepalive start

  









    