# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-2.0-0120    
Type : Security   
Severity : {'Moderate', 'Important', 'Critical'}    
Issued on : 2019-01-10   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'systemd', 'python3', 'kubernetes-dashboard'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
systemd - ['[CVE-2018-15686](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-15686)']    
### Important    
python3 - ['[CVE-2018-14647](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-14647)']    
### Moderate    
kubernetes-dashboard - ['[CVE-2018-18264](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-18264)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['systemd'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
python3-pip-3.6.5-3.ph2.noarch.rpm , sha256 : 495351365176572eac34567f42f9be01e0df7f03e1a2a57b4485b338fcebf0a7 , size : 1.3M , build_date : Thu, 10 Jan 2019 14:23:50 UTC    
python3-setuptools-3.6.5-3.ph2.noarch.rpm , sha256 : 79316ed18fe9817727804e3e29db317232cfe0116d46f5d6c87e5e58b79018da , size : 546K , build_date : Thu, 10 Jan 2019 14:23:50 UTC    
python3-test-3.6.5-3.ph2.x86_64.rpm , sha256 : 32bb89e2417bef5fc926f088d59f71185304868ccf4cf8f2fa0cd4ab93082c93 , size : 3.4M , build_date : Thu, 10 Jan 2019 14:23:50 UTC    
python3-libs-3.6.5-3.ph2.x86_64.rpm , sha256 : 3c0d032bdf688ab0518d72d126d5f729ac538307dd0ef1eb6c0ac621fdb38b8a , size : 7.5M , build_date : Thu, 10 Jan 2019 14:23:50 UTC    
python3-xml-3.6.5-3.ph2.x86_64.rpm , sha256 : 7ae756928b1c422fce82ca6a3e398d406871aecb7ad30323258dc00b0c2aa744 , size : 95K , build_date : Thu, 10 Jan 2019 14:23:50 UTC    
python3-debuginfo-3.6.5-3.ph2.x86_64.rpm , sha256 : 92b94fc7928e0a6c6d9b275e894cd627e1d570eb6479c553d75acbb9c0dffe30 , size : 8.2M , build_date : Thu, 10 Jan 2019 14:23:50 UTC    
python3-3.6.5-3.ph2.x86_64.rpm , sha256 : 5436e33e4b5ccbbcd9a0875c658aee61f52e0a09573ad8fee495847dd82a4c18 , size : 1.1M , build_date : Thu, 10 Jan 2019 14:23:50 UTC    
python3-curses-3.6.5-3.ph2.x86_64.rpm , sha256 : 2d0ee9bd57f44d58e0c48fc332eac64df9c849b6af95ec01f70989ec3025d573 , size : 56K , build_date : Thu, 10 Jan 2019 14:23:50 UTC    
python3-tools-3.6.5-3.ph2.x86_64.rpm , sha256 : 73fc681d1d1a83f7445ac66fc425725ab793612e1643266862d7990468e8f28d , size : 168K , build_date : Thu, 10 Jan 2019 14:23:50 UTC    
python3-devel-3.6.5-3.ph2.x86_64.rpm , sha256 : 0e4c70e1e5f4f2884502bac17f42f133d0657c752fa062add82c525924d0f5e7 , size : 174K , build_date : Thu, 10 Jan 2019 14:23:50 UTC    
kubernetes-dashboard-1.10.1-1.ph2.x86_64.rpm , sha256 : 24582d8d5293fdd8abf5ae5d8e2fd919491862458ee7a0b1286dd5317cfa4a53 , size : 43M , build_date : Thu, 10 Jan 2019 15:02:04 UTC    
kubernetes-dashboard-debuginfo-1.10.1-1.ph2.x86_64.rpm , sha256 : 74eada340b268d0b30ceafa73a1156fb0301e8b97c26131304ff7e1d3cbb1ad6 , size : 4.5M , build_date : Thu, 10 Jan 2019 15:02:04 UTC    

