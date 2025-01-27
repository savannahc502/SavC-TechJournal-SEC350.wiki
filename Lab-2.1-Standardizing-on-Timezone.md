# Lab Overview
Time standardization is important for syslog entries so that you have a cohesive timeline for events that affect multiple log sources. Currently, the enterprise does not have time set consistently. This lab aims to do that. 

# Time on rw01-savannah

![{486D5E81-AEA4-467F-ACEC-0336F1F5503E}](https://github.com/user-attachments/assets/9fbf54f2-19a3-430c-8be3-d2fb1a5fbfe5)
* Before configuration, no indication of timezone or year

![image](https://github.com/user-attachments/assets/a252281a-208a-4472-a393-da5bf8153ce9)
* Comment out the line in `/etc/rsyslog.conf`
* Reload rsyslog `sudo systemctl restart rsyslog`

## Deliverable 1
![image](https://github.com/user-attachments/assets/684aeb7b-c8b2-422e-86b1-fbeb48e722f9)

# Time on web01-savannah
