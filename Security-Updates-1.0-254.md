# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-1.0-0254    
Type : Security   
Severity : {'Important', 'Critical', 'Moderate'}    
Issued on : 2019-10-18   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'rsyslog', 'subversion', 'sudo'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
rsyslog - ['[CVE-2019-17040](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-17040)', '[CVE-2019-17042](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-17042)', '[CVE-2019-17041](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-17041)']    
### Important    
subversion - ['[CVE-2019-0203](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-0203)']    
sudo - ['[CVE-2019-14287](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-14287)']    
### Moderate    
subversion - ['[CVE-2018-11782](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-11782)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
subversion-1.9.4-7.ph1.x86_64.rpm , sha256 : a5b800e4dcf73c25ba6aa034f7e22de21f8186af786c98611a406d66fe12622a , size : 2.8M , build_date : Thu, 17 Oct 2019 18:23:16 UTC    
subversion-debuginfo-1.9.4-7.ph1.x86_64.rpm , sha256 : 1ab99361193291438824b4ee9685922518fb3fb3ea0cc8a2a6bf4d5919dd04df , size : 7.8M , build_date : Thu, 17 Oct 2019 18:23:16 UTC    
subversion-devel-1.9.4-7.ph1.x86_64.rpm , sha256 : 44f47c7c1f86ccf1fadc5c5c05cfd648fd19b1902bad9daf5a1fa400fe4d56ee , size : 352K , build_date : Thu, 17 Oct 2019 18:23:16 UTC    
sudo-1.8.20p2-2.ph1.x86_64.rpm , sha256 : b38401c0c72c9ce571b723b4087ab7630500ee7c7338be43bb2d73193667b895 , size : 1.5M , build_date : Thu, 17 Oct 2019 18:22:56 UTC    
sudo-debuginfo-1.8.20p2-2.ph1.x86_64.rpm , sha256 : f0492b322bac055572a25b983365d38d7252d2c9f281dd52fd7dc92cda5db5fe , size : 658K , build_date : Thu, 17 Oct 2019 18:22:56 UTC    

