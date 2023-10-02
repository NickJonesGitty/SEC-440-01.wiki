### Pre-Requisites

_i._ **Wire both HA boxes to OPT** _(Load Balancer Network)_, and the WEB02 box to LAN

_ii._ Add a **personal user** on all new boxes, **give that user sudo priveledges**

_iii._ **Network the new centos7 box**

_iv._ **Network the new Ubuntu boxes** using Netplan. 



### Networking

_i._ Configure **OPT** network on **vyos01 and vyos2** 

_ii._ **Configure NAT** and **DNS forwarding** for new boxes

_iii._ Configure **VRRP** for **OPT** network 



### Web Server Configuration

_i._ _Install, start, and enable_ **HTTPD** on Web02, and **open the firewall to HTTP port 80**

_ii._ **Add Web02 Identifier** to index.html (just put something in the inex.html file)


### HA Proxy / Load Balancer 

_i._ **Configure HA Proxy service**

_ii._ **Configure Keepalived service** 

**Change NAT to account for the load balancer 



