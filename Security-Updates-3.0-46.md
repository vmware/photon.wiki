# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-3.0-0046    
Type : Security    
Severity : {'Important'}    
Issued on : 2019-12-16    
Affected Versions : Photon OS 3.0    
   
## Details   
An update of {'linux-secure', 'logstash', 'linux', 'linux-aws', 'linux-esx'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
logstash - ['[CVE-2019-7620](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-7620)']    
linux-secure - ['[CVE-2019-19062](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19062)', '[CVE-2019-19066](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19066)', '[CVE-2019-19072](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19072)', '[CVE-2019-19073](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19073)', '[CVE-2019-19074](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19074)', '[CVE-2019-19078](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19078)']    
linux - ['[CVE-2019-19062](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19062)', '[CVE-2019-19066](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19066)', '[CVE-2019-19072](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19072)', '[CVE-2019-19073](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19073)', '[CVE-2019-19074](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19074)', '[CVE-2019-19078](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19078)']    
linux-aws - ['[CVE-2019-19062](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19062)', '[CVE-2019-19066](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19066)', '[CVE-2019-19072](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19072)', '[CVE-2019-19073](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19073)', '[CVE-2019-19074](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19074)', '[CVE-2019-19078](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19078)']    
linux-esx - ['[CVE-2019-19062](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19062)', '[CVE-2019-19066](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19066)', '[CVE-2019-19072](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19072)', '[CVE-2019-19073](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19073)', '[CVE-2019-19074](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19074)', '[CVE-2019-19078](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19078)']    
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux-secure', 'linux', 'linux-aws', 'linux-esx'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-secure-lkcm-4.19.87-1.ph3.x86_64.rpm , sha256 : 6b7aba3a07def2007f7a35b224fd518c1857774c936e3d96e0f936baa5346afc , size : 25K , build_date : Mon, 16 Dec 2019 03:51:36 UTC    
linux-secure-docs-4.19.87-1.ph3.x86_64.rpm , sha256 : bce7e06bdc828f860b4313dadcf0415c622f386a78e5583854f233f15c0ee97a , size : 8.2M , build_date : Mon, 16 Dec 2019 03:51:36 UTC    
linux-secure-hmacgen-4.19.87-1.ph3.x86_64.rpm , sha256 : 53febbe2e104541ea404010759926f98dd32ce23e7f6cef4c4621e0fb832a8b6 , size : 22K , build_date : Mon, 16 Dec 2019 03:51:36 UTC    
linux-secure-4.19.87-1.ph3.x86_64.rpm , sha256 : da6f36f58dd9b6fa92ddfef0596384ffe478f194dfa066244b776b7932050e9c , size : 23M , build_date : Mon, 16 Dec 2019 04:41:14 UTC    
linux-secure-devel-4.19.87-1.ph3.x86_64.rpm , sha256 : c4f8226fb30184329468f7d97d9ec9ee41d888393b2e717607c067be5fbe91e5 , size : 13M , build_date : Mon, 16 Dec 2019 03:51:36 UTC    
linux-secure-4.19.87-1.ph3.src.rpm , sha256 : fcadf68e45dd552fe058e868afe14451967a98f49297cdb508e37388a730c5f3 , size : 99M , build_date : Mon, 16 Dec 2019 03:51:36 UTC    
linux-secure-debuginfo-4.19.87-1.ph3.x86_64.rpm , sha256 : 36b0336479a2eef83bbb331d9b56c20f925695a09e9d54c730b440d606d6af7c , size : 204M , build_date : Mon, 16 Dec 2019 03:51:36 UTC    
logstash-6.7.0-5.ph3.x86_64.rpm , sha256 : b15e2f5de4509aa1ab715a8cfe5e66443e12eb61147df7686f1b06b09a9b2e9f , size : 170M , build_date : Mon, 16 Dec 2019 03:45:43 UTC    
logstash-6.7.0-5.ph3.src.rpm , sha256 : 026d4e1db3de5fb052f07f9a303d5afe48493247cebac31fbf0c8576c3c7062c , size : 18M , build_date : Mon, 16 Dec 2019 03:45:43 UTC    
linux-debuginfo-4.19.87-1.ph3.aarch64.rpm , sha256 : dfa679119e2491ea808154d2965b070c1167436ff5c917503cb0ea64cfd06020 , size : 368M , build_date : Mon, 16 Dec 2019 03:43:05 UTC    
linux-api-headers-4.19.87-1.ph3.noarch.rpm , sha256 : 948f2a1697ecb63c6dc93782603a69c604db4ff602528283cd0d017453f7a8a0 , size : 1.3M , build_date : Mon, 16 Dec 2019 03:15:37 UTC    
linux-drivers-sound-4.19.87-1.ph3.aarch64.rpm , sha256 : 3984d054078fca415cb2cf84017dbd39039292e76316c6e9c242764c93ebf7b4 , size : 363K , build_date : Mon, 16 Dec 2019 03:43:05 UTC    
linux-hmacgen-4.19.87-1.ph3.aarch64.rpm , sha256 : d6c21d3eb45d3c9b6235685b140c0cddc438e13246a0395b831ce78166652ff2 , size : 31K , build_date : Mon, 16 Dec 2019 03:43:05 UTC    
linux-drivers-gpu-4.19.87-1.ph3.aarch64.rpm , sha256 : d6139e4e7490f53b69e08505827b2169453599840eb25abb7670b8f15807a640 , size : 126K , build_date : Mon, 16 Dec 2019 03:43:05 UTC    
linux-dtb-rpi3-4.19.87-1.ph3.aarch64.rpm , sha256 : 0ab3945f0bd53c9c1d830d8d0e515f1534c1c85b323614a806bfe56854bb08f2 , size : 33K , build_date : Mon, 16 Dec 2019 03:43:05 UTC    
linux-dtb-ls1012afrwy-4.19.87-1.ph3.aarch64.rpm , sha256 : ce28191ab59e854f34d65e018e204651f851f0610cdfef99f708c58dfa96818d , size : 33K , build_date : Mon, 16 Dec 2019 03:43:05 UTC    
linux-4.19.87-1.ph3.aarch64.rpm , sha256 : 8bfba082614634e25cfa7edbbd5376ce85c89c197275c717635c17f16db1da47 , size : 22M , build_date : Mon, 16 Dec 2019 03:43:05 UTC    
linux-tools-4.19.87-1.ph3.aarch64.rpm , sha256 : d83048dfb1cdc342488be06a38f338895f70563816ae400ba16db2a8716404ee , size : 9.5M , build_date : Mon, 16 Dec 2019 03:43:05 UTC    
linux-docs-4.19.87-1.ph3.aarch64.rpm , sha256 : d3f19a3e2daf2e7c888016f5970bc0888a3e32e2d7c8867859bcb0028b49d047 , size : 8.2M , build_date : Mon, 16 Dec 2019 03:43:05 UTC    
linux-devel-4.19.87-1.ph3.aarch64.rpm , sha256 : 062053d40dc389dca78f7c4fc3eb9d8546378bbd2890393ed81e70a37081d73b , size : 13M , build_date : Mon, 16 Dec 2019 03:43:05 UTC    
linux-api-headers-4.19.87-1.ph3.noarch.rpm , sha256 : e562a1077930942a7ac536fa329f8003e7eb8c774a5fc2e1a909c9afa811da0f , size : 1.4M , build_date : Mon, 16 Dec 2019 03:15:46 UTC    
linux-oprofile-4.19.87-1.ph3.x86_64.rpm , sha256 : 3b25eb17ead8382760e14d0fcf863d7697befe8ce72478d660ab863360f2d73b , size : 47K , build_date : Mon, 16 Dec 2019 03:55:57 UTC    
linux-esx-hmacgen-4.19.87-1.ph3.x86_64.rpm , sha256 : 67a0132d5928a6946413e52e01592e48085a97ffed8ce3c2f2ed5c9adc1f8f86 , size : 26K , build_date : Mon, 16 Dec 2019 03:51:19 UTC    
linux-secure-lkcm-4.19.87-1.ph3.x86_64.rpm , sha256 : 6b7aba3a07def2007f7a35b224fd518c1857774c936e3d96e0f936baa5346afc , size : 25K , build_date : Mon, 16 Dec 2019 03:51:36 UTC    
linux-esx-docs-4.19.87-1.ph3.x86_64.rpm , sha256 : fba8f30d55b23917e44d602dce0142cdcd696d76e32ebebf2ac050b979e21b08 , size : 8.2M , build_date : Mon, 16 Dec 2019 03:51:19 UTC    
linux-4.19.87-1.ph3.x86_64.rpm , sha256 : b91ac0c037638e3befd3dc63e32e50c182febffc9c3ab0c3defe3fc168a7e840 , size : 22M , build_date : Mon, 16 Dec 2019 04:41:57 UTC    
linux-drivers-sound-4.19.87-1.ph3.x86_64.rpm , sha256 : b73e71d5c8dee3b5fc3c3d7bafd5b8d7f871421447ed79a8384eb86de6e1f751 , size : 532K , build_date : Mon, 16 Dec 2019 03:55:57 UTC    
linux-secure-docs-4.19.87-1.ph3.x86_64.rpm , sha256 : bce7e06bdc828f860b4313dadcf0415c622f386a78e5583854f233f15c0ee97a , size : 8.2M , build_date : Mon, 16 Dec 2019 03:51:36 UTC    
linux-secure-hmacgen-4.19.87-1.ph3.x86_64.rpm , sha256 : 53febbe2e104541ea404010759926f98dd32ce23e7f6cef4c4621e0fb832a8b6 , size : 22K , build_date : Mon, 16 Dec 2019 03:51:36 UTC    
linux-aws-devel-4.19.87-1.ph3.x86_64.rpm , sha256 : 75bc760ad66946c18e8db6e66d9c91997d5b5fc6967bc32f8d2fe6db09a9ba77 , size : 16M , build_date : Mon, 16 Dec 2019 03:54:23 UTC    
linux-secure-4.19.87-1.ph3.x86_64.rpm , sha256 : da6f36f58dd9b6fa92ddfef0596384ffe478f194dfa066244b776b7932050e9c , size : 23M , build_date : Mon, 16 Dec 2019 04:41:14 UTC    
linux-drivers-gpu-4.19.87-1.ph3.x86_64.rpm , sha256 : 70dc64ae61c1331ecac03c85eb3ecb58851fa8ce1904abf3685be43232534df6 , size : 1.5M , build_date : Mon, 16 Dec 2019 03:55:57 UTC    
linux-tools-4.19.87-1.ph3.x86_64.rpm , sha256 : 6f57c98efa0061cff5131561718d5fa3d0758b6cf072b5c869a3b4c6dcf76891 , size : 9.7M , build_date : Mon, 16 Dec 2019 03:55:57 UTC    
linux-aws-docs-4.19.87-1.ph3.x86_64.rpm , sha256 : b289863dce6ad9f85fcb2855427fde3185d2bcf414d614745a09cbd18567db7d , size : 8.2M , build_date : Mon, 16 Dec 2019 03:54:23 UTC    
linux-secure-devel-4.19.87-1.ph3.x86_64.rpm , sha256 : c4f8226fb30184329468f7d97d9ec9ee41d888393b2e717607c067be5fbe91e5 , size : 13M , build_date : Mon, 16 Dec 2019 03:51:36 UTC    
linux-aws-drivers-gpu-4.19.87-1.ph3.x86_64.rpm , sha256 : 7dcfbc2312bc70f81f3117fbd36a502c69e6e8371c9ff77fab144bc16faa88fb , size : 1.5M , build_date : Mon, 16 Dec 2019 03:54:23 UTC    
linux-docs-4.19.87-1.ph3.x86_64.rpm , sha256 : faa71d9e394ae1e78f96670561121d056c574e8fe0752f977dac6389727a57c6 , size : 8.2M , build_date : Mon, 16 Dec 2019 03:55:57 UTC    
linux-aws-sound-4.19.87-1.ph3.x86_64.rpm , sha256 : 7651ca85b082e9f8df29c69e9785f938fdba2a774dadb60485b0455710ba0d81 , size : 239K , build_date : Mon, 16 Dec 2019 03:54:23 UTC    
linux-hmacgen-4.19.87-1.ph3.x86_64.rpm , sha256 : 5c8fb01f00a9fa67d573647638893e213f323e7c54055edabb6eadc50d7f68b0 , size : 31K , build_date : Mon, 16 Dec 2019 03:55:57 UTC    
linux-aws-hmacgen-4.19.87-1.ph3.x86_64.rpm , sha256 : 1ff79cccf827c42ab01c677786c4163b5d137d8f50ff0379173b072df26643ba , size : 16K , build_date : Mon, 16 Dec 2019 03:54:23 UTC    
linux-devel-4.19.87-1.ph3.x86_64.rpm , sha256 : 8cd455f47cc5cce738ae9ef8ca58aca8c662741553da7cd3fac66f881bc36191 , size : 13M , build_date : Mon, 16 Dec 2019 03:55:57 UTC    
linux-aws-oprofile-4.19.87-1.ph3.x86_64.rpm , sha256 : 41783ceeac2be90b9cb10fb65029ffe4a9f75a06a2df301a7e4831b040dc441f , size : 32K , build_date : Mon, 16 Dec 2019 03:54:23 UTC    
linux-aws-4.19.87-1.ph3.x86_64.rpm , sha256 : c2862a78fc045058b48b9fc3300a9a1ba3c75873a6231827d2d4ad5f87ca6846 , size : 17M , build_date : Mon, 16 Dec 2019 03:54:23 UTC    
linux-esx-4.19.87-1.ph3.x86_64.rpm , sha256 : f1a6931abc0f47b9a6be7e1ad677d84095a23268695d3683b9eb4d662b3f9e49 , size : 9.7M , build_date : Mon, 16 Dec 2019 04:40:56 UTC    
linux-esx-devel-4.19.87-1.ph3.x86_64.rpm , sha256 : b2b0e558938057d32e55a03f215d2d4619cb776bae05dba2ca61dc8fbc7f50dd , size : 12M , build_date : Mon, 16 Dec 2019 03:51:19 UTC    
linux-esx-4.19.87-1.ph3.src.rpm , sha256 : 1b5f355d1ded8d5623fa88721dda2aa0f365a399243ac7a324f1ac99e36733c2 , size : 99M , build_date : Mon, 16 Dec 2019 03:51:19 UTC    
linux-aws-4.19.87-1.ph3.src.rpm , sha256 : 50d563593f49bd44015bd9827fbbbabdf216f89253c49786201ace72b26a75b6 , size : 99M , build_date : Mon, 16 Dec 2019 03:54:23 UTC    
linux-4.19.87-1.ph3.src.rpm , sha256 : 635ba982a0cb3f7ba55471d956487724c19ff2dcda7642e1e20379b51a10d7f2 , size : 99M , build_date : Mon, 16 Dec 2019 03:55:57 UTC    
linux-api-headers-4.19.87-1.ph3.src.rpm , sha256 : a48765540a14f76d9a35c74ea642b958d797e23ad5591e89e9552bb29200c1f2 , size : 99M , build_date : Mon, 16 Dec 2019 03:15:46 UTC    
linux-secure-4.19.87-1.ph3.src.rpm , sha256 : fcadf68e45dd552fe058e868afe14451967a98f49297cdb508e37388a730c5f3 , size : 99M , build_date : Mon, 16 Dec 2019 03:51:36 UTC    
linux-debuginfo-4.19.87-1.ph3.x86_64.rpm , sha256 : 09ff97ce31b67822b5d8c937647ab26d41ada7b6cc764c70cd1da19dc4d9c106 , size : 573M , build_date : Mon, 16 Dec 2019 03:55:57 UTC    
linux-esx-debuginfo-4.19.87-1.ph3.x86_64.rpm , sha256 : 79261f2a119ca146cf04a51b128aa14f9d7eb0e1536154c6e9bf1646391f568e , size : 247M , build_date : Mon, 16 Dec 2019 03:51:19 UTC    
linux-aws-debuginfo-4.19.87-1.ph3.x86_64.rpm , sha256 : 1c3d42d12fb52a887311f7498965b1a1dae835cfd68b954422144a397aff447a , size : 467M , build_date : Mon, 16 Dec 2019 03:54:23 UTC    
linux-secure-debuginfo-4.19.87-1.ph3.x86_64.rpm , sha256 : 36b0336479a2eef83bbb331d9b56c20f925695a09e9d54c730b440d606d6af7c , size : 204M , build_date : Mon, 16 Dec 2019 03:51:36 UTC    
linux-4.19.87-1.ph3.src.rpm , sha256 : 92cc069f0c8cc234ed87a3521f43eecb93495b90549007c7db0668365cde8c1d , size : 100M , build_date : Mon, 16 Dec 2019 03:43:05 UTC    
linux-api-headers-4.19.87-1.ph3.src.rpm , sha256 : dcfc67b1ad4ebbaf9448e7502adca51dd8b1db7f97d484a472341c099fdc5767 , size : 99M , build_date : Mon, 16 Dec 2019 03:15:37 UTC    
linux-aws-devel-4.19.87-1.ph3.x86_64.rpm , sha256 : 75bc760ad66946c18e8db6e66d9c91997d5b5fc6967bc32f8d2fe6db09a9ba77 , size : 16M , build_date : Mon, 16 Dec 2019 03:54:23 UTC    
linux-aws-docs-4.19.87-1.ph3.x86_64.rpm , sha256 : b289863dce6ad9f85fcb2855427fde3185d2bcf414d614745a09cbd18567db7d , size : 8.2M , build_date : Mon, 16 Dec 2019 03:54:23 UTC    
linux-aws-drivers-gpu-4.19.87-1.ph3.x86_64.rpm , sha256 : 7dcfbc2312bc70f81f3117fbd36a502c69e6e8371c9ff77fab144bc16faa88fb , size : 1.5M , build_date : Mon, 16 Dec 2019 03:54:23 UTC    
linux-aws-sound-4.19.87-1.ph3.x86_64.rpm , sha256 : 7651ca85b082e9f8df29c69e9785f938fdba2a774dadb60485b0455710ba0d81 , size : 239K , build_date : Mon, 16 Dec 2019 03:54:23 UTC    
linux-aws-hmacgen-4.19.87-1.ph3.x86_64.rpm , sha256 : 1ff79cccf827c42ab01c677786c4163b5d137d8f50ff0379173b072df26643ba , size : 16K , build_date : Mon, 16 Dec 2019 03:54:23 UTC    
linux-aws-oprofile-4.19.87-1.ph3.x86_64.rpm , sha256 : 41783ceeac2be90b9cb10fb65029ffe4a9f75a06a2df301a7e4831b040dc441f , size : 32K , build_date : Mon, 16 Dec 2019 03:54:23 UTC    
linux-aws-4.19.87-1.ph3.x86_64.rpm , sha256 : c2862a78fc045058b48b9fc3300a9a1ba3c75873a6231827d2d4ad5f87ca6846 , size : 17M , build_date : Mon, 16 Dec 2019 03:54:23 UTC    
linux-aws-4.19.87-1.ph3.src.rpm , sha256 : 50d563593f49bd44015bd9827fbbbabdf216f89253c49786201ace72b26a75b6 , size : 99M , build_date : Mon, 16 Dec 2019 03:54:23 UTC    
linux-aws-debuginfo-4.19.87-1.ph3.x86_64.rpm , sha256 : 1c3d42d12fb52a887311f7498965b1a1dae835cfd68b954422144a397aff447a , size : 467M , build_date : Mon, 16 Dec 2019 03:54:23 UTC    
linux-esx-hmacgen-4.19.87-1.ph3.x86_64.rpm , sha256 : 67a0132d5928a6946413e52e01592e48085a97ffed8ce3c2f2ed5c9adc1f8f86 , size : 26K , build_date : Mon, 16 Dec 2019 03:51:19 UTC    
linux-esx-docs-4.19.87-1.ph3.x86_64.rpm , sha256 : fba8f30d55b23917e44d602dce0142cdcd696d76e32ebebf2ac050b979e21b08 , size : 8.2M , build_date : Mon, 16 Dec 2019 03:51:19 UTC    
linux-esx-4.19.87-1.ph3.x86_64.rpm , sha256 : f1a6931abc0f47b9a6be7e1ad677d84095a23268695d3683b9eb4d662b3f9e49 , size : 9.7M , build_date : Mon, 16 Dec 2019 04:40:56 UTC    
linux-esx-devel-4.19.87-1.ph3.x86_64.rpm , sha256 : b2b0e558938057d32e55a03f215d2d4619cb776bae05dba2ca61dc8fbc7f50dd , size : 12M , build_date : Mon, 16 Dec 2019 03:51:19 UTC    
linux-esx-4.19.87-1.ph3.src.rpm , sha256 : 1b5f355d1ded8d5623fa88721dda2aa0f365a399243ac7a324f1ac99e36733c2 , size : 99M , build_date : Mon, 16 Dec 2019 03:51:19 UTC    
linux-esx-debuginfo-4.19.87-1.ph3.x86_64.rpm , sha256 : 79261f2a119ca146cf04a51b128aa14f9d7eb0e1536154c6e9bf1646391f568e , size : 247M , build_date : Mon, 16 Dec 2019 03:51:19 UTC    
