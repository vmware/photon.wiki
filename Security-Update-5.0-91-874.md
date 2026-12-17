



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-91-0874

Type            : Security

Severity        : ['Critical', 'Important', 'Moderate', 'Low']

Issue date      : 2026-06-11

Affected Release: 5.0-91

## Details

Updates of ['zlib', 'libxml2', 'openssl', 'libxslt', 'linux-esx', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Critical

openssl - ['[CVE-2026-34182](https://nvd.nist.gov/vuln/detail/CVE-2026-34182)']

### Important

libxml2 - ['[CVE-2021-3516](https://nvd.nist.gov/vuln/detail/CVE-2021-3516)', '[CVE-2019-19956](https://nvd.nist.gov/vuln/detail/CVE-2019-19956)', '[CVE-2021-3517](https://nvd.nist.gov/vuln/detail/CVE-2021-3517)', '[CVE-2022-49043](https://nvd.nist.gov/vuln/detail/CVE-2022-49043)', '[CVE-2026-6732](https://nvd.nist.gov/vuln/detail/CVE-2026-6732)', '[CVE-2020-7595](https://nvd.nist.gov/vuln/detail/CVE-2020-7595)', '[CVE-2019-20388](https://nvd.nist.gov/vuln/detail/CVE-2019-20388)', '[CVE-2022-23308](https://nvd.nist.gov/vuln/detail/CVE-2022-23308)', '[CVE-2021-3518](https://nvd.nist.gov/vuln/detail/CVE-2021-3518)']

openssl - ['[CVE-2026-45445](https://nvd.nist.gov/vuln/detail/CVE-2026-45445)', '[CVE-2026-34183](https://nvd.nist.gov/vuln/detail/CVE-2026-34183)', '[CVE-2026-9076](https://nvd.nist.gov/vuln/detail/CVE-2026-9076)', '[CVE-2026-34180](https://nvd.nist.gov/vuln/detail/CVE-2026-34180)', '[CVE-2026-42765](https://nvd.nist.gov/vuln/detail/CVE-2026-42765)', '[CVE-2026-34181](https://nvd.nist.gov/vuln/detail/CVE-2026-34181)', '[CVE-2026-45447](https://nvd.nist.gov/vuln/detail/CVE-2026-45447)', '[CVE-2026-42764](https://nvd.nist.gov/vuln/detail/CVE-2026-42764)', '[CVE-2026-7383](https://nvd.nist.gov/vuln/detail/CVE-2026-7383)']

linux-esx - ['[CVE-2026-23239](https://nvd.nist.gov/vuln/detail/CVE-2026-23239)']

linux - ['[CVE-2026-23272](https://nvd.nist.gov/vuln/detail/CVE-2026-23272)', '[CVE-2026-23239](https://nvd.nist.gov/vuln/detail/CVE-2026-23239)']

### Moderate

zlib - ['[CVE-2026-27171](https://nvd.nist.gov/vuln/detail/CVE-2026-27171)']

libxml2 - ['[CVE-2021-3541](https://nvd.nist.gov/vuln/detail/CVE-2021-3541)', '[CVE-2026-0990](https://nvd.nist.gov/vuln/detail/CVE-2026-0990)', '[CVE-2021-3537](https://nvd.nist.gov/vuln/detail/CVE-2021-3537)', '[CVE-2016-3709](https://nvd.nist.gov/vuln/detail/CVE-2016-3709)', '[CVE-2020-24977](https://nvd.nist.gov/vuln/detail/CVE-2020-24977)', '[CVE-2022-29824](https://nvd.nist.gov/vuln/detail/CVE-2022-29824)', '[CVE-2026-1757](https://nvd.nist.gov/vuln/detail/CVE-2026-1757)', '[CVE-2025-9714](https://nvd.nist.gov/vuln/detail/CVE-2025-9714)']

openssl - ['[CVE-2026-42769](https://nvd.nist.gov/vuln/detail/CVE-2026-42769)', '[CVE-2026-42766](https://nvd.nist.gov/vuln/detail/CVE-2026-42766)', '[BDSA-2026-25244](https://nvd.nist.gov/vuln/detail/BDSA-2026-25244)', '[CVE-2026-42767](https://nvd.nist.gov/vuln/detail/CVE-2026-42767)', '[CVE-2026-45446](https://nvd.nist.gov/vuln/detail/CVE-2026-45446)']

libxslt - ['[CVE-2023-40403](https://nvd.nist.gov/vuln/detail/CVE-2023-40403)', '[CVE-2025-10911](https://nvd.nist.gov/vuln/detail/CVE-2025-10911)']

### Low

libxml2 - ['[CVE-2025-8732](https://nvd.nist.gov/vuln/detail/CVE-2025-8732)', '[CVE-2026-0989](https://nvd.nist.gov/vuln/detail/CVE-2026-0989)', '[CVE-2026-0992](https://nvd.nist.gov/vuln/detail/CVE-2026-0992)']

openssl - ['[CVE-2026-42768](https://nvd.nist.gov/vuln/detail/CVE-2026-42768)', '[CVE-2026-42770](https://nvd.nist.gov/vuln/detail/CVE-2026-42770)']

libxslt - ['[CVE-2025-11731](https://nvd.nist.gov/vuln/detail/CVE-2025-11731)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux-esx', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information

zlib-1.3.2-1.ph5.x86_64.rpm | size : 72K , sha256 : 6d1bf6ecbe426b4a4f2c06c752b062a71e5a8c317c41ada219fdda324414c073 , build time : Wed, 10 Jun 2026 20:47:08 UTC

zlib-devel-1.3.2-1.ph5.x86_64.rpm | size : 100K , sha256 : 16bb842c1301a2bf137d107297f4df183a094b158e8e00a9caae58e8ab05fcfe , build time : Wed, 10 Jun 2026 20:47:08 UTC

libxml2-2.15.3-1.ph5.x86_64.rpm | size : 568K , sha256 : 9801c884f4019277bea2d1a6d6aea60f4c8042a537a0594e57fdf6ec3ff7b6a4 , build time : Wed, 10 Jun 2026 21:14:05 UTC

libxml2-devel-2.15.3-1.ph5.x86_64.rpm | size : 84K , sha256 : afca3d897044da1200f85c774274b50f759836b4f1e160d3199548edd543237f , build time : Wed, 10 Jun 2026 21:14:05 UTC

openssl-3.5.7-1.ph5.x86_64.rpm | size : 388K , sha256 : 74aa3e4a74f1ef755f8324ca19cb42e0b2b2a4d05927b22fd1e4a8e3a9560b47 , build time : Wed, 10 Jun 2026 21:08:17 UTC

openssl-c_rehash-3.5.7-1.ph5.x86_64.rpm | size : 20K , sha256 : 669c25bad9fb6c38d1a2afcdabe8b2923ff98654b22fd31ee6bcbd3586df43cf , build time : Wed, 10 Jun 2026 21:08:17 UTC

openssl-devel-3.5.7-1.ph5.x86_64.rpm | size : 5.4M , sha256 : 2db6045bb329aab818d25a617ce3609a769fab35514a730f89be7263278179d4 , build time : Wed, 10 Jun 2026 21:08:17 UTC

openssl-docs-3.5.7-1.ph5.x86_64.rpm | size : 2.3M , sha256 : d534db8c266751ec45be52d3bc8c95e6ea8bb890d50534b24082e5e72edf6726 , build time : Wed, 10 Jun 2026 21:08:17 UTC

openssl-libs-3.5.7-1.ph5.x86_64.rpm | size : 2.4M , sha256 : 5810837834748f45e3ff0776b568dfc168d381ce2cc025ec06101f9e18732892 , build time : Wed, 10 Jun 2026 21:08:17 UTC

openssl-perl-3.5.7-1.ph5.x86_64.rpm | size : 24K , sha256 : 718a62cd578e2ffb3fd17a4f535a01111dc339755cbc91064fb0fd38b668526e , build time : Wed, 10 Jun 2026 21:08:17 UTC

libxslt-1.1.45-1.ph5.x86_64.rpm | size : 160K , sha256 : 4aca25ab616471596a89294af4cdb5f141b0edc41f45a33209ba43a284a4d10b , build time : Wed, 10 Jun 2026 21:15:57 UTC

libxslt-devel-1.1.45-1.ph5.x86_64.rpm | size : 108K , sha256 : 9a9cac220cb8178d6e4c89b82c7b1a49aeed56382bb9110527c8610212f49505 , build time : Wed, 10 Jun 2026 21:15:57 UTC

linux-esx-6.1.175-4.ph5.x86_64.rpm | size : 17M , sha256 : 892d059273522a79c1691a5afcc765b19b6a27294f3cc4986337f92f3ca5f98d , build time : Wed, 10 Jun 2026 18:52:04 UTC

linux-esx-devel-6.1.175-4.ph5.x86_64.rpm | size : 12M , sha256 : dcd8dd61f500ed5da7e00025ba4905c0f7d3d3cfe7fd173d5b5b99267a2358d3 , build time : Wed, 10 Jun 2026 18:52:04 UTC

linux-esx-docs-6.1.175-4.ph5.x86_64.rpm | size : 9.3M , sha256 : 5090fd2e43280e8b01337bad03f9574be297068f81547b957c883af0b8261138 , build time : Wed, 10 Jun 2026 18:52:04 UTC

linux-6.1.175-4.ph5.x86_64.rpm | size : 46M , sha256 : 8f8a27c2b041dcc5ef404b9ca983593ed0c5a905b7b0baf09ca8ea136dac77d0 , build time : Wed, 10 Jun 2026 18:52:32 UTC

linux-devel-6.1.175-4.ph5.x86_64.rpm | size : 13M , sha256 : 9c623c3a8377208201bb8590d6cb99883ee07fd85769f4a3dee145cebaac1bd2 , build time : Wed, 10 Jun 2026 18:52:32 UTC

linux-docs-6.1.175-4.ph5.x86_64.rpm | size : 9.3M , sha256 : a2c60b337b82958dc26e4f6793509cdb797bae975d84ec705b393ab37ed1eebb , build time : Wed, 10 Jun 2026 18:52:32 UTC

linux-drivers-gpu-6.1.175-4.ph5.x86_64.rpm | size : 5.2M , sha256 : 22f4b9b6f6f1bc4ed55181a5622aba314991547995f7992caab9650ef77ff627 , build time : Wed, 10 Jun 2026 18:52:32 UTC

linux-drivers-sound-6.1.175-4.ph5.x86_64.rpm | size : 1016K , sha256 : 624d9765023134da6080b5a466c19f95be82d824b513a454a6f286fab8ff66bd , build time : Wed, 10 Jun 2026 18:52:32 UTC

linux-esx-6.1.175-4.ph5.x86_64.rpm | size : 17M , sha256 : 892d059273522a79c1691a5afcc765b19b6a27294f3cc4986337f92f3ca5f98d , build time : Wed, 10 Jun 2026 18:52:04 UTC

linux-esx-devel-6.1.175-4.ph5.x86_64.rpm | size : 12M , sha256 : dcd8dd61f500ed5da7e00025ba4905c0f7d3d3cfe7fd173d5b5b99267a2358d3 , build time : Wed, 10 Jun 2026 18:52:04 UTC

linux-esx-docs-6.1.175-4.ph5.x86_64.rpm | size : 9.3M , sha256 : 5090fd2e43280e8b01337bad03f9574be297068f81547b957c883af0b8261138 , build time : Wed, 10 Jun 2026 18:52:04 UTC
