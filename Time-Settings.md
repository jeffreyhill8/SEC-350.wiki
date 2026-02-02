# XUbuntu 
In order to enhance your logs so that time stamp information is captured on Ubuntu all you have to do is nano into your syslog config file and put a comment in front of the line $ActionFileDefaultTemplate RSYSLOG TraditionalFileFormat as shown in the image below. 
>     sudo nano /etc/rsyslog.conf

<img width="1026" height="519" alt="image" src="https://github.com/user-attachments/assets/db8c790c-880b-457e-aff9-caf59644dc5c" />


# Rocky Linux 