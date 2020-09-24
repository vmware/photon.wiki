# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2020-3.0-0144    
Type : Security   
Severity : ['Important']    
Issued on : 2020-09-24   
Affected Versions : Photon OS 3.0    
   
## Details   
An update of {'linux', 'linux-esx', 'linux-aws', 'linux-rt', 'linux-secure'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
linux - ['[CVE-2020-25211](https://nvd.nist.gov/vuln/detail/CVE-2020-25211)']    
linux-esx - ['[CVE-2020-25211](https://nvd.nist.gov/vuln/detail/CVE-2020-25211)']    
linux-aws - ['[CVE-2020-25211](https://nvd.nist.gov/vuln/detail/CVE-2020-25211)']    
linux-rt - ['[CVE-2020-25211](https://nvd.nist.gov/vuln/detail/CVE-2020-25211)']    
linux-secure - ['[CVE-2020-25211](https://nvd.nist.gov/vuln/detail/CVE-2020-25211)']    
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux', 'linux-esx', 'linux-aws', 'linux-rt', 'linux-secure'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-4.19.145-2.ph3.x86_64.rpm , sha256 : 890b8360b06ded54c3637ec65bcc0e23a23f8aba9157e73cff61212495cf5d3e , size : 22M , build_date : Wed, 23 Sep 2020 03:41:45 UTC    
linux-aws-4.19.145-2.ph3.x86_64.rpm , sha256 : f09624f5b119397735245ac7439fc63eb9a05d8df4346c04d301227d62286a14 , size : 17M , build_date : Wed, 23 Sep 2020 02:55:58 UTC    
linux-aws-devel-4.19.145-2.ph3.x86_64.rpm , sha256 : d8bd3459f254664060f47e3766d9945ab413e4b42c9ef438be5b258b79ab73e3 , size : 16M , build_date : Wed, 23 Sep 2020 02:55:58 UTC    
linux-aws-docs-4.19.145-2.ph3.x86_64.rpm , sha256 : 2bdd02e6adf9f9645461e01bb35acb9a88ac8aaefbff7e36f355662f5a7fd49a , size : 8.2M , build_date : Wed, 23 Sep 2020 02:55:58 UTC    
linux-aws-drivers-gpu-4.19.145-2.ph3.x86_64.rpm , sha256 : 9bead77b4590c2e5bed0e46cde6171e11a028256d3190e8e61614ef852992eeb , size : 1.5M , build_date : Wed, 23 Sep 2020 02:55:58 UTC    
linux-aws-hmacgen-4.19.145-2.ph3.x86_64.rpm , sha256 : 2375f2db1c30d48319f8b05c2b334b8774e009b8dc3d3bb206f309d87ef5d7ba , size : 19K , build_date : Wed, 23 Sep 2020 02:55:58 UTC    
linux-aws-oprofile-4.19.145-2.ph3.x86_64.rpm , sha256 : 6c65c244e3dea8da129cc9ecded69f5e1403124c6415048be92fb1c9346dd3dc , size : 34K , build_date : Wed, 23 Sep 2020 02:55:58 UTC    
linux-aws-sound-4.19.145-2.ph3.x86_64.rpm , sha256 : 72ab24346411eab13648f5c0a072790a50cd0ab8269ba61cb32f027f3caf39be , size : 242K , build_date : Wed, 23 Sep 2020 02:55:58 UTC    
linux-devel-4.19.145-2.ph3.x86_64.rpm , sha256 : 3437e8cbece535040de41098a136c3958432a2a7028652a1e9ab39f97ba2e3e2 , size : 13M , build_date : Wed, 23 Sep 2020 02:59:26 UTC    
linux-docs-4.19.145-2.ph3.x86_64.rpm , sha256 : 88180cfb3a85153278651011863f86ac22c901f4f85a97ad375f654c1fd5aee8 , size : 8.3M , build_date : Wed, 23 Sep 2020 02:59:26 UTC    
linux-drivers-gpu-4.19.145-2.ph3.x86_64.rpm , sha256 : 5a8ef2709ba97843dafef8b027220876fe93b958d4b840c0b0391830d547a4ff , size : 1.5M , build_date : Wed, 23 Sep 2020 02:59:26 UTC    
linux-drivers-intel-sgx-4.19.145-2.ph3.x86_64.rpm , sha256 : 6dc60cd1a63f06f29bf93b43aa697dc447bf988624ab666f8bf432cca707483a , size : 46K , build_date : Wed, 23 Sep 2020 02:59:26 UTC    
linux-drivers-sound-4.19.145-2.ph3.x86_64.rpm , sha256 : e18e4d4edfece6a3a0d014647169295ba1f5c8260d90dfefd6d02eee67e017b8 , size : 538K , build_date : Wed, 23 Sep 2020 02:59:26 UTC    
linux-esx-4.19.145-2.ph3.x86_64.rpm , sha256 : 81a3385494ddfb43f8d2917c7fe0d3936ab4187b72347ab41a5da4f4a9d1b333 , size : 11M , build_date : Wed, 23 Sep 2020 03:42:21 UTC    
linux-esx-devel-4.19.145-2.ph3.x86_64.rpm , sha256 : 603897b583a9489dc06d0afeb65e5796773f7c2e585ae14058c3f8026f80171e , size : 12M , build_date : Wed, 23 Sep 2020 02:51:45 UTC    
linux-esx-docs-4.19.145-2.ph3.x86_64.rpm , sha256 : 662cde788fe6d68827e649fd76be9cef91a3bf1f2f3a1906a0615047691fea72 , size : 8.2M , build_date : Wed, 23 Sep 2020 02:51:45 UTC    
linux-esx-hmacgen-4.19.145-2.ph3.x86_64.rpm , sha256 : 77afce7e0a061967e48387aa85e4b4900b74d2346663bd241373460514b169a7 , size : 32K , build_date : Wed, 23 Sep 2020 02:51:45 UTC    
linux-hmacgen-4.19.145-2.ph3.x86_64.rpm , sha256 : 651f8789761a7785ba7f067c48dcbac69c3b8d7b9e7a0fe394dc8e2934be70b5 , size : 36K , build_date : Wed, 23 Sep 2020 02:59:26 UTC    
linux-oprofile-4.19.145-2.ph3.x86_64.rpm , sha256 : b9fe4e49f95b882ca594eb2745ef8f078575546ffb265c6dcede6fdfe26868b9 , size : 51K , build_date : Wed, 23 Sep 2020 02:59:26 UTC    
linux-python3-perf-4.19.145-2.ph3.x86_64.rpm , sha256 : d0164338a152db7cc8693d6652ed2c51a58320d40501329a5ab3f57c05e928ad , size : 158K , build_date : Wed, 23 Sep 2020 02:59:26 UTC    
linux-rt-4.19.145-2.ph3.x86_64.rpm , sha256 : 652725b43b4028bd74c42dd09ec5306a4391662a76a30d53228eec4e7dea6285 , size : 21M , build_date : Wed, 23 Sep 2020 03:42:56 UTC    
linux-rt-devel-4.19.145-2.ph3.x86_64.rpm , sha256 : d791ea3f141c06dbe5f9777efb0ee5d805ee2ad6f84d9068fa0b316f02bee6ca , size : 13M , build_date : Wed, 23 Sep 2020 02:55:43 UTC    
linux-rt-docs-4.19.145-2.ph3.x86_64.rpm , sha256 : 038e1071742776e7edc2c323332ce9a911b6d2f718956378da3f72e1b21c2b0a , size : 8.2M , build_date : Wed, 23 Sep 2020 02:55:43 UTC    
linux-secure-4.19.145-2.ph3.x86_64.rpm , sha256 : f358a58a7ca776a328b1de6b66a2aca28f44e0b65f2397161320edb45569a37b , size : 23M , build_date : Wed, 23 Sep 2020 03:42:25 UTC    
linux-secure-devel-4.19.145-2.ph3.x86_64.rpm , sha256 : 64a2650f02b3af3c908291e7db63aa397296e866b0265a1a37852316022bf47f , size : 13M , build_date : Wed, 23 Sep 2020 02:55:50 UTC    
linux-secure-docs-4.19.145-2.ph3.x86_64.rpm , sha256 : ac44c008a7e2a2a3b017a5df68876607bfe9d28b1a28b659e95ef2a5beb45c3f , size : 8.2M , build_date : Wed, 23 Sep 2020 02:55:50 UTC    
linux-secure-hmacgen-4.19.145-2.ph3.x86_64.rpm , sha256 : c55bcf146d1ddc816beb9f87d65c948b3f76f3a35b0f53a3fb39309b81681c4c , size : 26K , build_date : Wed, 23 Sep 2020 02:55:50 UTC    
linux-secure-lkcm-4.19.145-2.ph3.x86_64.rpm , sha256 : 29188671909913ca0da1a84dad9096d5513b6f9b060a399d47b3cb68a829e447 , size : 28K , build_date : Wed, 23 Sep 2020 02:55:50 UTC    
linux-tools-4.19.145-2.ph3.x86_64.rpm , sha256 : 7810bedd4e0ef6f16c83dbdb1c5bb0db77a96cef2cabbeba55275ff45ecb489d , size : 9.8M , build_date : Wed, 23 Sep 2020 02:59:26 UTC    
