# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2021-3.0-0312    
Type : Security   
Severity : ['Critical', 'Important']    
Issued on : 2021-10-09   
Affected Versions : Photon OS 3.0    
   
## Details   
An update of {'httpd', 'apache-tomcat', 'openssh', 'vim'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
httpd - ['[CVE-2021-39275](https://nvd.nist.gov/vuln/detail/CVE-2021-39275)']    
### Important    
apache-tomcat - ['[CVE-2021-41079](https://nvd.nist.gov/vuln/detail/CVE-2021-41079)']    
openssh - ['[CVE-2021-41617](https://nvd.nist.gov/vuln/detail/CVE-2021-41617)']    
vim - ['[CVE-2021-3796](https://nvd.nist.gov/vuln/detail/CVE-2021-3796)']    
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
apache-tomcat-8.5.60-4.ph3.noarch.rpm , sha256 : 7c498cb774c04513d2185fdddc736887621dc20b4e0bae30425eacd5b41fd3b3 , size : 8.2M , build_date : Thu, 07 Oct 2021 19:20:57 PDT    
httpd-2.4.48-4.ph3.x86_64.rpm , sha256 : eaa8e0de921723d0031acc03cd8499ace77b92a059a6919998293825fbcc989f , size : 1.9M , build_date : Thu, 07 Oct 2021 19:24:38 PDT    
httpd-devel-2.4.48-4.ph3.x86_64.rpm , sha256 : 760dedda59ecc3987f9bd8e850249a8376d22af60073ec29f2b3054eea425063 , size : 202K , build_date : Thu, 07 Oct 2021 19:24:38 PDT    
httpd-docs-2.4.48-4.ph3.x86_64.rpm , sha256 : e8041140b42497396df5f611b2c18293c35b729866fbbae9a332f674f2d01774 , size : 5.5M , build_date : Thu, 07 Oct 2021 19:24:38 PDT    
httpd-tools-2.4.48-4.ph3.x86_64.rpm , sha256 : e89dbe76b7f78c4ae20145619e76555f9155f9a02682ac759d3ca414e0f64a00 , size : 20K , build_date : Thu, 07 Oct 2021 19:24:38 PDT    
vim-8.2.3408-4.ph3.x86_64.rpm , sha256 : e66ab2ad3bee663f426afcdb25043c4af2edbd146fa1d9e3811f1141830887fc , size : 1.7M , build_date : Thu, 07 Oct 2021 19:21:12 PDT    
vim-extra-8.2.3408-4.ph3.x86_64.rpm , sha256 : d60f6f27793ba70afdd13b7f03da6998fc1ad2a9552f07a333d9fab0c9bde369 , size : 11M , build_date : Thu, 07 Oct 2021 19:21:12 PDT    
