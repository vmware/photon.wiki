# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-2.0-0142    
Type : Security   
Severity : {'Low', 'Important'}    
Issued on : 2019-03-19   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'linux-esx', 'linux-aws', 'tcpdump', 'linux-secure', 'linux'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
linux-esx - ['[CVE-2019-8980](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-8980)', '[CVE-2019-7221](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-7221)']    
linux-secure - ['[CVE-2019-8980](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-8980)', '[CVE-2019-7221](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-7221)']    
linux - ['[CVE-2019-8980](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-8980)', '[CVE-2019-7221](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-7221)']    
linux-aws - ['[CVE-2019-8980](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-8980)', '[CVE-2019-7221](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-7221)']    
### Low   
linux-esx - ['[CVE-2019-6974](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-6974)']   
linux-aws - ['[CVE-2019-6974](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-6974)']   
tcpdump - ['[CVE-2018-19519](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-19519)']   
linux-secure - ['[CVE-2019-6974](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-6974)']   
linux - ['[CVE-2019-6974](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-6974)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux-esx', 'linux-aws', 'linux-secure', 'linux'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-esx-debuginfo-4.9.163-1.ph2.x86_64.rpm , sha256 : 2691b5168dbfdb91231d818402446bb6d38dbf2910cd2a9d74c7d9408bbe9516 , size : 205M , build_date : Tue, 19 Mar 2019 13:43:38 UTC    
linux-esx-4.9.163-1.ph2.x86_64.rpm , sha256 : 0820331ff876cda3f4b4873affc37f241353624204c65767996b1a7d3bebcfa5 , size : 8.9M , build_date : Tue, 19 Mar 2019 20:01:31 UTC    
linux-esx-devel-4.9.163-1.ph2.x86_64.rpm , sha256 : 5be436e9401d6251f7b5d1e6f88b245afc8471550b7eab146d1d30938ff5e294 , size : 11M , build_date : Tue, 19 Mar 2019 13:43:38 UTC    
linux-esx-docs-4.9.163-1.ph2.x86_64.rpm , sha256 : 41d96f19dd79b5810ad39033a520f45ca58534d0aea52a839f8869e4005f32da , size : 7.3M , build_date : Tue, 19 Mar 2019 13:43:38 UTC    
linux-aws-drivers-gpu-4.9.163-1.ph2.x86_64.rpm , sha256 : 682cbcf2bd58a248ab2c9ec0ff76a613d2b6db51a90f4dd6c55968d71948b110 , size : 1.5M , build_date : Tue, 19 Mar 2019 13:47:57 UTC    
linux-aws-4.9.163-1.ph2.x86_64.rpm , sha256 : 0f7c875029f7f9304de59f34734f43b482e23f94e026fa954b95fe348199a5ba , size : 17M , build_date : Tue, 19 Mar 2019 13:47:57 UTC    
linux-aws-sound-4.9.163-1.ph2.x86_64.rpm , sha256 : e4b45dc1ed2ec15adad1172c26ca078bf443eae1dd47d22cc6f084618a69d8c2 , size : 261K , build_date : Tue, 19 Mar 2019 13:47:57 UTC    
linux-aws-oprofile-4.9.163-1.ph2.x86_64.rpm , sha256 : ea29a275277a8dfd7bf12b36cfde452101844f524249d0d4102e865489f107a7 , size : 34K , build_date : Tue, 19 Mar 2019 13:47:57 UTC    
linux-aws-docs-4.9.163-1.ph2.x86_64.rpm , sha256 : ab4396ef02c7e47a1ce79213283148329dab4617642a870a5b23633e148998d6 , size : 7.3M , build_date : Tue, 19 Mar 2019 13:47:57 UTC    
linux-aws-tools-4.9.163-1.ph2.x86_64.rpm , sha256 : 4b8ed1e9aa58962299ddeac91161cb625a7c16537ac8183a3deef1f800b7cf87 , size : 8.2M , build_date : Tue, 19 Mar 2019 13:47:57 UTC    
linux-aws-debuginfo-4.9.163-1.ph2.x86_64.rpm , sha256 : 04e75c4b9274e52c73d0a2fc0238749f52aecaa6bc800bfa34e6b18d9c84674e , size : 465M , build_date : Tue, 19 Mar 2019 13:47:57 UTC    
linux-aws-devel-4.9.163-1.ph2.x86_64.rpm , sha256 : 9e25e5bbf9eef7044b39195a675248c041067937bbeb2f7c6d7bb867a000a265 , size : 11M , build_date : Tue, 19 Mar 2019 13:47:57 UTC    
tcpdump-4.9.2-2.ph2.x86_64.rpm , sha256 : 6f8c11100ae451baae05a0f9ff8147604c539a7c5a58678ca1b0cd00d1020b8d , size : 892K , build_date : Tue, 19 Mar 2019 13:21:11 UTC    
tcpdump-debuginfo-4.9.2-2.ph2.x86_64.rpm , sha256 : 189ddd4c81c77fb6f47e5eaafa4187d37605da67a426e74f085cbe80c6a9229c , size : 2.4M , build_date : Tue, 19 Mar 2019 13:21:11 UTC    
linux-secure-lkcm-4.9.163-1.ph2.x86_64.rpm , sha256 : feb47ecdf12099cd1b5717b71d408810ccfdad27c996ff7fddbe82b0a3f8e86d , size : 24K , build_date : Tue, 19 Mar 2019 13:44:48 UTC    
linux-secure-devel-4.9.163-1.ph2.x86_64.rpm , sha256 : ca8fe241607620272b188e040495007cbb5d0749d9fc800f788d3719e11bad5a , size : 11M , build_date : Tue, 19 Mar 2019 13:44:48 UTC    
linux-secure-debuginfo-4.9.163-1.ph2.x86_64.rpm , sha256 : 1f4de34d3664219a833f2519b107ca1cd9aaf8e36b770173c5fd42a16d855377 , size : 179M , build_date : Tue, 19 Mar 2019 13:44:48 UTC    
linux-secure-4.9.163-1.ph2.x86_64.rpm , sha256 : 2ff231b73e243cf5d058466a67b13c195ec82a43e51f5d3cbbdb8df0e8bd8ebf , size : 21M , build_date : Tue, 19 Mar 2019 20:01:39 UTC    
linux-secure-docs-4.9.163-1.ph2.x86_64.rpm , sha256 : 0de248371c231e699f7c665f6486a4f661f85cbc83a59235232fb063ef054654 , size : 7.3M , build_date : Tue, 19 Mar 2019 13:44:48 UTC    
linux-api-headers-4.9.163-1.ph2.noarch.rpm , sha256 : 4aed26affacfd47e33795c0bd3186d88d7d1f1e902f5859afb395f1b8db61313 , size : 1.2M , build_date : Tue, 19 Mar 2019 13:12:54 UTC    
linux-4.9.163-1.ph2.x86_64.rpm , sha256 : 80b49da38ae23db8a6c2191fe92c6d0cd7ee07ea1409e6075af4689b843ac42e , size : 20M , build_date : Tue, 19 Mar 2019 20:01:22 UTC    
linux-aws-drivers-gpu-4.9.163-1.ph2.x86_64.rpm , sha256 : 682cbcf2bd58a248ab2c9ec0ff76a613d2b6db51a90f4dd6c55968d71948b110 , size : 1.5M , build_date : Tue, 19 Mar 2019 13:47:57 UTC    
linux-aws-4.9.163-1.ph2.x86_64.rpm , sha256 : 0f7c875029f7f9304de59f34734f43b482e23f94e026fa954b95fe348199a5ba , size : 17M , build_date : Tue, 19 Mar 2019 13:47:57 UTC    
linux-secure-lkcm-4.9.163-1.ph2.x86_64.rpm , sha256 : feb47ecdf12099cd1b5717b71d408810ccfdad27c996ff7fddbe82b0a3f8e86d , size : 24K , build_date : Tue, 19 Mar 2019 13:44:48 UTC    
linux-esx-debuginfo-4.9.163-1.ph2.x86_64.rpm , sha256 : 2691b5168dbfdb91231d818402446bb6d38dbf2910cd2a9d74c7d9408bbe9516 , size : 205M , build_date : Tue, 19 Mar 2019 13:43:38 UTC    
linux-secure-devel-4.9.163-1.ph2.x86_64.rpm , sha256 : ca8fe241607620272b188e040495007cbb5d0749d9fc800f788d3719e11bad5a , size : 11M , build_date : Tue, 19 Mar 2019 13:44:48 UTC    
linux-devel-4.9.163-1.ph2.x86_64.rpm , sha256 : e875495318c12c6c847161cf20cd7a16f38194cbb77e7261f036a13b33605322 , size : 11M , build_date : Tue, 19 Mar 2019 13:48:07 UTC    
linux-oprofile-4.9.163-1.ph2.x86_64.rpm , sha256 : 1264d60df464821db8d074e279bc385e00bee0be6c37c84407906a330ae17cba , size : 46K , build_date : Tue, 19 Mar 2019 13:48:07 UTC    
linux-aws-sound-4.9.163-1.ph2.x86_64.rpm , sha256 : e4b45dc1ed2ec15adad1172c26ca078bf443eae1dd47d22cc6f084618a69d8c2 , size : 261K , build_date : Tue, 19 Mar 2019 13:47:57 UTC    
linux-sound-4.9.163-1.ph2.x86_64.rpm , sha256 : 9510ae21dbe472ccb7e764810320da8f1105da3539b24def504cce24376b3579 , size : 267K , build_date : Tue, 19 Mar 2019 13:48:07 UTC    
linux-aws-oprofile-4.9.163-1.ph2.x86_64.rpm , sha256 : ea29a275277a8dfd7bf12b36cfde452101844f524249d0d4102e865489f107a7 , size : 34K , build_date : Tue, 19 Mar 2019 13:47:57 UTC    
linux-drivers-gpu-4.9.163-1.ph2.x86_64.rpm , sha256 : dd0564d2040a271d6e3e7fc5789cb536ae682af5fc528c339eb8a077b551709d , size : 1.5M , build_date : Tue, 19 Mar 2019 13:48:07 UTC    
linux-secure-debuginfo-4.9.163-1.ph2.x86_64.rpm , sha256 : 1f4de34d3664219a833f2519b107ca1cd9aaf8e36b770173c5fd42a16d855377 , size : 179M , build_date : Tue, 19 Mar 2019 13:44:48 UTC    
linux-docs-4.9.163-1.ph2.x86_64.rpm , sha256 : 96abdb3f9c1e8d1d8c67f3b8acfb5aec8919aeb140006dce413cccc4d056c4cf , size : 7.3M , build_date : Tue, 19 Mar 2019 13:48:07 UTC    
linux-aws-docs-4.9.163-1.ph2.x86_64.rpm , sha256 : ab4396ef02c7e47a1ce79213283148329dab4617642a870a5b23633e148998d6 , size : 7.3M , build_date : Tue, 19 Mar 2019 13:47:57 UTC    
linux-secure-4.9.163-1.ph2.x86_64.rpm , sha256 : 2ff231b73e243cf5d058466a67b13c195ec82a43e51f5d3cbbdb8df0e8bd8ebf , size : 21M , build_date : Tue, 19 Mar 2019 20:01:39 UTC    
linux-esx-4.9.163-1.ph2.x86_64.rpm , sha256 : 0820331ff876cda3f4b4873affc37f241353624204c65767996b1a7d3bebcfa5 , size : 8.9M , build_date : Tue, 19 Mar 2019 20:01:31 UTC    
linux-secure-docs-4.9.163-1.ph2.x86_64.rpm , sha256 : 0de248371c231e699f7c665f6486a4f661f85cbc83a59235232fb063ef054654 , size : 7.3M , build_date : Tue, 19 Mar 2019 13:44:48 UTC    
linux-debuginfo-4.9.163-1.ph2.x86_64.rpm , sha256 : 24015dc67aa6222fede07ee0a02d72c2deadcdcfe1c1da8d0b85fef98b6de7ba , size : 474M , build_date : Tue, 19 Mar 2019 13:48:07 UTC    
linux-aws-tools-4.9.163-1.ph2.x86_64.rpm , sha256 : 4b8ed1e9aa58962299ddeac91161cb625a7c16537ac8183a3deef1f800b7cf87 , size : 8.2M , build_date : Tue, 19 Mar 2019 13:47:57 UTC    
linux-aws-debuginfo-4.9.163-1.ph2.x86_64.rpm , sha256 : 04e75c4b9274e52c73d0a2fc0238749f52aecaa6bc800bfa34e6b18d9c84674e , size : 465M , build_date : Tue, 19 Mar 2019 13:47:57 UTC    
linux-tools-4.9.163-1.ph2.x86_64.rpm , sha256 : b37ec04a03b3594e26570d3ba208bcd8269c8e3f2751f89b78085cf28ffd7f79 , size : 8.2M , build_date : Tue, 19 Mar 2019 13:48:07 UTC    
linux-esx-devel-4.9.163-1.ph2.x86_64.rpm , sha256 : 5be436e9401d6251f7b5d1e6f88b245afc8471550b7eab146d1d30938ff5e294 , size : 11M , build_date : Tue, 19 Mar 2019 13:43:38 UTC    
linux-esx-docs-4.9.163-1.ph2.x86_64.rpm , sha256 : 41d96f19dd79b5810ad39033a520f45ca58534d0aea52a839f8869e4005f32da , size : 7.3M , build_date : Tue, 19 Mar 2019 13:43:38 UTC    
linux-aws-devel-4.9.163-1.ph2.x86_64.rpm , sha256 : 9e25e5bbf9eef7044b39195a675248c041067937bbeb2f7c6d7bb867a000a265 , size : 11M , build_date : Tue, 19 Mar 2019 13:47:57 UTC    
