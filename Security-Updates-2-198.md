# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-2.0-0198    
Type : Security    
Severity : {'Important', 'Critical'}    
Issued on : 2019-01-03    
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'python-cryptography', 'sqlite'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
sqlite - ['[CVE-2019-19317](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19317)', '[CVE-2019-19603](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19603)', '[CVE-2019-19646](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19646)']    
### Important    
python-cryptography - ['[CVE-2018-10903](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-10903)']    
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
python-cryptography-2.3.1-1.ph2.x86_64.rpm , sha256 : 9c1039b7a5eb4ac01e3d311eade42b9b4527d4d5b6b11698a31c20fe3768bc3a , size : 472K , build_date : Thu, 02 Jan 2020 20:54:53 UTC    
python-cryptography-2.3.1-1.ph2.src.rpm , sha256 : 7795f8f9db1a8ac3a98d458ca54abc603b353efd0aaaacaae0a2761a5b54a54b , size : 449K , build_date : Thu, 02 Jan 2020 20:54:53 UTC    
python-cryptography-debuginfo-2.3.1-1.ph2.x86_64.rpm , sha256 : 2a7c11e6e758fbb0355c07c732bd635248459c0415723bc1fbae37a3cf764984 , size : 1.4M , build_date : Thu, 02 Jan 2020 20:54:53 UTC    
sqlite-3.27.2-7.ph2.x86_64.rpm , sha256 : 637cad44c5488e5b84d17b01f53a18326ab7b508da03aafdcb69fed90a96c787 , size : 709K , build_date : Thu, 02 Jan 2020 20:50:03 UTC    
sqlite-devel-3.27.2-7.ph2.x86_64.rpm , sha256 : 089522acaf6bcb36d0451db19dc358ba3ef325298c8f1626f9a9477db62853cf , size : 155K , build_date : Thu, 02 Jan 2020 20:50:03 UTC    
sqlite-libs-3.27.2-7.ph2.x86_64.rpm , sha256 : 99003be145dcc928fa7772e886d205944496117faf0f54931b44608f4e962346 , size : 604K , build_date : Thu, 02 Jan 2020 20:50:03 UTC    
sqlite-3.27.2-7.ph2.src.rpm , sha256 : 07123b28d573d171fe80e58c19a3383289410751bddcb2f3ac698b68dc84047d , size : 2.7M , build_date : Thu, 02 Jan 2020 20:50:03 UTC    
sqlite-debuginfo-3.27.2-7.ph2.x86_64.rpm , sha256 : b1845e0076e9fcf17352169a483b89f2b4f604c2f33527142586eb0a7806582f , size : 5.1M , build_date : Thu, 02 Jan 2020 20:50:03 UTC    
