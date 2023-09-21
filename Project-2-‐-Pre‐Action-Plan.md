Pre-Reqs

Wire both HA boxes to OPT, and the WEB02 box to LAN

Add a “nicholas” user on all new boxes, give that user sudo priveledges

Network the new centos7 box

Network the new Ubuntu boxes using Netplan. 



Networking

Configure OPT network on vyos01 and vyos2 

Configure NAT and DNS forwarding for new boxes

Configure VRRP for OPT network 



Web02

Install, start, and enable HTTPD on Web02, and open the firewall to HTTP port 80

Add Web02 Identifier to index.html 


HA Proxy / Load Balancer 

Configure HA Proxy service

Configure Keepalived service 

** Change NAT to account for the load balancer 



