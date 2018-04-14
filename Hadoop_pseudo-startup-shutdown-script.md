### Create startup scripts
* Set Hadoop version
```
export hdversion=3.1.0
export hdroot=/usr/local/hadoop
export mode=pseudo
export hdhome=$hdroot/$mode/hadoop-$hdversion

```

* Make bin directory
```
sudo mkdir $hdroot/$mode/sbin
sudo chown shrikanth:hadoop $hdroot/$mode/sbin
```

* Create the start scripts
```
echo "sudo -H -u hdfs bash -c '$hdhome/sbin/start-dfs.sh'" > $hdroot/$mode/sbin/start-all

echo "sudo -H -u yarn bash -c '$hdhome/sbin/start-yarn.sh'" >> $hdroot/$mode/sbin/start-all

echo "sudo -H -u mapred bash -c '$hdhome/bin/mapred --daemon start historyserver'" >> $hdroot/$mode/sbin/start-all

echo "sudo -H -u root rm $hdroot/current" >> $hdroot/$mode/sbin/start-all

echo "sudo -H -u root ln -s $hdhome $hdroot/current" >> $hdroot/$mode/sbin/start-all

```

* Create the stop scripts
```
echo "sudo -H -u hdfs bash -c '$hdhome/sbin/stop-dfs.sh'" > $hdroot/$mode/sbin/stop-all

echo "sudo -H -u yarn bash -c '$hdhome/sbin/stop-yarn.sh'" >> $hdroot/$mode/sbin/stop-all

echo "sudo -H -u mapred bash -c '$hdhome/bin/mapred --daemon stop historyserver'" >> $hdroot/$mode/sbin/stop-all

echo "sudo -H -u root rm $hdroot/current" >> $hdroot/$mode/sbin/stop-all

```

* Set the folder/file permissions
```
sudo chown -R root:hadoop $hdroot/$mode/sbin
sudo chmod -R 754 $hdroot/$mode/sbin
```