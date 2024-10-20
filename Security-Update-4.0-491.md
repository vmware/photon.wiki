



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-4.0-0491
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2023-10-17
  
Affected Release: 4.0

## Details
  
Updates of ['linux-rt', 'go', 'linux-aws', 'linux-secure', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Important
  
go - ['[CVE-2023-39323](https://nvd.nist.gov/vuln/detail/CVE-2023-39323)']

### Moderate
  
linux-rt - ['[CVE-2023-5197](https://nvd.nist.gov/vuln/detail/CVE-2023-5197)']
  
linux-aws - ['[CVE-2023-5197](https://nvd.nist.gov/vuln/detail/CVE-2023-5197)']
  
linux-secure - ['[CVE-2023-5197](https://nvd.nist.gov/vuln/detail/CVE-2023-5197)']
  
linux - ['[CVE-2023-5197](https://nvd.nist.gov/vuln/detail/CVE-2023-5197)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-rt', 'linux-aws', 'linux-secure', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-rt-5.10.198-1.ph4.x86_64.rpm | size : 31M , sha256 : e06581021654c48acfb7fbc7d0d5d997c87e74a22336a80fe3b96d3036ac20b3 , build time : Tue, 17 Oct 2023 04:47:35 UTC
  
linux-rt-devel-5.10.198-1.ph4.x86_64.rpm | size : 12M , sha256 : 9eb2f8fe8f5d66a59ef4aae157f3f9fa28762de39149225be1b5342125e22c35 , build time : Tue, 17 Oct 2023 02:53:53 UTC
  
linux-rt-docs-5.10.198-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 18ec6d1349507a6a1118a697b5bc8f577aad6c9282966aac1d31940156212f27 , build time : Tue, 17 Oct 2023 02:53:53 UTC
  
go-1.20.10-1.ph4.x86_64.rpm | size : 77M , sha256 : 5913d905e48e713a5bd419ea774d15f2b622be424e13c30f62361c856f5888f1 , build time : Tue, 17 Oct 2023 02:51:57 UTC
  
go-md2man-2.0.0-21.ph4.x86_64.rpm | size : 724K , sha256 : aab8310f52ca22f7dc65114cf17d181ad58a85aa38e46613c302e8074eea901a , build time : Tue, 17 Oct 2023 03:14:57 UTC
  
linux-aws-5.10.198-1.ph4.x86_64.rpm | size : 25M , sha256 : 3ca97ee8fd35cc913649adf89834b065ec1c21c5405c8bd11f4953c539a76200 , build time : Tue, 17 Oct 2023 02:53:38 UTC
  
linux-aws-devel-5.10.198-1.ph4.x86_64.rpm | size : 12M , sha256 : 2515446dfa3afdf19b6163f36ccf39aed250b927205c74dc7c9fb02f42ba5a72 , build time : Tue, 17 Oct 2023 02:53:38 UTC
  
linux-aws-docs-5.10.198-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 5be4ac9337e038448dcc49fe2d8eba307f5730b9a240f3366130a90a0248eb1b , build time : Tue, 17 Oct 2023 02:53:38 UTC
  
linux-aws-drivers-gpu-5.10.198-1.ph4.x86_64.rpm | size : 2.3M , sha256 : ad6bce1705313f4f0df16a4800a89c5b86da8b9bf0c8ba1ca71aa18b16bc9b36 , build time : Tue, 17 Oct 2023 02:53:38 UTC
  
linux-aws-oprofile-5.10.198-1.ph4.x86_64.rpm | size : 48K , sha256 : bdba1118cf2657893f95b7ebacdbe541cf2fc2b93a0ed69e32eb50f25a8e345e , build time : Tue, 17 Oct 2023 02:53:38 UTC
  
linux-aws-sound-5.10.198-1.ph4.x86_64.rpm | size : 272K , sha256 : 6828a0e0fb792ba693f1f1abfe7e7abade39673b4c9a1aab878053900c2b3bc3 , build time : Tue, 17 Oct 2023 02:53:38 UTC
  
linux-secure-5.10.198-1.ph4.x86_64.rpm | size : 26M , sha256 : 2fe37b8fe38883b069123f51a4ec2471061f717684f7d00d735edbd4b67ae99c , build time : Tue, 17 Oct 2023 04:45:40 UTC
  
linux-secure-devel-5.10.198-1.ph4.x86_64.rpm | size : 12M , sha256 : 5bad28de0d5319b6d69301bf1dd598cedea0918161e97e47435e7b89832610c4 , build time : Tue, 17 Oct 2023 02:51:59 UTC
  
linux-secure-docs-5.10.198-1.ph4.x86_64.rpm | size : 7.8M , sha256 : c4689434ceb2212eca5e41415884addfda443f326352f2c3f5d58e760b5b1ca0 , build time : Tue, 17 Oct 2023 02:51:59 UTC
  
linux-5.10.198-1.ph4.x86_64.rpm | size : 32M , sha256 : e8c213fa9319d3abbcda12783325d1b58cac9960d50956ea95415d013c67241b , build time : Tue, 17 Oct 2023 04:47:06 UTC
  
linux-aws-5.10.198-1.ph4.x86_64.rpm | size : 25M , sha256 : 3ca97ee8fd35cc913649adf89834b065ec1c21c5405c8bd11f4953c539a76200 , build time : Tue, 17 Oct 2023 02:53:38 UTC
  
linux-aws-devel-5.10.198-1.ph4.x86_64.rpm | size : 12M , sha256 : 2515446dfa3afdf19b6163f36ccf39aed250b927205c74dc7c9fb02f42ba5a72 , build time : Tue, 17 Oct 2023 02:53:38 UTC
  
linux-aws-docs-5.10.198-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 5be4ac9337e038448dcc49fe2d8eba307f5730b9a240f3366130a90a0248eb1b , build time : Tue, 17 Oct 2023 02:53:38 UTC
  
linux-aws-drivers-gpu-5.10.198-1.ph4.x86_64.rpm | size : 2.3M , sha256 : ad6bce1705313f4f0df16a4800a89c5b86da8b9bf0c8ba1ca71aa18b16bc9b36 , build time : Tue, 17 Oct 2023 02:53:38 UTC
  
linux-aws-oprofile-5.10.198-1.ph4.x86_64.rpm | size : 48K , sha256 : bdba1118cf2657893f95b7ebacdbe541cf2fc2b93a0ed69e32eb50f25a8e345e , build time : Tue, 17 Oct 2023 02:53:38 UTC
  
linux-aws-sound-5.10.198-1.ph4.x86_64.rpm | size : 272K , sha256 : 6828a0e0fb792ba693f1f1abfe7e7abade39673b4c9a1aab878053900c2b3bc3 , build time : Tue, 17 Oct 2023 02:53:38 UTC
  
linux-devel-5.10.198-1.ph4.x86_64.rpm | size : 12M , sha256 : d4df80f0ad3855598c83a33e519c8adb6ef11cce6b186cb79e0606d0a2c62e81 , build time : Tue, 17 Oct 2023 02:53:40 UTC
  
linux-docs-5.10.198-1.ph4.x86_64.rpm | size : 7.9M , sha256 : c987ce8870061ee083b0274ccd5ed331a5d55134649735c22ffa812d8c3e1938 , build time : Tue, 17 Oct 2023 02:53:40 UTC
  
linux-drivers-gpu-5.10.198-1.ph4.x86_64.rpm | size : 3.8M , sha256 : ae0eb569b65d6c6a3246cb7246fe70d226ed5a9336071f292e12487ec47aa855 , build time : Tue, 17 Oct 2023 02:53:40 UTC
  
linux-drivers-intel-sgx-5.10.198-1.ph4.x86_64.rpm | size : 64K , sha256 : 49e1eb6cee171a7efdf9231123a5fd3df8ec796d0a399bac63dd820d5e723114 , build time : Tue, 17 Oct 2023 02:53:40 UTC
  
linux-drivers-sound-5.10.198-1.ph4.x86_64.rpm | size : 664K , sha256 : ee2a4ff0798fac45459c640dc56a7f7c39ab22d526447319e6c58d66f830a2a4 , build time : Tue, 17 Oct 2023 02:53:40 UTC
  
linux-esx-5.10.198-1.ph4.x86_64.rpm | size : 15M , sha256 : 002961bdee54ca523a7a2425b3d476511e86d585bb46561c4491cabcb779a47e , build time : Tue, 17 Oct 2023 04:46:41 UTC
  
linux-esx-devel-5.10.198-1.ph4.x86_64.rpm | size : 11M , sha256 : 087c215152a3d3864eecb5498fcf0d9e940a53a64cdcad71ef4327a5bdb308e4 , build time : Tue, 17 Oct 2023 02:52:00 UTC
  
linux-esx-docs-5.10.198-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 1ed380551c6f2a4d61528788608d8d539e30779cdf96f0ea9be19a6e8141640b , build time : Tue, 17 Oct 2023 02:52:00 UTC
  
linux-oprofile-5.10.198-1.ph4.x86_64.rpm | size : 68K , sha256 : 76491c64c072aa2b91d3170b07a35126bf2989002777daaa68dfd3b25800d2bf , build time : Tue, 17 Oct 2023 02:53:40 UTC
  
linux-python3-perf-5.10.198-1.ph4.x86_64.rpm | size : 176K , sha256 : 030e1d275b5d5efd78806a5a35f8909879c4298430951d2e08ad5f4f2b214c27 , build time : Tue, 17 Oct 2023 02:53:40 UTC
  
linux-rt-5.10.198-1.ph4.x86_64.rpm | size : 31M , sha256 : e06581021654c48acfb7fbc7d0d5d997c87e74a22336a80fe3b96d3036ac20b3 , build time : Tue, 17 Oct 2023 04:47:35 UTC
  
linux-rt-devel-5.10.198-1.ph4.x86_64.rpm | size : 12M , sha256 : 9eb2f8fe8f5d66a59ef4aae157f3f9fa28762de39149225be1b5342125e22c35 , build time : Tue, 17 Oct 2023 02:53:53 UTC
  
linux-rt-docs-5.10.198-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 18ec6d1349507a6a1118a697b5bc8f577aad6c9282966aac1d31940156212f27 , build time : Tue, 17 Oct 2023 02:53:53 UTC
  
linux-secure-5.10.198-1.ph4.x86_64.rpm | size : 26M , sha256 : 2fe37b8fe38883b069123f51a4ec2471061f717684f7d00d735edbd4b67ae99c , build time : Tue, 17 Oct 2023 04:45:40 UTC
  
linux-secure-devel-5.10.198-1.ph4.x86_64.rpm | size : 12M , sha256 : 5bad28de0d5319b6d69301bf1dd598cedea0918161e97e47435e7b89832610c4 , build time : Tue, 17 Oct 2023 02:51:59 UTC
  
linux-secure-docs-5.10.198-1.ph4.x86_64.rpm | size : 7.8M , sha256 : c4689434ceb2212eca5e41415884addfda443f326352f2c3f5d58e760b5b1ca0 , build time : Tue, 17 Oct 2023 02:51:59 UTC
  
linux-tools-5.10.198-1.ph4.x86_64.rpm | size : 1.7M , sha256 : 29f0cc482766f1a2f3fe8246e42965785c9394b8770a9c36d0c8f58e51e1001e , build time : Tue, 17 Oct 2023 02:53:40 UTC
