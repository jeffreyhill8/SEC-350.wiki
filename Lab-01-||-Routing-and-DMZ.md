# Main Overview 
This lab marks the start of our network, we configure a total of four different machines, first we have out RW01 machine which is our road warrior linux laptop, this laptop sits outside our organizations network. Second we see our fire wall, this firewall is a vyos router/firewall whose main goal is to connect the SEC-350 ISP, DMZ, and LAN networks to one another. Then we have our LOG01 and WEB01 machines, WEB01 is our organizations web server run in the DMZ and the LOG01 machine is the organizations Rocky log server which we have currently running in our DMZ but this will change later. We do initial configurations of each of these machines as well as configure rsyslog services between WEB and LOG. 

# Notes on Completion 
## Configuring rw01 - 
### Change Password - 
>     passwd 
### Add new Sudo User Account - 
>     sudo adduser "Username" 
>     sudo usermod -aG sudo "Username" 
### Set Hostname -
>     sudo hostnamectl set-hostname "Hostname" 
### Set Network Configurations - 
>     Sudo nano /etc/netplan/01-network-manager-all.yaml
 
>     network:
>       version: 2
>       renderer: networkd
>       ethernets:
>         ens18:
>           dhcp4: no
>           addresses: [10.0.17.120/24]
>           routes:
>             - to: default
>               via: 10.0.17.2
>           nameservers:
>             addresses: [8.8.8.8, 8.8.4.4]

## Fw01 configuration - 
### Set hostname - 
>     configure
>     set system host-name fw01-jeffrey
>     commit
>     save
>     exit 
### Set up Network interfaces - 
>     configure
>     set interfaces ethernet ethX description "Interface Description" 
>     set interfaces ethernet ethX address "IPAddress/Mask"
>     commit
>     save
>     exit

### Set up Gateway and DNS - 
>     configure 
>     set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
>     set system name-server 10.0.17.2
>     commit
>     save

## Web01 Configuration - 
### Set hostname -
>     sudo su 
>     nmtui
>     Set system hostname  

### Change IP address - 
>     nmtui
>     Edit a Connection
>     ens18
>     IPv4 Configuration 
>     Change Addresses to 172.16.50.3/29
>     Change Gateway and DNS servers to 172.16.50.2

### Create new Sudo User - 
>     sudo su
>     useradd "Username" 
>     passwd "Username" 
>     usermod -aG wheel "username" 

### Configuring fw01 for NAT and DNS Forwarding on fw01 - 
>     configure 
>     set nat source rule 10 description "NAT FROM DMZ to WAN" 
>     set nat source rule 10 outbound-interface name eth0
>     set nat source rule 10 source address 172.16.50.0/29
>     set nat source rule 10 rule 10 translation address masquerade
>     commit
>     save

### Configuring fw01 for DNS forwarding 
>     set service dns forwarding listen-address 172.16.50.2
>     set service dns forwarding allow-from 172.16.50.0/29
>     set service dns forwarding system
>     commit
>     save 

### Configure httpd on web01 - 
>     sudo yum install httpd -y
>     sudo systemctl start httpd
>     sudo systemctl enable httpd
>     sudo systemctl status httpd

### Configure Firewall on web01 - 
>     sudo firewall-cmd --permanent --add-service=http
>     sudo firewall-cmd --permanent --add-service=https
>     sudo firewall-cmd --reload

## log01 Configuration - 
### Set hostname -
>     sudo su 
>     nmtui
>     Set system hostname  

### Change IP address - 
>     nmtui
>     Edit a Connection
>     ens18
>     IPv4 Configuration 
>     Change Addresses to 172.16.50.5/29
>     Change Gateway and DNS servers to 172.16.50.2

### Create new Sudo User - 
>     sudo su
>     useradd "Username" 
>     passwd "Username" 
>     usermod -aG wheel "username" 

### Configuring rsyslog services on log01
>     sudo firewall-cmd --permanent --add-port=514/udp # Allow UDP port 514
>     sudo firewall-cmd --permanent --add-port=514/tcp # Allow TCP port 514
>     sudo firewall-cmd --reload # Reload firewall to apply changes
>     sudo firewall-cmd --list-ports # Verify the ports are open

## Current Network Diagram After Lab01 Completion 
<img width="461" height="539" alt="image" src="https://github.com/user-attachments/assets/4a5041ec-9a6d-4b15-869e-397d5b4ff894" />
