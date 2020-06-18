# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2020-1.0-0300    
Type : Security   
Severity : {'Moderate', 'Critical'}    
Issued on : 2020-06-11   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'glibc', 'vim'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
vim - ['[CVE-2019-20807](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-20807)']    
### Moderate    
glibc - ['[CVE-2020-10029](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-10029)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['glibc'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
glibc-2.22-29.ph1.x86_64.rpm , sha256 : 4542d1d3b522a31932eef13abe09437ca65d0b8b2da6524a5839499870c931bc , size : 19M , build_date : Thu, 11 Jun 2020 02:53:26 UTC    
glibc-lang-2.22-29.ph1.x86_64.rpm , sha256 : a50d9fabf540e9d529a97d3a980768a15da885048d20d7a4c0526df45d5ec365 , size : 1.4M , build_date : Thu, 11 Jun 2020 02:53:26 UTC    
glibc-devel-2.22-29.ph1.x86_64.rpm , sha256 : 9dd4a4fba2e5adbeaed664765aa1c9e7ffc5f7e98bd7a80284f3c7d89d8a3f8d , size : 12M , build_date : Thu, 11 Jun 2020 02:53:26 UTC    
vim-7.4-13.ph1.x86_64.rpm , sha256 : 75e05659f8f422653634f75943bc6ecd137466aa2e1c3f884eff7937dc693472 , size : 1.1M , build_date : Thu, 11 Jun 2020 02:56:13 UTC    
vim-extra-7.4-13.ph1.x86_64.rpm , sha256 : 40b8588a4f9bf1a383d266891f9b36631e824268f56220ab6144ce91eb6be597 , size : 8.3M , build_date : Thu, 11 Jun 2020 02:56:13 UTC    
