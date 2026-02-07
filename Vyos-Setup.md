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

## Configuring fw01 for NAT FROM DMZ to WAN - 
>     configure 
>     set nat source rule 10 description "NAT FROM DMZ to WAN" 
>     set nat source rule 10 outbound-interface name eth0
>     set nat source rule 10 source address 172.16.50.0/29
>     set nat source rule 10 rule 10 translation address masquerade
>     commit
>     save

## Configuring fw01 for NAT FROM LAN to WAN 
>     configure
>     set nat source rule 20 description "NAT FROM LAN to WAN"
>     set nat source rule 20 outbound-interface name eth0
>     set nat source rule 20 source address 10.0.5.0/24
>     set nat source rule 20 translation address masquerade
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