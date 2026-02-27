# Lab01
## rw01 Configuring - 
### Change Password - 
>     passwd "New Password"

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

# Lab 02 
## Mgmt01 Configuration 
### Change Password - 
>     passwd "New Password"

### Add new Sudo User Account - 
>     sudo adduser "Username" 
>     sudo usermod -aG sudo "Username" 

### Set Hostname -
>     sudo hostnamectl set-hostname "Hostname" 

### Set Network Configurations - 
>     Sudo nano /etc/netplan/01-network-manager-all.yaml
 
>     network:
>       version: 2
>       renderer: NetworkManager
>       ethernets:
>         ens18:
>           dhcp4: no
>           addresses: [172.16.150.10/24]
>           routes:
>             - to: default
>               via: 172.16.150.2
>           nameservers:
>             addresses: [172.16.150.2]

ssh-keygen -t rsa -b 4096 -C "jump box key" -f ~/.ssh/jump_key

# Lab 06
## Jump Configuration 
### Add new Sudo User Account - 
>     sudo adduser "Username" 
>     sudo usermod -aG sudo "Username" 

### Set Hostname -
>     sudo hostnamectl set-hostname "Hostname" 

### Set Network Configurations - 
>     Sudo nano /etc/netplan/01-network-manager-all.yaml
 
>     network:
>       version: 2
>       ethernets:
>         ens18:
>           dhcp4: no
>           addresses: [172.16.50.4/29]
>           routes:
>             - to: default
>               via: 172.16.50.2
>           nameservers:
>             addresses: [172.16.50.2]

### Creation of Passwordless User
>     sudo adduser --disabled-password --gecos "" yourname-jump


Now set up the .ssh directory and authorized_keys for that user:

sudo mkdir -p /home/yourname-jump/.ssh
sudo touch /home/yourname-jump/.ssh/authorized_keys
sudo chmod 700 /home/yourname-jump/.ssh
sudo chmod 600 /home/yourname-jump/.ssh/authorized_keys
sudo chown -R yourname-jump:yourname-jump /home/yourname-jump/.ssh