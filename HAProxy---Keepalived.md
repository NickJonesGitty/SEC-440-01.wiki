## Pre-Lab

_Two Ubuntu systems are available_, allowing us to **set up a redundant load balancer pair**. Installed on both HA1 and HA2, its configuration involves editing the haproxy.cfg file and adding specific lines. This ensures a redundant load balancing setup.

**Use the folloowing resource, or follow the steps below:** [HA - Keepalived]( https://www.redhat.com/sysadmin/keepalived-basics)

## HAProxy

_i._ **Install HAProxy** on both **HA1 and HA2**. Update the installer if necessary to ensure **latest version**

_ii._ **Edit the haproxy.cfg file** -- Add the following section to the file:

```
_frontend http_front _
        _bind *:80_
        _mode tcp_
        _default_backend http_back_
_backend http_back_
        _balance roundrobin_
        _server <hostname> <serverip>:80 check_
        _server2 <hostname> <server2ip>:80 backup_
```

**Example:** _server web01-nicholas 10.0.5.100:80 check_


_iii._ Start, Enable, and/or **Restart the HAProxy service**

_*Check the status of the Load Balancer using systemctl_

## Keepalived

Installed on both HA1 and HA2, Keepalived contributes to high availability by managing the IP failover between systems. The configuration involves creating the keepalived.conf file with specific lines, including differences for HA1 and HA2. Restarting the service and enabling it completes the setup for enhanced system reliability.

_i._ **Install HAProxy** on both **HA1 and HA2**. _Update the installer if necessary_ to ensure **latest version**

_ii._ ***ON BOTH PROXY MACHINES*** Create the _keepalived.conf_ file in the _/etc/keepalived_ directory.

_iii._ **Add the following section** (typically related to IP failover management) to the new configuration file:

**Add these liens on the MASTER Machine:**

```
vrrp_instance VI_1 {
        state MASTER
        interface ens160
        virtual_router_id 51
        priority 200
        advert_int 1
        authentication {
                auth_type PASS
                auth_type <password>
       }
       virtual_ipaddress {
               10.0.6.10/24
       }
}

```

**Add these liens on the BACKUP Machine:**

```
vrrp_instance VI_1 {
        state BACKUP
        interface ens160
        virtual_router_id 51
        priority 100
        advert_int 1
        authentication {
                auth_type PASS
                auth_type <password>
       }
       virtual_ipaddress {
               10.0.6.10/24
       }
}

```

_iii._ Start, Enable, and/or **Restart the Keepalived service**

_This lab centers around implementing a high availability infrastructure using HAProxy for load balancing and Keepalived for IP failover management. Overall, the goal is to establish a robust high availability setup, ensuring effective load balancing and failover management in the event of system disruptions._