# Pre-Lab Architecture 

![image](https://github.com/user-attachments/assets/34bd770d-719a-4c1e-86ca-007b0c89af52)

In this lab, I am going to setup a modern logging system using the Wazuh opensource, ELK based SIEM. Unlike
a traditionally syslog client and server, Wazuh allows us to install agents on supported systems. Agents can refine that information sent to their SIEM for streamlined analysis.

# Installation

For this lab, the professor directed us to use wazuh version 7. Take a screenshot of the jump vm (wazuh-savannah). Then run these commands: 
```
sudo wget https://packages.wazuh.com/4.7/wazuh-install.sh && sudo bash ./wazuh-install.sh -a 
sudo bash ./wazuh-install.sh -i -o -a
```

The install will take a little bit. At the end of the install, you should see a message like this: 
* You can access the web interface https://<wazuh-dashboard-ip>
* User: admin
* Password: <a longish random password> Make note of this!

