We can use Hadoop windows client to run certain commands say copy huge file, submit mapreduce program from windows etc. This needs client specific Hadoop binaries built for Windows platform.

## Setup
* Check /etc/hosts file
Note: If multiple entries assigned to namenode/resouce manager IP address, the name used in yarn-site.xml should apprear first 
```
f:\hadoop\runtime\client\hadoop-3.0.0\etc\hadoop>cat c:\Windows\system32\drivers\etc\hosts

  192.168.1.151 server1.exp.com         krbserver.exp.com                       server1         krbserver
  192.168.1.152 server2.exp.com         server2
```

* Copy your hadoop installation directory to windows from namenode or any of datanodes with help of [WinSCP](https://winscp.net/eng/download.php). The directory you can copy to any with around 1 GB space. 
Windows shell script
```
mkdir -p f:\hadoop\runtime\client\hadoop-3.0.0\share
f:
cd f:\hadoop\runtime\client\hadoop-3.0.0
scp -r shrikanth@server1.exp.com:/usr/local/hadoop/pseudo/hadoop-3.0.0/bin .
scp -r shrikanth@server1.exp.com:/usr/local/hadoop/pseudo/hadoop-3.0.0/etc .
scp -r shrikanth@server1.exp.com:/usr/local/hadoop/pseudo/hadoop-3.0.0/libexec .
scp -r shrikanth@server1.exp.com:/usr/local/hadoop/pseudo/hadoop-3.0.0/share/hadoop share\
```
* Update %HADOOP_HOME%/etc/hadoop/yarn-site.xml with host details
```
	<property>
		<name>yarn.resourcemanager.address</name>
		<value>server1.exp.com:8032</value>
	</property>
```
* Add environment variable HADOOP_HOME pointing to above Hadoop directory & `%HADOOP_HOME%/bin` in path
```
setx HADOOP_HOME "F:\hadoop\runtime\client\hadoop-3.0.0"
set HADOOP_HOME="F:\hadoop\runtime\client\hadoop-3.0.0"
setx PATH "%HADOOP_HOME%/bin;%PATH%"
```
* We would update few essential binaries with windows version. Here we are not building any binaries by own, rather will download from below Git repositories as advised in [WindowsProblems](https://wiki.apache.org/hadoop/WindowsProblems). Thanks to steveloughran for [winutils.git](https://github.com/steveloughran/winutils.git). 
Assuming git is already installed in your system if not follow this guide -[install-git](https://www.atlassian.com/git/tutorials/install-git#windows)

```
git clone https://github.com/steveloughran/winutils.git f:/tmp/winutils
# Assuming version 3.0.0
cp f:\tmp\winutils\hadoop-3.0.0\bin\* %HADOOP_HOME%\bin
```
* Now get a kerberos keytab from testuser hduser.
Note: sharing keytab is security concern, this is for demo only.
```
mkdir F:\hadoop\runtime\secure\
scp hduser@server1.exp.com:~/secure/keytabs/hduser.keytab F:\hadoop\runtime\secure\
```
## Verification

### Copy & verify sample file
* Generate Kerberos ticket for hduser
Note: you should setup kerberos windows set up before you do this. Refer kerberos setup section.
```
%JAVA_HOME%/bin/kinit -f -k -t F:\hadoop\runtime\secure\hduser.keytab hduser
```
* Copy a generated sample file to cluster
```
echo "Sample file for word count \nword count sample \ncount" > \tmp\sample_win.txt
hadoop fs -copyFromLocal /tmp/sample_win.txt
```
* Verify just copied file content
```
hadoop fs -cat sample_win.txt
```
### Run a mapreduce program
* Run the sample included in Hadoop distribution.
```
hadoop fs -rm -r output/1
hadoop jar %HADOOP_HOME%/share/hadoop/mapreduce/hadoop-mapreduce-examples-3.0.0.jar wordcount input output/1
hadoop fs -ls output/1
```
* Verify the program output using command `hadoop fs -cat output/1/part-r-00000`

