| Task | Command(s) |             
|------|------------|
| **Setting the Hostname**            | `configure`<br>`set system host-name <hostname>`<br>`commit`<br>`save`<br>`exit`              |
| **Changing Password**               | `configure`<br>`set system login user <username> authentication plaintext-password <password>`<br>`commit`<br>`save`<br>`exit` |
| **Deleting DHCP Configuration**     | `delete interfaces ethernet <interface> address dhcp`<br>`commit`<br>`save`                            |
| **Setting Interface Descriptions and IPs** | `configure`<br>`set interfaces ethernet <interface> description <description>`<br>`set interfaces ethernet <interface> address <IP address>`<br>`commit`<br>`save` |
| **Setting Default Gateway and DNS** | `set protocols static route 0.0.0.0/0 next-hop <gateway IP>`<br>`set system name-server <DNS IP>`<br>`commit`<br>`save`   |
| **NAT Forwarding**                  | `configure`<br>`set nat source rule <rule number> description "NAT FROM <source> to <destination>"`<br>`set nat source rule <rule number> outbound-interface <interface>`<br>`set nat source rule <rule number> source address <source IP>`<br>`set nat source rule <rule number> translation address masquerade`<br>`commit`<br>`save` |
| **DNS Forwarding**                  | `set service dns forwarding listen-address <IP address>`<br>`set service dns forwarding allow-from <IP range>`<br>`set service dns forwarding system`<br>`commit`<br>`save`  |