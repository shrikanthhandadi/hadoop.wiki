### Checkout

* Make sure hadoop is in your path
```
sh -c 'echo "#hadoop related entries\nPATH=/usr/local/hadoop/current/bin:\$PATH\n"' >> .bash_profile
source .bash_profile

```
* Start the fully or pseudo server depending on your preference. Not that you should have sudo access.

```
/usr/local/hadoop/bin/start-pseudo
or
/usr/local/hadoop/bin/start-fully

```

* Create the root hdfs directory & hduser directory with owner assignment
```
ssh hdfs@server1.exp.com
kinit -k -t /usr/local/hadoop/secure/keytabs/hdfs.keytab hdfs/server1.exp.com
/usr/local/hadoop/current/bin/hadoop fs -mkdir -p /user/hduser
/usr/local/hadoop/current/bin/hadoop fs -chown hduser:hadoop /user/hduser

```

* Now create a sample text & copy under hduser
```
kinit hduser
sh -c 'echo "1 \n2 \n3 \n">/tmp/sample.txt'
/usr/local/hadoop/current/bin/hadoop fs -copyFromLocal /tmp/sample.txt
/usr/local/hadoop/current/bin/hadoop fs -cat sample.txt

```
