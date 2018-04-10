* Setup the hadoop with `mode=fully` in host server1.exp.com following below steps.  
FYI attribute set
```
export hdhost=server1.exp.com
export hdversion=3.0.0
export hdroot=/usr/local/hadoop
export mode=fully
```
[Hadoop setup](https://github.com/shrikanthhandadi/hadoop/wiki/Hadoop_pseudo-setup)

* Update slaves file
```
sh -c 'echo "server3.exp.com\nserver4.exp.com" > $hdroot/$mode/hadoop-$hdversion/etc/hadoop/slaves'
```

* Update secondary name node in hdfs-site.xml to reflect server2.exp.com  
`vi $hdroot/$mode/hadoop-$version/etc/hadoop/hdfs-site.xml` 
```
    <property>
        <name>dfs.namenode.secondary.http-address</name>
        <value>server2.exp.com:50090</value>
    </property>
```

* Zip & copy the hadoop dir to `server2 server3 server4`
```
ssh shrikanth@server1.exp.com

export hdversion=3.0.0
export hdroot=/usr/local/hadoop
export mode=fully
cd $hdroot/$mode/
sudo tar -cvzf /tmp/hadoop-$hdversion.tz hadoop-$hdversion/* 

scp /tmp/hadoop-$version.tz shrikanth@server2.exp.com:/tmp/
scp /tmp/hadoop-$version.tz shrikanth@server3.exp.com:/tmp/
scp /tmp/hadoop-$version.tz shrikanth@server4.exp.com:/tmp/
```

* Extract to target directories using sudo login  @ `server2 server3 server4`
```
ssh shrikanth@server2.exp.com

export hdversion=3.0.0
export hdroot=/usr/local/hadoop
export mode=fully
cd $hdroot/$mode/

tar -xvzf hadoop-$hdversion.tz 
```
