# Pre-Lab Architecture 

![image](https://github.com/user-attachments/assets/34bd770d-719a-4c1e-86ca-007b0c89af52)

In this lab, I am going to segment the network by adding a new firewall and a new network (MGMT). The log01 server will be retired and replaced with a new server on the MGMT network.

# Step 1: Configure WKS01

wks01-savannah will be a Windows 10 VM that represents a typical client in the internal LAN (SEC-350-LAN).  I set the LAN interface on fw01-savannah last week. Basic Setup: 
* Create a named user (savannah) and add them to the local administrators group.  
* Change the hostname to wks01-savannah.
* IP Address: 172.16.150.50
* Netmask: 255.255.255.0
* Gateway: 172.16.150.2
* DNS: 172.16.150.2

