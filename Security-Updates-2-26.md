# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2018-2.0-0026    
Type : Security   
Severity : {'Important', 'Critical'}    
Issued on : 2018-03-19   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'systemd', 'go'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
go - ['[CVE-2018-6574](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-6574)']    
### Important    
systemd - ['[CVE-2017-18078](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-18078)']    
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['systemd'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
systemd-233-12.ph2.x86_64.rpm , sha256 : abc0a56394109f0079afc189779f28df0859957b958a2da2aa25bb02563c0988 , size : 6.0M , date : 2018-03-19    
systemd-lang-233-12.ph2.x86_64.rpm , sha256 : de3a8909621893c0dbd1657fc3c0d22eec7ba7ceee54685fc9a17ac5cf8db877 , size : 78K , date : 2018-03-19    
systemd-devel-233-12.ph2.x86_64.rpm , sha256 : 1066358e117662800f2af9c2153711eb09abb2889807a09682ebc9cbcb549bcb , size : 251K , date : 2018-03-19    
systemd-debuginfo-233-12.ph2.x86_64.rpm , sha256 : 40b3158af6f78e7e3c5687fe5a97f4fe059cb372af6a588cf7d6624220c7d3ec , size : 23M , date : 2018-03-19    
go-debuginfo-1.9.4-1.ph2.x86_64.rpm , sha256 : e3cf10eed5415539b5aca1747d0dfc455423d8eebad5830d2e17b9d020da9cf1 , size : 11M , date : 2018-03-19    
go-1.9.4-1.ph2.x86_64.rpm , sha256 : 72acb1cccb006d616911e597aefa807d60e30e45f4c314050e924550f004bce6 , size : 66M , date : 2018-03-19    

