## Introduction
Hive is DBMS style of interface for Hive developed by Facebook that you can learn more in official website. Below page walks you through how to setup Hive in Ubuntu. 
This guide assumes you have working installation of Hadoop.

## Prerequisites 
* Hadoop either in pseudo/fully mode installed  -hive to be installed on same host
* [Setup Java](https://github.com/shrikanthhandadi/hadoop/wiki/Java-setup)
* [Setup MySQL](https://github.com/shrikanthhandadi/hadoop/wiki/MySQL-setup)

## Install Hive
* Set the base host & folder
```
export hivehost=server1.exp.com
export hiveroot=/usr/local/hive
```

* Login using sudo'er to one of hadoop host where hadoop installed.
```
ssh shrikanth@$hivehost
```

* Create user hive 
Hive is the user which will be used for all setup & run
```
sudo useradd -s /bin/bash -m -G hadoop hive
sudo passwd hive
```

* Create parent folder & set permission
Create folder hive under /usr/local -with owner as hive. You should be logged in as user with sudo access
```
sudo mkdir /usr/local/hive
sudo chown hadoop:hive /usr/local/hive
```

* Switch to the hive user. 
We are going to use user `hive` to install the server & same will be used for running to keep it simple. 
```ssh hive@localhost```

* Set the environment variables
```
export hivehost=server1.exp.com
export mysqlhost=server1.exp.com
export hdhome=/usr/local/hadoop/current
export hiveroot=/usr/local/hive
export hiveversion=2.3.2
export hivehome=$hiveroot/hive-$hiveversion
```

* Download Hive
You can download the latest available. Below is the once should suffice the goal of this guide.
```
wget -P ~/downloads/hive/ http://www-eu.apache.org/dist/hive/hive-$hiveversion/apache-hive-$hiveversion-bin.tar.gz
```

* Extract to the target directory
```
tar -xzvf ~/downloads/hive/apache-hive-2.3.2-bin.tar.gz -C $hiveroot/
```

* User principle & Keytab setup
Hive server would be secured via kerberos authentication. Below commands for creating service user hive & with keytab file. You should have kadmin credentials. 
```
mkdir -p $hiveroot/secure/keytabs
echo $kpass | kadmin -p kadmin1/admin -q "addprinc -policy service -randkey hive/$hivehost" 
echo $kpass | kadmin -p kadmin1/admin -q "ktadd -k /usr/local/hive/secure/keytabs/hive.keytab -randkey hive/$hivehost"
```
Verify the keytab
```
klist -k -t $hiveroot/secure/keytabs/hive.keytab
kinit -k -t $hiveroot/secure/keytabs/hive.keytab hive/$hivehost
klist
```

* Update the hive-site.xml 
Update for metastore database details. Kerberos details
```
sh -c 'echo "<configuration>\n\t<property>\n\t\t<name>javax.jdo.option.ConnectionURL</name>\n\t\t<value>jdbc:mysql://$mysqlhost:3306/hivemetastore</value>\n\t\t<description>metadata is stored in a MySQL server</description>\n\t</property>\n\t<property>\n\t\t<name>javax.jdo.option.ConnectionDriverName</name>\n\t\t<value>com.mysql.jdbc.Driver</value>\n\t\t<description>MySQL JDBC driver class</description>\n\t</property>\n\t<property>\n\t\t<name>javax.jdo.option.ConnectionUserName</name>\n\t\t<value>rwuser</value>\n\t\t<description>user name for connecting to mysql server</description>\n\t</property>\n\t<property>\n\t\t<name>javax.jdo.option.ConnectionPassword</name>\n\t\t<value>rwuser</value>\n\t\t<description>password for connecting to mysql server</description>\n\t</property>\n\n<!-- Hive Execution Parameters -->\n  <property>\n\t  <name>mapred.reduce.tasks</name>\n\t  <value>-1</value>\n\t  <description>The default number of reduce tasks per job.</description>\n  </property>\n  <property>\n\t  <name>hive.exec.scratchdir</name>\n\t  <value>/tmp/hive</value>\n\t  <description>Scratch space for Hive jobs</description>\n  </property>\n  <property>\n\t  <name>hive.metastore.warehouse.dir</name>\n\t  <value>/user/hive/hivewarehouse</value>\n\t  <description>location of default database for the warehouse</description>\n  </property>\n  <property>\n\t  <name>hive.enforce.bucketing</name>\n\t  <value>true</value>\n\t  <description>Whether bucketing is enforced. If true, while inserting into the table, bucketing is enforced. </description>\n  </property>\n\t<property>\n\t\t<name>hive.server2.authentication</name>\n\t\t<value>KERBEROS</value>\n\t</property>\n\t<property>\n\t\t<name>hive.server2.authentication.kerberos.principal</name>\n\t\t<value>hive/_HOST@EXP.COM</value>\n\t</property>\n\t<property>\n\t\t<name>hive.server2.authentication.kerberos.keytab</name>\n\t\t<value>/usr/local/hive/secure/keytabs/hive.keytab</value>\n\t</property>\n\t<property>\n\t\t<name>hive.server2.enable.impersonation</name>\n\t\t<value>true</value>\n\t</property>\n</configuration>\n" >  $hivehome/conf/hive-site.xml'

sed -i 's/\t/    /g' $hivehome/conf/hive-site.xml
```

* Include my sql jar
```
wget -P $hivehome/lib https://repo.maven.apache.org/maven2/mysql/mysql-connector-java/5.1.45/mysql-connector-java-5.1.45.jar
```

* Create meta store database & table in MySQL DB manually
```
cd $hivehome/scripts/metastore/upgrade/mysql
```
login to mysql `mysql -u rwuser -p -h $mysqlhost` & execute below SQL script
```
drop database IF EXISTS hivemetastore;
create database hivemetastore;
use hivemetastore;
source hive-schema-2.3.0.mysql.sql;
```

* Setup start & stop script   
Create bin folder `mkdir $hiveroot/sbin`  

Create start script
```
echo "sudo -H -u hive bash -c 'export HADOOP_HOME=$hdhome;$hivehome/bin/hiveserver2 &'" > $hiveroot/sbin/start-hiveserver
```

Create stop script
```
echo "ps aux | grep -i hiveserver | awk {'print \$2'} | xargs kill -15" > $hiveroot/sbin/stop-script
echo "sudo -H -u hive bash -c 'export HADOOP_HOME=$hdhome;$hiveroot/sbin/stop-script'" > $hiveroot/sbin/stop-hiveserver
```

* set file & folder permissions
```
chown -R hive:hadoop $hiveroot
chmod 754 $hiveroot/sbin/*

```

## Start & verify the server
You can login using any sudo-er + hadoop group login & then execute below command and check logs.

* Start stop server   

Start server `/usr/local/hive/sbin/start-hiveserver` 

Check the logs `less /tmp/hive/hive.log`  

Stop the server `/usr/local/hive/sbin/stop-hiveserver`  

* Check web access on below port/context  
http://server1.exp.com:10002/

## Client with test table
* Create the hive user with key tabs
```
sudo useradd -m -s /bin/bash -G hadoop hiveuser
sudo passwd hiveuser
```
* Login & create keytabs
```
ssh hiveuser@server1.exp.com

kadmin -p kadmin1/admin -q "addprnc -policy user -randkey hiveuser"
mkdir -p ~/secure/keytabs
kadmin -p kadmin1/admin -q "ktadd -k /home/hiveuser/secure/keytabs/hiveuser.keytab hiveuser"
```

* Create the test table & insert values
```
kinit -kt ~/secure/keytabs/hiveuser.keytab hiveuser
export  HIVE_HOME=/usr/local/hive/hive-2.3.2
PATH=$HIVE_HOME/bin:$PATH
alias hive2='beeline -u "jdbc:hive2://server1.exp.com:10000/default;principal=hive/server1.exp.com@EXP.COM" --hiveconf hive.resultset.use.unique.column.names=false'

```
```
create tab(name string, value integer);
insert into tab values ("name1", 123);
insert into tab values ("name2", 456);
select sum(value) from tab;
```
