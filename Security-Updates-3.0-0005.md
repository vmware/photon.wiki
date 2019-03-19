# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-3.0-0005    
Type : Security   
Severity : {'Critical'}    
Issued on : 2019-03-18   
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
glibc-tools-2.28-3.ph3.x86_64.rpm , sha256 : 36f25ffa6db9bddb91594a2d2449b402acc0ce5c973c309232c7d06dfe44627f , size : 352K , build_date : Thu, 14 Mar 2019 23:33:54 UTC    
glibc-i18n-2.28-3.ph3.x86_64.rpm , sha256 : be09cc79232a06e7e403e2fe4aa45a7b26adb8f2ac6f8335034327ded3fc8ef2 , size : 4.5M , build_date : Thu, 14 Mar 2019 23:33:54 UTC    
glibc-devel-2.28-3.ph3.x86_64.rpm , sha256 : 6fe9770fa106c1237c912bfe9d80a324bbeb924dc0b7d4a13cb67c05329d0b87 , size : 3.0M , build_date : Thu, 14 Mar 2019 23:33:54 UTC    
glibc-iconv-2.28-3.ph3.x86_64.rpm , sha256 : 9af326fe89e97b91fd07a3b004253e8105480ba404ce1d86e9d54c713aeb252e , size : 2.7M , build_date : Thu, 14 Mar 2019 23:33:54 UTC    
glibc-nscd-2.28-3.ph3.x86_64.rpm , sha256 : 234239a5e9b48a48e586e13497e1a02bcad4949b5869435904c7d174527c8a4e , size : 78K , build_date : Thu, 14 Mar 2019 23:33:54 UTC    
glibc-debuginfo-2.28-3.ph3.x86_64.rpm , sha256 : 79faf5abce46c663fa049387b554c494f87101518741692ef38e334ecd5d2981 , size : 24M , build_date : Thu, 14 Mar 2019 23:33:54 UTC    
glibc-2.28-3.ph3.x86_64.rpm , sha256 : dd0ffc5dbb1da58bc50c34fa22b34710b0bf6c5643926ef4f2e77a63e44d545d , size : 3.8M , build_date : Thu, 14 Mar 2019 23:33:54 UTC    
glibc-lang-2.28-3.ph3.x86_64.rpm , sha256 : f5de94f4cff0f15594fea0f117acbb9ab92edd885ddf1829a77b13f1d1aca7fa , size : 1.4M , build_date : Thu, 14 Mar 2019 23:33:54 UTC    
python2-devel-2.7.15-4.ph3.x86_64.rpm , sha256 : 17e7119d2ac351b7f9114fbae35542b94ee82cad99a05e3dbd084bdabe7e0a4c , size : 1.1M , build_date : Thu, 14 Mar 2019 23:36:30 UTC    
python2-debuginfo-2.7.15-4.ph3.x86_64.rpm , sha256 : 1d6c84e1ef84a94975f3554452a794c233f62927bbcc9b7e9ca3e53a8f1df1fc , size : 6.0M , build_date : Thu, 14 Mar 2019 23:36:30 UTC    
python2-libs-2.7.15-4.ph3.x86_64.rpm , sha256 : c6c3cabffb4cb540979bad2ac5bd96038e24a9a1c9678f41c2baa74748668588 , size : 5.7M , build_date : Thu, 14 Mar 2019 23:36:30 UTC    
python2-tools-2.7.15-4.ph3.x86_64.rpm , sha256 : d366af5a1c2ceab75ff055024e974b2d6d3f1dce069219e99e2c865674ed36f3 , size : 9.3K , build_date : Thu, 14 Mar 2019 23:36:30 UTC    
python2-2.7.15-4.ph3.x86_64.rpm , sha256 : c339c9831ffa1c87e6ddc110c6a6a77481789428a0e966434a149afca18da2c2 , size : 761K , build_date : Thu, 14 Mar 2019 23:36:30 UTC    
python2-test-2.7.15-4.ph3.x86_64.rpm , sha256 : 67d6cf56badc430bb11bf04e8039464b85af8b545058e0479feb4bace37ee690 , size : 2.6M , build_date : Thu, 14 Mar 2019 23:36:30 UTC    
python3-pip-3.7.0-5.ph3.noarch.rpm , sha256 : a4c08de6a59e36382630a569f0eb09959646a6cd879d43b20bf54d10ea04b70c , size : 1.2M , build_date : Thu, 14 Mar 2019 23:39:39 UTC    
python3-setuptools-3.7.0-5.ph3.noarch.rpm , sha256 : e5fcb8f8498aef2f1ea702bf74f1d89927633ea3c9987394bd2a4d231ed3f31e , size : 549K , build_date : Thu, 14 Mar 2019 23:39:39 UTC    
python3-devel-3.7.0-5.ph3.x86_64.rpm , sha256 : 7d5eb5204fc7bc6d97d3dd436e4274c488d84a4b9928b612537f2f1d9a3f2c92 , size : 178K , build_date : Thu, 14 Mar 2019 23:39:39 UTC    
python3-3.7.0-5.ph3.x86_64.rpm , sha256 : 6915fa6ae34ac01e9f22502cae13d8a031332cc1c55c6c2e67bbb0cd37470c3a , size : 1.1M , build_date : Thu, 14 Mar 2019 23:39:39 UTC    
python3-libs-3.7.0-5.ph3.x86_64.rpm , sha256 : 313b1bcd3c9b3e90935e8990520ffe8ffb9f1c16d165ccc12342f7aaabb1b667 , size : 7.5M , build_date : Thu, 14 Mar 2019 23:39:39 UTC    
python3-curses-3.7.0-5.ph3.x86_64.rpm , sha256 : f16598bbad58ea5c1bfb33aeb2fdb8044ef26b26e7076a8115aa79887a05d146 , size : 51K , build_date : Thu, 14 Mar 2019 23:39:39 UTC    
python3-tools-3.7.0-5.ph3.x86_64.rpm , sha256 : b0e7b70dd28e728b8342bf1ee91153ae003dbd4d2b240cc40f48e253f5059c90 , size : 172K , build_date : Thu, 14 Mar 2019 23:39:39 UTC    
python3-debuginfo-3.7.0-5.ph3.x86_64.rpm , sha256 : d8dec688fdd3b878cc16e59b272f058d311cf5ecbd6ac3e180754e7f65578f3e , size : 8.7M , build_date : Thu, 14 Mar 2019 23:39:39 UTC    
python3-test-3.7.0-5.ph3.x86_64.rpm , sha256 : 23870f234fcb2442cb637280297338f50eac4facabe1b8a2bc32ad5e25b96c6a , size : 3.6M , build_date : Thu, 14 Mar 2019 23:39:39 UTC    
python3-xml-3.7.0-5.ph3.x86_64.rpm , sha256 : cf47b68cf6553dac8b669bf1b36928d1f56d425ef3ebcd9af1678e436685deb0 , size : 93K , build_date : Thu, 14 Mar 2019 23:39:39 UTC    

