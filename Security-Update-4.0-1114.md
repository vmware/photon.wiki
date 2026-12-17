



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-4.0-1114

Type            : Security

Severity        : ['Critical', 'Important']

Issue date      : 2026-11-26

Affected Release: 4.0

## Details

Updates of ['linux', 'rubygem-fluentd'] packages of Photon OS have been released.
## Affected Packages

### Critical

linux - ['[CVE-2026-74406](https://nvd.nist.gov/vuln/detail/CVE-2026-74406)', '[CVE-2026-89633](https://nvd.nist.gov/vuln/detail/CVE-2026-89633)', '[CVE-2026-98549](https://nvd.nist.gov/vuln/detail/CVE-2026-98549)', '[CVE-2026-98490](https://nvd.nist.gov/vuln/detail/CVE-2026-98490)', '[CVE-2026-98805](https://nvd.nist.gov/vuln/detail/CVE-2026-98805)', '[CVE-2026-89672](https://nvd.nist.gov/vuln/detail/CVE-2026-89672)', '[CVE-2026-99153](https://nvd.nist.gov/vuln/detail/CVE-2026-99153)']

rubygem-fluentd - ['[CVE-2026-44024](https://nvd.nist.gov/vuln/detail/CVE-2026-44024)']

### Important

linux - ['[CVE-2025-71089](https://nvd.nist.gov/vuln/detail/CVE-2025-71089)', '[CVE-2026-23227](https://nvd.nist.gov/vuln/detail/CVE-2026-23227)', '[CVE-2026-89480](https://nvd.nist.gov/vuln/detail/CVE-2026-89480)', '[CVE-2026-99059](https://nvd.nist.gov/vuln/detail/CVE-2026-99059)', '[CVE-2026-89685](https://nvd.nist.gov/vuln/detail/CVE-2026-89685)', '[CVE-2026-46265](https://nvd.nist.gov/vuln/detail/CVE-2026-46265)', '[CVE-2026-23272](https://nvd.nist.gov/vuln/detail/CVE-2026-23272)', '[CVE-2026-80590](https://nvd.nist.gov/vuln/detail/CVE-2026-80590)', '[CVE-2026-98698](https://nvd.nist.gov/vuln/detail/CVE-2026-98698)', '[CVE-2026-98735](https://nvd.nist.gov/vuln/detail/CVE-2026-98735)', '[CVE-2022-49961](https://nvd.nist.gov/vuln/detail/CVE-2022-49961)', '[CVE-2026-90093](https://nvd.nist.gov/vuln/detail/CVE-2026-90093)', '[CVE-2026-98704](https://nvd.nist.gov/vuln/detail/CVE-2026-98704)', '[CVE-2026-93231](https://nvd.nist.gov/vuln/detail/CVE-2026-93231)', '[CVE-2026-99152](https://nvd.nist.gov/vuln/detail/CVE-2026-99152)', '[CVE-2026-99246](https://nvd.nist.gov/vuln/detail/CVE-2026-99246)', '[CVE-2024-26589](https://nvd.nist.gov/vuln/detail/CVE-2024-26589)', '[CVE-2026-64444](https://nvd.nist.gov/vuln/detail/CVE-2026-64444)', '[CVE-2026-98726](https://nvd.nist.gov/vuln/detail/CVE-2026-98726)', '[CVE-2026-64015](https://nvd.nist.gov/vuln/detail/CVE-2026-64015)', '[CVE-2026-31602](https://nvd.nist.gov/vuln/detail/CVE-2026-31602)', '[CVE-2026-98493](https://nvd.nist.gov/vuln/detail/CVE-2026-98493)', '[CVE-2026-89693](https://nvd.nist.gov/vuln/detail/CVE-2026-89693)', '[CVE-2026-97908](https://nvd.nist.gov/vuln/detail/CVE-2026-97908)', '[CVE-2026-98823](https://nvd.nist.gov/vuln/detail/CVE-2026-98823)', '[CVE-2026-80851](https://nvd.nist.gov/vuln/detail/CVE-2026-80851)', '[CVE-2026-98687](https://nvd.nist.gov/vuln/detail/CVE-2026-98687)', '[CVE-2026-31419](https://nvd.nist.gov/vuln/detail/CVE-2026-31419)', '[BDSA-2026-37141](https://nvd.nist.gov/vuln/detail/BDSA-2026-37141)', '[CVE-2022-49622](https://nvd.nist.gov/vuln/detail/CVE-2022-49622)', '[CVE-2026-98846](https://nvd.nist.gov/vuln/detail/CVE-2026-98846)', '[CVE-2026-98857](https://nvd.nist.gov/vuln/detail/CVE-2026-98857)', '[CVE-2026-98766](https://nvd.nist.gov/vuln/detail/CVE-2026-98766)', '[CVE-2026-98981](https://nvd.nist.gov/vuln/detail/CVE-2026-98981)', '[CVE-2023-53111](https://nvd.nist.gov/vuln/detail/CVE-2023-53111)', '[CVE-2026-23392](https://nvd.nist.gov/vuln/detail/CVE-2026-23392)', '[CVE-2026-98794](https://nvd.nist.gov/vuln/detail/CVE-2026-98794)', '[BDSA-2026-36337](https://nvd.nist.gov/vuln/detail/BDSA-2026-36337)', '[CVE-2026-99082](https://nvd.nist.gov/vuln/detail/CVE-2026-99082)', '[CVE-2026-89539](https://nvd.nist.gov/vuln/detail/CVE-2026-89539)', '[CVE-2026-89761](https://nvd.nist.gov/vuln/detail/CVE-2026-89761)', '[CVE-2022-33741](https://nvd.nist.gov/vuln/detail/CVE-2022-33741)', '[CVE-2026-31598](https://nvd.nist.gov/vuln/detail/CVE-2026-31598)', '[CVE-2026-89544](https://nvd.nist.gov/vuln/detail/CVE-2026-89544)']

