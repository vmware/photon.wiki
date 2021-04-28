# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2021-3.0-0224    
Type : Security   
Severity : ['Important']    
Issued on : 2021-04-22   
Affected Versions : Photon OS 3.0    
   
## Details   
An update of {'linux-rt', 'linux', 'linux-aws', 'linux-esx', 'linux-secure'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
linux-rt - ['[CVE-2021-23133](https://nvd.nist.gov/vuln/detail/CVE-2021-23133)']    
linux - ['[CVE-2021-23133](https://nvd.nist.gov/vuln/detail/CVE-2021-23133)']    
linux-aws - ['[CVE-2021-23133](https://nvd.nist.gov/vuln/detail/CVE-2021-23133)']    
linux-esx - ['[CVE-2021-23133](https://nvd.nist.gov/vuln/detail/CVE-2021-23133)']    
linux-secure - ['[CVE-2021-23133](https://nvd.nist.gov/vuln/detail/CVE-2021-23133)']    
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux-rt', 'linux', 'linux-aws', 'linux-esx', 'linux-secure'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-4.19.186-2.ph3.x86_64.rpm , sha256 : be72edffd42b00b887f5d9bd22b285e0c6467b56ca729d8d04838f7118399896 , size : 22M , build_date : Thu, 22 Apr 2021 03:52:45 UTC    
linux-aws-4.19.186-2.ph3.x86_64.rpm , sha256 : 8239b3aff006fd1335863e5e2928a3aca331878a209ae1f361d281032cf4509f , size : 17M , build_date : Thu, 22 Apr 2021 02:54:11 UTC    
linux-aws-devel-4.19.186-2.ph3.x86_64.rpm , sha256 : 3289f4aa3c8e33357e4596a20651651703d78cfb40fa1346c6fc7c33f47d5536 , size : 17M , build_date : Thu, 22 Apr 2021 02:54:11 UTC    
linux-aws-docs-4.19.186-2.ph3.x86_64.rpm , sha256 : 4c61906989c9533a8eb06eecad35ac61dc27cb45ad7844e4a134592bcd1e68bf , size : 8.2M , build_date : Thu, 22 Apr 2021 02:54:11 UTC    
linux-aws-drivers-gpu-4.19.186-2.ph3.x86_64.rpm , sha256 : d77a4574cfb529328cbf0b3d8f69c808249321437d2376e60d894fa00f0e1c62 , size : 1.5M , build_date : Thu, 22 Apr 2021 02:54:11 UTC    
linux-aws-hmacgen-4.19.186-2.ph3.x86_64.rpm , sha256 : 200de5c66a5675add96c7e638cde2a56443d40cd9fbd52f244d193b987302216 , size : 22K , build_date : Thu, 22 Apr 2021 02:54:11 UTC    
linux-aws-oprofile-4.19.186-2.ph3.x86_64.rpm , sha256 : 3182d6be7879145cace18dc70f940542ee13adc557e2b0f293c86dd62bb5f00d , size : 37K , build_date : Thu, 22 Apr 2021 02:54:11 UTC    
linux-aws-sound-4.19.186-2.ph3.x86_64.rpm , sha256 : 8777cd8d4b7e1bdcab6c52c6b4997ee898a711b16fcb90d79d26ff31a6ef5c6b , size : 244K , build_date : Thu, 22 Apr 2021 02:54:11 UTC    
linux-devel-4.19.186-2.ph3.x86_64.rpm , sha256 : 4bf4b40c101675af2e7190305741f8231385f1ef2e11900e4db10996658bfb2f , size : 13M , build_date : Thu, 22 Apr 2021 02:58:37 UTC    
linux-docs-4.19.186-2.ph3.x86_64.rpm , sha256 : ddb22795fad8c70a44377aa804e831c0598a4f3bbc41f80a322a21e2e2252865 , size : 8.3M , build_date : Thu, 22 Apr 2021 02:58:37 UTC    
linux-drivers-gpu-4.19.186-2.ph3.x86_64.rpm , sha256 : b27becdbb6ffc4fc4874ad5c4de1566979f59c88a46b1a804829060ad7ca86f2 , size : 1.5M , build_date : Thu, 22 Apr 2021 02:58:37 UTC    
linux-drivers-intel-sgx-4.19.186-2.ph3.x86_64.rpm , sha256 : c132e2a957d0ce5186930353cee86d01388181a3d5c05a1f0d841cc2029ab3af , size : 50K , build_date : Thu, 22 Apr 2021 02:58:37 UTC    
linux-drivers-sound-4.19.186-2.ph3.x86_64.rpm , sha256 : 8c6efe99e43861a62e4dbac49a897c8ab2a5df4ca6cf877a984210cac62f7cca , size : 542K , build_date : Thu, 22 Apr 2021 02:58:37 UTC    
linux-esx-4.19.186-2.ph3.x86_64.rpm , sha256 : b5d482437d7930dfe58da8e4ca82ff770f8787dbffa20613ca9f110ebe639f58 , size : 11M , build_date : Thu, 22 Apr 2021 03:50:57 UTC    
linux-esx-devel-4.19.186-2.ph3.x86_64.rpm , sha256 : 24892304c29c50ef97ca0d71717dd42f43b67acf4e040b6105617d511e0fb442 , size : 12M , build_date : Thu, 22 Apr 2021 02:50:00 UTC    
linux-esx-docs-4.19.186-2.ph3.x86_64.rpm , sha256 : d5414974102d9e374ce4b88edcd7ae9879d12d59bb2e63410071e9f779a85d6a , size : 8.2M , build_date : Thu, 22 Apr 2021 02:50:00 UTC    
linux-esx-hmacgen-4.19.186-2.ph3.x86_64.rpm , sha256 : 6660cdd177cc77074926f828a489c73bf2198ac27787ee82c59ef3882cb44228 , size : 38K , build_date : Thu, 22 Apr 2021 02:50:00 UTC    
linux-hmacgen-4.19.186-2.ph3.x86_64.rpm , sha256 : 67cdb8d6bcbab2a70feaa1037649cb1460294ce561ab652f9db493771080d80e , size : 40K , build_date : Thu, 22 Apr 2021 02:58:37 UTC    
linux-oprofile-4.19.186-2.ph3.x86_64.rpm , sha256 : c5a899c34262debc57a98f7db90aea87bc4aadf3322e813925c63012f678afad , size : 55K , build_date : Thu, 22 Apr 2021 02:58:37 UTC    
linux-python3-perf-4.19.186-2.ph3.x86_64.rpm , sha256 : d7332644ebbc4876f3d22006b1ce34c24831fd8d38e6e4bd58fcf8ccc1d54bba , size : 162K , build_date : Thu, 22 Apr 2021 02:58:37 UTC    
linux-rt-4.19.186-2.ph3.x86_64.rpm , sha256 : d24709b99ca17262ec06309554babbc931aa3a4dda13917a2fbb8cdabd008c97 , size : 21M , build_date : Thu, 22 Apr 2021 03:50:54 UTC    
linux-rt-devel-4.19.186-2.ph3.x86_64.rpm , sha256 : 6944e981d6c8974c40bb721b90e66acfec7facc76b085d6fcd2a1e208105d46f , size : 13M , build_date : Thu, 22 Apr 2021 02:54:04 UTC    
linux-rt-docs-4.19.186-2.ph3.x86_64.rpm , sha256 : 7cd930dc27bd61f465204fc039c65241be5032793683901247724bf01ac10f55 , size : 8.2M , build_date : Thu, 22 Apr 2021 02:54:04 UTC    
linux-secure-4.19.186-2.ph3.x86_64.rpm , sha256 : 09c56ca4bcd915de41116379ba6f612a068d26ab973ff22b278c258fda90d367 , size : 23M , build_date : Thu, 22 Apr 2021 03:51:00 UTC    
linux-secure-devel-4.19.186-2.ph3.x86_64.rpm , sha256 : 51165446350ffa6431ead6e4a04985c014b49494d5bc26d2672d04fa2616c90c , size : 13M , build_date : Thu, 22 Apr 2021 02:53:31 UTC    
linux-secure-docs-4.19.186-2.ph3.x86_64.rpm , sha256 : 4a1e0e254f9e0ddfd73f5439e1ffccf2a1cb3ee9680567aac2308d63b16ca122 , size : 8.2M , build_date : Thu, 22 Apr 2021 02:53:31 UTC    
linux-secure-hmacgen-4.19.186-2.ph3.x86_64.rpm , sha256 : d55378c8816e2ed7bb9df8f8aeca940d03add3f2d039fffcaf72ae279464fe39 , size : 29K , build_date : Thu, 22 Apr 2021 02:53:31 UTC    
linux-secure-lkcm-4.19.186-2.ph3.x86_64.rpm , sha256 : dea2ee0806d7d0a150b4f8432df9cc9c243d6dcbe91b8cca42bec722748e9c0a , size : 30K , build_date : Thu, 22 Apr 2021 02:53:31 UTC    
linux-tools-4.19.186-2.ph3.x86_64.rpm , sha256 : ab9ba9185e13a6e83d21cf87b4fb4f9b641c54aebc02b0955c077263cd469ab8 , size : 9.8M , build_date : Thu, 22 Apr 2021 02:58:37 UTC    

