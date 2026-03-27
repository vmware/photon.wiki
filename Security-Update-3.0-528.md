



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-3.0-0528
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2023-02-08
  
Affected Release: 3.0

## Details
  
Updates of ['libtiff', 'linux-rt', 'linux-aws', 'linux', 'python3', 'u-boot', 'redis', 'linux-esx', 'linux-secure'] packages of Photon OS have been released.
## Affected Packages

### Important
  
python3 - ['[CVE-2020-10735](https://nvd.nist.gov/vuln/detail/CVE-2020-10735)']
  
u-boot - ['[CVE-2022-2347](https://nvd.nist.gov/vuln/detail/CVE-2022-2347)']

### Moderate
  
libtiff - ['[CVE-2022-48281](https://nvd.nist.gov/vuln/detail/CVE-2022-48281)']
  
linux-rt - ['[CVE-2022-29900](https://nvd.nist.gov/vuln/detail/CVE-2022-29900)']
  
linux-aws - ['[CVE-2022-29900](https://nvd.nist.gov/vuln/detail/CVE-2022-29900)']
  
linux - ['[CVE-2022-29900](https://nvd.nist.gov/vuln/detail/CVE-2022-29900)']
  
redis - ['[CVE-2023-22458](https://nvd.nist.gov/vuln/detail/CVE-2023-22458)', '[CVE-2022-35977](https://nvd.nist.gov/vuln/detail/CVE-2022-35977)']
  
linux-esx - ['[CVE-2022-29900](https://nvd.nist.gov/vuln/detail/CVE-2022-29900)']
  
