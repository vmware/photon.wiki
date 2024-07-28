



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-4.0-0559
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2024-01-31
  
Affected Release: 4.0

## Details
  
Updates of ['linux-aws', 'openssl', 'linux', 'linux-secure', 'linux-rt'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-aws - ['[CVE-2023-46838](https://nvd.nist.gov/vuln/detail/CVE-2023-46838)', '[CVE-2023-6536](https://nvd.nist.gov/vuln/detail/CVE-2023-6536)', '[CVE-2023-6040](https://nvd.nist.gov/vuln/detail/CVE-2023-6040)', '[CVE-2024-0646](https://nvd.nist.gov/vuln/detail/CVE-2024-0646)']
  
linux - ['[CVE-2023-46838](https://nvd.nist.gov/vuln/detail/CVE-2023-46838)', '[CVE-2023-6536](https://nvd.nist.gov/vuln/detail/CVE-2023-6536)', '[CVE-2023-6040](https://nvd.nist.gov/vuln/detail/CVE-2023-6040)', '[CVE-2024-0646](https://nvd.nist.gov/vuln/detail/CVE-2024-0646)']
  
linux-secure - ['[CVE-2023-46838](https://nvd.nist.gov/vuln/detail/CVE-2023-46838)', '[CVE-2023-6536](https://nvd.nist.gov/vuln/detail/CVE-2023-6536)', '[CVE-2023-6040](https://nvd.nist.gov/vuln/detail/CVE-2023-6040)', '[CVE-2024-0646](https://nvd.nist.gov/vuln/detail/CVE-2024-0646)']
  
linux-rt - ['[CVE-2023-46838](https://nvd.nist.gov/vuln/detail/CVE-2023-46838)', '[CVE-2023-6536](https://nvd.nist.gov/vuln/detail/CVE-2023-6536)', '[CVE-2023-6040](https://nvd.nist.gov/vuln/detail/CVE-2023-6040)', '[CVE-2024-0646](https://nvd.nist.gov/vuln/detail/CVE-2024-0646)']

### Moderate
  
openssl - ['[CVE-2024-0727](https://nvd.nist.gov/vuln/detail/CVE-2024-0727)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-aws', 'linux', 'linux-secure', 'linux-rt'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-aws-5.10.209-1.ph4.x86_64.rpm | size : 25M , sha256 : 0d6d8bf31c54fccfe50692840475ccbffc8f50b8663199649e23d50fe163522d , build time : Wed, 31 Jan 2024 12:50:05 UTC
  
linux-aws-devel-5.10.209-1.ph4.x86_64.rpm | size : 12M , sha256 : 9b411672fc07e2f5bcab605aa03e92e1be03315ad171bc4540155a5653a490b9 , build time : Wed, 31 Jan 2024 12:50:05 UTC
  
linux-aws-docs-5.10.209-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 06f1bd1cc6e5970f257430365d46606687f14465a73c2b529791554a59566855 , build time : Wed, 31 Jan 2024 12:50:05 UTC
  
linux-aws-drivers-gpu-5.10.209-1.ph4.x86_64.rpm | size : 2.3M , sha256 : dda1aff7c01957e6958095327bc1a239d2a52568451131fd5655117387d46a8a , build time : Wed, 31 Jan 2024 12:50:05 UTC
  
linux-aws-oprofile-5.10.209-1.ph4.x86_64.rpm | size : 48K , sha256 : 24487b1d9ec13b3328115b131a60f761a39e197fbe790c78a0ae9af3756224c4 , build time : Wed, 31 Jan 2024 12:50:05 UTC
  
linux-aws-sound-5.10.209-1.ph4.x86_64.rpm | size : 272K , sha256 : 50b68d11280bcd35e5aaf0695428b40013a07b63db40d529be51ebb59f25be05 , build time : Wed, 31 Jan 2024 12:50:05 UTC
  
openssl-3.0.9-9.ph4.x86_64.rpm | size : 2.3M , sha256 : bbbdfdb5a1fcdc46cbe7ad4dfb0860714aa5834ee7d26b9aa350ff113c1afa40 , build time : Wed, 31 Jan 2024 12:47:18 UTC
  
openssl-c_rehash-3.0.9-9.ph4.x86_64.rpm | size : 16K , sha256 : d8bc1b2a41f5cf772462869ba0bcb93328aef79cd809fa174a6398e3007648a2 , build time : Wed, 31 Jan 2024 12:47:18 UTC
  
openssl-devel-3.0.9-9.ph4.x86_64.rpm | size : 4.8M , sha256 : 109b10c6c38ec4126296445c9c16328a42760932b842471726b0214fefabd317 , build time : Wed, 31 Jan 2024 12:47:18 UTC
  
openssl-docs-3.0.9-9.ph4.x86_64.rpm | size : 2.0M , sha256 : 82b923f7d687d94c55df486c02dbf78c784c1b43987e5625e90b860e4b8a7a87 , build time : Wed, 31 Jan 2024 12:47:18 UTC
  
openssl-perl-3.0.9-9.ph4.x86_64.rpm | size : 20K , sha256 : 810c2d08cdb3988e86d706f81ed0d74fd010b06ada612e5daee21b73d84c5eca , build time : Wed, 31 Jan 2024 12:47:18 UTC
  
linux-5.10.209-1.ph4.x86_64.rpm | size : 32M , sha256 : 43cee6ccb5c4148f404cd78532e11ab7f7da3da128034e89d6c1c700f647e245 , build time : Wed, 31 Jan 2024 15:06:48 UTC
  
linux-api-headers-5.10.209-1.ph4.noarch.rpm | size : 1.3M , sha256 : 07919b92a41cb8041cb08f2982d20559f8bb65e7b07811167eb94762fb1ae590 , build time : Wed, 31 Jan 2024 12:46:08 UTC
  
linux-aws-5.10.209-1.ph4.x86_64.rpm | size : 25M , sha256 : 0d6d8bf31c54fccfe50692840475ccbffc8f50b8663199649e23d50fe163522d , build time : Wed, 31 Jan 2024 12:50:05 UTC
  
linux-aws-devel-5.10.209-1.ph4.x86_64.rpm | size : 12M , sha256 : 9b411672fc07e2f5bcab605aa03e92e1be03315ad171bc4540155a5653a490b9 , build time : Wed, 31 Jan 2024 12:50:05 UTC
  
linux-aws-docs-5.10.209-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 06f1bd1cc6e5970f257430365d46606687f14465a73c2b529791554a59566855 , build time : Wed, 31 Jan 2024 12:50:05 UTC
  
linux-aws-drivers-gpu-5.10.209-1.ph4.x86_64.rpm | size : 2.3M , sha256 : dda1aff7c01957e6958095327bc1a239d2a52568451131fd5655117387d46a8a , build time : Wed, 31 Jan 2024 12:50:05 UTC
  
linux-aws-oprofile-5.10.209-1.ph4.x86_64.rpm | size : 48K , sha256 : 24487b1d9ec13b3328115b131a60f761a39e197fbe790c78a0ae9af3756224c4 , build time : Wed, 31 Jan 2024 12:50:05 UTC
  
linux-aws-sound-5.10.209-1.ph4.x86_64.rpm | size : 272K , sha256 : 50b68d11280bcd35e5aaf0695428b40013a07b63db40d529be51ebb59f25be05 , build time : Wed, 31 Jan 2024 12:50:05 UTC
  
linux-devel-5.10.209-1.ph4.x86_64.rpm | size : 12M , sha256 : 7166e6a6a4463336c2072c5dbe3b9c73714af66bb5c8745489b190b20c0c78d3 , build time : Wed, 31 Jan 2024 12:50:06 UTC
  
linux-docs-5.10.209-1.ph4.x86_64.rpm | size : 7.9M , sha256 : 0fcecef4bbc459bf631ed83827ddf647d2ffdb4a6a031258118f8da970c45964 , build time : Wed, 31 Jan 2024 12:50:06 UTC
  
linux-drivers-gpu-5.10.209-1.ph4.x86_64.rpm | size : 3.8M , sha256 : a92835cf5ed797ea85dac309f7426b8c9edf296baa6c9f27d3876c5eb6826de7 , build time : Wed, 31 Jan 2024 12:50:06 UTC
  
linux-drivers-intel-sgx-5.10.209-1.ph4.x86_64.rpm | size : 64K , sha256 : 6dd000c08bfcef5a6721feeb8f06ab2d893df09d336eadbc2899e2b9c4399bfa , build time : Wed, 31 Jan 2024 12:50:06 UTC
  
linux-drivers-sound-5.10.209-1.ph4.x86_64.rpm | size : 664K , sha256 : 3138cef1ba1033aec58c53811082467553676beb173022c0f5a70637ebacbf2a , build time : Wed, 31 Jan 2024 12:50:06 UTC
  
linux-esx-5.10.209-1.ph4.x86_64.rpm | size : 15M , sha256 : f107faf89febfb59c4decb4b17bb77414b36663179c2abfe78b6d5c62e472d67 , build time : Wed, 31 Jan 2024 15:07:14 UTC
  
linux-esx-devel-5.10.209-1.ph4.x86_64.rpm | size : 11M , sha256 : e6b6666ec5f26640b70e0761ec7ee726b905b6ebd88ec738549122ff48181cfd , build time : Wed, 31 Jan 2024 12:50:00 UTC
  
linux-esx-docs-5.10.209-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 10d1bcdca1b48729eacdd8b04f58802b6c3ff4b3e586d68d74b9c05e5082b979 , build time : Wed, 31 Jan 2024 12:50:00 UTC
  
linux-oprofile-5.10.209-1.ph4.x86_64.rpm | size : 72K , sha256 : 655e436c88f7703ab61e2a42080959430e87ed7269c011a33be1b7e753c6ad89 , build time : Wed, 31 Jan 2024 12:50:06 UTC
  
linux-python3-perf-5.10.209-1.ph4.x86_64.rpm | size : 176K , sha256 : 35d118ee2e3ef62dc5edc11ecd2937d4128aaa7ec5ed86176fc4c482109ec683 , build time : Wed, 31 Jan 2024 12:50:06 UTC
  
linux-rt-5.10.209-1.ph4.x86_64.rpm | size : 31M , sha256 : 38453703bf6b2d18812decd13997c56ac8d7ecbd534d1611087fbb18e0b9a704 , build time : Wed, 31 Jan 2024 15:05:42 UTC
  
linux-rt-devel-5.10.209-1.ph4.x86_64.rpm | size : 12M , sha256 : a7b027d0ba75075916e7b0fb66af8404f3dab3949f3e7d016221e492a89390a3 , build time : Wed, 31 Jan 2024 12:50:08 UTC
  
linux-rt-docs-5.10.209-1.ph4.x86_64.rpm | size : 7.8M , sha256 : c7d19fb4055814fdf862ad04f8e304406b6c01d025ffc55a6e731d28b5e9bda7 , build time : Wed, 31 Jan 2024 12:50:08 UTC
  
linux-secure-5.10.209-1.ph4.x86_64.rpm | size : 26M , sha256 : 2cdad9b9bfd6a52193a6499651c78076280be860a936e75b0d74ac44cd593bc8 , build time : Wed, 31 Jan 2024 15:08:14 UTC
  
linux-secure-devel-5.10.209-1.ph4.x86_64.rpm | size : 12M , sha256 : 2dfd48f4059e922498d58899a5eb3b6b3566dc21ae630ec951b08bf1d36ae47d , build time : Wed, 31 Jan 2024 12:49:59 UTC
  
linux-secure-docs-5.10.209-1.ph4.x86_64.rpm | size : 7.8M , sha256 : f822477f3690e9e5ca08f615d6ede198ed3eb814f438fcb32312cb32903f6339 , build time : Wed, 31 Jan 2024 12:49:59 UTC
  
linux-tools-5.10.209-1.ph4.x86_64.rpm | size : 1.7M , sha256 : 6b521158cc8ab0a39d1d5cf84b0ada9ecf5546e350d3cef0c24004e32bef8ece , build time : Wed, 31 Jan 2024 12:50:06 UTC
  
linux-secure-5.10.209-1.ph4.x86_64.rpm | size : 26M , sha256 : 2cdad9b9bfd6a52193a6499651c78076280be860a936e75b0d74ac44cd593bc8 , build time : Wed, 31 Jan 2024 15:08:14 UTC
  
linux-secure-devel-5.10.209-1.ph4.x86_64.rpm | size : 12M , sha256 : 2dfd48f4059e922498d58899a5eb3b6b3566dc21ae630ec951b08bf1d36ae47d , build time : Wed, 31 Jan 2024 12:49:59 UTC
  
linux-secure-docs-5.10.209-1.ph4.x86_64.rpm | size : 7.8M , sha256 : f822477f3690e9e5ca08f615d6ede198ed3eb814f438fcb32312cb32903f6339 , build time : Wed, 31 Jan 2024 12:49:59 UTC
  
linux-rt-5.10.209-1.ph4.x86_64.rpm | size : 31M , sha256 : 38453703bf6b2d18812decd13997c56ac8d7ecbd534d1611087fbb18e0b9a704 , build time : Wed, 31 Jan 2024 15:05:42 UTC
  
linux-rt-devel-5.10.209-1.ph4.x86_64.rpm | size : 12M , sha256 : a7b027d0ba75075916e7b0fb66af8404f3dab3949f3e7d016221e492a89390a3 , build time : Wed, 31 Jan 2024 12:50:08 UTC
  
linux-rt-docs-5.10.209-1.ph4.x86_64.rpm | size : 7.8M , sha256 : c7d19fb4055814fdf862ad04f8e304406b6c01d025ffc55a6e731d28b5e9bda7 , build time : Wed, 31 Jan 2024 12:50:08 UTC
