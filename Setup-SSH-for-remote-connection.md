### Setup Open SSH
If you chose to go with server edition here on wards it would be convenient if you connect via SSH from any desktop environment like Windows or KDE.

* Spin up VM if already not & login.
* Install open ssh using command  
```
sudo apt-get install openssh-server -y
```
* Obtain server IP by execute command `ifconfig | grep "inet addr"` or `hostname -I` 

### Connecting from windows using SuperPutty
* Download & install SuperPutty using .msi from [here](https://github.com/jimradford/superputty/releases)
* Now back in your windows open SuperPutty & enter above IP address then connect via SSH.
