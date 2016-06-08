# ttnctrl

    #list applications
    ./ttnctl application


# LinkLabs Router

Here's a quick guide to configure the link labs router

First stop the LL paket forwarder

   supervisorctl stop pkt-fwd

   # Modify global_conf.json in /etc/pkt_fwd
   
       "gateway_conf": {
        "gateway_ID": "YOURID",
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
   { 
    "gateway_conf" : {
        "gateway_ID": "9d42000db93e83a9",
        "server_address": "router.eu.thethings.network",
        "serv_port_up": 1700,
        "serv_port_down": 1700
     } 
   }

Test your setup by running the install paket forwarder manually

    /usr/bin/basic_pkt_fwd

It should start and tell you its connecting to the things network 



  
   # Start pkt forwarder
   /usr/bin/basic_pkt_fwd 