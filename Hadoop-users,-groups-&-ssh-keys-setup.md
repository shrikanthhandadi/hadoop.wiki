## Assuming host as hdhost environment variable
* Set the host name you want to set up Hadoop.
```
export hdhost=server1.exp.com

```
## Create users


* Login using sudo'er account `ssh shrikanth@$hdhost`

* Add group hadoop
***hadoop*** - the group where all hadoop application & deployment user ids will fall under  

``` 
sudo addgroup hadoop
sudo usermod -a -G hadoop shrikanth

```

* Create all the user ids to be used for starting & check-out Hadoop 
Below are the list of user ids with description. All are **regular** user ids.

***hdfs*** - user id which would be used to run namenode, secondary namenode & datanode applications   
***yarn*** - user id which would be used to run resource manager & node manager  
***mapred*** - user id which would be used to run  job history server  
***hduser*** - test hadoop user  

Commands:
```
sudo useradd -m -s /bin/bash -G hadoop hdfs
sudo passwd hdfs

sudo useradd -m -s /bin/bash -G hadoop yarn
sudo passwd yarn

sudo useradd -m -s /bin/bash -G hadoop mapred
sudo passwd mapred

sudo useradd -m -s /bin/bash -G hadoop hduser
sudo passwd hduser

``` 

## Enable password less logins using ssh-keys

* Enable for hdfs by login using `ssh hdfs@$hdhost`
Execute below commands:
```
export  hdhost=server1.exp.com
ssh-keygen -t rsa
ssh-copy-id -i hdfs@$hdhost
```
* Enable for yarn by login using `ssh yarn@$hdhost`
Execute below commands:
```
export  hdhost=server1.exp.com
ssh-keygen -t rsa
ssh-copy-id -i yarn@$hdhost
```

* Verify the same by logging-in again using ssh. This time it should not ask password.
```
export  hdhost=server1.exp.com
ssh hdfs@$hdhost
```
