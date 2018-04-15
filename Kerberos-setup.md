Domain we use is EXP.COM, kerberos KDC & Admin server is krbserver.exp.com

### kerberos server setup.
* Add kerberos server as entry for /etc/hosts. Assuming your IP is 192.168.1.151 execute below line.
```
export ipaddr=192.168.1.151
sudo sed -i '5i '"$ipaddr"' krbserver.exp.com' /etc/hosts 
```

* Install kerberos admin server & key distribution center.
```
sudo apt-get install krb5-admin-server krb5-kdc 
```
*Default Kerberos version 5 realm? EXP.COM  
Add locations of default Kerberos servers to /etc/krb5.conf? Yes  
Kerberos servers for your realm: krbserver.exp.com  
Administrative server for your Kerberos realm: krbserver.exp.com  
Create the Kerberos KDC configuration automatically? Yes  
//you may get some dialogue here press OK  
Run the Kerberos V5 administration daemon (kadmind)? Yes*  
	
* Add below content to /etc/krb5kdc/kdc.conf
```
sudo sh -c 'echo "[kdcdefaults]\n	kdc_ports = 750,88\n	default_realm = EXP.COM\n\n[realms]\n	EXP.COM = {\n		database_name = /var/lib/krb5kdc/principal\n		admin_keytab = FILE:/etc/krb5kdc/kadm5.keytab\n		acl_file = /etc/krb5kdc/kadm5.acl\n		key_stash_file = /etc/krb5kdc/stash\n		kadmind_port = 749\n		kdc_ports = 750,88\n		max_life = 10h 0m 0s\n		max_renewable_life = 7d 0h 0m 0s\n		master_key_type = aes256-cts-hmac-sha1-96\n		supported_enctypes = aes256-cts-hmac-sha1-96:normal\n		default_principal_flags = +preauth\n	}\n\n[logging]\n	kdc = FILE:/var/log/krb5kdc.log\n	admin_server = FILE:/var/log/kadmin.log\n	default = FILE:/var/log/krb5lib.log\n" > /etc/krb5kdc/kdc.conf'
```
* Replace /etc/krb5.conf content with below entry. The host will act as client too.
```
sudo sh -c 'echo "[logging]\n	default = FILE:/var/log/krb5lib.log\n	kdc = FILE:/var/log/krb5kdc.log\n	admin_server = FILE:/var/log/kadmin.log\n\n[libdefaults]\n	default_realm = EXP.COM\n	dns_lookup_realm = false\n	dns_lookup_kdc = false\n	ticket_lifetime = 240h\n	renew_lifetime = 7d\n	forwardable = true\n	kdc_timesync = 0\n\n[realms]\n	EXP.COM = {\n		kdc = krbserver.exp.com\n		admin_server = krbserver.exp.com\n	}" > /etc/krb5.conf'
```
* Setup new kerberos realm
``` 
sudo krb5_newrealm 
```
*Enter kerberos master key: [enter the password & remember it]*

* In Access Control List enable the admin type of user to do administration by uncommenting # */admin *
``` 
sudo sed -i 's/\# \*\/admin \*/\*\/admin \*/g' /etc/krb5kdc/kadm5.acl 
```

* Restart both admin and kdc servers to set above changes effective
``` 
# restart admin server may take few mins some time
sudo invoke-rc.d krb5-admin-server restart 
sudo invoke-rc.d krb5-kdc restart 
```

* Below is the optional step to tail the kerberos related logs for debugging purpose. Execute in separate session.
``` 
cd /var/log; sudo tail -F auth.log kern.log syslog dmesg {krb5kdc,kadmin,krb5lib}.log  
```

* Add admin login which will enable you to login from remote host
```
sudo kadmin.local -q "addpol -minlength 1 -minclasses 1 admin"	
sudo kadmin.local -q "addprinc -policy admin kadmin1/admin"
```

***

#### Purging Kerberos 
Execute below commands to completely remove Kerberos.

```
sudo apt purge -y krb5-kdc krb5-admin-server krb5-config krb5-locales krb5-user krb5.conf
sudo rm -rf /var/lib/krb5kdc
```

### Client side setups  

* Login as a sudo'er. 

* Add kerberos server as entry for /etc/hosts. Assuming your IP is 192.168.1.151 execute below line.
```
export ipaddr=192.168.1.151
sudo sed -i '5i '"$ipaddr"' krbserver.exp.com' /etc/hosts 
```

* Check the timezone if it is as expected.
```
timedatectl | grep "Time zone
sudo timedatectl set-timezone Asia/Kolkata
```

To get list of supported timezones you can use command `sudo timedatectl list-timezones `
* Install kerberos user package
``` 
sudo apt-get install krb5-user krb5-config 
```

* Copy kerberos config file /etc/krb5.conf from kerberos server to similcar location in local server
``` 
sudo scp shrikanth@krbserver.exp.com:/etc/krb5.conf /etc/krb5.conf 
```

***

### Demo of user SSH authentication using kerberos (not required for Hadoop)

