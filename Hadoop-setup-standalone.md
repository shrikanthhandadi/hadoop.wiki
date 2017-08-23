#### Create initial run time

* Login to server using user *hadoopdu*
```
ssh hadoopdu@server1.exp.com
```
* Download hadoop if not exists 
```
wget -P ~/downloads/hadoop http://www-us.apache.org/dist/hadoop/common/hadoop-2.8.1/hadoop-2.8.1.tar.gz
```
* Create the deployment
```
sudo tar -xzvf ~/downloads/hadoop/hadoop-2.8.1.tar.gz -C /usr/local/hadoop/pseudo/
```

* Update core-site.xml
```
sudo sed -i 's/<configuration>/<configuration>\n\t<property>\n\t\t<name>fs.default.name<\/name>\n\t\t<value>hdfs:\/\/server1.exp.com:9000<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>hadoop.security.authentication<\/name>\n\t\t<value>kerberos<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>hadoop.security.authorization<\/name>\n\t\t<value>true<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>hadoop.rpc.protection<\/name>\n\t\t<value>authentication<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>hadoop.proxyuser.superuser.hosts<\/name>\n\t\t<value>*<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>hadoop.proxyuser.superuser.groups<\/name>\n\t\t<value>*<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>hadoop.ssl.keystores.factory.class<\/name>\n\t\t<value>org.apache.hadoop.security.ssl.FileBasedKeyStoresFactory<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>hadoop.ssl.require.client.cert<\/name>\n\t\t<value>false<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>hadoop.ssl.hostname.verifier<\/name>\n\t\t<value>DEFAULT<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>hadoop.ssl.server.conf<\/name>\n\t\t<value>ssl-server.xml<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>hadoop.ssl.client.conf<\/name>\n\t\t<value>ssl-client.xml<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>hadoop.proxyuser.hive.hosts<\/name>\n\t\t<value>*<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>hadoop.proxyuser.hive.groups<\/name>\n\t\t<value>hive<\/value>\n\t<\/property>/'  /usr/local/hadoop/pseudo/hadoop-2.8.1/etc/hadoop/core-site.xml

sudo sed -i 's/\t/    /g'  /usr/local/hadoop/pseudo/hadoop-2.8.1/etc/hadoop/core-site.xml
```

* Update hdfs-site.xml
```
sudo sed -i 's/<configuration>/<configuration>\n\t<property>\n\t\t<name>dfs.replication<\/name>\n\t\t<value>1<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>dfs.namenode.name.dir<\/name>\n\t\t<value>\/usr\/local\/hadoop\/pseudo\/hdfsdata\/name<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>dfs.datanode.data.dir<\/name>\n\t\t<value>\/usr\/local\/hadoop\/pseudo\/hdfsdata\/data<\/value>\n\t<\/property>\n\n\t<!-- General HDFS security config -->\n\t<property>\n\t\t<name>dfs.permissions.superusergroup<\/name>\n\t\t<value>hadoop<\/value>\n\t<\/property>\n\n\t<!-- NameNode related -->\n\t<property>\n\t\t<name>dfs.block.access.token.enable<\/name>\n\t\t<value>true<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>dfs.http.policy<\/name>\n\t\t<value>HTTPS_ONLY<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>dfs.namenode.https-address<\/name>\n\t\t<value>server1.exp.com:50470<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>dfs.https.port<\/name>\n\t\t<value>50470<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>dfs.namenode.keytab.file<\/name>\n\t\t<value>\/usr\/local\/hadoop\/secure\/keytabs\/hdfs.keytab<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>dfs.namenode.kerberos.principal<\/name>\n\t\t<value>hdfs\/_HOST@EXP.COM<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>dfs.namenode.kerberos.internal.spnego.principal<\/name>\n\t\t<value>HTTP\/_HOST@EXP.COM<\/value>\n\t<\/property>\n\n\t<!-- secondary nam related -->\n\t<property>\n\t\t<name>dfs.namenode.secondary.http-address<\/name>\n\t\t<value>server1.exp.com:50090<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>dfs.namenode.secondary.https-port<\/name>\n\t\t<value>50475<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>dfs.secondary.namenode.keytab.file<\/name>\n\t\t<value>\/usr\/local\/hadoop\/secure\/keytabs\/hdfs.keytab<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>dfs.secondary.namenode.kerberos.principal<\/name>\n\t\t<value>hdfs\/_HOST@EXP.COM<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>dfs.secondary.namenode.kerberos.internal.spnego.principal<\/name>\n\t\t<value>HTTP\/_HOST@EXP.COM<\/value>\n\t<\/property>\n\n\t<!-- datanode security -->\n\t<property>\n\t\t<name>dfs.datanode.data.dir.perm<\/name>\n\t\t<value>700<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>dfs.datanode.address<\/name>\n\t\t<value>0.0.0.0:11004<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>dfs.datanode.http.address<\/name>\n\t\t<value>0.0.0.0:11006<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>dfs.datanode.https.address<\/name>\n\t\t<value>0.0.0.0:50570<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>dfs.datanode.keytab.file<\/name>\n\t\t<value>\/usr\/local\/hadoop\/secure\/keytabs\/hdfs.keytab<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>dfs.datanode.kerberos.principal<\/name>\n\t\t<value>hdfs\/_HOST@EXP.COM<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>dfs.encrypt.data.transfer<\/name>\n\t\t<value>false<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>dfs.data.transfer.protection<\/name>\n\t\t<value>authentication<\/value>\n\t<\/property>\n\n\t<property>\n\t\t<name>dfs.webhdfs.enabled<\/name>\n\t\t<value>true<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>dfs.web.authentication.kerberos.principal<\/name>\n\t\t<value>HTTP\/server1.exp.com@EXP.COM<\/value>\n\t<\/property>\n\n\t<property>\n\t\t<name>dfs.https.server.keystore.resource<\/name>\n\t\t<value>ssl-server.xml<\/value>\n\t<\/property>/'  /usr/local/hadoop/pseudo/hadoop-2.8.1/etc/hadoop/hdfs-site.xml

sudo sed -i 's/\t/    /g' /usr/local/hadoop/pseudo/hadoop-2.8.1/etc/hadoop/hdfs-site.xml
```

