



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-90-1063

Type            : Security

Severity        : ['Critical']

Issue date      : 2026-11-02

Affected Release: 5.0-90

## Details

Updates of ['python3-PyJWT', 'linux', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Critical

python3-PyJWT - ['[CVE-2026-102268](https://nvd.nist.gov/vuln/detail/CVE-2026-102268)', '[CVE-2026-102267](https://nvd.nist.gov/vuln/detail/CVE-2026-102267)']

linux - ['[CVE-2026-89530](https://nvd.nist.gov/vuln/detail/CVE-2026-89530)', '[CVE-2026-74611](https://nvd.nist.gov/vuln/detail/CVE-2026-74611)', '[CVE-2026-89702](https://nvd.nist.gov/vuln/detail/CVE-2026-89702)']

linux-esx - ['[CVE-2026-89530](https://nvd.nist.gov/vuln/detail/CVE-2026-89530)', '[CVE-2026-74611](https://nvd.nist.gov/vuln/detail/CVE-2026-74611)', '[CVE-2026-89702](https://nvd.nist.gov/vuln/detail/CVE-2026-89702)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information

python3-PyJWT-2.8.0-2.2.3.ph5.noarch.rpm | size : 64K , sha256 : 7ac342e0aec35bd599499b94986e070323c450c013e463b483a95131d262ff79 , build time : Mon, 02 Nov 2026 17:42:34 UTC

linux-6.1.190-3.ph5.x86_64.rpm | size : 46M , sha256 : 648912f51d81a929e2636d3083f883db60273f7cfb5b0dd3f21e148a35ade1f5 , build time : Mon, 02 Nov 2026 17:42:58 UTC

linux-devel-6.1.190-3.ph5.x86_64.rpm | size : 13M , sha256 : 2172d34f5394025e8021c64bc738eeb294413fedb8cb50908de76d1e70f9c708 , build time : Mon, 02 Nov 2026 17:42:58 UTC

linux-docs-6.1.190-3.ph5.x86_64.rpm | size : 9.3M , sha256 : 8a3f728f4c4d5d393a8fd5b7a18fff593914fbde8ebcff4626bdaae92e012408 , build time : Mon, 02 Nov 2026 17:42:58 UTC

linux-drivers-gpu-6.1.190-3.ph5.x86_64.rpm | size : 5.2M , sha256 : a79fd1ed2490c3360ff8fc4cfd58e1b06eb7ee5831a1a9e04d36784c93809024 , build time : Mon, 02 Nov 2026 17:42:58 UTC

linux-drivers-sound-6.1.190-3.ph5.x86_64.rpm | size : 1020K , sha256 : 2d49efb54479bb3c56f4c8a87de14cbd0278e3ec81e0b9ac2ad85cca7743ffb8 , build time : Mon, 02 Nov 2026 17:42:58 UTC

linux-esx-6.1.190-3.ph5.x86_64.rpm | size : 17M , sha256 : b2c6e2ed0030e3d4e0b6465be7ef0d278b196801cad7de2297c404a0be4f4a2c , build time : Mon, 02 Nov 2026 17:42:58 UTC

linux-esx-devel-6.1.190-3.ph5.x86_64.rpm | size : 12M , sha256 : 42c7cb331f896068f4eac245c4c9fcf7b1aa8eb2db518bd0eeb275cb7f143c60 , build time : Mon, 02 Nov 2026 17:42:58 UTC

linux-esx-docs-6.1.190-3.ph5.x86_64.rpm | size : 9.3M , sha256 : 2b64eea66f9c8b00082a61e91ccb12ba03ac75f88ff6c2d42505d4af6dba8155 , build time : Mon, 02 Nov 2026 17:42:58 UTC

linux-python3-perf-6.1.190-3.ph5.x86_64.rpm | size : 224K , sha256 : c4d64a122c54a7dc53c3efb72f990fc68a4d8cbc10e33dd5471c0a0ebd6f6886 , build time : Mon, 02 Nov 2026 17:42:58 UTC

linux-rt-6.1.190-3.ph5.x86_64.rpm | size : 33M , sha256 : ab8afd49ab095ea0760b8617b1d698dcb0f51d564d89c19e7169beaf996cbae2 , build time : Mon, 02 Nov 2026 17:43:03 UTC

linux-rt-devel-6.1.190-3.ph5.x86_64.rpm | size : 12M , sha256 : 78ef79c33b38d12a704dab965f2fa38242cc6e99f6d00615e5b811d5859b745b , build time : Mon, 02 Nov 2026 17:43:03 UTC

linux-rt-docs-6.1.190-3.ph5.x86_64.rpm | size : 9.3M , sha256 : c8c7689df849d390c15da647560592c6cab76d14061c899586d8ce405d41b86f , build time : Mon, 02 Nov 2026 17:43:03 UTC

linux-rt-stalld-ebpf-plugin-6.1.190-3.ph5.x86_64.rpm | size : 84K , sha256 : d310efe5db7d8fd6fd71d6191d2d90b83dcef729e71f2ccca056ba7183d6998b , build time : Mon, 02 Nov 2026 17:43:03 UTC

linux-tools-6.1.190-3.ph5.x86_64.rpm | size : 2.1M , sha256 : b85d1228b885a68aaec38f074bef73de1b802ccda8b80c0340bee3480754996f , build time : Mon, 02 Nov 2026 17:42:58 UTC

linux-esx-6.1.190-3.ph5.x86_64.rpm | size : 17M , sha256 : b2c6e2ed0030e3d4e0b6465be7ef0d278b196801cad7de2297c404a0be4f4a2c , build time : Mon, 02 Nov 2026 17:42:58 UTC

linux-esx-devel-6.1.190-3.ph5.x86_64.rpm | size : 12M , sha256 : 42c7cb331f896068f4eac245c4c9fcf7b1aa8eb2db518bd0eeb275cb7f143c60 , build time : Mon, 02 Nov 2026 17:42:58 UTC

linux-esx-docs-6.1.190-3.ph5.x86_64.rpm | size : 9.3M , sha256 : 2b64eea66f9c8b00082a61e91ccb12ba03ac75f88ff6c2d42505d4af6dba8155 , build time : Mon, 02 Nov 2026 17:42:58 UTC
