



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-5.0-91-0101
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2023-09-26
  
Affected Release: 5.0-91

## Details
  
Updates of ['linux-esx', 'linux-rt', 'linux-secure', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-esx - ['[CVE-2023-51043](https://nvd.nist.gov/vuln/detail/CVE-2023-51043)', '[CVE-2023-51042](https://nvd.nist.gov/vuln/detail/CVE-2023-51042)', '[CVE-2023-6546](https://nvd.nist.gov/vuln/detail/CVE-2023-6546)']
  
linux-rt - ['[CVE-2023-4622](https://nvd.nist.gov/vuln/detail/CVE-2023-4622)', '[CVE-2023-4623](https://nvd.nist.gov/vuln/detail/CVE-2023-4623)']
  
linux-secure - ['[CVE-2023-4622](https://nvd.nist.gov/vuln/detail/CVE-2023-4622)', '[CVE-2023-4623](https://nvd.nist.gov/vuln/detail/CVE-2023-4623)']
  
linux - ['[CVE-2023-44466](https://nvd.nist.gov/vuln/detail/CVE-2023-44466)', '[CVE-2023-51043](https://nvd.nist.gov/vuln/detail/CVE-2023-51043)', '[CVE-2023-4623](https://nvd.nist.gov/vuln/detail/CVE-2023-4623)', '[CVE-2023-52440](https://nvd.nist.gov/vuln/detail/CVE-2023-52440)', '[CVE-2023-6546](https://nvd.nist.gov/vuln/detail/CVE-2023-6546)', '[CVE-2023-4622](https://nvd.nist.gov/vuln/detail/CVE-2023-4622)', '[CVE-2023-52441](https://nvd.nist.gov/vuln/detail/CVE-2023-52441)', '[CVE-2023-51042](https://nvd.nist.gov/vuln/detail/CVE-2023-51042)']

### Moderate
  
linux-esx - ['[CVE-2024-23196](https://nvd.nist.gov/vuln/detail/CVE-2024-23196)', '[CVE-2023-2430](https://nvd.nist.gov/vuln/detail/CVE-2023-2430)', '[CVE-2023-39193](https://nvd.nist.gov/vuln/detail/CVE-2023-39193)', '[CVE-2022-36402](https://nvd.nist.gov/vuln/detail/CVE-2022-36402)', '[CVE-2023-39194](https://nvd.nist.gov/vuln/detail/CVE-2023-39194)', '[CVE-2023-4569](https://nvd.nist.gov/vuln/detail/CVE-2023-4569)', '[CVE-2023-39198](https://nvd.nist.gov/vuln/detail/CVE-2023-39198)', '[CVE-2023-53447](https://nvd.nist.gov/vuln/detail/CVE-2023-53447)', '[CVE-2023-39192](https://nvd.nist.gov/vuln/detail/CVE-2023-39192)']
  
linux-rt - ['[CVE-2024-23196](https://nvd.nist.gov/vuln/detail/CVE-2024-23196)', '[CVE-2023-2430](https://nvd.nist.gov/vuln/detail/CVE-2023-2430)', '[CVE-2023-3772](https://nvd.nist.gov/vuln/detail/CVE-2023-3772)', '[CVE-2023-3773](https://nvd.nist.gov/vuln/detail/CVE-2023-3773)', '[CVE-2022-36402](https://nvd.nist.gov/vuln/detail/CVE-2022-36402)', '[CVE-2023-4569](https://nvd.nist.gov/vuln/detail/CVE-2023-4569)', '[CVE-2023-4155](https://nvd.nist.gov/vuln/detail/CVE-2023-4155)']
  
linux-secure - ['[CVE-2024-23196](https://nvd.nist.gov/vuln/detail/CVE-2024-23196)', '[CVE-2023-2430](https://nvd.nist.gov/vuln/detail/CVE-2023-2430)', '[CVE-2023-3772](https://nvd.nist.gov/vuln/detail/CVE-2023-3772)', '[CVE-2023-3773](https://nvd.nist.gov/vuln/detail/CVE-2023-3773)', '[CVE-2022-36402](https://nvd.nist.gov/vuln/detail/CVE-2022-36402)', '[CVE-2023-4569](https://nvd.nist.gov/vuln/detail/CVE-2023-4569)', '[CVE-2023-4155](https://nvd.nist.gov/vuln/detail/CVE-2023-4155)']
  
linux - ['[CVE-2023-3772](https://nvd.nist.gov/vuln/detail/CVE-2023-3772)', '[CVE-2023-39198](https://nvd.nist.gov/vuln/detail/CVE-2023-39198)', '[CVE-2023-53447](https://nvd.nist.gov/vuln/detail/CVE-2023-53447)', '[CVE-2023-39192](https://nvd.nist.gov/vuln/detail/CVE-2023-39192)', '[CVE-2024-23196](https://nvd.nist.gov/vuln/detail/CVE-2024-23196)', '[CVE-2023-39193](https://nvd.nist.gov/vuln/detail/CVE-2023-39193)', '[CVE-2023-39194](https://nvd.nist.gov/vuln/detail/CVE-2023-39194)', '[CVE-2023-3773](https://nvd.nist.gov/vuln/detail/CVE-2023-3773)', '[CVE-2022-36402](https://nvd.nist.gov/vuln/detail/CVE-2022-36402)', '[CVE-2023-4569](https://nvd.nist.gov/vuln/detail/CVE-2023-4569)', '[CVE-2023-2430](https://nvd.nist.gov/vuln/detail/CVE-2023-2430)', '[CVE-2023-4155](https://nvd.nist.gov/vuln/detail/CVE-2023-4155)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-esx', 'linux-rt', 'linux-secure', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-esx-6.1.53-1.ph5.x86_64.rpm | size : 17M , sha256 : f56d6208b5d63a607d72c20f7f4b5c3b34b5b6a0d9088cb51df6851acc60f01f , build time : Tue, 26 Sep 2023 16:25:44 UTC
  
linux-esx-devel-6.1.53-1.ph5.x86_64.rpm | size : 12M , sha256 : e4749bf95357a71a9bc3c9fa4eee203d46f46d5683b3b6ef6bf6faa80ccf5f87 , build time : Tue, 26 Sep 2023 14:55:42 UTC
  
linux-esx-docs-6.1.53-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 8754559283d6ce9cdedf6c13757056a747c05bd4f9c94fa8a20b2184f7f2a6e8 , build time : Tue, 26 Sep 2023 14:55:42 UTC
  
linux-rt-6.1.53-1.ph5.x86_64.rpm | size : 34M , sha256 : 4fceae8b4b6c053201948423066c5b00b5e49b13a92ba4354241e26e7dded6f9 , build time : Tue, 26 Sep 2023 16:25:58 UTC
  
linux-rt-devel-6.1.53-1.ph5.x86_64.rpm | size : 12M , sha256 : 60b36b988d5b304c52006e4b2fca896df9f975d0115346e1704a7ff8979a82bf , build time : Tue, 26 Sep 2023 14:56:05 UTC
  
linux-rt-docs-6.1.53-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 8402dd0d3c131aac8d139368f014e90a451ad8f45645f3bd5d3f6fee4c5548ae , build time : Tue, 26 Sep 2023 14:56:05 UTC
  
linux-secure-6.1.53-1.ph5.x86_64.rpm | size : 30M , sha256 : 25bad975caea2f2e2cd481f932df883ece218eeb1492e9baf1b00e0694d15b62 , build time : Tue, 26 Sep 2023 16:26:42 UTC
  
linux-secure-devel-6.1.53-1.ph5.x86_64.rpm | size : 12M , sha256 : 657fd928051d899ddef0d4e54a9e8c4ecab7a0bad7480c9c35f0b8b8f47e5d36 , build time : Tue, 26 Sep 2023 14:55:41 UTC
  
linux-secure-docs-6.1.53-1.ph5.x86_64.rpm | size : 9.3M , sha256 : dcc04fddee131cfffa7a1474406c7c67a9c107d0a48ebba0fcbb0f7b66f35160 , build time : Tue, 26 Sep 2023 14:55:41 UTC
  
linux-6.1.53-1.ph5.x86_64.rpm | size : 35M , sha256 : eb6fd0f22e9193d59cbcec8ea60e953f0119cf1c91c597a8785e552f423997b5 , build time : Tue, 26 Sep 2023 16:27:16 UTC
  
linux-api-headers-6.1.53-1.ph5.noarch.rpm | size : 1.4M , sha256 : 8b2a1fbe2556a8510e950dd751ecdaef4644a45992b18713e0207481bbfbf121 , build time : Tue, 26 Sep 2023 14:53:59 UTC
  
linux-devel-6.1.53-1.ph5.x86_64.rpm | size : 12M , sha256 : 09c174775e3cb24b9451e8ab7aac3fcd0bbec8a0fead4a02a3b9a730b97922df , build time : Tue, 26 Sep 2023 14:56:05 UTC
  
linux-docs-6.1.53-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 196fbfdeb7a7192d1d2309f0112f4a586d0fb52d85182bf16f4c9573e062c1cc , build time : Tue, 26 Sep 2023 14:56:05 UTC
  
linux-drivers-gpu-6.1.53-1.ph5.x86_64.rpm | size : 4.8M , sha256 : 16276aaf1192cdd713289935eaa44c22fbb3419707fffff6376adbd3079e5e71 , build time : Tue, 26 Sep 2023 14:56:05 UTC
  
linux-drivers-sound-6.1.53-1.ph5.x86_64.rpm | size : 720K , sha256 : 0d7a66c5ec5b28f83156225f58488c0d085b4205a5ec32e533ce58e259f28f88 , build time : Tue, 26 Sep 2023 14:56:05 UTC
  
linux-esx-6.1.53-1.ph5.x86_64.rpm | size : 17M , sha256 : f56d6208b5d63a607d72c20f7f4b5c3b34b5b6a0d9088cb51df6851acc60f01f , build time : Tue, 26 Sep 2023 16:25:44 UTC
  
linux-esx-devel-6.1.53-1.ph5.x86_64.rpm | size : 12M , sha256 : e4749bf95357a71a9bc3c9fa4eee203d46f46d5683b3b6ef6bf6faa80ccf5f87 , build time : Tue, 26 Sep 2023 14:55:42 UTC
  
linux-esx-docs-6.1.53-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 8754559283d6ce9cdedf6c13757056a747c05bd4f9c94fa8a20b2184f7f2a6e8 , build time : Tue, 26 Sep 2023 14:55:42 UTC
  
linux-python3-perf-6.1.53-1.ph5.x86_64.rpm | size : 196K , sha256 : 73e56ff12aec45eb729bbc9659e410f9746fcb5779df956998c26ac67476846a , build time : Tue, 26 Sep 2023 14:56:05 UTC
  
linux-rt-6.1.53-1.ph5.x86_64.rpm | size : 34M , sha256 : 4fceae8b4b6c053201948423066c5b00b5e49b13a92ba4354241e26e7dded6f9 , build time : Tue, 26 Sep 2023 16:25:58 UTC
  
linux-rt-devel-6.1.53-1.ph5.x86_64.rpm | size : 12M , sha256 : 60b36b988d5b304c52006e4b2fca896df9f975d0115346e1704a7ff8979a82bf , build time : Tue, 26 Sep 2023 14:56:05 UTC
  
linux-rt-docs-6.1.53-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 8402dd0d3c131aac8d139368f014e90a451ad8f45645f3bd5d3f6fee4c5548ae , build time : Tue, 26 Sep 2023 14:56:05 UTC
  
linux-secure-6.1.53-1.ph5.x86_64.rpm | size : 30M , sha256 : 25bad975caea2f2e2cd481f932df883ece218eeb1492e9baf1b00e0694d15b62 , build time : Tue, 26 Sep 2023 16:26:42 UTC
  
linux-secure-devel-6.1.53-1.ph5.x86_64.rpm | size : 12M , sha256 : 657fd928051d899ddef0d4e54a9e8c4ecab7a0bad7480c9c35f0b8b8f47e5d36 , build time : Tue, 26 Sep 2023 14:55:41 UTC
  
linux-secure-docs-6.1.53-1.ph5.x86_64.rpm | size : 9.3M , sha256 : dcc04fddee131cfffa7a1474406c7c67a9c107d0a48ebba0fcbb0f7b66f35160 , build time : Tue, 26 Sep 2023 14:55:41 UTC
  
linux-tools-6.1.53-1.ph5.x86_64.rpm | size : 2.2M , sha256 : 5918e03f6b6969ee1c314847c7bd7dca0d450ee274d866de2aedfc1462044b66 , build time : Tue, 26 Sep 2023 14:56:05 UTC
