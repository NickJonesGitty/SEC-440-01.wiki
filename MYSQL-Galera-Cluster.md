# Pre-Lab

**Assure these steps are completed for each new database server:**

_i._ Set the network adapter for **U1, U2, & U3** to **LAN**

_ii._ Set each machine **hostname**, and **add a sudo user** 

_iii._ **Configure netplan** according to **prior network assignments** or network plan

_iv._ ```Try``` and ```Apply``` the netplan configuration, and **ping 8.8.8.8 and google.com**


## MariaDB Configuration 

_i._ Install MariaDB 

``` sudo apt update ```

```sudo apt install mariadb-server```

_ii._ Configure MariaDB on U1

Comment out the following line from /etc/mysql/mariadb.conf.d/50-server.cnf

_iii._ Add the following configuration to the bottom of the file:

```
conf
Copy code
[galera]
wsrep_on = ON
wsrep_provider = /usr/lib/galera/libgalera_smm.so
wsrep_node_name = "u1"
wsrep_node_address = "10.0.5.201"
wsrep_cluster_name = "JM Galera Cluster"
wsrep_cluster_address = "gcomm://10.0.5.201,10.0.5.202,10.0.5.203"
binlog_format = row
log_error = /var/log/mysql/error.log
default_storage_engine = InnoDB
innodb_autoinc_lock_mode = 2
```

Make sure 
bind-address = 0.0.0.0

# Optional Settings:
wsrep_provider_options = "gcache.size=300M;gcache.page_size=300M"
wsrep_slave_threads = 4
wsrep_sst_method = rsync
Test the service:

bash
Copy code
sudo galera_new_cluster
sudo systemctl status mariadb.service # should be active now
Check the cluster size:

bash
Copy code
sudo mysql -u root -p -e "SHOW STATUS LIKE 'wsrep_cluster_size'"
2.3 Configure MariaDB on U2 & U3
On U2 and U3, install MariaDB:

bash
Copy code
sudo apt update -y
sudo apt install mariadb-server -y
Edit the /etc/mysql/mariadb.conf.d/50-server.cnf file:

bash
Copy code
sudo vim /etc/mysql/mariadb.conf.d/50-server.cnf
Comment out the bind address and add the following:

conf
Copy code
# image
Note the unique NODE ADDRESS and NAME for each box.

Only on U1:

After configuring the cluster, run:

bash
Copy code
sudo mysql_secure_installation
Step 3: Database Configuration With Galera
3.1 Configure Basics on U1
Hardwire
Assign IP information
Create user and change passwords
Change hostname
Install Mariadb-server
3.2 Edit Configuration Files on U1
Edit /etc/mysql/mariadb.conf.d/50-server.cnf:

bash
Copy code
sudo vim /etc/mysql/mariadb.conf.d/50-server.cnf
Comment out the bind-address line and modify /etc/mysql/mariadb.conf.d/60-galera.cnf:

conf
Copy code
# image
Run the following command:

bash
Copy code
sudo galera_new_cluster
Start and enable the MariaDB service:

bash
Copy code
sudo mysql -u root -p -e "SHOW STATUS LIKE 'wsrep_cluster_size'"
Repeat the steps for U2 and U3 with appropriate IP and hostname information.

Step 4: HAProxy Configuration
Edit HAProxy config files on both ha1 & ha2:

bash
Copy code
sudo vim /etc/haproxy/haproxy.cfg