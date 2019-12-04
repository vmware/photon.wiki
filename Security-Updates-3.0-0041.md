# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-3.0-0041    
Type : Security   
Severity : {'Critical', 'Important'}    
Issued on : 2019-11-19   
Affected Versions : Photon OS 3.0    
   
## Details   
An update of {'libarchive', 'linux-esx', 'linux-aws', 'linux', 'linux-secure'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
linux - ['[CVE-2019-18814](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-18814)']    
linux-aws - ['[CVE-2019-18814](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-18814)']    
linux-esx - ['[CVE-2019-18814](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-18814)']    
linux-secure - ['[CVE-2019-18814](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-18814)']    
### Important    
libarchive - ['[CVE-2019-18408](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-18408)']    
linux-esx - ['[CVE-2019-18813](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-18813)']    
linux-aws - ['[CVE-2019-18813](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-18813)']    
linux - ['[CVE-2019-18813](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-18813)']    
linux-secure - ['[CVE-2019-18813](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-18813)']    
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux-esx', 'linux-aws', 'linux', 'linux-secure'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
libarchive-3.3.3-4.ph3.x86_64.rpm , sha256 : 4c8d82a124ecca1f1e0a203b9af9f398b20a2855ab2d9791e43367e91c94d11c , size : 370K , build_date : Tue, 19 Nov 2019 00:40:31 UTC    
libarchive-devel-3.3.3-4.ph3.x86_64.rpm , sha256 : b1e70b15b6950285629057d78e31a97a586c88e8fc2e59cdeebc9829ecba3d49 , size : 162K , build_date : Tue, 19 Nov 2019 00:40:31 UTC    
libarchive-debuginfo-3.3.3-4.ph3.x86_64.rpm , sha256 : e92d758a1501c1671c9f4eab499d64711cc0d833f64fa57da05c1f34370edb2b , size : 1.6M , build_date : Tue, 19 Nov 2019 00:40:31 UTC    
libarchive-debuginfo-3.3.3-4.ph3.aarch64.rpm , sha256 : 5cdff37fd8a433d5a8305aefc29c50d588f281ccb1e0dd379d766588c2afc232 , size : 1.6M , build_date : Tue, 19 Nov 2019 00:46:49 UTC    
libarchive-devel-3.3.3-4.ph3.aarch64.rpm , sha256 : 9d9cc9b73262240ca201922364d1141d8e52de2a427e45361e81d1b7b27ada95 , size : 162K , build_date : Tue, 19 Nov 2019 00:46:49 UTC    
libarchive-3.3.3-4.ph3.aarch64.rpm , sha256 : 9ecd69c1fbbe4ed6facfbc9499c3e8e2879e96ea9d2d9368bd9c5a3f9fe844c1 , size : 335K , build_date : Tue, 19 Nov 2019 00:46:49 UTC    
linux-esx-docs-4.19.84-1.ph3.x86_64.rpm , sha256 : e4edd986946e5e0f7739f508196c133eb23267611510877d9897cdc0c530d56f , size : 8.2M , build_date : Tue, 19 Nov 2019 01:11:20 UTC    
linux-esx-4.19.84-1.ph3.x86_64.rpm , sha256 : d5cba32652f4d0e2fc0d9669edc494358a37b10c483b6b51629077af83277d44 , size : 9.7M , build_date : Tue, 19 Nov 2019 04:10:43 UTC    
linux-esx-debuginfo-4.19.84-1.ph3.x86_64.rpm , sha256 : e8260489f1f5fcb3d9b744cbc071913b98782aaef247a8a4f9d8d2ea6ceea492 , size : 247M , build_date : Tue, 19 Nov 2019 01:11:20 UTC    
linux-esx-devel-4.19.84-1.ph3.x86_64.rpm , sha256 : ffe8c688e65aa0233e2234c984ff46dae23b0f32e4d6d470e2376444a4615939 , size : 12M , build_date : Tue, 19 Nov 2019 01:11:20 UTC    
linux-aws-oprofile-4.19.84-1.ph3.x86_64.rpm , sha256 : 731a06a1f49b038e69af6c022e4f17160661aeff730b184dcdcbc2b77c34f927 , size : 31K , build_date : Tue, 19 Nov 2019 01:13:26 UTC    
linux-aws-devel-4.19.84-1.ph3.x86_64.rpm , sha256 : 396523f092473f0c867992f93259f361381b37f8b1d943a474177bb521fb4c3e , size : 16M , build_date : Tue, 19 Nov 2019 01:13:26 UTC    
linux-aws-debuginfo-4.19.84-1.ph3.x86_64.rpm , sha256 : 5aba585a9c7e5498cd6dba4dd5376c61ea88d487c13bad64ae69914b61c8d4f8 , size : 467M , build_date : Tue, 19 Nov 2019 01:13:26 UTC    
linux-aws-drivers-gpu-4.19.84-1.ph3.x86_64.rpm , sha256 : ffd8972324b0c2996fc87f0bd6c730c5541717db87587f67d33376ee8ed38533 , size : 1.5M , build_date : Tue, 19 Nov 2019 01:13:26 UTC    
linux-aws-docs-4.19.84-1.ph3.x86_64.rpm , sha256 : 3ba9ebec82559b61468da520ed501a276ec95f52c3509ac03ca34cee1e1469c7 , size : 8.2M , build_date : Tue, 19 Nov 2019 01:13:26 UTC    
linux-aws-4.19.84-1.ph3.x86_64.rpm , sha256 : 50e8057554f8dc56ea5feaad99f6738f004d6d772582c25cb0f1b485d31307fc , size : 17M , build_date : Tue, 19 Nov 2019 04:11:05 UTC    
linux-aws-sound-4.19.84-1.ph3.x86_64.rpm , sha256 : 32791ba2cdcaa614262bb2122cb52cea2526eac6316a86cef1c088a6b328afaf , size : 238K , build_date : Tue, 19 Nov 2019 01:13:26 UTC    
linux-api-headers-4.19.84-1.ph3.noarch.rpm , sha256 : 0f86d9acf3863b8d28a9cfc5a544513a2ce697e020ebd9796fc1440c0e21efe7 , size : 1.4M , build_date : Tue, 19 Nov 2019 00:38:55 UTC    
linux-esx-docs-4.19.84-1.ph3.x86_64.rpm , sha256 : e4edd986946e5e0f7739f508196c133eb23267611510877d9897cdc0c530d56f , size : 8.2M , build_date : Tue, 19 Nov 2019 01:11:20 UTC    
linux-docs-4.19.84-1.ph3.x86_64.rpm , sha256 : 3dafb0e3967270453589907f853e09adb01e6c1c8dca31b8d1ee672b60777825 , size : 8.2M , build_date : Tue, 19 Nov 2019 01:16:17 UTC    
linux-esx-4.19.84-1.ph3.x86_64.rpm , sha256 : d5cba32652f4d0e2fc0d9669edc494358a37b10c483b6b51629077af83277d44 , size : 9.7M , build_date : Tue, 19 Nov 2019 04:10:43 UTC    
linux-secure-debuginfo-4.19.84-1.ph3.x86_64.rpm , sha256 : 6ef9463112767a0302f3222fadecc2e082a74d1976b9d7024641e5c4afa84fac , size : 204M , build_date : Tue, 19 Nov 2019 01:10:34 UTC    
linux-oprofile-4.19.84-1.ph3.x86_64.rpm , sha256 : e47cf26331c36a55c215150e8208153aea7bd74a665667e37b1a849f65cdcdc0 , size : 46K , build_date : Tue, 19 Nov 2019 01:16:17 UTC    
linux-tools-4.19.84-1.ph3.x86_64.rpm , sha256 : dc5abf1a211f818d9333161978a4c84caabf136b6659edf82ddc0fb33c1c142f , size : 9.7M , build_date : Tue, 19 Nov 2019 01:16:17 UTC    
linux-aws-oprofile-4.19.84-1.ph3.x86_64.rpm , sha256 : 731a06a1f49b038e69af6c022e4f17160661aeff730b184dcdcbc2b77c34f927 , size : 31K , build_date : Tue, 19 Nov 2019 01:13:26 UTC    
linux-esx-debuginfo-4.19.84-1.ph3.x86_64.rpm , sha256 : e8260489f1f5fcb3d9b744cbc071913b98782aaef247a8a4f9d8d2ea6ceea492 , size : 247M , build_date : Tue, 19 Nov 2019 01:11:20 UTC    
linux-aws-devel-4.19.84-1.ph3.x86_64.rpm , sha256 : 396523f092473f0c867992f93259f361381b37f8b1d943a474177bb521fb4c3e , size : 16M , build_date : Tue, 19 Nov 2019 01:13:26 UTC    
linux-aws-debuginfo-4.19.84-1.ph3.x86_64.rpm , sha256 : 5aba585a9c7e5498cd6dba4dd5376c61ea88d487c13bad64ae69914b61c8d4f8 , size : 467M , build_date : Tue, 19 Nov 2019 01:13:26 UTC    
linux-secure-4.19.84-1.ph3.x86_64.rpm , sha256 : 551ccf1a19c7ea46b40f184a8f2933f2656aec5c4cb2cb6eb013f5a2da39aba7 , size : 23M , build_date : Tue, 19 Nov 2019 04:10:54 UTC    
linux-aws-drivers-gpu-4.19.84-1.ph3.x86_64.rpm , sha256 : ffd8972324b0c2996fc87f0bd6c730c5541717db87587f67d33376ee8ed38533 , size : 1.5M , build_date : Tue, 19 Nov 2019 01:13:26 UTC    
linux-aws-docs-4.19.84-1.ph3.x86_64.rpm , sha256 : 3ba9ebec82559b61468da520ed501a276ec95f52c3509ac03ca34cee1e1469c7 , size : 8.2M , build_date : Tue, 19 Nov 2019 01:13:26 UTC    
linux-secure-docs-4.19.84-1.ph3.x86_64.rpm , sha256 : 951960f9692212060d1071d758659858e00be81396b89bc7ef3cd6f8835d21de , size : 8.2M , build_date : Tue, 19 Nov 2019 01:10:34 UTC    
linux-debuginfo-4.19.84-1.ph3.x86_64.rpm , sha256 : 8aa97323fb91197350efee38031b6a78a166b8c0b2e3e3b937560417f078b517 , size : 561M , build_date : Tue, 19 Nov 2019 01:16:17 UTC    
linux-drivers-sound-4.19.84-1.ph3.x86_64.rpm , sha256 : ef6a97afd1fef671a0b8df9e31a0b005289eaf99c34ab5a7f6630ed9fc606564 , size : 532K , build_date : Tue, 19 Nov 2019 01:16:17 UTC    
linux-aws-4.19.84-1.ph3.x86_64.rpm , sha256 : 50e8057554f8dc56ea5feaad99f6738f004d6d772582c25cb0f1b485d31307fc , size : 17M , build_date : Tue, 19 Nov 2019 04:11:05 UTC    
linux-devel-4.19.84-1.ph3.x86_64.rpm , sha256 : 6e8e4a8a710604ed5fc1abf1dd486dbdd5ef6b4b4f04a07c5331478180b5d81c , size : 13M , build_date : Tue, 19 Nov 2019 01:16:17 UTC    
linux-secure-lkcm-4.19.84-1.ph3.x86_64.rpm , sha256 : 43cb78bdfd0db6f89c4e705d730068a611e6069347802bb876a3c0e0fbee05f2 , size : 25K , build_date : Tue, 19 Nov 2019 01:10:34 UTC    
linux-esx-devel-4.19.84-1.ph3.x86_64.rpm , sha256 : ffe8c688e65aa0233e2234c984ff46dae23b0f32e4d6d470e2376444a4615939 , size : 12M , build_date : Tue, 19 Nov 2019 01:11:20 UTC    
linux-secure-devel-4.19.84-1.ph3.x86_64.rpm , sha256 : bf6fce018daddd2bcdb1c15ba27398eb34b231da824efbaec8841a3b666797cb , size : 13M , build_date : Tue, 19 Nov 2019 01:10:34 UTC    
linux-drivers-gpu-4.19.84-1.ph3.x86_64.rpm , sha256 : c0590ade67f5e7fb3da98dec9c757fb7921292cd41c41c133d4a9afda0e6b462 , size : 1.5M , build_date : Tue, 19 Nov 2019 01:16:17 UTC    
linux-4.19.84-1.ph3.x86_64.rpm , sha256 : 54d18978c405ebf2c0e98766031e16611b184eac4642a5a6c971feafcf12c8c4 , size : 21M , build_date : Tue, 19 Nov 2019 04:10:32 UTC    
linux-aws-sound-4.19.84-1.ph3.x86_64.rpm , sha256 : 32791ba2cdcaa614262bb2122cb52cea2526eac6316a86cef1c088a6b328afaf , size : 238K , build_date : Tue, 19 Nov 2019 01:13:26 UTC    
linux-api-headers-4.19.84-1.ph3.noarch.rpm , sha256 : 541d4d291fa4bd85efa9b6e06840abe95a4e9bf41aabb5eb69b9be7fcef15491 , size : 1.3M , build_date : Tue, 19 Nov 2019 00:45:41 UTC    
linux-debuginfo-4.19.84-1.ph3.aarch64.rpm , sha256 : 3fc42f6ea4dbe3c08bd0cd3d3fd0509b214a174ecf1ac41a982a1fdbb663126c , size : 368M , build_date : Tue, 19 Nov 2019 01:12:08 UTC    
linux-drivers-sound-4.19.84-1.ph3.aarch64.rpm , sha256 : a00eb1e1c0d7723575831ecff1dfc10adda3b50f163690dc66125872a976d961 , size : 362K , build_date : Tue, 19 Nov 2019 01:12:08 UTC    
linux-devel-4.19.84-1.ph3.aarch64.rpm , sha256 : 293a3a60313fa283d7bf5dcb4790dfe81a0c04bf5f2e4958d867985a5aaa743a , size : 13M , build_date : Tue, 19 Nov 2019 01:12:08 UTC    
linux-dtb-rpi3-4.19.84-1.ph3.aarch64.rpm , sha256 : 4ff4a410b0b2b520c966498aee46f261ea02f30b1a9b58c7282b9564e8ee3ba8 , size : 32K , build_date : Tue, 19 Nov 2019 01:12:08 UTC    
linux-dtb-ls1012afrwy-4.19.84-1.ph3.aarch64.rpm , sha256 : 92eec827932f508d12656976efe906763bde82ce0109d93ccca0da028552578b , size : 33K , build_date : Tue, 19 Nov 2019 01:12:08 UTC    
linux-4.19.84-1.ph3.aarch64.rpm , sha256 : dc2d794292f0432c66fca887302d6f48fcf6528692482bcdf095216ddaeaf6b3 , size : 22M , build_date : Tue, 19 Nov 2019 01:12:08 UTC    
linux-tools-4.19.84-1.ph3.aarch64.rpm , sha256 : c6018ca83d154d82d20e3846ab3209cd051b14387afe75240495cdc454320b9d , size : 9.5M , build_date : Tue, 19 Nov 2019 01:12:08 UTC    
linux-docs-4.19.84-1.ph3.aarch64.rpm , sha256 : 685efe2e23b0677634a208469e77a65ec2a06d5ab837342cf2f5b6c67a7c1619 , size : 8.2M , build_date : Tue, 19 Nov 2019 01:12:08 UTC    
linux-drivers-gpu-4.19.84-1.ph3.aarch64.rpm , sha256 : bbef8cc230f6f34220f4ebf24863320d2a2b94f7801396b801153e1615e675ab , size : 126K , build_date : Tue, 19 Nov 2019 01:12:08 UTC    
linux-secure-debuginfo-4.19.84-1.ph3.x86_64.rpm , sha256 : 6ef9463112767a0302f3222fadecc2e082a74d1976b9d7024641e5c4afa84fac , size : 204M , build_date : Tue, 19 Nov 2019 01:10:34 UTC    
linux-secure-4.19.84-1.ph3.x86_64.rpm , sha256 : 551ccf1a19c7ea46b40f184a8f2933f2656aec5c4cb2cb6eb013f5a2da39aba7 , size : 23M , build_date : Tue, 19 Nov 2019 04:10:54 UTC    
linux-secure-docs-4.19.84-1.ph3.x86_64.rpm , sha256 : 951960f9692212060d1071d758659858e00be81396b89bc7ef3cd6f8835d21de , size : 8.2M , build_date : Tue, 19 Nov 2019 01:10:34 UTC    
linux-secure-lkcm-4.19.84-1.ph3.x86_64.rpm , sha256 : 43cb78bdfd0db6f89c4e705d730068a611e6069347802bb876a3c0e0fbee05f2 , size : 25K , build_date : Tue, 19 Nov 2019 01:10:34 UTC    
linux-secure-devel-4.19.84-1.ph3.x86_64.rpm , sha256 : bf6fce018daddd2bcdb1c15ba27398eb34b231da824efbaec8841a3b666797cb , size : 13M , build_date : Tue, 19 Nov 2019 01:10:34 UTC    
