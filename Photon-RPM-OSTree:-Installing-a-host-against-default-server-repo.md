RPM-OSTree Host default installation option will setup a profile similar to Photon Minimal, with the added benefit of being able to self-upgrade.  
This is the easiest way to deploy a Photon RPM-OSTree host and is targeted at the user who relies on VMware Photon OS team to keep his or her system up-to-date, configured to get its updates from the official Photon TP2 OSTree repository.   
This is also the fastest way, as we've included in the ISO an identical copy of the TP2 "starter" repository that is published online in bintray. The installer pulls the repo from CD, that also reduces to zero the chances to fail due to a networking problem. After successful installation, any update is going to be pulled from the online repository (when Photon OS team makes them available).

Assuming you've already downloaded the [[Photon ISO File|https://bintray.com/artifact/download/vmware/photon/iso/1.0TP2/x86_64/photon-1.0TP2.iso]], created a new VM in Fusion, Workstation or ESXi box, and went through the steps common to all installation profiles (license agreement, disk partitioning), select the "Photon OSTree Host" option.
Now continue with setting up a host name (like **photon-host-def**) and a root password, re-confirm.   
![PhotonHostNameDefault](https://cloud.githubusercontent.com/assets/13158414/9564027/3947aa20-4e4d-11e5-809e-18cbd87aab63.png)  
Then, select "Default OSTree Server" and continue.   
![PhotonSetHostName](https://cloud.githubusercontent.com/assets/13158414/9563929/bddc9498-4e49-11e5-9bb7-fb440ec9efa0.png)  

![PhotonHostFinish](https://cloud.githubusercontent.com/assets/13158414/9563978/62cafe12-4e4b-11e5-98eb-58d939b3c3fc.png)  
When installation is over, the VM will reboot and will show in grub one option: photon_tp2_minimal. 
![PhotonHostFirstRebootGrub](https://cloud.githubusercontent.com/assets/13158414/9563860/d1d1ee82-4e47-11e5-9585-b7257db7fa96.png)  
Boot, login and you are ready to use it!  

[[Back to main page|Photon-RPM-OSTree:-a-simple-guide]]