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
