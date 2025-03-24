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

Follow [these configurations](https://github.com/savannahc502/SavC-TechJournal-SEC350/blob/main/fw01-savannahconfigs.txt) from after lab four. Some other helpful configurations will be:

WAN to DMZ allowing SSH: 
```
set firewall name WAN-to-DMZ rule 20 action 'accept'
set firewall name WAN-to-DMZ rule 20 description 'allow SSH from WAN to DMZ'
set firewall name WAN-to-DMZ rule 20 destination port '22'
set firewall name WAN-to-DMZ rule 20 protocol 'tcp'
set firewall name WAN-to-DMZ rule 20 source address '10.0.17.0/24'
```

Allow NAT for the LAN:
```
set nat source rule 15 description 'NAT for LAN'
set nat source rule 15 outbound-interface 'eth0'
set nat source rule 15 source address '172.16.150.0/24'
set nat source rule 15 translation address 'masquerade'
```

Allow NAT HTTP to WEB01:
```
set nat destination rule 10 description 'http to web01'
set nat destination rule 10 destination port '80'
set nat destination rule 10 inbound-interface 'eth0'
set nat destination rule 10 protocol 'tcp'
set nat destination rule 10 translation address '172.16.50.3'
set nat destination rule 10 translation port '80'
```

Allow NAT SSH to Jump: 
```
set nat destination rule 20 description 'SSH->JUMP'
set nat destination rule 20 destination port '22'
set nat destination rule 20 inbound-interface 'eth0'
set nat destination rule 20 protocol 'tcp'
set nat destination rule 20 translation address '172.16.50.4'
set nat destination rule 20 translation port '22'
```