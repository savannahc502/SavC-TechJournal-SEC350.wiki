# Pre-Lab Architecture
![{B9EBFC1B-9F61-474E-B881-C08A54F9E583}](https://github.com/user-attachments/assets/5feb2584-4f35-4515-8d95-b16be01b8261)

# Configuring rw01 (XUbuntu)
rw01 is an “road warrior” linux laptop that sits outside of the organization's network. It will be used to test firewall defenses. 
* Ensure Network Adapter is on the SEC-350 WAN
* Change Default password
* Add a new sudo user savannah
* Set your hostname
* Set the static ip (assigned to students by WAN supervisor)

```
passwd 
sudo adduser savannah
sudo usermod -aG sudo savannah
sudo hostnamectl set-hostname rw01-savannah
```

Configure the IP addresses with `nmtui` interface or with commands
* Edit a Connection > Wired Connection > Manual IPv4 Configuration 
* Default Gateway and DNS: 10.0.17.2
* Address 10.0.17.113/24
* `sudo systemctl enable Network Manager`
* `sudo systemctl restart Network Manager`

![{9E1D99B5-8A09-482F-ADC4-E084CCF18FF5}](https://github.com/user-attachments/assets/666d75a8-d1c5-4877-8996-84bfab62050d)

# Configuring fw01 (vyOS)
vyOS is a fully functional but console based network appliance. In this enterprise, it will be used as a router and firewall. This lab sets up the router functionality. 

vyOS is similar to Cisco in configuration styles: configure, commit, save, and exit. You must save changes before reloading or they won't save. 

Add and set adapters in VSphere
* Network Adapter 1: SEC-350-01-WAN
* Network Adapter 2: SEC-350-01-DMZ-savannah.ciak
* New Network: SEC0350-01-LAN-savannah.ciak

**Setting the host name:**
```
configure
set system host-name fw01-savannah
commit 
save
exit
```

[Changing Password](https://support.vyos.io/support/solutions/articles/103000096301-set-change-the-password-of-a-user):
```
configure
set system login user username authentication plaintext-password password
commit
save 
exit 
```

**Interface Assignment**

If DHCP configuration exists when `show interfaces` is run, use the below commands to delete the DHCP configuration:
```
delete interfaces ethernet eth0 address dhcp
commit
save
```

**Set a Description and IP Address on Each Interface**
```
configure
set interfaces ethernet eth0 description SEC350-WAN
set interfaces ethernet eth1 description SAVANNAH-DMZ
set interfaces ethernet eth2 description SAVANNAH-LAN
set interfaces ethernet eth0 address 10.0.17.113/24
set interfaces ethernet eth1 address 172.16.50.2/29
set interfaces ethernet eth2 address 172.16.150.2/24
commit 
save
```

**Gateway and DNS**
The SEC350-WAN interface on fw01 needs to be informed on how to get out to the internet. Set both the default gateway and DNS server to the SEC350-Gateway Firewall at 10.0.17.2.
```
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2 
set system name-server 10.0.17.2
commit 
save
```

Reboot the system and test connectivity by pinging a website: 
![{77813F6C-CC99-490F-B138-1EA50CA4845D}](https://github.com/user-attachments/assets/240e7b76-3bc5-4aac-ac33-626f43de6203)

# Configure web01 (Rocky Web Server) 