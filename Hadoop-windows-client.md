We can use Hadoop windows client to run certain commands say copy huge file, submit mapreduce program from windows etc. This needs client specific Hadoop binaries built for Windows platform.

## Setup

* Copy your hadoop installation directory to windows from namenode or any of datanodes with help of [WinSCP](https://winscp.net/eng/download.php). The directory you can copy to any with around 1 GB space. 
* Add environment variable HADOOP_HOME pointing to Hadoop directory & %HADOOP_HOME%/bin in path

* We would update few essential binaries with windows version. Here we are not building any binaries by own, rather will download from below Git repositories as advised in [WindowsProblems](https://wiki.apache.org/hadoop/WindowsProblems). Thanks to steveloughran for [winutils.git](https://github.com/steveloughran/winutils.git). 
Assuming git is already installed in your system if not follow this guide -[install-git](https://www.atlassian.com/git/tutorials/install-git#windows)
```
git clone https://github.com/steveloughran/winutils.git /tmp/winutils
# Assuming version 2.8.1
cp \tmp\winutils\hadoop-2.8.1\* %HADOOP_HOME%\bin
```

## Verification

### Copy & cat file
* Generate Kerberos ticket for hduser
```
%JAVA_HOME%/bin/kinit -f hduser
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

