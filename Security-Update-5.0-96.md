



# Moderate Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-5.0-0096
  
Type            : Security
  
Severity        : ['Moderate', 'Low']
  
Issue date      : 2023-09-20
  
Affected Release: 5.0

## Details
  
Updates of ['binutils', 'libmicrohttpd', 'yajl', 'openssl', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Moderate
  
binutils - ['[CVE-2022-48063](https://nvd.nist.gov/vuln/detail/CVE-2022-48063)', '[CVE-2022-48064](https://nvd.nist.gov/vuln/detail/CVE-2022-48064)', '[CVE-2022-48065](https://nvd.nist.gov/vuln/detail/CVE-2022-48065)']
  
libmicrohttpd - ['[CVE-2023-27371](https://nvd.nist.gov/vuln/detail/CVE-2023-27371)']
  
yajl - ['[CVE-2023-33460](https://nvd.nist.gov/vuln/detail/CVE-2023-33460)']
  
linux - ['[CVE-2023-42752](https://nvd.nist.gov/vuln/detail/CVE-2023-42752)']

### Low
  
openssl - ['[CVE-2023-4807](https://nvd.nist.gov/vuln/detail/CVE-2023-4807)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
binutils-2.39-7.ph5.x86_64.rpm | size : 4.6M , sha256 : e074b46a5a96f3c72f598d34b902d18b72219fbf8043c8b9cb613e54bbb6a43c , build time : Wed, 20 Sep 2023 02:41:19 UTC
  
binutils-devel-2.39-7.ph5.x86_64.rpm | size : 1.2M , sha256 : 31d2e1ad5bbf08ce48691e40a0c512b1d54d158741ede4a4be1aada695bf10f0 , build time : Wed, 20 Sep 2023 02:41:19 UTC
  
binutils-libs-2.39-7.ph5.x86_64.rpm | size : 956K , sha256 : a9633db5ba44d15138c2cd88a35a42e383be33a0e577398c1ab89fc30b83449e , build time : Wed, 20 Sep 2023 02:41:19 UTC
  
libmicrohttpd-0.9.76-1.ph5.x86_64.rpm | size : 84K , sha256 : 66dba92d78a3a7747e0f5a0f3df473f2f222408416f1d2223d255ef5a2449627 , build time : Wed, 20 Sep 2023 02:48:34 UTC
  
libmicrohttpd-devel-0.9.76-1.ph5.x86_64.rpm | size : 176K , sha256 : 4cde30720882efa57483440e37c052e762e0938728fce074e022d5107334f753 , build time : Wed, 20 Sep 2023 02:48:34 UTC
  
yajl-2.1.0-2.ph5.x86_64.rpm | size : 40K , sha256 : 497025fb3313eba8411fcc390c1d55c37cbc68dfca2ba6b153ca9e8e9928d817 , build time : Wed, 20 Sep 2023 02:50:48 UTC
  
yajl-devel-2.1.0-2.ph5.x86_64.rpm | size : 32K , sha256 : 5cf81cc83de37349393ef3b8bfcee000c6e25a91e2cc7a9eb7631c4b25fbc220 , build time : Wed, 20 Sep 2023 02:50:48 UTC
  
openssl-3.0.9-6.ph5.x86_64.rpm | size : 344K , sha256 : 9bcac41a60f3488ea493fd6b838144a9d2a5665a06e1129ae77d7a6b74c8cc4a , build time : Wed, 20 Sep 2023 02:44:47 UTC
  
openssl-c_rehash-3.0.9-6.ph5.x86_64.rpm | size : 16K , sha256 : 80b2444c764b934b2ab26b2dd34760ea93f1cf630a91688d6107a1e745f4643e , build time : Wed, 20 Sep 2023 02:44:47 UTC
  
openssl-devel-3.0.9-6.ph5.x86_64.rpm | size : 4.8M , sha256 : 83531a9b97c781e309ba37e6024339be9bad30b4bfd9e87726cc69c8339b3565 , build time : Wed, 20 Sep 2023 02:44:47 UTC
  
openssl-docs-3.0.9-6.ph5.x86_64.rpm | size : 2.0M , sha256 : c685c2b5686776d74bdca2c6ceb1134e57f44f58dd6a2fb0e77f8bbc1e2eca91 , build time : Wed, 20 Sep 2023 02:44:47 UTC
  
openssl-libs-3.0.9-6.ph5.x86_64.rpm | size : 1.9M , sha256 : 173bd01bf23e420106dfb26d75923d1213a17b0fdce82d64d8e13be1e2e01e14 , build time : Wed, 20 Sep 2023 02:44:47 UTC
  
openssl-perl-3.0.9-6.ph5.x86_64.rpm | size : 20K , sha256 : a7d28bd1ca8b994e946efe67afcd1379f9b66adbf99278820c60e20e9beee9c1 , build time : Wed, 20 Sep 2023 02:44:47 UTC
  
linux-6.1.45-8.ph5.x86_64.rpm | size : 35M , sha256 : 4be25d9ef1a07dc9925e861087c0f11ffd473b6ebbb3e6b36b080191c6b01890 , build time : Wed, 20 Sep 2023 04:35:22 UTC
  
linux-devel-6.1.45-8.ph5.x86_64.rpm | size : 12M , sha256 : 263026c7adaa587ecf3c73ad3e0a8533a3a7694facb1d8294960b84f8ba2255f , build time : Wed, 20 Sep 2023 03:02:14 UTC
  
linux-docs-6.1.45-8.ph5.x86_64.rpm | size : 9.3M , sha256 : 83de3dacefe620a6076861af14428ca690feee86f259b92f3db69fd403540f95 , build time : Wed, 20 Sep 2023 03:02:14 UTC
  
linux-drivers-gpu-6.1.45-8.ph5.x86_64.rpm | size : 4.8M , sha256 : 06978e689478afbf40a659281c632816bc63113588035c6c3246a7a1488edfdd , build time : Wed, 20 Sep 2023 03:02:14 UTC
  
linux-drivers-sound-6.1.45-8.ph5.x86_64.rpm | size : 720K , sha256 : bade0f225aecf938e4d1a73f09fabcd569bdb2a0dfbd011fe5bd20264f2d7af3 , build time : Wed, 20 Sep 2023 03:02:14 UTC
  
linux-esx-6.1.45-8.ph5.x86_64.rpm | size : 17M , sha256 : 1bd59d93a17ea60ab0d57291114e0c3c6bfa1bf01e396df372460f15beb294e1 , build time : Wed, 20 Sep 2023 04:34:26 UTC
  
linux-esx-devel-6.1.45-8.ph5.x86_64.rpm | size : 12M , sha256 : b74b1911f70a39d751bd0800c5a149befddf7408a574274c3345588d36f62773 , build time : Wed, 20 Sep 2023 02:50:57 UTC
  
linux-esx-docs-6.1.45-8.ph5.x86_64.rpm | size : 9.3M , sha256 : 9782c10c3c522424f895e1b7faca55d2dd29a0be054f812fa2a14af37d3fa2ae , build time : Wed, 20 Sep 2023 02:50:57 UTC
  
linux-python3-perf-6.1.45-8.ph5.x86_64.rpm | size : 196K , sha256 : 53053d2017458bcfde4c6b4ab007e918f624365ace8501da6f4be54c2d80bb75 , build time : Wed, 20 Sep 2023 03:02:14 UTC
  
linux-rt-6.1.45-8.ph5.x86_64.rpm | size : 34M , sha256 : 6d8640fb0a10691f749fc3ff544aa79e1ecd5283e5076ff0eb67c7d1eb1de72c , build time : Wed, 20 Sep 2023 04:34:36 UTC
  
linux-rt-devel-6.1.45-8.ph5.x86_64.rpm | size : 12M , sha256 : cb092b635b05e538649b3d098a48ed1f57c721139786e5f0825511bb3d85b695 , build time : Wed, 20 Sep 2023 03:02:12 UTC
  
linux-rt-docs-6.1.45-8.ph5.x86_64.rpm | size : 9.2M , sha256 : 3d12e66edeb26f5d1c8ee3bbfb42debd7792800090309e92536554ae79a8647a , build time : Wed, 20 Sep 2023 03:02:12 UTC
  
linux-secure-6.1.45-9.ph5.x86_64.rpm | size : 30M , sha256 : 080aceee2d1d3553ea1be7a1bf8618d489e13b1dc6066328c6d3dd002ed9afa4 , build time : Wed, 20 Sep 2023 04:35:46 UTC
  
linux-secure-devel-6.1.45-9.ph5.x86_64.rpm | size : 12M , sha256 : 86e53c742b59ea08a96c79ffffe24be0113c6f2043c87aa8187264a9ce98cbc5 , build time : Wed, 20 Sep 2023 02:50:56 UTC
  
linux-secure-docs-6.1.45-9.ph5.x86_64.rpm | size : 9.3M , sha256 : 3db3d503a72acaa0d085598028c14462e15417cd4406db1d732b5f5e2aed1c93 , build time : Wed, 20 Sep 2023 02:50:56 UTC
  
linux-tools-6.1.45-8.ph5.x86_64.rpm | size : 2.2M , sha256 : a96373cd645b252b4a8c756daa0513f543c03ea9649833e322b60775e5636de2 , build time : Wed, 20 Sep 2023 03:02:14 UTC
