Allow Apache (httpd) database access with SELinux:

```setsebool -P httpd_can_network_connect_db on```

Install PHP with MySQL support and restart Apache:

```
sudo yum install php php-mysql
sudo systemctl restart httpd.service
```

Test PHP processing:

Create a new PHP file: sudo vim /var/www/html/info.php and add this code in the contents:

```
<?php
phpinfo();
?>
```

**Save and close.**

Verify by opening http://your server's IP address/info.php in your browser.

Create MySQL/MariaDB Database & Tables:

Log in: mysql -u root -p

**Database Commands:**

```
   SHOW DATABASES;
   CREATE DATABASE dbname;
   SHOW DATABASES;
   USE tblename;
   INSERT...VALUES
   SELECT * FROM tblname
```

PHP and MySQL Integration:

Create a MySQL user:

GRANT ALL PRIVILEGES ON pets.* To 'user'@'localhost' IDENTIFIED BY 'password';
Exit MySQL.