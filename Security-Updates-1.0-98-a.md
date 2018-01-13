# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2018-1.0-0098-(a)    
Type : Security   
Severity : {'Important'}    
Issued on : 2018-01-11   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'ruby', 'glibc'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
ruby - ['[CVE-2017-17405](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-17405)']    
glibc - ['[CVE-2017-16997](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-16997)']    
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['glibc'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
ruby-2.4.3-1.ph1.x86_64.rpm , sha256 : 5b052f1a3a481dfa28b28891e7da4679f6d330e7e3242b1eaea518c187cb165d , size : 12M , date : 2018-01-11    
ruby-debuginfo-2.4.3-1.ph1.x86_64.rpm , sha256 : 11b35aa1604da8de22806ba7d006f30126d750a0c33687a9a332b703532aa2bb , size : 12M , date : 2018-01-11    
glibc-devel-2.22-18.ph1.x86_64.rpm , sha256 : b391f9211e08667a6f2fdca7e4d0f66bd7719bf2e3afc6032742e38a0e13e32f , size : 9.8M , date : 2018-01-11    
glibc-2.22-18.ph1.x86_64.rpm , sha256 : 2619eb132a311d70291d0294c6cb6c679a45025cb3dccde23c51156424213003 , size : 19M , date : 2018-01-11    
glibc-lang-2.22-18.ph1.x86_64.rpm , sha256 : 8b52bc748b22d3051615e951378c69ae8e16ccbb41af13389c69a308f84cf64f , size : 1.4M , date : 2018-01-11    

