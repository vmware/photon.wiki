# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2018-2.0-0116    
Type : Security   
Severity : {'Important', 'Low', 'Critical'}    
Issued on : 2018-12-26   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'apache-tomcat', 'elasticsearch', 'gettext'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
gettext - ['[CVE-2018-18751](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-18751)']    
### Important    
apache-tomcat - ['[CVE-2018-8034](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-8034)', '[CVE-2018-1336](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1336)']    
elasticsearch - ['[CVE-2018-3831](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-3831)']    
### Low   
apache-tomcat - ['[CVE-2018-8037](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-8037)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
apache-tomcat-8.5.35-1.ph2.noarch.rpm , sha256 : 5734a869c1ceb38afdcf8ac7f5642b29e20379b0f3fe0d29c6df8eea459fab9c , size : 7.4M , build_date : Sat, 22 Dec 2018 14:34:20 UTC    
elasticsearch-6.4.1-1.ph2.x86_64.rpm , sha256 : 594cb9864f460cc39c557628d223ace33794d808e3f6be72e87bf4d299852d30 , size : 33M , build_date : Sat, 22 Dec 2018 14:54:07 UTC    
gettext-debuginfo-0.19.8.1-1.ph2.x86_64.rpm , sha256 : cf08844bc38573da0e9e0c385d130eb8e0b2938a8b6813076d49b37020feb35a , size : 5.1M , build_date : Sat, 22 Dec 2018 14:23:38 UTC    
gettext-0.19.8.1-1.ph2.x86_64.rpm , sha256 : dfb217edf84fb24f474f732a05cd1e8de6e96c2443b6495d516e7593656e177b , size : 3.8M , build_date : Sat, 22 Dec 2018 14:23:38 UTC    

