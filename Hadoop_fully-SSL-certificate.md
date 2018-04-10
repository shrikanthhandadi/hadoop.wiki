
* Generate the certificates in all the hosts following below guide.  
Below are the hosts where you want to repeat the guide. At last again in *server1*.
Make sure you set the attribute `mode=fully` with `srchost` in shown order 
` <blank> -> server1.exp.com -> server2.exp.com -> server3.exp.com -> server4.exp.com -> server1.exp.com`  
**Guide:** [Setup SSL](https://github.com/shrikanthhandadi/hadoop/wiki/Hadoop_pseudo-SSL-certificate)

* Now overwrite all.jks from server4 to all the hosts `server1.exp.com, server2.exp.com, server3.exp.com`.  
```
ssh shrikanth@server1.exp.com 
export hdroot=/usr/local/hadoop
export mode=pseudo

scp shrikanth@server4.exp.com:$hdroot/$mode/secure/ssl/CLIENT_KEY_LOCATION/all.jks $hdroot/$modesecure/ssl/CLIENT_KEY_LOCATION/all.jks

```
