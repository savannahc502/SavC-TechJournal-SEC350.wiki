# Time Settings for Ubuntu and Rocky Linux
In order to configure operating system logs on Ubuntu and Rocky (and the mnajority of Linux distributions), you will need to edit the `/etc/rsyslog.conf` file so that the timestamp format accurately captures time. You can even change timestamp formatting and appearance (though the following lab does not delve into that). 

Typically, by simply commenting out the traditional file format line in the rsyslog configuration file and restarting the service, you can get a more precise data and time attached to logs. 

Further Readings:
* [Digital Ocean article](https://www.digitalocean.com/community/tutorials/how-to-view-and-configure-linux-logs-on-ubuntu-debian-and-centos): gives a great overview of viewing and configuring logs on Ubuntu, Debian, and CentOS. 
* [Sematext article](https://sematext.com/blog/ubuntu-logs/): Ubuntu Logs 


# Lab Overview
Time standardization is important for syslog entries so that you have a cohesive timeline for events that affect multiple log sources. Currently, the enterprise does not have time set consistently. This lab aims to do that. 

# Time on rw01-savannah (Ubuntu Linux)

![{486D5E81-AEA4-467F-ACEC-0336F1F5503E}](https://github.com/user-attachments/assets/9fbf54f2-19a3-430c-8be3-d2fb1a5fbfe5)
* Before configuration, no indication of timezone or year

![image](https://github.com/user-attachments/assets/9a1c8d63-adff-4f90-b3de-047886a9e814)
* Comment out the line in `/etc/rsyslog.conf`
* Reload rsyslog `sudo systemctl restart rsyslog`

## Deliverable 1
![image](https://github.com/user-attachments/assets/684aeb7b-c8b2-422e-86b1-fbeb48e722f9)

# Time on web01-savannah (CentOS 7)
On web01, the syslogs will be saved to `/var/log/messages`

![image](https://github.com/user-attachments/assets/ad69d934-7204-45eb-81b4-7dbe280a7e2a)
* Comment out the line in `/etc/rsyslog.conf`
* Reload rsyslog `sudo systemctl restart rsyslog`


## Deliverable 2 
![image](https://github.com/user-attachments/assets/1f0d732c-1c27-45c1-8195-b9c88fc5b7bd)


## Time on log01-savannah (CentOS 7)
On log01, the syslogs will be saved to `/var/log/messages`

![image](https://github.com/user-attachments/assets/314450df-7872-4712-aa48-3cca5e54c4af)
* Comment out the line in `/etc/rsyslog.conf`
* Reload rsyslog `sudo systemctl restart rsyslog`

## Deliverable 3
![image](https://github.com/user-attachments/assets/52e1f695-b82f-483f-9e7b-8211a7a0ea92)
