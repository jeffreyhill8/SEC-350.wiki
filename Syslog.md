## Configuring rsyslog services on log01
### Allow TCP and UDP Ports for Syslog Traffic 
>     sudo firewall-cmd --permanent --add-port=514/udp # Allow UDP port 514
>     sudo firewall-cmd --permanent --add-port=514/tcp # Allow TCP port 514
>     sudo firewall-cmd --reload # Reload firewall to apply changes
>     sudo firewall-cmd --list-ports # Verify the ports are open

### Download rsyslog 
>     sudo dnf install rsyslog
>     sudo systemctl enable --now rsyslog
>     systemctl status rsyslog

### /etc/rsyslog.conf File Modifications 
Uncomment appropriate lines and restart syslog service 
<img width="549" height="155" alt="image" src="https://github.com/user-attachments/assets/e977e9db-2a9d-430a-9b4b-e08d23c9f26c" />
>     sudo systemctl restart syslog service 

## Configuring rsyslog services on web01 
### Download rsyslog 
>     sudo dnf install rsyslog
>     sudo systemctl enable --now rsyslog
>     systemctl status rsyslog

