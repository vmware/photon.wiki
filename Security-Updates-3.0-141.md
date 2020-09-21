# [Moderate] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2020-3.0-0141    
Type : Security   
Severity : ['Moderate', 'Low']    
Issued on : 2020-09-17   
Affected Versions : Photon OS 3.0    
   
## Details   
An update of {'openssl', 'commons-httpclient'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Moderate    
openssl - ['[CVE-2020-1968](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-1968)']   
commons-httpclient - ['[CVE-2014-3577](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2014-3577)', '[CVE-2015-5262](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2015-5262)']   
### Low   
commons-httpclient - ['[CVE-2012-5783](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2012-5783)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
commons-httpclient-3.1-1.ph3.noarch.rpm , sha256 : 545cd93f8a6ccc5dec32be4d6ef9d860ed0005c0e1e0ff9c79cb2055c9a0ccb1 , size : 431K , build_date : Wed, 16 Sep 2020 17:27:28 UTC    
openssl-1.0.2w-1.ph3.x86_64.rpm , sha256 : 4ddbb0e307bed8ec5532489506be7bf3542ed339e040b1688569c3e03a585868 , size : 2.1M , build_date : Wed, 16 Sep 2020 17:17:03 UTC    
openssl-c_rehash-1.0.2w-1.ph3.x86_64.rpm , sha256 : 24aab2426e19db104b56dd45db916a8ca8ff7ff1d970e625a9e6daee808eb89f , size : 13K , build_date : Wed, 16 Sep 2020 17:17:03 UTC    
openssl-devel-1.0.2w-1.ph3.x86_64.rpm , sha256 : e3dddf6318681607d52f6630b1f888f33895da7a2c50bcd2c1fc5834f43de4d6 , size : 3.2M , build_date : Wed, 16 Sep 2020 17:17:03 UTC    
openssl-perl-1.0.2w-1.ph3.x86_64.rpm , sha256 : 326d968e7964cb3873acd2a5a6d4c15b1a0d92c64d6fb820c64c57a1b73bafb3 , size : 15K , build_date : Wed, 16 Sep 2020 17:17:03 UTC    
