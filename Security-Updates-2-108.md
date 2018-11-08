# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2018-2.0-0108    
Type : Security   
Severity : {'Important', 'Critical'}    
Issued on : 2018-11-08   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'rpm', 'libgd', 'elfutils', 'glib'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
elfutils - ['[CVE-2018-16402](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-16402)']    
glib - ['[CVE-2018-16428](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-16428)']    
### Important    
rpm - ['[CVE-2017-7500](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-7500)']    
libgd - ['[CVE-2018-1000222](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1000222)']    
glib - ['[CVE-2018-16429](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-16429)']    
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
rpm-4.13.0.2-1.ph2.x86_64.rpm , sha256 : eea786849fc307132d8db8b02fc0f79447807984d4433a5dac0300705720e5ae , size : 81K , build_date : Wed, 07 Nov 2018 22:57:37 UTC    
rpm-debuginfo-4.13.0.2-1.ph2.x86_64.rpm , sha256 : 4ce3c47326e509e477d90835a0d3e01e9482e53212e21f5033002ae58a54224d , size : 2.1M , build_date : Wed, 07 Nov 2018 22:57:37 UTC    
python3-rpm-4.13.0.2-1.ph2.x86_64.rpm , sha256 : 9f26719b2cf3fe9ebd8c8d44e1c0d7f426749966e858c2d85403e2fcec4fd81a , size : 77K , build_date : Wed, 07 Nov 2018 22:57:37 UTC    
python-rpm-4.13.0.2-1.ph2.x86_64.rpm , sha256 : bca69536db3bf9a0817273ee6e6aeebb5341035f903f4a36f5cda1ff8675f04f , size : 77K , build_date : Wed, 07 Nov 2018 22:57:37 UTC    
rpm-libs-4.13.0.2-1.ph2.x86_64.rpm , sha256 : 6c05565e9c1d3b254aeadef38135b8cac14fe7f84948025c709074aa0f1043a1 , size : 324K , build_date : Wed, 07 Nov 2018 22:57:37 UTC    
rpm-devel-4.13.0.2-1.ph2.x86_64.rpm , sha256 : 0eb236ce082b5638a953102c1a3ac1ef220e903edfee2326dbb25ea10d7c5cb1 , size : 87K , build_date : Wed, 07 Nov 2018 22:57:37 UTC    
rpm-build-4.13.0.2-1.ph2.x86_64.rpm , sha256 : c8a409bf8e25b8a37fac18d7b021d6b35e1aeaddc233d34f43f47fb1d8ecaf5b , size : 194K , build_date : Wed, 07 Nov 2018 22:57:37 UTC    
rpm-lang-4.13.0.2-1.ph2.x86_64.rpm , sha256 : 278b655014b2a77f503823a8c730888c916cfe1b404e57b757a5f06827139cba , size : 519K , build_date : Wed, 07 Nov 2018 22:57:37 UTC    
libgd-devel-2.2.5-2.ph2.x86_64.rpm , sha256 : 5a7e2d8c98a2aa419f281127a613904b2dd0fdbe2f3897ad8bcec306bfe71998 , size : 38K , build_date : Wed, 07 Nov 2018 23:03:29 UTC    
libgd-2.2.5-2.ph2.x86_64.rpm , sha256 : d3e3a1d0dba1fef82f5b3f95117d6661e87a8602b1edd14284a8282aea618492 , size : 164K , build_date : Wed, 07 Nov 2018 23:03:29 UTC    
libgd-debuginfo-2.2.5-2.ph2.x86_64.rpm , sha256 : 8ddb9458e8ff3478ec179cc7757cc2eee29469645a26d9601da0fdea5efd9c45 , size : 489K , build_date : Wed, 07 Nov 2018 23:03:29 UTC    
elfutils-libelf-0.169-3.ph2.x86_64.rpm , sha256 : b1b148cd021148bc9371954f46dd6346ea07f4878d7580c4ef08eb9e0dd9f112 , size : 78K , build_date : Wed, 07 Nov 2018 22:55:13 UTC    
elfutils-libelf-devel-static-0.169-3.ph2.x86_64.rpm , sha256 : 2003349b15658d26d65eeeb6c69e3fe1034824a1457479435240e50d4591df60 , size : 86K , build_date : Wed, 07 Nov 2018 22:55:13 UTC    
elfutils-libelf-devel-0.169-3.ph2.x86_64.rpm , sha256 : 88ce162c57d9b4559683693bb55b5c25dd71b707d9bbcd3a912aa0abd133cf92 , size : 38K , build_date : Wed, 07 Nov 2018 22:55:13 UTC    
elfutils-debuginfo-0.169-3.ph2.x86_64.rpm , sha256 : 00ca43569fdabfc526e14b45e624e07f91aa505464ed9f0ecbcada97b3125aef , size : 2.8M , build_date : Wed, 07 Nov 2018 22:55:13 UTC    
elfutils-devel-0.169-3.ph2.x86_64.rpm , sha256 : 54314c9cf1baf34171093c8db35ff8e9431dd39b2bab1ad1ecd3495918951af5 , size : 90K , build_date : Wed, 07 Nov 2018 22:55:13 UTC    
elfutils-0.169-3.ph2.x86_64.rpm , sha256 : 1c73f7d8dbffda20f5b17f1395e52c2bd04f19f90953ab5260a5ae16e8f484b6 , size : 667K , build_date : Wed, 07 Nov 2018 22:55:13 UTC    
elfutils-devel-static-0.169-3.ph2.x86_64.rpm , sha256 : ef14e3f78677d5db360a5fc8a61a5b6ca6b0059b92ce3c2b9a3bc2aeaa622531 , size : 199K , build_date : Wed, 07 Nov 2018 22:55:13 UTC    
elfutils-libelf-lang-0.169-3.ph2.x86_64.rpm , sha256 : 03f52f6f0f4a977bfc8b0f955d7c1fb8469ea6ad9de30047be8093256a061323 , size : 261K , build_date : Wed, 07 Nov 2018 22:55:13 UTC    
glib-debuginfo-2.52.1-3.ph2.x86_64.rpm , sha256 : 18eb9dd858c6c877e7d115397a84bd2810523e6dddef9dd421e9b239fe59cb11 , size : 6.1M , build_date : Wed, 07 Nov 2018 23:04:42 UTC    
glib-schemas-2.52.1-3.ph2.x86_64.rpm , sha256 : e63115b7774e83dd07e06ea68fa24c0783ee9ae151a62eb3ee907f831cb88965 , size : 39K , build_date : Wed, 07 Nov 2018 23:04:42 UTC    
glib-2.52.1-3.ph2.x86_64.rpm , sha256 : e3f2e37ec115023f0c69adf123bb9b190c8b4b16981fae7bfdc5a244b1a7af67 , size : 1.3M , build_date : Wed, 07 Nov 2018 23:04:42 UTC    
glib-devel-2.52.1-3.ph2.x86_64.rpm , sha256 : 8e91f104c62e90e7ef8e456436cc9fe40a7c16776b683161cf1a24c8fa51b038 , size : 5.0M , build_date : Wed, 07 Nov 2018 23:04:42 UTC    

