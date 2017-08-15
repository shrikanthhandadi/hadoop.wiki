#### Create initial run time

* Create the deployment
```
sudo tar -xzvf ~/downloads/hadoop/hadoop-2.8.1.tar.gz -C /usr/local/hadoop/pseudo/
```

* Update core-site.xml
```
 sed -i 's/<configuration>/<configuration>\n\t<property>\n\t\t<name>fs.default.name<\/name>\n\t\t<value>hdfs:\/\/ubuntu1.exp.com:9000<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>hadoop.security.authentication<\/name>\n\t\t<value>kerberos<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>hadoop.security.authorization<\/name>\n\t\t<value>true<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>hadoop.rpc.protection<\/name>\n\t\t<value>authentication<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>hadoop.proxyuser.superuser.hosts<\/name>\n\t\t<value>*<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>hadoop.proxyuser.superuser.groups<\/name>\n\t\t<value>*<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>hadoop.ssl.keystores.factory.class<\/name>\n\t\t<value>org.apache.hadoop.security.ssl.FileBasedKeyStoresFactory<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>hadoop.ssl.require.client.cert<\/name>\n\t\t<value>false<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>hadoop.ssl.hostname.verifier<\/name>\n\t\t<value>DEFAULT<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>hadoop.ssl.server.conf<\/name>\n\t\t<value>ssl-server.xml<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>hadoop.ssl.client.conf<\/name>\n\t\t<value>ssl-client.xml<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>hadoop.proxyuser.hive.hosts<\/name>\n\t\t<value>*<\/value>\n\t<\/property>\n\t<property>\n\t\t<name>hadoop.proxyuser.hive.groups<\/name>\n\t\t<value>hive<\/value>\n\t<\/property>/'  /usr/local/hadoop/pseudo/hadoop-2.8.1/etc/hadoop/core-site.xml
```
reformat the tab space to 8 spaces 
```
 sed -i 's/\t/    /g'  /usr/local/hadoop/pseudo/hadoop-2.8.1/etc/hadoop/core-site.xml
```