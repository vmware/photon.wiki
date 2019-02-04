# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-1.0-0205    
Type : Security   
Severity : {'Critical', 'Moderate', 'Important'}    
Issued on : 2019-02-04   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'kibana', 'elasticsearch', 'curl', 'paramiko'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
curl - ['[CVE-2018-14618](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-14618)']    
### Important    
elasticsearch - ['[CVE-2018-3831](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-3831)']    
paramiko - ['[CVE-2018-1000805](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1000805)']    
### Moderate    
kibana - ['[CVE-2018-3830](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-3830)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
kibana-6.4.1-1.ph1.x86_64.rpm , sha256 : a192f42b1003b06060bd19d778f703d49136fd467036075ab0f2ea44b589e140 , size : 58M , build_date : Fri, 01 Feb 2019 15:49:53 UTC    
elasticsearch-6.4.1-1.ph1.x86_64.rpm , sha256 : 237bc8d3cfb275801c218960640a93c953f2dc01f1f86265f6eeba3ef6d0ff30 , size : 33M , build_date : Fri, 01 Feb 2019 14:06:39 UTC    
curl-7.59.0-5.ph1.x86_64.rpm , sha256 : 69498181eb27f43454bde2b4ab789834ae50683947d6725b6fc4aaad4a5235fc , size : 1.1M , build_date : Fri, 01 Feb 2019 13:25:45 UTC    
curl-debuginfo-7.59.0-5.ph1.x86_64.rpm , sha256 : 7e9a5e409f5339d44d2fa507b84280074ecfd02c9d3ef4883cf02c6d8ae07d5e , size : 35K , build_date : Fri, 01 Feb 2019 13:25:45 UTC    
paramiko-1.17.6-2.ph1.noarch.rpm , sha256 : d79fe86084fab58e32af6c4794187b87d34f687ee0fac003ec64bf2d30d791a0 , size : 356K , build_date : Fri, 01 Feb 2019 13:23:42 UTC    
python3-paramiko-1.17.6-2.ph1.noarch.rpm , sha256 : b75dc559d58becbf073803570f511eaca568b63a863a35ae279f13c017b9a981 , size : 381K , build_date : Fri, 01 Feb 2019 13:23:42 UTC    

