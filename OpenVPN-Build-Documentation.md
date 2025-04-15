# Introduction

The goal of this lab is to implement a VPN solution so that traveler can connect to jump securely. Once the VPN session is connected, then traveler needs to be able to start an RDP session into MGMT02. 

For this assignment, we decided to implement OpenVPN on Savannah's (my) virtual enterprise. The network diagram for her enterprise can be seen below: 

<p align="center">
  <img src="https://github.com/user-attachments/assets/446ffead-fef8-4d3b-992d-f78fe61f71bc" />
  <br>
  💡 The VM box log01 will be used and referred to as the jump box (see the DMZ zone).
</p>


> [!CAUTION] 
> **Prerequisite Requirement:** This build documentation covers the implementation of a VPN solution between traveler and jump. In the [previous lab, RDP was configured](https://github.com/savannahc502/SavC-TechJournal-SEC350/wiki/RDP-and-SSH-Tunneling) between jump and mgmt02. This is a prerequisite, as the goal is to go from traveler (vpn client) > jump (vpn server) > mgmt02 (RDP).


# OpenVPN Server Implementation (CentOS 7)

# OpenVPN Client Implementation (Windows) 

# Test Case and Commands

# Test Video Demo 