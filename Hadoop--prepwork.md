### Introduction
This page will cover the any prepwork that needed for setting up hadoop installation.

### Setup JDK
Identify the right version of Java for your choice of Hadoop version. Typically all current 3.7.x & 3.8.x will work on Java 8.
* Search if you have Oracle Java available in apt cache, if not add one using below commands
```
apt-cache search jdk | grep -i oracle
```
If not add the repository & synch-up the cache using below commands.
```
sudo apt-get install software-properties-common
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
```
* Install Java
```
sudo apt-get install oracle-java8-installer
```
* Verify the Java setup by using below commands
```
which java
java -version
ls -ltr /usr/bin/java /etc/alternatives/java
```
### Install JCE policy file to support AES 256 encryption

```
wget --continue --no-check-certificate -P /tmp/ --header "Cookie: oraclelicense=accept-securebackup-cookie"  http://download.oracle.com/otn-pub/java/jce/8/jce_policy-8.zip

sudo apt install unzip

unzip /tmp/jce_policy-8.zip -d /tmp

sudo cp /tmp/UnlimitedJCEPolicyJDK8/local_policy.jar  /usr/lib/jvm/java-8-oracle/jre/lib/security/local_policy.jar
sudo cp /tmp/UnlimitedJCEPolicyJDK8/US_export_policy.jar  /usr/lib/jvm/java-8-oracle/jre/lib/security/US_export_policy.jar

```

### Downloads
Download Hadoop & Hive which we will set up to directory of your choice, say ~/downloads/hadoop

* Download Hadoop
```
wget -P ~/downloads/hadoop http://www-us.apache.org/dist/hadoop/common/hadoop-2.8.1/hadoop-2.8.1.tar.gz
```
* Download Hive
```
wget -P ~/downloads/hadoop http://www-eu.apache.org/dist/hive/hive-2.3.0/apache-hive-2.3.0-bin.tar.gz
```
### Create common directory structure
```
sudo mkdir -p /usr/local/hadoop/pseudo
sudo mkdir -p /usr/local/hadoop/secure
sudo mkdir -p /usr/local/hadoop/fully
sudo mkdir -p /usr/local/hadoop/bin

```
### Setup users & groups

### Setup password less authentication 

### Generate keytabs
