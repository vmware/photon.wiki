



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2026-5.0-0874
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate', 'Low']
  
Issue date      : 2026-06-11
  
Affected Release: 5.0

## Details
  
Updates of ['openssl', 'linux-esx', 'libxslt', 'linux', 'gmp', 'zlib', 'libxml2'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
openssl - ['[CVE-2026-34182](https://nvd.nist.gov/vuln/detail/CVE-2026-34182)']

### Important
  
openssl - ['[CVE-2026-42764](https://nvd.nist.gov/vuln/detail/CVE-2026-42764)', '[CVE-2026-34183](https://nvd.nist.gov/vuln/detail/CVE-2026-34183)', '[CVE-2026-45445](https://nvd.nist.gov/vuln/detail/CVE-2026-45445)', '[CVE-2026-45447](https://nvd.nist.gov/vuln/detail/CVE-2026-45447)', '[CVE-2026-9076](https://nvd.nist.gov/vuln/detail/CVE-2026-9076)', '[CVE-2026-42765](https://nvd.nist.gov/vuln/detail/CVE-2026-42765)', '[CVE-2025-9230](https://nvd.nist.gov/vuln/detail/CVE-2025-9230)', '[CVE-2025-0306](https://nvd.nist.gov/vuln/detail/CVE-2025-0306)', '[CVE-2026-34181](https://nvd.nist.gov/vuln/detail/CVE-2026-34181)', '[CVE-2026-34180](https://nvd.nist.gov/vuln/detail/CVE-2026-34180)', '[CVE-2024-6119](https://nvd.nist.gov/vuln/detail/CVE-2024-6119)', '[CVE-2026-7383](https://nvd.nist.gov/vuln/detail/CVE-2026-7383)']
  
linux-esx - ['[CVE-2026-23239](https://nvd.nist.gov/vuln/detail/CVE-2026-23239)']
  
libxslt - ['[CVE-2025-7424](https://nvd.nist.gov/vuln/detail/CVE-2025-7424)', '[CVE-2025-24855](https://nvd.nist.gov/vuln/detail/CVE-2025-24855)', '[CVE-2024-55549](https://nvd.nist.gov/vuln/detail/CVE-2024-55549)']
  
linux - ['[CVE-2026-23272](https://nvd.nist.gov/vuln/detail/CVE-2026-23272)', '[CVE-2026-23239](https://nvd.nist.gov/vuln/detail/CVE-2026-23239)']
  
gmp - ['[CVE-2021-43618](https://nvd.nist.gov/vuln/detail/CVE-2021-43618)']
  
libxml2 - ['[CVE-2021-3516](https://nvd.nist.gov/vuln/detail/CVE-2021-3516)', '[CVE-2022-49043](https://nvd.nist.gov/vuln/detail/CVE-2022-49043)', '[CVE-2022-23308](https://nvd.nist.gov/vuln/detail/CVE-2022-23308)', '[CVE-2021-3517](https://nvd.nist.gov/vuln/detail/CVE-2021-3517)', '[CVE-2021-3518](https://nvd.nist.gov/vuln/detail/CVE-2021-3518)', '[CVE-2026-6732](https://nvd.nist.gov/vuln/detail/CVE-2026-6732)', '[CVE-2020-7595](https://nvd.nist.gov/vuln/detail/CVE-2020-7595)', '[CVE-2019-19956](https://nvd.nist.gov/vuln/detail/CVE-2019-19956)', '[CVE-2019-20388](https://nvd.nist.gov/vuln/detail/CVE-2019-20388)']

### Moderate
  
openssl - ['[CVE-2026-45446](https://nvd.nist.gov/vuln/detail/CVE-2026-45446)', '[CVE-2026-42767](https://nvd.nist.gov/vuln/detail/CVE-2026-42767)', '[CVE-2026-42766](https://nvd.nist.gov/vuln/detail/CVE-2026-42766)', '[CVE-2026-42769](https://nvd.nist.gov/vuln/detail/CVE-2026-42769)']
  
libxslt - ['[CVE-2025-10911](https://nvd.nist.gov/vuln/detail/CVE-2025-10911)', '[CVE-2023-40403](https://nvd.nist.gov/vuln/detail/CVE-2023-40403)']
  
zlib - ['[CVE-2026-27171](https://nvd.nist.gov/vuln/detail/CVE-2026-27171)']
  
libxml2 - ['[CVE-2026-0990](https://nvd.nist.gov/vuln/detail/CVE-2026-0990)', '[CVE-2020-24977](https://nvd.nist.gov/vuln/detail/CVE-2020-24977)', '[CVE-2022-29824](https://nvd.nist.gov/vuln/detail/CVE-2022-29824)', '[CVE-2021-3537](https://nvd.nist.gov/vuln/detail/CVE-2021-3537)', '[CVE-2021-3541](https://nvd.nist.gov/vuln/detail/CVE-2021-3541)', '[CVE-2026-1757](https://nvd.nist.gov/vuln/detail/CVE-2026-1757)', '[CVE-2025-9714](https://nvd.nist.gov/vuln/detail/CVE-2025-9714)', '[CVE-2016-3709](https://nvd.nist.gov/vuln/detail/CVE-2016-3709)']

### Low
  
openssl - ['[CVE-2026-42770](https://nvd.nist.gov/vuln/detail/CVE-2026-42770)', '[CVE-2026-42768](https://nvd.nist.gov/vuln/detail/CVE-2026-42768)']
  
libxslt - ['[CVE-2025-11731](https://nvd.nist.gov/vuln/detail/CVE-2025-11731)']
  
libxml2 - ['[CVE-2025-8732](https://nvd.nist.gov/vuln/detail/CVE-2025-8732)', '[CVE-2026-0992](https://nvd.nist.gov/vuln/detail/CVE-2026-0992)', '[CVE-2026-0989](https://nvd.nist.gov/vuln/detail/CVE-2026-0989)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-esx', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
openssl-3.5.7-1.ph5.x86_64.rpm | size : 388K , sha256 : 74aa3e4a74f1ef755f8324ca19cb42e0b2b2a4d05927b22fd1e4a8e3a9560b47 , build time : Wed, 10 Jun 2026 21:08:17 UTC
  
openssl-c_rehash-3.5.7-1.ph5.x86_64.rpm | size : 20K , sha256 : 669c25bad9fb6c38d1a2afcdabe8b2923ff98654b22fd31ee6bcbd3586df43cf , build time : Wed, 10 Jun 2026 21:08:17 UTC
  
openssl-devel-3.5.7-1.ph5.x86_64.rpm | size : 5.4M , sha256 : 2db6045bb329aab818d25a617ce3609a769fab35514a730f89be7263278179d4 , build time : Wed, 10 Jun 2026 21:08:17 UTC
  
openssl-docs-3.5.7-1.ph5.x86_64.rpm | size : 2.3M , sha256 : d534db8c266751ec45be52d3bc8c95e6ea8bb890d50534b24082e5e72edf6726 , build time : Wed, 10 Jun 2026 21:08:17 UTC
  
openssl-libs-3.5.7-1.ph5.x86_64.rpm | size : 2.4M , sha256 : 5810837834748f45e3ff0776b568dfc168d381ce2cc025ec06101f9e18732892 , build time : Wed, 10 Jun 2026 21:08:17 UTC
  
openssl-perl-3.5.7-1.ph5.x86_64.rpm | size : 24K , sha256 : 718a62cd578e2ffb3fd17a4f535a01111dc339755cbc91064fb0fd38b668526e , build time : Wed, 10 Jun 2026 21:08:17 UTC
  
openssl-3.0.21-1.1.ph5.x86_64.rpm | size : 352K , sha256 : cb5b45b05f5f9039ecbb3c17a2a3a7069ad4e8a514277ea0010e28158c6db718 , build time : Wed, 10 Jun 2026 18:47:00 UTC
  
openssl-c_rehash-3.0.21-1.1.ph5.x86_64.rpm | size : 20K , sha256 : 15f01c2cef3a503e6e31e5a69e49c6bf08b59fcc380af90ee8a05bec8bcdb216 , build time : Wed, 10 Jun 2026 18:47:00 UTC
  
openssl-devel-3.0.21-1.1.ph5.x86_64.rpm | size : 4.4M , sha256 : 0c321101405db344e3068437d9e9150d71ab5444de06d785515fabf5e6fc4374 , build time : Wed, 10 Jun 2026 18:47:00 UTC
  
openssl-docs-3.0.21-1.1.ph5.x86_64.rpm | size : 1.9M , sha256 : 58a897c54dbe5148be352efac7cfdfee6b540c6adb3a6574bd8803ab62e2e714 , build time : Wed, 10 Jun 2026 18:47:00 UTC
  
openssl-libs-3.0.21-1.1.ph5.x86_64.rpm | size : 2.0M , sha256 : c0c7a159d2c82edd6e9c3f87e7a2630c71f3baba22fb421e7e0e721076131020 , build time : Wed, 10 Jun 2026 18:47:00 UTC
  
openssl-perl-3.0.21-1.1.ph5.x86_64.rpm | size : 24K , sha256 : c31506186fd0bdc2190c6ba48bf64c22200731540dcc7922549795c8accea54a , build time : Wed, 10 Jun 2026 18:47:00 UTC
  
linux-esx-6.1.175-4.ph5.x86_64.rpm | size : 17M , sha256 : 892d059273522a79c1691a5afcc765b19b6a27294f3cc4986337f92f3ca5f98d , build time : Wed, 10 Jun 2026 18:52:04 UTC
  
linux-esx-devel-6.1.175-4.ph5.x86_64.rpm | size : 12M , sha256 : dcd8dd61f500ed5da7e00025ba4905c0f7d3d3cfe7fd173d5b5b99267a2358d3 , build time : Wed, 10 Jun 2026 18:52:04 UTC
  
linux-esx-docs-6.1.175-4.ph5.x86_64.rpm | size : 9.3M , sha256 : 5090fd2e43280e8b01337bad03f9574be297068f81547b957c883af0b8261138 , build time : Wed, 10 Jun 2026 18:52:04 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-10.0601175004.ph5.x86_64.rpm | size : 232K , sha256 : 530d354a18049e91bd3111fa87148934f27baf27c87da72410ff6bc7d1dbb25c , build time : Wed, 10 Jun 2026 19:41:09 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-10.0601175004.ph5.x86_64.rpm | size : 12K , sha256 : f08d27f6c6aad4073ea8ecfbdcc9605f653ad92eddc9bdbafa689515541b97a2 , build time : Wed, 10 Jun 2026 19:41:09 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-9.0601175004.ph5.x86_64.rpm | size : 96K , sha256 : 13fa8c3d3d01c1a30f224564c53ec461f10b340766ba8233ff508d255aefa5f2 , build time : Wed, 10 Jun 2026 19:41:17 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-9.0601175004.ph5.x86_64.rpm | size : 12K , sha256 : 6fe76890a7af5ceae7ce2255638fefef7a4720c9c5341627828acb9b9f4ecba9 , build time : Wed, 10 Jun 2026 19:41:17 UTC
  
linux-esx-drivers-intel-ice-1.13.7-9.0601175004.ph5.x86_64.rpm | size : 456K , sha256 : a1b5bcd03374f067032d679547d602d2dfaf75be7d8f3ac9f112402f56a2fe88 , build time : Wed, 10 Jun 2026 19:41:03 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-9.0601175004.ph5.x86_64.rpm | size : 12K , sha256 : 51a7dbc304b3bb0a373bddf419de9090b806c2076e8d730e317c55337935b599 , build time : Wed, 10 Jun 2026 19:41:03 UTC
  
libxslt-1.1.45-1.ph5.x86_64.rpm | size : 160K , sha256 : 4aca25ab616471596a89294af4cdb5f141b0edc41f45a33209ba43a284a4d10b , build time : Wed, 10 Jun 2026 21:15:57 UTC
  
libxslt-devel-1.1.45-1.ph5.x86_64.rpm | size : 108K , sha256 : 9a9cac220cb8178d6e4c89b82c7b1a49aeed56382bb9110527c8610212f49505 , build time : Wed, 10 Jun 2026 21:15:57 UTC
  
libxslt-1.1.39-3.1.ph5.x86_64.rpm | size : 172K , sha256 : b090f4db9563e693d4a928347f03b2ab0c1b1622959c9bb75089bf202dadabdc , build time : Wed, 10 Jun 2026 18:51:28 UTC
  
libxslt-devel-1.1.39-3.1.ph5.x86_64.rpm | size : 112K , sha256 : f3b633f84f77394d1559347c58c3e610f022dcc2a06d36f8a149ce023c7496b1 , build time : Wed, 10 Jun 2026 18:51:28 UTC
  
linux-6.1.175-4.ph5.x86_64.rpm | size : 46M , sha256 : 8f8a27c2b041dcc5ef404b9ca983593ed0c5a905b7b0baf09ca8ea136dac77d0 , build time : Wed, 10 Jun 2026 18:52:32 UTC
  
linux-devel-6.1.175-4.ph5.x86_64.rpm | size : 13M , sha256 : 9c623c3a8377208201bb8590d6cb99883ee07fd85769f4a3dee145cebaac1bd2 , build time : Wed, 10 Jun 2026 18:52:32 UTC
  
linux-docs-6.1.175-4.ph5.x86_64.rpm | size : 9.3M , sha256 : a2c60b337b82958dc26e4f6793509cdb797bae975d84ec705b393ab37ed1eebb , build time : Wed, 10 Jun 2026 18:52:32 UTC
  
linux-drivers-gpu-6.1.175-4.ph5.x86_64.rpm | size : 5.2M , sha256 : 22f4b9b6f6f1bc4ed55181a5622aba314991547995f7992caab9650ef77ff627 , build time : Wed, 10 Jun 2026 18:52:32 UTC
  
linux-drivers-intel-i40e-2.22.18-10.0601175004.ph5.x86_64.rpm | size : 264K , sha256 : 27172de4ef2bc9c11e6ceee9b2f8604a45c1d0740210e06dc7c3a778579dc9aa , build time : Wed, 10 Jun 2026 20:20:02 UTC
  
linux-drivers-intel-i40e-docs-2.22.18-10.0601175004.ph5.x86_64.rpm | size : 12K , sha256 : a99800e5fdc2011c9968fced57a19d775b629672c8ba6b48a15bbf6c1b3bdf95 , build time : Wed, 10 Jun 2026 20:20:02 UTC
  
linux-drivers-intel-iavf-4.9.5-9.0601175004.ph5.x86_64.rpm | size : 108K , sha256 : 9a2871378e584472098d5fea1970cdc4a66b8654eecf75893faae27d65f2835c , build time : Wed, 10 Jun 2026 20:19:52 UTC
  
linux-drivers-intel-iavf-docs-4.9.5-9.0601175004.ph5.x86_64.rpm | size : 12K , sha256 : 70c8a19ed9efe1b87d164256d5ae486ff641c4b6885ce9904bf75b3b3a58486a , build time : Wed, 10 Jun 2026 20:19:52 UTC
  
linux-drivers-intel-ice-1.13.7-9.0601175004.ph5.x86_64.rpm | size : 528K , sha256 : 88a197a91549a95d4ee728034d13ad8568e6925f1c8686042ea233a299551418 , build time : Wed, 10 Jun 2026 20:19:42 UTC
  
linux-drivers-intel-ice-docs-1.13.7-9.0601175004.ph5.x86_64.rpm | size : 12K , sha256 : 48f2a9e8fa840e326e042c9a29cfbd37e80c5b4f2b0dd095396dd2d66d040090 , build time : Wed, 10 Jun 2026 20:19:42 UTC
  
linux-drivers-sound-6.1.175-4.ph5.x86_64.rpm | size : 1016K , sha256 : 624d9765023134da6080b5a466c19f95be82d824b513a454a6f286fab8ff66bd , build time : Wed, 10 Jun 2026 18:52:32 UTC
  
linux-esx-6.1.175-4.ph5.x86_64.rpm | size : 17M , sha256 : 892d059273522a79c1691a5afcc765b19b6a27294f3cc4986337f92f3ca5f98d , build time : Wed, 10 Jun 2026 18:52:04 UTC
  
linux-esx-devel-6.1.175-4.ph5.x86_64.rpm | size : 12M , sha256 : dcd8dd61f500ed5da7e00025ba4905c0f7d3d3cfe7fd173d5b5b99267a2358d3 , build time : Wed, 10 Jun 2026 18:52:04 UTC
  
linux-esx-docs-6.1.175-4.ph5.x86_64.rpm | size : 9.3M , sha256 : 5090fd2e43280e8b01337bad03f9574be297068f81547b957c883af0b8261138 , build time : Wed, 10 Jun 2026 18:52:04 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-10.0601175004.ph5.x86_64.rpm | size : 232K , sha256 : 530d354a18049e91bd3111fa87148934f27baf27c87da72410ff6bc7d1dbb25c , build time : Wed, 10 Jun 2026 19:41:09 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-10.0601175004.ph5.x86_64.rpm | size : 12K , sha256 : f08d27f6c6aad4073ea8ecfbdcc9605f653ad92eddc9bdbafa689515541b97a2 , build time : Wed, 10 Jun 2026 19:41:09 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-9.0601175004.ph5.x86_64.rpm | size : 96K , sha256 : 13fa8c3d3d01c1a30f224564c53ec461f10b340766ba8233ff508d255aefa5f2 , build time : Wed, 10 Jun 2026 19:41:17 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-9.0601175004.ph5.x86_64.rpm | size : 12K , sha256 : 6fe76890a7af5ceae7ce2255638fefef7a4720c9c5341627828acb9b9f4ecba9 , build time : Wed, 10 Jun 2026 19:41:17 UTC
  
linux-esx-drivers-intel-ice-1.13.7-9.0601175004.ph5.x86_64.rpm | size : 456K , sha256 : a1b5bcd03374f067032d679547d602d2dfaf75be7d8f3ac9f112402f56a2fe88 , build time : Wed, 10 Jun 2026 19:41:03 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-9.0601175004.ph5.x86_64.rpm | size : 12K , sha256 : 51a7dbc304b3bb0a373bddf419de9090b806c2076e8d730e317c55337935b599 , build time : Wed, 10 Jun 2026 19:41:03 UTC
  
gmp-6.2.1-5.1.ph5.x86_64.rpm | size : 268K , sha256 : bc3df50086763dcd567484fde294083beb552ad6d24788afb5e22f319c83f48b , build time : Wed, 10 Jun 2026 18:22:04 UTC
  
gmp-devel-6.2.1-5.1.ph5.x86_64.rpm | size : 56K , sha256 : f88bd19468fdf6b65c62d823bf7bcc47b1869733f9663ce7eef6c7bfb7060e56 , build time : Wed, 10 Jun 2026 18:22:04 UTC
  
zlib-1.3.2-1.ph5.x86_64.rpm | size : 72K , sha256 : 6d1bf6ecbe426b4a4f2c06c752b062a71e5a8c317c41ada219fdda324414c073 , build time : Wed, 10 Jun 2026 20:47:08 UTC
  
zlib-devel-1.3.2-1.ph5.x86_64.rpm | size : 100K , sha256 : 16bb842c1301a2bf137d107297f4df183a094b158e8e00a9caae58e8ab05fcfe , build time : Wed, 10 Jun 2026 20:47:08 UTC
  
libxml2-2.15.3-1.ph5.x86_64.rpm | size : 568K , sha256 : 9801c884f4019277bea2d1a6d6aea60f4c8042a537a0594e57fdf6ec3ff7b6a4 , build time : Wed, 10 Jun 2026 21:14:05 UTC
  
libxml2-devel-2.15.3-1.ph5.x86_64.rpm | size : 84K , sha256 : afca3d897044da1200f85c774274b50f759836b4f1e160d3199548edd543237f , build time : Wed, 10 Jun 2026 21:14:05 UTC
