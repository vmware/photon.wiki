# [Moderate] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-2.0-0164    
Type : Security   
Severity : {'Low', 'Moderate'}    
Issued on : 2019-06-17   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'binutils', 'elfutils', 'nss', 'krb5'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Moderate    
elfutils - ['[CVE-2019-7149](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-7149)', '[CVE-2019-7148](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-7148)']   
### Low   
binutils - ['[CVE-2019-9071](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-9071)', '[CVE-2018-19932](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-19932)', '[CVE-2018-20002](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-20002)', '[CVE-2019-9073](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-9073)']   
elfutils - ['[CVE-2019-7150](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-7150)']   
nss - ['[CVE-2018-12404](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-12404)']   
krb5 - ['[CVE-2018-5729](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-5729)', '[CVE-2018-20217](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-20217)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
binutils-2.31-4.ph2.x86_64.rpm , sha256 : cc6e695ae74e8d5f54d95693a4499b390ecc8bc8ce99d7ff0696d052ff04be09 , size : 8.5M , build_date : Mon, 17 Jun 2019 03:12:55 UTC    
binutils-debuginfo-2.31-4.ph2.x86_64.rpm , sha256 : ac6eb3588ddf29accc7a56894a60eee4be31fc516171f81615cdb06062ca7bf8 , size : 44M , build_date : Mon, 17 Jun 2019 03:12:55 UTC    
binutils-devel-2.31-4.ph2.x86_64.rpm , sha256 : b10ecae2ff19ebe9180f2f9c6cdb5f54a3fa2d16cfba80a2be3e0325c9ed51fa , size : 956K , build_date : Mon, 17 Jun 2019 03:12:55 UTC    
elfutils-libelf-devel-static-0.176-1.ph2.x86_64.rpm , sha256 : 919f6beee095db8751fc1e5fe7bf629bcaa54708ec2d5d9445a6aa089d50e856 , size : 88K , build_date : Mon, 17 Jun 2019 03:16:33 UTC    
elfutils-devel-static-0.176-1.ph2.x86_64.rpm , sha256 : 1ec9c79831914aca5487f8d95632be9608615d4afe6f498c7836ce8dcdb43167 , size : 222K , build_date : Mon, 17 Jun 2019 03:16:33 UTC    
elfutils-0.176-1.ph2.x86_64.rpm , sha256 : 111131bf63f0490136a68729e09473435e105de528bb6af82372eaa8c91ae53c , size : 724K , build_date : Mon, 17 Jun 2019 03:16:33 UTC    
elfutils-devel-0.176-1.ph2.x86_64.rpm , sha256 : e0e632694cfc14b0fc2eb760765f2a87aa97f3098a4095d1dac78e74ae46e8f3 , size : 98K , build_date : Mon, 17 Jun 2019 03:16:33 UTC    
elfutils-libelf-devel-0.176-1.ph2.x86_64.rpm , sha256 : a4d9d32fef9e5d866481c3d4cfaa079e485ce5a54140b16a6f50ac3107ade7c0 , size : 39K , build_date : Mon, 17 Jun 2019 03:16:33 UTC    
elfutils-debuginfo-0.176-1.ph2.x86_64.rpm , sha256 : cbdcc40e1b4a9faaecde3379b7c70847a261cd258a1afccec5780d0b5be9a18a , size : 3.1M , build_date : Mon, 17 Jun 2019 03:16:33 UTC    
elfutils-libelf-0.176-1.ph2.x86_64.rpm , sha256 : c129d16a1ac055bb866ace4c38abbcb7e7cd9bd2ec25074f79144a31fb7b49f3 , size : 79K , build_date : Mon, 17 Jun 2019 03:16:33 UTC    
elfutils-libelf-lang-0.176-1.ph2.x86_64.rpm , sha256 : 080d3d96ed2b116a93a172e6abf3db460449ad2449abd840013a12b6eefdb0cd , size : 256K , build_date : Mon, 17 Jun 2019 03:16:33 UTC    
nss-devel-3.44-1.ph2.x86_64.rpm , sha256 : d5429532f75b6d9f9cf34afceab7237c34f9c351ca8372a3597f99118c21bbf4 , size : 457K , build_date : Mon, 17 Jun 2019 03:22:14 UTC    
nss-debuginfo-3.44-1.ph2.x86_64.rpm , sha256 : eaa7a181aa1669de4ac4d64ca96a279f4036734920ef9ee732baf16ec92e68d7 , size : 211K , build_date : Mon, 17 Jun 2019 03:22:14 UTC    
nss-libs-3.44-1.ph2.x86_64.rpm , sha256 : df9f66f70ed64185ca22e5343ee77dac420a2f95791b91cc71d62f550a5787e0 , size : 906K , build_date : Mon, 17 Jun 2019 03:22:14 UTC    
nss-3.44-1.ph2.x86_64.rpm , sha256 : 119e895b259e39f03de6dffe4e01735146104f833e2d9c05b41896da6f61c273 , size : 919K , build_date : Mon, 17 Jun 2019 03:22:14 UTC    
krb5-lang-1.17-1.ph2.x86_64.rpm , sha256 : 9863632dad00a584d88f34bbfdd695a189d6fda87c74a57f8c8ec7898402e9bf , size : 71K , build_date : Mon, 17 Jun 2019 03:29:38 UTC    
krb5-debuginfo-1.17-1.ph2.x86_64.rpm , sha256 : 2a025729b4a00e6b77cb5cf4679e28a5d3f8c38c854a5623c1e7bd88d3460233 , size : 5.1M , build_date : Mon, 17 Jun 2019 03:29:38 UTC    
krb5-devel-1.17-1.ph2.x86_64.rpm , sha256 : 03931e4f45b6c11751ed4e25f4c3669e9d999469a019d877c61acd5e6feaef07 , size : 154K , build_date : Mon, 17 Jun 2019 03:29:38 UTC    
krb5-1.17-1.ph2.x86_64.rpm , sha256 : 28d7f382930de56d10d09ec34b81e2b97b12df1cd538b791e127e62160506008 , size : 1.5M , build_date : Mon, 17 Jun 2019 03:29:38 UTC    

