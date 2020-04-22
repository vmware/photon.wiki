# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2020-2.0-0228    
Type : Security   
Severity : {'Important', 'Moderate', 'Critical'}    
Issued on : 2020-04-10   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'libvirt', 'httpd', 'file'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
httpd - ['[CVE-2020-1934](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-1934)']    
### Important    
file - ['[CVE-2019-8907](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-8907)', '[CVE-2019-8906](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-8906)', '[CVE-2019-8904](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-8904)', '[CVE-2019-8905](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-8905)']    
### Moderate    
libvirt - ['[CVE-2019-20485](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-20485)']   
httpd - ['[CVE-2020-1927](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-1927)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
libvirt-debuginfo-3.2.0-8.ph2.x86_64.rpm , sha256 : fd998365524b96a851e0c54a50586284b5c6cc63a6f6c3d8dd967300e16f948f , size : 18M , build_date : Fri, 10 Apr 2020 02:57:46 UTC    
libvirt-devel-3.2.0-8.ph2.x86_64.rpm , sha256 : 6e2ec0ff11a70ed477c213747e72a91561e86af77b6e8f178b094ee8f8d3ff40 , size : 203K , build_date : Fri, 10 Apr 2020 02:57:46 UTC    
libvirt-docs-3.2.0-8.ph2.x86_64.rpm , sha256 : aa20d2659569d6ad266285bcadc32f51051d7f749a40ac34e7c0fd82deca1428 , size : 6.4M , build_date : Fri, 10 Apr 2020 02:57:46 UTC    
libvirt-3.2.0-8.ph2.x86_64.rpm , sha256 : d160ba651d62ce72f09c68335b13a7ff292b122c77059b9dd6f4c0b93463dd68 , size : 5.4M , build_date : Fri, 10 Apr 2020 02:57:46 UTC    
httpd-2.4.43-1.ph2.x86_64.rpm , sha256 : 60566018668042c9dc110c6e59f6f305c50a12ea004f0532ed80328daf6a02f7 , size : 1.9M , build_date : Fri, 10 Apr 2020 02:56:35 UTC    
httpd-debuginfo-2.4.43-1.ph2.x86_64.rpm , sha256 : 08793d42446b5dc5ab41046ef72fb54bb6a9e15ed2b61728ccf26a37bea2e67d , size : 5.3M , build_date : Fri, 10 Apr 2020 02:56:35 UTC    
httpd-devel-2.4.43-1.ph2.x86_64.rpm , sha256 : dbb45e00e317189844bd813d9afba7248a9e36eeca1cc29d5e54efa230c778c1 , size : 194K , build_date : Fri, 10 Apr 2020 02:56:35 UTC    
httpd-docs-2.4.43-1.ph2.x86_64.rpm , sha256 : fd70cf4e54e1b88d192039abfb853affe17f16bd084cb826f4fc1ceab7f5cc38 , size : 5.4M , build_date : Fri, 10 Apr 2020 02:56:35 UTC    
httpd-tools-2.4.43-1.ph2.x86_64.rpm , sha256 : e47ce96d3ee4c3bf0b5bf8000a2150927d5958103d1de386998c8cb076d799a4 , size : 19K , build_date : Fri, 10 Apr 2020 02:56:35 UTC    
file-5.38-1.ph2.x86_64.rpm , sha256 : 6bc1010a9f3a5bc6345f692d295843f2f91b0c30b42f43b74dee005905b49195 , size : 34K , build_date : Fri, 10 Apr 2020 02:47:43 UTC    
file-devel-5.38-1.ph2.x86_64.rpm , sha256 : 31735ac7d5ed586a3113bd20a95150345890cd71403c178f9320ada51f6235ac , size : 14K , build_date : Fri, 10 Apr 2020 02:47:43 UTC    
file-libs-5.38-1.ph2.x86_64.rpm , sha256 : d22a83bb1f865b14ed334f38b60294c4376bf1a593fe700cb496dda41d634cbd , size : 366K , build_date : Fri, 10 Apr 2020 02:47:43 UTC    
file-debuginfo-5.38-1.ph2.x86_64.rpm , sha256 : 0dafcaa6441cf37696e62db7a474a100eb593d804d62513f4b5e972ea3a78b51 , size : 301K , build_date : Fri, 10 Apr 2020 02:47:43 UTC    

