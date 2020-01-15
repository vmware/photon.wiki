# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-2.0-0196    
Type : Security    
Severity : {'Critical', 'Important'}    
Issued on : 2019-12-20    
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'libmspack', 'git', 'oniguruma', 'ruby', 'libssh2', 'libxslt'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
oniguruma - ['[CVE-2019-19012](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19012)', '[CVE-2019-19203](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19203)', '[CVE-2019-19204](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19204)']    
ruby - ['[CVE-2019-15845](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15845)', '[CVE-2019-16255](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-16255)']    
git - ['[CVE-2019-19604](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19604)']    
### Important    
libmspack - ['[CVE-2018-14681](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-14681)', '[CVE-2018-14682](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-14682)']    
oniguruma - ['[CVE-2019-13225](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-13225)', '[CVE-2019-16163](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-16163)', '[CVE-2019-19246](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19246)']    
libssh2 - ['[CVE-2019-17498](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-17498)']    
ruby - ['[CVE-2019-16201](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-16201)']    
libxslt - ['[CVE-2019-5815](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-5815)']    
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
libmspack-devel-0.7.1alpha-1.ph2.x86_64.rpm , sha256 : be83c0735efedc411ca4ea3901b542bfe5fe8063927c96e376760cccaa298b81 , size : 68K , build_date : Fri, 20 Dec 2019 02:51:13 UTC    
libmspack-0.7.1alpha-1.ph2.x86_64.rpm , sha256 : 2fe94ff984f9b6b2fa9b8fb6e7e7666695a81749a90fd56e550eda8faba0f33b , size : 60K , build_date : Fri, 20 Dec 2019 02:51:13 UTC    
libmspack-0.7.1alpha-1.ph2.src.rpm , sha256 : 54fd545ec96ca3b8ad8d5469499d9509ef2bae4219db5b7afdee18e947cf4fb5 , size : 484K , build_date : Fri, 20 Dec 2019 02:51:13 UTC    
libmspack-debuginfo-0.7.1alpha-1.ph2.x86_64.rpm , sha256 : 3408235095755e0b66fff12b742010fdc0a40f21371a0cba20050744a0a579bb , size : 194K , build_date : Fri, 20 Dec 2019 02:51:13 UTC    
git-lang-2.23.1-1.ph2.x86_64.rpm , sha256 : 7028eddd379735b7242d956bcbb9c36d1133419dbad4701c362f0a218a9a3a8f , size : 2.0M , build_date : Fri, 20 Dec 2019 02:53:23 UTC    
git-2.23.1-1.ph2.x86_64.rpm , sha256 : 9f1c570814628a5a03eea59bb6790071eb16fa23e77244f71dab64d5418f999a , size : 12M , build_date : Fri, 20 Dec 2019 02:53:23 UTC    
git-2.23.1-1.ph2.src.rpm , sha256 : c873cde3595791e62e4062350cead48f8c1c772b2fd4b750988f1314eab182d9 , size : 5.5M , build_date : Fri, 20 Dec 2019 02:53:23 UTC    
git-debuginfo-2.23.1-1.ph2.x86_64.rpm , sha256 : 6394675c61d997bf5371472f98792d6dd8a5d362f79883f0a63cf0a13da59fd4 , size : 42M , build_date : Fri, 20 Dec 2019 02:53:23 UTC    
oniguruma-6.9.3-1.ph2.x86_64.rpm , sha256 : a17c05bd728172e4c1a82c1b79406ebb34f7c6e5299fcc062b34b8aa63e7cbd2 , size : 223K , build_date : Fri, 20 Dec 2019 02:51:11 UTC    
oniguruma-6.9.3-1.ph2.src.rpm , sha256 : 1fd01286fc76905501dcb9f2c56c2723208c39bc8fc17495676a1a771c5a0646 , size : 882K , build_date : Fri, 20 Dec 2019 02:51:11 UTC    
oniguruma-debuginfo-6.9.3-1.ph2.x86_64.rpm , sha256 : b94b9ce10a575ed28e3e773a26895dd26da3540aa800b510474842daf6c44612 , size : 617K , build_date : Fri, 20 Dec 2019 02:51:11 UTC    
ruby-2.5.7-1.ph2.x86_64.rpm , sha256 : fe7c983353643b30b9bb4b5f716b3efb5a58b51a3b3070c609ab8641bb461d53 , size : 9.4M , build_date : Fri, 20 Dec 2019 02:55:47 UTC    
ruby-2.5.7-1.ph2.src.rpm , sha256 : 349b517941bca3d88805bdf5c0ea8797dcad49db7c2c6053ade1b5d2f6c43ae9 , size : 13M , build_date : Fri, 20 Dec 2019 02:55:47 UTC    
ruby-debuginfo-2.5.7-1.ph2.x86_64.rpm , sha256 : 7f22222f9211837f94f7f3434c5b2254bff91adce71e4d719e66456cf5e3ea1e , size : 12M , build_date : Fri, 20 Dec 2019 02:55:47 UTC    
libssh2-devel-1.9.0-2.ph2.x86_64.rpm , sha256 : 4a97108ee12a4b4b091d7ff76c0d69119a59eb694c6a260f8f4af851384c080f , size : 132K , build_date : Fri, 20 Dec 2019 02:51:31 UTC    
libssh2-1.9.0-2.ph2.x86_64.rpm , sha256 : 139ab6ede23c639569892f87002b72dbd29cd2bca260a5ab59cffb6177e4b8f2 , size : 114K , build_date : Fri, 20 Dec 2019 02:51:31 UTC    
libssh2-1.9.0-2.ph2.src.rpm , sha256 : f6761938c84745bd7b378e5f7812a440105a1ff87d67109025817e76a699ff51 , size : 876K , build_date : Fri, 20 Dec 2019 02:51:31 UTC    
libssh2-debuginfo-1.9.0-2.ph2.x86_64.rpm , sha256 : b0a754c3fd4592b7fa1da7a24adb5d09a585e29e0ace1cd28032cb036caa09e6 , size : 500K , build_date : Fri, 20 Dec 2019 02:51:31 UTC    
libxslt-1.1.29-8.ph2.x86_64.rpm , sha256 : 9f55a5630d2c4af1c13dc3dbc46a1b759ecfa66c8ec5898d175b0ca68396b895 , size : 176K , build_date : Fri, 20 Dec 2019 02:51:36 UTC    
libxslt-devel-1.1.29-8.ph2.x86_64.rpm , sha256 : 03e93973ee84b28645f6eb782688b12e4440f6383fee4bc2ac0169c8db9d861d , size : 338K , build_date : Fri, 20 Dec 2019 02:51:36 UTC    
libxslt-1.1.29-8.ph2.src.rpm , sha256 : 47103e7b75214310a8f305cd14e79cd933e6adf74e1604b49fc9a51fe53d10fd , size : 3.3M , build_date : Fri, 20 Dec 2019 02:51:36 UTC    
libxslt-debuginfo-1.1.29-8.ph2.x86_64.rpm , sha256 : d72f87bf958b36d5c95a03a2f725acae64058d95b5106243866168edeeb829c5 , size : 693K , build_date : Fri, 20 Dec 2019 02:51:36 UTC    
