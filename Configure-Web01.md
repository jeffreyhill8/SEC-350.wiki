## Set hostname -
>     sudo su 
>     nmtui
>     Set system hostname  

## Change IP address - 
>     nmtui
>     Edit a Connection
>     ens18
>     IPv4 Configuration 
>     Change Addresses to 172.16.50.3/29
>     Change Gateway and DNS servers to 172.16.50.2

## Create new Sudo User - 
>     sudo su
>     useradd "Username" 
>     passwd "Username" 
>     usermod -aG wheel "username" 

## Configure httpd on web01 - 
>     sudo yum install httpd -y
>     sudo systemctl start httpd
>     sudo systemctl enable httpd
>     sudo systemctl status httpd

## Configure Firewall on web01 - 
>     sudo firewall-cmd --permanent --add-service=http
>     sudo firewall-cmd --permanent --add-service=https
>     sudo firewall-cmd --reload