* Update yarn-site.xml
```
sudo sed -i 's/<configuration>/<configuration>\n\t<property>\n\t\t<name>yarn.nodemanager.aux-services<\/name>\n\t\t<value>mapreduce_shuffle<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>yarn.nodemanager.vmem-pmem-ratio<\/name>\n\t\t<value>4<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>yarn.log-aggregation-enable<\/name>\n\t\t<value>true<\/value>\n\t<\/property>\n\n\t<property>\n\t\t<name>yarn.resourcemanager.keytab<\/name>\n\t\t<value>\/usr\/local\/hadoop\/secure\/keytabs\/yarn.keytab<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>yarn.resourcemanager.principal<\/name>\n\t\t<value>yarn\/_HOST@EXP.COM<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>yarn.nodemanager.keytab<\/name>\n\t\t<value>\/usr\/local\/hadoop\/secure\/keytabs\/yarn.keytab<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>yarn.nodemanager.principal<\/name>\n\t\t<value>yarn\/_HOST@EXP.COM<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>yarn.nodemanager.container-executor.class<\/name>\n\t\t<value>org.apache.hadoop.yarn.server.nodemanager.LinuxContainerExecutor<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>yarn.nodemanager.linux-container-executor.group<\/name>\n\t\t<value>hadoop<\/value>\n\t<\/property>\n\n\t<!-- To enable SSL -->\n\t<property>\n\t\t<name>yarn.http.policy<\/name>\n\t\t<value>HTTPS_ONLY<\/value>\n\t<\/property>/' /usr/local/hadoop/pseudo/hadoop-2.8.1/etc/hadoop/yarn-site.xml

sudo sed -i 's/\t/    /g' /usr/local/hadoop/pseudo/hadoop-2.8.1/etc/hadoop/yarn-site.xml
```

