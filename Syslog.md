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

## Drop in file configuration 
>     sudo dnf install wget 
>     cd /etc/rsyslog.d
>     sudo wget https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf
>     sudo systemctl restart rsyslog

## Configuring rsyslog services on web01 
### Download rsyslog 
>     sudo dnf install rsyslog
>     sudo systemctl enable --now rsyslog
>     systemctl status rsyslog

### Create file for connection with log01 
>     sudo vi /etc/rsyslog.d/sec350.conf 
<img width="904" height="46" alt="image" src="https://github.com/user-attachments/assets/b728b506-393a-4990-a79d-5e775a390bcc" />
>     sudo systemctl restart rsyslog

### Web01 Changes to Forward Auth Events 
>     sudo vi /etc/rsyslog.d/sec350.conf
<img width="1119" height="100" alt="image" src="https://github.com/user-attachments/assets/d563fc9a-d0c4-4a04-844e-ec29a99686c9" />


## Test rsyslog Messaging 
### Send a message from web01 -> log01 
>     sudo systemctl restart rsyslog
>     logger -t test "Test Message" 

### Look at test Message on log01 
>     sudo tail -f /var/log/messages 
