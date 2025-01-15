



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-4.0-0065
  
Type            : Security
  
Severity        : ['Important', 'Moderate', 'Low']
  
Issue date      : 2021-07-21
  
Affected Release: 4.0

## Details
  
Updates of ['systemd', 'linux-esx', 'linux-aws', 'linux-rt', 'linux-secure', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-esx - ['[CVE-2021-33909](https://nvd.nist.gov/vuln/detail/CVE-2021-33909)']
  
linux-aws - ['[CVE-2021-33909](https://nvd.nist.gov/vuln/detail/CVE-2021-33909)']
  
linux-rt - ['[CVE-2021-33909](https://nvd.nist.gov/vuln/detail/CVE-2021-33909)']
  
linux-secure - ['[CVE-2021-33909](https://nvd.nist.gov/vuln/detail/CVE-2021-33909)']
  
linux - ['[CVE-2022-29582](https://nvd.nist.gov/vuln/detail/CVE-2022-29582)', '[CVE-2022-0847](https://nvd.nist.gov/vuln/detail/CVE-2022-0847)', '[CVE-2022-30594](https://nvd.nist.gov/vuln/detail/CVE-2022-30594)', '[CVE-2021-39685](https://nvd.nist.gov/vuln/detail/CVE-2021-39685)', '[CVE-2022-0185](https://nvd.nist.gov/vuln/detail/CVE-2022-0185)', '[CVE-2022-1353](https://nvd.nist.gov/vuln/detail/CVE-2022-1353)', '[CVE-2022-1729](https://nvd.nist.gov/vuln/detail/CVE-2022-1729)', '[CVE-2022-28893](https://nvd.nist.gov/vuln/detail/CVE-2022-28893)', '[CVE-2022-1998](https://nvd.nist.gov/vuln/detail/CVE-2022-1998)', '[CVE-2021-44733](https://nvd.nist.gov/vuln/detail/CVE-2021-44733)', '[CVE-2022-1055](https://nvd.nist.gov/vuln/detail/CVE-2022-1055)', '[CVE-2021-33909](https://nvd.nist.gov/vuln/detail/CVE-2021-33909)', '[CVE-2021-4197](https://nvd.nist.gov/vuln/detail/CVE-2021-4197)', '[CVE-2022-1158](https://nvd.nist.gov/vuln/detail/CVE-2022-1158)', '[CVE-2022-48626](https://nvd.nist.gov/vuln/detail/CVE-2022-48626)', '[CVE-2022-1786](https://nvd.nist.gov/vuln/detail/CVE-2022-1786)', '[CVE-2022-29581](https://nvd.nist.gov/vuln/detail/CVE-2022-29581)', '[CVE-2021-46936](https://nvd.nist.gov/vuln/detail/CVE-2021-46936)']

### Moderate
  
systemd - ['[CVE-2021-33910](https://nvd.nist.gov/vuln/detail/CVE-2021-33910)']
  
linux - ['[CVE-2021-46933](https://nvd.nist.gov/vuln/detail/CVE-2021-46933)', '[CVE-2023-1582](https://nvd.nist.gov/vuln/detail/CVE-2023-1582)', '[CVE-2021-46935](https://nvd.nist.gov/vuln/detail/CVE-2021-46935)', '[CVE-2020-36516](https://nvd.nist.gov/vuln/detail/CVE-2020-36516)', '[CVE-2022-48629](https://nvd.nist.gov/vuln/detail/CVE-2022-48629)', '[CVE-2022-0494](https://nvd.nist.gov/vuln/detail/CVE-2022-0494)', '[CVE-2022-0001](https://nvd.nist.gov/vuln/detail/CVE-2022-0001)', '[CVE-2022-2991](https://nvd.nist.gov/vuln/detail/CVE-2022-2991)', '[CVE-2021-45095](https://nvd.nist.gov/vuln/detail/CVE-2021-45095)', '[CVE-2022-0854](https://nvd.nist.gov/vuln/detail/CVE-2022-0854)', '[CVE-2022-1516](https://nvd.nist.gov/vuln/detail/CVE-2022-1516)', '[CVE-2023-1249](https://nvd.nist.gov/vuln/detail/CVE-2023-1249)', '[CVE-2022-0617](https://nvd.nist.gov/vuln/detail/CVE-2022-0617)', '[CVE-2021-43975](https://nvd.nist.gov/vuln/detail/CVE-2021-43975)']

### Low
  
linux - ['[CVE-2021-46934](https://nvd.nist.gov/vuln/detail/CVE-2021-46934)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['systemd', 'linux-esx', 'linux-aws', 'linux-rt', 'linux-secure', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
systemd-247.6-2.ph4.x86_64.rpm | size : 11M , sha256 : b7df9ebd1840324e5bfc6bf7ebee6f7119ff1f34d273a0930bb777ce31051f96 , build time : Wed, 21 Jul 2021 02:51:58 UTC
  
systemd-container-247.6-2.ph4.x86_64.rpm | size : 228K , sha256 : 632ff2300bdafdc03c0f1f659e84b7295005576cb9f029c4c81c7cfb77dea1c6 , build time : Wed, 21 Jul 2021 02:51:58 UTC
  
systemd-devel-247.6-2.ph4.x86_64.rpm | size : 44K , sha256 : 0baefdd902d5efdbadfcec592765f3911c01cac6a1263211afb60fd7c4a5b35b , build time : Wed, 21 Jul 2021 02:51:58 UTC
  
systemd-journal-remote-247.6-2.ph4.x86_64.rpm | size : 76K , sha256 : 4e72689b1b5b163a1a8dbefa3c9f9516d1236d461a7223ad48584faabbe6d958 , build time : Wed, 21 Jul 2021 02:51:58 UTC
  
systemd-lang-247.6-2.ph4.x86_64.rpm | size : 96K , sha256 : e28169279fe46f104495dacca5cc869480601222241416e9332466c3c1abe334 , build time : Wed, 21 Jul 2021 02:51:58 UTC
  
systemd-libs-247.6-2.ph4.x86_64.rpm | size : 1.3M , sha256 : 938faf11d004ca125546dbe8781273f4ce6964eb3f952f8cbd064c69a576ef3b , build time : Wed, 21 Jul 2021 02:51:58 UTC
  
systemd-pam-247.6-2.ph4.x86_64.rpm | size : 468K , sha256 : 4e5c934a891d804c6f45fbc4f22a5f0f3b885b618b2e58a1a7cf05554ffb80f6 , build time : Wed, 21 Jul 2021 02:51:58 UTC
  
systemd-rpm-macros-247.6-2.ph4.noarch.rpm | size : 20K , sha256 : e78dcf1a57aae9f3e483ecb74c7d1b8480111026d918a68e6fc3e9db9627267c , build time : Wed, 21 Jul 2021 02:51:58 UTC
  
systemd-tests-247.6-2.ph4.x86_64.rpm | size : 7.0M , sha256 : d1f649fb19ecdd1bf4a7c0a9808a2f8dfd54658260906492f585c9722d95efa9 , build time : Wed, 21 Jul 2021 02:51:58 UTC
  
systemd-udev-247.6-2.ph4.x86_64.rpm | size : 1.3M , sha256 : b8147bb4647b7a656ad9a0920ef045025dedc7cc38652dedc042cf5f20ed137c , build time : Wed, 21 Jul 2021 02:51:58 UTC
  
linux-esx-5.10.46-2.ph4.x86_64.rpm | size : 12M , sha256 : 5602a6358a11c81149b6d6cddb996a26c2b261426fa49eeb0cf32271ae1a3a4b , build time : Wed, 21 Jul 2021 04:37:17 UTC
  
linux-esx-devel-5.10.46-2.ph4.x86_64.rpm | size : 11M , sha256 : e22225aed4220078ddd6550c14f81e29cb15152955fc70917ccb8a86b1528e11 , build time : Wed, 21 Jul 2021 02:51:57 UTC
  
linux-esx-docs-5.10.46-2.ph4.x86_64.rpm | size : 7.8M , sha256 : 44ccea89960e4d3f5ae19a862e7875784f3d6e4b3cc4bd906f77663d8fbdc908 , build time : Wed, 21 Jul 2021 02:51:57 UTC
  
linux-aws-5.10.46-2.ph4.x86_64.rpm | size : 23M , sha256 : 3b002b4d63990c30caf08a3ef60ddf8ed13f4969583b6c2960f91e81dfb803b8 , build time : Wed, 21 Jul 2021 03:01:28 UTC
  
linux-aws-devel-5.10.46-2.ph4.x86_64.rpm | size : 12M , sha256 : 1ea34bf9027980a2284035bbf7ae9cb8baeaf6f85acd65806f6aba4b8913eddf , build time : Wed, 21 Jul 2021 03:01:28 UTC
  
linux-aws-docs-5.10.46-2.ph4.x86_64.rpm | size : 7.8M , sha256 : 7a9705e8a75ca0475e3f11c2a64f3967e1c6e72b738bd736918f384df2ce2cf6 , build time : Wed, 21 Jul 2021 03:01:28 UTC
  
linux-aws-drivers-gpu-5.10.46-2.ph4.x86_64.rpm | size : 2.2M , sha256 : 1508ec9085ca4df4ac20784c6614bcb1929c9cad2228ba893b8b6a59bda5eda1 , build time : Wed, 21 Jul 2021 03:01:28 UTC
  
linux-aws-oprofile-5.10.46-2.ph4.x86_64.rpm | size : 40K , sha256 : 60931ee78ac945c70d21de6639353e1f32a9abc1224329cd79663c9490a7c17a , build time : Wed, 21 Jul 2021 03:01:28 UTC
  
linux-aws-sound-5.10.46-2.ph4.x86_64.rpm | size : 252K , sha256 : 6a142f1ffa075939134a9b44a1485e27398fb548225493ef7079ec04478e3fe6 , build time : Wed, 21 Jul 2021 03:01:28 UTC
  
linux-rt-5.10.46-2.ph4.x86_64.rpm | size : 28M , sha256 : fe75afac3d84be440a7617a584f7c2ccdf97d986097da9e6ce5f401f350ba9eb , build time : Wed, 21 Jul 2021 04:36:18 UTC
  
linux-rt-devel-5.10.46-2.ph4.x86_64.rpm | size : 12M , sha256 : 1babe47c8645c1c950cf3fc1a270e8db2c763021f9ee1bf67ae1ac8fbbbe33b1 , build time : Wed, 21 Jul 2021 03:01:44 UTC
  
linux-rt-docs-5.10.46-2.ph4.x86_64.rpm | size : 7.8M , sha256 : 4234e4ba00fc7dd3ecacbd709a0205f9229d6a1e500ef2d17248d0b98ec28b90 , build time : Wed, 21 Jul 2021 03:01:44 UTC
  
linux-secure-5.10.46-2.ph4.x86_64.rpm | size : 26M , sha256 : daa64ad2f4ff1d24cd9586a4983c4ef49ad793b2b8fd9e9cd7a79dff9617c37e , build time : Wed, 21 Jul 2021 04:36:43 UTC
  
linux-secure-devel-5.10.46-2.ph4.x86_64.rpm | size : 12M , sha256 : e8b14de309fd56400d6d4e0d5819de8394223c05c249281e1acca67a4b166348 , build time : Wed, 21 Jul 2021 02:51:57 UTC
  
linux-secure-docs-5.10.46-2.ph4.x86_64.rpm | size : 7.8M , sha256 : ab640e34d832390d51a60e8236733f4c493f6ba965bb9c80999b9939a1a5df12 , build time : Wed, 21 Jul 2021 02:51:57 UTC
  
linux-5.10.46-2.ph4.x86_64.rpm | size : 29M , sha256 : c1f82ffe13142934e6387780ffc61e531b0dd21f4e89e3fc6988d12e83f20b2a , build time : Wed, 21 Jul 2021 04:38:49 UTC
  
linux-aws-5.10.46-2.ph4.x86_64.rpm | size : 23M , sha256 : 3b002b4d63990c30caf08a3ef60ddf8ed13f4969583b6c2960f91e81dfb803b8 , build time : Wed, 21 Jul 2021 03:01:28 UTC
  
linux-aws-devel-5.10.46-2.ph4.x86_64.rpm | size : 12M , sha256 : 1ea34bf9027980a2284035bbf7ae9cb8baeaf6f85acd65806f6aba4b8913eddf , build time : Wed, 21 Jul 2021 03:01:28 UTC
  
linux-aws-docs-5.10.46-2.ph4.x86_64.rpm | size : 7.8M , sha256 : 7a9705e8a75ca0475e3f11c2a64f3967e1c6e72b738bd736918f384df2ce2cf6 , build time : Wed, 21 Jul 2021 03:01:28 UTC
  
linux-aws-drivers-gpu-5.10.46-2.ph4.x86_64.rpm | size : 2.2M , sha256 : 1508ec9085ca4df4ac20784c6614bcb1929c9cad2228ba893b8b6a59bda5eda1 , build time : Wed, 21 Jul 2021 03:01:28 UTC
  
linux-aws-oprofile-5.10.46-2.ph4.x86_64.rpm | size : 40K , sha256 : 60931ee78ac945c70d21de6639353e1f32a9abc1224329cd79663c9490a7c17a , build time : Wed, 21 Jul 2021 03:01:28 UTC
  
linux-aws-sound-5.10.46-2.ph4.x86_64.rpm | size : 252K , sha256 : 6a142f1ffa075939134a9b44a1485e27398fb548225493ef7079ec04478e3fe6 , build time : Wed, 21 Jul 2021 03:01:28 UTC
  
linux-devel-5.10.46-2.ph4.x86_64.rpm | size : 12M , sha256 : 6a4198c17655946737dcd0e8de549294f0c20bbdbd6e435371bd1d7a93b2e847 , build time : Wed, 21 Jul 2021 03:01:29 UTC
  
linux-docs-5.10.46-2.ph4.x86_64.rpm | size : 7.9M , sha256 : d5dd396d04c005567fd48a3cfd50f25504cdd3fedba0a35135b0b036b7f11783 , build time : Wed, 21 Jul 2021 03:01:29 UTC
  
linux-drivers-gpu-5.10.46-2.ph4.x86_64.rpm | size : 3.5M , sha256 : c8c65a094dc1787389eb869114798df8067b3bc534048ddc0e47f367f0d68606 , build time : Wed, 21 Jul 2021 03:01:29 UTC
  
linux-drivers-intel-sgx-5.10.46-2.ph4.x86_64.rpm | size : 52K , sha256 : 155e066402a5756935f4cf26c0cb532b24f208414cc96442fec891e01c277434 , build time : Wed, 21 Jul 2021 03:01:29 UTC
  
linux-drivers-sound-5.10.46-2.ph4.x86_64.rpm | size : 612K , sha256 : a5d24039bf952b3c7ea3524789a8e8ded24b6792d83ce60ed62200aa8b2046a7 , build time : Wed, 21 Jul 2021 03:01:29 UTC
  
linux-esx-5.10.46-2.ph4.x86_64.rpm | size : 12M , sha256 : 5602a6358a11c81149b6d6cddb996a26c2b261426fa49eeb0cf32271ae1a3a4b , build time : Wed, 21 Jul 2021 04:37:17 UTC
  
linux-esx-devel-5.10.46-2.ph4.x86_64.rpm | size : 11M , sha256 : e22225aed4220078ddd6550c14f81e29cb15152955fc70917ccb8a86b1528e11 , build time : Wed, 21 Jul 2021 02:51:57 UTC
  
linux-esx-docs-5.10.46-2.ph4.x86_64.rpm | size : 7.8M , sha256 : 44ccea89960e4d3f5ae19a862e7875784f3d6e4b3cc4bd906f77663d8fbdc908 , build time : Wed, 21 Jul 2021 02:51:57 UTC
  
linux-oprofile-5.10.46-2.ph4.x86_64.rpm | size : 60K , sha256 : f32c4190865e25bcaf956119990a78d7b0daa0b7c4b7d963391a4ad49dee5609 , build time : Wed, 21 Jul 2021 03:01:29 UTC
  
linux-python3-perf-5.10.46-2.ph4.x86_64.rpm | size : 168K , sha256 : 709edd8c5d59d7872d5c08c5d04c8a6956be832e490845e93c9226ce5d43bf00 , build time : Wed, 21 Jul 2021 03:01:29 UTC
  
linux-rt-5.10.46-2.ph4.x86_64.rpm | size : 28M , sha256 : fe75afac3d84be440a7617a584f7c2ccdf97d986097da9e6ce5f401f350ba9eb , build time : Wed, 21 Jul 2021 04:36:18 UTC
  
linux-rt-devel-5.10.46-2.ph4.x86_64.rpm | size : 12M , sha256 : 1babe47c8645c1c950cf3fc1a270e8db2c763021f9ee1bf67ae1ac8fbbbe33b1 , build time : Wed, 21 Jul 2021 03:01:44 UTC
  
linux-rt-docs-5.10.46-2.ph4.x86_64.rpm | size : 7.8M , sha256 : 4234e4ba00fc7dd3ecacbd709a0205f9229d6a1e500ef2d17248d0b98ec28b90 , build time : Wed, 21 Jul 2021 03:01:44 UTC
  
linux-secure-5.10.46-2.ph4.x86_64.rpm | size : 26M , sha256 : daa64ad2f4ff1d24cd9586a4983c4ef49ad793b2b8fd9e9cd7a79dff9617c37e , build time : Wed, 21 Jul 2021 04:36:43 UTC
  
linux-secure-devel-5.10.46-2.ph4.x86_64.rpm | size : 12M , sha256 : e8b14de309fd56400d6d4e0d5819de8394223c05c249281e1acca67a4b166348 , build time : Wed, 21 Jul 2021 02:51:57 UTC
  
linux-secure-docs-5.10.46-2.ph4.x86_64.rpm | size : 7.8M , sha256 : ab640e34d832390d51a60e8236733f4c493f6ba965bb9c80999b9939a1a5df12 , build time : Wed, 21 Jul 2021 02:51:57 UTC
  
linux-tools-5.10.46-2.ph4.x86_64.rpm | size : 1.7M , sha256 : 736be196d823ca5286b481d7b26617d1dee99a54f305349a356455919a904717 , build time : Wed, 21 Jul 2021 03:01:29 UTC
