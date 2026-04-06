## Change VyOS Password - 
>     configure
>     set system login user 'username' authentication plaintext-password 'new password' 
>     commit
>     save
*Note to self, do not use special characters in vyos password or everything breaks and you can not get back into your account

## Set hostname - 
>     configure
>     set system host-name fw01-jeffrey
>     commit
>     save
>     exit 

## Set up Network interfaces - 
>     configure
>     set interfaces ethernet ethX description "Interface Description" 
>     set interfaces ethernet ethX address "IPAddress/Mask"
>     commit
>     save
>     exit

## Set up Gateway and DNS - 
>     configure 
>     set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
>     set system name-server 10.0.17.2
>     commit
>     save

## Turn on SSH and Secure with RSA Key Based Authentication 
>     ssh-keygen
>     #Press Enter for Default location
>     #Either Enter passphrase or press enter for no passphrase 
>     ssh-copy-id "user@ipaddress"

## NAT Configurations
### Configuring fw01 for NAT FROM DMZ to WAN - 
>     configure 
>     set nat source rule 10 description "NAT FROM DMZ to WAN" 
>     set nat source rule 10 outbound-interface name eth0
>     set nat source rule 10 source address 172.16.50.0/29
>     set nat source rule 10 rule 10 translation address masquerade
>     commit
>     save

### Configuring fw01 for NAT FROM LAN to WAN 
>     configure
>     set nat source rule 20 description "NAT FROM LAN to WAN"
>     set nat source rule 20 outbound-interface name eth0
>     set nat source rule 20 source address 10.0.5.0/24
>     set nat source rule 20 translation address masquerade
>     commit
>     save

### Configure fw01 for NAT Destination rules from HTTP->WEB01
>     set nat destination rule 10 description 'HTTP->WEB01'
>     set nat destination rule 10 inbound-interface name eth0
>     set nat destination rule 10 protocol 'tcp'
>     set nat destination rule 10 destination port '80'
>     set nat destination rule 10 translation address '192.168.0.100'
>     set nat destination rule 10 translation port '80'

### Port Forward TCP/22 to Jump on fw01
>     configure
>     set nat destination rule 22 inbound-interface eth0
>     set nat destination rule 22 protocol tcp
>     set nat destination rule 22 destination port 22
>     set nat destination rule 22 translation address 172.16.50.4
>     set nat destination rule 22 translation port 22
>     commit
>     save

## Configuring fw01 for DNS forwarding 
>     configure
>     set service dns forwarding listen-address 172.16.50.2
>     set service dns forwarding allow-from 172.16.50.0/29
>     set service dns forwarding allow-from 172.16.150.0/24
>     set service dns forwarding system
>     commit
>     save 

## How to Log Authpriv Messages
>     Configure
>     set system syslog remote 172.16.50.5 facility authpriv level info
>     commit
>     save

## FW-01 Firewall Rules 
### WAN-to-DMZ
>     configure
>     set firewall ipv4 name WAN-to-DMZ rule 10 action accept
>     set firewall ipv4 name WAN-to-DMZ rule 10 destination address <web01_IP_address>
>     set firewall ipv4 name WAN-to-DMZ rule 10 destination port 80
>     set firewall ipv4 name WAN-to-DMZ rule 10 protocol tcp
>     commit
>     save

>     configure
>     set firewall ipv4 name WAN-to-DMZ rule 20 action accept
>     set firewall ipv4 name WAN-to-DMZ rule 20 protocol icmp
>     set firewall ipv4 name WAN-to-DMZ rule 20 destination address 172.16.50.4
>     commit
>     save

>     configure
>     set firewall ipv4 name WAN-to-DMZ rule 30 action accept
>     set firewall ipv4 name WAN-to-DMZ rule 30 protocol tcp
>     set firewall ipv4 name WAN-to-DMZ rule 30 destination address 172.16.50.4
>     set firewall ipv4 name WAN-to-DMZ rule 30 destination port 22
>     commit
>     save

### DMZ-to-WAN
>     configure
>     set firewall ipv4 name DMZ-to-WAN rule 1 action accept
>     set firewall ipv4 name DMZ-to-WAN rule 1 state established
>     set firewall ipv4 name DMZ-to-WAN rule 1 state related
>     commit
>     save

### DMZ-to-LAN
>     configure
>     set firewall ipv4 name DMZ-to-LAN default-action drop
>     set firewall ipv4 name LAN-to-DMZ default-action drop
>     set firewall ipv4 name DMZ-to-LAN default-log
>     set firewall ipv4 name LAN-to-DMZ default-log
>     commit
>     save

>     configure
>     set firewall zone DMZ from LAN firewall name LAN-to-DMZ
>     set firewall zone LAN from DMZ firewall name DMZ-to-LAN
>     commit
>     save

### LAN-to-WAN
>     configure
>     set firewall ipv4 name LAN-to-WAN default-action drop
>     set firewall ipv4 name LAN-to-WAN default-log
>     set firewall ipv4 name LAN-to-WAN rule 1 action accept
>     set firewall ipv4 name LAN-to-WAN rule 1 state new
>     commit
>     save

>     configure
>     set firewall zone WAN from LAN firewall name LAN-to-WAN
>     commit
>     save

### WAN-to-LAN
>     configure
>     set firewall ipv4 name WAN-to-LAN default-action drop
>     set firewall ipv4 name WAN-to-LAN default-log
>     set firewall ipv4 name WAN-to-LAN rule 1 action accept
>     set firewall ipv4 name WAN-to-LAN rule 1 state established
>     set firewall ipv4 name WAN-to-LAN rule 1 state related
>     commit
>     save

>     configure
>     set firewall zone LAN from WAN firewall name WAN-to-LAN
>     commit
>     save

