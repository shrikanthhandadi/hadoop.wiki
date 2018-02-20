#### Start the hadoop server

* Keep logged in as hdrtuser
```
ssh hdrtuser@localhost
```

* Start the fully or pseudo server depending on your preference. Not that you should have sudo access.

```
/usr/local/hadoop/bin/start-pseudo
or
/usr/local/hadoop/bin/start-fully
```
#### Setup initial folders
* Login as hdfs
```
ssh hdfs@localhost
```

* Make sure hadoop is in your path
```
sh -c 'echo "#hadoop related entries\nexport HADOOP_HOME=/usr/local/hadoop/current\nPATH=\$HADOOP_HOME/bin:\$PATH\n"' >> ~/.bash_profile
source ~/.bash_profile
```

* Create the root hdfs directory & hduser directory with owner assignment
```
ssh hdfs@server1.exp.com
kinit -k -t /usr/local/hadoop/secure/keytabs/hdfs.keytab hdfs/server1.exp.com
hadoop fs -mkdir -p /user/hduser
hadoop fs -chown hduser:hdapp /user/hduser
hadoop fs -chmod -R 777 /tmp/
```

#### Client side checkouts

* Login as hduser
```
ssh hduser@localhost
```

* Make sure hadoop is in your path
```
sh -c 'echo "#hadoop related entries\nexport HADOOP_HOME=/usr/local/hadoop/current\nPATH=\$HADOOP_HOME/bin:\$PATH\n"' >> ~/.bash_profile
source ~/.bash_profile
```

* Create the hduser keytab if not exists
```
mkdir -p ~/secure/keytabs
cd ~/secure/keytabs
kadmin -p kadmin1/admin
  addprinc -policy user -randkey hduser
  ktadd -k /home/hduser/secure/keytabs/hduser.keytab hduser
```

* Now create a sample text & copy under hduser
```
kinit -kt ~/secure/keytabs/hduser.keytab hduser
sh -c 'echo "Sample file for word count \nword count sample \ncount">/tmp/sample.txt'
hadoop fs -mkdir input
hadoop fs -copyFromLocal /tmp/sample.txt input/
hadoop fs -cat input/sample.txt
```

#### Run wordcount map reduce program
Map reduce program is included in hadoop package
```
hadoop fs -mkdir -p out/1
hadoop jar /usr/local/hadoop/current/share/hadoop/mapreduce/hadoop-mapreduce-examples-3.0.0.jar wordcount input output/1
```

