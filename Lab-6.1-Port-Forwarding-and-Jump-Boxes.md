# Lab Introduction & Caveat
I began this assignment **_after working_** on the [assessment](https://github.com/savannahc502/SavC-TechJournal-SEC350/wiki/Post-Assessment-Notes). This means that some of the VMs I was supposed to use for the assessment were decommissioned. I did some workarounds to meet the specifications of the lab. 

# Traveler WAN Routing
![image](https://github.com/user-attachments/assets/576ab42b-67f6-41cb-8bf3-957f270ae71d)

Since traveler-savannah is a Windows machine, I cannot run the Linux command ip route. Instead, I ran route print in the command prompt to show the current routes. These were configured via the [firewall edge01-savannah nat translations](https://github.com/savannahc502/SavC-TechJournal-SEC350/blob/main/Assessment_Attempt2/edge01_configs.txt). I was told not to disturb my current environment since it’s post assessment.

# NAT Port Forwarding from Port 80 to NGINX
![image](https://github.com/user-attachments/assets/08a5985d-c01f-499c-a8b5-d485c2ef216a)

My [nat destination rule 10](https://github.com/savannahc502/SavC-TechJournal-SEC350/blob/main/Assessment_Attempt2/edge01_configs.txt) successfully allows for port forwarding from my traveler-savannah reaching the nginx-savannah VM via the firewall WAN address on eth0.

# Log01 Replacing Jump on the DMZ

![image](https://github.com/user-attachments/assets/882b1c9e-f45d-4b51-a127-4a8a49a5e077)

log01-savannah is on the DMZ network with the IP address 172.16.50.4/29 acting in place of the jump box. This works since log01-savannah is decommissioned, and jump is currently being used on the mgmt segment as the Wazuh manager. Log01-savannah is able to successfully curl its neighbor on the DMZ, nginx-savannah at 172.16.50.3. 

## log01 nmtui & wazuh netplan
I used nmtui to configure networking on log01-savannah

![image](https://github.com/user-attachments/assets/e0ed92c6-c79d-46f3-93b8-4978de5ad3ea)

For an example of a netplan file, see my [wazuh netplan file](https://github.com/savannahc502/SavC-TechJournal-SEC350/blob/main/wazuh_netplan.yaml) from the assessment. 

# Passwordless SSH from MGMT to NGINX 
![image](https://github.com/user-attachments/assets/82fcb9ab-cba9-4c79-97f9-d81c8c086061)

Since my jump box is being used as the wazuh manager on the mgmt segment, the passwordless ssh test didn’t make much sense. However, I still wanted to demonstrate my ability to create a passwordless ssh login. So, this screenshot shows a successful passwordless ssh login from the mgmt01-savannah box to ngnix-savannah. 

My [nat destination rule 20](https://github.com/savannahc502/SavC-TechJournal-SEC350/blob/main/Assessment_Attempt2/edge01_configs.txt) for ssh to jump and [WAN-to-DMZ rule 20 to allow 22/tcp](https://github.com/savannahc502/SavC-TechJournal-SEC350/blob/main/Assessment_Attempt2/edge01_configs.txt) from WAN to DMZ are in my firewall configs from the assessment. 

Prior documentation on setting up passwordless SSH authentication can be found [here](https://github.com/savannahc502/SavC-TechJournal-SEC350/wiki/Lab-7.1-Assessment-Prep#traveler).

## Passwordless User

To make a passwordless user on Linux: 
```
sudo useradd -m -d /home/savannah-jump -s /bin/bash savannah-jump
sudo mkdir /home/savannah-jump/.ssh
sudo chmod 700 /home/savannah-jump/.ssh
sudo chmod 600 /home/savannah-jump/.ssh/authorized_keys
sudo chown -R savannah-jump:savannah-jump /home/savannah-jump/.ssh
```

# Wazuh Agents: Nginx and Log01

![image](https://github.com/user-attachments/assets/6e98c0a7-cd31-45df-b2f5-c354b23943e0)
* I have already connected my Wazuh Manager to a Debian box on the DMZ: my nginx VM. 

![image](https://github.com/user-attachments/assets/5d791881-af8c-4d0d-ba6e-0117240500b4)
* If I were to setup Wazuh on a Windows machine (which my traveler is), then I would have to run the above command followed by Start-Service -Name "WazuhSvc." However, my current firewall rules would not allow for this. 

![image](https://github.com/user-attachments/assets/770e3bd3-0a11-4cf9-8763-6efeb3e469b9)
* I decided to also register my log01-savannah rpm VM since it is taking the place of my jump server, which the original lab wanted to be a Wazuh Agent. 

## Commands for Log01 Wazuh Agent install

Check if RPM or DEB: 
```
dpkg --version
rpm --version
```

Agent Install on RPM:
```
curl -o wazuh-agent-4.7.5-1.x86_64.rpm https://packages.wazuh.com/4.x/yum/wazuh-agent-4.7.5-1.x86.rpm && sudo WAZUH_Manager='172.16.200.10' WAZUH_AGENT_GROUP='linux' rpm -ihv wazuh-agent-4.7.5-1.x86_64.rpm

sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```