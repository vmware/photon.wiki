



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-4.0-0584
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2024-03-27
  
Affected Release: 4.0

## Details
  
Updates of ['linux-rt', 'nss', 'file', 'linux-aws', 'linux-secure', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
linux-rt - ['[CVE-2024-26584](https://nvd.nist.gov/vuln/detail/CVE-2024-26584)']
  
linux-aws - ['[CVE-2024-26584](https://nvd.nist.gov/vuln/detail/CVE-2024-26584)']
  
linux-secure - ['[CVE-2024-26584](https://nvd.nist.gov/vuln/detail/CVE-2024-26584)']
  
linux - ['[CVE-2024-26584](https://nvd.nist.gov/vuln/detail/CVE-2024-26584)']

### Important
  
linux-rt - ['[CVE-2023-52434](https://nvd.nist.gov/vuln/detail/CVE-2023-52434)']
  
linux-aws - ['[CVE-2023-52434](https://nvd.nist.gov/vuln/detail/CVE-2023-52434)']
  
linux-secure - ['[CVE-2023-52434](https://nvd.nist.gov/vuln/detail/CVE-2023-52434)']
  
linux - ['[CVE-2023-52434](https://nvd.nist.gov/vuln/detail/CVE-2023-52434)']

### Moderate
  
nss - ['[CVE-2023-5388](https://nvd.nist.gov/vuln/detail/CVE-2023-5388)']
  
file - ['[CVE-2022-48554](https://nvd.nist.gov/vuln/detail/CVE-2022-48554)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-rt', 'linux-aws', 'linux-secure', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-rt-5.10.212-1.ph4.x86_64.rpm | size : 31M , sha256 : 2ba8f2fb6cf9e1704ff0c2bf931ae6a17f07f9d45bb574a0810ab0611d7deca5 , build time : Sat, 23 Mar 2024 05:44:42 UTC
  
linux-rt-devel-5.10.212-1.ph4.x86_64.rpm | size : 12M , sha256 : d2f914ab6e707b2f8fc484d07956acf8675564470a714a54d2d8e577f2018422 , build time : Sat, 23 Mar 2024 02:51:16 UTC
  
linux-rt-docs-5.10.212-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 076b7fd957ed627e67daacf0a510aecb183ae4b3aac9d144d586351ed2bb1c61 , build time : Sat, 23 Mar 2024 02:51:16 UTC
  
nss-3.72-5.ph4.x86_64.rpm | size : 620K , sha256 : f5513ead79f4ee8a82f22664cb1d96e0e07add7541123f5b3f7008a9c1b9c814 , build time : Sat, 23 Mar 2024 02:44:22 UTC
  
nss-devel-3.72-5.ph4.x86_64.rpm | size : 428K , sha256 : 9f3d04a699b7c272fd60e78d4a48c056de865f96e60bbcd52e9e8faf45438e27 , build time : Sat, 23 Mar 2024 02:44:22 UTC
  
nss-libs-3.72-5.ph4.x86_64.rpm | size : 948K , sha256 : 5dcf7b2b683e57aba7029f4547052be05bb827616e64f230490e625b21dc7674 , build time : Sat, 23 Mar 2024 02:44:22 UTC
  
file-5.39-3.ph4.x86_64.rpm | size : 36K , sha256 : 5c2aae4d2a11e58a90e191627400f8126715c90c338fdb5c8f83b93f56f977e2 , build time : Sat, 23 Mar 2024 02:42:26 UTC
  
file-devel-5.39-3.ph4.x86_64.rpm | size : 16K , sha256 : b75251e9dac0fd62687aab554040c181c4f39d03e48df1cedc239cfe79c07f62 , build time : Sat, 23 Mar 2024 02:42:26 UTC
  
file-libs-5.39-3.ph4.x86_64.rpm | size : 316K , sha256 : 8a0c4356477b29343593eaf4633748be5644b49aec2ccdf5d878c5812cfa28d4 , build time : Sat, 23 Mar 2024 02:42:26 UTC
  
linux-aws-5.10.212-1.ph4.x86_64.rpm | size : 25M , sha256 : 7b97962d1945fd34f156e5aec2996c31d57dae4aa8bb44633981ce75e258fe70 , build time : Sat, 23 Mar 2024 02:51:13 UTC
  
linux-aws-devel-5.10.212-1.ph4.x86_64.rpm | size : 12M , sha256 : eb8218a931fbbf9ceda778df4d2f5c0df6a3eb0472f61ce5535b4efaa73dbd9b , build time : Sat, 23 Mar 2024 02:51:13 UTC
  
linux-aws-docs-5.10.212-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 95b4a333cc807aaa7e0f8f7559b2dc2a4d9e577716c333723ff611950bbc4d85 , build time : Sat, 23 Mar 2024 02:51:13 UTC
  
linux-aws-drivers-gpu-5.10.212-1.ph4.x86_64.rpm | size : 2.3M , sha256 : 8f8fd37527b61948ef825b616f3a6816ee34216e67de000ea6ff513364a2411f , build time : Sat, 23 Mar 2024 02:51:13 UTC
  
linux-aws-oprofile-5.10.212-1.ph4.x86_64.rpm | size : 48K , sha256 : 568d669b8debc4140e5a2fed41113c4504eb5c7135dba8709fd2070d8605ba17 , build time : Sat, 23 Mar 2024 02:51:13 UTC
  
linux-aws-sound-5.10.212-1.ph4.x86_64.rpm | size : 272K , sha256 : 94dd867b3bc3f15e3328caeb598430fcbf249b7652e37c7bb4eddd7f59bdead1 , build time : Sat, 23 Mar 2024 02:51:13 UTC
  
linux-secure-5.10.212-1.ph4.x86_64.rpm | size : 26M , sha256 : 378cef66ebe524f0b975b3b4c9b42fb2172ec94ffa324220123b2c2156b3e12c , build time : Sat, 23 Mar 2024 05:43:42 UTC
  
linux-secure-devel-5.10.212-1.ph4.x86_64.rpm | size : 12M , sha256 : 76670cf1d8e03577fbd8137865c8dfcd00c93f72df77619971e75547318e4719 , build time : Sat, 23 Mar 2024 02:51:06 UTC
  
linux-secure-docs-5.10.212-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 1beb5bc4acfe5eb08c91a614bc82460ca72aa4df4aef0e5126e3b04e1eb5db37 , build time : Sat, 23 Mar 2024 02:51:06 UTC
  
linux-5.10.212-1.ph4.x86_64.rpm | size : 32M , sha256 : 7c8e4b21b9f714192668c7f0d2421442b1b0089d15cae596b33570a6950b07ec , build time : Sat, 23 Mar 2024 05:45:51 UTC
  
linux-aws-5.10.212-1.ph4.x86_64.rpm | size : 25M , sha256 : 7b97962d1945fd34f156e5aec2996c31d57dae4aa8bb44633981ce75e258fe70 , build time : Sat, 23 Mar 2024 02:51:13 UTC
  
linux-aws-devel-5.10.212-1.ph4.x86_64.rpm | size : 12M , sha256 : eb8218a931fbbf9ceda778df4d2f5c0df6a3eb0472f61ce5535b4efaa73dbd9b , build time : Sat, 23 Mar 2024 02:51:13 UTC
  
linux-aws-docs-5.10.212-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 95b4a333cc807aaa7e0f8f7559b2dc2a4d9e577716c333723ff611950bbc4d85 , build time : Sat, 23 Mar 2024 02:51:13 UTC
  
linux-aws-drivers-gpu-5.10.212-1.ph4.x86_64.rpm | size : 2.3M , sha256 : 8f8fd37527b61948ef825b616f3a6816ee34216e67de000ea6ff513364a2411f , build time : Sat, 23 Mar 2024 02:51:13 UTC
  
linux-aws-oprofile-5.10.212-1.ph4.x86_64.rpm | size : 48K , sha256 : 568d669b8debc4140e5a2fed41113c4504eb5c7135dba8709fd2070d8605ba17 , build time : Sat, 23 Mar 2024 02:51:13 UTC
  
linux-aws-sound-5.10.212-1.ph4.x86_64.rpm | size : 272K , sha256 : 94dd867b3bc3f15e3328caeb598430fcbf249b7652e37c7bb4eddd7f59bdead1 , build time : Sat, 23 Mar 2024 02:51:13 UTC
  
linux-devel-5.10.212-1.ph4.x86_64.rpm | size : 12M , sha256 : 50827e1f187676a31e19bc4f414b858e0c40554f5ee72deead193fec39ac509c , build time : Sat, 23 Mar 2024 02:51:14 UTC
  
linux-docs-5.10.212-1.ph4.x86_64.rpm | size : 7.9M , sha256 : 748547882ab17f050b2091e99fbe1f0f2a8ab8a6897ff568fa20f4b73dc0abb5 , build time : Sat, 23 Mar 2024 02:51:14 UTC
  
linux-drivers-gpu-5.10.212-1.ph4.x86_64.rpm | size : 3.8M , sha256 : 9ed2fca9e52399cd62f88c5e9c552bd0a4b30cdbfc34ba39a86eb03554c9c950 , build time : Sat, 23 Mar 2024 02:51:14 UTC
  
linux-drivers-intel-sgx-5.10.212-1.ph4.x86_64.rpm | size : 64K , sha256 : 03ff51e526bcd6f089e015d17b4cdd4db3cf470b47f788b4f65679936949ed9a , build time : Sat, 23 Mar 2024 02:51:14 UTC
  
linux-drivers-sound-5.10.212-1.ph4.x86_64.rpm | size : 668K , sha256 : 73fc1ea6a6656076129b2c5a266fec0323170944c780cdedc3bbbcce5fd8d2a5 , build time : Sat, 23 Mar 2024 02:51:14 UTC
  
linux-esx-5.10.212-1.ph4.x86_64.rpm | size : 14M , sha256 : 6702174a3dc02c15250f63439049a2869a15d66f1f4685c2e67b5505288a40b9 , build time : Sat, 23 Mar 2024 05:44:35 UTC
  
linux-esx-devel-5.10.212-1.ph4.x86_64.rpm | size : 11M , sha256 : b88a74546054d7ad4e247dcadbaf6d195a7446438e13ff1334dbebb3fae1adf5 , build time : Sat, 23 Mar 2024 02:51:08 UTC
  
linux-esx-docs-5.10.212-1.ph4.x86_64.rpm | size : 7.9M , sha256 : 4a66ecc2b18455c72a2fbbb213535c6d06a50b06664b761a43a62030e9dc29eb , build time : Sat, 23 Mar 2024 02:51:08 UTC
  
linux-oprofile-5.10.212-1.ph4.x86_64.rpm | size : 72K , sha256 : e58aa56cef0448bdc1b31813a89e2f6c68be2e1748667ad1970811b70f3228b2 , build time : Sat, 23 Mar 2024 02:51:14 UTC
  
linux-python3-perf-5.10.212-1.ph4.x86_64.rpm | size : 176K , sha256 : 997d8e39b61fb8d9d15522e1ae75335bcdf791760c2575af88a8712dea568110 , build time : Sat, 23 Mar 2024 02:51:14 UTC
  
linux-rt-5.10.212-1.ph4.x86_64.rpm | size : 31M , sha256 : 2ba8f2fb6cf9e1704ff0c2bf931ae6a17f07f9d45bb574a0810ab0611d7deca5 , build time : Sat, 23 Mar 2024 05:44:42 UTC
  
linux-rt-devel-5.10.212-1.ph4.x86_64.rpm | size : 12M , sha256 : d2f914ab6e707b2f8fc484d07956acf8675564470a714a54d2d8e577f2018422 , build time : Sat, 23 Mar 2024 02:51:16 UTC
  
linux-rt-docs-5.10.212-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 076b7fd957ed627e67daacf0a510aecb183ae4b3aac9d144d586351ed2bb1c61 , build time : Sat, 23 Mar 2024 02:51:16 UTC
  
linux-secure-5.10.212-1.ph4.x86_64.rpm | size : 26M , sha256 : 378cef66ebe524f0b975b3b4c9b42fb2172ec94ffa324220123b2c2156b3e12c , build time : Sat, 23 Mar 2024 05:43:42 UTC
  
linux-secure-devel-5.10.212-1.ph4.x86_64.rpm | size : 12M , sha256 : 76670cf1d8e03577fbd8137865c8dfcd00c93f72df77619971e75547318e4719 , build time : Sat, 23 Mar 2024 02:51:06 UTC
  
linux-secure-docs-5.10.212-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 1beb5bc4acfe5eb08c91a614bc82460ca72aa4df4aef0e5126e3b04e1eb5db37 , build time : Sat, 23 Mar 2024 02:51:06 UTC
  
linux-tools-5.10.212-1.ph4.x86_64.rpm | size : 1.7M , sha256 : 5641382c3a73bd75a6ea29da8badddc7706fee2c2002d8106cd870743770906e , build time : Sat, 23 Mar 2024 02:51:14 UTC
