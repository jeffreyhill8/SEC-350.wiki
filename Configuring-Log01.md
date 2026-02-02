## Set hostname -
>     sudo su 
>     nmtui
>     Set system hostname  

## Change IP address - 
>     nmtui
>     Edit a Connection
>     ens18
>     IPv4 Configuration 
>     Change Addresses to 172.16.50.5/29
>     Change Gateway and DNS servers to 172.16.50.2

## Create new Sudo User - 
>     sudo su
>     useradd "Username" 
>     passwd "Username" 
>     usermod -aG wheel "username" 

## Configuring rsyslog services on log01
>     sudo firewall-cmd --permanent --add-port=514/udp # Allow UDP port 514
>     sudo firewall-cmd --permanent --add-port=514/tcp # Allow TCP port 514
>     sudo firewall-cmd --reload # Reload firewall to apply changes
>     sudo firewall-cmd --list-ports # Verify the ports are open