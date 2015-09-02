RPM-OSTree Host default installation option will setup a profile similar to Photon Minimal, with the added benefit of being able to self-upgrade.  
This is the easiest way to deploy a Photon RPM-OSTree host and is targeted at the user who relies on VMware Photon OS team to keep his or her system up-to-date, configured to get its updates from the official Photon TP2 OSTree repository.   

This is also the fastest way, as we've included in the ISO an identical copy of the TP2 "starter" repository that is published online in bintray. So rather than pulling from the online repository, the installer pulls the repo from CD, that also reduces to zero the chances of failing due to a networking problem. After successful installation, any updates are going to be pulled from the online repository, when Photon OS team will make them available.

I will not repeat here all the steps to set up a VM and start the ISO installation, you can follow them [here](https://github.com/vmware/photon/wiki/Running-Project-Photon-on-Fusion).
Assuming you've already downloaded the [[Photon 1.0 TP2 Full ISO File (917 MB)|https://dl.bintray.com/vmware/photon/iso/1.0TP2/x86_64/photon-1.0TP2.iso]] or the much smaller [[Photon 1.0 TP2 OSTree Host ISO File (257 MB)|https://dl.bintray.com/vmware/photon/iso/1.0TP2/x86_64/%photon-ostree-host-1.0TP2.iso]], created a new VM in Fusion, Workstation or ESXi box, and went through the steps common to all installation profiles (license agreement, disk partitioning), select the **Photon OSTree Host** option, which is new for TP2.
![PhotonChooseHost](https://cloud.githubusercontent.com/assets/13158414/9564021/f72471f0-4e4c-11e5-9324-84b3841e7f64.png)
Now continue with setting up a host name (like **photon-host-def**) and a root password, re-confirm.   
![PhotonSetHostName](https://cloud.githubusercontent.com/assets/13158414/9564027/3947aa20-4e4d-11e5-809e-18cbd87aab63.png)   
![PhotonRootPassword](https://cloud.githubusercontent.com/assets/13158414/9564530/16e1ea60-4e5f-11e5-90d4-e92497ce7eed.png)  
Then, select "Default OSTree Server" and continue.   
 

![PhotonHostFinish](https://cloud.githubusercontent.com/assets/13158414/9563978/62cafe12-4e4b-11e5-98eb-58d939b3c3fc.png)  
When installation is over, the VM will reboot and will show in grub 1.0_tp2_minimal (ostree), which will reassure that it's booting from an OSTree image!. 
![PhotonHostFirstRebootGrub](https://cloud.githubusercontent.com/assets/13158414/9563860/d1d1ee82-4e47-11e5-9585-b7257db7fa96.png)  
Boot, login and you are ready to use it!  

[[Back to main page|Photon-RPM-OSTree:-a-simple-guide]] | [[Previous page|Photon RPM-OSTree: Introduction#photon-with-rpm-ostree-installation-profiles]] | [[ Next page >|Photon-RPM-OStree:-Concepts-in-action]] 