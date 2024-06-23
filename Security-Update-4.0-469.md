



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-4.0-0469
  
Type            : Security
  
Severity        : ['Important', 'Moderate', 'Low']
  
Issue date      : 2023-09-13
  
Affected Release: 4.0

## Details
  
Updates of ['redis', 'linux', 'mozjs', 'libxml2', 'libvirt'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2023-22995](https://nvd.nist.gov/vuln/detail/CVE-2023-22995)']
  
mozjs - ['[CVE-2021-23960](https://nvd.nist.gov/vuln/detail/CVE-2021-23960)', '[CVE-2021-29984](https://nvd.nist.gov/vuln/detail/CVE-2021-29984)', '[CVE-2021-23954](https://nvd.nist.gov/vuln/detail/CVE-2021-23954)']

### Moderate
  
libxml2 - ['[CVE-2023-39615](https://nvd.nist.gov/vuln/detail/CVE-2023-39615)']
  
libvirt - ['[CVE-2021-4147](https://nvd.nist.gov/vuln/detail/CVE-2021-4147)']

### Low
  
redis - ['[CVE-2023-41053](https://nvd.nist.gov/vuln/detail/CVE-2023-41053)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
redis-7.0.12-2.ph4.x86_64.rpm | size : 1.4M , sha256 : 1eed12cf68df9338523ad415f44be24ae39517d59d6da23b6622d8c47f10ce4c , build time : Tue, 12 Sep 2023 21:29:54 UTC
  
linux-5.10.190-4.ph4.x86_64.rpm | size : 32M , sha256 : 4a9bcdc6349a71ce37c8a87ff7df63778abe691e5b7fb73e8b15c996d868ee0b , build time : Tue, 12 Sep 2023 23:28:35 UTC
  
linux-aws-5.10.190-3.ph4.x86_64.rpm | size : 25M , sha256 : f7be22c4f358494ae4e0a403c8999cae80be410b8bb12ce5c2897aac34e1d7da , build time : Tue, 12 Sep 2023 21:28:18 UTC
  
linux-aws-devel-5.10.190-3.ph4.x86_64.rpm | size : 12M , sha256 : 8029e4d2342914ae1265ffac9a92ba9bd80b04126937df7c176b97e6070f4de9 , build time : Tue, 12 Sep 2023 21:28:18 UTC
  
linux-aws-docs-5.10.190-3.ph4.x86_64.rpm | size : 7.8M , sha256 : e10091be564878ce0f2aef4335885d6e4b45628ed3b10366fbce56ff5617d7b0 , build time : Tue, 12 Sep 2023 21:28:18 UTC
  
linux-aws-drivers-gpu-5.10.190-3.ph4.x86_64.rpm | size : 2.3M , sha256 : 3c8144d79649f7d6766216a8179b2db0eff36d7d6c6403c2fa973326d7e77c2e , build time : Tue, 12 Sep 2023 21:28:18 UTC
  
linux-aws-oprofile-5.10.190-3.ph4.x86_64.rpm | size : 48K , sha256 : a8924e13bf0846fb4ff46dace26ad14ded269183d058281a7f6650b70f92ffb0 , build time : Tue, 12 Sep 2023 21:28:18 UTC
  
linux-aws-sound-5.10.190-3.ph4.x86_64.rpm | size : 272K , sha256 : bc8d12ce90ca5eef0a3d9d4a1d5fac0629a4f3089e5385000ba81897336eb8fa , build time : Tue, 12 Sep 2023 21:28:18 UTC
  
linux-devel-5.10.190-4.ph4.x86_64.rpm | size : 12M , sha256 : c6cd7ba6d06e1479ff430b0e4f57c22592fc0a80e98a73342966c0236424dd3a , build time : Tue, 12 Sep 2023 21:28:19 UTC
  
linux-docs-5.10.190-4.ph4.x86_64.rpm | size : 7.9M , sha256 : eaf7fe8b8e6f3a23f0f51911673fc720cb101b87abf36430314cf7a179a5456e , build time : Tue, 12 Sep 2023 21:28:19 UTC
  
linux-drivers-gpu-5.10.190-4.ph4.x86_64.rpm | size : 3.8M , sha256 : 57fe421ec7af051de080da448d9454a961f887ff104f22bbbe38cccd54cdbdad , build time : Tue, 12 Sep 2023 21:28:19 UTC
  
linux-drivers-intel-sgx-5.10.190-4.ph4.x86_64.rpm | size : 60K , sha256 : 663e11a23608ef9c022e6f96549135c42662c5f2f1516f8f04b8e15fb3e9c689 , build time : Tue, 12 Sep 2023 21:28:19 UTC
  
linux-drivers-sound-5.10.190-4.ph4.x86_64.rpm | size : 664K , sha256 : 246d41437863b09b830386883e793d30620625cbbcd841fab497df8237143067 , build time : Tue, 12 Sep 2023 21:28:19 UTC
  
linux-esx-5.10.190-3.ph4.x86_64.rpm | size : 15M , sha256 : 0b6afed597e738b0634e1919195124be698303b8cd9c6eda7a37c2c654290908 , build time : Tue, 12 Sep 2023 23:27:18 UTC
  
linux-esx-devel-5.10.190-3.ph4.x86_64.rpm | size : 11M , sha256 : 3ccc4662aafe44eda9077e84b67ce6e0921923c5916ea085b8a9efc63b1150b1 , build time : Tue, 12 Sep 2023 21:28:13 UTC
  
linux-esx-docs-5.10.190-3.ph4.x86_64.rpm | size : 7.8M , sha256 : 2921e96ec0e0a0f1b9582361660a5ee54d21bf300752538bcae3560aef6c4c50 , build time : Tue, 12 Sep 2023 21:28:13 UTC
  
linux-oprofile-5.10.190-4.ph4.x86_64.rpm | size : 68K , sha256 : d63f32cd7726326f09a4c4ffc95fe50404c31ff2254a4e31cc7ee56962a4ed3c , build time : Tue, 12 Sep 2023 21:28:19 UTC
  
linux-python3-perf-5.10.190-4.ph4.x86_64.rpm | size : 176K , sha256 : 9f26fc6bc0142f2db13301ffa26314acaa365fb7a93562525540738ab2238841 , build time : Tue, 12 Sep 2023 21:28:19 UTC
  
linux-rt-5.10.190-4.ph4.x86_64.rpm | size : 31M , sha256 : 5ca090e27147238324436748c77c2daa53b6a7dae0e5145a562a62cdc3122d31 , build time : Tue, 12 Sep 2023 23:27:31 UTC
  
linux-rt-devel-5.10.190-4.ph4.x86_64.rpm | size : 12M , sha256 : 3dd4b1b22ffb66801241d3e9b2aeccd7831670efa44b1ec0950513dae55d32b2 , build time : Tue, 12 Sep 2023 21:28:21 UTC
  
linux-rt-docs-5.10.190-4.ph4.x86_64.rpm | size : 7.8M , sha256 : dfa079d548357fe3660ab1f1ff36c900ace0891cba2ebc94c9069e5500f83fe5 , build time : Tue, 12 Sep 2023 21:28:21 UTC
  
linux-secure-5.10.190-4.ph4.x86_64.rpm | size : 26M , sha256 : e31ac2e0f8baec3ac887395dee02b93ea5cc3dd1677b8bed76e41e934aaa7d1c , build time : Tue, 12 Sep 2023 23:28:55 UTC
  
linux-secure-devel-5.10.190-4.ph4.x86_64.rpm | size : 12M , sha256 : b9f6b5194cb6e79318b282dedfe91c47dd775d6d007297d9d98587e79c6c8a6a , build time : Tue, 12 Sep 2023 21:28:11 UTC
  
linux-secure-docs-5.10.190-4.ph4.x86_64.rpm | size : 7.8M , sha256 : 5bee86ea737f22c85d65573be3c9a1db4ee789698531595b5904a8a86529934e , build time : Tue, 12 Sep 2023 21:28:11 UTC
  
linux-tools-5.10.190-4.ph4.x86_64.rpm | size : 1.7M , sha256 : 9924eac87e98fe72ae2cdbb674f220e1e7ecded66b252fe3ba37a8a706fc05f4 , build time : Tue, 12 Sep 2023 21:28:19 UTC
  
mozjs-78.15.0-1.ph4.x86_64.rpm | size : 8.0M , sha256 : 36e013fac1e2b78e188c14fe6ca2417b2bee2b6339508b7f10a382ea71e8913c , build time : Tue, 12 Sep 2023 22:32:03 UTC
  
mozjs-devel-78.15.0-1.ph4.x86_64.rpm | size : 552K , sha256 : 15987e87c1a74634e5a845f57019ba37eb9cb4ac9250e4be79d71f7ec580ffca , build time : Tue, 12 Sep 2023 22:32:03 UTC
  
libxml2-2.9.12-11.ph4.x86_64.rpm | size : 640K , sha256 : a468ac82bdb6f9ff3c767cd364892d032abbb084d57cb188922431206bb92eec , build time : Tue, 12 Sep 2023 21:27:59 UTC
  
libxml2-devel-2.9.12-11.ph4.x86_64.rpm | size : 628K , sha256 : 0cfe265f406dcec60417a2324a3ab9ac2dc648b0a165ab160119daf8c79760c2 , build time : Tue, 12 Sep 2023 21:27:59 UTC
  
libvirt-7.10.0-6.ph4.x86_64.rpm | size : 2.6M , sha256 : 8a66870d17b4f48fdbc827660fae52ce6d8122e78049017d2623e5dcd6022ceb , build time : Tue, 12 Sep 2023 21:57:03 UTC
  
libvirt-devel-7.10.0-6.ph4.x86_64.rpm | size : 68K , sha256 : bdedff6aaaa7080754eab738a0cadc7f905f66cdbd84f5cce6f73d7f18e0b71f , build time : Tue, 12 Sep 2023 21:57:03 UTC
  
libvirt-docs-7.10.0-6.ph4.x86_64.rpm | size : 2.9M , sha256 : 503eb48277cbca05aca6fd9d9a629717583723df1545b1cc804d9661fdb48f3d , build time : Tue, 12 Sep 2023 21:57:03 UTC
