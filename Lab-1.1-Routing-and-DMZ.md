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
