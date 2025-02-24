# Pre-Lab Goals & Architecture

![image](https://github.com/user-attachments/assets/b1f82ec4-bb4f-4fbe-a11f-d11024fe2ba7)

The goal of this lab is to shutdown traffic between the LAN, DMZ,WAN and MGMT Networks and create custom rules for the fw01-savannah firewall and the fw-mgmt-savannah firewall. Some configurations were given by the instructor, but the majority required trial and error. 

# Prerequisites
Make sure that the following can be done to ensure proper connectivity (should have been completed in prior labs): 
* rw01 can ping web01 via its static route > ping 172.16.50.3
* rw01 can browse to web01 > go to web's IP address in browser (172.16.50.3)
* wks01 can browse web01 > go to web's IP address in browser (172.16.50.3)
* wks01 can browse wazuh > go to jump's IP address in browser (172.16.200.10)
  - Remeber to use https since the protocol is 443! 
* web01 can ping wazuh > ping 172.16.200.10

# Configuring fw01-savannah 

First, the firewall zones will be linked to interfaces. After, I will create firewalls for WAN to DMZ and DMZ to WAN, then lock them down with a default drop directive, and then log violations of the firewall rules. I will also assign firewalls to the respective direction of communication between zones.


```
# Create and link firewall zones to interfaces (eth0, eth1, eth2)

configure
set zone-policy zone WAN interface eth0
set zone-policy zone DMZ interface eth1
set zone-policy zone LAN interface eth2

# Create default drop and log rules across fw01

set firewall name WAN-to-DMZ default-action drop
set firewall name DMZ-to-WAN default-action drop
set firewall name WAN-to-DMZ enable-default-log
set firewall name DMZ-to-WAN enable-default-log

# Assigning Firewalls to Zones
set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN
set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ
commit 
save
```

## Deliverable 1

![image](https://github.com/user-attachments/assets/13d26be8-dc58-477f-bcfc-ef37625bfb51)
* At this point, connect to web01 via rw01, it should fail. 
* ping web01 at 172.16.50.3 from rw01-savannah

```
tail -f /var/log/messages | grep WAN
```
* Now, lets see if the monitoring on fw01-savannah works. Run the above command on fw01-savannah
* While that command is active, try the connection test between web01 and rw01 
* The fail connections should be observed as below

![image](https://github.com/user-attachments/assets/45011590-00a1-4a97-a473-7b74b0a5c5bb)

# Allow HTTP Inbound 

Now, I want to Allow http traffic from the WAN to the DMZ based web01 (172.16.50.3).

```
set firewall name WAN-to-DMZ rule 10
set firewall name WAN-to-DMZ rule 10 action accept
set firewall name WAN-to-DMZ rule 10 description "Allow HTTP from WAN to DMZ"
set firewall name WAN-to-DMZ rule 10 destination address 172.16.50.3
set firewall name WAN-to-DMZ rule 10 destination port 80
set firewall name WAN-to-DMZ rule 10 protocol tcp

commit
save
```

![image](https://github.com/user-attachments/assets/6937d31f-9c50-429e-b012-d608f70bee5b)


Connecting to web01-savannah on rw01-savannah will still fail via http, as shown below: 
![image](https://github.com/user-attachments/assets/76d051c2-0206-498f-a6a5-6edf68f08ea5)
* This is because the communication was stopped on the way back out, not on the way in.  We need to explicitly tell the DMZ-TO-WAN firewall to allow established connections initiated from the WAN back out again. 

# Allowing http established connections back out

```
set firewall name DMZ-to-WAN rule 1 description "allow established connections back out"
set firewall name DMZ-to-WAN rule 1 action accept
set firewall name DMZ-to-WAN rule 1 state established enable

commit
save
```

![image](https://github.com/user-attachments/assets/14368121-feae-49f4-9560-5da7dc14996d)

## Deliverable 2 

![image](https://github.com/user-attachments/assets/129ecec9-702b-417f-9116-0ded41c6af94)

Shows a failed wget or followed by a successful connection to the web server

# DMZ and LAN Traffic Firewalls
I need to create default firewalls for LAN and DMZ and link them to zone policies

```
set firewall name LAN-to-DMZ default-action drop
set firewall name LAN-to-DMZ enable-default-log
set firewall name DMZ-to-LAN default-action drop
set firewall name DMZ-to-LAN enable-default-log
set zone-policy zone DMZ from LAN firewall name LAN-to-DMZ
set zone-policy zone LAN from DMZ firewall name DMZ-to-LAN

commit
save
```

![image](https://github.com/user-attachments/assets/66c2117a-75ef-4aac-a887-92eacd1674ae)

![image](https://github.com/user-attachments/assets/16d0bb94-a861-4f3c-a4e6-74d972e4f616)


# Wazuh Ports 1515/TCP and 1516/TCP

Currently the firewall rules drop all traffic except port 80 to web01 from the WAN. Currently, the wazuh traffic doesn’t work between DMZ and LAN. The Wazuh server expects clients to connect to it via tcp/1514 and tcp/1515. 

## Deliverable 3

Pinged 172.16.200.10 (wazuh) from rw01-savannah, which failed and was captured on fw01-savannah. 

![image](https://github.com/user-attachments/assets/28d43d2f-ff29-41d4-bdf6-c8fd6f3ae25a)

* Debugging technique, purposefully creating failed messages and watching them get logged. 

***
I need to now create firewall rule allows 1514,1515 TCP through the DMZ-to-LAN firewall. Additonally, rules need to be established to allow connections back through. 

```
set firewall name DMZ-to-LAN rule 10 description "agent to wazuh"
set firewall name DMZ-to-LAN rule 10 action accept
set firewall name DMZ-to-LAN rule 10 destination address 172.16.200.10
set firewall name DMZ-to-LAN rule 10 destination port 1514,1515
set firewall name DMZ-to-LAN rule 10 protocol tcp

set firewall name DMZ-to-LAN rule 1 description "allow connections back out"
set firewall name DMZ-to-LAN rule 1 action accept
set firewall name DMZ-to-LAN rule 1 state established enable

set firewall name LAN-to-DMZ rule 1 description "allow connections back out"
set firewall name LAN-to-DMZ rule 1 action accept
set firewall name LAN-to-DMZ rule 1 state established enable

```
* This took some troubleshooting, consulted Natalie Eckles for help 

## Deliverable 4 

![image](https://github.com/user-attachments/assets/ea7cb71e-8c03-4224-906f-1a7dc62a2558)

A screenshot of the new LAN-to-DMZ rule 1 that allows established connections back through the LAN-to-DMZ firewall.

# Configure LAN-TO-WAN Firewall

Create a default LAN to WAN firewall and associate it with the appropriate zone policy.  This firewall will have only one rule allowing LAN clients to initiate WAN connections.

```
set firewall name LAN-to-WAN default-action drop
set firewall name LAN-to-WAN enable-default-log
set zone-policy zone WAN from LAN firewall name LAN-to-WAN
set firewall name LAN-to-WAN rule 1 action accept
```


# Configure WAN-TO-LAN Firewall

Create the WAN-TO-LAN firewall, link it to the appropriate zones and allow established connections back from WAN to LAN

```
set firewall name WAN-to-LAN default-action drop
set firewall name WAN-to-LAN enable-default-log
set zone-policy zone LAN from WAN firewall name WAN-to-LAN
set firewall name WAN-to-LAN rule 1 description "allow connections back out"
set firewall name WAN-to-LAN rule 1 action accept
set firewall name WAN-to-LAN rule 1 state related enable
set firewall name WAN-to-LAN rule 1 state established enable
```

## Deliverable 5
Submit a screenshot showing a LAN-TO-WAN browsing session between wks01 and champlain.edu

![image](https://github.com/user-attachments/assets/532a3359-1860-48a0-959f-53752f470790)

# Configure LAN to DMZ Firewall
As communication between LAN and DMZ is currently broken, I need to: 
* Create a firewall
* Assign to the appropriate zone policy
* Adjust it to only allow the traffic we want to go through.  
* Goal: Want wks01 to be able to browse to web01 and want mgmt01 to ssh into anything on the DMZ.

With that in mind, I need to create firewall rules on LAN-TO-DMZ that allows:
* 80/tcp from LAN to web01.
* 22/tcp from mgmt01 to the DMZ

```
set firewall name LAN-to-DMZ rule 10 description "allow 80/tcp from LAN to web01"
set firewall name LAN-to-DMZ rule 10 action accept
set firewall name LAN-to-DMZ rule 10 destination address 172.16.50.3
set firewall name LAN-to-DMZ rule 10 destination port 80
set firewall name LAN-to-DMZ rule 10 protocol tcp

set firewall name LAN-to-DMZ rule 20 description "allow 22/tcp from mgmt01 to DMZ"
set firewall name LAN-to-DMZ rule 20 action accept
set firewall name LAN-to-DMZ rule 20 source address 172.16.150.10
set firewall name LAN-to-DMZ rule 20 destination address 172.16.50.0/29
set firewall name LAN-to-DMZ rule 20 destination port 22
set firewall name LAN-to-DMZ rule 20 protocol tcp
```

## Deliverable 6

Screenshot showing web session between wks01 and web01.

![image](https://github.com/user-attachments/assets/d66a5ffc-7ca6-4751-8429-3c5351142dc0)

## Deliverable 7

ssh into web01 from using the username testwazuhafterfirewall.  Attempt this until the session is closed by web01. Provide a screenshot similar to the one below that shows a related security event in wazuh, after fw1 was configured.

![image](https://github.com/user-attachments/assets/d8443325-3927-46fc-9633-fcc208855832)


# Configuring fw-mgmt-savannah

Now we have to redo similar steps but on the fw-mgmt-savannah firewall:
* Create LAN and MGMT zones on fw-mgmt
  * Create both zones and assign the correct interfaces and firewalls.
* Create a LAN-to-MGMT firewall that:
  * Allows 1514,1515/tcp from LAN to wazuh
  * Allows 443/tcp from mgmt01 on LAN to wazuh
  * Allows 22/tcp from mgmt01 on LAN to wazuh
  * Allows established traffic back through the related firewall
* Create a MGMT-TO-LAN firewall that:
  * Allows MGMT to initiate any connection to the LAN
  * Allows MGMT to initiate any connection to the DMZ
  * Allows established traffic back again

Zones:
```
set zone-policy zone LAN interface eth0
set zone-policy zone MGMT interface eth1
set firewall name LAN-to-MGMT default-action drop
set firewall name MGMT-to-LAN default-action drop
set firewall name LAN-to-MGMT enable-default-log
set firewall name MGMT-to-LAN enable-default-log
set zone-policy zone LAN from MGMT firewall name MGMT-to-LAN
set zone-policy zone MGMT from LAN firewall name LAN-to-MGMT
```

LAN to MGMT
```
set firewall name LAN-to-MGMT rule 10 description "agent to wazuh server"
set firewall name LAN-to-MGMT rule 10 action accept
set firewall name LAN-to-MGMT rule 10 destination address 172.16.200.10
set firewall name LAN-to-MGMT rule 10 destination port 1514,1515
set firewall name LAN-to-MGMT rule 10 protocol TCP

set firewall name LAN-to-MGMT rule 20 description "MGMT to WAZUH ports 443 and 22"
set firewall name LAN-to-MGMT rule 20 action accept
set firewall name LAN-to-MGMT rule 20 destination address 172.16.200.10
set firewall name LAN-to-MGMT rule 20 destination port 443,22
set firewall name LAN-to-MGMT rule 20 protocol TCP

set firewall name LAN-to-MGMT rule 1 description "allow connections back out"
set firewall name LAN-to-MGMT rule 1 action accept
set firewall name LAN-to-MGMT rule 1 state established enable
```

MGMT to LAN
```
set firewall name MGMT-to-LAN rule 10 description "MGMT to LAN"
set firewall name MGMT-to-LAN rule 10 action accept
set firewall name MGMT-to-LAN rule 10 destination address 172.16.150.0/24

set firewall name MGMT-to-LAN rule 20 description "MGMT to DMZ"
set firewall name MGMT-to-LAN rule 20 action accept
set firewall name MGMT-to-LAN rule 20 destination address 172.16.50.0/29

set firewall name MGMT-to-LAN rule 1 description "allow connections back out"
set firewall name MGMT-to-LAN rule 1 action accept
set firewall name MGMT-to-LAN rule 1 state established enable
```

## Deliverable 8
Show correct connections from mgmt02-savannah

![image](https://github.com/user-attachments/assets/a783a58e-e282-43f5-b7db-40c8fa0fc435)


## Deliverable 9
`show zone` on fw-mgmt-savannah

![image](https://github.com/user-attachments/assets/4b17ac8d-fe42-416b-89d1-0aace22af1bc)

## Deliverable 10
`show firewall name LAN-TO-MGMT` on fw-mgmt-savannah

![image](https://github.com/user-attachments/assets/6f8e13cc-a6aa-42cc-b8aa-9850175c604b)


## Deliverable 11
`show firewall name MGMT-TO-LAN` on fw-mgmt-savannah

![image](https://github.com/user-attachments/assets/19b5841d-6499-42bc-a33e-8ddf282b8839)


## Deliverable 12
From mgmt01, Run an ssh test on web01 with a tag that indicates that this is a test of fw-mgmt. Take a screenshot of the resulting log within wazuh.

![image](https://github.com/user-attachments/assets/82292e8a-c93d-43b5-bdfa-74199c53fe58)



