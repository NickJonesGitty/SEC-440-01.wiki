###Pre-Lab

Two Ubuntu systems are available, allowing us to set up a redundant load balancer pair. Installed on both HA1 and HA2, its configuration involves editing the haproxy.cfg file and adding specific lines. This ensures a redundant load balancing setup, minimizing the risk of a single point of failure.

###HAProxy

Install HAProxy on both HA1 and HA2. Update the installer if necessary.

Edit the haproxy.cfg file.

Add the specified lines at the end of the file (refer to the image).

Restart the HAProxy service.

If not enabled, enable the HAProxy service.

###Keepalived

Installed on both HA1 and HA2, Keepalived contributes to high availability by managing the IP failover between systems. The configuration involves creating the keepalived.conf file with specific lines, including differences for HA1 and HA2. Restarting the service and enabling it completes the setup for enhanced system reliability.