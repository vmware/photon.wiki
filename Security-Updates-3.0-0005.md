# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-3.0-0005    
Type : Security   
Severity : {'Critical'}    
Issued on : 2019-03-19   
Affected Versions : Photon OS 3.0    
   
## Details   
An update of {'glibc', 'python2', 'python3'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
glibc - ['[CVE-2019-9169](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-9169)']    
python2 - ['[CVE-2019-9636](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-9636)']    
python3 - ['[CVE-2019-9636](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-9636)']    
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['glibc'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
python2-devel-2.7.15-4.ph3.x86_64.rpm , sha256 : 99ee7fb7dc032e0975045f259c5d627fed9ab074a1909da3ad499152c7617040 , size : 1.1M , build_date : Sat, 16 Mar 2019 13:48:30 UTC    
python2-debuginfo-2.7.15-4.ph3.x86_64.rpm , sha256 : 4be9909ee384689939f8e803db1aa831740b3d54bb66fc32c51c6e5d15aac54c , size : 6.0M , build_date : Sat, 16 Mar 2019 13:48:30 UTC    
python2-libs-2.7.15-4.ph3.x86_64.rpm , sha256 : 127f5ebc4b7f3659540642935a9dfbafab63ba829fe41c26b04d64035825c36f , size : 5.7M , build_date : Sat, 16 Mar 2019 13:48:30 UTC    
python2-tools-2.7.15-4.ph3.x86_64.rpm , sha256 : bc7e72b017ac13c9717b9fea27378880a5e849a44a77674cd147f6f3a07ae1de , size : 9.3K , build_date : Sat, 16 Mar 2019 13:48:30 UTC    
python2-2.7.15-4.ph3.x86_64.rpm , sha256 : 9b38cc93bb41b6275ac217ed7ca71cb772b1ae0d23ea861ac351eb7c69cb426f , size : 761K , build_date : Sat, 16 Mar 2019 13:48:30 UTC    
python2-test-2.7.15-4.ph3.x86_64.rpm , sha256 : 0af1c39a59fbb6e328acfa34515d1ce9db47c64a41c6cd4d9c315efa72caed74 , size : 2.6M , build_date : Sat, 16 Mar 2019 13:48:30 UTC    
python3-pip-3.7.0-5.ph3.noarch.rpm , sha256 : 907a308b28aa1c37b4f921853f9b4c35173d99277a2645af9b33dd371e40fc28 , size : 1.2M , build_date : Sat, 16 Mar 2019 13:51:40 UTC    
python3-setuptools-3.7.0-5.ph3.noarch.rpm , sha256 : 1dd662c9b55cbf3e2b517fdacffe600ae4dba806af4456d78e714b4561c74d1e , size : 549K , build_date : Sat, 16 Mar 2019 13:51:40 UTC    
python3-devel-3.7.0-5.ph3.x86_64.rpm , sha256 : 4c122799eb0eda3b6431ee73741bdfbaa834fe318928fc8bfeb628ad337c2974 , size : 178K , build_date : Sat, 16 Mar 2019 13:51:40 UTC    
python3-3.7.0-5.ph3.x86_64.rpm , sha256 : e0473e0f920cdefde5269feb696cde0bbdd03cfdbf3a7689393cb33f6665676b , size : 1.1M , build_date : Sat, 16 Mar 2019 13:51:40 UTC    
python3-libs-3.7.0-5.ph3.x86_64.rpm , sha256 : dcd79657274fcbd96a33b8db930829500c41bc7bcb66c524a5990c2eb4b18a68 , size : 7.5M , build_date : Sat, 16 Mar 2019 13:51:40 UTC    
python3-curses-3.7.0-5.ph3.x86_64.rpm , sha256 : 59fa8c31b431698835a397d4d714dd7ab13cb4806445a3f47c8eadff76d34792 , size : 51K , build_date : Sat, 16 Mar 2019 13:51:40 UTC    
python3-tools-3.7.0-5.ph3.x86_64.rpm , sha256 : d15db592344689b9c6f2b7bc1ba470802732bb8ba96b12d02505c9135bf95e0b , size : 172K , build_date : Sat, 16 Mar 2019 13:51:40 UTC    
python3-debuginfo-3.7.0-5.ph3.x86_64.rpm , sha256 : ed4b231bdd462e6913005ca1398bb7618a65ec4f80114def954992208b631d31 , size : 8.7M , build_date : Sat, 16 Mar 2019 13:51:40 UTC    
python3-test-3.7.0-5.ph3.x86_64.rpm , sha256 : d347aca756dac84f6bd2ac52c2630526fde61702dc4d7ebcdb8b99e9bca5b603 , size : 3.6M , build_date : Sat, 16 Mar 2019 13:51:40 UTC    
python3-xml-3.7.0-5.ph3.x86_64.rpm , sha256 : 35ead2e1287efe8f55a6be3f7877a151269d713456a4cda41b1d0b80b2ad9260 , size : 93K , build_date : Sat, 16 Mar 2019 13:51:40 UTC    
glibc-tools-2.28-3.ph3.x86_64.rpm , sha256 : 4d63e12972b7aa9c5f97441fdbf097eefcfcbf98358ea41f259b5dea4f11bd49 , size : 352K , build_date : Sat, 16 Mar 2019 13:45:54 UTC    
glibc-i18n-2.28-3.ph3.x86_64.rpm , sha256 : 272040a8f317d7186b8759431a24196c9629d3eb74506be8e849c524485dc2b0 , size : 4.5M , build_date : Sat, 16 Mar 2019 13:45:54 UTC    
glibc-devel-2.28-3.ph3.x86_64.rpm , sha256 : 70799e66a8a5cfeb03cc927327bd60a5183d6a199e80020fef18a31a54442bdb , size : 3.0M , build_date : Sat, 16 Mar 2019 13:45:54 UTC    
glibc-iconv-2.28-3.ph3.x86_64.rpm , sha256 : b8494ffe501374401ba5dd13236a29fa67de470cd31b00d5814454d75d418b93 , size : 2.7M , build_date : Sat, 16 Mar 2019 13:45:54 UTC    
glibc-nscd-2.28-3.ph3.x86_64.rpm , sha256 : c1ae80e17ca557914ec461f370f688a53edadea136a9566ac4e5df23f8ea758b , size : 78K , build_date : Sat, 16 Mar 2019 13:45:54 UTC    
glibc-debuginfo-2.28-3.ph3.x86_64.rpm , sha256 : 6ffce9e1305cb39a1ffc4553caf76025e2640f2d4f8f818c1e65865578a05c96 , size : 24M , build_date : Sat, 16 Mar 2019 13:45:54 UTC    
glibc-2.28-3.ph3.x86_64.rpm , sha256 : 5ac6055ab40dc8061a42ae2640512460cd88d8f571fb6d784c4226d949e4448c , size : 3.8M , build_date : Sat, 16 Mar 2019 13:45:54 UTC    
glibc-lang-2.28-3.ph3.x86_64.rpm , sha256 : efb226a6cd997ec8d763ece6ae15faba12fbaaf78a897004f1dea8ad910212c5 , size : 1.4M , build_date : Sat, 16 Mar 2019 13:45:54 UTC    

