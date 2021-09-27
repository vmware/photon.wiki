# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2021-2.0-0393    
Type : Security   
Severity : ['Critical', 'Important', 'Moderate']    
Issued on : 2021-09-21   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'python-urllib3', 'httpd', 'haproxy'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
python-urllib3 - ['[CVE-2018-20060](https://nvd.nist.gov/vuln/detail/CVE-2018-20060)']    
### Important    
python-urllib3 - ['[CVE-2021-33503](https://nvd.nist.gov/vuln/detail/CVE-2021-33503)', '[CVE-2019-11324](https://nvd.nist.gov/vuln/detail/CVE-2019-11324)']    
httpd - ['[CVE-2021-33193](https://nvd.nist.gov/vuln/detail/CVE-2021-33193)']    
haproxy - ['[CVE-2021-40346](https://nvd.nist.gov/vuln/detail/CVE-2021-40346)']    
### Moderate    
python-urllib3 - ['[CVE-2020-26137](https://nvd.nist.gov/vuln/detail/CVE-2020-26137)', '[CVE-2019-11236](https://nvd.nist.gov/vuln/detail/CVE-2019-11236)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
python-urllib3-1.26.6-1.ph2.noarch.rpm , sha256 : e04257a3cbb4e969ac19d937bacb7a1b0e7dccaca7dc2ad14793ebaa9a598564 , size : 234K , build_date : Mon, 20 Sep 2021 19:59:41 PDT    
haproxy-2.0.10-3.ph2.x86_64.rpm , sha256 : 193f453bd1f40815668ae61bc890abcb017fde28daf3fa70deeea1cc0357783a , size : 879K , build_date : Mon, 20 Sep 2021 19:59:50 PDT    
haproxy-doc-2.0.10-3.ph2.x86_64.rpm , sha256 : df3b9be4076ba8ecf16d0190be33ca87d6f121f6d58e8c6db611c4dec787098e , size : 399K , build_date : Mon, 20 Sep 2021 19:59:50 PDT    
httpd-2.4.48-2.ph2.x86_64.rpm , sha256 : 782765c82e0b945a42a49f5c7b551b7c6080b540dc45fcf42a7b110a65d80ea2 , size : 1.9M , build_date : Mon, 20 Sep 2021 20:01:53 PDT    
httpd-devel-2.4.48-2.ph2.x86_64.rpm , sha256 : 38c926a124ffd32b004e5337bf652fb9a829748e44c9da828e375fd284318d0e , size : 202K , build_date : Mon, 20 Sep 2021 20:01:53 PDT    
httpd-docs-2.4.48-2.ph2.x86_64.rpm , sha256 : 78e0e11c2b7b5f4bf1414ec621eb10cffa13030f9585ba09d3f30c734257d8b5 , size : 5.5M , build_date : Mon, 20 Sep 2021 20:01:53 PDT    
httpd-tools-2.4.48-2.ph2.x86_64.rpm , sha256 : 8415c5b81d422f0caeda2131cf54ccbfa3202e1aae8c3dec1b70ce18c3fb7915 , size : 20K , build_date : Mon, 20 Sep 2021 20:01:53 PDT    

