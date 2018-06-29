# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2018-2.0-0064    
Type : Security   
Severity : {'Critical', 'Low'}    
Issued on : 2018-06-29   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'glibc', 'binutils'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
glibc - ['[CVE-2017-18269](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-18269)']    
### Low   
binutils - ['[CVE-2018-10535](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-10535)', '[CVE-2018-6872](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-6872)', '[CVE-2018-6759](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-6759)', '[CVE-2018-8945](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-8945)', '[CVE-2018-7569](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-7569)', '[CVE-2018-7568](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-7568)', '[CVE-2018-7642](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-7642)', '[CVE-2018-10372](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-10372)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['glibc'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
glibc-iconv-2.26-12.ph2.x86_64.rpm , sha256 : 9be16bf10bad9468a430ca599e860b8c10e110f26707ae0a5cf9a979aa1d9dac , size : 2.6M , date : 2018-06-29    
glibc-i18n-2.26-12.ph2.x86_64.rpm , sha256 : edcae3c630b50cd68fe67349b9ce87d3b11bf4e815a4e33d1e88cf33b2dc4543 , size : 3.4M , date : 2018-06-29    
glibc-devel-2.26-12.ph2.x86_64.rpm , sha256 : 9941d1c515e7aa5fc8c5195344f6cc84ec3cc15fc3c9aafd07dd142145c545cd , size : 3.0M , date : 2018-06-29    
glibc-tools-2.26-12.ph2.x86_64.rpm , sha256 : d61c256de1ae7286fccb9de6315b79ef810b1020ad3b9967f054b2ce132c76f8 , size : 392K , date : 2018-06-29    
glibc-lang-2.26-12.ph2.x86_64.rpm , sha256 : 503f32b349e5f29c6272499c81d7b4f50fd6fff1872da5a4b31c96c06325eba8 , size : 1.4M , date : 2018-06-29    
glibc-nscd-2.26-12.ph2.x86_64.rpm , sha256 : f08362b2f8ed79d4873605724908c39773b91adaed6109c7626c35c87314e4e9 , size : 79K , date : 2018-06-29    
glibc-debuginfo-2.26-12.ph2.x86_64.rpm , sha256 : 992cd0acc5d3eeead66f4deeebf496b1aba37a2a5088c80de0344a6a84de7010 , size : 17M , date : 2018-06-29    
glibc-2.26-12.ph2.x86_64.rpm , sha256 : 2c9f3c51093725cffdb71d3d81e60c001f796e8031b008a372fec34bb9cb3edf , size : 3.4M , date : 2018-06-29    
binutils-devel-2.30-6.ph2.x86_64.rpm , sha256 : 48b42060bfd3e5e408a2cc988e8b20d67520be291b84f79eb7d80c9a784223a1 , size : 981K , date : 2018-06-29    
binutils-2.30-6.ph2.x86_64.rpm , sha256 : 85ecf0b71d7b283710ca343c17a641a664b9ef7242e3dd771ce3e2a598de3341 , size : 8.2M , date : 2018-06-29    
binutils-debuginfo-2.30-6.ph2.x86_64.rpm , sha256 : c871ebfa18dbe4e1cbbe4ece13cbb49dbebf610ed67213049ff7a9661f86f36e , size : 44M , date : 2018-06-29    
