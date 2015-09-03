### How to enable ssh
By default, as a security measure, Photon OS comes with ssh turned off for the root. To turn it on:
* `vim /etc/ssh/sshd_config`
* Towards the end of the file, find **PermitRootLogin no**. Change it to **PermitRootLogin yes**, save and exit (:wq).
* `systemctl restart sshd`  

Now you could login remotely: ssh root@<your_IP_address> and also use scp (secure copy).   

### How to change hostname
* `vim /etc/hostname`  and replace old name by new name, save and exit (:wq).
* `vim /etc/hosts` and replace old name by new name, save and exit (:wq).
* `reboot`

[[Back to main page|Photon-RPM-OSTree:-a-simple-guide]] | [[Previous page|Photon-RPM-OSTree:-11-Running-container-applications-bewteen-bootable-images]]
