
## SSL setup -self signed certifcate 
Ref: https://www.ibm.com/support/knowledgecenter/SSPT3X_4.1.0/com.ibm.swg.im.infosphere.biginsights.admin.doc/doc/admin_ssl_hbase_mr_yarn_hdfs_web.html

* Set the mode
```
export hdroot=/usr/local/hadoop
export mode=pseudo
export hdhost=server1.exp.com
```

* Login to the host using a sudo'er
```
ssh shrikanth@$hdhost
```

* Create the SSL folder
```
sudo mkdir -p $hdroot/$mode/secure/ssl
sudo chown shrikanth:shrikanth $hdroot/$mode/secure/ssl
cd $hdroot/$mode/secure/ssl
```

* Execute below command to generate server certificate
```
export SERVER_KEY_LOCATION=$hdroot/$mode/secure/ssl/SERVER_KEY_LOCATION && export SERVER_KEYPASS_PASSWORD=SERVER_KEYPASS_PASSWORD && export KEYSTORE_FILE=keystore.jks && export SERVER_STOREPASS_PASSWORD=SERVER_STOREPASS_PASSWORD && export CERTIFICATE_NAME=ceritficate.jks && export TRUSTSTORE_FILE=truststore.jks && export SERVER_TRUSTSTORE_PASSWORD=s3cret && export hostname=`hostname` && export ORG_UNIT='Exp corp.' && export ORG='Exp corp.' && export LOC=Bengaluru && export ST=KA && export CNT=India && mkdir -p $SERVER_KEY_LOCATION && cd $SERVER_KEY_LOCATION && keytool -genkey -alias $hostname -keyalg RSA -keysize 1024 -dname "CN=$hostname,OU=$ORG_UNIT,O=$ORG,L=$LOC,ST=$ST,C=$CNT" -keypass $SERVER_KEYPASS_PASSWORD -keystore $KEYSTORE_FILE -storepass $SERVER_STOREPASS_PASSWORD && keytool -export -alias $hostname -keystore $KEYSTORE_FILE -rfc -file $CERTIFICATE_NAME -storepass $SERVER_STOREPASS_PASSWORD && keytool -import -noprompt -alias $hostname -file $CERTIFICATE_NAME -keystore $TRUSTSTORE_FILE -storepass $SERVER_TRUSTSTORE_PASSWORD

```

* Execute below command to execute client certificate.
```
export SERVER_KEY_LOCATION=$hdroot/$mode/secure/ssl/SERVER_KEY_LOCATION && export CLIENT_KEY_LOCATION=$hdroot/$mode/secure/ssl/CLIENT_KEY_LOCATION && export hostname=`hostname` && export CERTIFICATE_NAME=ceritficate.jks && export ALL_JKS=all.jks && export CLIENT_TRUSTSTORE_PASSWORD=passw0rd && mkdir -p $CLIENT_KEY_LOCATION && keytool -import -noprompt -alias $hostname -file $SERVER_KEY_LOCATION/$CERTIFICATE_NAME -keystore $CLIENT_KEY_LOCATION/$ALL_JKS -storepass $CLIENT_TRUSTSTORE_PASSWORD 

```

* Validate the common truststore file.
```
keytool -list -v -keystore $hdroot/$mode/secure/ssl/CLIENT_KEY_LOCATION/all.jks -storepass passw0rd

```

* Set the permissions
```
sudo chown -R root:hadoop $hdroot/$mode/secure/ssl
sudo chmod -R 755 $hdroot/$mode/secure/ssl
```
