### How to enable ssh
By the fault, as a security measure, Photon OS comes with ssh turned off. To turn it on:
* Execute at prompt: `vim /etc/ssh/sshd_config`
* Towards the end of the file, find PermitRootLogin no. Change it to yes, save and exit (:wq).
* Execute at prompt: `systemctl restart sshd`  

Now you could login remotely: ssh root@<your_IP_address> and also use scp (secure copy).   


[[Back to main page|Photon-RPM-OSTree:-a-simple-guide]] | [[Previous page|Photon-RPM-OSTree:-running-container- applications-bewteen-bootable-images]]
