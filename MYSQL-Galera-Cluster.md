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

**Comment out** the **following line** from /etc/mysql/mariadb.conf.d/50-server.cnf

_iii._ Add the following configuration to the bottom of the file:

```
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

**Make sure bind-address is set to 0.0.0.0**
- bind-address = 0.0.0.0

## Optional Settings:

```
wsrep_provider_options = "gcache.size=300M;gcache.page_size=300M"
wsrep_slave_threads = 4
wsrep_sst_method = rsync
```

**Test the service:**

```
sudo galera_new_cluster
sudo systemctl status mariadb.service
```

Check the cluster size by logging into MYSQL and running: ```sudo mysql -u root -p -e "SHOW STATUS LIKE 'wsrep_cluster_size'"```

Configure MariaDB on U2 & U3, once finished run:


```sudo mysql_secure_installation```

