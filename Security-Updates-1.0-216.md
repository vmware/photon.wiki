# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-1.0-0216    
Type : Security   
Severity : {'Moderate', 'Critical', 'Important'}    
Issued on : 2019-03-15   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'python2', 'curl', 'python3', 'gettext', 'libarchive'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
python2 - ['[CVE-2019-9636](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-9636)']    
gettext - ['[CVE-2018-18751](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-18751)']    
python3 - ['[CVE-2019-9636](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-9636)']    
### Important    
libarchive - ['[CVE-2018-1000877](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1000877)', '[CVE-2018-1000878](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1000878)']    
### Moderate    
curl - ['[CVE-2018-16890](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-16890)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
python2-tools-2.7.15-4.ph1.x86_64.rpm , sha256 : 9623a4385bfd645c5a1d0b231c4e7ee19d0a3607e1b5159aae8cc656a29bfdc5 , size : 15K , build_date : Fri, 15 Mar 2019 00:33:34 UTC    
python2-devel-2.7.15-4.ph1.x86_64.rpm , sha256 : 173f1ef88be4909f2e1bb0d43e33cd4981cff5a8e76ce9b5855cad75284d7a0c , size : 1.1M , build_date : Fri, 15 Mar 2019 00:33:34 UTC    
python2-libs-2.7.15-4.ph1.x86_64.rpm , sha256 : ac7947a789c2f55f04e8fefd6a540b2459d7db302583e009b00491a3ef891d90 , size : 5.6M , build_date : Fri, 15 Mar 2019 00:33:34 UTC    
python2-debuginfo-2.7.15-4.ph1.x86_64.rpm , sha256 : d10c685be0252cb281db53aca139df9bb1221c85417f6ed5077173c978d2c504 , size : 5.4M , build_date : Fri, 15 Mar 2019 00:33:34 UTC    
python2-2.7.15-4.ph1.x86_64.rpm , sha256 : 73a2c5d8dacf9a88c8f931ef95f3a9954d79bb13c0315a19cf364ee7a0efce79 , size : 773K , build_date : Fri, 15 Mar 2019 00:33:34 UTC    
curl-debuginfo-7.59.0-7.ph1.x86_64.rpm , sha256 : 769ddfb0edae50838f7d6d91ed696096e4b90dfc5e5a3918a4545d0250f67f8a , size : 35K , build_date : Fri, 15 Mar 2019 00:35:53 UTC    
curl-7.59.0-7.ph1.x86_64.rpm , sha256 : 670879aadd6fb04f5835e01dcb9f03c7839f9b85074d30c5bb4bcfaffc8b56fa , size : 1.1M , build_date : Fri, 15 Mar 2019 00:35:53 UTC    
python3-debuginfo-3.5.6-4.ph1.x86_64.rpm , sha256 : 66bb9d12409951b93a3bc68d5f082b892ba159920829895a7b962b75e1bcd1c1 , size : 7.2M , build_date : Fri, 15 Mar 2019 00:33:47 UTC    
python3-tools-3.5.6-4.ph1.x86_64.rpm , sha256 : 1a0e37104660fac5e94c2c32e2cd09b986faf590e62081032eacffe0a388d1f8 , size : 166K , build_date : Fri, 15 Mar 2019 00:33:47 UTC    
python3-3.5.6-4.ph1.x86_64.rpm , sha256 : e41bb4121eb078dc78bfea3f72ab0189817ec3ba0a3fec730ba4beda9bcfa9bd , size : 1.1M , build_date : Fri, 15 Mar 2019 00:33:47 UTC    
python3-devel-3.5.6-4.ph1.x86_64.rpm , sha256 : be3da860c438f7e2dac97b3b0be5b0c453ffc2b04494ae984488f6a4be5dfcf4 , size : 156K , build_date : Fri, 15 Mar 2019 00:33:47 UTC    
python3-libs-3.5.6-4.ph1.x86_64.rpm , sha256 : 591e5a86f7de06c5a29eb2555d95af5e0c6b908d0155983278bbe0da16ef308d , size : 9.8M , build_date : Fri, 15 Mar 2019 00:33:47 UTC    
gettext-0.19.5.1-4.ph1.x86_64.rpm , sha256 : 57562fea3f66793b103a05263d0295303bdc80cfc5c0d4bf6f40c64f7a39834c , size : 3.6M , build_date : Fri, 15 Mar 2019 00:34:07 UTC    
gettext-debuginfo-0.19.5.1-4.ph1.x86_64.rpm , sha256 : 412b6f5696dae53685aeab8e7e89586800bfbb5fe516d236538952596b6e793a , size : 4.3M , build_date : Fri, 15 Mar 2019 00:34:07 UTC    
libarchive-devel-3.3.1-2.ph1.x86_64.rpm , sha256 : 4c47d605ff66aa8f829b8b042db368c99b62f0bb077abc301a106bb0d7bb4ca4 , size : 565K , build_date : Fri, 15 Mar 2019 00:35:46 UTC    
libarchive-3.3.1-2.ph1.x86_64.rpm , sha256 : 92f9fc5a27b1cc466eae7161a8f52bf0815c668339d7d1b734c117d92063c820 , size : 1.1M , build_date : Fri, 15 Mar 2019 00:35:46 UTC    
libarchive-debuginfo-3.3.1-2.ph1.x86_64.rpm , sha256 : e3726115a7d0fd8a827a3dc7bdaec47d26013198210e1edaf02666a27251b1f9 , size : 3.0M , build_date : Fri, 15 Mar 2019 00:35:46 UTC    

