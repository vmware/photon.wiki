



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-90-0874

Type            : Security

Severity        : ['Critical', 'Important', 'Moderate', 'Low']

Issue date      : 2026-06-11

Affected Release: 5.0-90

## Details

Updates of ['gmp', 'libxslt', 'linux', 'linux-esx', 'openssl', 'zlib'] packages of Photon OS have been released.
## Affected Packages

### Critical

openssl - ['[CVE-2026-34182](https://nvd.nist.gov/vuln/detail/CVE-2026-34182)']

zlib - ['[CVE-2023-45853](https://nvd.nist.gov/vuln/detail/CVE-2023-45853)']

### Important

gmp - ['[CVE-2021-43618](https://nvd.nist.gov/vuln/detail/CVE-2021-43618)']

libxslt - ['[CVE-2024-55549](https://nvd.nist.gov/vuln/detail/CVE-2024-55549)', '[CVE-2025-24855](https://nvd.nist.gov/vuln/detail/CVE-2025-24855)', '[CVE-2025-7424](https://nvd.nist.gov/vuln/detail/CVE-2025-7424)']

linux - ['[CVE-2026-23239](https://nvd.nist.gov/vuln/detail/CVE-2026-23239)']

linux-esx - ['[CVE-2026-23239](https://nvd.nist.gov/vuln/detail/CVE-2026-23239)']

openssl - ['[CVE-2026-34180](https://nvd.nist.gov/vuln/detail/CVE-2026-34180)', '[CVE-2026-34181](https://nvd.nist.gov/vuln/detail/CVE-2026-34181)', '[CVE-2026-34183](https://nvd.nist.gov/vuln/detail/CVE-2026-34183)', '[CVE-2026-42764](https://nvd.nist.gov/vuln/detail/CVE-2026-42764)', '[CVE-2026-42765](https://nvd.nist.gov/vuln/detail/CVE-2026-42765)', '[CVE-2026-45445](https://nvd.nist.gov/vuln/detail/CVE-2026-45445)', '[CVE-2026-45447](https://nvd.nist.gov/vuln/detail/CVE-2026-45447)', '[CVE-2026-7383](https://nvd.nist.gov/vuln/detail/CVE-2026-7383)', '[CVE-2026-9076](https://nvd.nist.gov/vuln/detail/CVE-2026-9076)']

### Moderate

openssl - ['[CVE-2026-42766](https://nvd.nist.gov/vuln/detail/CVE-2026-42766)', '[CVE-2026-42767](https://nvd.nist.gov/vuln/detail/CVE-2026-42767)', '[CVE-2026-42769](https://nvd.nist.gov/vuln/detail/CVE-2026-42769)', '[CVE-2026-45446](https://nvd.nist.gov/vuln/detail/CVE-2026-45446)']

### Low

