# Connection
Gateway an einen DHCP Server anschließen und dann verbinden per ssh 

    ssh pi@X.X.X.X / raspberry 

# Expand file system

First get writeaccess

    ./enableWriteAccess.sh

Run config to resize partition

    sudo raspi-config

# Install the TTN client
Taken from the [guide](https://github.com/ttn-zh/ic880a-gateway/wiki)

    mkdir ttn
    cd ttn/
    git clone -b spi https://github.com/ttn-zh/ic880a-gateway.git ic880a-gateway
    cd ic880a-gateway/
    sudo ./install.sh spi

# Disable the Loriot service

    sudo systemctl disable loriot

# Setup openvpn with supervisor
Install the packages

   sudo apt-get update && sudo apt-get install openvpn && sudo apt-get install supervisor

Copy all vpn keys to the pi

    scp vlora007.crt vlora007.key vlora.ovpn pi@10.0.0.41:~/

# Install
