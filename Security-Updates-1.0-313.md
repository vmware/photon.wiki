# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2020-1.0-0313    
Type : Security   
Severity : ['Critical', 'Important', 'Moderate']    
Issued on : 2020-08-18   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'httpd', 'etcd'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
httpd - ['[CVE-2020-11984](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-11984)']    
### Important    
httpd - ['[CVE-2020-11993](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-11993)']    
etcd - ['[CVE-2020-15114](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-15114)', '[CVE-2020-15113](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-15113)']    
### Moderate    
etcd - ['[CVE-2020-15106](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-15106)', '[CVE-2020-15136](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-15136)', '[CVE-2020-15115](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-15115)', '[CVE-2020-15112](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-15112)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
etcd-3.3.23-1.ph1.x86_64.rpm , sha256 : ce1846b484615b98490d4be57aa81db66dfe45b94bb5e7acc1a7c7e879d20ca1 , size : 14M , build_date : Thu, 13 Aug 2020 17:31:57 UTC    
httpd-2.4.46-1.ph1.x86_64.rpm , sha256 : e68fbb8e10974f42224266dac9c964bbc6125a2fdff2acc165cc095738e5aa42 , size : 1.8M , build_date : Thu, 13 Aug 2020 17:42:22 UTC    
httpd-devel-2.4.46-1.ph1.x86_64.rpm , sha256 : e2547d2c43f5eaf259a4b434b2cd0ac3ca04674fa4b955111c2697ef116b8853 , size : 194K , build_date : Thu, 13 Aug 2020 17:42:22 UTC    
httpd-docs-2.4.46-1.ph1.x86_64.rpm , sha256 : 4e3ebc57f9d8c6984377346de3254959e3a8ae4ea3cb4f700627bd8179e1df5f , size : 5.4M , build_date : Thu, 13 Aug 2020 17:42:22 UTC    
httpd-tools-2.4.46-1.ph1.x86_64.rpm , sha256 : 3a22fc9528372cefb205a98fef240960fee47283646a423c079a0d8f890790ef , size : 19K , build_date : Thu, 13 Aug 2020 17:42:22 UTC    