rubygem-fluentd - ['[CVE-2026-44025](https://nvd.nist.gov/vuln/detail/CVE-2026-44025)', '[CVE-2026-44161](https://nvd.nist.gov/vuln/detail/CVE-2026-44161)', '[CVE-2026-44160](https://nvd.nist.gov/vuln/detail/CVE-2026-44160)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information

linux-5.10.274-1.ph4.x86_64.rpm | size : 32M , sha256 : e741374e6d90873d551031f2a0c8edb18887449381d9406c62271e9acc9d133d , build time : Thu, 26 Nov 2026 11:51:04 UTC

linux-devel-5.10.274-1.ph4.x86_64.rpm | size : 12M , sha256 : a4e6e94a499044426e59939c285ef62663da84cd9e076d38f8d56cc0d52cd8ed , build time : Thu, 26 Nov 2026 10:55:58 UTC

linux-docs-5.10.274-1.ph4.x86_64.rpm | size : 7.9M , sha256 : 0076c51e785b8475f2b93fa8c56304a93249ef2b5e257dccdb6d3304837155a6 , build time : Thu, 26 Nov 2026 10:55:58 UTC

linux-drivers-gpu-5.10.274-1.ph4.x86_64.rpm | size : 3.8M , sha256 : 554149fb8cb2d21b9080043dd848415f3ccd2cb78f94de5a3d43dc2ebc88cabc , build time : Thu, 26 Nov 2026 10:55:58 UTC

linux-drivers-intel-sgx-5.10.274-1.ph4.x86_64.rpm | size : 80K , sha256 : 481cf3c1c40e47fbfe58a4007e3f8412a2a94ae20129fee71e432507383a5928 , build time : Thu, 26 Nov 2026 10:55:58 UTC

linux-drivers-sound-5.10.274-1.ph4.x86_64.rpm | size : 684K , sha256 : 6dfec716417370758801c2cff1c80f73b6ced448a3e760527e5e588fb5aefb79 , build time : Thu, 26 Nov 2026 10:55:58 UTC

linux-esx-5.10.274-1.ph4.x86_64.rpm | size : 14M , sha256 : ad9b2799da3b7c7c8726ae786ced5b91a2301f11e7b3a42109f7d5c6dd68c0ea , build time : Thu, 26 Nov 2026 11:50:49 UTC

linux-esx-devel-5.10.274-1.ph4.x86_64.rpm | size : 11M , sha256 : 0365641aa39055883e381b5cb77100fbfc35a5adc71d0d4c82071e371ba39e94 , build time : Thu, 26 Nov 2026 10:55:57 UTC

linux-esx-docs-5.10.274-1.ph4.x86_64.rpm | size : 7.9M , sha256 : 31829a68f8012e115cf89e7e2b1d2ba968b09cb69f910bf56722f7f2bf43e457 , build time : Thu, 26 Nov 2026 10:55:57 UTC

linux-oprofile-5.10.274-1.ph4.x86_64.rpm | size : 84K , sha256 : e4d7ed9b4ef5ced4714465c296dbf541d2d9bd1aaa7bac28f6371d8ed9b05741 , build time : Thu, 26 Nov 2026 10:55:58 UTC

linux-python3-perf-5.10.274-1.ph4.x86_64.rpm | size : 192K , sha256 : b8fb2fde6d09c275c1b57810697f1b9ba10737eea42a722cdad0f3886ebe8662 , build time : Thu, 26 Nov 2026 10:55:58 UTC

linux-secure-5.10.274-1.ph4.x86_64.rpm | size : 26M , sha256 : 9333459aab9edb126675014216244ef9396ff9442fbffcbbba0d12dfccfe50c6 , build time : Thu, 26 Nov 2026 11:51:17 UTC

linux-secure-devel-5.10.274-1.ph4.x86_64.rpm | size : 12M , sha256 : 74a4617ef421be1ad1c021ca72f781c7409db80074a9006632cee867432ed8fa , build time : Thu, 26 Nov 2026 10:55:56 UTC

linux-secure-docs-5.10.274-1.ph4.x86_64.rpm | size : 7.9M , sha256 : b1a8c929d663f4408545695e42c39d3ad71abeb102677547bd71ab65e861f8a8 , build time : Thu, 26 Nov 2026 10:55:56 UTC

linux-tools-5.10.274-1.ph4.x86_64.rpm | size : 1.7M , sha256 : 64924a9652e2dba6a604792449e095a375b69ed9c1fa941505aee3d33b8ef989 , build time : Thu, 26 Nov 2026 10:55:58 UTC

rubygem-fluentd-1.15.3-5.ph4.noarch.rpm | size : 2.2M , sha256 : 422f38bc79f96668a69d363626bddea11cda854e349895a273565dfb136cec5a , build time : Thu, 26 Nov 2026 10:55:53 UTC
