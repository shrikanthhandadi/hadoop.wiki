#### Introduction
Document guides to setup a fixed IP for VMs & few other things we need to take care while we have connect to each other hosts seamlessly say via SSH connections. Here we do not use any DNS lookup or anything, rather hosts file will be manually added with entries.
Assuming we have below set of IP mappings & krbserver.exp.com is for kerberos service  
*192.168.1.151 server1.exp.com  krbserver.exp.com  
192.168.1.152 server2.exp.com  
192.168.1.153 server3.exp.com  
192.168.1.154 server4.exp.com*  

#### Steps
* Install SSH server so that we would be ablt to switch over to connect to servers remotely
```
sudo apt-get install openssh-server
```
* Edit file /etc/network/interfaces & append with below content assuming the IP address is 192.168.1.151. We need to repeat the same for all other hosts

```
sudo vi /etc/network/interfaces
```
```
iface ens33 inet dhcp
```
to
```
iface ens33 inet static
address 192.168.1.151
gateway 192.168.1.1
netmask 255.255.255.0
dns-nameservers 8.8.4.4 8.8.8.8
```
* Now we are good to reboot the server & can connect to the server externally using putty 
```
sudo rebooot
```
* Update the hostname to server1.exp.com
```
sudo sh -c 'echo "server1.exp.com" > /etc/hostname'
```

* Update the hosts file with all the servers with below content
```
sudo sed -i '3i 192.168.1.151 server1.exp.com krbserver.exp.com \n192.168.1.152 server2.exp.com \n192.168.1.153 server3.exp.com\n192.168.1.154 server4.exp.com\n' /etc/hosts
```
```
192.168.1.151 server1.exp.com  krbserver.exp.com
192.168.1.152 server2.exp.com  
192.168.1.153 server3.exp.com  
192.168.1.154 server4.exp.com  
```

* Now if you are using windows update hosts file located at `C:\Windows\System32\drivers\etc\hosts` with above content



If you are using windows as host OS, you can use tools like superputty to access the hosts.

