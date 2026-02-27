## Wazuh Installation 
- Run the following command to install wazuh on your machine 
>     curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i
- Once the command is run you should be able to see the domain name for how to access the wazuh server on other machines as well as the username and password created. 

## Agent Installation 
- Click on Wazuh in the top left corner 
- Select Agents 
- Select Deploy New Agent 
>     Redhat/CentoS
>     CentOS 6 or higher
>     x86_64
>     172.16.200.10
>     Linux
- Install chkconfig on web01 
>     sudo yum install chkconfig
- Run the given command from Wazuh on web01 
>     sudo WAZUH_MANAGER='172.16.200.10' WAZUH_AGENT_GROUP='linux' yum install https://packages.wazuh.com/4.x/yum/wazuh-agent-4.3.11-1.x86_64.rpm
- Start Wazuh Agent on web01 
>     sudo systemctl daemon-reload
>     sudo systemctl enable wazuh-agent
>     sudo systemctl start wazuh-agent 

## Agent File Location and Directory Structure
- All Wazuh agent files are located in `/var/ossec/` on Linux systems
- Navigate to the directory and explore the structure
>     cd /var/ossec/
>     ls -la

## Make Jump A Wazuh Agent
### mgmt01
>     wget https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.3.0-1_amd64.deb
>     scp wazuh-agent_4.3.0-1_amd64.deb jeffrey@172.16.50.4:/home/jeffrey/
>     ssh jeffrey@172.16.50.4

### jump
>     sudo WAZUH_MANAGER='<wazuh_IP>' dpkg -i wazuh-agent_4.3.0-1_amd64.deb
>     sudo systemctl enable wazuh-agent
>     sudo systemctl start wazuh-agent