#### Single server
* Set the mode
```
export krbuser=krbuser
export krbhost=server1.exp.com
export kpass=1                    #kerberos admin password
```
##### Server related
* Create principle krbhost with policy host & keytab at Kerberos service   
This will be used for authenticating with kerberos service by the services like SSH.
```
echo $kpass | kadmin -p kadmin1/admin -q "addpol -minlength 1 -minclasses 1 host"
echo $kpass | kadmin -p kadmin1/admin -q "addprinc -policy host -randkey host/$krbhost"
echo $kpass | sudo kadmin -p kadmin1/admin -q "ktadd -k /etc/krb5.keytab host/$krbhost"
sudo klist -k -t /etc/krb5.keytab      #checks the keytab
```

* Update SSH service configs & restart the service.  
Edit SSH daemon (ssh server side) config /etc/ssh/sshd_config and update following lines. This will suggest to enable GSSAPI & clean the credental cache once logged out
``` 
sudo sed -i 's/#GSSAPIAuthentication no/GSSAPIAuthentication yes/g' /etc/ssh/sshd_config 
sudo sed -i 's/#GSSAPICleanupCredentials yes/GSSAPICleanupCredentials yes/g' /etc/ssh/sshd_config 

sudo invoke-rc.d ssh restart
```

##### Client related

* Create the user krbuser@krbhost  
If you want to disable password based login set it to '*K*'. Or it will have dual login.
```
sudo adduser $krbuser
# If you want to disable password login use below command
sudo usermod -p '*K*' $krbuser
```

* Add the user krbuser into kerberos service  
There will be password set, that you should remember for login. Note that policy for the password is most simple for demo purpose. You can use password as simple as number 1.
```
echo $kpass | kadmin -p kadmin1/admin -q "addpol -minlength 1 -minclasses 1 user"	
echo $kpass | kadmin -p kadmin1/admin -q "addprinc -policy user -randkey $krbuser"

echo $kpass | kadmin -p kadmin1/admin -q "ktadd -k /tmp/${krbuser}.keytab -randkey $krbuser"
klist -k -t /tmp/$krbuser.keytab           #verify keytab
```
* Update SSH client config to use kerbseros service.  
Edit SSH client config /etc/ssh/ssh_config and enable the following lines. This will suggest to enable delegation to kerberos server & host authentication should be enabled as described below.
``` 
sudo sed -i 's/#   GSSAPIAuthentication no/GSSAPIAuthentication yes/g' /etc/ssh/ssh_config 
sudo sed -i 's/    GSSAPIDelegateCredentials no/    GSSAPIDelegateCredentials yes/g' /etc/ssh/ssh_config 
```

##### Demo
* Login using regular password.
```
ssh $krbuser@$krbhost
```

* Login using kerberos with tickets 
```
kinit -k -t /tmp/$krbuser.keytab krbuser
klist
ssh $krbuser@$krbhost
```

***

### Java JCE policy to support AES 256 encryption for Java 8 and lesser (not required for Hadoop).  
If you happened use Java with Kerberos, you should install JCE policy manually to support AES 256. Below are the steps.
```
wget --continue --no-check-certificate -P /tmp/ --header "Cookie: oraclelicense=accept-securebackup-cookie"  http://download.oracle.com/otn-pub/java/jce/8/jce_policy-8.zip

sudo apt install unzip

unzip /tmp/jce_policy-8.zip -d /tmp

sudo cp /tmp/UnlimitedJCEPolicyJDK8/local_policy.jar  /usr/lib/jvm/java-8-oracle/jre/lib/security/local_policy.jar
sudo cp /tmp/UnlimitedJCEPolicyJDK8/US_export_policy.jar  /usr/lib/jvm/java-8-oracle/jre/lib/security/US_export_policy.jar
```

***

### Windows as kerberos client using Java
If you need support on windows to run the Kerberos client, say in case you are using Hadoop which runs on Linux with full secure mode & you need to access it via Windows. 
Here we use Java provided kinit & klist for generating tickets.

* Add kerberos server host entry to file ```C:\Windows\System32\drivers\etc\hosts``` which maps to IP
  Ex: 
  ```192.168.1.151 krbserver.exp.com```
* Copy the file `/etc/krb5.conf` from krbserver.exp.com to your windows machine under the folder `%JAVA_HOME%/lib/security/` for Java 8 & below; for Java 9 `%JAVA_HOME%/conf/security/`.
```
scp shrikanth@krbserver.exp.com:/etc/krb5.conf %JAVA_HOME%/conf/security/
```
* Now install Java JCE policy file to add support to AES 256 encryption if you chose so in Kerberos server list of supported encryption for Java 8 & lesser.   
Download the policy file depending on your Java version from http://www.oracle.com/technetwork/java/javase/downloads/index.html
Extract the files local_policy.jar & US_export_policy.jar under folder ```%JAVA_HOME%/jre/lib/security```
* Now generate the kerberos ticket by executing ```%JAVA_HOME%/bin/kinit krbuser```
* Verify the generated ticket by executing ```%JAVA_HOME%/bin/klist```

