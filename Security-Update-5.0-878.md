



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2026-5.0-0878
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2026-06-12
  
Affected Release: 5.0

## Details
  
Updates of ['linux-esx', 'openssl', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-esx - ['[CVE-2026-31527](https://nvd.nist.gov/vuln/detail/CVE-2026-31527)', '[CVE-2026-31516](https://nvd.nist.gov/vuln/detail/CVE-2026-31516)']
  
linux - ['[CVE-2026-31527](https://nvd.nist.gov/vuln/detail/CVE-2026-31527)', '[CVE-2026-31516](https://nvd.nist.gov/vuln/detail/CVE-2026-31516)']

### Moderate
  
openssl - ['[CVE-2023-6129](https://nvd.nist.gov/vuln/detail/CVE-2023-6129)', '[CVE-2023-5678](https://nvd.nist.gov/vuln/detail/CVE-2023-5678)', '[CVE-2025-9231](https://nvd.nist.gov/vuln/detail/CVE-2025-9231)', '[CVE-2026-22796](https://nvd.nist.gov/vuln/detail/CVE-2026-22796)', '[CVE-2023-6237](https://nvd.nist.gov/vuln/detail/CVE-2023-6237)', '[CVE-2026-22795](https://nvd.nist.gov/vuln/detail/CVE-2026-22795)', '[CVE-2025-68160](https://nvd.nist.gov/vuln/detail/CVE-2025-68160)', '[CVE-2024-2511](https://nvd.nist.gov/vuln/detail/CVE-2024-2511)', '[CVE-2024-0727](https://nvd.nist.gov/vuln/detail/CVE-2024-0727)', '[CVE-2024-9143](https://nvd.nist.gov/vuln/detail/CVE-2024-9143)', '[CVE-2025-69418](https://nvd.nist.gov/vuln/detail/CVE-2025-69418)', '[CVE-2024-13176](https://nvd.nist.gov/vuln/detail/CVE-2024-13176)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-esx', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-esx-6.1.175-5.ph5.x86_64.rpm | size : 17M , sha256 : 66568c9bb34cbd47958181fe76e3ba3f3e8469d317bf5ec4150705f6d4f252d4 , build time : Fri, 12 Jun 2026 07:41:38 UTC
  
linux-esx-devel-6.1.175-5.ph5.x86_64.rpm | size : 12M , sha256 : 9ec77af364ef89d848f47428058e2551292208b640ad0286fe529b81a2817c65 , build time : Fri, 12 Jun 2026 07:41:38 UTC
  
linux-esx-docs-6.1.175-5.ph5.x86_64.rpm | size : 9.3M , sha256 : 93c6028e00d1b6a627ec8c560c247d183083ad1539d67d4e47cc52011cf75847 , build time : Fri, 12 Jun 2026 07:41:38 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-10.0601175005.ph5.x86_64.rpm | size : 228K , sha256 : 54ef9deb886b9e7c21aa24b2b519937f6bd1f734b90ac4cbb5d8d248e7bcc8e1 , build time : Fri, 12 Jun 2026 08:07:55 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-10.0601175005.ph5.x86_64.rpm | size : 12K , sha256 : 9e34d94319cd8ca106e75fa168e51d3b04fa24f28275d4d61742e56ec227559b , build time : Fri, 12 Jun 2026 08:07:55 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-9.0601175005.ph5.x86_64.rpm | size : 96K , sha256 : d54e81ed77209c774928aa96c5fad9205215549079a8f0491a9223cc7f8cea6f , build time : Fri, 12 Jun 2026 08:07:49 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-9.0601175005.ph5.x86_64.rpm | size : 12K , sha256 : dc023fd3d2393eb1630e3259d97afe3d6ffd4cebbcb1da5da2b2dda2ef1a7e56 , build time : Fri, 12 Jun 2026 08:07:49 UTC
  
linux-esx-drivers-intel-ice-1.13.7-9.0601175005.ph5.x86_64.rpm | size : 456K , sha256 : 35e122bd8633b2b806e5b5a14898c3e777f16f6de545b9880c0ecea32b0fdba1 , build time : Fri, 12 Jun 2026 08:07:43 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-9.0601175005.ph5.x86_64.rpm | size : 12K , sha256 : c408e1908e1a87aebe2444f2d2ab82ee75dc9742571707577d0c4d61086cbb54 , build time : Fri, 12 Jun 2026 08:07:43 UTC
  
openssl-3.5.7-2.ph5.x86_64.rpm | size : 392K , sha256 : 5cef450ff460aac0a193f6bc67c3855712d30c1bfcadadd0086caa73203fb10d , build time : Fri, 12 Jun 2026 09:18:39 UTC
  
openssl-c_rehash-3.5.7-2.ph5.x86_64.rpm | size : 20K , sha256 : c5dc48be7877ba69fe35de67c50299e97c4f989d628ad3d04572494c5ef30128 , build time : Fri, 12 Jun 2026 09:18:39 UTC
  
openssl-devel-3.5.7-2.ph5.x86_64.rpm | size : 5.4M , sha256 : 348323ea988e3dabd2e35ee556eeaa9ccc31ce6d95816cc4c5b0440557b3ca3a , build time : Fri, 12 Jun 2026 09:18:39 UTC
  
openssl-docs-3.5.7-2.ph5.x86_64.rpm | size : 2.3M , sha256 : f92c91b16e1e1261a7bada1ad01b091535b6a5032f8ff04824e5005768d9d440 , build time : Fri, 12 Jun 2026 09:18:39 UTC
  
openssl-fips-provider-3.1.2-4.ph5.x86_64.rpm | size : 724K , sha256 : 945f13a5f833b5afe63de3f25ae10ec637757d1b41f75563b85553185b850276 , build time : Fri, 12 Jun 2026 09:22:46 UTC
  
openssl-libs-3.5.7-2.ph5.x86_64.rpm | size : 2.4M , sha256 : 43c7ed9e5dae5925e6e360b4ce6e0051d524f0376efcdabbd13adb4dfa828065 , build time : Fri, 12 Jun 2026 09:18:39 UTC
  
openssl-perl-3.5.7-2.ph5.x86_64.rpm | size : 24K , sha256 : 761adcc829ae4ba307baa3053ce6492fd439753bffbb164faea82f845ba25c97 , build time : Fri, 12 Jun 2026 09:18:39 UTC
  
linux-6.1.175-5.ph5.x86_64.rpm | size : 46M , sha256 : ac4ab2ee52a33c27d4334874ea28124d2c399c0666e5aef390976a8b1b94cf73 , build time : Fri, 12 Jun 2026 07:44:35 UTC
  
linux-devel-6.1.175-5.ph5.x86_64.rpm | size : 13M , sha256 : 148df6356973442fba6e246fdb0709518052659d60c383085a6ace9b26cd4a8b , build time : Fri, 12 Jun 2026 07:44:35 UTC
  
linux-docs-6.1.175-5.ph5.x86_64.rpm | size : 9.3M , sha256 : 4fa9777e5cd11c4242a9ffa5c143e5247e2c713788ef7f66ee8f094c4f38e082 , build time : Fri, 12 Jun 2026 07:44:35 UTC
  
linux-drivers-gpu-6.1.175-5.ph5.x86_64.rpm | size : 5.2M , sha256 : 1898e6240da64ff8a0dcc52794af78641eedf1efc38a968f973ef903980016e8 , build time : Fri, 12 Jun 2026 07:44:35 UTC
  
linux-drivers-intel-i40e-2.22.18-10.0601175005.ph5.x86_64.rpm | size : 268K , sha256 : e011528a1561f96da332d6ebc57f4c046129cb9cd933ba090cd62a8512fa8ea6 , build time : Fri, 12 Jun 2026 08:55:48 UTC
  
linux-drivers-intel-i40e-docs-2.22.18-10.0601175005.ph5.x86_64.rpm | size : 12K , sha256 : 8c0cbde299620e557cea53d6f40ce1cf242c53e76ab32c825b44e7ff0b0db28f , build time : Fri, 12 Jun 2026 08:55:48 UTC
  
linux-drivers-intel-iavf-4.9.5-9.0601175005.ph5.x86_64.rpm | size : 108K , sha256 : b677f184d58c73483e713650b551505b4d7505d9b049a595aab0f53175dc5530 , build time : Fri, 12 Jun 2026 08:55:31 UTC
  
linux-drivers-intel-iavf-docs-4.9.5-9.0601175005.ph5.x86_64.rpm | size : 12K , sha256 : 3774c8e67f502f942893e1e4d1271d9e100a86468428b394b190874cb410963e , build time : Fri, 12 Jun 2026 08:55:31 UTC
  
linux-drivers-intel-ice-1.13.7-9.0601175005.ph5.x86_64.rpm | size : 528K , sha256 : 8533e9bd27f5e03698d20b71c1f6f6fdbc3ca89f3a49d9dfa12b4516f83c71cf , build time : Fri, 12 Jun 2026 08:55:39 UTC
  
linux-drivers-intel-ice-docs-1.13.7-9.0601175005.ph5.x86_64.rpm | size : 12K , sha256 : 95e20f31bc4186e5aac859e15623fcd246687e0bc9e4a5939d8fde69bb83eb70 , build time : Fri, 12 Jun 2026 08:55:39 UTC
  
linux-drivers-sound-6.1.175-5.ph5.x86_64.rpm | size : 1016K , sha256 : 6a00d2c024a912b8b03bc14a5100437542c78c8e4b801f535fd5801bc223351b , build time : Fri, 12 Jun 2026 07:44:35 UTC
  
linux-esx-6.1.175-5.ph5.x86_64.rpm | size : 17M , sha256 : 66568c9bb34cbd47958181fe76e3ba3f3e8469d317bf5ec4150705f6d4f252d4 , build time : Fri, 12 Jun 2026 07:41:38 UTC
  
linux-esx-devel-6.1.175-5.ph5.x86_64.rpm | size : 12M , sha256 : 9ec77af364ef89d848f47428058e2551292208b640ad0286fe529b81a2817c65 , build time : Fri, 12 Jun 2026 07:41:38 UTC
  
linux-esx-docs-6.1.175-5.ph5.x86_64.rpm | size : 9.3M , sha256 : 93c6028e00d1b6a627ec8c560c247d183083ad1539d67d4e47cc52011cf75847 , build time : Fri, 12 Jun 2026 07:41:38 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-10.0601175005.ph5.x86_64.rpm | size : 228K , sha256 : 54ef9deb886b9e7c21aa24b2b519937f6bd1f734b90ac4cbb5d8d248e7bcc8e1 , build time : Fri, 12 Jun 2026 08:07:55 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-10.0601175005.ph5.x86_64.rpm | size : 12K , sha256 : 9e34d94319cd8ca106e75fa168e51d3b04fa24f28275d4d61742e56ec227559b , build time : Fri, 12 Jun 2026 08:07:55 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-9.0601175005.ph5.x86_64.rpm | size : 96K , sha256 : d54e81ed77209c774928aa96c5fad9205215549079a8f0491a9223cc7f8cea6f , build time : Fri, 12 Jun 2026 08:07:49 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-9.0601175005.ph5.x86_64.rpm | size : 12K , sha256 : dc023fd3d2393eb1630e3259d97afe3d6ffd4cebbcb1da5da2b2dda2ef1a7e56 , build time : Fri, 12 Jun 2026 08:07:49 UTC
  
linux-esx-drivers-intel-ice-1.13.7-9.0601175005.ph5.x86_64.rpm | size : 456K , sha256 : 35e122bd8633b2b806e5b5a14898c3e777f16f6de545b9880c0ecea32b0fdba1 , build time : Fri, 12 Jun 2026 08:07:43 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-9.0601175005.ph5.x86_64.rpm | size : 12K , sha256 : c408e1908e1a87aebe2444f2d2ab82ee75dc9742571707577d0c4d61086cbb54 , build time : Fri, 12 Jun 2026 08:07:43 UTC
