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
We simply download the binary from Kurt's repo, thx to his [work](https://github.com/kurta241/ttn-packet-forwarder-RPI_ARM6/wiki/Build-TTN-packet-forwarder-for-Lite-Gateway), as I couldn't get it compiled. 
Following is based on his work.
   
    cd 
    wget https://github.com/kurta241/ttn-packet-forwarder-RPI_ARM6/raw/master/packet-forwarder-linux-arm-imst_rpi-native
    chmod +x packet-forwarder-linux-arm-imst_rpi-native
    sudo mkdir /etc/ttn
    sudo mv packet-forwarder-linux-arm-imst_rpi-native /usr/bin/packet-forwarder
    packet-forwarder configure /etc/ttn/ttn.yml
    sudo mv .pktfwd.yml /etc/ttn/ttn.yml 

Add reset-pin to the config
    # sudo nano /etc/ttn/ttn.yml
    reset-pin: 5

Use install-systemd script.
    
    wget https://raw.githubusercontent.com/TheThingsNetwork/packet_forwarder/master/scripts/rpi/install-systemd.sh
    chmod +x install-systemd.sh
    sudo ./install-systemd.sh /usr/bin/packet-forwarder /etc/ttn/ttn.yml 

Enable and start daemon
   
    sudo systemctl daemon-reload
    sudo systemctl enable ttn-pkt-fwd
    sudo systemctl start ttn-pkt-fwd


# Disable the Loriot service

    sudo systemctl stop loriot
    sudo systemctl disable loriot

# Setup openvpn with supervisor
Install the packages

    sudo apt-get update && sudo apt-get install openvpn && sudo apt-get install supervisor

## Make sure supervisor log directory is created on startup
... otherwise supervisor will not start

Add following to `/etc/rc.local`

    # add this BEFORE exit 0
    if [ ! -d /var/log/supervisor ]; then
      mkdir /var/log/supervisor/
    fi

Copy all vpn keys to the pi

    scp vlora007.crt vlora007.key vlora.ovpn ca.crt pi@10.0.0.41:~/openvpn
    sudo mv openvpn /opt/openvpn

edit and update vlora.ovpn to have an absolute path to the key files
 
    ca /opt/openvpn/ca.crt
    cert /opt/openvpn/vlora007.crt
    key /opt/openvpn/vlora007.key


## Setup supervisor to monitor openvpn
First do a quick test to see if the tunnel stays up

    sudo openvpn vlora.ovpn

If the tunnel stays up. Keep it up ;), set up supervisor

Add the following script `/etc/supervisor/conf.d/50-vlora-openvpn-svc.conf`

    sudo nano /etc/supervisor/conf.d/50-vlora-openvpn-svc.conf

with the following content

```
[program:vlora-openvpn-svc]
command = openvpn /opt/openvpn/vlora.ovpn
autostart = true
autorestart = true
redirect_stderr = true
stdout_logfile = /var/log/vlora-openvpn.log
stdout_logfile_maxbytes = 64MB
stdout_logfile_backups = 5
```
    
## Modify and setup log paths (as most of the filesystem is readonly and not persistent)

    cd
    mkdir logs/supervisor
    touch logs/supervisor/supervisord.log

## Edit supervisor log path
  
   sudo nano /etc/supervisor/supervisord.conf

and update the log paths

```
[supervisord]
logfile=/var/log/supervisor/supervisord.log ; (main log file;default $CWD/supervisord.log)
pidfile=/var/run/supervisord.pid ; (supervisord pidfile;default supervisord.pid)
childlogdir=/var/log/supervisor            ; ('AUTO' child log dir, default $TEMP)
```

# create new user vlora
    
```
sudo -s
useradd -m -d /home/vlora vlora
passwd vlora
adduser vlora sudo

# finally delete pi user
userdel pi
```

# Configuring a flashed image

## Flash the micro sd card with the image

   sudo dd bs=4M if=vlora.img of=/dev/mmcblk0 conv=fsync

## update hostname

    sudo nano /etc/hostname

## copy certificates

```
scp vlora008* vlora@192.168.1.101:~/
sudo mv vlora008* /opt/openvpn
```

## update vlora.ovpn config to new certs
```
sudo nano /opt/openvpn/vlora.ovpn
# update these 2 lines
cert /opt/openvpn/vlora008.crt
key /opt/openvpn/vlora008.key

```

Cleanup the other vlora007 files

     sudo rm /opt/openvpn/vlora007*

## configure on TTN
First run the packet forwarder config

Register on [ttn](https://console.thethingsnetwork.org/gateways) first. Set the id `vlora008` and get the Gateway key.

    /usr/bin/packet-forwarder configure ttn.yml
    # update the content of the generated configuration to /etc/ttn/ttn.yml
    # nano /etc/ttn/ttn.yml 
    
## Set the new password conforming to our pattern

    passwd
