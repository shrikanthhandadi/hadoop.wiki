## Introduction
This section describes set of user ids we would use & their responsibilities

## User groups
***hadoop*** - the group where all hadoop application & deployment user ids will fall under  

* Add user group
``` 
sudo addgroup hadoop
```

## User IDs.
Below are the list of user ids & all are **system** users except hadooprt. 

***hadoopdu*** - deployment user id used for all deployments, this will be added to sudoer & a normal user  
***hdfs*** - user id which would be used to run namenode, secondary namenode & datanode applications   
***yarn*** - user id which would be used to run resource manager & node manager  
***mapred*** - user id which would be used to run  job history server  
***hadoopu1*** - test hadoop user  

* Add all above users using below commands
```
sudo useradd -G sudo,hadoop hadooprt

sudo useradd -p '*K*' -r -s /bin/false -M -G hadoop hdfs
sudo useradd -p '*K*' -r -s /bin/false -M -G hadoop yarn 
sudo useradd -p '*K*' -r -s /bin/false -M -G hadoop mapred 
sudo useradd -p '*K*' -r -s /bin/false -M -G hadoop hduser1
```
***-p '*K*'*** encrypted password that symbolic way to say only kerberos base login & regular password login disabled  
***-r *** user type flag to indicate as system user  
***-s /bin/false*** default shell set to disabled  
***-M*** bo home directory  

## Keytab files

Add policies ***user, admin, service, host*** if not exists, since few of them already added in kerberos general setup.  

* Login to kerberos admin server krbserver.exp.com & execute below commands
```
sudo kadmin.local 
	addpol -minlength 1 -minclasses 1 user
	addpol -minlength 1 -minclasses 1 admin
	addpol -minlength 1 -minclasses 1 service
	addpol -minlength 1 -minclasses 1 host
```

* Add principals for all services & HTTP service against hosts under service policy. There wont be any password & set to randkey
```
sudo kadmin.local
    addprinc -policy service -randkey hdfs/server1.exp.com
    addprinc -policy service -randkey HTTP/server1.exp.com
    addprinc -policy service -randkey yarn/server1.exp.com
    addprinc -policy service -randkey mapred/server1.exp.com
    addprinc -policy service -randkey hdfs/server2.exp.com
    addprinc -policy service -randkey HTTP/server2.exp.com
    addprinc -policy service -randkey yarn/server2.exp.com
    addprinc -policy service -randkey hdfs/server3.exp.com
    addprinc -policy service -randkey HTTP/server3.exp.com
    addprinc -policy service -randkey yarn/server3.exp.com
    addprinc -policy service -randkey hdfs/server4.exp.com
    addprinc -policy service -randkey HTTP/server4.exp.com
    addprinc -policy service -randkey yarn/server4.exp.com
```
* Now go to every host add base directory & generate keytabs on these principals in target location
```
sudo mkdir -p /usr/local/hadoop/secure/keytabs
sudo chown hadoopdu:hadoop /usr/local/hadoop
sudo chmod -R 644 /usr/local/hadoop

sudo kadmin -p kadmin1/admin
   ktadd -k /usr/local/hadoop/secure/keytabs/hdfs.keytab -randley hdfs/server1.exp.com
   ktadd -k /usr/local/hadoop/secure/keytabs/yarn.keytab -randley yarn/server1.exp.com
   ktadd -k /usr/local/hadoop/secure/keytabs/mapred.keytab -randley mapred/server1.exp.com
   ktadd -k /usr/local/hadoop/secure/keytabs/http.keytab -randley HTTP/server1.exp.com

sudo kadmin -p kadmin1/admin
   ktadd -k /usr/local/hadoop/secure/keytabs/hdfs.keytab -randley hdfs/server2.exp.com
   ktadd -k /usr/local/hadoop/secure/keytabs/http.keytab -randley HTTP/server1.exp.com
   ktadd -k /usr/local/hadoop/secure/keytabs/yarn.keytab -randley yarn/server2.exp.com

sudo kadmin -p kadmin1/admin
   ktadd -k /usr/local/hadoop/secure/keytabs/hdfs.keytab -randley hdfs/server1.exp.com
   ktadd -k /usr/local/hadoop/secure/keytabs/http.keytab -randley HTTP/server1.exp.com
   ktadd -k /usr/local/hadoop/secure/keytabs/yarn.keytab -randley yarn/server1.exp.com

sudo kadmin -p kadmin1/admin
   ktadd -k /usr/local/hadoop/secure/keytabs/hdfs.keytab -randley hdfs/server1.exp.com
   ktadd -k /usr/local/hadoop/secure/keytabs/http.keytab -randley HTTP/server1.exp.com
   ktadd -k /usr/local/hadoop/secure/keytabs/yarn.keytab -randley yarn/server1.exp.com
```
* Now update the ownerships of each of keytabs created
```
sudo chown hdfs:hadoop /usr/local/hadoop/secure/keytabs/hdfs.keytab
sudo chown hdfs:hadoop /usr/local/hadoop/secure/keytabs/http.keytab
sudo chown yarn:hadoop /usr/local/hadoop/secure/keytabs/yarn.keytab
sudo chown mapred:hadoop /usr/local/hadoop/secure/keytabs/mapred.keytab
```
* Change permission to read only by owners
```
sudo chmod 400 /usr/local/hadoop/secure/keytabs/hdfs.keytab
sudo chmod 400 /usr/local/hadoop/secure/keytabs/http.keytab
sudo chmod 400 /usr/local/hadoop/secure/keytabs/yarn.keytab
sudo chmod 400 /usr/local/hadoop/secure/keytabs/mapred.keytab
```
* You can verify the content & generate ticket using using below commands
```
klist -k -t /usr/local/hadoop/secure/keytabs/hdfs.keytab
kinit -k -t /usr/local/hadoop/secure/keytabs/hdfs.keytab hdfs
```