* Update mapred-site.xml
```
sudo cp /usr/local/hadoop/pseudo/hadoop-2.8.1/etc/hadoop/mapred-site.xml.template /usr/local/hadoop/pseudo/hadoop-2.8.1/etc/hadoop/mapred-site.xml

sudo sed -i 's/<configuration>/<configuration>\n\t<property>\n\t\t<name>mapreduce.framework.name<\/name>\n\t\t<value>yarn<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>mapreduce.app-submission.cross-platform<\/name>\n\t\t<value>true<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>mapred.map.child.java.opts<\/name>\n\t\t<value>-Xdebug -Xrunjdwp:transport=dt_socket,address=5001,server=y,suspend=n<\/value>\n\t<\/property>\n\n\t<property>\n\t\t<name>mapreduce.jobhistory.address<\/name>\n\t\t<value>0.0.0.0:10020<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>mapreduce.jobhistory.keytab<\/name>\n\t\t<value>\/usr\/local\/hadoop\/secure\/keytabs\/mapred.keytab<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>mapreduce.jobhistory.principal<\/name>\n\t\t<value>mapred\/server1.exp.com@EXP.COM<\/value>\n\t<\/property>\n\n\t<!-- To enable SSL -->\t\n\t<property>\n\t\t<name>mapreduce.jobhistory.http.policy<\/name>\n\t\t<value>HTTPS_ONLY<\/value>\n\t<\/property>/' /usr/local/hadoop/pseudo/hadoop-2.8.1/etc/hadoop/mapred-site.xml

sudo sed -i 's/\t/    /g' /usr/local/hadoop/pseudo/hadoop-2.8.1/etc/hadoop/mapred-site.xml
```

* Update file container-executor.cfg
```
sudo sh -c 'echo "yarn.nodemanager.linux-container-executor.group=hadoop\nbanned.users=hdfs,yarn,mapred,bin\nallowed.system.users=hduser1\nmin.user.id=1000" > /usr/local/hadoop/pseudo/hadoop-2.8.1/etc/hadoop/container-executor.cfg'

sudo chmod 50 /usr/local/hadoop/pseudo/hadoop-2.8.1/etc/hadoop/container-executor.cfg
```

* Update hadoop-env.sh 
```
sudo sed -i 's/${JAVA_HOME}/\/usr\/lib\/jvm\/java-8-oracle/' /usr/local/hadoop/pseudo/hadoop-2.8.1/etc/hadoop/hadoop-env.sh
```

* Update hadoop-policy.xml
```
sudo sed -i 's/<configuration>/<configuration>\n\t<property>\n\t\t<name>security.inter.tracker.protocol.acl<\/name>\n\t\t<value>*<\/value>\n\t\t<description>ACL for InterTrackerProtocol, which is used by tasktrackers to communicate with the jobtracker.<\/description>\n\t<\/property>/' /usr/local/hadoop/pseudo/hadoop-2.8.1/etc/hadoop/hadoop-policy.xml

sudo sed -i 's/\t/    /g' /usr/local/hadoop/pseudo/hadoop-2.8.1/etc/hadoop/hadoop-policy.xml
```

* Update ssl-client.xml
```
sudo sh -c 'echo "<?xml version=\"1.0\"?>\n<?xml-stylesheet type="text/xsl" href="configuration.xsl"?>\n<!--\n   Licensed to the Apache Software Foundation (ASF) under one or more\n   contributor license agreements.  See the NOTICE file distributed with\n   this work for additional information regarding copyright ownership.\n   The ASF licenses this file to You under the Apache License, Version 2.0\n   (the "License"); you may not use this file except in compliance with\n   the License.  You may obtain a copy of the License at\n       http://www.apache.org/licenses/LICENSE-2.0\n   Unless required by applicable law or agreed to in writing, software\n   distributed under the License is distributed on an "AS IS" BASIS,\n   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.\n   See the License for the specific language governing permissions and\n   limitations under the License.\n-->\n<configuration>\n\t<property>\n\t\t<name>ssl.client.truststore.location</name>\n\t\t<value>/usr/local/hadoop/pseudo/secure/ssl/CLIENT_KEY_LOCATION/all.jks</value>\n\t</property>\n\t<property>\n\t\t<name>ssl.client.truststore.password</name>\n\t\t<value>CLIENT_TRUSTSTORE_PASSWORD</value>\n\t</property>\n\t<property>\n\t\t<name>ssl.client.truststore.type</name>\n\t\t<value>jks</value>\n\t</property>\n\t<property>\n\t\t<name>ssl.client.truststore.reload.interval</name>\n\t\t<value>10000</value>\n\t</property>\n\t<property>\n\t\t<name>ssl.client.keystore.location</name>\n\t\t<value>/usr/local/hadoop/pseudo/secure/ssl/CLIENT_KEY_LOCATION/all.jks</value>\n\t</property>\n\t<property>\n\t\t<name>ssl.client.keystore.password</name>\n\t\t<value></value>\n\t</property>\n\t<property>\n\t\t<name>ssl.client.keystore.keypassword</name>\n\t\t<value></value>\n\t</property>\n\t<property>\n\t\t<name>ssl.client.keystore.type</name>\n\t\t<value>jks</value>\n\t</property>\n</configuration>" > /usr/local/hadoop/pseudo/hadoop-2.8.1/etc/hadoop/ssl-client.xml'

sudo sed -i 's/\t/    /g' /usr/local/hadoop/pseudo/hadoop-2.8.1/etc/hadoop/ssl-client.xml
```

