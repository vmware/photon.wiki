



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-4.0-0138
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2021-12-13
  
Affected Release: 4.0

## Details
  
Updates of ['linux-secure', 'vim', 'linux-aws', 'linux-rt', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Important
  
vim - ['[CVE-2021-3974](https://nvd.nist.gov/vuln/detail/CVE-2021-3974)', '[CVE-2021-3973](https://nvd.nist.gov/vuln/detail/CVE-2021-3973)']

### Moderate
  
linux-secure - ['[CVE-2020-27820](https://nvd.nist.gov/vuln/detail/CVE-2020-27820)', '[CVE-2021-4002](https://nvd.nist.gov/vuln/detail/CVE-2021-4002)']
  
linux-aws - ['[CVE-2020-27820](https://nvd.nist.gov/vuln/detail/CVE-2020-27820)', '[CVE-2021-4002](https://nvd.nist.gov/vuln/detail/CVE-2021-4002)']
  
linux-rt - ['[CVE-2020-27820](https://nvd.nist.gov/vuln/detail/CVE-2020-27820)', '[CVE-2021-4002](https://nvd.nist.gov/vuln/detail/CVE-2021-4002)']
  
linux-esx - ['[CVE-2021-4002](https://nvd.nist.gov/vuln/detail/CVE-2021-4002)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-secure', 'linux-aws', 'linux-rt', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-secure-5.10.83-1.ph4.x86_64.rpm | size : 26M , sha256 : e35161120e28d97ee54efc516f11104459c42277c8626a61a606e152f95e4c97 , build time : Sat, 11 Dec 2021 07:13:39 UTC
  
linux-secure-devel-5.10.83-1.ph4.x86_64.rpm | size : 12M , sha256 : d3d1469cbf0195113e016ac028587d0b024017a099e79f3ad11ac04f07dd14af , build time : Sat, 11 Dec 2021 04:09:28 UTC
  
linux-secure-docs-5.10.83-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 15921a56a02268369f79b6ad45e7fff9ec7430b882a8a6c7cc12534cc94a9145 , build time : Sat, 11 Dec 2021 04:09:28 UTC
  
vim-8.2.3428-4.ph4.x86_64.rpm | size : 1.5M , sha256 : ff498b739a91186c46fe547942884ad81cf988421f2b772c819bd502312c3919 , build time : Sat, 11 Dec 2021 03:41:44 UTC
  
vim-extra-8.2.3428-4.ph4.x86_64.rpm | size : 6.9M , sha256 : a74f9aa03b3d00058f9e7c611ec7b8b64f8658a3c6ee3c1c12ec22242b9c02bb , build time : Sat, 11 Dec 2021 03:41:44 UTC
  
linux-aws-5.10.83-2.ph4.x86_64.rpm | size : 23M , sha256 : e60652206f7ad789c0052ebe2d2dfda825964e56e99fd0061e6c8ea0bc510394 , build time : Sat, 11 Dec 2021 04:27:54 UTC
  
linux-aws-devel-5.10.83-2.ph4.x86_64.rpm | size : 12M , sha256 : d65647ddbd97f4a3b3ed5cc4f53e7e1690c0f27ef42f3add0a854d85ee846e42 , build time : Sat, 11 Dec 2021 04:27:54 UTC
  
linux-aws-docs-5.10.83-2.ph4.x86_64.rpm | size : 7.8M , sha256 : 35bab081f2ac1793d19a59f86a8364a479164594e59ac312b3347f98b3d314ef , build time : Sat, 11 Dec 2021 04:27:54 UTC
  
linux-aws-drivers-gpu-5.10.83-2.ph4.x86_64.rpm | size : 2.2M , sha256 : 0e96ce0f77ee6ade72974491822225e21c44668f1dd3d202454b65df456fedfc , build time : Sat, 11 Dec 2021 04:27:54 UTC
  
linux-aws-oprofile-5.10.83-2.ph4.x86_64.rpm | size : 40K , sha256 : 358fd2716b4c86946b0d5f7e72bdd8a683630f7254b15229d7d4fa3b9a9819d5 , build time : Sat, 11 Dec 2021 04:27:54 UTC
  
linux-aws-sound-5.10.83-2.ph4.x86_64.rpm | size : 252K , sha256 : 2f96fdf05e287dfc5ca58feb83894f5830ea3edd110ddd23a438a9ff2530e5d6 , build time : Sat, 11 Dec 2021 04:27:54 UTC
  
linux-rt-5.10.83-2.ph4.x86_64.rpm | size : 28M , sha256 : 739e6a349c5523ab1f5453770f7d9954797473279d4a2d7f27f6a54bb497ee7d , build time : Sat, 11 Dec 2021 07:14:36 UTC
  
linux-rt-devel-5.10.83-2.ph4.x86_64.rpm | size : 12M , sha256 : 365f67eb5b2fce64b545c0421ac7268b597c3c5b2687c6310966d4ea6ac836f8 , build time : Sat, 11 Dec 2021 04:28:28 UTC
  
linux-rt-docs-5.10.83-2.ph4.x86_64.rpm | size : 7.8M , sha256 : f1683b29aea76b647d592068a9993f623fcecf6432ca3756e1d37a94d5f012dc , build time : Sat, 11 Dec 2021 04:28:28 UTC
  
linux-esx-5.10.83-1.ph4.x86_64.rpm | size : 12M , sha256 : 4521605bb06ab27e03da7898d5aaf4360a1f949ce67f62a27b329674834c6e61 , build time : Sat, 11 Dec 2021 07:16:51 UTC
  
linux-esx-devel-5.10.83-1.ph4.x86_64.rpm | size : 11M , sha256 : d38c88a8eea40fddd62d79499035a4b10ccca221b8559ca65a93cd7e3e648c13 , build time : Sat, 11 Dec 2021 04:09:39 UTC
  
linux-esx-docs-5.10.83-1.ph4.x86_64.rpm | size : 7.8M , sha256 : f87663eeadee1ba02d1ccd58b201925c7adc655873203a880d21fd02781803b3 , build time : Sat, 11 Dec 2021 04:09:39 UTC
