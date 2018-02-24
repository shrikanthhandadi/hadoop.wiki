
#### Start the hadoop server
* Login as a sudoer & part of hadoop group
```
ssh shrikanth@localhost
```

* Set the mode
```
export mode=pseudo
```

* Start the fully or pseudo server depending on your preference. Not that you should have sudo access.

```
/usr/local/hadoop/bin/start-$mode

```
* Now verify all the processes are up from below list using `sudo jps`. Any one down you should check $HADOOP_HOME/logs directory.
``` output:
shrikanth@server1:~$ sudo jps
[sudo] password for shrikanth:
34225 DataNode
34452 SecondaryNameNode
34102 NameNode
34697 ResourceManager
34890 NodeManager
35246 JobHistoryServer
```

#### Setup initial folders
* Login as hdfs
```
ssh hdfs@localhost
```

* Create the root hdfs directory & hduser directory with owner assignment
```
export HADOOP_HOME=/usr/local/hadoop/current
PATH=$HADOOP_HOME/bin:$PATH
kinit -k -t /usr/local/hadoop/secure/keytabs/hdfs.keytab hdfs/server1.exp.com
hadoop fs -mkdir -p /user/hduser
hadoop fs -chown hduser:hadoop /user/hduser
hadoop fs -chmod -R 777 /tmp/
hadoop fs -ls /user/hduser

```

#### Client side checkouts

* Login as hduser
```
ssh hduser@localhost
```

* Create the hduser keytab if not exists
```
mkdir -p ~/secure/keytabs
cd ~/secure/keytabs
kadmin -p kadmin1/admin -q "addprinc -policy user -randkey hduser"
kadmin -p kadmin1/admin -q "ktadd -k /home/hduser/secure/keytabs/hduser.keytab hduser"

```

* Now create a sample text & copy under hduser
```
kinit -kt ~/secure/keytabs/hduser.keytab hduser
sh -c 'echo "Sample file for word count \nword count sample \ncount">/tmp/sample.txt'
export HADOOP_HOME=/usr/local/hadoop/current
PATH=$HADOOP_HOME/bin:$PATH
hadoop fs -mkdir input
hadoop fs -copyFromLocal /tmp/sample.txt input/
hadoop fs -cat input/sample.txt

```

#### Run wordcount map reduce program
Map reduce program is included in hadoop package
```
hadoop fs -rm -rf out/1
hadoop fs -mkdir -p out/1
hadoop jar /usr/local/hadoop/current/share/hadoop/mapreduce/hadoop-mapreduce-examples-3.0.0.jar wordcount input output/1
hadoop fs -ls output/1

```
