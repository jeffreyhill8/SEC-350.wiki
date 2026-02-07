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
