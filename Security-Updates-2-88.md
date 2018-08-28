# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2018-2.0-0088    
Type : Security   
Severity : {'Critical', 'Low'}    
Issued on : 2018-08-28   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'linux-aws', 'linux-secure', 'linux-esx', 'linux', 'ntp'} packages of Photon OS has been released.   
This kernel update mitigates the vulnerability CVE-2018-3620 commonly referred as **L1 terminal fault (L1TF).**   

## Affected Packages:    
### Critical    
ntp - ['[CVE-2018-12327](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-12327)']    
### Low   
linux - ['[CVE-2018-3620](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-3620)']   
linux-secure - ['[CVE-2018-3620](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-3620)']   
linux-esx - ['[CVE-2018-3620](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-3620)']   
linux-aws - ['[CVE-2018-3620](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-3620)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux-aws', 'linux-secure', 'linux-esx', 'linux'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-aws-devel-4.9.124-1.ph2.x86_64.rpm , sha256 : 425af02f479dfc60a96378efedc38203a1c1d8f9dca6fd584c07bf6093f8703e , size : 11M , date : 2018-08-28    
linux-aws-oprofile-4.9.124-1.ph2.x86_64.rpm , sha256 : db1e6c6b934bae6a7b5b81c2026e28f09b65da4225d422e8afc10bc3faa2a266 , size : 33K , date : 2018-08-28    
linux-aws-docs-4.9.124-1.ph2.x86_64.rpm , sha256 : c4af5753bcd72e786e6cc6868d5b66c446382131bf56074eed33a378484d8445 , size : 7.3M , date : 2018-08-28    
linux-aws-tools-4.9.124-1.ph2.x86_64.rpm , sha256 : 2ecddcc85bbc3aaa18ae96a4e48aa08b44c7afe11e55f517b2fad967319c0ac7 , size : 8.2M , date : 2018-08-28    
linux-aws-sound-4.9.124-1.ph2.x86_64.rpm , sha256 : 9fec392238925d0120e49e6e4a85aa27bd50031ec13c6c7f572f7d232492a5f6 , size : 260K , date : 2018-08-28    
linux-aws-4.9.124-1.ph2.x86_64.rpm , sha256 : 91d27116faeac059e8f2afd461b076ea74b3fe23635db557da660acd08cfef17 , size : 17M , date : 2018-08-28    
linux-aws-debuginfo-4.9.124-1.ph2.x86_64.rpm , sha256 : 4738c4963d790524ae8fb0c4a68d72e5d0117e64e611768e09d8efc75aa73585 , size : 463M , date : 2018-08-28    
linux-aws-drivers-gpu-4.9.124-1.ph2.x86_64.rpm , sha256 : a05eeacb9aceee02514df7f173b7291970fca6b91f6b77bc3093e103e24b9207 , size : 1.5M , date : 2018-08-28    
linux-secure-4.9.124-1.ph2.x86_64.rpm , sha256 : 84c4714e5970d46502f1f5e971d37da3dc5cb074c4c3e05f3722d2303e7b1177 , size : 21M , date : 2018-08-28    
linux-secure-devel-4.9.124-1.ph2.x86_64.rpm , sha256 : ab80b7226695e555675834744470977396a75085e5ede4b96e1968eefc6aeeb1 , size : 11M , date : 2018-08-28    
linux-secure-docs-4.9.124-1.ph2.x86_64.rpm , sha256 : 2b8dab0ad9d96c83da01ce683ff6ffc666d4e60e78cb1be91b1e084fc4b4afb6 , size : 7.3M , date : 2018-08-28    
linux-secure-lkcm-4.9.124-1.ph2.x86_64.rpm , sha256 : c37b8172dde3f051f267ce50a15ccccbc6689c3c4f21bbbec236a4e7df5b8e27 , size : 23K , date : 2018-08-28    
linux-secure-debuginfo-4.9.124-1.ph2.x86_64.rpm , sha256 : fa266fa0b4d94babbdfcf422f7fdda6cacce0da1717586568c83f18037a5e503 , size : 178M , date : 2018-08-28    
linux-esx-devel-4.9.124-1.ph2.x86_64.rpm , sha256 : 040a252108c03ae9f4d92c51bff5e9fe623215d855b5319e3fb73cc7e0769254 , size : 11M , date : 2018-08-28    
linux-esx-debuginfo-4.9.124-1.ph2.x86_64.rpm , sha256 : ee2630c4006b34fbef6b10f1159729170a43c5aa20bb0a0acf343f7ea26d03fa , size : 202M , date : 2018-08-28    
linux-esx-4.9.124-1.ph2.x86_64.rpm , sha256 : 6e5e50c9e68bc7740c49bf37961cce0f41720a1d8d66f41717aed276a5f26737 , size : 8.8M , date : 2018-08-28    
linux-esx-docs-4.9.124-1.ph2.x86_64.rpm , sha256 : 70b2883ea322f0cc536c988ad632703a17e2bbd16870a397fd5a1e50fa0ebfa0 , size : 7.3M , date : 2018-08-28    
linux-api-headers-4.9.120-1.ph2.noarch.rpm , sha256 : 152b05d23336d800a56f9c5597977eaf95e52c9c34c805d1ebd559c5e5598783 , size : 1.2M , date : 2018-08-28    
linux-esx-devel-4.9.124-1.ph2.x86_64.rpm , sha256 : 040a252108c03ae9f4d92c51bff5e9fe623215d855b5319e3fb73cc7e0769254 , size : 11M , date : 2018-08-28    
linux-devel-4.9.124-1.ph2.x86_64.rpm , sha256 : 2c9f3e255e3b157cf507f7054f7b11e59d6e603276c58ff51e60a5489531c0c0 , size : 11M , date : 2018-08-28    
linux-secure-4.9.124-1.ph2.x86_64.rpm , sha256 : 84c4714e5970d46502f1f5e971d37da3dc5cb074c4c3e05f3722d2303e7b1177 , size : 21M , date : 2018-08-28    
linux-aws-devel-4.9.124-1.ph2.x86_64.rpm , sha256 : 425af02f479dfc60a96378efedc38203a1c1d8f9dca6fd584c07bf6093f8703e , size : 11M , date : 2018-08-28    
linux-4.9.124-1.ph2.x86_64.rpm , sha256 : 030d27d787815f8d2ecf387dd9c82380f9d9edd50966599c0e74c0906cbd8f52 , size : 20M , date : 2018-08-28    
linux-esx-debuginfo-4.9.124-1.ph2.x86_64.rpm , sha256 : ee2630c4006b34fbef6b10f1159729170a43c5aa20bb0a0acf343f7ea26d03fa , size : 202M , date : 2018-08-28    
linux-docs-4.9.124-1.ph2.x86_64.rpm , sha256 : 07e4a3acd10b188079c6ae6b34fc2acab8ca1b83b9b227f86905bb62913798ce , size : 7.3M , date : 2018-08-28    
linux-aws-oprofile-4.9.124-1.ph2.x86_64.rpm , sha256 : db1e6c6b934bae6a7b5b81c2026e28f09b65da4225d422e8afc10bc3faa2a266 , size : 33K , date : 2018-08-28    
linux-aws-docs-4.9.124-1.ph2.x86_64.rpm , sha256 : c4af5753bcd72e786e6cc6868d5b66c446382131bf56074eed33a378484d8445 , size : 7.3M , date : 2018-08-28    
linux-secure-devel-4.9.124-1.ph2.x86_64.rpm , sha256 : ab80b7226695e555675834744470977396a75085e5ede4b96e1968eefc6aeeb1 , size : 11M , date : 2018-08-28    
linux-oprofile-4.9.124-1.ph2.x86_64.rpm , sha256 : efd537e70a50a6f3bb167acf7ed925a51a35e389c17e534552c34150a6d45e8a , size : 45K , date : 2018-08-28    
linux-debuginfo-4.9.124-1.ph2.x86_64.rpm , sha256 : 544fe0bd2d6b8d5faceb09b7dc4f89a09436aea5ee2d2f0ee917679bb5180209 , size : 472M , date : 2018-08-28    
linux-esx-4.9.124-1.ph2.x86_64.rpm , sha256 : 6e5e50c9e68bc7740c49bf37961cce0f41720a1d8d66f41717aed276a5f26737 , size : 8.8M , date : 2018-08-28    
linux-aws-tools-4.9.124-1.ph2.x86_64.rpm , sha256 : 2ecddcc85bbc3aaa18ae96a4e48aa08b44c7afe11e55f517b2fad967319c0ac7 , size : 8.2M , date : 2018-08-28    
linux-drivers-gpu-4.9.124-1.ph2.x86_64.rpm , sha256 : 76e40af91aaa000277ace446153da2770edf7bae60ce9eb1ee10be1be1cddb60 , size : 1.5M , date : 2018-08-28    
linux-sound-4.9.124-1.ph2.x86_64.rpm , sha256 : ad214052b8049594aaed41c1cd0292097099aca19aa73fd2aba20dae55b248bc , size : 266K , date : 2018-08-28    
linux-aws-sound-4.9.124-1.ph2.x86_64.rpm , sha256 : 9fec392238925d0120e49e6e4a85aa27bd50031ec13c6c7f572f7d232492a5f6 , size : 260K , date : 2018-08-28    
linux-secure-docs-4.9.124-1.ph2.x86_64.rpm , sha256 : 2b8dab0ad9d96c83da01ce683ff6ffc666d4e60e78cb1be91b1e084fc4b4afb6 , size : 7.3M , date : 2018-08-28    
linux-esx-docs-4.9.124-1.ph2.x86_64.rpm , sha256 : 70b2883ea322f0cc536c988ad632703a17e2bbd16870a397fd5a1e50fa0ebfa0 , size : 7.3M , date : 2018-08-28    
linux-secure-lkcm-4.9.124-1.ph2.x86_64.rpm , sha256 : c37b8172dde3f051f267ce50a15ccccbc6689c3c4f21bbbec236a4e7df5b8e27 , size : 23K , date : 2018-08-28    
linux-aws-4.9.124-1.ph2.x86_64.rpm , sha256 : 91d27116faeac059e8f2afd461b076ea74b3fe23635db557da660acd08cfef17 , size : 17M , date : 2018-08-28    
linux-secure-debuginfo-4.9.124-1.ph2.x86_64.rpm , sha256 : fa266fa0b4d94babbdfcf422f7fdda6cacce0da1717586568c83f18037a5e503 , size : 178M , date : 2018-08-28    
linux-tools-4.9.124-1.ph2.x86_64.rpm , sha256 : 2e1c30d975443cfc0ae26893c32af631b8b72bca52565626b81dad2fbcdf260d , size : 8.2M , date : 2018-08-28    
linux-aws-debuginfo-4.9.124-1.ph2.x86_64.rpm , sha256 : 4738c4963d790524ae8fb0c4a68d72e5d0117e64e611768e09d8efc75aa73585 , size : 463M , date : 2018-08-28    
linux-aws-drivers-gpu-4.9.124-1.ph2.x86_64.rpm , sha256 : a05eeacb9aceee02514df7f173b7291970fca6b91f6b77bc3093e103e24b9207 , size : 1.5M , date : 2018-08-28    
ntp-perl-4.2.8p12-1.ph2.x86_64.rpm , sha256 : 40b5d7a5215d581d635cf2fbfde7fbed0b603d18648913fac76df93d5145bb63 , size : 26K , date : 2018-08-28    
ntp-debuginfo-4.2.8p12-1.ph2.x86_64.rpm , sha256 : e6c25b8644b79e326232f46e58d9636bfa82c2cb824b02e5da9af405f5b9e9f4 , size : 4.2M , date : 2018-08-28    
ntp-4.2.8p12-1.ph2.x86_64.rpm , sha256 : 821f32687e5f97678273745dee3e43efb004fa13eb06b44b9f01e29fad19ef16 , size : 3.5M , date : 2018-08-28    
