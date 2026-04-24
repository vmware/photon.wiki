



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2025-4.0-0814
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2025-06-11
  
Affected Release: 4.0

## Details
  
Updates of ['linux-aws', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
linux - ['[CVE-2024-38541](https://nvd.nist.gov/vuln/detail/CVE-2024-38541)']

### Important
  
linux - ['[CVE-2022-49063](https://nvd.nist.gov/vuln/detail/CVE-2022-49063)', '[CVE-2025-37913](https://nvd.nist.gov/vuln/detail/CVE-2025-37913)', '[CVE-2025-38000](https://nvd.nist.gov/vuln/detail/CVE-2025-38000)', '[CVE-2025-38052](https://nvd.nist.gov/vuln/detail/CVE-2025-38052)', '[CVE-2025-38079](https://nvd.nist.gov/vuln/detail/CVE-2025-38079)', '[CVE-2025-37915](https://nvd.nist.gov/vuln/detail/CVE-2025-37915)', '[CVE-2025-38051](https://nvd.nist.gov/vuln/detail/CVE-2025-38051)', '[CVE-2025-37927](https://nvd.nist.gov/vuln/detail/CVE-2025-37927)', '[CVE-2025-37890](https://nvd.nist.gov/vuln/detail/CVE-2025-37890)', '[CVE-2025-38004](https://nvd.nist.gov/vuln/detail/CVE-2025-38004)', '[CVE-2025-37819](https://nvd.nist.gov/vuln/detail/CVE-2025-37819)', '[CVE-2025-37914](https://nvd.nist.gov/vuln/detail/CVE-2025-37914)', '[CVE-2025-38024](https://nvd.nist.gov/vuln/detail/CVE-2025-38024)', '[CVE-2025-37991](https://nvd.nist.gov/vuln/detail/CVE-2025-37991)', '[CVE-2025-37923](https://nvd.nist.gov/vuln/detail/CVE-2025-37923)', '[CVE-2024-53203](https://nvd.nist.gov/vuln/detail/CVE-2024-53203)']

### Moderate
  
linux-aws - ['[CVE-2024-43863](https://nvd.nist.gov/vuln/detail/CVE-2024-43863)']
  
linux - ['[CVE-2025-38075](https://nvd.nist.gov/vuln/detail/CVE-2025-38075)', '[CVE-2025-38035](https://nvd.nist.gov/vuln/detail/CVE-2025-38035)', '[CVE-2025-37995](https://nvd.nist.gov/vuln/detail/CVE-2025-37995)', '[CVE-2025-37998](https://nvd.nist.gov/vuln/detail/CVE-2025-37998)', '[CVE-2025-38044](https://nvd.nist.gov/vuln/detail/CVE-2025-38044)', '[CVE-2025-38001](https://nvd.nist.gov/vuln/detail/CVE-2025-38001)', '[CVE-2025-37997](https://nvd.nist.gov/vuln/detail/CVE-2025-37997)', '[CVE-2025-38066](https://nvd.nist.gov/vuln/detail/CVE-2025-38066)', '[CVE-2025-38009](https://nvd.nist.gov/vuln/detail/CVE-2025-38009)', '[CVE-2025-37990](https://nvd.nist.gov/vuln/detail/CVE-2025-37990)', '[CVE-2025-37994](https://nvd.nist.gov/vuln/detail/CVE-2025-37994)', '[CVE-2025-38034](https://nvd.nist.gov/vuln/detail/CVE-2025-38034)', '[CVE-2024-46751](https://nvd.nist.gov/vuln/detail/CVE-2024-46751)', '[CVE-2025-37930](https://nvd.nist.gov/vuln/detail/CVE-2025-37930)', '[CVE-2025-38061](https://nvd.nist.gov/vuln/detail/CVE-2025-38061)', '[CVE-2025-37909](https://nvd.nist.gov/vuln/detail/CVE-2025-37909)', '[CVE-2025-37992](https://nvd.nist.gov/vuln/detail/CVE-2025-37992)', '[CVE-2025-38094](https://nvd.nist.gov/vuln/detail/CVE-2025-38094)', '[CVE-2025-38058](https://nvd.nist.gov/vuln/detail/CVE-2025-38058)', '[CVE-2025-38003](https://nvd.nist.gov/vuln/detail/CVE-2025-38003)', '[CVE-2024-43863](https://nvd.nist.gov/vuln/detail/CVE-2024-43863)', '[CVE-2025-38078](https://nvd.nist.gov/vuln/detail/CVE-2025-38078)', '[CVE-2025-37970](https://nvd.nist.gov/vuln/detail/CVE-2025-37970)', '[CVE-2025-37969](https://nvd.nist.gov/vuln/detail/CVE-2025-37969)', '[CVE-2025-38005](https://nvd.nist.gov/vuln/detail/CVE-2025-38005)', '[CVE-2025-38023](https://nvd.nist.gov/vuln/detail/CVE-2025-38023)', '[CVE-2025-38037](https://nvd.nist.gov/vuln/detail/CVE-2025-38037)', '[CVE-2025-38065](https://nvd.nist.gov/vuln/detail/CVE-2025-38065)', '[CVE-2025-38072](https://nvd.nist.gov/vuln/detail/CVE-2025-38072)', '[CVE-2025-37949](https://nvd.nist.gov/vuln/detail/CVE-2025-37949)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-aws', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-aws-5.10.238-1.ph4.x86_64.rpm | size : 25M , sha256 : 9339b95538ff8d368d0c0218f0116c56efb540e1cd3c4814b0ca2ca293ee44ca , build time : Wed, 11 Jun 2025 20:20:21 UTC
  
linux-aws-devel-5.10.238-1.ph4.x86_64.rpm | size : 12M , sha256 : 103b0a5fd935af6e4e1942a1b357d7494f37155c67b881eee25c3e7ffec59f7c , build time : Wed, 11 Jun 2025 20:20:21 UTC
  
linux-aws-docs-5.10.238-1.ph4.x86_64.rpm | size : 7.8M , sha256 : f5e91a39a14ecb34e600ad9472280b4a6b9ba4beb96a19e0e61b6a77e8614864 , build time : Wed, 11 Jun 2025 20:20:21 UTC
  
linux-aws-drivers-gpu-5.10.238-1.ph4.x86_64.rpm | size : 2.3M , sha256 : 3106bd14392a86b29c30c9acf9eb107f95e1d6aa425dfdf44a9a43d67161fa35 , build time : Wed, 11 Jun 2025 20:20:21 UTC
  
linux-aws-oprofile-5.10.238-1.ph4.x86_64.rpm | size : 56K , sha256 : cb6334238e7227188349544328a541aed90154bebeb7d0081887f5cc84c5f011 , build time : Wed, 11 Jun 2025 20:20:21 UTC
  
linux-aws-sound-5.10.238-1.ph4.x86_64.rpm | size : 280K , sha256 : 66f99ac391da4443fe4fd30f32b3a5444f85ef5bd1defdb30a4394af5dca9b25 , build time : Wed, 11 Jun 2025 20:20:21 UTC
  
linux-5.10.238-1.ph4.x86_64.rpm | size : 32M , sha256 : 7c947c6f3ebca3b1eda4d2d47bb4b67d213419eceec3f76e22281b2e7d7d2140 , build time : Wed, 11 Jun 2025 21:43:45 UTC
  
linux-aws-5.10.238-1.ph4.x86_64.rpm | size : 25M , sha256 : 9339b95538ff8d368d0c0218f0116c56efb540e1cd3c4814b0ca2ca293ee44ca , build time : Wed, 11 Jun 2025 20:20:21 UTC
  
linux-aws-devel-5.10.238-1.ph4.x86_64.rpm | size : 12M , sha256 : 103b0a5fd935af6e4e1942a1b357d7494f37155c67b881eee25c3e7ffec59f7c , build time : Wed, 11 Jun 2025 20:20:21 UTC
  
linux-aws-docs-5.10.238-1.ph4.x86_64.rpm | size : 7.8M , sha256 : f5e91a39a14ecb34e600ad9472280b4a6b9ba4beb96a19e0e61b6a77e8614864 , build time : Wed, 11 Jun 2025 20:20:21 UTC
  
linux-aws-drivers-gpu-5.10.238-1.ph4.x86_64.rpm | size : 2.3M , sha256 : 3106bd14392a86b29c30c9acf9eb107f95e1d6aa425dfdf44a9a43d67161fa35 , build time : Wed, 11 Jun 2025 20:20:21 UTC
  
linux-aws-oprofile-5.10.238-1.ph4.x86_64.rpm | size : 56K , sha256 : cb6334238e7227188349544328a541aed90154bebeb7d0081887f5cc84c5f011 , build time : Wed, 11 Jun 2025 20:20:21 UTC
  
linux-aws-sound-5.10.238-1.ph4.x86_64.rpm | size : 280K , sha256 : 66f99ac391da4443fe4fd30f32b3a5444f85ef5bd1defdb30a4394af5dca9b25 , build time : Wed, 11 Jun 2025 20:20:21 UTC
  
linux-devel-5.10.238-1.ph4.x86_64.rpm | size : 12M , sha256 : f592e3fafbed8953fd336d654230e2a59f2711835860cac44cffd3c1f069cb20 , build time : Wed, 11 Jun 2025 20:20:21 UTC
  
linux-docs-5.10.238-1.ph4.x86_64.rpm | size : 7.9M , sha256 : 36340c5026476686b68f65303bba69a492ffbb8da1f38ddd3d35db0f87e26b1c , build time : Wed, 11 Jun 2025 20:20:21 UTC
  
linux-drivers-gpu-5.10.238-1.ph4.x86_64.rpm | size : 3.8M , sha256 : b527bd86dfed5059b27f0c94b37bd64a43fd4becf8e11899ee45e9b0c8bc3754 , build time : Wed, 11 Jun 2025 20:20:21 UTC
  
linux-drivers-intel-sgx-5.10.238-1.ph4.x86_64.rpm | size : 72K , sha256 : 416bdb701179c0c6e58ac5be83a6e67fda8147100b9f448e26fc16e8a160ed39 , build time : Wed, 11 Jun 2025 20:20:21 UTC
  
linux-drivers-sound-5.10.238-1.ph4.x86_64.rpm | size : 676K , sha256 : 920f070c1d228a7a5769cec07899e2f82a04ba7a24cf0d228d0b9436166a9dab , build time : Wed, 11 Jun 2025 20:20:21 UTC
  
linux-esx-5.10.238-1.ph4.x86_64.rpm | size : 14M , sha256 : 72b6083d007f115059e2eb0a99c1e3f5829bc657ebdc0685e471fad6e3904323 , build time : Wed, 11 Jun 2025 21:44:31 UTC
  
linux-esx-devel-5.10.238-1.ph4.x86_64.rpm | size : 11M , sha256 : 6b07d2494083a5160a7442ce4f9efe33946ba31fb07e0019ad6a759f3a1fd799 , build time : Wed, 11 Jun 2025 20:20:20 UTC
  
linux-esx-docs-5.10.238-1.ph4.x86_64.rpm | size : 7.9M , sha256 : 9a27b08f3d41082c7eed9cc4c52be0df119e9db65f11fa57bf82c900bf0315c1 , build time : Wed, 11 Jun 2025 20:20:20 UTC
  
linux-oprofile-5.10.238-1.ph4.x86_64.rpm | size : 80K , sha256 : d9a10f987c22a374439242274883c654b0c4962e4f6a240bfa03f03e542cfa30 , build time : Wed, 11 Jun 2025 20:20:21 UTC
  
linux-python3-perf-5.10.238-1.ph4.x86_64.rpm | size : 184K , sha256 : 7cce88385a38f6e6870bc3a9da4557be8c2706e7e0792a87432cf70aee0402d8 , build time : Wed, 11 Jun 2025 20:20:21 UTC
  
linux-secure-5.10.238-1.ph4.x86_64.rpm | size : 26M , sha256 : 83d9ded69f18703defe306b3cbd7903a9e29e65a46f01b2a65973c9e0e9c1f4b , build time : Wed, 11 Jun 2025 21:43:36 UTC
  
linux-secure-devel-5.10.238-1.ph4.x86_64.rpm | size : 12M , sha256 : b822b43dc0a26d5757a247124503cb0a4cc567500ab2c71c6eb9ea2871acc4ca , build time : Wed, 11 Jun 2025 20:20:20 UTC
  
linux-secure-docs-5.10.238-1.ph4.x86_64.rpm | size : 7.9M , sha256 : fa4b9fb7913cd14025660bf6927fe9f89ec4c0e4dd6a482cb186ccd6d13518c3 , build time : Wed, 11 Jun 2025 20:20:20 UTC
  
linux-tools-5.10.238-1.ph4.x86_64.rpm | size : 1.7M , sha256 : 393450e35e59192b984dcb7353f324ed6ef6541ff5a331db975d6251205b4ff8 , build time : Wed, 11 Jun 2025 20:20:21 UTC
