



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-92-1000

Type            : Security

Severity        : ['Critical', 'Important', 'Moderate', 'Low']

Issue date      : 2026-09-15

Affected Release: 5.0-92

## Details

Updates of ['linux-esx', 'linux', 'c-ares', 'libssh'] packages of Photon OS have been released.
## Affected Packages

### Critical

linux-esx - ['[CVE-2026-74611](https://nvd.nist.gov/vuln/detail/CVE-2026-74611)']

linux - ['[CVE-2026-74611](https://nvd.nist.gov/vuln/detail/CVE-2026-74611)']

### Important

linux-esx - ['[CVE-2026-74605](https://nvd.nist.gov/vuln/detail/CVE-2026-74605)']

linux - ['[CVE-2026-74605](https://nvd.nist.gov/vuln/detail/CVE-2026-74605)']

c-ares - ['[BDSA-2026-22154](https://nvd.nist.gov/vuln/detail/BDSA-2026-22154)']

libssh - ['[CVE-2026-59850](https://nvd.nist.gov/vuln/detail/CVE-2026-59850)', '[CVE-2026-59847](https://nvd.nist.gov/vuln/detail/CVE-2026-59847)', '[CVE-2026-15370](https://nvd.nist.gov/vuln/detail/CVE-2026-15370)', '[CVE-2026-59849](https://nvd.nist.gov/vuln/detail/CVE-2026-59849)']

### Moderate

libssh - ['[CVE-2026-59845](https://nvd.nist.gov/vuln/detail/CVE-2026-59845)', '[CVE-2026-59844](https://nvd.nist.gov/vuln/detail/CVE-2026-59844)', '[CVE-2026-59843](https://nvd.nist.gov/vuln/detail/CVE-2026-59843)', '[CVE-2026-59848](https://nvd.nist.gov/vuln/detail/CVE-2026-59848)', '[CVE-2026-59842](https://nvd.nist.gov/vuln/detail/CVE-2026-59842)']

### Low

libssh - ['[CVE-2026-59846](https://nvd.nist.gov/vuln/detail/CVE-2026-59846)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux-esx', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information

linux-esx-6.12.109-2.ph5.x86_64.rpm | size : 19M , sha256 : 5a90b10884b91f2a2b0ba769c4c224ca192e31c525c1c82da9f3e1f2ae6d019a , build time : Tue, 15 Sep 2026 12:47:11 UTC

linux-esx-devel-6.12.109-2.ph5.x86_64.rpm | size : 13M , sha256 : 5a253af4882c3b23102265ed0f49e287c9caa2da4b0b2e375aa8931f976a8160 , build time : Tue, 15 Sep 2026 12:47:11 UTC

linux-esx-docs-6.12.109-2.ph5.x86_64.rpm | size : 11M , sha256 : 1fc95eae5dba257f035ad3cce02ee25238524d71a71684ecba54c3f890c50667 , build time : Tue, 15 Sep 2026 12:47:11 UTC

linux-6.12.109-2.ph5.x86_64.rpm | size : 52M , sha256 : 80b85cfd7cd091e7070bbbd56d874d4c7b5ce6d88372c9a56ce88b55ceb2e47d , build time : Tue, 15 Sep 2026 12:47:17 UTC

linux-devel-6.12.109-2.ph5.x86_64.rpm | size : 14M , sha256 : 1a4ea75f9f50c6e8292826cf8a077ee9bdfe887933abfc5047ea0f58b974fe47 , build time : Tue, 15 Sep 2026 12:47:17 UTC

linux-docs-6.12.109-2.ph5.x86_64.rpm | size : 11M , sha256 : b3b714b055c18e9e73a277489a3b50905e7a543490ddb37e102581988a463865 , build time : Tue, 15 Sep 2026 12:47:17 UTC

linux-drivers-gpu-6.12.109-2.ph5.x86_64.rpm | size : 7.8M , sha256 : da4439340a1d9471737a7176eabd62ba6572611ed2af297e090d712aac63ae7e , build time : Tue, 15 Sep 2026 12:47:17 UTC

linux-drivers-sound-6.12.109-2.ph5.x86_64.rpm | size : 972K , sha256 : d87dc257f9fe4ad920751076166cccfce6921fd324eb833d1cd56213bb701510 , build time : Tue, 15 Sep 2026 12:47:17 UTC

linux-esx-6.12.109-2.ph5.x86_64.rpm | size : 19M , sha256 : 5a90b10884b91f2a2b0ba769c4c224ca192e31c525c1c82da9f3e1f2ae6d019a , build time : Tue, 15 Sep 2026 12:47:11 UTC

linux-esx-devel-6.12.109-2.ph5.x86_64.rpm | size : 13M , sha256 : 5a253af4882c3b23102265ed0f49e287c9caa2da4b0b2e375aa8931f976a8160 , build time : Tue, 15 Sep 2026 12:47:11 UTC

linux-esx-docs-6.12.109-2.ph5.x86_64.rpm | size : 11M , sha256 : 1fc95eae5dba257f035ad3cce02ee25238524d71a71684ecba54c3f890c50667 , build time : Tue, 15 Sep 2026 12:47:11 UTC

linux-python3-perf-6.12.109-2.ph5.x86_64.rpm | size : 1.7M , sha256 : 48d28bc8498075f381ac6d0371cf5b8ec2a93f7e599cf254aba0ade4ef578673 , build time : Tue, 15 Sep 2026 12:47:17 UTC

linux-tools-6.12.109-2.ph5.x86_64.rpm | size : 2.4M , sha256 : 5f40a5bd8d754a1ddad94962737cddb647d43926c268291122cc3bf27368b923 , build time : Tue, 15 Sep 2026 12:47:17 UTC

c-ares-1.34.8-1.ph5.x86_64.rpm | size : 132K , sha256 : 1c5228e2bef35a5713111be506c51041dac4419f309bb6bfc260e8d534588782 , build time : Tue, 15 Sep 2026 12:46:37 UTC

c-ares-devel-1.34.8-1.ph5.x86_64.rpm | size : 40K , sha256 : 0c0476950669a617fb0c8295340df7b070af99e1be4928f0f40e261daf28fc7b , build time : Tue, 15 Sep 2026 12:46:37 UTC

c-ares-doc-1.34.8-1.ph5.x86_64.rpm | size : 136K , sha256 : 6735fb5397ab4e961531f0be1e672544cd7db3c42c5b96109dc61d1fe6c09737 , build time : Tue, 15 Sep 2026 12:46:37 UTC

libssh-0.11.5-1.ph5.x86_64.rpm | size : 232K , sha256 : 90d18ad434588369a2f8d4198bba7bb4415b99a589d9f8a1f487e3d519dc0112 , build time : Tue, 15 Sep 2026 12:41:24 UTC

libssh-config-0.11.5-1.ph5.noarch.rpm | size : 12K , sha256 : b942d768fed7c11a0e7166a75c94db86fd8293c8be2e423b1a6ab771037a384a , build time : Tue, 15 Sep 2026 12:41:24 UTC

libssh-devel-0.11.5-1.ph5.x86_64.rpm | size : 44K , sha256 : b15a93eff3efdc87902d04d3d5b8eb387d05d153a43d84216acdf4f293628ca0 , build time : Tue, 15 Sep 2026 12:41:24 UTC
