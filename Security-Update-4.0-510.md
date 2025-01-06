



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-4.0-0510
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2023-11-12
  
Affected Release: 4.0

## Details
  
Updates of ['linux-rt', 'openvswitch', 'linux', 'linux-secure', 'linux-aws'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
linux-rt - ['[CVE-2023-5178](https://nvd.nist.gov/vuln/detail/CVE-2023-5178)']
  
linux - ['[CVE-2023-5178](https://nvd.nist.gov/vuln/detail/CVE-2023-5178)']
  
linux-secure - ['[CVE-2023-5178](https://nvd.nist.gov/vuln/detail/CVE-2023-5178)']
  
linux-aws - ['[CVE-2023-5178](https://nvd.nist.gov/vuln/detail/CVE-2023-5178)']

### Important
  
linux-rt - ['[CVE-2023-5717](https://nvd.nist.gov/vuln/detail/CVE-2023-5717)', '[CVE-2023-46813](https://nvd.nist.gov/vuln/detail/CVE-2023-46813)']
  
linux - ['[CVE-2023-5717](https://nvd.nist.gov/vuln/detail/CVE-2023-5717)', '[CVE-2023-46813](https://nvd.nist.gov/vuln/detail/CVE-2023-46813)']
  
linux-secure - ['[CVE-2023-5717](https://nvd.nist.gov/vuln/detail/CVE-2023-5717)', '[CVE-2023-46813](https://nvd.nist.gov/vuln/detail/CVE-2023-46813)']
  
linux-aws - ['[CVE-2023-5717](https://nvd.nist.gov/vuln/detail/CVE-2023-5717)', '[CVE-2023-46813](https://nvd.nist.gov/vuln/detail/CVE-2023-46813)']

### Moderate
  
linux-rt - ['[CVE-2023-45863](https://nvd.nist.gov/vuln/detail/CVE-2023-45863)']
  
openvswitch - ['[CVE-2023-5366](https://nvd.nist.gov/vuln/detail/CVE-2023-5366)']
  
linux - ['[CVE-2023-45863](https://nvd.nist.gov/vuln/detail/CVE-2023-45863)']
  
linux-secure - ['[CVE-2023-45863](https://nvd.nist.gov/vuln/detail/CVE-2023-45863)']
  
linux-aws - ['[CVE-2023-45863](https://nvd.nist.gov/vuln/detail/CVE-2023-45863)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-rt', 'linux', 'linux-secure', 'linux-aws'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-rt-5.10.200-1.ph4.x86_64.rpm | size : 31M , sha256 : 02f59d4b0c4ec9575fc4cd5b382f163996022548f58d2224fc0550e168eed68c , build time : Sun, 12 Nov 2023 04:34:46 UTC
  
linux-rt-devel-5.10.200-1.ph4.x86_64.rpm | size : 12M , sha256 : 98d090b9f866e6865ca6d54d91a91683b2f8bcfcfaac7637f99e07983cae9c9d , build time : Sun, 12 Nov 2023 02:54:25 UTC
  
linux-rt-docs-5.10.200-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 2ee03d36f661a31490c5abe25dd1f0f86b1faaa31f66ebc26cfa6c56c0bbebd9 , build time : Sun, 12 Nov 2023 02:54:25 UTC
  
openvswitch-2.14.0-14.ph4.x86_64.rpm | size : 1.7M , sha256 : 1f4a5ca753e9ff1403f6c079707865ca9350e633536027df7ab93cabb44dcdde , build time : Sun, 12 Nov 2023 02:54:15 UTC
  
openvswitch-devel-2.14.0-14.ph4.x86_64.rpm | size : 128K , sha256 : ca15667dc6a81f114047b5e3c8c994804f73a27e763b08a9d3207747b4244210 , build time : Sun, 12 Nov 2023 02:54:15 UTC
  
openvswitch-devel-static-2.14.0-14.ph4.x86_64.rpm | size : 1.4M , sha256 : 388212d8c0b19b354d39082a64f10dbd805b2cee0f7470873d18dccd80e21cf4 , build time : Sun, 12 Nov 2023 02:54:15 UTC
  
openvswitch-doc-2.14.0-14.ph4.x86_64.rpm | size : 292K , sha256 : 61139b998bac8e7a03195433c40398432bc6e69733063d23458b2bfa8c886c78 , build time : Sun, 12 Nov 2023 02:54:15 UTC
  
linux-5.10.200-1.ph4.x86_64.rpm | size : 32M , sha256 : 40c0174f0ea93da91802d109ff528213ed86b4f590180eaf5d2dc885223b13bf , build time : Sun, 12 Nov 2023 04:34:56 UTC
  
linux-api-headers-5.10.200-1.ph4.noarch.rpm | size : 1.3M , sha256 : 427b71fc81e640ddbf4f047802627aecd397724f46b45cf486b4ac6eddb5d02c , build time : Sun, 12 Nov 2023 02:51:54 UTC
  
linux-aws-5.10.200-1.ph4.x86_64.rpm | size : 25M , sha256 : 51152c74bb2ef38cc42995fcb57f3a4677644d41ac5cd9faaa77732f8631480c , build time : Sun, 12 Nov 2023 02:54:18 UTC
  
linux-aws-devel-5.10.200-1.ph4.x86_64.rpm | size : 12M , sha256 : 4cf72644c7b3a47e75a22b7315e55def327bc35deb614c1bc49d42dba782ecef , build time : Sun, 12 Nov 2023 02:54:18 UTC
  
linux-aws-docs-5.10.200-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 8693e32197ac0a8592f84637df54c6be3a2c807db1e7d83856e32389047a6f73 , build time : Sun, 12 Nov 2023 02:54:18 UTC
  
linux-aws-drivers-gpu-5.10.200-1.ph4.x86_64.rpm | size : 2.3M , sha256 : a0faa154bd9d609058669b3ed15bfe773f1361e7cf9e620605d83d0ac32653a5 , build time : Sun, 12 Nov 2023 02:54:18 UTC
  
linux-aws-oprofile-5.10.200-1.ph4.x86_64.rpm | size : 48K , sha256 : 7383c21be3c31df8519938b79ea3e6f1af1e587cab65238ceaa4016724f06b3f , build time : Sun, 12 Nov 2023 02:54:18 UTC
  
linux-aws-sound-5.10.200-1.ph4.x86_64.rpm | size : 272K , sha256 : 3fbf20e9b5bedbd935a352fd086349bb64acc4622b598fc1c00e328aa08f47a1 , build time : Sun, 12 Nov 2023 02:54:18 UTC
  
linux-devel-5.10.200-1.ph4.x86_64.rpm | size : 12M , sha256 : 79883906e0451627a90049e24cd37492c2339bed83c679106e82c8e58687bc33 , build time : Sun, 12 Nov 2023 02:54:18 UTC
  
linux-docs-5.10.200-1.ph4.x86_64.rpm | size : 7.9M , sha256 : 12cdb91d81dacaf030f66f7bf1f75e4e3e3c42efbe2f91315e79e849d5ebea14 , build time : Sun, 12 Nov 2023 02:54:18 UTC
  
linux-drivers-gpu-5.10.200-1.ph4.x86_64.rpm | size : 3.8M , sha256 : b4516dcd3183fc5b62c9cbf1f12ff6f9ec506850595234c244d7096070d28946 , build time : Sun, 12 Nov 2023 02:54:18 UTC
  
linux-drivers-intel-sgx-5.10.200-1.ph4.x86_64.rpm | size : 64K , sha256 : 1d9df98820b14dbb85e49ff7d620fbf12ca91b98ba9dc60b06262f0fe02cf1ae , build time : Sun, 12 Nov 2023 02:54:18 UTC
  
linux-drivers-sound-5.10.200-1.ph4.x86_64.rpm | size : 664K , sha256 : fd48428725ad7aa63930cad13ae1c94f49bc9ea622fe9b9d154901f43bcf65e8 , build time : Sun, 12 Nov 2023 02:54:18 UTC
  
linux-esx-5.10.200-1.ph4.x86_64.rpm | size : 15M , sha256 : f162eed25dd1f8756a8ab4fa6b396e9d672f5e4c82f1bdbba6f4f549455f2955 , build time : Sun, 12 Nov 2023 04:36:46 UTC
  
linux-esx-devel-5.10.200-1.ph4.x86_64.rpm | size : 11M , sha256 : eb6fdef7026841ac8b5b080673837b6c5cb4f882225bd0f7343e426d5d4726d3 , build time : Sun, 12 Nov 2023 02:54:14 UTC
  
linux-esx-docs-5.10.200-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 5f0992580e8a80d18768de187577030f2dc7b6571bdaaba150d5cac7f3136be0 , build time : Sun, 12 Nov 2023 02:54:14 UTC
  
linux-oprofile-5.10.200-1.ph4.x86_64.rpm | size : 68K , sha256 : ca3ccc72108e4ba76feee08567a91c5ae709040f418871cb983ebd1c388a3fbb , build time : Sun, 12 Nov 2023 02:54:18 UTC
  
linux-python3-perf-5.10.200-1.ph4.x86_64.rpm | size : 176K , sha256 : 777b00ea63ddb48d58d5517d0669376bfc335f7de1b3a6dcafeca6fcf575b589 , build time : Sun, 12 Nov 2023 02:54:18 UTC
  
linux-rt-5.10.200-1.ph4.x86_64.rpm | size : 31M , sha256 : 02f59d4b0c4ec9575fc4cd5b382f163996022548f58d2224fc0550e168eed68c , build time : Sun, 12 Nov 2023 04:34:46 UTC
  
linux-rt-devel-5.10.200-1.ph4.x86_64.rpm | size : 12M , sha256 : 98d090b9f866e6865ca6d54d91a91683b2f8bcfcfaac7637f99e07983cae9c9d , build time : Sun, 12 Nov 2023 02:54:25 UTC
  
linux-rt-docs-5.10.200-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 2ee03d36f661a31490c5abe25dd1f0f86b1faaa31f66ebc26cfa6c56c0bbebd9 , build time : Sun, 12 Nov 2023 02:54:25 UTC
  
linux-secure-5.10.200-1.ph4.x86_64.rpm | size : 26M , sha256 : aa3d7f34731ab7dff587b0cf7989c98743e4e76c403442619c116c620cb617c8 , build time : Sun, 12 Nov 2023 04:34:46 UTC
  
linux-secure-devel-5.10.200-1.ph4.x86_64.rpm | size : 12M , sha256 : 3d8ed9d9047c08f1866e029bc1c59ba637a9c83a1f3ed08e682578efcbe44b3e , build time : Sun, 12 Nov 2023 02:54:13 UTC
  
linux-secure-docs-5.10.200-1.ph4.x86_64.rpm | size : 7.8M , sha256 : bf16fa634cd6429917ba9f62fc63d33304d896e38c7bef36ec02b187ec4b51ae , build time : Sun, 12 Nov 2023 02:54:13 UTC
  
linux-tools-5.10.200-1.ph4.x86_64.rpm | size : 1.7M , sha256 : 89489bdd38015a6a06a3e28832438848a9f1ae092414dc3038e5b20fd8ed4904 , build time : Sun, 12 Nov 2023 02:54:18 UTC
  
linux-secure-5.10.200-1.ph4.x86_64.rpm | size : 26M , sha256 : aa3d7f34731ab7dff587b0cf7989c98743e4e76c403442619c116c620cb617c8 , build time : Sun, 12 Nov 2023 04:34:46 UTC
  
linux-secure-devel-5.10.200-1.ph4.x86_64.rpm | size : 12M , sha256 : 3d8ed9d9047c08f1866e029bc1c59ba637a9c83a1f3ed08e682578efcbe44b3e , build time : Sun, 12 Nov 2023 02:54:13 UTC
  
linux-secure-docs-5.10.200-1.ph4.x86_64.rpm | size : 7.8M , sha256 : bf16fa634cd6429917ba9f62fc63d33304d896e38c7bef36ec02b187ec4b51ae , build time : Sun, 12 Nov 2023 02:54:13 UTC
  
linux-aws-5.10.200-1.ph4.x86_64.rpm | size : 25M , sha256 : 51152c74bb2ef38cc42995fcb57f3a4677644d41ac5cd9faaa77732f8631480c , build time : Sun, 12 Nov 2023 02:54:18 UTC
  
linux-aws-devel-5.10.200-1.ph4.x86_64.rpm | size : 12M , sha256 : 4cf72644c7b3a47e75a22b7315e55def327bc35deb614c1bc49d42dba782ecef , build time : Sun, 12 Nov 2023 02:54:18 UTC
  
linux-aws-docs-5.10.200-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 8693e32197ac0a8592f84637df54c6be3a2c807db1e7d83856e32389047a6f73 , build time : Sun, 12 Nov 2023 02:54:18 UTC
  
linux-aws-drivers-gpu-5.10.200-1.ph4.x86_64.rpm | size : 2.3M , sha256 : a0faa154bd9d609058669b3ed15bfe773f1361e7cf9e620605d83d0ac32653a5 , build time : Sun, 12 Nov 2023 02:54:18 UTC
  
linux-aws-oprofile-5.10.200-1.ph4.x86_64.rpm | size : 48K , sha256 : 7383c21be3c31df8519938b79ea3e6f1af1e587cab65238ceaa4016724f06b3f , build time : Sun, 12 Nov 2023 02:54:18 UTC
  
linux-aws-sound-5.10.200-1.ph4.x86_64.rpm | size : 272K , sha256 : 3fbf20e9b5bedbd935a352fd086349bb64acc4622b598fc1c00e328aa08f47a1 , build time : Sun, 12 Nov 2023 02:54:18 UTC
