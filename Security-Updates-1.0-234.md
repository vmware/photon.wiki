# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-1.0-0234    
Type : Security   
Severity : {'Low', 'Moderate', 'Critical', 'Important'}    
Issued on : 2019-05-17   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'mercurial', 'mysql', 'libpng', 'openssh'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
mercurial - ['[CVE-2018-13347](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-13347)', '[CVE-2018-17983](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-17983)']    
### Important    
mercurial - ['[CVE-2018-13348](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-13348)', '[CVE-2018-13346](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-13346)']    
mysql - ['[CVE-2019-2632](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-2632)']    
### Moderate    
openssh - ['[CVE-2019-6109](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-6109)']   
### Low   
openssh - ['[CVE-2019-6111](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-6111)']   
libpng - ['[CVE-2019-7317](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-7317)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
mercurial-debuginfo-4.5.3-2.ph1.x86_64.rpm , sha256 : 97eeecef11cc5b0742adea299c63fa0bca8347a315daaafe4542908134995003 , size : 213K , build_date : Thu, 16 May 2019 00:25:12 UTC    
mercurial-4.5.3-2.ph1.x86_64.rpm , sha256 : bf19ebc1827c4315dc0b6de50420ba9e483703a42a2b624c6fe3607fb55af0ff , size : 4.8M , build_date : Thu, 16 May 2019 00:25:12 UTC    
mysql-devel-5.7.26-1.ph1.x86_64.rpm , sha256 : 4360ca6e89a49140c79f06418a0567e975b48897230ac314be0a4ae29a0e0c2a , size : 1.9M , build_date : Thu, 16 May 2019 00:33:12 UTC    
mysql-5.7.26-1.ph1.x86_64.rpm , sha256 : 15bd5caf35d40ab5e6178f9d20e3d43778dd9b4259a416ffaacd97b3c3d36288 , size : 51M , build_date : Thu, 16 May 2019 00:33:12 UTC    
mysql-debuginfo-5.7.26-1.ph1.x86_64.rpm , sha256 : e27007e68911749340e87493efc1250ce3da6532fcc6717a8f3128957567be52 , size : 3.0M , build_date : Thu, 16 May 2019 00:33:12 UTC    
libpng-debuginfo-1.6.27-2.ph1.x86_64.rpm , sha256 : 1920d45cc547b1933b555e6140a34dd2e70ff6e14f58a9aa8063094432ded9a3 , size : 595K , build_date : Thu, 16 May 2019 00:24:46 UTC    
libpng-devel-1.6.27-2.ph1.x86_64.rpm , sha256 : 4dd2b1e259ad0638982d39cae57f9325b1e2f9ce6fb0188a146918268d6c7d6f , size : 55K , build_date : Thu, 16 May 2019 00:24:46 UTC    
libpng-1.6.27-2.ph1.x86_64.rpm , sha256 : c5efe713d8c4d7df5a0b952b9cbf3ee89c7b3b347fa6f4cfbbcbf8a5cb803137 , size : 222K , build_date : Thu, 16 May 2019 00:24:46 UTC    
openssh-debuginfo-7.4p1-9.ph1.x86_64.rpm , sha256 : 668202fdfe8531ad81183b458d4ddc10e04c7c2fea2ee1e67033541ff4d279c6 , size : 4.3M , build_date : Thu, 16 May 2019 00:28:11 UTC    
openssh-7.4p1-9.ph1.x86_64.rpm , sha256 : 2bd18fff6e911ca4a9c6207adf05e6fc6e6d6fe514a53b36f37dafe647343d59 , size : 2.0M , build_date : Thu, 16 May 2019 00:28:11 UTC    

