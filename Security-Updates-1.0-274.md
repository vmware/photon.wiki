# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2020-1.0-0274    
Type : Security   
Severity : ['Critical', 'Important', 'Moderate']    
Issued on : 2020-02-12   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'linux', 'linux-esx'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
linux - ['[CVE-2019-20636](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-20636)']    
linux-esx - ['[CVE-2019-20636](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-20636)']    
### Important    
linux - ['[CVE-2019-10220](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-10220)', '[CVE-2019-19062](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19062)', '[CVE-2019-19447](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19447)']    
linux-esx - ['[CVE-2019-10220](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-10220)', '[CVE-2019-19062](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19062)', '[CVE-2019-19447](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19447)']    
### Moderate    
linux - ['[CVE-2019-19965](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19965)', '[CVE-2019-20812](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-20812)', '[CVE-2019-19332](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19332)']   
linux-esx - ['[CVE-2019-19965](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19965)', '[CVE-2019-20812](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-20812)', '[CVE-2019-19332](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19332)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-4.4.210-2.ph1.x86_64.rpm , sha256 : b34bae215d4873db78d230b8ff6038c64d923ad5126900c1ea30bf00ea89b85e , size : 19M , build_date : Tue, 11 Feb 2020 02:42:46 UTC    
linux-debuginfo-4.4.210-2.ph1.x86_64.rpm , sha256 : e4b69e58ccf8a0548208a7e5fd8b3ca72ca410b7897cdf5c79c9082fb778484c , size : 427M , build_date : Tue, 11 Feb 2020 02:09:55 UTC    
linux-dev-4.4.210-2.ph1.x86_64.rpm , sha256 : cc50a95bd85297958cb679918a57b33ca75e11108119f5c160626e435efd55d1 , size : 10M , build_date : Tue, 11 Feb 2020 02:09:55 UTC    
linux-docs-4.4.210-2.ph1.x86_64.rpm , sha256 : cb57acd26367a9425e02fdac348dff4dd4fe67fb7020b306a7fa49ff8b9d372b , size : 6.6M , build_date : Tue, 11 Feb 2020 02:09:55 UTC    
linux-drivers-gpu-4.4.210-2.ph1.x86_64.rpm , sha256 : bb70c0188557a32e93e5b71765750fc4a9f991552d945c8381b73faf836b0d29 , size : 1.5M , build_date : Tue, 11 Feb 2020 02:09:55 UTC    
linux-esx-4.4.210-2.ph1.x86_64.rpm , sha256 : f4643c13b6927259965282d8c13d3a7de8cea61133851633c5b683cc40c83d1a , size : 7.7M , build_date : Tue, 11 Feb 2020 02:42:31 UTC    
linux-esx-debuginfo-4.4.210-2.ph1.x86_64.rpm , sha256 : ee9c428723fe179343dab34f7dd0ec5d61724f249b714b82479f5f09b7eaadae , size : 192M , build_date : Tue, 11 Feb 2020 02:06:00 UTC    
linux-esx-devel-4.4.210-2.ph1.x86_64.rpm , sha256 : a1b52cd4b59efb5ada3c72aacf64b859debb26fc0ce80bdc397511cce9bbd7af , size : 9.8M , build_date : Tue, 11 Feb 2020 02:06:00 UTC    
linux-esx-docs-4.4.210-2.ph1.x86_64.rpm , sha256 : db2dd232e768e0eb6cf29852a9ef6d1fdeac84930279eb25e42d71566b6cb4f0 , size : 6.6M , build_date : Tue, 11 Feb 2020 02:06:00 UTC    
linux-oprofile-4.4.210-2.ph1.x86_64.rpm , sha256 : 4bb023e8cb76993a740f25587ec954ef42ac72cfbfc826fc2203cac54feb47ec , size : 47K , build_date : Tue, 11 Feb 2020 02:09:55 UTC    
linux-sound-4.4.210-2.ph1.x86_64.rpm , sha256 : 759f40707f5cc453edbcbf5de35044a037e5e5d90d906433156a5362fb7cd9c9 , size : 262K , build_date : Tue, 11 Feb 2020 02:09:55 UTC    
linux-tools-4.4.210-2.ph1.x86_64.rpm , sha256 : cd92cd4a4b87b0581602f304bdc9a868145b611e2b8f6afa27818ae0888fe60e , size : 830K , build_date : Tue, 11 Feb 2020 02:09:55 UTC    

