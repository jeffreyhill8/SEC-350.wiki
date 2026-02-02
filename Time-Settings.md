# XUbuntu 
In order to enhance your logs so that time stamp information is captured on Ubuntu all you have to do is nano into your syslog config file and put a comment in front of the line *$ActionFileDefaultTemplate RSYSLOG TraditionalFileFormat* as shown in the image below. 
>     sudo nano /etc/rsyslog.conf

<img width="1026" height="519" alt="image" src="https://github.com/user-attachments/assets/db8c790c-880b-457e-aff9-caf59644dc5c" />


# Rocky Linux 
In order to enhace your logs so that time stamp information is captured on Rocky Linux is very similar to that of ubuntu, all you have to do is use vi or any other file editor you like and enter you syslog config file and put a comment over the line that says 
*module(load="builtin:omfile" Template="RSYSLOG TraditionalFileFormat")* as shown in the image below 
>     sudo vi /etc/rsyslog.conf

<img width="725" height="496" alt="image" src="https://github.com/user-attachments/assets/589aaf00-e032-4c63-a748-c2b40014211f" />
