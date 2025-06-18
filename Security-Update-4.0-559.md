



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-4.0-0559
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2024-01-31
  
Affected Release: 4.0

## Details
  
Updates of ['linux-aws', 'linux-rt', 'openssl', 'linux-secure'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-aws - ['[CVE-2024-0646](https://nvd.nist.gov/vuln/detail/CVE-2024-0646)', '[CVE-2023-46838](https://nvd.nist.gov/vuln/detail/CVE-2023-46838)', '[CVE-2023-6040](https://nvd.nist.gov/vuln/detail/CVE-2023-6040)']
  
linux-rt - ['[CVE-2024-0646](https://nvd.nist.gov/vuln/detail/CVE-2024-0646)', '[CVE-2023-46838](https://nvd.nist.gov/vuln/detail/CVE-2023-46838)', '[CVE-2023-6040](https://nvd.nist.gov/vuln/detail/CVE-2023-6040)']
  
linux-secure - ['[CVE-2024-0646](https://nvd.nist.gov/vuln/detail/CVE-2024-0646)', '[CVE-2023-46838](https://nvd.nist.gov/vuln/detail/CVE-2023-46838)', '[CVE-2023-6040](https://nvd.nist.gov/vuln/detail/CVE-2023-6040)']

### Moderate
  
linux-aws - ['[CVE-2023-6536](https://nvd.nist.gov/vuln/detail/CVE-2023-6536)']
  
linux-rt - ['[CVE-2023-6536](https://nvd.nist.gov/vuln/detail/CVE-2023-6536)']
  
openssl - ['[CVE-2024-0727](https://nvd.nist.gov/vuln/detail/CVE-2024-0727)']
  
linux-secure - ['[CVE-2023-6536](https://nvd.nist.gov/vuln/detail/CVE-2023-6536)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-aws', 'linux-rt', 'linux-secure'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-aws-5.10.209-1.ph4.x86_64.rpm | size : 25M , sha256 : 0d6d8bf31c54fccfe50692840475ccbffc8f50b8663199649e23d50fe163522d , build time : Wed, 31 Jan 2024 12:50:05 UTC
  
linux-aws-devel-5.10.209-1.ph4.x86_64.rpm | size : 12M , sha256 : 9b411672fc07e2f5bcab605aa03e92e1be03315ad171bc4540155a5653a490b9 , build time : Wed, 31 Jan 2024 12:50:05 UTC
  
linux-aws-docs-5.10.209-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 06f1bd1cc6e5970f257430365d46606687f14465a73c2b529791554a59566855 , build time : Wed, 31 Jan 2024 12:50:05 UTC
  
linux-aws-drivers-gpu-5.10.209-1.ph4.x86_64.rpm | size : 2.3M , sha256 : dda1aff7c01957e6958095327bc1a239d2a52568451131fd5655117387d46a8a , build time : Wed, 31 Jan 2024 12:50:05 UTC
  
linux-aws-oprofile-5.10.209-1.ph4.x86_64.rpm | size : 48K , sha256 : 24487b1d9ec13b3328115b131a60f761a39e197fbe790c78a0ae9af3756224c4 , build time : Wed, 31 Jan 2024 12:50:05 UTC
  
linux-aws-sound-5.10.209-1.ph4.x86_64.rpm | size : 272K , sha256 : 50b68d11280bcd35e5aaf0695428b40013a07b63db40d529be51ebb59f25be05 , build time : Wed, 31 Jan 2024 12:50:05 UTC
  
linux-rt-5.10.209-1.ph4.x86_64.rpm | size : 31M , sha256 : 38453703bf6b2d18812decd13997c56ac8d7ecbd534d1611087fbb18e0b9a704 , build time : Wed, 31 Jan 2024 15:05:42 UTC
  
linux-rt-devel-5.10.209-1.ph4.x86_64.rpm | size : 12M , sha256 : a7b027d0ba75075916e7b0fb66af8404f3dab3949f3e7d016221e492a89390a3 , build time : Wed, 31 Jan 2024 12:50:08 UTC
  
linux-rt-docs-5.10.209-1.ph4.x86_64.rpm | size : 7.8M , sha256 : c7d19fb4055814fdf862ad04f8e304406b6c01d025ffc55a6e731d28b5e9bda7 , build time : Wed, 31 Jan 2024 12:50:08 UTC
  
openssl-3.0.9-9.ph4.x86_64.rpm | size : 2.3M , sha256 : bbbdfdb5a1fcdc46cbe7ad4dfb0860714aa5834ee7d26b9aa350ff113c1afa40 , build time : Wed, 31 Jan 2024 12:47:18 UTC
  
openssl-c_rehash-3.0.9-9.ph4.x86_64.rpm | size : 16K , sha256 : d8bc1b2a41f5cf772462869ba0bcb93328aef79cd809fa174a6398e3007648a2 , build time : Wed, 31 Jan 2024 12:47:18 UTC
  
openssl-devel-3.0.9-9.ph4.x86_64.rpm | size : 4.8M , sha256 : 109b10c6c38ec4126296445c9c16328a42760932b842471726b0214fefabd317 , build time : Wed, 31 Jan 2024 12:47:18 UTC
  
openssl-docs-3.0.9-9.ph4.x86_64.rpm | size : 2.0M , sha256 : 82b923f7d687d94c55df486c02dbf78c784c1b43987e5625e90b860e4b8a7a87 , build time : Wed, 31 Jan 2024 12:47:18 UTC
  
openssl-perl-3.0.9-9.ph4.x86_64.rpm | size : 20K , sha256 : 810c2d08cdb3988e86d706f81ed0d74fd010b06ada612e5daee21b73d84c5eca , build time : Wed, 31 Jan 2024 12:47:18 UTC
  
linux-secure-5.10.209-1.ph4.x86_64.rpm | size : 26M , sha256 : 2cdad9b9bfd6a52193a6499651c78076280be860a936e75b0d74ac44cd593bc8 , build time : Wed, 31 Jan 2024 15:08:14 UTC
  
linux-secure-devel-5.10.209-1.ph4.x86_64.rpm | size : 12M , sha256 : 2dfd48f4059e922498d58899a5eb3b6b3566dc21ae630ec951b08bf1d36ae47d , build time : Wed, 31 Jan 2024 12:49:59 UTC
  
linux-secure-docs-5.10.209-1.ph4.x86_64.rpm | size : 7.8M , sha256 : f822477f3690e9e5ca08f615d6ede198ed3eb814f438fcb32312cb32903f6339 , build time : Wed, 31 Jan 2024 12:49:59 UTC
