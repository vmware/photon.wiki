# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2018-2.0-0039    
Type : Security   
Severity : {'Low', 'Important', 'Moderate', 'Critical'}    
Issued on : 2018-04-27     
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'openjdk8', 'httpd', 'librelp', 'zsh', 'libvirt', 'libtiff'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
librelp - ['[CVE-2018-1000140](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1000140)']    
### Important    
openjdk8 - ['[CVE-2018-2826](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2826)', '[CVE-2018-2825](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2825)', '[CVE-2018-2794](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2794)', '[CVE-2018-2811](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2811)', '[CVE-2018-2814](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2814)']    
zsh - ['[CVE-2018-1083](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1083)']    
httpd - ['[CVE-2018-1303](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1303)']    
libvirt - ['[CVE-2018-1064](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1064)']    
### Moderate    
libtiff - ['[CVE-2018-5784](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-5784)']   
### Low   
openjdk8 - ['[CVE-2018-2799](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2799)', '[CVE-2018-2796](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2796)', '[CVE-2018-2798](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2798)', '[CVE-2018-2797](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2797)', '[CVE-2018-2815](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2815)', '[CVE-2018-2795](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2795)']   
libtiff - ['[CVE-2017-11613](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-11613)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
openjdk8-sample-1.8.0.172-1.ph2.x86_64.rpm , sha256 : ed5d022e24a2e23534fbf8a84334c769383529a3236beed43f7990579e84fb77 , size : 457K , date : 2018-04-27    
openjdk8-debuginfo-1.8.0.172-1.ph2.x86_64.rpm , sha256 : 3a5727d77dfb7c86168fb9b3f6d4a41475f9aa6dc1e4efa98105d4392981ab96 , size : 2.3M , date : 2018-04-27    
openjdk8-src-1.8.0.172-1.ph2.x86_64.rpm , sha256 : 19add5ab0cbf3f210cb7675187088f1f7247107325b1250ad6256ed15ed58e2e , size : 22M , date : 2018-04-27    
openjdk8-1.8.0.172-1.ph2.x86_64.rpm , sha256 : 08c4da702aca1f525193cb5b05b5509f49f8b97e8303d7613f79164bb3de2e9c , size : 12M , date : 2018-04-27    
openjdk8-doc-1.8.0.172-1.ph2.x86_64.rpm , sha256 : 8943af1eedf886012d2fa6fb43cf2e48ba41b6f2baabf75c53e51b1a36f0cedc , size : 2.4M , date : 2018-04-27    
httpd-2.4.33-1.ph2.x86_64.rpm , sha256 : 571d0007e2e21a4a655009fd7785e0978070fbedfeb26262f2c78692adc07d29 , size : 1.9M , date : 2018-04-27    
httpd-devel-2.4.33-1.ph2.x86_64.rpm , sha256 : 11a61a36418cf639ecb2b17f469a6a5c5c75bd7e5eec832bd8ebb337b8d1e0ef , size : 189K , date : 2018-04-27    
httpd-tools-2.4.33-1.ph2.x86_64.rpm , sha256 : 1597d3ae1744b27fdd746a5a9d4d52c2ffa6648ad27b82705b006482a0b2acff , size : 18K , date : 2018-04-27    
httpd-docs-2.4.33-1.ph2.x86_64.rpm , sha256 : 4d0e16416af4c691d3eda2472c0858ea9c4dadc110996a9969189cf67bb3e5a8 , size : 5.3M , date : 2018-04-27    
httpd-debuginfo-2.4.33-1.ph2.x86_64.rpm , sha256 : 4fe71eb468480a9f6fb35e3096fce410865bbd21b5de519ccd4aba79ba2beb87 , size : 5.2M , date : 2018-04-27    
librelp-debuginfo-1.2.13-2.ph2.x86_64.rpm , sha256 : 72a708349bc107fa85c3f0675e5c75a7dd81062e3ea533e7f42d2998090ef705 , size : 157K , date : 2018-04-27    
librelp-devel-1.2.13-2.ph2.x86_64.rpm , sha256 : 47d041e9da10c34d7d502a902123529af7ab94a240b5926c162e469ede9868fd , size : 12K , date : 2018-04-27    
librelp-1.2.13-2.ph2.x86_64.rpm , sha256 : bcf4227802e9e0984109cacf3c99cc213e65ca6909ed953d6a68eb0c239b5a02 , size : 76K , date : 2018-04-27    
zsh-5.3.1-7.ph2.x86_64.rpm , sha256 : 119572f3d70d64bc440615445a75d92be0d4afd423ae9b702497067e0580f13c , size : 3.0M , date : 2018-04-27    
zsh-html-5.3.1-7.ph2.x86_64.rpm , sha256 : 1e9a0acc1019d1f99df6ac17cafc802458de33c099cb723e28168ab3173d1d13 , size : 580K , date : 2018-04-27    
zsh-debuginfo-5.3.1-7.ph2.x86_64.rpm , sha256 : ab417fcda1e96b78a2e631e87df466a615cbb53618f7753b7000f7fdc41a0650 , size : 1.9M , date : 2018-04-27    
libvirt-docs-3.2.0-5.ph2.x86_64.rpm , sha256 : 595345eb237737e9d20b09eda958f85c3451685d26e67cb97ee84afd58ee1cf3 , size : 6.3M , date : 2018-04-27    
libvirt-3.2.0-5.ph2.x86_64.rpm , sha256 : 5c182ddee77aab5d957483f6a963721da28b9442e0f9160bebebed2efee42178 , size : 5.4M , date : 2018-04-27    
libvirt-devel-3.2.0-5.ph2.x86_64.rpm , sha256 : ac99ff83a4a52f5be7c801e56c288cff3135c3d4637cffb765e7c91d0ac23ef2 , size : 203K , date : 2018-04-27    
libvirt-debuginfo-3.2.0-5.ph2.x86_64.rpm , sha256 : 58f5c825eefbdb1b451914555afa5524cdacffe9cc32b218d04a1fceccf9d3b1 , size : 18M , date : 2018-04-27    
libtiff-4.0.9-4.ph2.x86_64.rpm , sha256 : d0c3f314c1f8b3b846898ff52b0362de79c0d04596064a26a3b82a0bfb6432c7 , size : 454K , date : 2018-04-27    
libtiff-debuginfo-4.0.9-4.ph2.x86_64.rpm , sha256 : e1b6c65109535e215b447dc4bbed59851b75b348b2aeb6fbd0d00179bb6a6c97 , size : 1.2M , date : 2018-04-27    
libtiff-devel-4.0.9-4.ph2.x86_64.rpm , sha256 : 147b987f8533fe1b22426056ed395bceda2094195470665643195bf10f38455b , size : 549K , date : 2018-04-27    

