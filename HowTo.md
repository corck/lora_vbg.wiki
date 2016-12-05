# ttnctrl

    #list applications
    ./ttnctl application


# LinkLabs Router

Here's a quick guide to configure the link labs router

First stop the LL paket forwarder

    supervisorctl stop pkt-fwd

Next modify the config files

    # Modify global_conf.json in /etc/pkt_fwd
    # YOURID is a 64bit id, something like 9d42000db93e83a9, unique to your router
   
       "gateway_conf": {
        "gateway_ID": "YOURID (64bit)",
        /* change with default server address/ports, or overwrite in local_conf.json */
        "server_address": "router.eu.thethings.network",
        "serv_port_up": 1700,
        "serv_port_down": 1700,
        /* adjust the following parameters for your network */
        /* "keepalive_interval": 10, */
        /* "stat_interval": 30, */
        /* "push_timeout_ms": 100, */
        /* forward only valid packets */
        "forward_crc_valid": true,
        "forward_crc_error": false,
        "forward_crc_disabled": true
    }

     # Modify local_conf.json in /etc/pkt_fwd
     # YOURID is a 64bit id, something like 9d42000db93e83a9, unique to your router
     { 
      "gateway_conf" : {
         "gateway_ID": "YOURID (64bit)",
        "server_address": "router.eu.thethings.network",
        "serv_port_up": 1700,
        "serv_port_down": 1700
     } 
    }

Test your setup by running the installed paket forwarder manually

    cd /etc/pkt_fwd
    /usr/bin/basic_pkt_fwd

It should start and tell you its connecting to the things network 

    INFO: server hostname or IP address is configured to "router.eu.thethings.network"
    INFO: upstream port is configured to "1700"
    INFO: downstream port is configured to "1700"

If that is working you are set up.

# Configure the Router to auto connect to TTN

We modify the built in service from Link Labs that is started automatically. We need to modify the config file
to not check for VPN connection and use global configs
 
    nano /etc/pkt_fwd/pkt_fwd.sh

    #!/bin/bash
    
    cleanup()
    {
            # Make SURE this gets whacked.
            pkill -9 basic_pkt_fwd
    }
    
    trap cleanup EXIT
    
    source /etc/default/pkt_fwd

    # Since the package is installed into a gold master, when it's deployed
    # the mac address will be wrong, so update it every time we start.

    MYMAC=$( cat /sys/class/net/eth1/address | tr -d ':' )

    RUNNING=yes

    while [ -n "${RUNNING}" ] ; do
     
            cd /etc/pkt_fwd
    
            stdbuf -oL -eL /usr/bin/basic_pkt_fwd
    
            RL=$( runlevel | cut -d' ' -f 2 )
            [ "${RL}" -lt 2 -o "${RL}" -gt 5 ] && unset RUNNING
    done

    exit 0

Start the service manually again

    supervisorctl start pkt-fwd

If that works it will now connect to TTN automatically on each reboot / start

*LinkLabs Service Cleanup* 

After configuring Wifi (if you need it) I don't want to have the interface and other LinkLabs services started automatically, however I'll keep them available.

There are 2 services, one is to run the web server and the other one for some traffic messaging, not sure what it does exactly (I didn't care).

The services are monitored by _supervisor_, so we'll modify 

`/etc/supervisor/conf.d/50-llgw-msg_traf-svc.conf`
`/etc/supervisor/conf.d/50-vlora-openvpn-svc.conf`

and set `autostart = false` to not have it start by default, but we still can start it if we need it, e.g. for configuring WIFI easily.

** VPN Monitoring Cron Job **
LinkLabs has also installed it's own VPN tunnel that it monitors through a cron job. As I'm setting up my own cron job (and you might not want your router in that VPN) you need to disable the cron job.

Simply delete the cron job configuration in `/etc/cron.d/ovpn_verify`

`rm /etc/cron.d/ovpn_verify`.

That should be it I think.

# Optional - Monitor your VPN with supervisor

Add the following script to your `/etc/supervisor/conf.d/50-vlora-openvpn-svc.conf`

    [program:vlora-openvpn-svc]
    command = openvpn /etc/openvpn/vlora1.ovpn
    autostart = true
    autorestart = true
    redirect_stderr = true
    stdout_logfile = /var/log/vlora1-openvpn.log
    stdout_logfile_maxbytes = 64MB
    stdout_logfile_backups = 5
