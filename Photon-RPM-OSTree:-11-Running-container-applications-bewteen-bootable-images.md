In this chapter, we want to test a docker application and make sure that all the settings and downloads done in one bootable filetree are going to be seen between when booted in the other image.  
First, we verify that the docker daemon is inactive (not started). We enable to start at boot time and finally, we start the daemon, check again that is active.
```
root@photon-host-def [ /var/lib/rpm ]# systemctl status docker
* docker.service - Docker Daemon
   Loaded: loaded (/usr/lib/systemd/system/docker.service; disabled)
   Active: inactive (dead)

root@photon-host-cus1 [ /var/lib/rpm ]# systemctl enable docker
Created symlink from /etc/systemd/system/multi-user.target.wants/docker.service to /usr/lib/systemd/system/docker.service.

root@photon-host-cus1 [ /var/lib/rpm ]# systemctl start docker



```






[[Back to main page|Photon-RPM-OSTree:-a-simple-guide]] | [[Previous page|Photon RPM-OSTree:-10-Remotes]] | [[ Next page >|Photon-RPM-OSTree:-Appendix-A:-Common-admin-tasks]]