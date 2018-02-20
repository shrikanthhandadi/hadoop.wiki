### Create startup scripts
* Set Hadoop version
```
export hdversion=3.0.0
```

* Refresh bin directory
```
sudo rm -rf /usr/local/hadoop/bin
sudo mkdir /usr/local/hadoop/bin
sudo chown hdrtuser:hdrt /usr/local/hadoop/bin
```

* Create the start scripts
```
echo "sudo -H -u hdfs bash -c '/usr/local/hadoop/current/sbin/start-dfs.sh'" > /usr/local/hadoop/bin/start-dfs

echo "sudo -H -u yarn bash -c '/usr/local/hadoop/current/sbin/start-yarn.sh'" > /usr/local/hadoop/bin/start-yarn

echo "sudo -H -u mapred bash -c '/usr/local/hadoop/current/sbin/mr-jobhistory-daemon.sh start historyserver'" > /usr/local/hadoop/bin/start-mapred-hist

sh -c 'echo "PWD=/usr/local/hadoop\n$PWD/start-dfs\n$PWD/start-yarn\n$PWD/start-mapred-hist" > /usr/local/hadoop/bin/start-all'

sh -c -e 'echo "sudo -H -u root rm /usr/local/hadoop/current\nsudo -H -u root ln -s /usr/local/hadoop/pseudo/hadoop-$hdversion /usr/local/hadoop/current\n/usr/local/hadoop/bin/start-all" > /usr/local/hadoop/bin/start-pseudo'

sh -c -e 'echo "sudo -H -u root rm /usr/local/hadoop/current\nsudo -H -u root ln -s /usr/local/hadoop/fully/hadoop-$hdversion /usr/local/hadoop/current\n/usr/local/hadoop/bin/start-all" > /usr/local/hadoop/bin/start-fully'

```
* Create the stop scripts
```

echo "sudo -H -u hdfs bash -c '/usr/local/hadoop/current/sbin/stop-dfs.sh'" > /usr/local/hadoop/bin/stop-dfs

echo "sudo -H -u yarn bash -c '/usr/local/hadoop/current/sbin/stop-yarn.sh'" > /usr/local/hadoop/bin/stop-yarn

echo "sudo -H -u mapred bash -c '/usr/local/hadoop/current/sbin/mr-jobhistory-daemon.sh stop historyserver'" > /usr/local/hadoop/bin/stop-mapred-hist

sh -c 'echo "PWD=/usr/local/hadoop/bin\n$PWD/stop-dfs\n$PWD/stop-yarn\n$PWD/stop-mapred-hist" > /usr/local/hadoop/bin/stop-all'

sh -c -e 'echo "sudo -H -u root rm /usr/local/hadoop/current\nsudo -H -u root ln -s /usr/local/hadoop/pseudo/hadoop-$hdversion /usr/local/hadoop/current\n/usr/local/hadoop/bin/stop-all" > /usr/local/hadoop/bin/stop-pseudo'

sh -c -e 'echo "sudo -H -u root rm /usr/local/hadoop/current\nsudo -H -u root ln -s /usr/local/hadoop/fully/hadoop-$hdversion /usr/local/hadoop/current\n/usr/local/hadoop/bin/stop-all" > /usr/local/hadoop/bin/stop-fully'

chmod 774 /usr/local/hadoop/bin/*

```