# Removing Route to DMZ from RW01

Rw01 knows the internal routing for our DMZ and used this information to create a static route from SEC350-WAN to the DMZ. This can pose security concerns for our network. A better alternative is to mask the presence of the DMZ altogether with NAT destination rules.

```
ip route # shows the static route to be deleted

```