openssl - ['[CVE-2026-42768](https://nvd.nist.gov/vuln/detail/CVE-2026-42768)', '[CVE-2026-42770](https://nvd.nist.gov/vuln/detail/CVE-2026-42770)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information

gmp-6.2.1-5.1.ph5.x86_64.rpm | size : 268K , sha256 : bc3df50086763dcd567484fde294083beb552ad6d24788afb5e22f319c83f48b , build time : Wed, 10 Jun 2026 18:22:04 UTC

gmp-devel-6.2.1-5.1.ph5.x86_64.rpm | size : 56K , sha256 : f88bd19468fdf6b65c62d823bf7bcc47b1869733f9663ce7eef6c7bfb7060e56 , build time : Wed, 10 Jun 2026 18:22:04 UTC

libxslt-1.1.39-3.1.ph5.x86_64.rpm | size : 172K , sha256 : b090f4db9563e693d4a928347f03b2ab0c1b1622959c9bb75089bf202dadabdc , build time : Wed, 10 Jun 2026 18:51:28 UTC

libxslt-devel-1.1.39-3.1.ph5.x86_64.rpm | size : 112K , sha256 : f3b633f84f77394d1559347c58c3e610f022dcc2a06d36f8a149ce023c7496b1 , build time : Wed, 10 Jun 2026 18:51:28 UTC

linux-6.1.175-4.ph5.x86_64.rpm | size : 46M , sha256 : 8f8a27c2b041dcc5ef404b9ca983593ed0c5a905b7b0baf09ca8ea136dac77d0 , build time : Wed, 10 Jun 2026 18:52:32 UTC

linux-devel-6.1.175-4.ph5.x86_64.rpm | size : 13M , sha256 : 9c623c3a8377208201bb8590d6cb99883ee07fd85769f4a3dee145cebaac1bd2 , build time : Wed, 10 Jun 2026 18:52:32 UTC

linux-docs-6.1.175-4.ph5.x86_64.rpm | size : 9.3M , sha256 : a2c60b337b82958dc26e4f6793509cdb797bae975d84ec705b393ab37ed1eebb , build time : Wed, 10 Jun 2026 18:52:32 UTC

linux-drivers-gpu-6.1.175-4.ph5.x86_64.rpm | size : 5.2M , sha256 : 22f4b9b6f6f1bc4ed55181a5622aba314991547995f7992caab9650ef77ff627 , build time : Wed, 10 Jun 2026 18:52:32 UTC

linux-drivers-sound-6.1.175-4.ph5.x86_64.rpm | size : 1016K , sha256 : 624d9765023134da6080b5a466c19f95be82d824b513a454a6f286fab8ff66bd , build time : Wed, 10 Jun 2026 18:52:32 UTC

linux-esx-6.1.175-4.ph5.x86_64.rpm | size : 17M , sha256 : 892d059273522a79c1691a5afcc765b19b6a27294f3cc4986337f92f3ca5f98d , build time : Wed, 10 Jun 2026 18:52:04 UTC

linux-esx-devel-6.1.175-4.ph5.x86_64.rpm | size : 12M , sha256 : dcd8dd61f500ed5da7e00025ba4905c0f7d3d3cfe7fd173d5b5b99267a2358d3 , build time : Wed, 10 Jun 2026 18:52:04 UTC

linux-esx-docs-6.1.175-4.ph5.x86_64.rpm | size : 9.3M , sha256 : 5090fd2e43280e8b01337bad03f9574be297068f81547b957c883af0b8261138 , build time : Wed, 10 Jun 2026 18:52:04 UTC

openssl-3.0.21-1.1.ph5.x86_64.rpm | size : 352K , sha256 : cb5b45b05f5f9039ecbb3c17a2a3a7069ad4e8a514277ea0010e28158c6db718 , build time : Wed, 10 Jun 2026 18:47:00 UTC

openssl-c_rehash-3.0.21-1.1.ph5.x86_64.rpm | size : 20K , sha256 : 15f01c2cef3a503e6e31e5a69e49c6bf08b59fcc380af90ee8a05bec8bcdb216 , build time : Wed, 10 Jun 2026 18:47:00 UTC

openssl-devel-3.0.21-1.1.ph5.x86_64.rpm | size : 4.4M , sha256 : 0c321101405db344e3068437d9e9150d71ab5444de06d785515fabf5e6fc4374 , build time : Wed, 10 Jun 2026 18:47:00 UTC

openssl-docs-3.0.21-1.1.ph5.x86_64.rpm | size : 1.9M , sha256 : 58a897c54dbe5148be352efac7cfdfee6b540c6adb3a6574bd8803ab62e2e714 , build time : Wed, 10 Jun 2026 18:47:00 UTC

openssl-libs-3.0.21-1.1.ph5.x86_64.rpm | size : 2.0M , sha256 : c0c7a159d2c82edd6e9c3f87e7a2630c71f3baba22fb421e7e0e721076131020 , build time : Wed, 10 Jun 2026 18:47:00 UTC

openssl-perl-3.0.21-1.1.ph5.x86_64.rpm | size : 24K , sha256 : c31506186fd0bdc2190c6ba48bf64c22200731540dcc7922549795c8accea54a , build time : Wed, 10 Jun 2026 18:47:00 UTC

zlib-1.2.13-5.0.1.ph5.x86_64.rpm | size : 68K , sha256 : 779dd3485d7dbe52ba0db38d4205082de510cb098306bef47f25f8daf51d0f11 , build time : Wed, 10 Jun 2026 18:22:18 UTC

zlib-devel-1.2.13-5.0.1.ph5.x86_64.rpm | size : 96K , sha256 : ce1eba4d6336184987a9763f2db481696f1bb0817445bef62bfd87bdd5743eeb , build time : Wed, 10 Jun 2026 18:22:18 UTC
