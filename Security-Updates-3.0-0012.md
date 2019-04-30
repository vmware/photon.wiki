# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-3.0-0012    
Type : Security   
Severity : {'Important', 'Critical'}    
Issued on : 2019-04-25   
Affected Versions : Photon OS 3.0    
   
## Details   
An update of {'sqlite', 'kibana', 'systemd'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
kibana - ['[CVE-2019-7609](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-7609)']    
### Important    
sqlite - ['[CVE-2019-9936](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-9936)']    
systemd - ['[CVE-2019-3842](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-3842)']    
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['systemd'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
sqlite-libs-3.27.2-1.ph3.x86_64.rpm , sha256 : 5a929ecb16df04feb7c6c49ad5c6251c6f7d4fff60ee5876a42c41833e9fb104 , size : 601K , build_date : Thu, 25 Apr 2019 06:42:39 UTC    
sqlite-3.27.2-1.ph3.x86_64.rpm , sha256 : b3b82a6fe083fd965b31a8fff9d11be9b8efc8727197a9f633102cd38fe273ae , size : 706K , build_date : Thu, 25 Apr 2019 06:42:39 UTC    
sqlite-debuginfo-3.27.2-1.ph3.x86_64.rpm , sha256 : 5b7c4c6246d80f18fb10b2ab83e30ffdc0fac53dbac7141d945ae5c2f7980012 , size : 5.1M , build_date : Thu, 25 Apr 2019 06:42:39 UTC    
sqlite-devel-3.27.2-1.ph3.x86_64.rpm , sha256 : d2701c7e058302aecbfb8074ba1d0048a6f0fed31418bdb5aea0bc37a44a3083 , size : 154K , build_date : Thu, 25 Apr 2019 06:42:39 UTC    
kibana-6.4.3-2.ph3.x86_64.rpm , sha256 : d3c21d6749e2490e0d1828ed879ce71b6b87aa1a8337182975ac867779c280d3 , size : 61M , build_date : Thu, 25 Apr 2019 07:47:09 UTC    
systemd-debuginfo-239-11.ph3.x86_64.rpm , sha256 : 6641b1af907ea8e8bc46a77ee98b0ec3fc7a5b203f78a09f82b5da615d1c3920 , size : 613K , build_date : Thu, 25 Apr 2019 06:43:41 UTC    
systemd-devel-239-11.ph3.x86_64.rpm , sha256 : 201a0ffc1bb51c510b2d662475ccac83e798e9bf74267ec3664cadbb09f91fea , size : 293K , build_date : Thu, 25 Apr 2019 06:43:41 UTC    
systemd-lang-239-11.ph3.x86_64.rpm , sha256 : 0a7faf628e9241fe51e6bcf1771cee362fce201ff32f306ff833639d18277bd7 , size : 94K , build_date : Thu, 25 Apr 2019 06:43:41 UTC    
systemd-239-11.ph3.x86_64.rpm , sha256 : ed8887636a53d7a4640446ec9d7f8b0a19cda68df685258d18190a46ab2dfd5c , size : 6.4M , build_date : Thu, 25 Apr 2019 06:43:41 UTC    

