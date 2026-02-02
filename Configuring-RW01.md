# Configuring rw01 - 
## Change Password - 
>     passwd 
## Add new Sudo User Account - 
>     sudo adduser "Username" 
>     sudo usermod -aG sudo "Username" 
## Set Hostname -
>     sudo hostnamectl set-hostname "Hostname" 
## Set Network Configurations - 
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
