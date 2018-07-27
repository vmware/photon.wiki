# [Low] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2018-2.0-0076    
Type : Security   
Severity : {'Low'}    
Issued on : 2018-07-27   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'vim', 'blktrace', 'systemd'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Low   
vim - ['[CVE-2017-1000382](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-1000382)']   
blktrace - ['[CVE-2018-10689](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-10689)']   
systemd - ['[CVE-2018-1049](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1049)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['systemd'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
vim-extra-8.0.0533-5.ph2.x86_64.rpm , sha256 : 5ea28debb09ea323f80b9dc5dbbf1b4ad6c7558a180f270bd7e1ee12e82d4d92 , size : 9.0M , date : 2018-07-27    
vim-8.0.0533-5.ph2.x86_64.rpm , sha256 : e24a6a916920fbc44aeef8be1d1c700de2e206a14dfe9d6e3ee6788517eca9a5 , size : 1.2M , date : 2018-07-27    
blktrace-debuginfo-1.1.0-3.ph2.x86_64.rpm , sha256 : d69abe668075e8f2b02f0f6495e0e3a823945cc09a2abfc23264ae566f8522ea , size : 462K , date : 2018-07-27    
blktrace-1.1.0-3.ph2.x86_64.rpm , sha256 : 464e2808ccd30bc9056ff3f1f0855a245057ce9445a9e0bb7b6baa4428b2d6b8 , size : 188K , date : 2018-07-27    
systemd-lang-233-15.ph2.x86_64.rpm , sha256 : a5f80b4b806e80312182d987d21fa05d684ae4a8f7ba700be02e5400a1a0c7d4 , size : 78K , date : 2018-07-27    
systemd-233-15.ph2.x86_64.rpm , sha256 : d11a1721929ac13227c14bfed2bcd1b9c9d6217cf2fd63f12b532774e25859ee , size : 6.0M , date : 2018-07-27    
systemd-debuginfo-233-15.ph2.x86_64.rpm , sha256 : e3afcd0f4bf8af2dcd8bbddcb9aafc3dcce0246ad5d7b2506dc85eeda0cf1142 , size : 23M , date : 2018-07-27    
systemd-devel-233-15.ph2.x86_64.rpm , sha256 : 056d42900e9af5d1d4b5bcaea033881fa5c47d2e8b1d94e51c24e557f5ae5533 , size : 251K , date : 2018-07-27    