* Update ssl-server.xml
```
sudo sh -c 'echo "<?xml version=\"1.0\"?>\n<?xml-stylesheet type="text/xsl" href="configuration.xsl"?>\n<!--\n\t Licensed to the Apache Software Foundation (ASF) under one or more\n\t contributor license agreements.\tSee the NOTICE file distributed with\n\t this work for additional information regarding copyright ownership.\n\t The ASF licenses this file to You under the Apache License, Version 2.0\n\t (the "License"); you may not use this file except in compliance with\n\t the License.\tYou may obtain a copy of the License at\n\n\t\t\t http://www.apache.org/licenses/LICENSE-2.0\n\n\t Unless required by applicable law or agreed to in writing, software\n\t distributed under the License is distributed on an "AS IS" BASIS,\n\t WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.\n\t See the License for the specific language governing permissions and\n\t limitations under the License.\n-->\n<configuration>\n<property>\n\t<name>ssl.server.truststore.location</name>\n\t<value>/usr/local/hadoop/pseudo/secure/ssl/SERVER_KEY_LOCATION/truststore.jks</value>\n</property>\n<property>\n\t<name>ssl.server.truststore.password</name>\n\t<value>SERVER_TRUSTSTORE_PASSWORD</value>\n</property>\n<property>\n\t<name>ssl.server.truststore.type</name>\n\t<value>jks</value>\n</property>\n<property>\n\t<name>ssl.server.truststore.reload.interval</name>\n\t<value>10000</value>\n</property>\n<property>\n\t<name>ssl.server.keystore.location</name>\n\t<value>/usr/local/hadoop/pseudo/secure/ssl/SERVER_KEY_LOCATION/keystore.jks</value>\n</property>\n<property>\n\t<name>ssl.server.keystore.password</name>\n\t<value>SERVER_STOREPASS_PASSWORD</value>\n</property>\n<property>\n\t<name>ssl.server.keystore.keypassword</name>\n\t<value>SERVER_KEYPASS_PASSWORD</value>\n</property>\n<property>\n\t<name>ssl.server.keystore.type</name>\n\t<value>jks</value>\n</property>\n<property>\n\t<name>ssl.server.exclude.cipher.list</name>\n\t<value>TLS_ECDHE_RSA_WITH_RC4_128_SHA,SSL_DHE_RSA_EXPORT_WITH_DES40_CBC_SHA,\n\tSSL_RSA_WITH_DES_CBC_SHA,SSL_DHE_RSA_WITH_DES_CBC_SHA,\n\tSSL_RSA_EXPORT_WITH_RC4_40_MD5,SSL_RSA_EXPORT_WITH_DES40_CBC_SHA,\n\tSSL_RSA_WITH_RC4_128_MD5</value>\n\t<description>Optional. The weak security cipher suites that you want excluded\n\tfrom SSL communication.</description>\n</property>\n</configuration>\n"  > /usr/local/hadoop/pseudo/hadoop-2.8.1/etc/hadoop/ssl-server.xml'

sudo sed -i 's/\t/    /g' /usr/local/hadoop/pseudo/hadoop-2.8.1/etc/hadoop/ssl-server.xml
```

* Update slaves file
```
sudo sh -c 'echo "server1.exp.com" > /usr/local/hadoop/pseudo/hadoop-2.8.1/etc/hadoop/slaves'
```
* Format the dfs
```
sudo mkdir /usr/local/hadoop/pseudo/hdfsdata
sudo chown hdfs:hadoop /usr/local/hadoop/pseudo/hdfsdata
sudo -H -u hdfs bash -c "/usr/local/hadoop/pseudo/hadoop-2.8.1/bin/hdfs namenode -format"
```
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