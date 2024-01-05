



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-4.0-0488
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2023-10-12
  
Affected Release: 4.0

## Details
  
Updates of ['linux', 'linux-aws', 'gawk', 'linux-secure', 'linux-rt', 'linux-esx', 'wireshark'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
linux - ['[CVE-2023-45871](https://nvd.nist.gov/vuln/detail/CVE-2023-45871)']
  
linux-aws - ['[CVE-2023-45871](https://nvd.nist.gov/vuln/detail/CVE-2023-45871)']
  
linux-secure - ['[CVE-2023-45871](https://nvd.nist.gov/vuln/detail/CVE-2023-45871)']
  
linux-rt - ['[CVE-2023-45871](https://nvd.nist.gov/vuln/detail/CVE-2023-45871)']
  
linux-esx - ['[CVE-2023-45871](https://nvd.nist.gov/vuln/detail/CVE-2023-45871)']

### Important
  
linux - ['[CVE-2023-4921](https://nvd.nist.gov/vuln/detail/CVE-2023-4921)', '[CVE-2023-42753](https://nvd.nist.gov/vuln/detail/CVE-2023-42753)', '[CVE-2023-4623](https://nvd.nist.gov/vuln/detail/CVE-2023-4623)']
  
linux-aws - ['[CVE-2023-4921](https://nvd.nist.gov/vuln/detail/CVE-2023-4921)', '[CVE-2023-42753](https://nvd.nist.gov/vuln/detail/CVE-2023-42753)', '[CVE-2023-4623](https://nvd.nist.gov/vuln/detail/CVE-2023-4623)']
  
gawk - ['[CVE-2023-4156](https://nvd.nist.gov/vuln/detail/CVE-2023-4156)']
  
linux-secure - ['[CVE-2023-4921](https://nvd.nist.gov/vuln/detail/CVE-2023-4921)', '[CVE-2023-42753](https://nvd.nist.gov/vuln/detail/CVE-2023-42753)', '[CVE-2023-4623](https://nvd.nist.gov/vuln/detail/CVE-2023-4623)']
  
linux-rt - ['[CVE-2023-4921](https://nvd.nist.gov/vuln/detail/CVE-2023-4921)', '[CVE-2023-42753](https://nvd.nist.gov/vuln/detail/CVE-2023-42753)', '[CVE-2023-4623](https://nvd.nist.gov/vuln/detail/CVE-2023-4623)']

### Moderate
  
linux - ['[CVE-2023-39192](https://nvd.nist.gov/vuln/detail/CVE-2023-39192)', '[CVE-2023-39193](https://nvd.nist.gov/vuln/detail/CVE-2023-39193)']
  
linux-aws - ['[CVE-2023-39192](https://nvd.nist.gov/vuln/detail/CVE-2023-39192)', '[CVE-2023-39193](https://nvd.nist.gov/vuln/detail/CVE-2023-39193)']
  
linux-secure - ['[CVE-2023-39192](https://nvd.nist.gov/vuln/detail/CVE-2023-39192)', '[CVE-2023-39193](https://nvd.nist.gov/vuln/detail/CVE-2023-39193)']
  
linux-rt - ['[CVE-2023-39192](https://nvd.nist.gov/vuln/detail/CVE-2023-39192)', '[CVE-2023-39193](https://nvd.nist.gov/vuln/detail/CVE-2023-39193)']
  
wireshark - ['[CVE-2023-5371](https://nvd.nist.gov/vuln/detail/CVE-2023-5371)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-aws', 'linux-secure', 'linux-rt', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-5.10.197-1.ph4.x86_64.rpm | size : 32M , sha256 : 1181fcb90b335c74d4c3d45cf809c6aed5a28295a8e74c19861318c5718715c9 , build time : Wed, 11 Oct 2023 19:17:44 UTC
  
linux-aws-5.10.197-1.ph4.x86_64.rpm | size : 25M , sha256 : 5001ab49bfaa9d33de38a39eb0b4e4e614c1c19bfca8d60afe21a3aba09bee0a , build time : Wed, 11 Oct 2023 17:34:43 UTC
  
linux-aws-devel-5.10.197-1.ph4.x86_64.rpm | size : 12M , sha256 : 7066cdc2724bf6de6cd36e3a7225d6f691fa49863726d4a94c0d1e6f61dad0fb , build time : Wed, 11 Oct 2023 17:34:43 UTC
  
linux-aws-docs-5.10.197-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 6e33c122671a00797aae412658538b0f25875f4d0f95185930ef01e8343202fa , build time : Wed, 11 Oct 2023 17:34:43 UTC
  
linux-aws-drivers-gpu-5.10.197-1.ph4.x86_64.rpm | size : 2.3M , sha256 : d92c5cf2ae072f07929741213667419bd47587c6c07e3a441e5dd58df07e820d , build time : Wed, 11 Oct 2023 17:34:43 UTC
  
linux-aws-oprofile-5.10.197-1.ph4.x86_64.rpm | size : 48K , sha256 : f9e3916dbb1d456b6bdf79e8acdb08c0562a17e6c29ab3f3cec2c9dd5cae846e , build time : Wed, 11 Oct 2023 17:34:43 UTC
  
linux-aws-sound-5.10.197-1.ph4.x86_64.rpm | size : 272K , sha256 : f4a9d29e74d46bfe830db52c2aa5b57953e33c3ce51012e94869277866c60737 , build time : Wed, 11 Oct 2023 17:34:43 UTC
  
linux-devel-5.10.197-1.ph4.x86_64.rpm | size : 12M , sha256 : 15f871b8a1de944abe411eb25fec35d0523a21f53aea5e45500765e3fcb51e6f , build time : Wed, 11 Oct 2023 17:34:43 UTC
  
linux-docs-5.10.197-1.ph4.x86_64.rpm | size : 7.9M , sha256 : 7412c112f98052aafa39df883c37994ac22ed2f6b0ac762d6f77c8b6658df696 , build time : Wed, 11 Oct 2023 17:34:43 UTC
  
linux-drivers-gpu-5.10.197-1.ph4.x86_64.rpm | size : 3.8M , sha256 : 82cde330bb5b71d4deb8512141bb8b89522a26b4f8266d97d1c540091e47c79c , build time : Wed, 11 Oct 2023 17:34:43 UTC
  
linux-drivers-intel-sgx-5.10.197-1.ph4.x86_64.rpm | size : 64K , sha256 : af5aea9b056486e23d5dc35d6dde86faed260c9107a58a045e478b281c9fbcf7 , build time : Wed, 11 Oct 2023 17:34:43 UTC
  
linux-drivers-sound-5.10.197-1.ph4.x86_64.rpm | size : 664K , sha256 : bf5c83cbb5f65dc2adf002c0f9e111f3af2ca1077afebe9b4c2999d055e19f65 , build time : Wed, 11 Oct 2023 17:34:43 UTC
  
linux-esx-5.10.197-1.ph4.x86_64.rpm | size : 15M , sha256 : d4e7852d296048bd10cdade0f6281f5724cf49051ae7729085ce98758030c9d0 , build time : Wed, 11 Oct 2023 19:17:39 UTC
  
linux-esx-devel-5.10.197-1.ph4.x86_64.rpm | size : 11M , sha256 : eb2963e9618f23d4c280ba82acc59b1398b6cd4b027562ee4e828ae725819ed5 , build time : Wed, 11 Oct 2023 17:34:43 UTC
  
linux-esx-docs-5.10.197-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 06f4c37f79edcf3a0ccacefdc8a51695ab1f675f7010cc1ae7c1508633e91ac5 , build time : Wed, 11 Oct 2023 17:34:43 UTC
  
linux-oprofile-5.10.197-1.ph4.x86_64.rpm | size : 68K , sha256 : 24f64b75fb6c5a9fafc4b3d3d8466e55e824441fdc837cce9495ef32d166001a , build time : Wed, 11 Oct 2023 17:34:43 UTC
  
linux-python3-perf-5.10.197-1.ph4.x86_64.rpm | size : 176K , sha256 : acb4c1424a936ad39c2f892d141a85cb66ab1c052a3c15ed22b42f05c3c91b0c , build time : Wed, 11 Oct 2023 17:34:43 UTC
  
linux-rt-5.10.197-1.ph4.x86_64.rpm | size : 31M , sha256 : 8387e902887c1abaae4ba76f9925ef7336c32224a3f2ee22e53e78f5f0d2136a , build time : Wed, 11 Oct 2023 19:20:14 UTC
  
linux-rt-devel-5.10.197-1.ph4.x86_64.rpm | size : 12M , sha256 : 5f34375eff6eb4d8bd18ddaeaf360e0d8fa0c7b814119677e6ee39d9a428f02d , build time : Wed, 11 Oct 2023 17:34:46 UTC
  
linux-rt-docs-5.10.197-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 1fc3960b6097353640f89bc9b1e68db5683d99f0982717edf5ba15930bbe706e , build time : Wed, 11 Oct 2023 17:34:46 UTC
  
linux-secure-5.10.197-1.ph4.x86_64.rpm | size : 26M , sha256 : 57c648ab43d4c4157053b567869b5582c904cfd4517531575fc6d8516e99261f , build time : Wed, 11 Oct 2023 19:19:48 UTC
  
linux-secure-devel-5.10.197-1.ph4.x86_64.rpm | size : 12M , sha256 : 7d42f6b0fb1f68d3be45cc0d56bf14cacbaf3965f6b85eb28f784f4ed3a7ca3a , build time : Wed, 11 Oct 2023 17:34:41 UTC
  
linux-secure-docs-5.10.197-1.ph4.x86_64.rpm | size : 7.8M , sha256 : c3f543c17199ca1b5e45eb5a68d0e2ceb0acf138575fc6e53d00e45c1e90d2f2 , build time : Wed, 11 Oct 2023 17:34:41 UTC
  
linux-tools-5.10.197-1.ph4.x86_64.rpm | size : 1.7M , sha256 : 481132576dc368b8b6b75afac0ead7b93aa0e73f115a54371c8d123445a426c2 , build time : Wed, 11 Oct 2023 17:34:43 UTC
  
linux-aws-5.10.197-1.ph4.x86_64.rpm | size : 25M , sha256 : 5001ab49bfaa9d33de38a39eb0b4e4e614c1c19bfca8d60afe21a3aba09bee0a , build time : Wed, 11 Oct 2023 17:34:43 UTC
  
linux-aws-devel-5.10.197-1.ph4.x86_64.rpm | size : 12M , sha256 : 7066cdc2724bf6de6cd36e3a7225d6f691fa49863726d4a94c0d1e6f61dad0fb , build time : Wed, 11 Oct 2023 17:34:43 UTC
  
linux-aws-docs-5.10.197-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 6e33c122671a00797aae412658538b0f25875f4d0f95185930ef01e8343202fa , build time : Wed, 11 Oct 2023 17:34:43 UTC
  
linux-aws-drivers-gpu-5.10.197-1.ph4.x86_64.rpm | size : 2.3M , sha256 : d92c5cf2ae072f07929741213667419bd47587c6c07e3a441e5dd58df07e820d , build time : Wed, 11 Oct 2023 17:34:43 UTC
  
linux-aws-oprofile-5.10.197-1.ph4.x86_64.rpm | size : 48K , sha256 : f9e3916dbb1d456b6bdf79e8acdb08c0562a17e6c29ab3f3cec2c9dd5cae846e , build time : Wed, 11 Oct 2023 17:34:43 UTC
  
linux-aws-sound-5.10.197-1.ph4.x86_64.rpm | size : 272K , sha256 : f4a9d29e74d46bfe830db52c2aa5b57953e33c3ce51012e94869277866c60737 , build time : Wed, 11 Oct 2023 17:34:43 UTC
  
gawk-5.1.1-1.ph4.x86_64.rpm | size : 728K , sha256 : 376e55032a2b82ad087f3551f3a330384b8bbdd246d41a2674c7bf2707fc54f8 , build time : Wed, 11 Oct 2023 17:33:31 UTC
  
linux-secure-5.10.197-1.ph4.x86_64.rpm | size : 26M , sha256 : 57c648ab43d4c4157053b567869b5582c904cfd4517531575fc6d8516e99261f , build time : Wed, 11 Oct 2023 19:19:48 UTC
  
linux-secure-devel-5.10.197-1.ph4.x86_64.rpm | size : 12M , sha256 : 7d42f6b0fb1f68d3be45cc0d56bf14cacbaf3965f6b85eb28f784f4ed3a7ca3a , build time : Wed, 11 Oct 2023 17:34:41 UTC
  
linux-secure-docs-5.10.197-1.ph4.x86_64.rpm | size : 7.8M , sha256 : c3f543c17199ca1b5e45eb5a68d0e2ceb0acf138575fc6e53d00e45c1e90d2f2 , build time : Wed, 11 Oct 2023 17:34:41 UTC
  
linux-rt-5.10.197-1.ph4.x86_64.rpm | size : 31M , sha256 : 8387e902887c1abaae4ba76f9925ef7336c32224a3f2ee22e53e78f5f0d2136a , build time : Wed, 11 Oct 2023 19:20:14 UTC
  
linux-rt-devel-5.10.197-1.ph4.x86_64.rpm | size : 12M , sha256 : 5f34375eff6eb4d8bd18ddaeaf360e0d8fa0c7b814119677e6ee39d9a428f02d , build time : Wed, 11 Oct 2023 17:34:46 UTC
  
linux-rt-docs-5.10.197-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 1fc3960b6097353640f89bc9b1e68db5683d99f0982717edf5ba15930bbe706e , build time : Wed, 11 Oct 2023 17:34:46 UTC
  
linux-esx-5.10.197-1.ph4.x86_64.rpm | size : 15M , sha256 : d4e7852d296048bd10cdade0f6281f5724cf49051ae7729085ce98758030c9d0 , build time : Wed, 11 Oct 2023 19:17:39 UTC
  
linux-esx-devel-5.10.197-1.ph4.x86_64.rpm | size : 11M , sha256 : eb2963e9618f23d4c280ba82acc59b1398b6cd4b027562ee4e828ae725819ed5 , build time : Wed, 11 Oct 2023 17:34:43 UTC
  
linux-esx-docs-5.10.197-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 06f4c37f79edcf3a0ccacefdc8a51695ab1f675f7010cc1ae7c1508633e91ac5 , build time : Wed, 11 Oct 2023 17:34:43 UTC
  
wireshark-4.0.10-1.ph4.x86_64.rpm | size : 26M , sha256 : 06d3fd0718ba95f2412e474f25bcba4c5abe6ea02b361afc2c66ef4264236f72 , build time : Wed, 11 Oct 2023 17:34:42 UTC
  
wireshark-devel-4.0.10-1.ph4.x86_64.rpm | size : 920K , sha256 : 7a3b19b44bf8c657c97ce7a0bd4dd4903565a8eba06f755ad0c9bc77274de903 , build time : Wed, 11 Oct 2023 17:34:42 UTC
