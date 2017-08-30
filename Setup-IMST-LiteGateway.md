# Connection
Gateway an einen DHCP Server anschließen und dann verbinden per ssh 

    ssh pi@X.X.X.X / raspberry 

# Expand file system

First get writeaccess

    ./enableWriteAccess.sh

# Disable read only mounting

... so we can have logs written

    sudo nano /etc/fstab
    # edit / partition from _ro_ to _rw_ so it looks like this
    /dev/mmcblk0p2  /               ext4    rw,defaults,noload,noatime  0       1



Run config to resize partition

    sudo raspi-config

# Install the TTN client

    sudo apt-get install golang
    echo "export PATH=$PATH:/usr/local/go/bin" >> ~/.bashrc
    echo "export GOPATH=$HOME/go" >> ~/.bashrc
    source ~/.bashrc
    go get -u github.com/TheThingsNetwork/packet_forwarder
    cd ~/go/src/github.com/TheThingsNetwork/packet_forwarder/
    echo "PLATFORM=imst_rpi" >> ~/./github/lora_gateway/libloragw/library.cfg


Taken from the [guide](https://github.com/ttn-zh/ic880a-gateway/wiki)

    mkdir ttn
    cd ttn/
    git clone -b spi https://github.com/ttn-zh/ic880a-gateway.git ic880a-gateway
    cd ic880a-gateway/
    sudo ./install.sh spi

# Disable the Loriot service

    sudo update-rc.d -f loriot remove

# Setup openvpn with supervisor
Install the packages

    sudo apt-get update && sudo apt-get install openvpn && sudo apt-get install supervisor

Copy all vpn keys to the pi

    scp vlora007.crt vlora007.key vlora.ovpn ca.crt pi@10.0.0.41:~/openvpn

edit and update vlora.ovpn to have an absolute path to the key files

   ca /home/pi/openvpn/ca.crt
   cert /home/pi/openvpn/vlora007.crt
   key /home/pi/openvpn/vlora007.key


## Setup supervisor to monitor openvpn
First do a quick test to see if the tunnel stays up

    sudo openvpn vlora.ovpn

If the tunnel stays up. Keep it up ;), set up supervisor

Add the following script `/etc/supervisor/conf.d/50-vlora-openvpn-svc.conf`

    sudo nano /etc/supervisor/conf.d/50-vlora-openvpn-svc.conf

with the following content

    [program:vlora-openvpn-svc]
    command = openvpn /home/pi/openvpn/vlora.ovpn
    autostart = true
    autorestart = true
    redirect_stderr = true
    stdout_logfile = /home/pi/logs/vlora-openvpn.log
    stdout_logfile_maxbytes = 64MB
    stdout_logfile_backups = 5
    
## Modify and setup log paths (as most of the filesystem is readonly and not persistent)

    cd
    mkdir logs/supervisor
    touch logs/supervisor/supervisord.log

## Edit supervisor log path
  
   sudo nano /etc/supervisor/supervisord.conf

and update the log paths

```
[supervisord]
#logfile=/var/log/supervisor/supervisord.log ; (main log file;default $CWD/supervisord.log)
logfile=/home/pi/logs/supervisor/supervisord.log ; (main log file;default $CWD/supervisord.log)
pidfile=/var/run/supervisord.pid ; (supervisord pidfile;default supervisord.pid)
#childlogdir=/var/log/supervisor            ; ('AUTO' child log dir, default $TEMP)
childlogdir=/home/pi/logs/supervisor            ; ('AUTO' child log dir, default $TEMP)
```
