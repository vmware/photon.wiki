# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2018-1.0-0111    
Type : Security   
Severity : {'Critical', 'Important'}    
Issued on : 2018-03-01   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'glibc'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
glibc - ['[CVE-2018-6485](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-6485)', '[CVE-2018-6551](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-6551)']    
### Important    
glibc - ['[CVE-2018-1000001](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1000001)']    
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['glibc'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
glibc-lang-2.22-19.ph1.x86_64.rpm , sha256 : 314e3fff7a5a512de943218860edda06ba1ff7adc9bc7fd7643a616a4b6f0bda , size : 1.4M , date : 2018-03-01    
glibc-devel-2.22-19.ph1.x86_64.rpm , sha256 : 8ffa0610ac4962fb6de403929136311800b96ee159f55caf3568486487eef42f , size : 9.8M , date : 2018-03-01    
glibc-2.22-19.ph1.x86_64.rpm , sha256 : 2dd376254a83379efa56f1fe5c203787814639f493506dc9bbbf18f542ed7683 , size : 19M , date : 2018-03-01    
