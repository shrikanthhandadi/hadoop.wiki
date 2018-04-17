Here we are going to setup the Hadoop in fully distributed mode. This will help you to get a better understanding of typical cluster where we would use different servers (VMs) for different components like namenode, secondary namenode, datanodes etc.
```
Namenode - server1.exp.com
Secondary namenode - server2.exp.com
Datanode1 - server3.exp.com
Datanode2 - server4.exp.com
```
If you are real curious you can see how a dynamic jvm container initiated in the respective data nodes & exit once job done. That is actually means near data processing or send computation near data.

