# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2020-3.0-0104    
Type : Security   
Severity : {'Important', 'Critical', 'Moderate'}    
Issued on : 2020-06-23   
Affected Versions : Photon OS 3.0    
   
## Details   
An update of {'libvirt', 'perl', 'libjpeg-turbo'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
perl - ['[CVE-2020-10878](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-10878)', '[CVE-2020-10543](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-10543)']    
### Important    
perl - ['[CVE-2020-12723](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-12723)']    
libjpeg-turbo - ['[CVE-2020-13790](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-13790)']    
### Moderate    
libvirt - ['[CVE-2020-10703](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-10703)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
libvirt-devel-4.7.0-6.ph3.x86_64.rpm , sha256 : 95dca145e6ed8493b68624319867d221e6d19d26ef17adda71f4a758a972d644 , size : 213K , build_date : Fri, 19 Jun 2020 02:31:24 UTC    
libvirt-docs-4.7.0-6.ph3.x86_64.rpm , sha256 : 8e08742c0387863a2fa58c1dbcce561d91d238aa61b61072fc0cb9d8e6cb357a , size : 6.8M , build_date : Fri, 19 Jun 2020 02:31:24 UTC    
libvirt-4.7.0-6.ph3.x86_64.rpm , sha256 : 4200fd475f4b364cca351f7ad465a5c8b17205f4387e916d0a98855ce9d53401 , size : 5.0M , build_date : Fri, 19 Jun 2020 02:31:24 UTC    
perl-5.28.0-7.ph3.x86_64.rpm , sha256 : c557a14e66f18e9aedf12d1aeb5dc475e299fecd14b8063a83ad25c9819d6d4d , size : 20M , build_date : Fri, 19 Jun 2020 02:23:33 UTC    
libjpeg-turbo-2.0.0-5.ph3.x86_64.rpm , sha256 : 2528daaf7805a3887b84587c42911bc6e3d91fa41b4b2fa7d342dc5de4b1014a , size : 628K , build_date : Fri, 19 Jun 2020 02:25:09 UTC    
libjpeg-turbo-devel-2.0.0-5.ph3.x86_64.rpm , sha256 : e1252841846479883132e220e4663e37b1045632425ad2292c93063afe2e44af , size : 45K , build_date : Fri, 19 Jun 2020 02:25:09 UTC    
