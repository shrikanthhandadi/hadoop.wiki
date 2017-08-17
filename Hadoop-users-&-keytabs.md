### Introduction
This section describes set of user ids we would use & their responsibilities


#### User groups
***hadoop*** - the group where all hadoop application & deployment user ids will fall under  

* Add user group
``` 
sudo addgroup hadoop
```


#### User IDs
***hadooprt*** - user id used for all deployments, this will be added to sudoer  
***hdfs*** - user id which would be used to run namenode, secondary namenode & datanode applications  
***yarn*** - user id which would be used to run resource manager & node manager  
***mapred*** - user id which would be used to run  job history server  
***hive*** - hive server will be running under this used id  
***hduser1*** - test hadoop user  
***hiveuser1*** - test hive user 

* Add all above users using below commands
```
sudo adduser hadooprt hadoop
sudo useradd -r -s /bin/false -M -G hadoop hdfs
sudo adduser --system --no-create-home hadfs hadoop
sudo adduser --system --no-create-home yarn hadoop
sudo adduser --system --no-create-home mapred hadoop
sudo adduser --system --no-create-home hive hadoop
sudo adduser --system --no-create-home hduser1
sudo adduser --system --no-create-home hiveuser1
sudo usermod -aG sudo hadooprt
```
* Disable login password for all the users & set it to '*K*' - which sets login only by kerberos
```
sudo usermod -p '*K*' hadfs 
sudo usermod -p '*K*' yarn 
sudo usermod -p '*K*' mapred 
sudo usermod -p '*K*' hive 
sudo usermod -p '*K*' hduser1
sudo usermod -p '*K*' hiveuser1
```

#### Keytab files
We use kerberos for services & users to authenticate on each other
Execute below commands over kadmin 

addPrns 111



 