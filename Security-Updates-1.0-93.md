# [Critical] Photon OS Security Update
## Summary
Advisory ID : PHSA-2017-1.0-0093     
Type : Security      
Severity : {'Important', 'Moderate', 'Critical'}     
Issued on : 2017-12-18    
Affected Versions : Photon OS 1.0     

## Details
An update of {'linux', 'krb5', 'subversion', 'apr', 'ncurses'} packages of Photon OS has been released.

## Affected Packages:
### Critical
krb5 - ['[CVE-2017-15088](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-15088)']    
### Important
apr - ['[CVE-2017-12613](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-12613)']     
linux - ['[CVE-2017-16939](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-16939)', '[CVE-2017-1000405](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-1000405)']    
ncurses - ['[CVE-2017-16879](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-16879)']     
### Moderate
subversion - ['[CVE-2016-8734](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2016-8734)']   
   ## Solution
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux'] after updating, a reboot is required for taking effect.     
## Updated Packages Information
linux-api-headers-4.4.104-1.ph1.noarch.rpm , sha256 : a3fb0abfc8a75c99d32ac5c9f87ffece4a01969a64c5032c150ad2b3a1fdd9a4 , size : 1.1M , date : 2017-12-18     
linux-debuginfo-4.4.104-1.ph1.x86_64.rpm , sha256 : ce5f88ee68264478fbf5137060b83beb5438a59d3e4aab6c81780af3e082ebed , size : 350M , date : 2017-12-18     
linux-drivers-gpu-4.4.104-1.ph1.x86_64.rpm , sha256 : b2b52fa23b39cd123ee55e96b17d9bc2cf3c53265113be716a5ab25802b700ab , size : 1.4M , date : 2017-12-18      
linux-4.4.104-1.ph1.x86_64.rpm , sha256 : cab61eccd677e198824c372f063a2d1b3e74ea4403ceeea528d236e265455bfd , size : 18M , date : 2017-12-18       
linux-sound-4.4.104-1.ph1.x86_64.rpm , sha256 : 041811b73c661630ee98092623fdfe17140eadd663438c296c66e0d63d78b52e , size : 253K , date : 2017-12-18      
linux-esx-4.4.104-1.ph1.x86_64.rpm , sha256 : 53d2f09397e4c0b312ae15081fb3cb050111d4a6ac3b60d667fe815d5ea7d43a , size : 7.5M , date : 2017-12-18    
linux-docs-4.4.104-1.ph1.x86_64.rpm , sha256 : 3f143adaaa28cc29b15944c7ae6bd9f8683a90dd65bf00fc6838999a429b91d8 , size : 6.6M , date : 2017-12-18   
linux-esx-debuginfo-4.4.104-1.ph1.x86_64.rpm , sha256 : e40135c9ebbde58db101a3fb52b2316a78ce4ec7408ca4492716884ad13fa03d , size : 159M , date : 2017-12-18    
linux-esx-devel-4.4.104-1.ph1.x86_64.rpm , sha256 : 5f24a2cc23aa4f5ec6d1bcedcd9113913963590567ad8e668dacb5b630b2a116 , size : 9.7M , date : 2017-12-18      
linux-esx-docs-4.4.104-1.ph1.x86_64.rpm , sha256 : 8c4aa89e7590926b0febe0f970b7255e518dedae5f403f34b2946d8cc4c23ee9 , size : 6.6M , date : 2017-12-18     
linux-dev-4.4.104-1.ph1.x86_64.rpm , sha256 : 6ba569c177117c4fca8efc89b223d93431cd2dc0daf0863bf68e1f96dd6121f3 , size : 9.9M , date : 2017-12-18     
linux-tools-4.4.104-1.ph1.x86_64.rpm , sha256 : 84307b33ed29879c908b1ac8ac1870511774c5e1b24d3809059876e35222c0f3 , size : 761K , date : 2017-12-18     
linux-oprofile-4.4.104-1.ph1.x86_64.rpm , sha256 : f55b3dfa8b83dad94bb48098289d4291d4944cee4a16b33b23d5037c22df71b1 , size : 40K , date : 2017-12-18   
krb5-1.16-1.ph1.x86_64.rpm , sha256 : 50edef4bcfb5f8d0a20077af47cfb7e47c09eb8b70d37ce7b258adb0259c8620 , size : 1.6M , date : 2017-12-18     
krb5-debuginfo-1.16-1.ph1.x86_64.rpm , sha256 : a4f19e0fcd7cfc44bf4d45c212eb7b337d1cd80105378ac8b405be6f53b0f50d , size : 4.7M , date : 2017-12-18     
subversion-1.9.4-4.ph1.x86_64.rpm , sha256 : 9878418fbf6d04f3426822934151f97c5464d50b6832cb7cadcd6cc64e7e888d , size : 2.7M , date : 2017-12-18   
subversion-debuginfo-1.9.4-4.ph1.x86_64.rpm , sha256 : 06e861881eb7a90e10514f8478d58f48bb9b5b618d2e4b6d46e1eb3f4ec405a0 , size : 7.4M , date : 2017-12-18   
subversion-devel-1.9.4-4.ph1.x86_64.rpm , sha256 : 0261761867b02e55e07c9ae251e91be0df706d53c43b515ee04b6b7ee63d1af3 , size : 352K , date : 2017-12-18    
apr-debuginfo-1.5.2-7.ph1.x86_64.rpm , sha256 : 01157760be3a823452f02ff360f26af09ff0eb4be25eee6967ecf029b1371452 , size : 514K , date : 2017-12-18    
apr-1.5.2-7.ph1.x86_64.rpm , sha256 : d11e472ef0a0ef2202ccc38062700566e3a56c19fc77661a45945265b5a47339 , size : 189K , date : 2017-12-18    
apr-devel-1.5.2-7.ph1.x86_64.rpm , sha256 : 372f0f2f12812e17c96f1e524fb546908bde9faa76a7e2265ee3c41a78f58424 , size : 219K , date : 2017-12-18    
ncurses-6.0-8.ph1.x86_64.rpm , sha256 : 6ea5f00803d2145f998cd8ca673485e0b1b3bb4d5bb410859d18834b3480d376 , size : 2.1M , date : 2017-12-18     
ncurses-debuginfo-6.0-8.ph1.x86_64.rpm , sha256 : a01253371b62279899f48093d08e339e82c3d5188b0679b181e7e1df8d81769e , size : 69K , date : 2017-12-18   
ncurses-compat-6.0-8.ph1.x86_64.rpm , sha256 : 8805c35106fc1846259ce23abc001d1b8125f868436f9f4c1fc1e4738b82aa48 , size : 242K , date : 2017-12-18    
ncurses-devel-6.0-8.ph1.x86_64.rpm , sha256 : 2972ca49fb741f243e6275f3742a7349802e242acdf25ea4ca5ffe0af7bb7c23 , size : 406K , date : 2017-12-18      
