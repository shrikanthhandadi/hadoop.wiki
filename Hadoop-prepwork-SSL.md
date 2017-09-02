
### SSL setup -self signed certifcate 
Ref: https://www.ibm.com/support/knowledgecenter/SSPT3X_4.1.0/com.ibm.swg.im.infosphere.biginsights.admin.doc/doc/admin_ssl_hbase_mr_yarn_hdfs_web.html

Below set of steps you need to perform in all 4 servers.

* Login to server1.exp.com using user hadoopdu ```ssh hadoopdu@server1.exp.com``` 

* Create ```gen-server-key.sh``` with below content under ```~/downloads/hadoop```. 
  Set execute permission using ```chmod 755 gen-server-key.sh```.  

Once files created in any one host for repeating steps in next host you can copy file from previous host by executing
```
mkdir ~/downloads
scp -r hadoopdu@server1.exp.com:/home/hadoopdu/downloads/hadoop/ ~/downloads/
```

```
#!/bin/bash
export SERVER_KEY_LOCATION=$1/SERVER_KEY_LOCATION
export SERVER_KEYPASS_PASSWORD=SERVER_KEYPASS_PASSWORD
export KEYSTORE_FILE=keystore.jks
export SERVER_STOREPASS_PASSWORD=SERVER_STOREPASS_PASSWORD
export CERTIFICATE_NAME=ceritficate.jks
export TRUSTSTORE_FILE=truststore.jks
export SERVER_TRUSTSTORE_PASSWORD=s3cret
export hostname=`hostname`
export ORG_UNIT='Exp corp.'
export ORG='Exp corp.'
export LOC=Bengaluru
export ST=KA
export CNT=India

mkdir -p $SERVER_KEY_LOCATION

cd $SERVER_KEY_LOCATION
keytool -genkey -alias $hostname -keyalg RSA -keysize 1024 -dname "CN=$hostname,OU=$ORG_UNIT,O=$ORG,L=$LOC,ST=$ST,C=$CNT" -keypass $SERVER_KEYPASS_PASSWORD -keystore $KEYSTORE_FILE -storepass $SERVER_STOREPASS_PASSWORD
keytool -export -alias $hostname -keystore $KEYSTORE_FILE -rfc -file $CERTIFICATE_NAME -storepass $SERVER_STOREPASS_PASSWORD
keytool -import -noprompt -alias $hostname -file $CERTIFICATE_NAME -keystore $TRUSTSTORE_FILE -storepass $SERVER_TRUSTSTORE_PASSWORD

```
* Create ```gen-client-key.sh``` with below content under same location & set executable permission.
```
#!/bin/bash
export SERVER_KEY_LOCATION=$1/SERVER_KEY_LOCATION
export CLIENT_KEY_LOCATION=$1/CLIENT_KEY_LOCATION
export hostname=`hostname`
export CERTIFICATE_NAME=ceritficate.jks
export ALL_JKS=all.jks
export CLIENT_TRUSTSTORE_PASSWORD=passw0rd

mkdir -p $CLIENT_KEY_LOCATION

if [ -n "$2" ]
then
scp hadoopdu@$2:$CLIENT_KEY_LOCATION/$ALL_JKS $CLIENT_KEY_LOCATION
fi
keytool -import -noprompt -alias $hostname -file $SERVER_KEY_LOCATION/$CERTIFICATE_NAME -keystore $CLIENT_KEY_LOCATION/$ALL_JKS -storepass $CLIENT_TRUSTSTORE_PASSWORD

```
* Now generate server & client keys for pseudo ***only in server1.exp.com***
```
/home/hadoopdu/downloads/hadoop/gen-server-key.sh /usr/local/hadoop/pseudo/secure/ssl
/home/hadoopdu/downloads/hadoop/gen-client-key.sh /usr/local/hadoop/pseudo/secure/ssl
```

* Generate client & server keys for fully on each host in order of servers ```server1.exp.com server2.exp.com server3.exp.com server4.exp.com server1.exp.com```. The host that you need to input is previous host say for server2 server1 like that server1 server4 at  the end. Basically idea is to have all.jks to contain all the client keys at the end -that you can verify using command below.

```
/home/hadoopdu/downloads/hadoop/gen-server-key.sh /usr/local/hadoop/fully/secure/ssl
/home/hadoopdu/downloads/hadoop/gen-client-key.sh /usr/local/hadoop/fully/secure/ssl server1.exp.com
```

* Validate the common truststore file on all hosts.
```
keytool -list -v -keystore /usr/local/hadoop/fully/secure/ssl/CLIENT_KEY_LOCATION/all.jks -storepass passw0rd
keytool -list -v -keystore /usr/local/hadoop/pseudo/secure/ssl/CLIENT_KEY_LOCATION/all.jks -storepass passw0rd
 keytool -list -v -keystore /usr/local/hadoop/fully/secure/ssl/CLIENT_KEY_LOCATION/all.jks -storepass passw0rd | grep Alias
```
* Copy all.jks from server4 to all the servers under CLIENT_KEY_LOCATION
```
scp hadoopdu@server4.exp.com:/usr/local/hadoop/fully/secure/ssl/CLIENT_KEY_LOCATION/all.jks /usr/local/hadoop/fully/secure/ssl/CLIENT_KEY_LOCATION/all.jks
```


