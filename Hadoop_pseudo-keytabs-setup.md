Document assumes below variable as reference, you need to change this as per need. 
```
 mode=pseudo  #for pseudo distributed setup vs fully for fully distributed
 hdhost=server1.exp.com
```

## Keytab files
* Login to the machine where kerseros client or server is set up using any sudo'er
```
ssh shrikanth@server1.exp.com
```
* Set the mode
```
export hdroot=/usr/local/hadoop
export mode=pseudo
export hdhost=server1.exp.com
export kpass=1 #kerberos admin password

```


Add policies ***user, admin, service, host*** if not exists, since few of them already added in kerberos general setup.  

* Login to kerberos admin server *krbserver.exp.com* & execute below commands
```
echo $kpass | kadmin -p kadmin1/admin -q "addpol -minlength 1 -minclasses 1 user"	
echo $kpass | kadmin -p kadmin1/admin -q "addpol -minlength 1 -minclasses 1 service"

```
* Add principals for all services & HTTP service against hosts under service policy. There wont be any password & set to randkey
```
echo $kpass | kadmin -p kadmin1/admin -q "addprinc -policy service -randkey hdfs/$hdhost"
echo $kpass | kadmin -p kadmin1/admin -q "addprinc -policy service -randkey HTTP/$hdhost"
echo $kpass | kadmin -p kadmin1/admin -q "addprinc -policy service -randkey yarn/$hdhost"
echo $kpass | kadmin -p kadmin1/admin -q "addprinc -policy service -randkey mapred/$hdhost"

```
* Now go to every host add base directory & generate keytabs on these principals in target location
```
sudo mkdir -p $hdroot/$mode/secure/keytabs
cd $hdroot/$mode/secure/keytabs
sudo chown shrikanth:hadoop $hdroot/$mode/secure/keytabs
echo $kpass | kadmin -p kadmin1/admin -q "ktadd -k hdfs.keytab -randkey hdfs/$hdhost"
echo $kpass | kadmin -p kadmin1/admin -q "ktadd -k yarn.keytab -randkey yarn/$hdhost"
echo $kpass | kadmin -p kadmin1/admin -q "ktadd -k mapred.keytab -randkey mapred/$hdhost"
echo $kpass | kadmin -p kadmin1/admin -q "ktadd -k http.keytab -randkey HTTP/$hdhost"

```

* Now update the ownerships of each of keytabs created
```
sudo chown -R root:hadoop $hdroot/$mode/secure
sudo chown hdfs:hadoop hdfs.keytab
sudo chown hdfs:hadoop http.keytab
sudo chown yarn:hadoop yarn.keytab
sudo chown mapred:hadoop mapred.keytab

```
* You can verify the content & generate ticket using using below commands
```
sudo klist -k -t $hdroot/$mode/secure/keytabs/hdfs.keytab
sudo kinit -k -t $hdroot/$mode/secure/keytabs/hdfs.keytab hdfs/$hdhost
sudo klist

```