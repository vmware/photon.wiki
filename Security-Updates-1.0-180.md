# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2018-1.0-0180    
Type : Security   
Severity : {'Low', 'Critical'}    
Issued on : 2018-08-28   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'ntp', 'linux', 'linux-esx'} packages of Photon OS has been released.   

This kernel update mitigates the vulnerability CVE-2018-3620 commonly referred as **L1 terminal fault (L1TF).**   

## Affected Packages:    
### Critical    
ntp - ['[CVE-2018-12327](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-12327)']    
### Low   
linux - ['[CVE-2018-3620](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-3620)']   
linux-esx - ['[CVE-2018-3620](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-3620)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
ntp-4.2.8p12-1.ph1.x86_64.rpm , sha256 : bbf57f54ea31eaa6f05a482df31cef919a8e7907051f5484101e5f2224b20787 , size : 3.6M , date : 2018-08-28    
ntp-debuginfo-4.2.8p12-1.ph1.x86_64.rpm , sha256 : 1d8b30ea250456ba775a49ae5a2a1847a9c50acf3a49a1ff2c020a4eab9a635f , size : 3.7M , date : 2018-08-28    
linux-oprofile-4.4.152-1.ph1.x86_64.rpm , sha256 : 2b5fb5fa7c0df6d0d2100850a9ad40884510d90f2f10d3a67cc0d2ac01370b12 , size : 43K , date : 2018-08-28    
linux-docs-4.4.152-1.ph1.x86_64.rpm , sha256 : 5bf7d3c6e1bbbf8e85a1fc4c18391f11d36baee05d5737384fe62a826440bf3e , size : 6.6M , date : 2018-08-28    
linux-esx-debuginfo-4.4.152-1.ph1.x86_64.rpm , sha256 : bb6fb4eac5402a248888bb6ffc337654b1cd0bd93220d5d1ddfa0a1f21aae8cc , size : 190M , date : 2018-08-28    
linux-tools-4.4.152-1.ph1.x86_64.rpm , sha256 : abda3fd881d4922fe0821d917b0a8551d9d0491af608ae4e077b3e8c3aa88e7c , size : 826K , date : 2018-08-28    
linux-drivers-gpu-4.4.152-1.ph1.x86_64.rpm , sha256 : 3239ac75c7724a9ee21e25c541c26003343672eccfdb3c798e433b837a594bd1 , size : 1.5M , date : 2018-08-28    
linux-dev-4.4.152-1.ph1.x86_64.rpm , sha256 : 897b3ef943d00489872ff7f4b6c0b5f14196a563e0df5f1ad84ae21e3f71645a , size : 10M , date : 2018-08-28    
linux-esx-4.4.152-1.ph1.x86_64.rpm , sha256 : 1e71e42adc86fa35c9e3c948e794fb150a246746438f5821a854554e3b63d1a9 , size : 7.6M , date : 2018-08-28    
linux-sound-4.4.152-1.ph1.x86_64.rpm , sha256 : 0440ef9b78d5173bc30ea1115cbbe793738661e09d91a2c48cd83da7914be82a , size : 258K , date : 2018-08-28    
linux-esx-devel-4.4.152-1.ph1.x86_64.rpm , sha256 : cc32a84e98c5eb6507b6d4d779b3d627c0522433365128a75fe77fac1b2c7ab4 , size : 9.8M , date : 2018-08-28    
linux-4.4.152-1.ph1.x86_64.rpm , sha256 : 1bd0ee0a4df725783808e236c63c1002d91da08b13124195c5312bffffab0dee , size : 19M , date : 2018-08-28    
linux-debuginfo-4.4.152-1.ph1.x86_64.rpm , sha256 : 54b9a29754de7c7b646017caacd873291ee2449a7940edbfb8008915209f382c , size : 424M , date : 2018-08-28    
linux-esx-docs-4.4.152-1.ph1.x86_64.rpm , sha256 : a3ffef37f2d490dac5fe76d341bde16dea8d813486950b38893ce231be07e621 , size : 6.6M , date : 2018-08-28    
linux-esx-debuginfo-4.4.152-1.ph1.x86_64.rpm , sha256 : bb6fb4eac5402a248888bb6ffc337654b1cd0bd93220d5d1ddfa0a1f21aae8cc , size : 190M , date : 2018-08-28    
linux-esx-4.4.152-1.ph1.x86_64.rpm , sha256 : 1e71e42adc86fa35c9e3c948e794fb150a246746438f5821a854554e3b63d1a9 , size : 7.6M , date : 2018-08-28    
linux-esx-devel-4.4.152-1.ph1.x86_64.rpm , sha256 : cc32a84e98c5eb6507b6d4d779b3d627c0522433365128a75fe77fac1b2c7ab4 , size : 9.8M , date : 2018-08-28    
linux-esx-docs-4.4.152-1.ph1.x86_64.rpm , sha256 : a3ffef37f2d490dac5fe76d341bde16dea8d813486950b38893ce231be07e621 , size : 6.6M , date : 2018-08-28    
