### Introduction
This guide tells you how to setup Java in Ubuntu environment


### Steps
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
* Add JAVA_HOME
```
echo "export JAVA_HOME=/usr/lib/jvm/java-8-oracle" > ~/.bash_profile
sh -c 'echo "PATH=\$JAVA_HOME/bin:\$PATH" >> ~/.bash_profile'
source ~/.bash_profile
which java
```