



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-90-0874

Type            : Security

Severity        : ['Critical', 'Important', 'Moderate', 'Low']

Issue date      : 2026-06-11

Affected Release: 5.0-90

## Details

Updates of ['zlib', 'openssl', 'gmp', 'libxslt'] packages of Photon OS have been released.
## Affected Packages

### Critical

zlib - ['[CVE-2023-45853](https://nvd.nist.gov/vuln/detail/CVE-2023-45853)']

openssl - ['[CVE-2026-34182](https://nvd.nist.gov/vuln/detail/CVE-2026-34182)']

### Important

openssl - ['[CVE-2026-45445](https://nvd.nist.gov/vuln/detail/CVE-2026-45445)', '[CVE-2026-34183](https://nvd.nist.gov/vuln/detail/CVE-2026-34183)', '[CVE-2026-9076](https://nvd.nist.gov/vuln/detail/CVE-2026-9076)', '[CVE-2026-34180](https://nvd.nist.gov/vuln/detail/CVE-2026-34180)', '[CVE-2026-42765](https://nvd.nist.gov/vuln/detail/CVE-2026-42765)', '[CVE-2026-34181](https://nvd.nist.gov/vuln/detail/CVE-2026-34181)', '[CVE-2026-45447](https://nvd.nist.gov/vuln/detail/CVE-2026-45447)', '[CVE-2026-42764](https://nvd.nist.gov/vuln/detail/CVE-2026-42764)', '[CVE-2026-7383](https://nvd.nist.gov/vuln/detail/CVE-2026-7383)']

gmp - ['[CVE-2021-43618](https://nvd.nist.gov/vuln/detail/CVE-2021-43618)']

libxslt - ['[CVE-2025-7424](https://nvd.nist.gov/vuln/detail/CVE-2025-7424)', '[CVE-2025-24855](https://nvd.nist.gov/vuln/detail/CVE-2025-24855)', '[CVE-2024-55549](https://nvd.nist.gov/vuln/detail/CVE-2024-55549)']

### Moderate

openssl - ['[CVE-2026-42769](https://nvd.nist.gov/vuln/detail/CVE-2026-42769)', '[CVE-2026-42766](https://nvd.nist.gov/vuln/detail/CVE-2026-42766)', '[CVE-2026-42767](https://nvd.nist.gov/vuln/detail/CVE-2026-42767)', '[CVE-2026-45446](https://nvd.nist.gov/vuln/detail/CVE-2026-45446)']

### Low

openssl - ['[CVE-2026-42768](https://nvd.nist.gov/vuln/detail/CVE-2026-42768)', '[CVE-2026-42770](https://nvd.nist.gov/vuln/detail/CVE-2026-42770)']

## Solution

Update the affected packages (tdnf update package)

## Updated Packages Information

zlib-1.2.13-5.0.1.ph5.x86_64.rpm | size : 68K , sha256 : 779dd3485d7dbe52ba0db38d4205082de510cb098306bef47f25f8daf51d0f11 , build time : Wed, 10 Jun 2026 18:22:18 UTC

zlib-devel-1.2.13-5.0.1.ph5.x86_64.rpm | size : 96K , sha256 : ce1eba4d6336184987a9763f2db481696f1bb0817445bef62bfd87bdd5743eeb , build time : Wed, 10 Jun 2026 18:22:18 UTC

openssl-3.5.7-1.ph5.x86_64.rpm | size : 388K , sha256 : 74aa3e4a74f1ef755f8324ca19cb42e0b2b2a4d05927b22fd1e4a8e3a9560b47 , build time : Wed, 10 Jun 2026 21:08:17 UTC

openssl-c_rehash-3.5.7-1.ph5.x86_64.rpm | size : 20K , sha256 : 669c25bad9fb6c38d1a2afcdabe8b2923ff98654b22fd31ee6bcbd3586df43cf , build time : Wed, 10 Jun 2026 21:08:17 UTC

openssl-devel-3.5.7-1.ph5.x86_64.rpm | size : 5.4M , sha256 : 2db6045bb329aab818d25a617ce3609a769fab35514a730f89be7263278179d4 , build time : Wed, 10 Jun 2026 21:08:17 UTC

openssl-docs-3.5.7-1.ph5.x86_64.rpm | size : 2.3M , sha256 : d534db8c266751ec45be52d3bc8c95e6ea8bb890d50534b24082e5e72edf6726 , build time : Wed, 10 Jun 2026 21:08:17 UTC

openssl-libs-3.5.7-1.ph5.x86_64.rpm | size : 2.4M , sha256 : 5810837834748f45e3ff0776b568dfc168d381ce2cc025ec06101f9e18732892 , build time : Wed, 10 Jun 2026 21:08:17 UTC

openssl-perl-3.5.7-1.ph5.x86_64.rpm | size : 24K , sha256 : 718a62cd578e2ffb3fd17a4f535a01111dc339755cbc91064fb0fd38b668526e , build time : Wed, 10 Jun 2026 21:08:17 UTC

gmp-6.2.1-5.1.ph5.x86_64.rpm | size : 268K , sha256 : bc3df50086763dcd567484fde294083beb552ad6d24788afb5e22f319c83f48b , build time : Wed, 10 Jun 2026 18:22:04 UTC

gmp-devel-6.2.1-5.1.ph5.x86_64.rpm | size : 56K , sha256 : f88bd19468fdf6b65c62d823bf7bcc47b1869733f9663ce7eef6c7bfb7060e56 , build time : Wed, 10 Jun 2026 18:22:04 UTC

libxslt-1.1.39-3.1.ph5.x86_64.rpm | size : 172K , sha256 : b090f4db9563e693d4a928347f03b2ab0c1b1622959c9bb75089bf202dadabdc , build time : Wed, 10 Jun 2026 18:51:28 UTC

libxslt-devel-1.1.39-3.1.ph5.x86_64.rpm | size : 112K , sha256 : f3b633f84f77394d1559347c58c3e610f022dcc2a06d36f8a149ce023c7496b1 , build time : Wed, 10 Jun 2026 18:51:28 UTC
