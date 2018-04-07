We can use Hadoop windows client to run certain commands say copy huge file, submit mapreduce program from windows etc. This needs client specific Hadoop binaries built for Windows platform.

## Setup

* Copy your hadoop installation directory to windows from namenode or any of datanodes with help of [WinSCP](https://winscp.net/eng/download.php). The directory you can copy to any with around 1 GB space. 
Windows shell script
```
mkdir -p f:\hadoop\runtime\client\hadoop-3.0.0
f:
cd f:\hadoop\runtime\client\hadoop-3.0.0
scp -r shrikanth@server1.exp.com:/usr/local/hadoop/pseudo/hadoop-3.0.0/bin .
scp -r shrikanth@server1.exp.com:/usr/local/hadoop/pseudo/hadoop-3.0.0/etc .
scp -r shrikanth@server1.exp.com:/usr/local/hadoop/pseudo/hadoop-3.0.0/etc .

scp -r shrikanth@server1.exp.com:/usr/local/hadoop/pseudo/hadoop-3.0.0/etc .

```
* Add environment variable HADOOP_HOME pointing to above Hadoop directory & %HADOOP_HOME%/bin in path
```
setx HADOOP_HOME "F:\hadoop\runtime\client\hadoop-3.0.0"
setx HADOOP_HOME="F:\hadoop\runtime\client\hadoop-3.0.0"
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

### Copy & cat file
* Generate Kerberos ticket for hduser
Note: you should be copied krb5.conf file under java %JAVA_HOME%/jre/lib/security/ for this to work. Refer kerberos setup for more details.
```
%JAVA_HOME%/bin/kinit -f F:\hadoop\runtime\secure\hduser
```
* Copy a generated sample file to cluster
```
echo "4 \n5 \n6" > \tmp\sample_win.txt
hadoop fs -copyFromLocal /tmp/sample_win.txt
```
* Verify just copied file content
```
hadoop fs -cat sample_win.txt
```
### Run a mapreduce program
Below job is one of samples included in Hadoop distribution.

