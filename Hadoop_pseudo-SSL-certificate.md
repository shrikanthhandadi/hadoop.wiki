
## SSL setup -self signed certifcate 
Ref: https://www.ibm.com/support/knowledgecenter/SSPT3X_4.1.0/com.ibm.swg.im.infosphere.biginsights.admin.doc/doc/admin_ssl_hbase_mr_yarn_hdfs_web.html

* Login to the host using a sudo'er
```
ssh shrikanth@$hdhost
```

* Set the mode
```
export hdroot=/usr/local/hadoop
export mode=pseudo
export hdhost=server1.exp.com
export srchost= #the host from which you want to copy all.jks, you can leave it blank if not applicable
```

* Create the SSL folder
```
sudo mkdir -p $hdroot/$mode/secure/ssl
sudo chown shrikanth:shrikanth $hdroot/$mode/secure/ssl
cd $hdroot/$mode/secure/ssl
```

* Create script & execute to generate server certificate
```
sh -c 'echo "export SERVER_KEY_LOCATION=\$hdroot/\$mode/secure/ssl/SERVER_KEY_LOCATION \nexport SERVER_KEYPASS_PASSWORD=SERVER_KEYPASS_PASSWORD \nexport KEYSTORE_FILE=keystore.jks \nexport SERVER_STOREPASS_PASSWORD=SERVER_STOREPASS_PASSWORD \nexport CERTIFICATE_NAME=ceritficate.jks \nexport TRUSTSTORE_FILE=truststore.jks \nexport SERVER_TRUSTSTORE_PASSWORD=s3cret \nexport hostname=`hostname` \nexport ORG_UNIT=\"Exp corp.\" \nexport ORG=\"Exp corp.\"\nexport LOC=Bengaluru \nexport ST=KA \nexport CNT=India \n\nmkdir -p \$SERVER_KEY_LOCATION \ncd \$SERVER_KEY_LOCATION \n\nkeytool -genkey -alias \$hostname -keyalg RSA -keysize 1024 -dname \"CN=\$hostname,OU=\$ORG_UNIT,O=\$ORG,L=\$LOC,ST=\$ST,C=\$CNT\" -keypass \$SERVER_KEYPASS_PASSWORD -keystore \$KEYSTORE_FILE -storepass \$SERVER_STOREPASS_PASSWORD \nkeytool -export -alias \$hostname -keystore \$KEYSTORE_FILE -rfc -file \$CERTIFICATE_NAME -storepass \$SERVER_STOREPASS_PASSWORD \nkeytool -import -noprompt -alias \$hostname -file \$CERTIFICATE_NAME -keystore \$TRUSTSTORE_FILE -storepass \$SERVER_TRUSTSTORE_PASSWORD\n\n" > $hdroot/$mode/secure/ssl/gen-server-key.sh'

chmod 755 $hdroot/$mode/secure/ssl/gen-server-key.sh

$hdroot/$mode/secure/ssl/gen-server-key.sh
```

* Create script & execute to generate client certificate.
```
sh -c 'echo "export SERVER_KEY_LOCATION=\$hdroot/\$mode/secure/ssl/SERVER_KEY_LOCATION \nexport CLIENT_KEY_LOCATION=\$hdroot/\$mode/secure/ssl/CLIENT_KEY_LOCATION \nexport hostname=`hostname` \nexport CERTIFICATE_NAME=ceritficate.jks \nexport ALL_JKS=all.jks \nexport CLIENT_TRUSTSTORE_PASSWORD=passw0rd \n\nmkdir -p \$CLIENT_KEY_LOCATION \ncd \$CLIENT_KEY_LOCATION \n\nif [ -n \"\$1\" ]\nthen\nscp hadoopdu@\$1:\$CLIENT_KEY_LOCATION/\$ALL_JKS \$CLIENT_KEY_LOCATION\nfi\nkeytool -import -noprompt -alias \$hostname -file \$SERVER_KEY_LOCATION/\$CERTIFICATE_NAME -keystore \$CLIENT_KEY_LOCATION/\$ALL_JKS -storepass \$CLIENT_TRUSTSTORE_PASSWORD\n" > $hdroot/$mode/secure/ssl/gen-client-key.sh'

chmod 755 $hdroot/$mode/secure/ssl/gen-client-key.sh

$hdroot/$mode/secure/ssl/gen-client-key.sh $srchost
```

* Validate the common truststore file.
```
keytool -list -v -keystore $hdroot/$mode/secure/ssl/CLIENT_KEY_LOCATION/all.jks -storepass passw0rd
keytool -v -list -keystore $hdroot/$mode/secure/ssl/SERVER_KEY_LOCATION/keystore.jks  -storepass SERVER_STOREPASS_PASSWORD
keytool -v -list -keystore $hdroot/$mode/secure/ssl/SERVER_KEY_LOCATION/truststore.jks  -storepass s3cret
keytool -printcert -v -file $hdroot/$mode/secure/ssl/SERVER_KEY_LOCATION/ceritficate.jks
```

* Set the permissions
```
sudo chown -R root:hadoop $hdroot/$mode/secure/ssl
sudo chmod -R 755 $hdroot/$mode/secure/ssl
```
