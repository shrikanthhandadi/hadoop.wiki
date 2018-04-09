### Introduction

Document will explain about how to setup one of the VMs taking Windows as host OS, VMware workstation player as hypervisor/virtualization software & Ubuntu as guest OS. The details include choosing the right version of the tools. Configuring a local LAN using typical wireless router with fixed IP address. Basic setup like installing JDK etc. 

### Tools & downloads
#### VMware workstation player
VMware workstation player is non-commercial light weight alternative for the VMware workstation software that will suffice for most of the learning usages. You should pick the right version for your host OS & processor architecture (32/64 bit). In our case we are picking 64bit version. You can download the latest version from official web site.
http://www.vmware.com/products/player/playerpro-evaluation.html
In case above link is inaccessible you can google for ‘vmware player download’ to get the latest link.

#### Ubuntu
Download the LTS (long time support) version which will have long time support. You can go with server edition or the desktop edition based on your need. In this case I will use server edition since I do not need any desktop features.

#### Installation
Installing VMware player is intuitive & should be simple. We don’t need to do anything specific. 

### Creating a virtual machine
Launch the ‘New Virtual Machine Wizard’ by navigating throw **Player > File > New Virtual Machine.**
Below are the list of screenshots with the entry that guides how to create a virtual machine. 
It is essential to choose the network type to be bridged if you are using wireless router for internet connection and would like to use the internet in the guest OS.


![](https://github.com/shrikanthhandadi/hadoop/blob/master/hadoop-setup/images/vmsetup/vm1.png)
![](https://github.com/shrikanthhandadi/hadoop/blob/master/hadoop-setup/images/vmsetup/vm2.png)
![](https://github.com/shrikanthhandadi/hadoop/blob/master/hadoop-setup/images/vmsetup/vm3.png)

![](https://github.com/shrikanthhandadi/hadoop/blob/master/hadoop-setup/images/vmsetup/vm4.png)
![](https://github.com/shrikanthhandadi/hadoop/blob/master/hadoop-setup/images/vmsetup/vm5.png)

#### Setup Super putty on windows + Open SSH on Ubuntu & connect 
If you chose to go with server edition here on wards it would be convenient if you connect via SuperPutty.

* Download & install SuperPutty using .msi from [here](https://github.com/jimradford/superputty/releases)
* Fire up VM & login.
* Install open ssh 
Run command  
```
sudo apt-get install openssh-server
```
* Obtain server IP by execute command `ifconfig` look for _inet addr:_ which will be your IP address.
* Now back in your windows open SuperPutty & enter above IP address then connect via SSH.




