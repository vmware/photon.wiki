# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-2.0-0155    
Type : Security   
Severity : {'Moderate', 'Critical', 'Important'}    
Issued on : 2019-04-29   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'kibana', 'elasticsearch'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
kibana - ['[CVE-2019-7610](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-7610)']    
### Important    
elasticsearch - ['[CVE-2019-7611](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-7611)']    
### Moderate    
kibana - ['[CVE-2019-7608](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-7608)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
kibana-6.7.0-1.ph2.x86_64.rpm , sha256 : 74f7827707d98279dd396a5f8c1a6b1bb000f0990639460f16bdcd9634f85beb , size : 49M , build_date : Sat, 27 Apr 2019 04:22:05 UTC    
elasticsearch-6.7.0-1.ph2.x86_64.rpm , sha256 : d2125fd91b542ece804fba0e76ee44aca9e493cd7a5b9a2409c0c97ce14d7e70 , size : 65M , build_date : Sat, 27 Apr 2019 03:44:13 UTC    
