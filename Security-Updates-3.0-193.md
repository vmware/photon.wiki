# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2021-3.0-0193    
Type : Security   
Severity : ['Important']    
Issued on : 2021-02-12   
Affected Versions : Photon OS 3.0    
   
## Details   
An update of {'glibc', 'cassandra'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
glibc - ['[CVE-2021-3326](https://nvd.nist.gov/vuln/detail/CVE-2021-3326)']    
cassandra - ['[CVE-2020-17516](https://nvd.nist.gov/vuln/detail/CVE-2020-17516)']    
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['glibc'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
cassandra-3.11.10-1.ph3.x86_64.rpm , sha256 : 7dcdfe1f74226a8bdf152bb120b7ed74da79a3bab341fa67dc69100b3a4ed783 , size : 55M , build_date : Thu, 11 Feb 2021 23:06:05 UTC    
glibc-2.28-11.ph3.x86_64.rpm , sha256 : 068f49d6cacaf0b07842d49421df4ce17b60fc3c44f2f7c95263b750381ec1ba , size : 3.8M , build_date : Thu, 11 Feb 2021 22:59:36 UTC    
glibc-devel-2.28-11.ph3.x86_64.rpm , sha256 : 68df0799ed3b86378a5cabe485f40ad487f73235a334dc17d05421f0f87667d4 , size : 3.0M , build_date : Thu, 11 Feb 2021 22:59:36 UTC    
glibc-i18n-2.28-11.ph3.x86_64.rpm , sha256 : 551cd9e6e985d34ac7a8b78e3bd5f576ea6e479cf5b392be465e652125627ebd , size : 4.5M , build_date : Thu, 11 Feb 2021 22:59:36 UTC    
glibc-iconv-2.28-11.ph3.x86_64.rpm , sha256 : 995019607913d082738fdc20b3a5bc3faac73e123a182c5fdfb5887b1573299a , size : 2.8M , build_date : Thu, 11 Feb 2021 22:59:36 UTC    
glibc-lang-2.28-11.ph3.x86_64.rpm , sha256 : caf70ae6fad3f8eb22681efb7391bc9b9a8ccec1860d48fef3fa3c35cd116c57 , size : 1.4M , build_date : Thu, 11 Feb 2021 22:59:36 UTC    
glibc-nscd-2.28-11.ph3.x86_64.rpm , sha256 : 3d5a57c563da4731b6eba7473b453f5b9935381da00515dd2be9fa236384fdbc , size : 79K , build_date : Thu, 11 Feb 2021 22:59:36 UTC    
glibc-tools-2.28-11.ph3.x86_64.rpm , sha256 : 4f629650b0b7657c2f891492f0de49b4b614cd145ea1dcf8c37369b3580bc03e , size : 354K , build_date : Thu, 11 Feb 2021 22:59:36 UTC    
