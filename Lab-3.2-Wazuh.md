# Pre-Lab Architecture 

![image](https://github.com/user-attachments/assets/34bd770d-719a-4c1e-86ca-007b0c89af52)

In this lab, I am going to setup a modern logging system using the Wazuh opensource, ELK based SIEM. Unlike
a traditionally syslog client and server, Wazuh allows us to install agents on supported systems. Agents can refine that information sent to their SIEM for streamlined analysis.

# Installation on wazuh-savannah

For this lab, the professor directed us to use wazuh version 7. Take a screenshot of the jump vm (wazuh-savannah). Then run these commands: 
```
sudo wget https://packages.wazuh.com/4.7/wazuh-install.sh && sudo bash ./wazuh-install.sh -a 
sudo bash ./wazuh-install.sh -i -o -a
```

The install will take a little bit. At the end of the install, you should see a message like this: 
* You can access the web interface https://<wazuh-dashboard-ip>
* User: admin
* Password: <a longish random password> Make note of this!

## Deliverable 1
Make sure that the wazuh server is accessible via web browser on mgmt01-savannah

![image](https://github.com/user-attachments/assets/68789e62-2353-447a-8967-af0ba6efcfa7)


# Wazuh/OSSEC Agent on web01-savannah
1. Find the groups screen in Wazuh, create a new group called linux
   - Management > Groups > Add new group
2. Find the agents screen in Wazuh
   - 
3. Deploy a new agent with the following configurations: 
   - Redhat/CentoS
     -  RPM amd64 Linux option
   - CentOS 6 or higher (Note, it will work on rocky 8)
   - x86_64
   - 172.16.200.10
   - Linux
4. This will give you the syntax for a command that you can run on Web01 to install
the agent
5. Run the command on your web01 server

```
curl -o wazuh-agent-4.7.5-1.x86_64.rpm https://packages.wazuh.com/4.x/yum/wazuh-agent-4.7.5-1.x86_64.rpm && sudo WAZUH_MANAGER='172.16.200.10' WAZUH_AGENT_GROUP='linux' rpm -ihv wazuh-agent-4.7.5-1.x86_64.rpm
```

6. Use the systemctl commands provided by Wazuh to Start the Wazuh agent on web01

```
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

## Deliverable 2
Wazuh screenshot that shows the registered agent on web01

![image](https://github.com/user-attachments/assets/b8ce1b0f-b171-43a1-815c-ca9bf0331ad0)


## Deliverable 3 
Attempt an ssh login using an invalid user on web01. Search web01's wazuh security events until you find the associated event.

![image](https://github.com/user-attachments/assets/6d6f9a62-ab3e-4658-bde9-4395bd22132a)

## Deliverable 4

Agent files location

![image](https://github.com/user-attachments/assets/37a4849e-ba8d-4a66-965f-453a22aef2af)

![image](https://github.com/user-attachments/assets/4f9be58c-375c-4593-a2f7-1734047e4e82)

