# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-2.0-0172    
Type : Security   
Severity : {'Important', 'Low'}    
Issued on : 2019-08-15   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'ansible', 'redis', 'patch'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
redis - ['[CVE-2019-10192](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-10192)']    
patch - ['[CVE-2019-13638](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-13638)']    
### Low   
ansible - ['[CVE-2019-10156](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-10156)']   
patch - ['[CVE-2016-10713](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2016-10713)', '[CVE-2019-13636](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-13636)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
ansible-2.7.9-2.ph2.noarch.rpm , sha256 : 1c4ea175b3a4a7c82715c53ad137ff0d4ff699660dcf010b8473d15f1cd3b7ce , size : 15M , build_date : Tue, 13 Aug 2019 21:55:14 UTC    
redis-debuginfo-4.0.10-2.ph2.x86_64.rpm , sha256 : 2662983742dd5eca0e4ed4090fd8095a5f59db1ddd81019fe17202df9fa17134 , size : 6.8M , build_date : Tue, 13 Aug 2019 21:57:52 UTC    
redis-4.0.10-2.ph2.x86_64.rpm , sha256 : 23f953055b132822bb8c27ec40945d3e16e49454a804b6d8031bb7c2e4dde1a9 , size : 2.5M , build_date : Tue, 13 Aug 2019 21:57:52 UTC    
patch-2.7.5-8.ph2.x86_64.rpm , sha256 : 1ee7c1d88c7cd2e718fbe5570b1773a56090cbce51208e0d28b4f767fd49cdc5 , size : 103K , build_date : Tue, 13 Aug 2019 21:37:01 UTC    
patch-debuginfo-2.7.5-8.ph2.x86_64.rpm , sha256 : fe285c7cfe5d21471112b1836ffe9276fce4379269a5ff82e686bcdcad8cf877 , size : 424K , build_date : Tue, 13 Aug 2019 21:37:01 UTC    
