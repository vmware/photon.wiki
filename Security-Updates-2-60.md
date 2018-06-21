# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2018-2.0-0060    
Type : Security   
Severity : {'Moderate', 'Critical', 'Low'}    
Issued on : 2018-06-21   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'libtiff', 'glibc', 'libsoup'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
libsoup - ['[CVE-2017-2885](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-2885)']    
### Moderate    
libtiff - ['[CVE-2018-10963](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-10963)']   
### Low   
glibc - ['[CVE-2017-15671](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-15671)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['glibc'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
libtiff-devel-4.0.9-6.ph2.x86_64.rpm , sha256 : 9964cb6db76ef320f48af82c882c313758ac98ae80731b30202a0fbd54c85a14 , size : 549K , date : 2018-06-20    
libtiff-4.0.9-6.ph2.x86_64.rpm , sha256 : c0f969409072bff742e28967fa659a5321b8a77dcc0c586c249d4d6df8373e31 , size : 454K , date : 2018-06-20    
libtiff-debuginfo-4.0.9-6.ph2.x86_64.rpm , sha256 : 211d028547fcad1063398dbe86cd6d54b71fde96f61104c8ee6f74defe172022 , size : 1.2M , date : 2018-06-20    
glibc-i18n-2.26-11.ph2.x86_64.rpm , sha256 : ce52ea461bef8b74a9090cf7461adc6576a697ef3ecf51b9d3ad6adeea67a798 , size : 3.4M , date : 2018-06-20    
glibc-lang-2.26-11.ph2.x86_64.rpm , sha256 : 485ff2de2d16e30876a7f300eec87962c68d77212748603313b0c048d79555ec , size : 1.4M , date : 2018-06-20    
glibc-devel-2.26-11.ph2.x86_64.rpm , sha256 : 998f898e6f4c36e56bf5df44d4a91005a50c8e9114d98d82bf40a21351040b1e , size : 3.0M , date : 2018-06-20    
glibc-2.26-11.ph2.x86_64.rpm , sha256 : 7d100ec09aaa2791463e5f51f5b26ea50645d125ba527f9d9fd9eb819255ddf4 , size : 3.4M , date : 2018-06-20    
glibc-tools-2.26-11.ph2.x86_64.rpm , sha256 : a485b7aea143a47ed711904dc58275c19f472edea4cacc89a0dcd4af1091e3f3 , size : 392K , date : 2018-06-20    
glibc-nscd-2.26-11.ph2.x86_64.rpm , sha256 : d8cd67faa4c73650e77236f4b1fbf3f010c5184e6b460597475e1c0ec436fb64 , size : 79K , date : 2018-06-20    
glibc-iconv-2.26-11.ph2.x86_64.rpm , sha256 : f951d6236cf72d1a96d09c66e4c273dfc6c585e35b340c2b0c0c407e8a30860a , size : 2.6M , date : 2018-06-20    
glibc-debuginfo-2.26-11.ph2.x86_64.rpm , sha256 : 3073382a0ad6b800e01fc6fc5bd3b23867dda0008a2ad9f8b765480b11b28427 , size : 17M , date : 2018-06-20    
libsoup-devel-2.57.1-3.ph2.x86_64.rpm , sha256 : 4bd779a8293906bf13cdb7f758593b065380f1b2c2d28e470d07111fb1509f82 , size : 432K , date : 2018-06-20    
libsoup-lang-2.57.1-3.ph2.x86_64.rpm , sha256 : 08b4807cfbb68a4e8a52b1828c5b531d61dccf87d72bc3177f2b40e35ef1b1cc , size : 64K , date : 2018-06-20    
libsoup-debuginfo-2.57.1-3.ph2.x86_64.rpm , sha256 : 7e51070309f1f3294d3ab7a3d57b385a183d784d74b041982f3ebf2a7e8a3e3a , size : 1.1M , date : 2018-06-20    
libsoup-2.57.1-3.ph2.x86_64.rpm , sha256 : 1bdacd7a98b9b8727cfec7fd3ed55418dc0d7cb079b1bd7c40d8b8e44c36fb32 , size : 329K , date : 2018-06-20    
libsoup-doc-2.57.1-3.ph2.x86_64.rpm , sha256 : 2178b977b515e62aa06feacd2d2015280e09ab9a9c53b4e95b9ee594055bf1e0 , size : 323K , date : 2018-06-20    
