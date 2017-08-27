### Create startup scripts
* Create bin directory
```
mkdir /usr/local/hadoop/bin
```

* Create the start-pseudo
```
echo "sudo -H -u hdfs bash -c '/usr/local/hadoop/current/sbin/start-dfs.sh'" > /usr/local/hadoop/bin/start-dfs

echo "sudo -H -u yarn bash -c '/usr/local/hadoop/current/sbin/start-yarn.sh'" > /usr/local/hadoop/bin/start-yarn

echo "sudo -H -u mapred bash -c '/usr/local/hadoop/current/sbin/mr-jobhistory-daemon.sh start historyserver'" > /usr/local/hadoop/bin/start-mapred-hist

sh -c 'echo "PWD=/usr/local/hadoop\n$PWD/start-dfs\n$PWD/start-yarn\n$PWD/start-mapred-hist" > /usr/local/hadoop/bin/start-all'

sh -c 'echo "sudo -H -u root rm /usr/local/hadoop/current\nsudo -H -u root ln -s /usr/local/hadoop/pseudo/hadoop-2.8.1 /usr/local/hadoop/current\n/usr/local/hadoop/bin/start-all" > /usr/local/hadoop/bin/start-pseudo'

sh -c 'echo "sudo -H -u root rm /usr/local/hadoop/current\nsudo -H -u root ln -s /usr/local/hadoop/fully/hadoop-2.8.1 /usr/local/hadoop/current\n/usr/local/hadoop/bin/start-all" > /usr/local/hadoop/bin/start-fully'

echo "sudo -H -u hdfs bash -c '/usr/local/hadoop/current/sbin/stop-dfs.sh'" > /usr/local/hadoop/bin/stop-dfs

echo "sudo -H -u yarn bash -c '/usr/local/hadoop/current/sbin/stop-yarn.sh'" > /usr/local/hadoop/bin/stop-yarn

echo "sudo -H -u mapred bash -c '/usr/local/hadoop/current/sbin/mr-jobhistory-daemon.sh stop historyserver'" > /usr/local/hadoop/bin/stop-mapred-hist

sh -c 'echo "PWD=/usr/local/hadoop/bin\n$PWD/stop-dfs\n$PWD/stop-yarn\n$PWD/stop-mapred-hist" > /usr/local/hadoop/bin/stop-all'

sh -c 'echo "sudo -H -u root rm /usr/local/hadoop/current\nsudo -H -u root ln -s /usr/local/hadoop/pseudo/hadoop-2.8.1 /usr/local/hadoop/current\n/usr/local/hadoop/bin/stop-all" > /usr/local/hadoop/bin/stop-pseudo'

sh -c 'echo "sudo -H -u root rm /usr/local/hadoop/current\nsudo -H -u root ln -s /usr/local/hadoop/fully/hadoop-2.8.1 /usr/local/hadoop/current\n/usr/local/hadoop/bin/stop-all" > /usr/local/hadoop/bin/stop-fully'

chmod 744 /usr/local/hadoop/bin/*

```