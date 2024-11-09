



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-4.0-0465
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2023-09-06
  
Affected Release: 4.0

## Details
  
Updates of ['linux-secure', 'linux-aws', 'libssh2', 'linux-rt', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-secure - ['[CVE-2023-40283](https://nvd.nist.gov/vuln/detail/CVE-2023-40283)']
  
linux-aws - ['[CVE-2023-40283](https://nvd.nist.gov/vuln/detail/CVE-2023-40283)']
  
libssh2 - ['[CVE-2020-22218](https://nvd.nist.gov/vuln/detail/CVE-2020-22218)']
  
linux-rt - ['[CVE-2023-40283](https://nvd.nist.gov/vuln/detail/CVE-2023-40283)']
  
linux - ['[CVE-2023-40283](https://nvd.nist.gov/vuln/detail/CVE-2023-40283)']

### Moderate
  
linux-secure - ['[CVE-2023-3610](https://nvd.nist.gov/vuln/detail/CVE-2023-3610)', '[CVE-2023-4194](https://nvd.nist.gov/vuln/detail/CVE-2023-4194)', '[CVE-2023-3863](https://nvd.nist.gov/vuln/detail/CVE-2023-3863)']
  
linux-aws - ['[CVE-2023-3610](https://nvd.nist.gov/vuln/detail/CVE-2023-3610)', '[CVE-2023-4194](https://nvd.nist.gov/vuln/detail/CVE-2023-4194)', '[CVE-2023-3863](https://nvd.nist.gov/vuln/detail/CVE-2023-3863)']
  
linux-rt - ['[CVE-2023-3610](https://nvd.nist.gov/vuln/detail/CVE-2023-3610)', '[CVE-2023-4194](https://nvd.nist.gov/vuln/detail/CVE-2023-4194)', '[CVE-2023-3863](https://nvd.nist.gov/vuln/detail/CVE-2023-3863)']
  
linux - ['[CVE-2023-3610](https://nvd.nist.gov/vuln/detail/CVE-2023-3610)', '[CVE-2023-4194](https://nvd.nist.gov/vuln/detail/CVE-2023-4194)', '[CVE-2023-3863](https://nvd.nist.gov/vuln/detail/CVE-2023-3863)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-secure', 'linux-aws', 'linux-rt', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-secure-5.10.190-1.ph4.x86_64.rpm | size : 26M , sha256 : 061cc3c7580478e891052f4bcac75c19da03962502346fa866da55784cfe07a5 , build time : Tue, 05 Sep 2023 17:12:35 UTC
  
linux-secure-devel-5.10.190-1.ph4.x86_64.rpm | size : 12M , sha256 : b507ba83e29519093779a4ab9cf4572940abe60e6fd6be10754876d56ff7de45 , build time : Tue, 05 Sep 2023 15:24:09 UTC
  
linux-secure-docs-5.10.190-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 81dc23454db54fabcd97e35fb6ab0ee07bfec945a55a7ec40db9391f5c5fdf2b , build time : Tue, 05 Sep 2023 15:24:09 UTC
  
linux-aws-5.10.190-1.ph4.x86_64.rpm | size : 25M , sha256 : 9fde4987b9abe3d623300259fb1e3e085e1a9360365225596f21c5a26f41a6be , build time : Tue, 05 Sep 2023 15:31:02 UTC
  
linux-aws-devel-5.10.190-1.ph4.x86_64.rpm | size : 12M , sha256 : 46992fd6dddca38e00599f191a5c0df66659a93f969ac237c90411544651f790 , build time : Tue, 05 Sep 2023 15:31:02 UTC
  
linux-aws-docs-5.10.190-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 4d0910587c4ac88871cc443e841d6e3ac127adef6ac58e8d1b12f9fd80432de0 , build time : Tue, 05 Sep 2023 15:31:02 UTC
  
linux-aws-drivers-gpu-5.10.190-1.ph4.x86_64.rpm | size : 2.3M , sha256 : 53a93c0d891b50f73c24ef9a7d28e623fbbfc630f1874b6c13acaa858352448f , build time : Tue, 05 Sep 2023 15:31:02 UTC
  
linux-aws-oprofile-5.10.190-1.ph4.x86_64.rpm | size : 48K , sha256 : 2fddce893b902d27db7cc1eed0b11c9e68a436f2aa99b7c60c919bf79bf899d9 , build time : Tue, 05 Sep 2023 15:31:02 UTC
  
linux-aws-sound-5.10.190-1.ph4.x86_64.rpm | size : 272K , sha256 : 365ea591ca90d82f71792dc272b7c57ca08ef3f2c368c007c10bf2514b6fc1d8 , build time : Tue, 05 Sep 2023 15:31:02 UTC
  
libssh2-1.11.0-1.ph4.x86_64.rpm | size : 124K , sha256 : 8774f9e31e510841b831910b0061d1d11e4fcb9e33e9b5530e89f18bd2b534a0 , build time : Tue, 05 Sep 2023 15:24:03 UTC
  
libssh2-devel-1.11.0-1.ph4.x86_64.rpm | size : 148K , sha256 : 940fa2365ad121b0ac99edbfefe6bd78302b39b42f698e1d2f5e75e4804e3a68 , build time : Tue, 05 Sep 2023 15:24:03 UTC
  
linux-rt-5.10.190-1.ph4.x86_64.rpm | size : 31M , sha256 : 3c2137b5b27a7c2b915c1b2d36b3f1d1ffd2b3074ab21342b3e59a177976c7d5 , build time : Tue, 05 Sep 2023 17:15:03 UTC
  
linux-rt-devel-5.10.190-1.ph4.x86_64.rpm | size : 12M , sha256 : 2b1058d5b42cfa60f5d55ef35e4c12f46287b675650761ad4d932c9abc576fd9 , build time : Tue, 05 Sep 2023 15:31:37 UTC
  
linux-rt-docs-5.10.190-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 4a5e407d6f4928f485c24b5db15eeeb54f4b5d43f768f7a0be2206034328f466 , build time : Tue, 05 Sep 2023 15:31:37 UTC
  
linux-5.10.190-1.ph4.x86_64.rpm | size : 32M , sha256 : 70b6467fc697d880b779c82afa135ad8a45aa6e25afd93284abe3e6d46cbf146 , build time : Tue, 05 Sep 2023 17:13:54 UTC
  
linux-api-headers-5.10.190-1.ph4.noarch.rpm | size : 1.3M , sha256 : e8da9db2fe32389af8682e6b96d8faa4b31e9e53b636e0cc0db5ea3606163ce3 , build time : Tue, 05 Sep 2023 15:22:42 UTC
  
linux-aws-5.10.190-1.ph4.x86_64.rpm | size : 25M , sha256 : 9fde4987b9abe3d623300259fb1e3e085e1a9360365225596f21c5a26f41a6be , build time : Tue, 05 Sep 2023 15:31:02 UTC
  
linux-aws-devel-5.10.190-1.ph4.x86_64.rpm | size : 12M , sha256 : 46992fd6dddca38e00599f191a5c0df66659a93f969ac237c90411544651f790 , build time : Tue, 05 Sep 2023 15:31:02 UTC
  
linux-aws-docs-5.10.190-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 4d0910587c4ac88871cc443e841d6e3ac127adef6ac58e8d1b12f9fd80432de0 , build time : Tue, 05 Sep 2023 15:31:02 UTC
  
linux-aws-drivers-gpu-5.10.190-1.ph4.x86_64.rpm | size : 2.3M , sha256 : 53a93c0d891b50f73c24ef9a7d28e623fbbfc630f1874b6c13acaa858352448f , build time : Tue, 05 Sep 2023 15:31:02 UTC
  
linux-aws-oprofile-5.10.190-1.ph4.x86_64.rpm | size : 48K , sha256 : 2fddce893b902d27db7cc1eed0b11c9e68a436f2aa99b7c60c919bf79bf899d9 , build time : Tue, 05 Sep 2023 15:31:02 UTC
  
linux-aws-sound-5.10.190-1.ph4.x86_64.rpm | size : 272K , sha256 : 365ea591ca90d82f71792dc272b7c57ca08ef3f2c368c007c10bf2514b6fc1d8 , build time : Tue, 05 Sep 2023 15:31:02 UTC
  
linux-devel-5.10.190-1.ph4.x86_64.rpm | size : 12M , sha256 : dac2812763120f0d3863a05644ece45d35b1842834031c5cb1736f2d1dfb9c20 , build time : Tue, 05 Sep 2023 15:31:07 UTC
  
linux-docs-5.10.190-1.ph4.x86_64.rpm | size : 7.9M , sha256 : 9a7b69a9ecc75b9354dd5ec17f9de93b7a27284e6d6ebbd0bcb60db0e50ccbb3 , build time : Tue, 05 Sep 2023 15:31:07 UTC
  
linux-drivers-gpu-5.10.190-1.ph4.x86_64.rpm | size : 3.8M , sha256 : 17a8fac0078db882b824acad77df6332de4e1f906305ce01f941dcca8399f2f3 , build time : Tue, 05 Sep 2023 15:31:07 UTC
  
linux-drivers-intel-sgx-5.10.190-1.ph4.x86_64.rpm | size : 60K , sha256 : f9466d951a5b6157d639873543983481dbe247eb76293ba41d182f04ca3d0fbd , build time : Tue, 05 Sep 2023 15:31:07 UTC
  
linux-drivers-sound-5.10.190-1.ph4.x86_64.rpm | size : 664K , sha256 : cb8f78cc2fcbf5cd9ba5bd5c32515fad0ce2ee10c47ccd09a43fe16ad8003218 , build time : Tue, 05 Sep 2023 15:31:07 UTC
  
linux-esx-5.10.190-1.ph4.x86_64.rpm | size : 15M , sha256 : 4d4b3b56543260230d61543fe49bd67f6bd00636cd15856c78e748cabdb5ad42 , build time : Tue, 05 Sep 2023 17:12:13 UTC
  
linux-esx-devel-5.10.190-1.ph4.x86_64.rpm | size : 11M , sha256 : 0e607b2043f7b19a233dcaf58636518693fb668c785b781ae0cedcd3f3877a5e , build time : Tue, 05 Sep 2023 15:24:11 UTC
  
linux-esx-docs-5.10.190-1.ph4.x86_64.rpm | size : 7.8M , sha256 : b16fa278d28b35e754be110c6d147e949da135a3f19b7c6977ec72b633042bd3 , build time : Tue, 05 Sep 2023 15:24:11 UTC
  
linux-oprofile-5.10.190-1.ph4.x86_64.rpm | size : 68K , sha256 : f7473bd69dc3ec3a91e36871dfe71ab5f4efa95b21d0d249df5b9666b65f1790 , build time : Tue, 05 Sep 2023 15:31:07 UTC
  
linux-python3-perf-5.10.190-1.ph4.x86_64.rpm | size : 176K , sha256 : bc798ebcb3deb16720d3604e0a8b22c9385e714bf8aa12fa99b156cbda698c46 , build time : Tue, 05 Sep 2023 15:31:07 UTC
  
linux-rt-5.10.190-1.ph4.x86_64.rpm | size : 31M , sha256 : 3c2137b5b27a7c2b915c1b2d36b3f1d1ffd2b3074ab21342b3e59a177976c7d5 , build time : Tue, 05 Sep 2023 17:15:03 UTC
  
linux-rt-devel-5.10.190-1.ph4.x86_64.rpm | size : 12M , sha256 : 2b1058d5b42cfa60f5d55ef35e4c12f46287b675650761ad4d932c9abc576fd9 , build time : Tue, 05 Sep 2023 15:31:37 UTC
  
linux-rt-docs-5.10.190-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 4a5e407d6f4928f485c24b5db15eeeb54f4b5d43f768f7a0be2206034328f466 , build time : Tue, 05 Sep 2023 15:31:37 UTC
  
linux-secure-5.10.190-1.ph4.x86_64.rpm | size : 26M , sha256 : 061cc3c7580478e891052f4bcac75c19da03962502346fa866da55784cfe07a5 , build time : Tue, 05 Sep 2023 17:12:35 UTC
  
linux-secure-devel-5.10.190-1.ph4.x86_64.rpm | size : 12M , sha256 : b507ba83e29519093779a4ab9cf4572940abe60e6fd6be10754876d56ff7de45 , build time : Tue, 05 Sep 2023 15:24:09 UTC
  
linux-secure-docs-5.10.190-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 81dc23454db54fabcd97e35fb6ab0ee07bfec945a55a7ec40db9391f5c5fdf2b , build time : Tue, 05 Sep 2023 15:24:09 UTC
  
linux-tools-5.10.190-1.ph4.x86_64.rpm | size : 1.7M , sha256 : d2216f301e0c903f2895979ac53878ea17e6ad466dd98d7f43616cda55aa9ada , build time : Tue, 05 Sep 2023 15:31:07 UTC
