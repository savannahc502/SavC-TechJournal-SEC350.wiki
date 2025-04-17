# Lab Introduction 

In this lab, the goal is to install the wazuh agent on the LAN and MGMT based Windows system. 

<p align="center">
  <img src="https://github.com/user-attachments/assets/446ffead-fef8-4d3b-992d-f78fe61f71bc" />
  <br>
  💡 For this lab, jump (log01-savannah), traveler, and nginx can all be decommissioned (no DMZ zone!) 
</p>

# Install Active Directory (AD) on Windows Server

The goal here is to first install Active Directory Domain Services on mgmt02. Then I will want to join wks1 to the new domain (savannah.local). 

On mgmt02-savannah: 
```
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName “savannah.local”
$pw = Read-Host -Prompt 'Enter a Password for this user' -AsSecureString 
New-ADUser -Name savannah.ciak-adm -AccountPassword $pw -Passwordneverexpires $true -Enabled $true
Add-ADGroupMember -Identity "Domain Admins" -Members savannah.ciak-adm
Install-WindowsFeature DNS -IncludeManagementTools
Add-DnsServerPrimaryZone -NetworkId “172.16.150.0/24” -ReplicationScope “Domain”
Add-DnsServerPrimaryZone -NetworkId “172.16.200.0/28” -ReplicationScope “Domain”
```

[Source](https://learn.microsoft.com/en-gb/windows-server/identity/ad-ds/deploy/install-active-directory-domain-services--level-100-)