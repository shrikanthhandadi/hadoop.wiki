### User & group setup

### Keytab setup

### SSL setup -self signed certifcate 
* Set root folder depending on the type of setup you are doing pseudo or fully you need to set below vaue 
```
export rootdir=/usr/local/hadoop/pseudo
or
export rootdir=/usr/local/hadoop/fully
```
* Create list of environment variables 
```
CUR=$rootdir
export SERVER_KEY_LOCATION=$CUR/SERVER_KEY_LOCATION
export CLIENT_KEY_LOCATION=$CUR/CLIENT_KEY_LOCATION
export SERVER_KEYPASS_PASSWORD=SERVER_KEYPASS_PASSWORD
export KEYSTORE_FILE=keystore.jks
export SERVER_STOREPASS_PASSWORD=SERVER_STOREPASS_PASSWORD
export CERTIFICATE_NAME=ceritficate.jks
export TRUSTSTORE_FILE=truststore.jks
export SERVER_TRUSTSTORE_PASSWORD=SERVER_TRUSTSTORE_PASSWORD
export ALL_JKS=all.jks
export CLIENT_TRUSTSTORE_PASSWORD=CLIENT_TRUSTSTORE_PASSWORD
export YARN_USER=yarn
export `hostname`
```
* For each host in your cluster, create a directory for the keystore and truststore files
```
sudo mkdir -p $SERVER_KEY_LOCATION
```
* For each host, create a directory to store public certificates
```
mkdir -p $CLIENT_KEY_LOCATION
```
* For each host, create a keystore file.
```
cd $SERVER_KEY_LOCATION
keytool -genkey -alias $hostname -keyalg RSA -keysize 1024
  -dname \"CN=$hostname,OU=hw,O=hw,L=paloalto,ST=ca,C=us\"
  -keypass $SERVER_KEYPASS_PASSWORD -keystore $KEYSTORE_FILE
  -storepass $SERVER_STOREPASS_PASSWORD
```
* For each host, export the certificate public key to a certificate file.
```
cd $SERVER_KEY_LOCATION
keytool -export -alias $hostname -keystore $KEYSTORE_FILE
  -rfc -file $CERTIFICATE_NAME -storepass $SERVER_STOREPASS_PASSWORD
```
* For each host, import the certificate to the truststore file.
```
cd $SERVER_KEY_LOCATION
keytool -import -noprompt -alias $hostname -file $CERTIFICATE_NAME
  -keystore $TRUSTSTORE_FILE -storepass $SERVER_TRUSTSTORE_PASSWORD
```
* Create a single truststore file that contains the public key from all certificates. Assuming a 2-node cluster with host1 and host2, login to host1 and import the truststore file for host1.
```
keytool -import -noprompt -alias $host -file $CERTIFICATE_NAME
  -keystore $ALL_JKS -storepass $CLIENT_TRUSTSTORE_PASSWORD
```
* Copy $ALL_JKS from host1 to host2 ($ALL_JKS already has the certificate entry of host1), and repeat Step f.
* Copy the updated $ALL_JKS from host2 to host1. Repeat these steps for each node in the cluster. When you are finished, the $ALL_JKS file on host1 will have the certificates from all nodes.
* Copy $ALL_JKS from host1 to all of the other nodes.
* Validate the common truststore file on all hosts.
```
keytool -list -v -keystore $ALL_JKS -storepass $CLIENT_TRUSTSTORE_PASSWORD 
```

```
export SERVER_KEY_LOCATION=$ROOTDIR/SERVER_KEY_LOCATION
export CLIENT_KEY_LOCATION=$ROOTDIR/CLIENT_KEY_LOCATION
export SERVER_KEYPASS_PASSWORD=SERVER_KEYPASS_PASSWORD
export KEYSTORE_FILE=keystore.jks
export SERVER_STOREPASS_PASSWORD=SERVER_STOREPASS_PASSWORD
export CERTIFICATE_NAME=ceritficate.jks
export TRUSTSTORE_FILE=truststore.jks
export SERVER_TRUSTSTORE_PASSWORD=s3cret
export ALL_JKS=all.jks
export CLIENT_TRUSTSTORE_PASSWORD=passw0rd
export YARN_USER=yarn
export hostname=`hostname`
export ORG_UNIT=exp corp
export ORG=Exp corp
export LOC=Bengaluru
export ST=KA
export CNT=India

mkdir -p $SERVER_KEY_LOCATION
mkdir -p $CLIENT_KEY_LOCATION
cd $SERVER_KEY_LOCATION
keytool -genkey -alias $hostname -keyalg RSA -keysize 1024 -dname "CN=$hostname,OU=$ORG_UNIT,O=$ORG,L=$LOC,ST=$ST,C=$CNT" -keypass $SERVER_KEYPASS_PASSWORD -keystore $KEYSTORE_FILE -storepass $SERVER_STOREPASS_PASSWORD
keytool -export -alias $hostname -keystore $KEYSTORE_FILE -rfc -file $CERTIFICATE_NAME -storepass $SERVER_STOREPASS_PASSWORD
keytool -import -noprompt -alias $hostname -file $CERTIFICATE_NAME -keystore $TRUSTSTORE_FILE -storepass $SERVER_TRUSTSTORE_PASSWORD

#scp shrikanth@server1.exp.com:$CLIENT_KEY_LOCATION/$ALL_JKS $CLIENT_KEY_LOCATION
keytool -import -noprompt -alias $hostname -file $SERVER_KEY_LOCATION/$CERTIFICATE_NAME -keystore $CLIENT_KEY_LOCATION/$ALL_JKS -storepass $CLIENT_TRUSTSTORE_PASSWORD
```