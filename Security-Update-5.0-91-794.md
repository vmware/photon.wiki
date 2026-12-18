



# Important Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-91-0794

Type            : Security

Severity        : ['Important', 'Moderate']

Issue date      : 2026-03-24

Affected Release: 5.0-91

## Details

Updates of ['libtiff', 'coredns', 'linux', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Important

libtiff - ['[CVE-2025-61144](https://nvd.nist.gov/vuln/detail/CVE-2025-61144)']

coredns - ['[CVE-2026-26018](https://nvd.nist.gov/vuln/detail/CVE-2026-26018)']

linux - ['[CVE-2026-23242](https://nvd.nist.gov/vuln/detail/CVE-2026-23242)', '[CVE-2026-23273](https://nvd.nist.gov/vuln/detail/CVE-2026-23273)', '[CVE-2026-23243](https://nvd.nist.gov/vuln/detail/CVE-2026-23243)', '[CVE-2026-23231](https://nvd.nist.gov/vuln/detail/CVE-2026-23231)']

linux-esx - ['[CVE-2026-23242](https://nvd.nist.gov/vuln/detail/CVE-2026-23242)', '[CVE-2026-23273](https://nvd.nist.gov/vuln/detail/CVE-2026-23273)', '[CVE-2026-23243](https://nvd.nist.gov/vuln/detail/CVE-2026-23243)', '[CVE-2026-23231](https://nvd.nist.gov/vuln/detail/CVE-2026-23231)']

### Moderate

coredns - ['[CVE-2026-26017](https://nvd.nist.gov/vuln/detail/CVE-2026-26017)']

linux - ['[CVE-2025-71265](https://nvd.nist.gov/vuln/detail/CVE-2025-71265)', '[CVE-2025-71239](https://nvd.nist.gov/vuln/detail/CVE-2025-71239)', '[CVE-2025-71267](https://nvd.nist.gov/vuln/detail/CVE-2025-71267)', '[CVE-2025-71266](https://nvd.nist.gov/vuln/detail/CVE-2025-71266)', '[CVE-2026-23241](https://nvd.nist.gov/vuln/detail/CVE-2026-23241)']

linux-esx - ['[CVE-2025-71265](https://nvd.nist.gov/vuln/detail/CVE-2025-71265)', '[CVE-2025-71239](https://nvd.nist.gov/vuln/detail/CVE-2025-71239)', '[CVE-2025-71267](https://nvd.nist.gov/vuln/detail/CVE-2025-71267)', '[CVE-2025-71266](https://nvd.nist.gov/vuln/detail/CVE-2025-71266)', '[CVE-2026-23241](https://nvd.nist.gov/vuln/detail/CVE-2026-23241)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information

libtiff-4.5.1-12.ph5.x86_64.rpm | size : 384K , sha256 : d4b6bd488f327da3a6cef9179e9901d5a71fd78ae84e34439da31b95e69e4cf6 , build time : Tue, 24 Mar 2026 13:15:30 UTC

libtiff-devel-4.5.1-12.ph5.x86_64.rpm | size : 856K , sha256 : 1dc0567cd1f2151fd0e704854b795f297075ad65b129dbee4b25c405c77882e6 , build time : Tue, 24 Mar 2026 13:15:30 UTC

coredns-1.11.1-16.ph5.x86_64.rpm | size : 13M , sha256 : 36c33602d051fe2040ef32a90fc2274a9d0a17cd502f68d62ee7110d55e817cb , build time : Tue, 24 Mar 2026 13:15:57 UTC

linux-6.1.166-1.ph5.x86_64.rpm | size : 46M , sha256 : 2ce26ae150583aa118e33c5649ed9050405f18662fc2629483205456729dbe46 , build time : Tue, 24 Mar 2026 13:16:09 UTC

linux-devel-6.1.166-1.ph5.x86_64.rpm | size : 13M , sha256 : bd42ff2bbc65df28c7c73b6e64113bc980b496ac62ebfda134d50b9e7ac325aa , build time : Tue, 24 Mar 2026 13:16:09 UTC

linux-docs-6.1.166-1.ph5.x86_64.rpm | size : 9.3M , sha256 : d54d334daf23b52dda8ec382be5213a30a0d787d97c5e100df88834691a78a45 , build time : Tue, 24 Mar 2026 13:16:09 UTC

linux-drivers-gpu-6.1.166-1.ph5.x86_64.rpm | size : 5.2M , sha256 : 870bdc5a25544a24c52e30f7dbb19f89195f752905a2c32c430ff809fe4a2192 , build time : Tue, 24 Mar 2026 13:16:09 UTC

linux-drivers-sound-6.1.166-1.ph5.x86_64.rpm | size : 1016K , sha256 : 74329cd7083cedbb63d1ac25c3a0a4fa6b43497c1207ac6931811b01143ceba0 , build time : Tue, 24 Mar 2026 13:16:09 UTC

linux-esx-6.1.166-1.ph5.x86_64.rpm | size : 17M , sha256 : 27a7d0fb2e3b916d7aa7cdd676200af72e7f5fdd4e2115bcdcc3c250af4cf15b , build time : Tue, 24 Mar 2026 13:16:10 UTC

linux-esx-devel-6.1.166-1.ph5.x86_64.rpm | size : 12M , sha256 : e711bfab2f10f4b080b1a97b175b0373b4b538cdcc0b8c0013566d7bd4cc415a , build time : Tue, 24 Mar 2026 13:16:10 UTC

linux-esx-docs-6.1.166-1.ph5.x86_64.rpm | size : 9.3M , sha256 : d26daafbaa00b76e3d8c43e87a78f2014c820f2b11653592562b6aeffa40121a , build time : Tue, 24 Mar 2026 13:16:10 UTC

linux-python3-perf-6.1.166-1.ph5.x86_64.rpm | size : 220K , sha256 : f340e543f5affe14429a38904160eabdba21938594fa87022eec8fce17464ab7 , build time : Tue, 24 Mar 2026 13:16:09 UTC

linux-rt-6.1.166-1.ph5.x86_64.rpm | size : 33M , sha256 : 4bb8649009c7e5c0ecc0301729b3382b89639141409292cc67cc5cc9bd8c8545 , build time : Tue, 24 Mar 2026 13:16:16 UTC

linux-rt-devel-6.1.166-1.ph5.x86_64.rpm | size : 12M , sha256 : 5062430b8dd33e636f7b679301727279de084fecf700d45f12c2f902aadca3e7 , build time : Tue, 24 Mar 2026 13:16:16 UTC

linux-rt-docs-6.1.166-1.ph5.x86_64.rpm | size : 9.3M , sha256 : d8d9b53ea373828d2d2775fb419c4e26b4c0598e0aee16e87e3fc9c6a468af9f , build time : Tue, 24 Mar 2026 13:16:16 UTC

linux-rt-stalld-ebpf-plugin-6.1.166-1.ph5.x86_64.rpm | size : 80K , sha256 : 63da08932f2dd17a079cc80e9bd1103fa4f0ccaf002f95f4becd6a11430b6ff5 , build time : Tue, 24 Mar 2026 13:16:16 UTC

linux-tools-6.1.166-1.ph5.x86_64.rpm | size : 2.1M , sha256 : 1c8aceb4eacef21c7e26d7ac8450044de424087d1644ff88ee9b76c8f5f5c391 , build time : Tue, 24 Mar 2026 13:16:09 UTC

linux-esx-6.1.166-1.ph5.x86_64.rpm | size : 17M , sha256 : 27a7d0fb2e3b916d7aa7cdd676200af72e7f5fdd4e2115bcdcc3c250af4cf15b , build time : Tue, 24 Mar 2026 13:16:10 UTC

linux-esx-devel-6.1.166-1.ph5.x86_64.rpm | size : 12M , sha256 : e711bfab2f10f4b080b1a97b175b0373b4b538cdcc0b8c0013566d7bd4cc415a , build time : Tue, 24 Mar 2026 13:16:10 UTC

linux-esx-docs-6.1.166-1.ph5.x86_64.rpm | size : 9.3M , sha256 : d26daafbaa00b76e3d8c43e87a78f2014c820f2b11653592562b6aeffa40121a , build time : Tue, 24 Mar 2026 13:16:10 UTC
