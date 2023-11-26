



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-4.0-0420
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate', 'Low']
  
Issue date      : 2023-07-05
  
Affected Release: 4.0

## Details
  
Updates of ['cmake', 'linux', 'linux-secure', 'linux-aws', 'coredns', 'linux-rt', 'openssl'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
cmake - ['[CVE-2015-8659](https://nvd.nist.gov/vuln/detail/CVE-2015-8659)']

### Important
  
cmake - ['[CVE-2016-5420](https://nvd.nist.gov/vuln/detail/CVE-2016-5420)', '[CVE-2016-5419](https://nvd.nist.gov/vuln/detail/CVE-2016-5419)', '[CVE-2019-5443](https://nvd.nist.gov/vuln/detail/CVE-2019-5443)', '[CVE-2016-5421](https://nvd.nist.gov/vuln/detail/CVE-2016-5421)', '[CVE-2019-9511](https://nvd.nist.gov/vuln/detail/CVE-2019-9511)', '[CVE-2016-0755](https://nvd.nist.gov/vuln/detail/CVE-2016-0755)', '[CVE-2020-11080](https://nvd.nist.gov/vuln/detail/CVE-2020-11080)', '[CVE-2019-9513](https://nvd.nist.gov/vuln/detail/CVE-2019-9513)']
  
linux - ['[CVE-2022-45886](https://nvd.nist.gov/vuln/detail/CVE-2022-45886)', '[CVE-2022-45919](https://nvd.nist.gov/vuln/detail/CVE-2022-45919)', '[CVE-2023-28410](https://nvd.nist.gov/vuln/detail/CVE-2023-28410)', '[CVE-2023-35788](https://nvd.nist.gov/vuln/detail/CVE-2023-35788)', '[CVE-2023-3141](https://nvd.nist.gov/vuln/detail/CVE-2023-3141)']
  
coredns - ['[CVE-2020-15115](https://nvd.nist.gov/vuln/detail/CVE-2020-15115)', '[CVE-2018-1098](https://nvd.nist.gov/vuln/detail/CVE-2018-1098)', '[CVE-2020-15114](https://nvd.nist.gov/vuln/detail/CVE-2020-15114)', '[CVE-2020-15113](https://nvd.nist.gov/vuln/detail/CVE-2020-15113)']

### Moderate
  
cmake - ['[CVE-2014-3620](https://nvd.nist.gov/vuln/detail/CVE-2014-3620)', '[CVE-2014-3613](https://nvd.nist.gov/vuln/detail/CVE-2014-3613)', '[CVE-2015-3153](https://nvd.nist.gov/vuln/detail/CVE-2015-3153)', '[CVE-2013-1944](https://nvd.nist.gov/vuln/detail/CVE-2013-1944)', '[CVE-2016-8616](https://nvd.nist.gov/vuln/detail/CVE-2016-8616)']
  
linux - ['[CVE-2022-42328](https://nvd.nist.gov/vuln/detail/CVE-2022-42328)', '[CVE-2021-3669](https://nvd.nist.gov/vuln/detail/CVE-2021-3669)', '[CVE-2023-3212](https://nvd.nist.gov/vuln/detail/CVE-2023-3212)', '[CVE-2023-3090](https://nvd.nist.gov/vuln/detail/CVE-2023-3090)', '[CVE-2022-4269](https://nvd.nist.gov/vuln/detail/CVE-2022-4269)', '[CVE-2022-40476](https://nvd.nist.gov/vuln/detail/CVE-2022-40476)', '[CVE-2022-42329](https://nvd.nist.gov/vuln/detail/CVE-2022-42329)', '[CVE-2022-45887](https://nvd.nist.gov/vuln/detail/CVE-2022-45887)', '[CVE-2023-31084](https://nvd.nist.gov/vuln/detail/CVE-2023-31084)']
  
linux-secure - ['[CVE-2021-3669](https://nvd.nist.gov/vuln/detail/CVE-2021-3669)', '[CVE-2022-40476](https://nvd.nist.gov/vuln/detail/CVE-2022-40476)', '[CVE-2022-4269](https://nvd.nist.gov/vuln/detail/CVE-2022-4269)']
  
linux-aws - ['[CVE-2021-3669](https://nvd.nist.gov/vuln/detail/CVE-2021-3669)', '[CVE-2022-40476](https://nvd.nist.gov/vuln/detail/CVE-2022-40476)', '[CVE-2022-4269](https://nvd.nist.gov/vuln/detail/CVE-2022-4269)']
  
coredns - ['[CVE-2020-15112](https://nvd.nist.gov/vuln/detail/CVE-2020-15112)', '[CVE-2018-1099](https://nvd.nist.gov/vuln/detail/CVE-2018-1099)', '[CVE-2020-15136](https://nvd.nist.gov/vuln/detail/CVE-2020-15136)', '[CVE-2020-15106](https://nvd.nist.gov/vuln/detail/CVE-2020-15106)', '[CVE-2023-0296](https://nvd.nist.gov/vuln/detail/CVE-2023-0296)']
  
linux-rt - ['[CVE-2021-3669](https://nvd.nist.gov/vuln/detail/CVE-2021-3669)', '[CVE-2022-40476](https://nvd.nist.gov/vuln/detail/CVE-2022-40476)', '[CVE-2022-4269](https://nvd.nist.gov/vuln/detail/CVE-2022-4269)']
  
openssl - ['[CVE-2023-2650](https://nvd.nist.gov/vuln/detail/CVE-2023-2650)']

### Low
  
cmake - ['[CVE-2016-1544](https://nvd.nist.gov/vuln/detail/CVE-2016-1544)']
  
linux - ['[CVE-2023-2860](https://nvd.nist.gov/vuln/detail/CVE-2023-2860)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-secure', 'linux-aws', 'linux-rt'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
cmake-3.18.3-7.ph4.x86_64.rpm | size : 9.6M , sha256 : 5e394ec7aeb3585c9febea3366f2a6f48ccbc3f515d601340bb58f4982308898 , build time : Wed, 05 Jul 2023 03:03:30 UTC
  
linux-5.10.183-1.ph4.x86_64.rpm | size : 32M , sha256 : 961179db2876b6f39575ba5634ee3a3b74603e2214c15b378220207105995d7e , build time : Wed, 05 Jul 2023 04:35:21 UTC
  
linux-api-headers-5.10.183-1.ph4.noarch.rpm | size : 1.3M , sha256 : 6820ba6f45fcf9f61b6fcdf243650432993773ed4e882fbf32b9c59a4d5fe31a , build time : Wed, 05 Jul 2023 02:57:39 UTC
  
linux-aws-5.10.183-1.ph4.x86_64.rpm | size : 25M , sha256 : 54cf801124ae970ff22a16471cba60005196a8e6b5c6b1e00c552918a108622a , build time : Wed, 05 Jul 2023 03:04:16 UTC
  
linux-aws-devel-5.10.183-1.ph4.x86_64.rpm | size : 12M , sha256 : 7c47cad38124e5d8e6ad7187b92b19d8b85872863896748a6ea5520b16bd7a44 , build time : Wed, 05 Jul 2023 03:04:16 UTC
  
linux-aws-docs-5.10.183-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 351d06bd27de4cca19e0bcac885ba7dcb5410188d151755c4e0c55ad8469b45e , build time : Wed, 05 Jul 2023 03:04:16 UTC
  
linux-aws-drivers-gpu-5.10.183-1.ph4.x86_64.rpm | size : 2.3M , sha256 : 1ebdd0730a0024c2b21c4ed6797c064e84537628be62c0a27b7593c5f6b22d6c , build time : Wed, 05 Jul 2023 03:04:16 UTC
  
linux-aws-oprofile-5.10.183-1.ph4.x86_64.rpm | size : 48K , sha256 : b186731dd554e8df22a3108eac4421c3bf796e161908734769cda5e2f56cb20f , build time : Wed, 05 Jul 2023 03:04:16 UTC
  
linux-aws-sound-5.10.183-1.ph4.x86_64.rpm | size : 272K , sha256 : b550a096cbc83fb8311746b0e5d1060dc2f6adf2a78868179de0f56c946b3e38 , build time : Wed, 05 Jul 2023 03:04:16 UTC
  
linux-devel-5.10.183-1.ph4.x86_64.rpm | size : 12M , sha256 : 417294ff9eb680a7e223ca590c99a36e8b58a215ded01eb05165808dc774164f , build time : Wed, 05 Jul 2023 03:04:17 UTC
  
linux-docs-5.10.183-1.ph4.x86_64.rpm | size : 7.9M , sha256 : 59b1c74c7802e418ed28b6dbcc1be86b48380afafe6a809fc434cfe12f7460a0 , build time : Wed, 05 Jul 2023 03:04:17 UTC
  
linux-drivers-gpu-5.10.183-1.ph4.x86_64.rpm | size : 3.8M , sha256 : 48cefcdc3119c3ec344424a133799125fa109ecd4c6a73ebd4eeafed56529d93 , build time : Wed, 05 Jul 2023 03:04:17 UTC
  
linux-drivers-intel-sgx-5.10.183-1.ph4.x86_64.rpm | size : 60K , sha256 : 03a80130edb57db388d7adf1dcc86332384aa1d9e338c9bda5e981319d10d03a , build time : Wed, 05 Jul 2023 03:04:17 UTC
  
linux-drivers-sound-5.10.183-1.ph4.x86_64.rpm | size : 664K , sha256 : 918629c93669cf5474f298ce96c46c5a00220bb564228b2631306fae8eba86ee , build time : Wed, 05 Jul 2023 03:04:17 UTC
  
linux-esx-5.10.183-1.ph4.x86_64.rpm | size : 14M , sha256 : 64a6d90e5a86da0bd10fd25c95eac7484027b3c8c200f772560b120fc6dd4fcb , build time : Wed, 05 Jul 2023 04:36:23 UTC
  
linux-esx-devel-5.10.183-1.ph4.x86_64.rpm | size : 11M , sha256 : c1c9a047d2d55baed7a56ccf9fb4afeb6bc67a0d93e83ac1039263b404dbfc02 , build time : Wed, 05 Jul 2023 03:03:34 UTC
  
linux-esx-docs-5.10.183-1.ph4.x86_64.rpm | size : 7.8M , sha256 : d0f4108209eccc04a333a7b7183a513fca2e3e3b280a50e8dcd71899f1601094 , build time : Wed, 05 Jul 2023 03:03:34 UTC
  
linux-oprofile-5.10.183-1.ph4.x86_64.rpm | size : 68K , sha256 : bde27d1967789d7496b862264f5174a6a1f65ab1b296b98f28ca3f6be2f7fae4 , build time : Wed, 05 Jul 2023 03:04:17 UTC
  
linux-python3-perf-5.10.183-1.ph4.x86_64.rpm | size : 176K , sha256 : 8b359168505fa3ba3e780306a43538133fee89446b976ff40d35a2d9888e3d58 , build time : Wed, 05 Jul 2023 03:04:17 UTC
  
linux-rt-5.10.183-1.ph4.x86_64.rpm | size : 31M , sha256 : c2f87c7da92f52b291d248cb46717a9f3f6b87c8247f6c3254a6ee0d41ff4c87 , build time : Wed, 05 Jul 2023 04:34:51 UTC
  
linux-rt-devel-5.10.183-1.ph4.x86_64.rpm | size : 12M , sha256 : c8e3affe9cb509f46e50634973ea94a170f3e1ccc27e5b8968ccb7f73cc097c6 , build time : Wed, 05 Jul 2023 03:04:32 UTC
  
linux-rt-docs-5.10.183-1.ph4.x86_64.rpm | size : 7.8M , sha256 : a60f22509cc54f7d1c84b18704cccc68c09ff5c82598b0845d3b41cfba0bef44 , build time : Wed, 05 Jul 2023 03:04:32 UTC
  
linux-secure-5.10.183-1.ph4.x86_64.rpm | size : 26M , sha256 : dfdd792124c190d1a0e7e459584a5be3afd4d02c99dbb6a66e3a73367645d664 , build time : Wed, 05 Jul 2023 04:34:56 UTC
  
linux-secure-devel-5.10.183-1.ph4.x86_64.rpm | size : 12M , sha256 : 282796c0a7db82484645e038b6300707fd3c604946bc483e1653af46d5bc64e6 , build time : Wed, 05 Jul 2023 03:03:33 UTC
  
linux-secure-docs-5.10.183-1.ph4.x86_64.rpm | size : 7.8M , sha256 : aa9b61c1c10a5a9e4c324a4414d33d4cb1a8dd38b29def528104995160891d19 , build time : Wed, 05 Jul 2023 03:03:33 UTC
  
linux-tools-5.10.183-1.ph4.x86_64.rpm | size : 1.7M , sha256 : 78bd251eb6083197f589f44fa7c8e5b851f1712161b89008bba2039b7862fc2d , build time : Wed, 05 Jul 2023 03:04:17 UTC
  
linux-secure-5.10.183-1.ph4.x86_64.rpm | size : 26M , sha256 : dfdd792124c190d1a0e7e459584a5be3afd4d02c99dbb6a66e3a73367645d664 , build time : Wed, 05 Jul 2023 04:34:56 UTC
  
linux-secure-devel-5.10.183-1.ph4.x86_64.rpm | size : 12M , sha256 : 282796c0a7db82484645e038b6300707fd3c604946bc483e1653af46d5bc64e6 , build time : Wed, 05 Jul 2023 03:03:33 UTC
  
linux-secure-docs-5.10.183-1.ph4.x86_64.rpm | size : 7.8M , sha256 : aa9b61c1c10a5a9e4c324a4414d33d4cb1a8dd38b29def528104995160891d19 , build time : Wed, 05 Jul 2023 03:03:33 UTC
  
linux-aws-5.10.183-1.ph4.x86_64.rpm | size : 25M , sha256 : 54cf801124ae970ff22a16471cba60005196a8e6b5c6b1e00c552918a108622a , build time : Wed, 05 Jul 2023 03:04:16 UTC
  
linux-aws-devel-5.10.183-1.ph4.x86_64.rpm | size : 12M , sha256 : 7c47cad38124e5d8e6ad7187b92b19d8b85872863896748a6ea5520b16bd7a44 , build time : Wed, 05 Jul 2023 03:04:16 UTC
  
linux-aws-docs-5.10.183-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 351d06bd27de4cca19e0bcac885ba7dcb5410188d151755c4e0c55ad8469b45e , build time : Wed, 05 Jul 2023 03:04:16 UTC
  
linux-aws-drivers-gpu-5.10.183-1.ph4.x86_64.rpm | size : 2.3M , sha256 : 1ebdd0730a0024c2b21c4ed6797c064e84537628be62c0a27b7593c5f6b22d6c , build time : Wed, 05 Jul 2023 03:04:16 UTC
  
linux-aws-oprofile-5.10.183-1.ph4.x86_64.rpm | size : 48K , sha256 : b186731dd554e8df22a3108eac4421c3bf796e161908734769cda5e2f56cb20f , build time : Wed, 05 Jul 2023 03:04:16 UTC
  
linux-aws-sound-5.10.183-1.ph4.x86_64.rpm | size : 272K , sha256 : b550a096cbc83fb8311746b0e5d1060dc2f6adf2a78868179de0f56c946b3e38 , build time : Wed, 05 Jul 2023 03:04:16 UTC
  
coredns-1.10.1-1.ph4.x86_64.rpm | size : 12M , sha256 : a8682bc2f68831a6b67cbda604115054bd0ce3eb6e2f36aee630ea0104712a5e , build time : Wed, 05 Jul 2023 03:03:35 UTC
  
linux-rt-5.10.183-1.ph4.x86_64.rpm | size : 31M , sha256 : c2f87c7da92f52b291d248cb46717a9f3f6b87c8247f6c3254a6ee0d41ff4c87 , build time : Wed, 05 Jul 2023 04:34:51 UTC
  
linux-rt-devel-5.10.183-1.ph4.x86_64.rpm | size : 12M , sha256 : c8e3affe9cb509f46e50634973ea94a170f3e1ccc27e5b8968ccb7f73cc097c6 , build time : Wed, 05 Jul 2023 03:04:32 UTC
  
linux-rt-docs-5.10.183-1.ph4.x86_64.rpm | size : 7.8M , sha256 : a60f22509cc54f7d1c84b18704cccc68c09ff5c82598b0845d3b41cfba0bef44 , build time : Wed, 05 Jul 2023 03:04:32 UTC
  
openssl-3.0.9-1.ph4.x86_64.rpm | size : 2.3M , sha256 : 5e09db3c4014f0a0933d0cc26a2df592272857e9d459ba6b5ec7b9be3136876e , build time : Wed, 05 Jul 2023 02:59:01 UTC
  
openssl-c_rehash-3.0.9-1.ph4.x86_64.rpm | size : 16K , sha256 : 00a2f767c6086b0e9a9a6025479a1918e81cdf8d767fb6d5b8ca1cb9171d0ce5 , build time : Wed, 05 Jul 2023 02:59:01 UTC
  
openssl-devel-3.0.9-1.ph4.x86_64.rpm | size : 4.9M , sha256 : 66d7b2ccb055334c5217697f60e97aaf783073a9f98b31f8eebf1a02e49bd925 , build time : Wed, 05 Jul 2023 02:59:01 UTC
  
openssl-docs-3.0.9-1.ph4.x86_64.rpm | size : 2.0M , sha256 : 463226092e8138186eb63c9bc055d1318a36cfb1d549e2dbcb95f79c16040a41 , build time : Wed, 05 Jul 2023 02:59:01 UTC
  
openssl-perl-3.0.9-1.ph4.x86_64.rpm | size : 20K , sha256 : 7c9ad511d8de2b84f65e512cd588ebc678bd42db3cdb2d03693ec93462d651bf , build time : Wed, 05 Jul 2023 02:59:01 UTC
