



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-5.0-91-0087
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2023-09-06
  
Affected Release: 5.0-91

## Details
  
Updates of ['linux', 'linux-rt', 'linux-esx', 'binutils', 'linux-secure'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2023-4004](https://nvd.nist.gov/vuln/detail/CVE-2023-4004)', '[CVE-2023-4206](https://nvd.nist.gov/vuln/detail/CVE-2023-4206)', '[CVE-2023-34319](https://nvd.nist.gov/vuln/detail/CVE-2023-34319)', '[CVE-2023-40283](https://nvd.nist.gov/vuln/detail/CVE-2023-40283)', '[CVE-2023-4128](https://nvd.nist.gov/vuln/detail/CVE-2023-4128)', '[CVE-2023-4147](https://nvd.nist.gov/vuln/detail/CVE-2023-4147)', '[CVE-2023-4015](https://nvd.nist.gov/vuln/detail/CVE-2023-4015)', '[CVE-2023-4208](https://nvd.nist.gov/vuln/detail/CVE-2023-4208)', '[CVE-2023-4207](https://nvd.nist.gov/vuln/detail/CVE-2023-4207)']
  
linux-rt - ['[CVE-2023-4004](https://nvd.nist.gov/vuln/detail/CVE-2023-4004)', '[CVE-2023-4128](https://nvd.nist.gov/vuln/detail/CVE-2023-4128)', '[CVE-2023-40283](https://nvd.nist.gov/vuln/detail/CVE-2023-40283)', '[CVE-2023-4147](https://nvd.nist.gov/vuln/detail/CVE-2023-4147)']
  
binutils - ['[CVE-2022-44840](https://nvd.nist.gov/vuln/detail/CVE-2022-44840)', '[CVE-2023-25584](https://nvd.nist.gov/vuln/detail/CVE-2023-25584)', '[CVE-2022-47673](https://nvd.nist.gov/vuln/detail/CVE-2022-47673)', '[CVE-2022-47695](https://nvd.nist.gov/vuln/detail/CVE-2022-47695)', '[CVE-2022-47696](https://nvd.nist.gov/vuln/detail/CVE-2022-47696)', '[CVE-2022-45703](https://nvd.nist.gov/vuln/detail/CVE-2022-45703)']
  
linux-secure - ['[CVE-2023-4004](https://nvd.nist.gov/vuln/detail/CVE-2023-4004)', '[CVE-2023-4128](https://nvd.nist.gov/vuln/detail/CVE-2023-4128)', '[CVE-2023-40283](https://nvd.nist.gov/vuln/detail/CVE-2023-40283)', '[CVE-2023-4147](https://nvd.nist.gov/vuln/detail/CVE-2023-4147)']

### Moderate
  
linux - ['[CVE-2023-4194](https://nvd.nist.gov/vuln/detail/CVE-2023-4194)', '[CVE-2023-1206](https://nvd.nist.gov/vuln/detail/CVE-2023-1206)']
  
linux-rt - ['[CVE-2023-4194](https://nvd.nist.gov/vuln/detail/CVE-2023-4194)', '[CVE-2023-1206](https://nvd.nist.gov/vuln/detail/CVE-2023-1206)']
  
linux-esx - ['[CVE-2023-4194](https://nvd.nist.gov/vuln/detail/CVE-2023-4194)', '[CVE-2023-1206](https://nvd.nist.gov/vuln/detail/CVE-2023-1206)']
  
binutils - ['[CVE-2023-25588](https://nvd.nist.gov/vuln/detail/CVE-2023-25588)', '[CVE-2023-25585](https://nvd.nist.gov/vuln/detail/CVE-2023-25585)']
  
linux-secure - ['[CVE-2023-4194](https://nvd.nist.gov/vuln/detail/CVE-2023-4194)', '[CVE-2023-1206](https://nvd.nist.gov/vuln/detail/CVE-2023-1206)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-rt', 'linux-esx', 'linux-secure'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-6.1.45-1.ph5.x86_64.rpm | size : 35M , sha256 : 22180705b9813f3ff02f45c80f0d45589fada875086eab6979e87d8cbcf6cb3a , build time : Tue, 05 Sep 2023 17:10:01 UTC
  
linux-api-headers-6.1.45-1.ph5.noarch.rpm | size : 1.4M , sha256 : b17495e9ba706519d2fd406c148c561e3a2a0253df53f77e4c62b5389318eca8 , build time : Tue, 05 Sep 2023 15:23:13 UTC
  
linux-devel-6.1.45-1.ph5.x86_64.rpm | size : 12M , sha256 : ab416e783de43a9182e507fa7a33a286498a4cab9ed7c410345b7820e1352630 , build time : Tue, 05 Sep 2023 15:37:57 UTC
  
linux-docs-6.1.45-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 62320d46d5b3815136e8418e2908e724a6139476398e5eba304c0452bd9c247b , build time : Tue, 05 Sep 2023 15:37:57 UTC
  
linux-drivers-gpu-6.1.45-1.ph5.x86_64.rpm | size : 4.8M , sha256 : 1b2a02abbb4b709ed18385535e772a84980ffabd2da5ed7ad43fe224f57b883e , build time : Tue, 05 Sep 2023 15:37:57 UTC
  
linux-drivers-sound-6.1.45-1.ph5.x86_64.rpm | size : 720K , sha256 : ffe9811827749d7aa91cf128fb95693881ca117d62d796c6a947987a32325373 , build time : Tue, 05 Sep 2023 15:37:57 UTC
  
linux-esx-6.1.45-1.ph5.x86_64.rpm | size : 17M , sha256 : 1a77eb798e3cb3af27661564f62f8989df0b72a9a3c436554691426acaf68acf , build time : Tue, 05 Sep 2023 17:08:56 UTC
  
linux-esx-devel-6.1.45-1.ph5.x86_64.rpm | size : 12M , sha256 : 0ffd12580a53183d62ea118bed89aced8568667c459ad6208bca88a73597930b , build time : Tue, 05 Sep 2023 15:28:14 UTC
  
linux-esx-docs-6.1.45-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 1731165bb152fd876f930ce64d2b54b10ed0c0f2899187905436a4a22559ad89 , build time : Tue, 05 Sep 2023 15:28:14 UTC
  
linux-python3-perf-6.1.45-1.ph5.x86_64.rpm | size : 196K , sha256 : 10d374fac166e9de9262a09a976780818ba3805e8aeb4dfe0ced29a2f48676f6 , build time : Tue, 05 Sep 2023 15:37:57 UTC
  
linux-rt-6.1.45-1.ph5.x86_64.rpm | size : 34M , sha256 : 1c261e739bdc07ce5218ae58e6452e56bb58934254bc38caa6d60b9771692b8f , build time : Tue, 05 Sep 2023 17:09:09 UTC
  
linux-rt-devel-6.1.45-1.ph5.x86_64.rpm | size : 12M , sha256 : 2b3be97b3343d9902cc046fb02bc5098960cffcd917eb761613f1232a11609d9 , build time : Tue, 05 Sep 2023 15:38:01 UTC
  
linux-rt-docs-6.1.45-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 88532a0289a48b6b72ea1ec5ef32ffb94542f5a72b172b77fd36812c463a3a5f , build time : Tue, 05 Sep 2023 15:38:01 UTC
  
linux-secure-6.1.45-1.ph5.x86_64.rpm | size : 30M , sha256 : 6780fcbf6fe5970c65247593c661a50298db5ceb20799a79ff8706af5b0f19bb , build time : Tue, 05 Sep 2023 17:09:25 UTC
  
linux-secure-devel-6.1.45-1.ph5.x86_64.rpm | size : 12M , sha256 : 7b1e2aa500ba4cb87f89a209a9e9761cc42d80d2327de8785ae321cf61b8b25d , build time : Tue, 05 Sep 2023 15:28:13 UTC
  
linux-secure-docs-6.1.45-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 850aa83bd0c2b513236f2b2c103d07076e50c0df56f62a88474b888c8eb3e8fa , build time : Tue, 05 Sep 2023 15:28:13 UTC
  
linux-tools-6.1.45-1.ph5.x86_64.rpm | size : 2.2M , sha256 : 18b038eccbeb79ddb07cdbd254a0002c6d7e24382c7297f1899e16cd297096c4 , build time : Tue, 05 Sep 2023 15:37:57 UTC
  
linux-rt-6.1.45-1.ph5.x86_64.rpm | size : 34M , sha256 : 1c261e739bdc07ce5218ae58e6452e56bb58934254bc38caa6d60b9771692b8f , build time : Tue, 05 Sep 2023 17:09:09 UTC
  
linux-rt-devel-6.1.45-1.ph5.x86_64.rpm | size : 12M , sha256 : 2b3be97b3343d9902cc046fb02bc5098960cffcd917eb761613f1232a11609d9 , build time : Tue, 05 Sep 2023 15:38:01 UTC
  
linux-rt-docs-6.1.45-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 88532a0289a48b6b72ea1ec5ef32ffb94542f5a72b172b77fd36812c463a3a5f , build time : Tue, 05 Sep 2023 15:38:01 UTC
  
linux-esx-6.1.45-1.ph5.x86_64.rpm | size : 17M , sha256 : 1a77eb798e3cb3af27661564f62f8989df0b72a9a3c436554691426acaf68acf , build time : Tue, 05 Sep 2023 17:08:56 UTC
  
linux-esx-devel-6.1.45-1.ph5.x86_64.rpm | size : 12M , sha256 : 0ffd12580a53183d62ea118bed89aced8568667c459ad6208bca88a73597930b , build time : Tue, 05 Sep 2023 15:28:14 UTC
  
linux-esx-docs-6.1.45-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 1731165bb152fd876f930ce64d2b54b10ed0c0f2899187905436a4a22559ad89 , build time : Tue, 05 Sep 2023 15:28:14 UTC
  
binutils-2.39-6.ph5.x86_64.rpm | size : 4.6M , sha256 : dfb4dcca12a7a87450f00139114e528a3d94c100a80de5a76ac081fa0bd89794 , build time : Tue, 05 Sep 2023 15:24:27 UTC
  
binutils-devel-2.39-6.ph5.x86_64.rpm | size : 1.2M , sha256 : 3a00dcee14804fc16dd2f627add58672a5260e179515ca5ad559d8b4906b8df8 , build time : Tue, 05 Sep 2023 15:24:27 UTC
  
binutils-libs-2.39-6.ph5.x86_64.rpm | size : 952K , sha256 : 469c9a237c21f15fcabdddadbc5749dbfa49e1d48078e3714012cdcb11529ee7 , build time : Tue, 05 Sep 2023 15:24:27 UTC
  
linux-secure-6.1.45-1.ph5.x86_64.rpm | size : 30M , sha256 : 6780fcbf6fe5970c65247593c661a50298db5ceb20799a79ff8706af5b0f19bb , build time : Tue, 05 Sep 2023 17:09:25 UTC
  
linux-secure-devel-6.1.45-1.ph5.x86_64.rpm | size : 12M , sha256 : 7b1e2aa500ba4cb87f89a209a9e9761cc42d80d2327de8785ae321cf61b8b25d , build time : Tue, 05 Sep 2023 15:28:13 UTC
  
linux-secure-docs-6.1.45-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 850aa83bd0c2b513236f2b2c103d07076e50c0df56f62a88474b888c8eb3e8fa , build time : Tue, 05 Sep 2023 15:28:13 UTC
