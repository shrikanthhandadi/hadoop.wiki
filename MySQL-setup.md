
# Install MySQL

## Install MySQL server
This will cover setting up password for root
```
sudo apt-get update
sudo apt-get install mysql-server
```
### Configure for user
Here you will be able to update password for root & few security related settings. 
```
mysql_secure_installation
```
### Allow remote connection to the servers
Comment out the line `bind-address           = 127.0.0.1` in below file & then restart the server.

```
sudo vi /etc/mysql/mysql.conf.d/mysqld.cnf
sudo service mysql restart
```
### Check server status/stop/start/restart commands
```
sudo service mysql status
sudo service mysql stop
sudo service mysql start
sudo service mysql restart
sudo /etc/init.d/mysql restart
```
### Connect to server locally (no client needed)
```
mysql --user root -p
```
### Create a DBA user
This version of MySQL server will not allow remote connection on root user. Below command creates a sample user
```
mysql> CREATE USER 'dbauser'@'%' IDENTIFIED BY 'dbauser';
mysql> GRANT ALL PRIVILEGES ON *.* TO 'dbauser'@'%' WITH GRANT OPTION;

mysql> CREATE USER 'rwuser'@'%' IDENTIFIED BY 'rwuser';
mysql> GRANT CREATE, INSERT, DELETE, UPDATE, DROP ON *.* TO 'rwuser'@'%' WITH GRANT OPTION;
```
## Install MySQL client
```
sudo apt-get install mysql-client
```
### Connect remotely
```
mysql -u dbauser-p -h server1.exp.com
mysql -u rwuser -p -h server1.exp.com
```

