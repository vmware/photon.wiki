# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2020-3.0-0119    
Type : Security   
Severity : {'Low', 'Moderate', 'Important'}    
Issued on : 2020-07-29   
Affected Versions : Photon OS 3.0    
   
## Details   
An update of {'linux-secure', 'linux-aws', 'linux', 'openjdk11', 'linux-rt', 'linux-esx', 'openjdk8'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
openjdk11 - ['[CVE-2020-14583](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14583)', '[CVE-2020-14593](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14593)']    
openjdk8 - ['[CVE-2020-14583](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14583)', '[CVE-2020-14593](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14593)']    
### Moderate    
linux-secure - ['[CVE-2020-14331](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14331)']   
linux-aws - ['[CVE-2020-14331](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14331)']   
linux - ['[CVE-2020-14331](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14331)']   
openjdk11 - ['[CVE-2020-14621](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14621)', '[CVE-2020-14562](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14562)', '[CVE-2020-14556](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14556)']   
linux-rt - ['[CVE-2020-14331](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14331)']   
linux-esx - ['[CVE-2020-14331](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14331)']   
openjdk8 - ['[CVE-2020-14621](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14621)', '[CVE-2020-14562](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14562)', '[CVE-2020-14556](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14556)']   
### Low   
openjdk11 - ['[CVE-2020-14573](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14573)', '[CVE-2020-14577](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14577)', '[CVE-2020-14581](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14581)']   
openjdk8 - ['[CVE-2020-14573](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14573)', '[CVE-2020-14577](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14577)', '[CVE-2020-14581](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14581)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux-secure', 'linux-aws', 'linux', 'linux-esx','linux-rt'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-secure-docs-4.19.132-2.ph3.x86_64.rpm , sha256 : 36c23f3a5e30d69d1c896ac7b7656b5a9b260287cb0ed5049b7474a14e32304f , size : 8.2M , build_date : Tue, 28 Jul 2020 19:18:58 UTC    
linux-secure-devel-4.19.132-2.ph3.x86_64.rpm , sha256 : 430394765447d2c70f8bc176e1825311651bf6e68929a63ec8f8e88ba867f08d , size : 13M , build_date : Tue, 28 Jul 2020 19:18:58 UTC    
linux-secure-4.19.132-2.ph3.x86_64.rpm , sha256 : e28b118b6823c43e55c4c180bf423e711090061f24925af342efd2c354b3e2db , size : 23M , build_date : Tue, 28 Jul 2020 20:38:56 UTC    
linux-secure-lkcm-4.19.132-2.ph3.x86_64.rpm , sha256 : 793f8d817a4037041d41ba37bb5a73f16b01e99f340e5b50e2cb5b43d07739c5 , size : 27K , build_date : Tue, 28 Jul 2020 19:18:58 UTC    
linux-secure-hmacgen-4.19.132-2.ph3.x86_64.rpm , sha256 : 21f8b5c6a3f20663a414eeb5e97fcc93d69be29aa6bba27275976b1cb9bcaffd , size : 25K , build_date : Tue, 28 Jul 2020 19:18:58 UTC    
linux-aws-devel-4.19.132-2.ph3.x86_64.rpm , sha256 : 8227ca636932ace49236bc4b4391938b884e1cd67120a1e4ec6147d0bf814200 , size : 16M , build_date : Tue, 28 Jul 2020 19:20:40 UTC    
linux-aws-hmacgen-4.19.132-2.ph3.x86_64.rpm , sha256 : fab58f569be67ab9e8901ca0276f9e0653df2efb75e1abc4cd7ad112bb4ca678 , size : 19K , build_date : Tue, 28 Jul 2020 19:20:40 UTC    
linux-aws-docs-4.19.132-2.ph3.x86_64.rpm , sha256 : 6359719224d4e0aa374c39af926740705f37eea3704642a9510497fe56241231 , size : 8.2M , build_date : Tue, 28 Jul 2020 19:20:40 UTC    
linux-aws-drivers-gpu-4.19.132-2.ph3.x86_64.rpm , sha256 : a20d925b2a0cd09bfe2da3a0aa0c3f038d2d1c9c18241896d86885b2377227fb , size : 1.5M , build_date : Tue, 28 Jul 2020 19:20:40 UTC    
linux-aws-oprofile-4.19.132-2.ph3.x86_64.rpm , sha256 : a264a9c361459b061de0d1cf6029d5946c30041243dace7d920d0f1e3365b52f , size : 34K , build_date : Tue, 28 Jul 2020 19:20:40 UTC    
linux-aws-sound-4.19.132-2.ph3.x86_64.rpm , sha256 : 586fd05aeae7a65d840864fc61d98481d8b0439d314a2ae1f5dc48870fa77e7f , size : 241K , build_date : Tue, 28 Jul 2020 19:20:40 UTC    
linux-aws-4.19.132-2.ph3.x86_64.rpm , sha256 : 375d3d053a9f7b3ab257869f3e9104cad9a6d7691f46481bdaad61a5229683e9 , size : 17M , build_date : Tue, 28 Jul 2020 19:20:40 UTC    
linux-rt-4.19.132-2.ph3.x86_64.rpm , sha256 : a3a0678d19e6bb3981b6b9567dddfb8510067dbf8487e8de359a15c09f22bd8f , size : 21M , build_date : Tue, 28 Jul 2020 19:19:45 UTC    
linux-esx-devel-4.19.132-2.ph3.x86_64.rpm , sha256 : 65b8293343678f7cdabad83e1b1433d90dcf06ca10312079af85dddbfd0068e1 , size : 12M , build_date : Tue, 28 Jul 2020 19:18:49 UTC    
linux-esx-docs-4.19.132-2.ph3.x86_64.rpm , sha256 : 03966d789ccb136c4c0c475d3760e5251c2172369f61a2139cf957aa215e1be6 , size : 8.2M , build_date : Tue, 28 Jul 2020 19:18:49 UTC    
linux-tools-4.19.132-2.ph3.x86_64.rpm , sha256 : 12c3856f48a949fe9f8716ad517cc69881b805a8953b282901d02c4e909e3f29 , size : 9.8M , build_date : Tue, 28 Jul 2020 19:23:26 UTC    
linux-python3-perf-4.19.132-2.ph3.x86_64.rpm , sha256 : 6d42ab748d8b9eeeb2106045cb23647d8d98cf8dc9cb2f588bf599351bd1ae01 , size : 157K , build_date : Tue, 28 Jul 2020 19:23:26 UTC    
linux-rt-devel-4.19.132-2.ph3.x86_64.rpm , sha256 : e46295592467b0c388aabc3fdca15d8287d52916029384a9506eff8a726f3a22 , size : 13M , build_date : Tue, 28 Jul 2020 19:19:45 UTC    
linux-drivers-intel-sgx-4.19.132-2.ph3.x86_64.rpm , sha256 : 20ec0a08147afe979e07dd804893fa59008ded4df0b744ca859b1298aaa475d2 , size : 45K , build_date : Tue, 28 Jul 2020 19:23:26 UTC    
linux-devel-4.19.132-2.ph3.x86_64.rpm , sha256 : 5d2cd4823bc38a28c1033508d213430ba76dba1b9613eb0ce18648d77d5f38f4 , size : 13M , build_date : Tue, 28 Jul 2020 19:23:26 UTC    
linux-hmacgen-4.19.132-2.ph3.x86_64.rpm , sha256 : 3a270c32e69bf472d55cebfcc46f2851ea9fb7a02fa947ea326aaf970325c6d1 , size : 35K , build_date : Tue, 28 Jul 2020 19:23:26 UTC    
linux-docs-4.19.132-2.ph3.x86_64.rpm , sha256 : 7172970b0bdac3c6ac812d41a5de0b76f6de3b3359240113acb30bf4ef82b75c , size : 8.3M , build_date : Tue, 28 Jul 2020 19:23:26 UTC    
linux-esx-4.19.132-2.ph3.x86_64.rpm , sha256 : 6502ec868f9ba74d7b013d5100e89a2d6bf981f7a8b709495a371267b8a57790 , size : 10M , build_date : Tue, 28 Jul 2020 20:38:27 UTC    
linux-rt-docs-4.19.132-2.ph3.x86_64.rpm , sha256 : 6e814e95e0c09933be9a54d7c55d7d73ddaf814359ea661493610e39e4f69c3c , size : 8.2M , build_date : Tue, 28 Jul 2020 19:19:45 UTC    
linux-esx-hmacgen-4.19.132-2.ph3.x86_64.rpm , sha256 : 673f29feb6d07ea4a817cd1c27f4ee98b58615a6368d69fbfac7c66c29d53d5c , size : 30K , build_date : Tue, 28 Jul 2020 19:18:49 UTC    
linux-drivers-sound-4.19.132-2.ph3.x86_64.rpm , sha256 : 9b2befcc966bdcbc195f4dabebf22fa8b3e6ee3b5804d12aa56e6a3e67ff6bd7 , size : 536K , build_date : Tue, 28 Jul 2020 19:23:26 UTC    
linux-oprofile-4.19.132-2.ph3.x86_64.rpm , sha256 : 9c90d776685a2add4632e1583397ae52b43693c556d5b75620c369dc4f506906 , size : 50K , build_date : Tue, 28 Jul 2020 19:23:26 UTC    
linux-drivers-gpu-4.19.132-2.ph3.x86_64.rpm , sha256 : 14d65484e48cdc14ce00dd00040ae23cd9abe28cede48417d31044a8f26b8977 , size : 1.5M , build_date : Tue, 28 Jul 2020 19:23:26 UTC    
linux-aws-4.19.132-2.ph3.x86_64.rpm , sha256 : 375d3d053a9f7b3ab257869f3e9104cad9a6d7691f46481bdaad61a5229683e9 , size : 17M , build_date : Tue, 28 Jul 2020 19:20:40 UTC    
linux-4.19.132-2.ph3.x86_64.rpm , sha256 : dba23dac9207a77c1d774336c28a1ed230e06437a3e8b1d637fc5b069e62e7f2 , size : 22M , build_date : Tue, 28 Jul 2020 20:39:23 UTC    
linux-rt-4.19.132-2.ph3.x86_64.rpm , sha256 : a3a0678d19e6bb3981b6b9567dddfb8510067dbf8487e8de359a15c09f22bd8f , size : 21M , build_date : Tue, 28 Jul 2020 19:19:45 UTC    
linux-hmacgen-4.19.132-2.ph3.x86_64.rpm , sha256 : 3a270c32e69bf472d55cebfcc46f2851ea9fb7a02fa947ea326aaf970325c6d1 , size : 35K , build_date : Tue, 28 Jul 2020 19:23:26 UTC    
linux-docs-4.19.132-2.ph3.x86_64.rpm , sha256 : 7172970b0bdac3c6ac812d41a5de0b76f6de3b3359240113acb30bf4ef82b75c , size : 8.3M , build_date : Tue, 28 Jul 2020 19:23:26 UTC    
linux-esx-4.19.132-2.ph3.x86_64.rpm , sha256 : 6502ec868f9ba74d7b013d5100e89a2d6bf981f7a8b709495a371267b8a57790 , size : 10M , build_date : Tue, 28 Jul 2020 20:38:27 UTC    
linux-rt-docs-4.19.132-2.ph3.x86_64.rpm , sha256 : 6e814e95e0c09933be9a54d7c55d7d73ddaf814359ea661493610e39e4f69c3c , size : 8.2M , build_date : Tue, 28 Jul 2020 19:19:45 UTC    
linux-esx-hmacgen-4.19.132-2.ph3.x86_64.rpm , sha256 : 673f29feb6d07ea4a817cd1c27f4ee98b58615a6368d69fbfac7c66c29d53d5c , size : 30K , build_date : Tue, 28 Jul 2020 19:18:49 UTC    
linux-drivers-sound-4.19.132-2.ph3.x86_64.rpm , sha256 : 9b2befcc966bdcbc195f4dabebf22fa8b3e6ee3b5804d12aa56e6a3e67ff6bd7 , size : 536K , build_date : Tue, 28 Jul 2020 19:23:26 UTC    
linux-oprofile-4.19.132-2.ph3.x86_64.rpm , sha256 : 9c90d776685a2add4632e1583397ae52b43693c556d5b75620c369dc4f506906 , size : 50K , build_date : Tue, 28 Jul 2020 19:23:26 UTC    
linux-drivers-gpu-4.19.132-2.ph3.x86_64.rpm , sha256 : 14d65484e48cdc14ce00dd00040ae23cd9abe28cede48417d31044a8f26b8977 , size : 1.5M , build_date : Tue, 28 Jul 2020 19:23:26 UTC    
linux-aws-4.19.132-2.ph3.x86_64.rpm , sha256 : 375d3d053a9f7b3ab257869f3e9104cad9a6d7691f46481bdaad61a5229683e9 , size : 17M , build_date : Tue, 28 Jul 2020 19:20:40 UTC    
linux-4.19.132-2.ph3.x86_64.rpm , sha256 : dba23dac9207a77c1d774336c28a1ed230e06437a3e8b1d637fc5b069e62e7f2 , size : 22M , build_date : Tue, 28 Jul 2020 20:39:23 UTC    
linux-rt-4.19.132-2.ph3.x86_64.rpm , sha256 : a3a0678d19e6bb3981b6b9567dddfb8510067dbf8487e8de359a15c09f22bd8f , size : 21M , build_date : Tue, 28 Jul 2020 19:19:45 UTC    
linux-aws-devel-4.19.132-2.ph3.x86_64.rpm , sha256 : 8227ca636932ace49236bc4b4391938b884e1cd67120a1e4ec6147d0bf814200 , size : 16M , build_date : Tue, 28 Jul 2020 19:20:40 UTC    
linux-esx-devel-4.19.132-2.ph3.x86_64.rpm , sha256 : 65b8293343678f7cdabad83e1b1433d90dcf06ca10312079af85dddbfd0068e1 , size : 12M , build_date : Tue, 28 Jul 2020 19:18:49 UTC    
linux-tools-4.19.132-2.ph3.x86_64.rpm , sha256 : 12c3856f48a949fe9f8716ad517cc69881b805a8953b282901d02c4e909e3f29 , size : 9.8M , build_date : Tue, 28 Jul 2020 19:23:26 UTC    
linux-4.19.132-2.ph3.x86_64.rpm , sha256 : dba23dac9207a77c1d774336c28a1ed230e06437a3e8b1d637fc5b069e62e7f2 , size : 22M , build_date : Tue, 28 Jul 2020 20:39:23 UTC    
linux-rt-4.19.132-2.ph3.x86_64.rpm , sha256 : a3a0678d19e6bb3981b6b9567dddfb8510067dbf8487e8de359a15c09f22bd8f , size : 21M , build_date : Tue, 28 Jul 2020 19:19:45 UTC    
openjdk11-11.0.8-1.ph3.x86_64.rpm , sha256 : 1a7dbaaf36627d3eb852bde58403771e4dc703163f072f24a130e9da0e99fe5d , size : 182M , build_date : Tue, 28 Jul 2020 19:15:02 UTC    
openjdk11-doc-11.0.8-1.ph3.x86_64.rpm , sha256 : 1b4c4d48bc9c72ccff4392ec793c9d83027de0642469a97e8af544b0f11e5baa , size : 5.6M , build_date : Tue, 28 Jul 2020 19:15:02 UTC    
openjdk11-src-11.0.8-1.ph3.x86_64.rpm , sha256 : 6cada5ba4bc4f482d229981a2fe0ab290aa86737f0abb409c0d687d81c05550c , size : 52M , build_date : Tue, 28 Jul 2020 19:15:02 UTC    
openjdk11-11.0.8-1.ph3.x86_64.rpm , sha256 : 1a7dbaaf36627d3eb852bde58403771e4dc703163f072f24a130e9da0e99fe5d , size : 182M , build_date : Tue, 28 Jul 2020 19:15:02 UTC    
openjdk11-doc-11.0.8-1.ph3.x86_64.rpm , sha256 : 1b4c4d48bc9c72ccff4392ec793c9d83027de0642469a97e8af544b0f11e5baa , size : 5.6M , build_date : Tue, 28 Jul 2020 19:15:02 UTC    
openjdk11-src-11.0.8-1.ph3.x86_64.rpm , sha256 : 6cada5ba4bc4f482d229981a2fe0ab290aa86737f0abb409c0d687d81c05550c , size : 52M , build_date : Tue, 28 Jul 2020 19:15:02 UTC    
openjdk8-src-1.8.0.262-1.ph3.x86_64.rpm , sha256 : 9a3d36944cd6a7e7a1c5cf84acc98739bb4318de69ef2cb6a0ff37291af83b67 , size : 47M , build_date : Tue, 28 Jul 2020 19:03:10 UTC    
openjdk8-doc-1.8.0.262-1.ph3.x86_64.rpm , sha256 : 95ae7f359310a1c72b87c5a7ce35f1a08d7e92de29835656ad6344e673ab701b , size : 2.4M , build_date : Tue, 28 Jul 2020 19:03:10 UTC    
openjdk8-sample-1.8.0.262-1.ph3.x86_64.rpm , sha256 : c9e0ce8eacf2cf730648aedc86a003be182435a912c66352581948c3cfb24bcc , size : 463K , build_date : Tue, 28 Jul 2020 19:03:10 UTC    
openjdk8-1.8.0.262-1.ph3.x86_64.rpm , sha256 : 0e53e1ae11ed5207d92f3baa61d6dc66bf6bf797d8293f3b4c62bed0059320fb , size : 12M , build_date : Tue, 28 Jul 2020 19:03:10 UTC    
