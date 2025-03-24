# Assessment Overview and Resources
This assessment will involve rebuilding our environment from scratch, with some additional VMs to configure as well. It will be a three zone network. 

| Box Name | Notes | Configuration Notes | 
| -------- | ----- | ------------------- | 
| dhcp02-savannah | LAN based Ubuntu DHCP server. Serve a pool of dhcp addresses to the LAN from .100 to .150. Wazuh Agent. | [Wazuh Agent Install](https://github.com/savannahc502/SavC-TechJournal-SEC350/wiki/Lab-3.2-Wazuh#wazuhossec-agent-on-web01-savannah) |
| edge02-savannah | New Firewall, similar VyOS configurations to replace fw01. Three interfaces: WAN, DMZ, LAN. | [Configurations after Lab 4](https://github.com/savannahc502/SavC-TechJournal-SEC350/blob/main/fw01-savannahconfigs.txt) | 
| fw-mgmt-savannah | Firewall to connect the LAN to MGMT | [Configurations after Lab 4](https://github.com/savannahc502/SavC-TechJournal-SEC350/blob/main/fwmgmtconfigurations.txt) |
| jump-savannah | Still will host the Wazuh on the LAN management segmentation | 1) [Basic Configurations with Netplan](https://github.com/savannahc502/SavC-TechJournal-SEC350/wiki/Lab-3.1-Segmentation#step-7-configure-jump01-savannah-for-wazuh) 2) [Installing Wazuh](https://github.com/savannahc502/SavC-TechJournal-SEC350/wiki/Lab-3.2-Wazuh#installation-on-wazuh-savannah) | 
| mgmt01-savannah | On the LAN interface | [Basic Configurations](https://github.com/savannahc502/SavC-TechJournal-SEC350/wiki/Lab-2.2-Syslog-Organization-on-log01#set-up-mgmt01-savannah) Note that the static IP will need to be replaced by DHCP | 
| mgmt02-savannah | On the LAN Management segment | [Basic Configurations](https://github.com/savannahc502/SavC-TechJournal-SEC350/wiki/Lab-3.1-Segmentation#step-4-configure-mgmt02) | 
| nginx02-savannah | DMZ nginx web server running Ubuntu (replaces web01 and apache). Wazuh Agent. | [Wazuh Agent Install](https://github.com/savannahc502/SavC-TechJournal-SEC350/wiki/Lab-3.2-Wazuh#wazuhossec-agent-on-web01-savannah) |
| traveler02-savannah | WAN based road warrior running Windows 10, replacing the linux rw01. On the WAN. | Follow similar configurations to wks01-savannah | 
| wks01-savannah | On the LAN interface | [Basic Configurations](https://github.com/savannahc502/SavC-TechJournal-SEC350/wiki/Lab-3.1-Segmentation#step-1-configure-wks01) Note that the static IP will need to be replaced by DHCP | 

## Self-Created Network Diagram
No IP addresses are on this diagram since IP addressing requirements will be given day-of the exam. 

![image](https://github.com/user-attachments/assets/1a6dc652-62fc-468a-98fd-03b947d0a230)

[Default VM Passwords](https://docs.google.com/document/d/1h97gchVRnHQyo4mL3GtkHYTuKJqeFtwbqCwcLnZ1Reo/edit?tab=t.0#heading=h.m87nwp9nkyur)

Note: There may be a jump box on the DMZ, unsure if it will be on the exam. 

# Playbook

A rundown of some basic steps for the assessment. They may have to be changed and altered to the specifics of the assessment documentation. 

## Edge01 (Three Interface VyOS Firewall) 

NetAdapter1: SEC-350-02-WAN
NetAdapter2: SEC-350-02-DMZ
NetAdapter3: SEC-350-02-LAN

Set up the ssh, hostname, route: 
```
set system host-name 'edge01-savannah'
set system name-server '10.0.17.2'
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set service ssh listen-address '0.0.0.0'
set system login user vyos authentication plaintext-password <Password>
```

After configurations are complete, change the SSH to:
```
set service ssh listen-address '172.16.150.2'
```

I followed [these configurations](https://github.com/savannahc502/SavC-TechJournal-SEC350/blob/main/fw01-savannahconfigs.txt) from after lab four. Then, I altered them a bit to create [these configurations](https://github.com/savannahc502/SavC-TechJournal-SEC350/blob/main/firewallconfig_preassessment.txt) for the pre-assessment prep. 

## Traveler

* NetAdapter1: SEC-350-02 WAN
* IP: 10.0.17.18/24
* DNS/Gateway: 10.0.17.2
* Hostname: traveler01-savannah
* Add admin 'savannah' account 

Install OpenSSH if "ssh" folder does not exist:
```
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic
```
* https://github.com/savannahc502/SavC-TechJournal-SYS265/wiki/Deep-Dive-into-Ansible-%26-SSH%3A-Part-2-on-Windows#troubleshooting-openssh-installation

Passwordless Authentication to Jump: 
```
ssh-keygen
cat ~/.ssh/id_rsa.pub | ssh savannah@ipaddress "mkdir ~/.ssh; cat >> ~/.ssh/authorized_keys"
```

## DHCP 
* NetAdapter1: SEC-350-02-LAN
* IP: 172.16.150.40/24

```
# Add a User
adduser savannah
usermod -aG sudo savannah

# Change the Hostname
sudo nano /etc/cloud/cloud.cfg
sudo nano /etc/hostname

# Apply Netplan
sudo nano /etc/netplan/00-installer-config.yaml
sudo netplan apply
```
* [Example Netplan file](https://github.com/savannahc502/SavC-TechJournal-SEC350/blob/main/dhcp_preassessment.yaml)

### Installing DHCP 

[Source](https://documentation.ubuntu.com/server/how-to/networking/install-isc-dhcp-server/index.html) 

```
sudo apt update
sudo apt install isc-dhcp-server -y
sudo rm /etc/dhcp/dhcpd.conf
sudo nano /etc/dhcp/dhcpd.conf
sudo systemctl restart isc-dhcp-server.service
```
* [Example DHCP Config File](https://github.com/savannahc502/SavC-TechJournal-SEC350/blob/main/dhcp_preassessment.conf)

### Wazuh Install

Follow [wazuh install](https://github.com/savannahc502/SavC-TechJournal-SEC350/wiki/Lab-3.2-Wazuh#wazuhossec-agent-on-web01-savannah) example, since the DHCP server needs to be a Wazuh agent 

## NGINX 
NetAdapter1: SEC-350-02-DMZ
IP: 172.16.50.3/29

```
adduser savannah
usermod -aG sudo savannah
sudo nano /etc/cloud/cloud.cfg
sudo nano /etc/hostname
sudo nano /etc/netplan/00-installer-config.yaml
sudo netplan apply
```
* Use the Netplan example from DHCP but change the addresses
  - dhcp addresses: 172.16.50.3/29
  - nameservers addresses: 172.16.50.2
  - routes via: 172.16.50.2

### NGINX Install
```
# Temporary Rule
set firewall name DMZ-to-WAN rule 99 action accept

# Install NGINX
sudo apt update
sudo apt install nginx
sudo systemctl enable nginx
sudo systemctl status nginx

# Edit the HTML File and Make it Fun 
sudo rm /var/www/html/index.nginx-debian.html
sudo nano /var/www/html/index.html

# Remove temporary Rule
delete firewall name DMZ-to-WAN rule 99
```

### Wazuh Install

Follow [wazuh install](https://github.com/savannahc502/SavC-TechJournal-SEC350/wiki/Lab-3.2-Wazuh#wazuhossec-agent-on-web01-savannah) example, since the NGINX server needs to be a Wazuh agent 
