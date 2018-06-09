#### Introduction

Document guides to setup a fixed IP for VMs & few other things we need to take care while we have connect to each other hosts seamlessly say via SSH connections. Here we do not use any DNS lookup or anything, rather hosts file will be manually added with entries.

This guide assumes set of IP to hostname pair. Example : `192.168.1.151 server1.exp.com `   
You can change this to have your own values.

#### Steps
* Open SuperPutty & connect to respective host. The ip you can find our using command `ifconfig`

* Set the mode
```
export hdhost=server1.exp.com
export ipaddr=192.168.1.151
# \n separated ip-address hostname pairs of peer hosts
export peerhosts="192.168.1.152 server2.exp.com \n192.168.1.153 server3.exp.com\n192.168.1.154 server4.exp.com\n"
```
* Make sure timezone is set as expected
```
timedatectl | grep "Time zone"
sudo timedatectl set-timezone Asia/Kolkata
```
* Edit file /etc/network/interfaces & append with below content assuming the IP address is `192.168.1.151`.
```
#take a backup for safety
cp /etc/network/interfaces /tmp/network-interfaces 

sudo sed -i 's|iface ens33 inet dhcp|iface ens33 inet static \naddress '"$ipaddr"' \ngateway 192.168.1.1 \nnetmask 255.255.255.0 \ndns-nameservers 8.8.4.4 8.8.8.8\n|' /etc/network/interfaces 

```

* Update the hostname in `/etc/hostname` to server1.exp.com
```
cp /etc/hostname /tmp/hostname

sudo sh -c 'echo '"$hdhost"' > /etc/hostname'
```

* Update the `/etc/hosts` file with all the server name. This will be first place looked for hostname to ip resolution.  
Appends the value in 3rd line.
```
cp /etc/hosts /tmp/hosts

sudo sed -i '4i '"$ipaddr"' '"$hdhost"'\n' /etc/hosts
```

**_Miscellaneous_**: If you are using multiple hosts you can append the same here, make sure you do not have any duplicate entries.
```
if [ -n "$peerhosts" ]
then
sudo sed -i '5i '"$peerhosts"' ' /etc/hosts
fi
```
* Now we are good to reboot the server & can connect to the server externally using putty using above hostname
```
sudo sed -i '/127.0.1.1\tubuntu/d' /etc/hosts

sudo reboot             # error might get thrown, but retry

```

#### Windows setup
* Now if you are using windows update hosts file located at `C:\Windows\System32\drivers\etc\hosts` with above content
