



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-90-0874

Type            : Security

Severity        : ['Critical', 'Important', 'Moderate', 'Low']

Issue date      : 2026-06-11

Affected Release: 5.0-90

## Details

Updates of ['gmp', 'libxslt', 'zlib', 'openssl'] packages of Photon OS have been released.
## Affected Packages

### Critical

zlib - ['[CVE-2023-45853](https://nvd.nist.gov/vuln/detail/CVE-2023-45853)']

openssl - ['[CVE-2026-34182](https://nvd.nist.gov/vuln/detail/CVE-2026-34182)']

### Important

gmp - ['[CVE-2021-43618](https://nvd.nist.gov/vuln/detail/CVE-2021-43618)']

libxslt - ['[CVE-2024-55549](https://nvd.nist.gov/vuln/detail/CVE-2024-55549)', '[CVE-2025-24855](https://nvd.nist.gov/vuln/detail/CVE-2025-24855)', '[CVE-2025-7424](https://nvd.nist.gov/vuln/detail/CVE-2025-7424)']

openssl - ['[CVE-2026-34180](https://nvd.nist.gov/vuln/detail/CVE-2026-34180)', '[CVE-2026-34183](https://nvd.nist.gov/vuln/detail/CVE-2026-34183)', '[CVE-2026-42764](https://nvd.nist.gov/vuln/detail/CVE-2026-42764)', '[CVE-2026-45445](https://nvd.nist.gov/vuln/detail/CVE-2026-45445)', '[CVE-2026-42765](https://nvd.nist.gov/vuln/detail/CVE-2026-42765)', '[CVE-2026-34181](https://nvd.nist.gov/vuln/detail/CVE-2026-34181)', '[CVE-2026-45447](https://nvd.nist.gov/vuln/detail/CVE-2026-45447)', '[CVE-2026-7383](https://nvd.nist.gov/vuln/detail/CVE-2026-7383)', '[CVE-2026-9076](https://nvd.nist.gov/vuln/detail/CVE-2026-9076)']

### Moderate

openssl - ['[CVE-2026-45446](https://nvd.nist.gov/vuln/detail/CVE-2026-45446)', '[CVE-2026-42769](https://nvd.nist.gov/vuln/detail/CVE-2026-42769)', '[CVE-2026-42766](https://nvd.nist.gov/vuln/detail/CVE-2026-42766)', '[CVE-2026-42767](https://nvd.nist.gov/vuln/detail/CVE-2026-42767)']

### Low

openssl - ['[CVE-2026-42770](https://nvd.nist.gov/vuln/detail/CVE-2026-42770)', '[CVE-2026-42768](https://nvd.nist.gov/vuln/detail/CVE-2026-42768)']

## Solution

Update the affected packages (tdnf update package)

## Updated Packages Information

gmp-6.2.1-5.1.ph5.x86_64.rpm | size : 268K , sha256 : bc3df50086763dcd567484fde294083beb552ad6d24788afb5e22f319c83f48b , build time : Wed, 10 Jun 2026 18:22:04 UTC

gmp-devel-6.2.1-5.1.ph5.x86_64.rpm | size : 56K , sha256 : f88bd19468fdf6b65c62d823bf7bcc47b1869733f9663ce7eef6c7bfb7060e56 , build time : Wed, 10 Jun 2026 18:22:04 UTC

libxslt-1.1.45-1.ph5.x86_64.rpm | size : 160K , sha256 : 4aca25ab616471596a89294af4cdb5f141b0edc41f45a33209ba43a284a4d10b , build time : Wed, 10 Jun 2026 21:15:57 UTC

libxslt-devel-1.1.45-1.ph5.x86_64.rpm | size : 108K , sha256 : 9a9cac220cb8178d6e4c89b82c7b1a49aeed56382bb9110527c8610212f49505 , build time : Wed, 10 Jun 2026 21:15:57 UTC

libxslt-1.1.39-3.1.ph5.x86_64.rpm | size : 172K , sha256 : b090f4db9563e693d4a928347f03b2ab0c1b1622959c9bb75089bf202dadabdc , build time : Wed, 10 Jun 2026 18:51:28 UTC

libxslt-devel-1.1.39-3.1.ph5.x86_64.rpm | size : 112K , sha256 : f3b633f84f77394d1559347c58c3e610f022dcc2a06d36f8a149ce023c7496b1 , build time : Wed, 10 Jun 2026 18:51:28 UTC

zlib-1.2.13-5.0.1.ph5.x86_64.rpm | size : 68K , sha256 : 779dd3485d7dbe52ba0db38d4205082de510cb098306bef47f25f8daf51d0f11 , build time : Wed, 10 Jun 2026 18:22:18 UTC

zlib-devel-1.2.13-5.0.1.ph5.x86_64.rpm | size : 96K , sha256 : ce1eba4d6336184987a9763f2db481696f1bb0817445bef62bfd87bdd5743eeb , build time : Wed, 10 Jun 2026 18:22:18 UTC

zlib-1.3.2-1.ph5.x86_64.rpm | size : 72K , sha256 : 6d1bf6ecbe426b4a4f2c06c752b062a71e5a8c317c41ada219fdda324414c073 , build time : Wed, 10 Jun 2026 20:47:08 UTC

zlib-devel-1.3.2-1.ph5.x86_64.rpm | size : 100K , sha256 : 16bb842c1301a2bf137d107297f4df183a094b158e8e00a9caae58e8ab05fcfe , build time : Wed, 10 Jun 2026 20:47:08 UTC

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
