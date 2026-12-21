



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-92-0992

Type            : Security

Severity        : ['Critical', 'Important']

Issue date      : 2026-09-08

Affected Release: 5.0-92

## Details

Updates of ['glibc', 'linux', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Critical

linux - ['[CVE-2026-64160](https://nvd.nist.gov/vuln/detail/CVE-2026-64160)']

linux-esx - ['[CVE-2026-64160](https://nvd.nist.gov/vuln/detail/CVE-2026-64160)']

### Important

glibc - ['[CVE-2026-4437](https://nvd.nist.gov/vuln/detail/CVE-2026-4437)']

linux - ['[CVE-2026-63853](https://nvd.nist.gov/vuln/detail/CVE-2026-63853)', '[CVE-2026-63879](https://nvd.nist.gov/vuln/detail/CVE-2026-63879)', '[CVE-2026-64036](https://nvd.nist.gov/vuln/detail/CVE-2026-64036)', '[CVE-2026-64078](https://nvd.nist.gov/vuln/detail/CVE-2026-64078)']

linux-esx - ['[CVE-2026-64036](https://nvd.nist.gov/vuln/detail/CVE-2026-64036)', '[CVE-2026-64078](https://nvd.nist.gov/vuln/detail/CVE-2026-64078)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['glibc', 'linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information

glibc-2.43-7.ph5.x86_64.rpm | size : 1.9M , sha256 : 0ae588f0f58d28dea66a7c560039c1f1b938e82e725165647489045fb7e663c7 , build time : Tue, 08 Sep 2026 20:51:04 UTC

glibc-devel-2.43-7.ph5.x86_64.rpm | size : 2.2M , sha256 : 17a9a4c054a3c01b82a9a4e2618ea1b484fd982b6e55e1dc6447fa1be3d82915 , build time : Tue, 08 Sep 2026 20:51:04 UTC

glibc-i18n-2.43-7.ph5.x86_64.rpm | size : 3.3M , sha256 : 0f53183bfaaa58fcb5532db2632dbfa1d756b4d986496894c3a713f0add18ec1 , build time : Tue, 08 Sep 2026 20:51:04 UTC

glibc-iconv-2.43-7.ph5.x86_64.rpm | size : 1.6M , sha256 : 4c7c4beb20ece55513e05eeeb8db29525d9e845b01ae0ec6fa6e2b18708a96e5 , build time : Tue, 08 Sep 2026 20:51:04 UTC

glibc-lang-2.43-7.ph5.x86_64.rpm | size : 788K , sha256 : d49a64a01c225f1de2dac484499d0f7e05e3f54ba4a303a9df62ead92e6fce74 , build time : Tue, 08 Sep 2026 20:51:04 UTC

glibc-libs-2.43-7.ph5.x86_64.rpm | size : 1.8M , sha256 : 6c64fc4088831c558135eb6b9530c7037a3ff5f02664a5376c3ae1fe977a306c , build time : Tue, 08 Sep 2026 20:51:04 UTC

glibc-nscd-2.43-7.ph5.x86_64.rpm | size : 72K , sha256 : cb35a97261d9a275c819aa697547a3b08695acefdf154c6697f6ecb8297111c8 , build time : Tue, 08 Sep 2026 20:51:04 UTC

glibc-tools-2.43-7.ph5.x86_64.rpm | size : 332K , sha256 : bafd88fe9a604e3a7e694554deeceba8c09d0cf3438270bab0ff707cff9b8594 , build time : Tue, 08 Sep 2026 20:51:04 UTC

linux-6.12.107-8.ph5.x86_64.rpm | size : 52M , sha256 : 341cac72c92397e2cb27b5131cd0ba8d0e20791c7edaa48e294917fe8008d885 , build time : Tue, 08 Sep 2026 20:56:06 UTC

linux-devel-6.12.107-8.ph5.x86_64.rpm | size : 14M , sha256 : dc0dda6028c4682a9f42d0f8d0d972e3983b856b77d2994cd0fe3645d915e2be , build time : Tue, 08 Sep 2026 20:56:06 UTC

linux-docs-6.12.107-8.ph5.x86_64.rpm | size : 11M , sha256 : 3a1518605e1587f58a7aab8ee42847fcc7aff137acd2728e7b3e15b13739cb4c , build time : Tue, 08 Sep 2026 20:56:06 UTC

linux-drivers-gpu-6.12.107-8.ph5.x86_64.rpm | size : 7.8M , sha256 : ff7dcabdb9d7f5d3af447708053a102560d600d404dd89d966e775880dafe145 , build time : Tue, 08 Sep 2026 20:56:06 UTC

linux-drivers-sound-6.12.107-8.ph5.x86_64.rpm | size : 972K , sha256 : 0abc85f98cabb42161d5216901deaad394df747ca1cf73fb6769ac7eb83de684 , build time : Tue, 08 Sep 2026 20:56:06 UTC

linux-esx-6.12.107-8.ph5.x86_64.rpm | size : 19M , sha256 : 6b521c70124faddb40d2c3582389b6d14f0117780e0b83727e51fe71ae1bc19e , build time : Tue, 08 Sep 2026 20:56:05 UTC

linux-esx-devel-6.12.107-8.ph5.x86_64.rpm | size : 13M , sha256 : 8f08b3a39ff1fcf09918d9bcf8a297fb872b7e2b621a533e1b459b4da465b221 , build time : Tue, 08 Sep 2026 20:56:05 UTC

linux-esx-docs-6.12.107-8.ph5.x86_64.rpm | size : 11M , sha256 : 347f9b583048576a56c983ddf446c60a783ab5725244dbde5b55ab789e5f52f0 , build time : Tue, 08 Sep 2026 20:56:05 UTC

linux-python3-perf-6.12.107-8.ph5.x86_64.rpm | size : 1.7M , sha256 : bbc9097ca594256dc39bb3fa3e6ecadb20c4030f3ca679e965d67c65c50b2ea4 , build time : Tue, 08 Sep 2026 20:56:06 UTC

linux-tools-6.12.107-8.ph5.x86_64.rpm | size : 2.4M , sha256 : 2657bce2f705e3dbcb73a0f0ec25ce19203eb64b70cafe238e6e820821e26198 , build time : Tue, 08 Sep 2026 20:56:06 UTC