### LAN-to-DMZ
>     configure
>     set firewall ipv4 name LAN-to-DMZ rule 1 action accept
>     set firewall ipv4 name LAN-to-DMZ rule 1 state established
>     set firewall ipv4 name LAN-to-DMZ rule 1 state related
>     set firewall ipv4 name LAN-to-DMZ rule 10 action accept
>     set firewall ipv4 name LAN-to-DMZ rule 10 destination address <web01_IP>
>     set firewall ipv4 name LAN-to-DMZ rule 10 destination port 80
>     set firewall ipv4 name LAN-to-DMZ rule 10 protocol tcp
>     set firewall ipv4 name LAN-to-DMZ rule 20 action accept
>     set firewall ipv4 name LAN-to-DMZ rule 20 source address <mgmt01_IP>
>     set firewall ipv4 name LAN-to-DMZ rule 20 destination port 22
>     set firewall ipv4 name LAN-to-DMZ rule 20 protocol tcp
>     commit
>     save

### DMZ-to-LAN
>     configure
>     set firewall ipv4 name DMZ-to-LAN rule 1 action accept
>     set firewall ipv4 name DMZ-to-LAN rule 1 state established
>     set firewall ipv4 name DMZ-to-LAN rule 1 state related
>     set firewall ipv4 name DMZ-to-LAN rule 10 action accept
>     set firewall ipv4 name DMZ-to-LAN rule 10 destination address 172.16.200.10
>     set firewall ipv4 name DMZ-to-LAN rule 10 destination port 1514,1515
>     set firewall ipv4 name DMZ-to-LAN rule 10 protocol tcp
>     commit
>     save

## MGMT-FW Firewall Rules 
### LAN-to-MGMT
>     configure
>     set firewall ipv4 name LAN-to-MGMT default-action drop
>     set firewall ipv4 name LAN-to-MGMT default-log
>     set firewall ipv4 name LAN-to-MGMT rule 1 action accept
>     set firewall ipv4 name LAN-to-MGMT rule 1 state established
>     set firewall ipv4 name LAN-to-MGMT rule 1 state related
>     set firewall ipv4 name LAN-to-MGMT rule 10 action accept
>     set firewall ipv4 name LAN-to-MGMT rule 10 destination address <wazuh_IP>
>     set firewall ipv4 name LAN-to-MGMT rule 10 destination port 1514,1515
>     set firewall ipv4 name LAN-to-MGMT rule 10 protocol tcp
>     set firewall ipv4 name LAN-to-MGMT rule 20 action accept
>     set firewall ipv4 name LAN-to-MGMT rule 20 source address <mgmt01_IP>
>     set firewall ipv4 name LAN-to-MGMT rule 20 destination address <wazuh_IP>
>     set firewall ipv4 name LAN-to-MGMT rule 20 destination port 443
>     set firewall ipv4 name LAN-to-MGMT rule 20 protocol tcp
>     set firewall ipv4 name LAN-to-MGMT rule 30 action accept
>     set firewall ipv4 name LAN-to-MGMT rule 30 source address <mgmt01_IP>
>     set firewall ipv4 name LAN-to-MGMT rule 30 destination address <wazuh_IP>
>     set firewall ipv4 name LAN-to-MGMT rule 30 destination port 22
>     set firewall ipv4 name LAN-to-MGMT rule 30 protocol tcp
>     commit
>     save

### MGMT-to-LAN 
>     configure
>     set firewall ipv4 name MGMT-to-LAN default-action drop
>     set firewall ipv4 name MGMT-to-LAN default-log
>     set firewall ipv4 name MGMT-to-LAN rule 1 action accept
>     set firewall ipv4 name MGMT-to-LAN rule 1 state established
>     set firewall ipv4 name MGMT-to-LAN rule 1 state related
>     set firewall ipv4 name MGMT-to-LAN rule 10 action accept
>     set firewall ipv4 name MGMT-to-LAN rule 10 destination address 172.16.0.0/12
>     commit
>     save

### Assign firewalls to zones 
>     configure
>     set firewall zone MGMT from LAN firewall name LAN-to-MGMT
>     set firewall zone LAN from MGMT firewall name MGMT-to-LAN
>     commit
>     save

## Firewall Rules to allow wks to Join Created Domain 

### Edge01 Configurations 
>     set firewall group port-group AD-TCP port 53
>     set firewall group port-group AD-TCP port 88
>     set firewall group port-group AD-TCP port 135
>     set firewall group port-group AD-TCP port 139
>     set firewall group port-group AD-TCP port 389
>     set firewall group port-group AD-TCP port 445
>     set firewall group port-group AD-TCP port 464
>     set firewall group port-group AD-TCP port 636
>     set firewall group port-group AD-TCP port 3268

>     set firewall group port-group AD-UDP port 53
>     set firewall group port-group AD-UDP port 88
>     set firewall group port-group AD-UDP port 123
>     set firewall group port-group AD-UDP port 389
>     set firewall group port-group AD-UDP port 464

>     set firewall name LAN-to-MGMT rule 10 action accept
>     set firewall name LAN-to-MGMT rule 10 protocol tcp
>     set firewall name LAN-to-MGMT rule 10 destination group port-group AD-TCP

>     set firewall name LAN-to-MGMT rule 11 action accept
>     set firewall name LAN-to-MGMT rule 11 protocol udp
>     set firewall name LAN-to-MGMT rule 11 destination group port-group AD-UDP
>     commit
>     save 

>     set firewall name LAN-to-MGMT rule 12 action accept
>     set firewall name LAN-to-MGMT rule 12 protocol tcp
>     set firewall name LAN-to-MGMT rule 12 destination port 49152-65535
>     commit
>     save