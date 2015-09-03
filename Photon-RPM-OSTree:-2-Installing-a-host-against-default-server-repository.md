RPM-OSTree Host default installation option will setup a profile similar to Photon Minimal, with the added benefit of being able to self-upgrade.

### 2.1 Who is this for?  
The RPM-OSTree 'default host' is the easiest way to deploy a Photon RPM-OSTree host and is targeted at the user who relies on VMware Photon OS team to keep his or her system up-to-date, configured to get its updates from the official Photon TP2 OSTree repository.   

This is also the fastest way to install (14 seconds on my Mac with SSD after all UI has been enetered), as we've included in the ISO an identical copy of the TP2 "starter" repository that is published online in bintray. So rather than pulling from the online repository, the installer pulls the repo from CD, which also reduces to zero the chances of failing due to a networking problem. After successful installation, any updates are going to be pulled from the online repository, when Photon OS team will make them available.

### 2.2 Installing the ISO, step by step
For the Photon RPM-OSTree host, there is a choice of downloading either the [[Photon 1.0 TP2 Full ISO File|https://dl.bintray.com/vmware/photon/iso/1.0TP2/x86_64/photon-1.0TP2.iso]] (917 MB) that would setup any of the installation profiles, or the much smaller [[Photon 1.0 TP2 OSTree Host ISO File|https://dl.bintray.com/vmware/photon/iso/1.0TP2/x86_64/photon-ostree-host-1.0TP2.iso]] (257 MB) that is designed specifically for the Photon host.  

There are some common steps to all Photon installation profiles, starting with setting up a VM in WMware Fusion, Workstation or ESXi box, selecting disk size, CPU, memory amount, loading the ISO, followed by disk auto-partitioning and accepting the license agreement. These steps are described at the page linked below, so I won't repeat them, just that instead of setting up a Photon Minimal profile, we will install a Photon OSTree host:   

[[Running Project Photon on Fusion|Running-Project-Photon-on-Fusion]].  

Select the **Photon OSTree Host** option, which is new for TP2.

![PhotonChooseHost](https://cloud.githubusercontent.com/assets/13158414/9564021/f72471f0-4e4c-11e5-9324-84b3841e7f64.png)  

Continue with setting up a host name like **photon-host-def** and a root password, re-confirm.   
Then, select "Default OSTree Server" and continue.  

![PhotonHostFinish](https://cloud.githubusercontent.com/assets/13158414/9563978/62cafe12-4e4b-11e5-98eb-58d939b3c3fc.png)  

When installation is over, the VM will reboot and will show in grub 1.0_tp2_minimal (ostree), which will reassure that it's booting from an OSTree image!  

![PhotonHostFirstRebootGrub](https://cloud.githubusercontent.com/assets/13158414/9563860/d1d1ee82-4e47-11e5-9585-b7257db7fa96.png)  

Boot, login and you are ready to use it!  The next chapters are about experimenting first hand and understanding in detail how everything works. If you want to do that later and just want just to update your host, skip to Chapter 5.

[[Back to main page|Photon-RPM-OSTree:-a-simple-guide]] | [[Previous page|Photon-RPM-OSTree:-1-Introduction#photon-with-rpm-ostree-installation-profiles]] | [[ Next page >|Photon-RPM-OStree:-3-Concepts-in-action]] 