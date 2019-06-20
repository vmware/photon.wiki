# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-2.0-0165    
Type : Security   
Severity : {'Critical', 'Low', 'Important', 'Moderate'}    
Issued on : 2019-06-20   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'python2', 'zsh', 'python3', 'linux', 'linux-aws', 'openssh', 'linux-esx', 'linux-secure'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
python2 - ['[CVE-2019-10160](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-10160)']    
zsh - ['[CVE-2018-13259](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-13259)', '[CVE-2018-0502](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-0502)']    
python3 - ['[CVE-2019-10160](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-10160)']    
### Important    
linux-aws - ['[CVE-2019-12456](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-12456)', '[CVE-2019-11477](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-11477)']    
linux-esx - ['[CVE-2019-12456](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-12456)', '[CVE-2019-11477](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-11477)']    
linux - ['[CVE-2019-12456](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-12456)', '[CVE-2019-11477](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-11477)']    
linux-secure - ['[CVE-2019-12456](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-12456)', '[CVE-2019-11477](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-11477)']    
### Moderate    
openssh - ['[CVE-2019-6110](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-6110)']   
### Low   
linux-aws - ['[CVE-2019-12379](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-12379)', '[CVE-2019-12382](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-12382)', '[CVE-2019-11479](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-11479)', '[CVE-2019-12381](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-12381)', '[CVE-2019-12378](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-12378)', '[CVE-2019-11478](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-11478)']   
linux-esx - ['[CVE-2019-12379](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-12379)', '[CVE-2019-12382](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-12382)', '[CVE-2019-11479](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-11479)', '[CVE-2019-12381](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-12381)', '[CVE-2019-12378](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-12378)', '[CVE-2019-11478](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-11478)']   
linux - ['[CVE-2019-12379](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-12379)', '[CVE-2019-12382](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-12382)', '[CVE-2019-11479](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-11479)', '[CVE-2019-12381](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-12381)', '[CVE-2019-12378](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-12378)', '[CVE-2019-11478](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-11478)']   
linux-secure - ['[CVE-2019-12379](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-12379)', '[CVE-2019-12382](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-12382)', '[CVE-2019-11479](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-11479)', '[CVE-2019-12381](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-12381)', '[CVE-2019-12378](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-12378)', '[CVE-2019-11478](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-11478)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux', 'linux-aws', 'linux-esx', 'linux-secure'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
python2-debuginfo-2.7.15-8.ph2.x86_64.rpm , sha256 : d6e7dfad5e9a1786e86d77df90fa442eafe674f12068cb98b74f10244d00bf2d , size : 6.1M , build_date : Thu, 20 Jun 2019 03:17:11 UTC    
python2-devel-2.7.15-8.ph2.x86_64.rpm , sha256 : 9a50d3dbb1b45f4d3bbbf895d35fd51c7a838efd4257d1be1811e8bd1227bb75 , size : 1.1M , build_date : Thu, 20 Jun 2019 03:17:11 UTC    
python2-2.7.15-8.ph2.x86_64.rpm , sha256 : 79ea5815b0bb70e3ec506d407c0e6da1d2c8ec5dd8eb1d951b687036e4035863 , size : 773K , build_date : Thu, 20 Jun 2019 03:17:11 UTC    
python2-libs-2.7.15-8.ph2.x86_64.rpm , sha256 : 2360eb125c6baba851fda7eda5cb9fcc5d7cd5b610aedc82c16ffae38db716ea , size : 5.7M , build_date : Thu, 20 Jun 2019 03:17:11 UTC    
python2-test-2.7.15-8.ph2.x86_64.rpm , sha256 : 3f3051aad769808718c24463207799a05bc3ca7245e225fec62cd5be588d3c3d , size : 2.6M , build_date : Thu, 20 Jun 2019 03:17:11 UTC    
python2-tools-2.7.15-8.ph2.x86_64.rpm , sha256 : 4252d86b8e889c6c2b29aab0ece7417b6ab096193477c7b7136ea21d942fca4e , size : 9.7K , build_date : Thu, 20 Jun 2019 03:17:11 UTC    
zsh-html-5.3.1-9.ph2.x86_64.rpm , sha256 : 91c19f384718f2a5224695390a8722d01266e33ac6131ab6bbcda71d2cf7e98e , size : 580K , build_date : Thu, 20 Jun 2019 03:33:55 UTC    
zsh-5.3.1-9.ph2.x86_64.rpm , sha256 : 0d0d8834e2cad65ae0f4b3a777baee37bb5dd57deaf091f8a0115518896b4ec0 , size : 3.0M , build_date : Thu, 20 Jun 2019 03:33:55 UTC    
zsh-debuginfo-5.3.1-9.ph2.x86_64.rpm , sha256 : 0e8cd7c9712810841d7d8708da011aac4c82b531c50905fec05dd1494286f729 , size : 1.9M , build_date : Thu, 20 Jun 2019 03:33:55 UTC    
python3-setuptools-3.6.5-7.ph2.noarch.rpm , sha256 : b52259f936a0ed7567351f9fcf7f4959e4bce5db4d415e248325f9cbe21cf69c , size : 546K , build_date : Thu, 20 Jun 2019 03:17:23 UTC    
python3-pip-3.6.5-7.ph2.noarch.rpm , sha256 : ee9b6597288f687ea4432d076717e01945c498a64e6611be2c5a8e93f7d9b6f2 , size : 1.3M , build_date : Thu, 20 Jun 2019 03:17:23 UTC    
python3-devel-3.6.5-7.ph2.x86_64.rpm , sha256 : 1a5fd6f60f0d362dfdf378fcd2a0ae3df24cc8a62937dd7b34b41ac13b14ae2c , size : 174K , build_date : Thu, 20 Jun 2019 03:17:23 UTC    
python3-xml-3.6.5-7.ph2.x86_64.rpm , sha256 : 60301eeff7f55de55ae54a0eecd71995ba0a0ab8f98f821c107a719ae27b565a , size : 95K , build_date : Thu, 20 Jun 2019 03:17:23 UTC    
python3-3.6.5-7.ph2.x86_64.rpm , sha256 : 7033617c86e41450989b85480538066c91d937788021567b4b176d065d4db7ec , size : 1.1M , build_date : Thu, 20 Jun 2019 03:17:23 UTC    
python3-curses-3.6.5-7.ph2.x86_64.rpm , sha256 : bb1509fb3192eca7b85a2c81b985b094b69d950298e9f7b3cee335bd14730e14 , size : 56K , build_date : Thu, 20 Jun 2019 03:17:23 UTC    
python3-test-3.6.5-7.ph2.x86_64.rpm , sha256 : ff14d1597a73c9bcd22f9bb5e101b80ec190e7f61badb350498dcf8d8f44f906 , size : 3.4M , build_date : Thu, 20 Jun 2019 03:17:23 UTC    
python3-debuginfo-3.6.5-7.ph2.x86_64.rpm , sha256 : 07b43aa54d53a4eb635d082976acd32e4b4921fc621ff94687d529e3405bbfc4 , size : 8.2M , build_date : Thu, 20 Jun 2019 03:17:23 UTC    
python3-libs-3.6.5-7.ph2.x86_64.rpm , sha256 : 077e416aa59feb6c3309b211aee1edceaef8b1dade7946a9f05f70092fe5dfdb , size : 7.5M , build_date : Thu, 20 Jun 2019 03:17:23 UTC    
python3-tools-3.6.5-7.ph2.x86_64.rpm , sha256 : ad71a89172e8adcb45f0517ddf86d802d7e58dbb0626c489859fa9c0af6aa52f , size : 168K , build_date : Thu, 20 Jun 2019 03:17:23 UTC    
linux-api-headers-4.9.182-1.ph2.noarch.rpm , sha256 : 13c0e22bc9480b229734d0375d08f1b4a3c36ec8445cab6c2346480cbc0f04f0 , size : 1.2M , build_date : Thu, 20 Jun 2019 03:12:30 UTC    
linux-esx-debuginfo-4.9.182-1.ph2.x86_64.rpm , sha256 : 8d85de57ae8865b4e7142ace91552cdc4794b61de201e87fd3f987d436cdf0f8 , size : 205M , build_date : Thu, 20 Jun 2019 03:47:19 UTC    
linux-esx-devel-4.9.182-1.ph2.x86_64.rpm , sha256 : e48c0d37128e0f1af1b73fcf6136d7c6c579ff3dfa861152e2d20d4b8ea1f444 , size : 11M , build_date : Thu, 20 Jun 2019 03:47:19 UTC    
linux-aws-4.9.182-1.ph2.x86_64.rpm , sha256 : 73492e4fae81d3159a80a4357b236f5295f9dcad35d68a0efa3332e07e8a225f , size : 17M , build_date : Thu, 20 Jun 2019 03:52:10 UTC    
linux-tools-4.9.182-1.ph2.x86_64.rpm , sha256 : 27b75dffc5d9ab7ffaad46c02ad75dd07ec141b8540c53a0065027b8ec71ac7e , size : 8.2M , build_date : Thu, 20 Jun 2019 03:52:31 UTC    
linux-secure-devel-4.9.182-1.ph2.x86_64.rpm , sha256 : f81de19ed0bdbbb7eef8864e300b4f51ceee4ae94649d7bbc7f81e4fa7055af1 , size : 11M , build_date : Thu, 20 Jun 2019 03:48:58 UTC    
linux-4.9.182-1.ph2.x86_64.rpm , sha256 : 2ac06774162f1051657d8ff4e3a9c8f51afc4ce89cbb4b4a03a836a585b48ed5 , size : 20M , build_date : Thu, 20 Jun 2019 07:59:09 UTC    
linux-docs-4.9.182-1.ph2.x86_64.rpm , sha256 : 73f071e6760275ad163f9c4403e3083ed1e97d8f5886be606b97991b34b1b2e6 , size : 7.3M , build_date : Thu, 20 Jun 2019 03:52:31 UTC    
linux-aws-docs-4.9.182-1.ph2.x86_64.rpm , sha256 : 4d2bb3e426bfd8c7344a4a8652a2222e59782029e6ac433cc4b10e12eca8c705 , size : 7.3M , build_date : Thu, 20 Jun 2019 03:52:10 UTC    
linux-secure-debuginfo-4.9.182-1.ph2.x86_64.rpm , sha256 : e0cf91fd5f3ccdda85502384d0af817bfd04fae0a97b5a0c6efe22e1e0c9a4c4 , size : 179M , build_date : Thu, 20 Jun 2019 03:48:58 UTC    
linux-secure-docs-4.9.182-1.ph2.x86_64.rpm , sha256 : 6f7674e2fff29d08db91c9cb1c43582a9a58ad4e95200929c92979af1719241e , size : 7.3M , build_date : Thu, 20 Jun 2019 03:48:58 UTC    
linux-secure-lkcm-4.9.182-1.ph2.x86_64.rpm , sha256 : d4ad4d759a9fec4a8e8d99f7c51ee53850fc5e1c3e00a6b2a3fcfb4f306fbbe2 , size : 25K , build_date : Thu, 20 Jun 2019 03:48:58 UTC    
linux-debuginfo-4.9.182-1.ph2.x86_64.rpm , sha256 : f6fa72d24f1fc0fde619252a07cdfce02478f77bfc08d4ef006a0b232b9da10d , size : 475M , build_date : Thu, 20 Jun 2019 03:52:31 UTC    
linux-aws-oprofile-4.9.182-1.ph2.x86_64.rpm , sha256 : 5d0244757dba5e88317a2a5c7bc365ab8c6423edf7dea49c1029fddd901de7f9 , size : 35K , build_date : Thu, 20 Jun 2019 03:52:10 UTC    
linux-aws-sound-4.9.182-1.ph2.x86_64.rpm , sha256 : 0dc98d9dec55725dc2ac885d6faafd3de85fc4e5b3dc7bc3753430eacf5cad1f , size : 263K , build_date : Thu, 20 Jun 2019 03:52:10 UTC    
linux-esx-4.9.182-1.ph2.x86_64.rpm , sha256 : e16e81e895fc8bc881466529e85bf7e1b92d41ce0bc9dd5d7bb4220a345a3672 , size : 8.9M , build_date : Thu, 20 Jun 2019 07:59:18 UTC    
linux-secure-4.9.182-1.ph2.x86_64.rpm , sha256 : 52288933da96cca0878e96ff1690db523244c959c0cecc25a6a103698fd73b77 , size : 21M , build_date : Thu, 20 Jun 2019 07:59:26 UTC    
linux-aws-tools-4.9.182-1.ph2.x86_64.rpm , sha256 : e0f689e828a8f5eb9f03ecd21caa7d47b678ab0391db8a9a9bc680731dafb558 , size : 8.2M , build_date : Thu, 20 Jun 2019 03:52:10 UTC    
linux-esx-docs-4.9.182-1.ph2.x86_64.rpm , sha256 : 6e68269040ee3165fcad12e2d43e66fd57113de9b6015e2b2a53ce9675475868 , size : 7.3M , build_date : Thu, 20 Jun 2019 03:47:19 UTC    
linux-aws-debuginfo-4.9.182-1.ph2.x86_64.rpm , sha256 : 035b83c0a98ea0d836fac83175dd6276dbc487f8eb4868792d6cd86547a7b90b , size : 466M , build_date : Thu, 20 Jun 2019 03:52:10 UTC    
linux-aws-drivers-gpu-4.9.182-1.ph2.x86_64.rpm , sha256 : 806246c242a328cd1d53987b7e0c5ff26cd5acc6d1f8db467d2d11dc63bfaad7 , size : 1.5M , build_date : Thu, 20 Jun 2019 03:52:10 UTC    
linux-drivers-gpu-4.9.182-1.ph2.x86_64.rpm , sha256 : 5a5c10f5bdbac78960e4a052f1c20be232bab167941b24438fce6a238f8ed8f0 , size : 1.5M , build_date : Thu, 20 Jun 2019 03:52:31 UTC    
linux-aws-devel-4.9.182-1.ph2.x86_64.rpm , sha256 : ce9e8e95be023afa566bc8e9ee9919dd98c3c5379bbad550d96cfea934758897 , size : 11M , build_date : Thu, 20 Jun 2019 03:52:10 UTC    
linux-devel-4.9.182-1.ph2.x86_64.rpm , sha256 : 7970641efa39f7750a288e8541adfd344a57374496e0e20d4a3cf259f003ed8c , size : 11M , build_date : Thu, 20 Jun 2019 03:52:31 UTC    
linux-oprofile-4.9.182-1.ph2.x86_64.rpm , sha256 : b56247dcd7d7e36c6d19e5bc3c5631cc5541516eb89a3edb20f5b7a212aa7c0d , size : 47K , build_date : Thu, 20 Jun 2019 03:52:31 UTC    
linux-sound-4.9.182-1.ph2.x86_64.rpm , sha256 : 536e0175458f908cc15faa90b7f88ca87a935db9b2cf3c5e6fcd05ee2ac16b6d , size : 268K , build_date : Thu, 20 Jun 2019 03:52:31 UTC    
linux-aws-4.9.182-1.ph2.x86_64.rpm , sha256 : 73492e4fae81d3159a80a4357b236f5295f9dcad35d68a0efa3332e07e8a225f , size : 17M , build_date : Thu, 20 Jun 2019 03:52:10 UTC    
linux-aws-docs-4.9.182-1.ph2.x86_64.rpm , sha256 : 4d2bb3e426bfd8c7344a4a8652a2222e59782029e6ac433cc4b10e12eca8c705 , size : 7.3M , build_date : Thu, 20 Jun 2019 03:52:10 UTC    
linux-aws-oprofile-4.9.182-1.ph2.x86_64.rpm , sha256 : 5d0244757dba5e88317a2a5c7bc365ab8c6423edf7dea49c1029fddd901de7f9 , size : 35K , build_date : Thu, 20 Jun 2019 03:52:10 UTC    
linux-aws-sound-4.9.182-1.ph2.x86_64.rpm , sha256 : 0dc98d9dec55725dc2ac885d6faafd3de85fc4e5b3dc7bc3753430eacf5cad1f , size : 263K , build_date : Thu, 20 Jun 2019 03:52:10 UTC    
linux-aws-tools-4.9.182-1.ph2.x86_64.rpm , sha256 : e0f689e828a8f5eb9f03ecd21caa7d47b678ab0391db8a9a9bc680731dafb558 , size : 8.2M , build_date : Thu, 20 Jun 2019 03:52:10 UTC    
linux-aws-debuginfo-4.9.182-1.ph2.x86_64.rpm , sha256 : 035b83c0a98ea0d836fac83175dd6276dbc487f8eb4868792d6cd86547a7b90b , size : 466M , build_date : Thu, 20 Jun 2019 03:52:10 UTC    
linux-aws-drivers-gpu-4.9.182-1.ph2.x86_64.rpm , sha256 : 806246c242a328cd1d53987b7e0c5ff26cd5acc6d1f8db467d2d11dc63bfaad7 , size : 1.5M , build_date : Thu, 20 Jun 2019 03:52:10 UTC    
linux-aws-devel-4.9.182-1.ph2.x86_64.rpm , sha256 : ce9e8e95be023afa566bc8e9ee9919dd98c3c5379bbad550d96cfea934758897 , size : 11M , build_date : Thu, 20 Jun 2019 03:52:10 UTC    
openssh-clients-7.5p1-14.ph2.x86_64.rpm , sha256 : f35d965512b6e88e30e950b5adefc795b066d8685d66b2ca911c647c44f11b9e , size : 1.6M , build_date : Thu, 20 Jun 2019 03:30:08 UTC    
openssh-server-7.5p1-14.ph2.x86_64.rpm , sha256 : 81d793c5cfd88fdfc54ccddfa54cc2bc519ba18e36ba1f396503e25ef4ff0c62 , size : 443K , build_date : Thu, 20 Jun 2019 03:30:08 UTC    
openssh-7.5p1-14.ph2.x86_64.rpm , sha256 : 66dc0c75ee11804d073212fc519f1d2c443cc8135e34c39fe5d732fc59d5f78f , size : 9.0K , build_date : Thu, 20 Jun 2019 03:30:08 UTC    
openssh-debuginfo-7.5p1-14.ph2.x86_64.rpm , sha256 : 2e0aab105a55a50645e9940470c719cf59603a25d386b3b4a4f90c06d9f4aac1 , size : 4.6M , build_date : Thu, 20 Jun 2019 03:30:08 UTC    
linux-esx-debuginfo-4.9.182-1.ph2.x86_64.rpm , sha256 : 8d85de57ae8865b4e7142ace91552cdc4794b61de201e87fd3f987d436cdf0f8 , size : 205M , build_date : Thu, 20 Jun 2019 03:47:19 UTC    
linux-esx-devel-4.9.182-1.ph2.x86_64.rpm , sha256 : e48c0d37128e0f1af1b73fcf6136d7c6c579ff3dfa861152e2d20d4b8ea1f444 , size : 11M , build_date : Thu, 20 Jun 2019 03:47:19 UTC    
linux-esx-4.9.182-1.ph2.x86_64.rpm , sha256 : e16e81e895fc8bc881466529e85bf7e1b92d41ce0bc9dd5d7bb4220a345a3672 , size : 8.9M , build_date : Thu, 20 Jun 2019 07:59:18 UTC    
linux-esx-docs-4.9.182-1.ph2.x86_64.rpm , sha256 : 6e68269040ee3165fcad12e2d43e66fd57113de9b6015e2b2a53ce9675475868 , size : 7.3M , build_date : Thu, 20 Jun 2019 03:47:19 UTC    
linux-secure-devel-4.9.182-1.ph2.x86_64.rpm , sha256 : f81de19ed0bdbbb7eef8864e300b4f51ceee4ae94649d7bbc7f81e4fa7055af1 , size : 11M , build_date : Thu, 20 Jun 2019 03:48:58 UTC    
linux-secure-debuginfo-4.9.182-1.ph2.x86_64.rpm , sha256 : e0cf91fd5f3ccdda85502384d0af817bfd04fae0a97b5a0c6efe22e1e0c9a4c4 , size : 179M , build_date : Thu, 20 Jun 2019 03:48:58 UTC    
linux-secure-docs-4.9.182-1.ph2.x86_64.rpm , sha256 : 6f7674e2fff29d08db91c9cb1c43582a9a58ad4e95200929c92979af1719241e , size : 7.3M , build_date : Thu, 20 Jun 2019 03:48:58 UTC    
linux-secure-lkcm-4.9.182-1.ph2.x86_64.rpm , sha256 : d4ad4d759a9fec4a8e8d99f7c51ee53850fc5e1c3e00a6b2a3fcfb4f306fbbe2 , size : 25K , build_date : Thu, 20 Jun 2019 03:48:58 UTC    
linux-secure-4.9.182-1.ph2.x86_64.rpm , sha256 : 52288933da96cca0878e96ff1690db523244c959c0cecc25a6a103698fd73b77 , size : 21M , build_date : Thu, 20 Jun 2019 07:59:26 UTC    