linux-secure - ['[CVE-2022-29900](https://nvd.nist.gov/vuln/detail/CVE-2022-29900)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-rt', 'linux-aws', 'linux', 'linux-esx', 'linux-secure'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
libtiff-4.5.0-2.ph3.x86_64.rpm | size : 432K , sha256 : f98e6ff47a6fa11e750b196ab92e4c8ec23cf9c8445ad50de17157ed8bb7b4a7 , build time : Wed, 08 Feb 2023 02:20:17 UTC
  
libtiff-devel-4.5.0-2.ph3.x86_64.rpm | size : 168K , sha256 : f443c3203dadc8ef09cfd051249434ff5ba83d726d3deaa0028828b4557d7364 , build time : Wed, 08 Feb 2023 02:20:17 UTC
  
linux-rt-4.19.271-2.ph3.x86_64.rpm | size : 21M , sha256 : 7cc1bf87cfdef43d50a065018c55fa0d8e04b0e486471f6ec0ebee8003ca946a , build time : Wed, 08 Feb 2023 03:36:23 UTC
  
linux-rt-devel-4.19.271-2.ph3.x86_64.rpm | size : 13M , sha256 : 3d04acc0631e5962b6e6df5bcf4db13b6ea42ce6e1cb5c29e9eaa18358ecea6f , build time : Wed, 08 Feb 2023 02:58:23 UTC
  
linux-rt-docs-4.19.271-2.ph3.x86_64.rpm | size : 8.2M , sha256 : 366d406a565136ff559bd782d150ff98f6051b93822e9ffc4f161fbbf6f92f26 , build time : Wed, 08 Feb 2023 02:58:23 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.271-2.ph3.x86_64.rpm | size : 216K , sha256 : 9e18f7d519f405d4f2eafee8a4e08c9afe63680bd690acb6e45413facf087f67 , build time : Wed, 08 Feb 2023 02:58:23 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.271-2.ph3.x86_64.rpm | size : 220K , sha256 : 886374c5e3bf51eb1edbaad916df89655b2d4ff7b3e1a8411c6396a86c3c7b3d , build time : Wed, 08 Feb 2023 02:58:23 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.271-2.ph3.x86_64.rpm | size : 80K , sha256 : dd76c398f18554af35091bf9435224971efcabe0e6798c52d66bb16e851ace73 , build time : Wed, 08 Feb 2023 02:58:23 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.271-2.ph3.x86_64.rpm | size : 88K , sha256 : fc850c6be8f67a73979c6b2f1921b45787d0a6e20f6fddf7e897f7792012812e , build time : Wed, 08 Feb 2023 02:58:23 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.271-2.ph3.x86_64.rpm | size : 88K , sha256 : aa958e2a963f7643f261ea4e99fb59a692e70a7fe11016001ef8599384ef5380 , build time : Wed, 08 Feb 2023 02:58:23 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.271-2.ph3.x86_64.rpm | size : 344K , sha256 : b0cac0b85aa6ea5654c341b56fedc222e039a3ecb9bdb1f0348eabaf34e0b2c0 , build time : Wed, 08 Feb 2023 02:58:23 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.271-2.ph3.x86_64.rpm | size : 368K , sha256 : d7ddb49f8abdf94f40454c389f080e4db9e724c4fec7e62968973b5116b059e4 , build time : Wed, 08 Feb 2023 02:58:23 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.271-2.ph3.x86_64.rpm | size : 372K , sha256 : 28dea922285b7a5e51df57c886e5dbf70d44bc1656a12fef2a77f82ba23da67c , build time : Wed, 08 Feb 2023 02:58:23 UTC
  
linux-aws-4.19.271-2.ph3.x86_64.rpm | size : 17M , sha256 : fa5eb08a739a6d6008a634175b2df735e84c8f62a7d91e57b23f1a1a5b4d5a24 , build time : Wed, 08 Feb 2023 02:56:31 UTC
  
linux-aws-devel-4.19.271-2.ph3.x86_64.rpm | size : 17M , sha256 : ef662f967da4be06fca2eb2530cad80c735fa1c1d7bf3605e3d6bf6dad1d2b6e , build time : Wed, 08 Feb 2023 02:56:31 UTC
  
linux-aws-docs-4.19.271-2.ph3.x86_64.rpm | size : 8.2M , sha256 : 8b4a602e3ad3316a2751c1ebc19762eec827e2fa4a29a0c8ad3dc6d9b6f2fd0f , build time : Wed, 08 Feb 2023 02:56:31 UTC
  
linux-aws-drivers-gpu-4.19.271-2.ph3.x86_64.rpm | size : 1.6M , sha256 : 1ad280f12e5feeb06de85d53714f84f23856f5a1d7e7130c3cc73b0e1dcbdf23 , build time : Wed, 08 Feb 2023 02:56:31 UTC
  
linux-aws-hmacgen-4.19.271-2.ph3.x86_64.rpm | size : 28K , sha256 : 36061840b45ebbefb4dc69f8de46761cff08ff2da03487bc9dc0a3d8d569ebc0 , build time : Wed, 08 Feb 2023 02:56:31 UTC
  
linux-aws-oprofile-4.19.271-2.ph3.x86_64.rpm | size : 44K , sha256 : 0731d99bbe3cd1e588fbc63c72cc69731d00889dd98f3d774969ddce6912ccb6 , build time : Wed, 08 Feb 2023 02:56:31 UTC
  
linux-aws-sound-4.19.271-2.ph3.x86_64.rpm | size : 260K , sha256 : 621989275b092c9040762793f4e7e07e76fa77320eee7e307b89b5c2ee3f7b1f , build time : Wed, 08 Feb 2023 02:56:31 UTC
  
linux-4.19.271-2.ph3.x86_64.rpm | size : 23M , sha256 : 6174e1a3bfa5691afff4a5a0113c3951182db8b36e756846b87002ff35caad9e , build time : Wed, 08 Feb 2023 03:34:41 UTC
  
linux-aws-4.19.271-2.ph3.x86_64.rpm | size : 17M , sha256 : fa5eb08a739a6d6008a634175b2df735e84c8f62a7d91e57b23f1a1a5b4d5a24 , build time : Wed, 08 Feb 2023 02:56:31 UTC
  
linux-aws-devel-4.19.271-2.ph3.x86_64.rpm | size : 17M , sha256 : ef662f967da4be06fca2eb2530cad80c735fa1c1d7bf3605e3d6bf6dad1d2b6e , build time : Wed, 08 Feb 2023 02:56:31 UTC
  
linux-aws-docs-4.19.271-2.ph3.x86_64.rpm | size : 8.2M , sha256 : 8b4a602e3ad3316a2751c1ebc19762eec827e2fa4a29a0c8ad3dc6d9b6f2fd0f , build time : Wed, 08 Feb 2023 02:56:31 UTC
  
linux-aws-drivers-gpu-4.19.271-2.ph3.x86_64.rpm | size : 1.6M , sha256 : 1ad280f12e5feeb06de85d53714f84f23856f5a1d7e7130c3cc73b0e1dcbdf23 , build time : Wed, 08 Feb 2023 02:56:31 UTC
  
linux-aws-hmacgen-4.19.271-2.ph3.x86_64.rpm | size : 28K , sha256 : 36061840b45ebbefb4dc69f8de46761cff08ff2da03487bc9dc0a3d8d569ebc0 , build time : Wed, 08 Feb 2023 02:56:31 UTC
  
linux-aws-oprofile-4.19.271-2.ph3.x86_64.rpm | size : 44K , sha256 : 0731d99bbe3cd1e588fbc63c72cc69731d00889dd98f3d774969ddce6912ccb6 , build time : Wed, 08 Feb 2023 02:56:31 UTC
  
linux-aws-sound-4.19.271-2.ph3.x86_64.rpm | size : 260K , sha256 : 621989275b092c9040762793f4e7e07e76fa77320eee7e307b89b5c2ee3f7b1f , build time : Wed, 08 Feb 2023 02:56:31 UTC
  
linux-devel-4.19.271-2.ph3.x86_64.rpm | size : 13M , sha256 : 885e54cfdd84da99946c78f99c3c3f094d948456100e4f18f21642b02c714e5e , build time : Wed, 08 Feb 2023 02:59:17 UTC
  
linux-docs-4.19.271-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 3cf07b5eada525deb928b99752782fc405030f15be7263dc59bce09a21bcebb5 , build time : Wed, 08 Feb 2023 02:59:17 UTC
  
linux-drivers-gpu-4.19.271-2.ph3.x86_64.rpm | size : 1.6M , sha256 : 00e623d562cf50228cba41b2c01564131932e6839a5a112cdc63526758f58855 , build time : Wed, 08 Feb 2023 02:59:17 UTC
  
linux-drivers-intel-sgx-4.19.271-2.ph3.x86_64.rpm | size : 60K , sha256 : bf28cf0d5866e826dea023cd2740c47025401094153796d4d9bedea10a7abcef , build time : Wed, 08 Feb 2023 02:59:17 UTC
  
linux-drivers-sound-4.19.271-2.ph3.x86_64.rpm | size : 568K , sha256 : d83a3cbdeea519ee89b306e8e75b9cb107728adfe51622fa12a905ac25296320 , build time : Wed, 08 Feb 2023 02:59:17 UTC
  
linux-esx-4.19.271-2.ph3.x86_64.rpm | size : 11M , sha256 : 1469eadb82304f33d0851917f132d898d056535bebbeb70ad1f5470c745dff4e , build time : Wed, 08 Feb 2023 03:37:21 UTC
  
linux-esx-devel-4.19.271-2.ph3.x86_64.rpm | size : 13M , sha256 : 99ce3e34c7577e80f5180a0006f004171920a25652227ae92cfe54a10023725b , build time : Wed, 08 Feb 2023 02:53:52 UTC
  
linux-esx-docs-4.19.271-2.ph3.x86_64.rpm | size : 8.3M , sha256 : cc8c063fcfd4e0e5c59bb2b9790fcc15bcb296ac6f4a21370bfd19c2970cf94f , build time : Wed, 08 Feb 2023 02:53:52 UTC
  
linux-esx-hmacgen-4.19.271-2.ph3.x86_64.rpm | size : 48K , sha256 : a0a6d1704556162d98b6cfba5dfec4ab270745beb97c832e1b9f9085ab203af0 , build time : Wed, 08 Feb 2023 02:53:52 UTC
  
linux-hmacgen-4.19.271-2.ph3.x86_64.rpm | size : 48K , sha256 : 3776f2121627daaabdc6abf33e683578cf9294a8971da0adf24b8e83205a8070 , build time : Wed, 08 Feb 2023 02:59:17 UTC
  
linux-oprofile-4.19.271-2.ph3.x86_64.rpm | size : 64K , sha256 : a50669f5bac815fbbfe9ac994d12b85c5cdf831b142e86aa7de16461f23d89a6 , build time : Wed, 08 Feb 2023 02:59:17 UTC
  
linux-python3-perf-4.19.271-2.ph3.x86_64.rpm | size : 172K , sha256 : 57b9bef347a11d6963a30d5dc2166b741383fdc6199c9414aa860371514f0daa , build time : Wed, 08 Feb 2023 02:59:17 UTC
  
linux-rt-4.19.271-2.ph3.x86_64.rpm | size : 21M , sha256 : 7cc1bf87cfdef43d50a065018c55fa0d8e04b0e486471f6ec0ebee8003ca946a , build time : Wed, 08 Feb 2023 03:36:23 UTC
  
linux-rt-devel-4.19.271-2.ph3.x86_64.rpm | size : 13M , sha256 : 3d04acc0631e5962b6e6df5bcf4db13b6ea42ce6e1cb5c29e9eaa18358ecea6f , build time : Wed, 08 Feb 2023 02:58:23 UTC
  
linux-rt-docs-4.19.271-2.ph3.x86_64.rpm | size : 8.2M , sha256 : 366d406a565136ff559bd782d150ff98f6051b93822e9ffc4f161fbbf6f92f26 , build time : Wed, 08 Feb 2023 02:58:23 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.271-2.ph3.x86_64.rpm | size : 216K , sha256 : 9e18f7d519f405d4f2eafee8a4e08c9afe63680bd690acb6e45413facf087f67 , build time : Wed, 08 Feb 2023 02:58:23 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.271-2.ph3.x86_64.rpm | size : 220K , sha256 : 886374c5e3bf51eb1edbaad916df89655b2d4ff7b3e1a8411c6396a86c3c7b3d , build time : Wed, 08 Feb 2023 02:58:23 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.271-2.ph3.x86_64.rpm | size : 80K , sha256 : dd76c398f18554af35091bf9435224971efcabe0e6798c52d66bb16e851ace73 , build time : Wed, 08 Feb 2023 02:58:23 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.271-2.ph3.x86_64.rpm | size : 88K , sha256 : fc850c6be8f67a73979c6b2f1921b45787d0a6e20f6fddf7e897f7792012812e , build time : Wed, 08 Feb 2023 02:58:23 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.271-2.ph3.x86_64.rpm | size : 88K , sha256 : aa958e2a963f7643f261ea4e99fb59a692e70a7fe11016001ef8599384ef5380 , build time : Wed, 08 Feb 2023 02:58:23 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.271-2.ph3.x86_64.rpm | size : 344K , sha256 : b0cac0b85aa6ea5654c341b56fedc222e039a3ecb9bdb1f0348eabaf34e0b2c0 , build time : Wed, 08 Feb 2023 02:58:23 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.271-2.ph3.x86_64.rpm | size : 368K , sha256 : d7ddb49f8abdf94f40454c389f080e4db9e724c4fec7e62968973b5116b059e4 , build time : Wed, 08 Feb 2023 02:58:23 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.271-2.ph3.x86_64.rpm | size : 372K , sha256 : 28dea922285b7a5e51df57c886e5dbf70d44bc1656a12fef2a77f82ba23da67c , build time : Wed, 08 Feb 2023 02:58:23 UTC
  
linux-secure-4.19.271-2.ph3.x86_64.rpm | size : 24M , sha256 : 2dcd5859cbb610d2c8d1dc104a9996f32cfc8caa9931d78ec3a788a3a01e640b , build time : Wed, 08 Feb 2023 03:33:37 UTC
  
linux-secure-devel-4.19.271-2.ph3.x86_64.rpm | size : 13M , sha256 : d5b3a00a7023eebd5288cc161d929e116adaeb6b57326529e9f1a2d478c85045 , build time : Wed, 08 Feb 2023 02:55:58 UTC
  
linux-secure-docs-4.19.271-2.ph3.x86_64.rpm | size : 8.2M , sha256 : b867e812d63bc67dd8e293072dee3151d6406d8b7e4ad1ccb79e092244f037e4 , build time : Wed, 08 Feb 2023 02:55:58 UTC
  
linux-secure-hmacgen-4.19.271-2.ph3.x86_64.rpm | size : 36K , sha256 : ef8cdde7e3f9e1ddef36075082a382281d1e2f93b3c220e136ac7c4a7df39d33 , build time : Wed, 08 Feb 2023 02:55:58 UTC
  
linux-secure-lkcm-4.19.271-2.ph3.x86_64.rpm | size : 36K , sha256 : feff313c4e5ea8b3f6301665aa4e0b83b1f3421be6c9de6ddd9738635bc8abf8 , build time : Wed, 08 Feb 2023 02:55:58 UTC
  
linux-tools-4.19.271-2.ph3.x86_64.rpm | size : 9.8M , sha256 : 3065490a1295057321ebe0e4bacae4815742ec7d94ab3b4b82177a0a2fa21909 , build time : Wed, 08 Feb 2023 02:59:17 UTC
  
python3-3.7.5-24.ph3.x86_64.rpm | size : 1.2M , sha256 : fd23762f20225e2127d8c2e1cc6fa6a8df939d0fcf84fe2580474713ea7fdef3 , build time : Wed, 08 Feb 2023 02:22:49 UTC
  
python3-curses-3.7.5-24.ph3.x86_64.rpm | size : 60K , sha256 : 8320d307d3bd2bd98bc8e646c1b007bd92390113edded3aa56d137cdda0e63bf , build time : Wed, 08 Feb 2023 02:22:49 UTC
  
python3-devel-3.7.5-24.ph3.x86_64.rpm | size : 192K , sha256 : 5e0ccbc06612534ac40133ac324d17be84e6a65777574383d2eb7c6a26c68490 , build time : Wed, 08 Feb 2023 02:22:49 UTC
  
python3-libs-3.7.5-24.ph3.x86_64.rpm | size : 8.1M , sha256 : e020dc56a0c977176fac6f0ff356a82880913768990004f820910014be9fefa4 , build time : Wed, 08 Feb 2023 02:22:49 UTC
  
python3-setuptools-3.7.5-24.ph3.noarch.rpm | size : 548K , sha256 : e82e7af1d8b78fee9a92c49c37cf1a2c0bef41f1a26479d5bde91825d1386301 , build time : Wed, 08 Feb 2023 02:22:49 UTC
  
python3-test-3.7.5-24.ph3.x86_64.rpm | size : 3.7M , sha256 : 2f0f88964eba60ca9b42743a0d2f9d0cdb6cbf8b961f92a00eab99a74a123158 , build time : Wed, 08 Feb 2023 02:22:49 UTC
  
python3-tools-3.7.5-24.ph3.x86_64.rpm | size : 16K , sha256 : dc8ed8f9ea7595de8aadfaa10f517f0e7a18ba431ad480edbc16313c55ce506f , build time : Wed, 08 Feb 2023 02:22:49 UTC
  
python3-xml-3.7.5-24.ph3.x86_64.rpm | size : 100K , sha256 : 249ca0a35943e88576dbfcb6a78c3ea8d4376f5b6b85731089388f0b71d97526 , build time : Wed, 08 Feb 2023 02:22:49 UTC
  
u-boot-2019.10-4.ph3.aarch64.rpm | size : 248K , sha256 : a094d1cea05ea2329d29d0d54e17773243841df06ccb3866495a5bef1f01a117 , build time : Wed, 08 Feb 2023 02:24:04 UTC
  
u-boot-utils-2019.10-4.ph3.aarch64.rpm | size : 24K , sha256 : 2e77b21d990062fe36011f35abf3a4f5abd0129a3f1cdc76f47203a4c4698a9a , build time : Wed, 08 Feb 2023 02:24:04 UTC
  
redis-6.2.7-3.ph3.x86_64.rpm | size : 1.8M , sha256 : d9288c7692e67961930770dfe5f31f447a9ac7f135963bc86656a3cae8a58633 , build time : Wed, 08 Feb 2023 02:24:34 UTC
  
linux-esx-4.19.271-2.ph3.x86_64.rpm | size : 11M , sha256 : 1469eadb82304f33d0851917f132d898d056535bebbeb70ad1f5470c745dff4e , build time : Wed, 08 Feb 2023 03:37:21 UTC
  
linux-esx-devel-4.19.271-2.ph3.x86_64.rpm | size : 13M , sha256 : 99ce3e34c7577e80f5180a0006f004171920a25652227ae92cfe54a10023725b , build time : Wed, 08 Feb 2023 02:53:52 UTC
  
linux-esx-docs-4.19.271-2.ph3.x86_64.rpm | size : 8.3M , sha256 : cc8c063fcfd4e0e5c59bb2b9790fcc15bcb296ac6f4a21370bfd19c2970cf94f , build time : Wed, 08 Feb 2023 02:53:52 UTC
  
linux-esx-hmacgen-4.19.271-2.ph3.x86_64.rpm | size : 48K , sha256 : a0a6d1704556162d98b6cfba5dfec4ab270745beb97c832e1b9f9085ab203af0 , build time : Wed, 08 Feb 2023 02:53:52 UTC
  
linux-secure-4.19.271-2.ph3.x86_64.rpm | size : 24M , sha256 : 2dcd5859cbb610d2c8d1dc104a9996f32cfc8caa9931d78ec3a788a3a01e640b , build time : Wed, 08 Feb 2023 03:33:37 UTC
  
linux-secure-devel-4.19.271-2.ph3.x86_64.rpm | size : 13M , sha256 : d5b3a00a7023eebd5288cc161d929e116adaeb6b57326529e9f1a2d478c85045 , build time : Wed, 08 Feb 2023 02:55:58 UTC
  
linux-secure-docs-4.19.271-2.ph3.x86_64.rpm | size : 8.2M , sha256 : b867e812d63bc67dd8e293072dee3151d6406d8b7e4ad1ccb79e092244f037e4 , build time : Wed, 08 Feb 2023 02:55:58 UTC
  
linux-secure-hmacgen-4.19.271-2.ph3.x86_64.rpm | size : 36K , sha256 : ef8cdde7e3f9e1ddef36075082a382281d1e2f93b3c220e136ac7c4a7df39d33 , build time : Wed, 08 Feb 2023 02:55:58 UTC
  
linux-secure-lkcm-4.19.271-2.ph3.x86_64.rpm | size : 36K , sha256 : feff313c4e5ea8b3f6301665aa4e0b83b1f3421be6c9de6ddd9738635bc8abf8 , build time : Wed, 08 Feb 2023 02:55:58 UTC
