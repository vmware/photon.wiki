# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2020-2.0-0230    
Type : Security   
Severity : {'Moderate', 'Important'}    
Issued on : 2020-04-15   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'linux', 'linux-secure', 'linux-esx', 'linux-aws'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
linux - ['[CVE-2020-11668](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-11668)', '[CVE-2020-11565](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-11565)']    
linux-secure - ['[CVE-2020-11668](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-11668)', '[CVE-2020-11565](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-11565)']    
linux-esx - ['[CVE-2020-11668](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-11668)', '[CVE-2020-11565](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-11565)']    
linux-aws - ['[CVE-2020-11668](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-11668)', '[CVE-2020-11565](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-11565)']    
### Moderate    
linux - ['[CVE-2020-11608](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-11608)']   
linux-esx - ['[CVE-2020-11608](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-11608)']   
linux-secure - ['[CVE-2020-11608](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-11608)']   
linux-aws - ['[CVE-2020-11608](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-11608)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux', 'linux-secure', 'linux-esx', 'linux-aws'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-api-headers-4.9.219-1.ph2.noarch.rpm , sha256 : 6b57b810e0ad1ecd0822879621d2dccea8f209cb1404657ee4a3b13ea834fe26 , size : 1.2M , build_date : Wed, 15 Apr 2020 02:47:33 UTC    
linux-secure-docs-4.9.219-1.ph2.x86_64.rpm , sha256 : 2ca4c4f385c5ceee47ba823432ecf66eae8db628390f673f410eec0cab4e1fa1 , size : 7.3M , build_date : Wed, 15 Apr 2020 03:22:07 UTC    
linux-aws-drivers-gpu-4.9.219-1.ph2.x86_64.rpm , sha256 : 4e52ebf85daaded2aba8e4e22384ce0c1280951eeba382423bb18397e00dc1eb , size : 1.5M , build_date : Wed, 15 Apr 2020 03:25:26 UTC    
linux-aws-debuginfo-4.9.219-1.ph2.x86_64.rpm , sha256 : 2d62f5cb1cd41fc8e3206e10711c37250012054b727c0df1bba5236ee88fe8f3 , size : 461M , build_date : Wed, 15 Apr 2020 03:25:26 UTC    
linux-debuginfo-4.9.219-1.ph2.x86_64.rpm , sha256 : 37caec87c38c7bb6728c70e1b6007fd9af9b5f9e565df779847e2d47865133fc , size : 476M , build_date : Wed, 15 Apr 2020 03:26:15 UTC    
linux-aws-docs-4.9.219-1.ph2.x86_64.rpm , sha256 : 7c4272847c16f5c53e6754cbd53d0b83a346512ad688b2093a738fb342f258ad , size : 7.3M , build_date : Wed, 15 Apr 2020 03:25:26 UTC    
linux-drivers-gpu-4.9.219-1.ph2.x86_64.rpm , sha256 : bb8ec39a168dd7bb377689559f5dbe8f47f699f470c00342d79b3644708c5f04 , size : 1.5M , build_date : Wed, 15 Apr 2020 03:26:15 UTC    
linux-aws-sound-4.9.219-1.ph2.x86_64.rpm , sha256 : 0ed3be9b7d8416a1570a995094b92ca78528b5e6f14f53dd169b6afbb29ced23 , size : 265K , build_date : Wed, 15 Apr 2020 03:25:26 UTC    
linux-oprofile-4.9.219-1.ph2.x86_64.rpm , sha256 : aabed33fed342a955b29c386eb9e8aad245a1ed2a21f11670e08dc5aa9540cb1 , size : 49K , build_date : Wed, 15 Apr 2020 03:26:15 UTC    
linux-aws-devel-4.9.219-1.ph2.x86_64.rpm , sha256 : 071e613215a6978baf1d6629d339b6715663be670f4eec0e06183dbf3a25d7db , size : 11M , build_date : Wed, 15 Apr 2020 03:25:26 UTC    
linux-4.9.219-1.ph2.x86_64.rpm , sha256 : 79860d68035879dc1d07e322bffa3b2621ecba0263a563c1d5ac27985abd299d , size : 20M , build_date : Wed, 15 Apr 2020 04:19:11 UTC    
linux-esx-devel-4.9.219-1.ph2.x86_64.rpm , sha256 : 9e6137955abb9e119cf81d33aea04918a3ae9916b9e11b469052bd23cdbe7846 , size : 11M , build_date : Wed, 15 Apr 2020 03:22:24 UTC    
linux-devel-4.9.219-1.ph2.x86_64.rpm , sha256 : b7050acc786c4b3985d339073ed08a857436e08f4c3c29bdf2f68b2df27488e7 , size : 11M , build_date : Wed, 15 Apr 2020 03:26:15 UTC    
linux-docs-4.9.219-1.ph2.x86_64.rpm , sha256 : b8489fa3cfaf7ef24b650bf7ba3687a080ef421543a096f3aa680ae06d8687dc , size : 7.3M , build_date : Wed, 15 Apr 2020 03:26:15 UTC    
linux-aws-4.9.219-1.ph2.x86_64.rpm , sha256 : 16871acff19cb1ef62e836dd0281b134b5b3b34d33cdb549ac1bba81718275e2 , size : 17M , build_date : Wed, 15 Apr 2020 03:25:26 UTC    
linux-sound-4.9.219-1.ph2.x86_64.rpm , sha256 : f8d3fc9b9ea693705e3f32abe7024566e268b23ff732f348d2408fdf299e2331 , size : 270K , build_date : Wed, 15 Apr 2020 03:26:15 UTC    
linux-esx-4.9.219-1.ph2.x86_64.rpm , sha256 : 903e36303a27a558ab2881ca72c89c8a6b93da11f7788882292482e8b0712a34 , size : 8.9M , build_date : Wed, 15 Apr 2020 04:19:37 UTC    
linux-esx-debuginfo-4.9.219-1.ph2.x86_64.rpm , sha256 : ad3ef8570398ee3f11f159b467bb693eb1fbfcb3ac0c9634dec0dd90e31ae9b6 , size : 206M , build_date : Wed, 15 Apr 2020 03:22:24 UTC    
linux-esx-docs-4.9.219-1.ph2.x86_64.rpm , sha256 : 037ae7ef3cff6a50a78e5cb891b935b97abfd76ee3864ab783e2f93d797020b7 , size : 7.3M , build_date : Wed, 15 Apr 2020 03:22:24 UTC    
linux-aws-oprofile-4.9.219-1.ph2.x86_64.rpm , sha256 : dc6d4793af2aaad16741b93fbc8a142f9cb54cc71a65e310545ad1af8c40b5f9 , size : 37K , build_date : Wed, 15 Apr 2020 03:25:26 UTC    
linux-secure-debuginfo-4.9.219-1.ph2.x86_64.rpm , sha256 : 77ed50aa1cfa5b8262f8dc49e04a7b055387fa9e7d10013dffa6f5bf5c49367a , size : 180M , build_date : Wed, 15 Apr 2020 03:22:07 UTC    
linux-secure-lkcm-4.9.219-1.ph2.x86_64.rpm , sha256 : a0a51c3e4297755b00ca0b78d053c69a85f592f13e1f889ba537543cc7880a25 , size : 27K , build_date : Wed, 15 Apr 2020 03:22:07 UTC    
linux-tools-4.9.219-1.ph2.x86_64.rpm , sha256 : 01d96566783d55373b2192f9fa48e3b042dc440af6a6fbbb663ace1eeb62c116 , size : 8.3M , build_date : Wed, 15 Apr 2020 03:26:15 UTC    
linux-secure-4.9.219-1.ph2.x86_64.rpm , sha256 : d040439a93e6e71239aedacd25c40203aae02ab11fdf2907ecf2456148616a4d , size : 22M , build_date : Wed, 15 Apr 2020 04:19:53 UTC    
linux-secure-devel-4.9.219-1.ph2.x86_64.rpm , sha256 : b40f9857933aa28dfc317698fe7409744c33616546648dac64e2e7d79d395a44 , size : 11M , build_date : Wed, 15 Apr 2020 03:22:07 UTC    
linux-secure-docs-4.9.219-1.ph2.x86_64.rpm , sha256 : 2ca4c4f385c5ceee47ba823432ecf66eae8db628390f673f410eec0cab4e1fa1 , size : 7.3M , build_date : Wed, 15 Apr 2020 03:22:07 UTC    
linux-secure-debuginfo-4.9.219-1.ph2.x86_64.rpm , sha256 : 77ed50aa1cfa5b8262f8dc49e04a7b055387fa9e7d10013dffa6f5bf5c49367a , size : 180M , build_date : Wed, 15 Apr 2020 03:22:07 UTC    
linux-secure-lkcm-4.9.219-1.ph2.x86_64.rpm , sha256 : a0a51c3e4297755b00ca0b78d053c69a85f592f13e1f889ba537543cc7880a25 , size : 27K , build_date : Wed, 15 Apr 2020 03:22:07 UTC    
linux-secure-4.9.219-1.ph2.x86_64.rpm , sha256 : d040439a93e6e71239aedacd25c40203aae02ab11fdf2907ecf2456148616a4d , size : 22M , build_date : Wed, 15 Apr 2020 04:19:53 UTC    
linux-secure-devel-4.9.219-1.ph2.x86_64.rpm , sha256 : b40f9857933aa28dfc317698fe7409744c33616546648dac64e2e7d79d395a44 , size : 11M , build_date : Wed, 15 Apr 2020 03:22:07 UTC    
linux-esx-devel-4.9.219-1.ph2.x86_64.rpm , sha256 : 9e6137955abb9e119cf81d33aea04918a3ae9916b9e11b469052bd23cdbe7846 , size : 11M , build_date : Wed, 15 Apr 2020 03:22:24 UTC    
linux-esx-4.9.219-1.ph2.x86_64.rpm , sha256 : 903e36303a27a558ab2881ca72c89c8a6b93da11f7788882292482e8b0712a34 , size : 8.9M , build_date : Wed, 15 Apr 2020 04:19:37 UTC    
linux-esx-debuginfo-4.9.219-1.ph2.x86_64.rpm , sha256 : ad3ef8570398ee3f11f159b467bb693eb1fbfcb3ac0c9634dec0dd90e31ae9b6 , size : 206M , build_date : Wed, 15 Apr 2020 03:22:24 UTC    
linux-esx-docs-4.9.219-1.ph2.x86_64.rpm , sha256 : 037ae7ef3cff6a50a78e5cb891b935b97abfd76ee3864ab783e2f93d797020b7 , size : 7.3M , build_date : Wed, 15 Apr 2020 03:22:24 UTC    
linux-aws-drivers-gpu-4.9.219-1.ph2.x86_64.rpm , sha256 : 4e52ebf85daaded2aba8e4e22384ce0c1280951eeba382423bb18397e00dc1eb , size : 1.5M , build_date : Wed, 15 Apr 2020 03:25:26 UTC    
linux-aws-debuginfo-4.9.219-1.ph2.x86_64.rpm , sha256 : 2d62f5cb1cd41fc8e3206e10711c37250012054b727c0df1bba5236ee88fe8f3 , size : 461M , build_date : Wed, 15 Apr 2020 03:25:26 UTC    
linux-aws-docs-4.9.219-1.ph2.x86_64.rpm , sha256 : 7c4272847c16f5c53e6754cbd53d0b83a346512ad688b2093a738fb342f258ad , size : 7.3M , build_date : Wed, 15 Apr 2020 03:25:26 UTC    
linux-aws-sound-4.9.219-1.ph2.x86_64.rpm , sha256 : 0ed3be9b7d8416a1570a995094b92ca78528b5e6f14f53dd169b6afbb29ced23 , size : 265K , build_date : Wed, 15 Apr 2020 03:25:26 UTC    
linux-aws-devel-4.9.219-1.ph2.x86_64.rpm , sha256 : 071e613215a6978baf1d6629d339b6715663be670f4eec0e06183dbf3a25d7db , size : 11M , build_date : Wed, 15 Apr 2020 03:25:26 UTC    
linux-aws-4.9.219-1.ph2.x86_64.rpm , sha256 : 16871acff19cb1ef62e836dd0281b134b5b3b34d33cdb549ac1bba81718275e2 , size : 17M , build_date : Wed, 15 Apr 2020 03:25:26 UTC    
linux-aws-oprofile-4.9.219-1.ph2.x86_64.rpm , sha256 : dc6d4793af2aaad16741b93fbc8a142f9cb54cc71a65e310545ad1af8c40b5f9 , size : 37K , build_date : Wed, 15 Apr 2020 03:25:26 UTC 
