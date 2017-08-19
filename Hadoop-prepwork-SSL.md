
### SSL setup -self signed certifcate 
Ref: https://www.ibm.com/support/knowledgecenter/SSPT3X_4.1.0/com.ibm.swg.im.infosphere.biginsights.admin.doc/doc/admin_ssl_hbase_mr_yarn_hdfs_web.html

Below set of steps you need to perform in all 4 servers. 

* Login to your server using username hadoopdu & create ```gen-server-key.sh``` with below content under ```~/downloads/hadoop```. 
  Set execute permission using ```chmod 755 gen-server-key.sh```.
```
#!/bin/bash
export SERVER_KEY_LOCATION=$ROOTDIR/SERVER_KEY_LOCATION
export SERVER_KEYPASS_PASSWORD=SERVER_KEYPASS_PASSWORD
export KEYSTORE_FILE=keystore.jks
export SERVER_STOREPASS_PASSWORD=SERVER_STOREPASS_PASSWORD
export CERTIFICATE_NAME=ceritficate.jks
export TRUSTSTORE_FILE=truststore.jks
export SERVER_TRUSTSTORE_PASSWORD=s3cret
export hostname=`hostname`
export ORG_UNIT=exp corp
export ORG=Exp corp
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
export SERVER_KEY_LOCATION=$ROOTDIR/SERVER_KEY_LOCATION
export CLIENT_KEY_LOCATION=$ROOTDIR/CLIENT_KEY_LOCATION
export ALL_JKS=all.jks
export CLIENT_TRUSTSTORE_PASSWORD=passw0rd

mkdir -p $CLIENT_KEY_LOCATION

scp shrikanth@$SRC_HOST:$CLIENT_KEY_LOCATION/$ALL_JKS $CLIENT_KEY_LOCATION
keytool -import -noprompt -alias $hostname -file $SERVER_KEY_LOCATION/$CERTIFICATE_NAME -keystore $CLIENT_KEY_LOCATION/$ALL_JKS -storepass $CLIENT_TRUSTSTORE_PASSWORD

```
* Now generate server keys for both pseudo & fully on each servers by executing below commands
```
export ROOTDIR=/usr/local/hadoop/pseudo/ssl
sudo -E bash -c ./gen-server-key.sh
```
```
export ROOTDIR=/usr/local/hadoop/fully/ssl
sudo -E bash -c ./gen-server-key.sh
```

* Now generate client keys on each hosts for both fully & pseudo. Say in order of servers 1->2->3->4->1. Set the SRCHOST accordingly.
```
export SRCHOST=server1.exp.com
export ROOTDIR=/usr/local/hadoop/pseudo/ssl
sudo -E gen-client-key.sh
```
```
export ROOTDIR=/usr/local/hadoop/fully/ssl
sudo -E gen-client-key.sh
```

* Validate the common truststore file on all hosts.
```
keytool -list -v -keystore $CLIENT_KEY_LOCATION/$ALL_JKS -storepass $CLIENT_TRUSTSTORE_PASSWORD
```
