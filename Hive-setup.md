###Introduction
Hive is DBMS style of interface for Hive developed by Facebook that you can learn more in official website. Below page walks you through how to setup Hive in Ubuntu. 
This guide assumes you have working installation of Hadoop.

### Prerequisites 
#### Set up Java as described in another page

#### Install MySQL

##### Install MySQL server
This will cover setting up password for root
```
sudo apt-get update
sudo apt-get install mysql-server
```
##### Configure for user
Here you will be able to update password for root & few security related settings. 
```
mysql_secure_installation
```
##### Check server status/stop/start commands
```
sudo service mysql status
sudo service mysql stop
sudo service mysql start
sudo /etc/init.d/mysql restart
```
##### Connect to server locally (no client needed)
```
mysql --user root -p
```
##### Install MySQL client
```
sudo apt-get install mysql-client
```
##### Connect remotely


