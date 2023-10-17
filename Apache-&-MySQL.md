**Allow Apache (httpd) database access with SELinux by running this command on every webserver**

```setsebool -P httpd_can_network_connect_db on```

- **Install PHP** with MySQL support and **restart Apache:**

```
sudo yum install php php-mysql
sudo systemctl restart httpd.service
```

**Test PHP processing:**

- Create a new PHP file: _sudo vim /var/www/html/info.php_ and **add this code to the contents**:

```
<?php
phpinfo();
?>
```

**Save and close.**

**Verify** by opening _http://your server's IP address/info.php_ in a **browser**.

**Create MySQL/MariaDB Database & Tables:**

- Log in: mysql -u root -p

### Database Commands:

```
   SHOW DATABASES;
   CREATE DATABASE dbname;
   SHOW DATABASES;
   USE tblename;
   INSERT...VALUES
   SELECT * FROM tblname
```

### PHP and MySQL Integration:

**Create a MySQL user:**

```GRANT ALL PRIVILEGES ON pets.* To 'user'@'localhost' IDENTIFIED BY 'password';```

Exit MySQL, Apache should be succesfully querying the MySQl database through an apache browser. 