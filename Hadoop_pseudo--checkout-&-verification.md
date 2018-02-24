
## Start the hadoop server
* Login using a sudo'er & with group access hadoop group
```
ssh shrikanth@localhost
```

* Set the mode
```
export hdversion=3.0.0
export hdroot=/usr/local/hadoop
export mode=pseudo
export hdhost=server1.exp.com

```

* Start the fully or pseudo server depending on your preference.

```
sudo rm -rf $hdroot/$mode/hadoop-$hdversion/logs/*
$hdroot/$mode/sbin/start-all

```
* Now verify all the processes are up from below list using `sudo jps`. Any one down you should check $HADOOP_HOME/logs directory.
output:
``` 
shrikanth@server1:~$ sudo jps
[sudo] password for shrikanth:
34225 DataNode
34452 SecondaryNameNode
34102 NameNode
34697 ResourceManager
34890 NodeManager
35246 JobHistoryServer
```
* Check the list of web pages which gives details about, node manager, data node, job details.
Note: You should have server1.exp.com mapped in /etc/hosts in Linux or C:\Windows\System32\drivers\etc\hosts in Windows  
Namenode: https://server1.exp.com:50470  
Datanode: https://server1.exp.com:50570  
RM/cluster page: https://server1.exp.com:8090  
Job history: https://server1.exp.com:19890  

Note: For stopping hadoop you can use below command & you can verify the clean stop executing `sudo jps`.
```
$hdroot/$mode/sbin/stop-all

```

## Setup initial HDFS folders using hdfs login.

* Login as hdfs
```
ssh hdfs@$hdhost
```
* Now set the env
```
export hdversion=3.0.0
export hdroot=/usr/local/hadoop
export mode=pseudo
export hdhost=server1.exp.com

```

* Create the root hdfs directory & hduser directory with owner assignment
```
export HADOOP_HOME=$hdroot/$mode/hadoop-$hdversion
PATH=$HADOOP_HOME/bin:$PATH
kinit -k -t /usr/local/hadoop/pseudo/secure/keytabs/hdfs.keytab hdfs/$hdhost
hadoop fs -mkdir -p /user/hduser
hadoop fs -chown hduser:hadoop /user/hduser
hadoop fs -chmod -R 777 /tmp/
hadoop fs -ls /user/hduser

```

## Client side checkouts using hduser & running map-reduce example

* Login as hduser
```
ssh hduser@$hdhost
```

* Set the mode
```
export hdversion=3.0.0
export hdroot=/usr/local/hadoop
export mode=pseudo
export kpass=1

```
* Create the hduser keytab if not exists
```
mkdir -p ~/secure/keytabs
cd ~/secure/keytabs
echo $kpass | kadmin -p kadmin1/admin -q "addprinc -policy user -randkey hduser"
echo $kpass | kadmin -p kadmin1/admin -q "ktadd -k hduser.keytab hduser"

```

* Now create a sample text & copy under hduser
```
kinit -kt ~/secure/keytabs/hduser.keytab hduser
sh -c 'echo "Sample file for word count \nword count sample \ncount">/tmp/sample.txt'
export HADOOP_HOME=$hdroot/$mode/hadoop-$hdversion
PATH=$HADOOP_HOME/bin:$PATH
hadoop fs -mkdir input
hadoop fs -copyFromLocal /tmp/sample.txt input/
hadoop fs -cat input/sample.txt

```

* Run the out of the box provided map reduce program
```
hadoop fs -rm -r output/1
hadoop fs -mkdir -p out/1
hadoop jar $HADOOP_HOME/share/hadoop/mapreduce/hadoop-mapreduce-examples-3.0.0.jar wordcount input output/1
hadoop fs -ls output/1

```
* Verify the program output using command `hadoop fs -cat output/1/part-r-00000`

output:
```
Sample  1
count   3
file    1
for     1
sample  1
word    2
```

