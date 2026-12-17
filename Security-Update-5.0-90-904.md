



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-90-0904

Type            : Security

Severity        : ['Critical', 'Important']

Issue date      : 2026-06-27

Affected Release: 5.0-90

## Details

Updates of ['linux-esx', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Critical

linux-esx - ['[CVE-2026-46195](https://nvd.nist.gov/vuln/detail/CVE-2026-46195)']

linux - ['[CVE-2026-46195](https://nvd.nist.gov/vuln/detail/CVE-2026-46195)']

### Important

linux-esx - ['[CVE-2026-31715](https://nvd.nist.gov/vuln/detail/CVE-2026-31715)', '[CVE-2026-43116](https://nvd.nist.gov/vuln/detail/CVE-2026-43116)', '[CVE-2026-43303](https://nvd.nist.gov/vuln/detail/CVE-2026-43303)', '[CVE-2026-46191](https://nvd.nist.gov/vuln/detail/CVE-2026-46191)', '[CVE-2026-46208](https://nvd.nist.gov/vuln/detail/CVE-2026-46208)', '[CVE-2026-46180](https://nvd.nist.gov/vuln/detail/CVE-2026-46180)', '[CVE-2026-31709](https://nvd.nist.gov/vuln/detail/CVE-2026-31709)', '[CVE-2026-46052](https://nvd.nist.gov/vuln/detail/CVE-2026-46052)', '[CVE-2026-45996](https://nvd.nist.gov/vuln/detail/CVE-2026-45996)', '[CVE-2026-31700](https://nvd.nist.gov/vuln/detail/CVE-2026-31700)', '[CVE-2026-31712](https://nvd.nist.gov/vuln/detail/CVE-2026-31712)', '[CVE-2026-46110](https://nvd.nist.gov/vuln/detail/CVE-2026-46110)', '[CVE-2026-45999](https://nvd.nist.gov/vuln/detail/CVE-2026-45999)', '[CVE-2026-45991](https://nvd.nist.gov/vuln/detail/CVE-2026-45991)', '[CVE-2026-46190](https://nvd.nist.gov/vuln/detail/CVE-2026-46190)', '[CVE-2026-46125](https://nvd.nist.gov/vuln/detail/CVE-2026-46125)']

linux - ['[CVE-2026-31715](https://nvd.nist.gov/vuln/detail/CVE-2026-31715)', '[CVE-2026-43116](https://nvd.nist.gov/vuln/detail/CVE-2026-43116)', '[CVE-2026-43303](https://nvd.nist.gov/vuln/detail/CVE-2026-43303)', '[CVE-2026-46191](https://nvd.nist.gov/vuln/detail/CVE-2026-46191)', '[CVE-2026-46208](https://nvd.nist.gov/vuln/detail/CVE-2026-46208)', '[CVE-2026-46180](https://nvd.nist.gov/vuln/detail/CVE-2026-46180)', '[CVE-2026-31709](https://nvd.nist.gov/vuln/detail/CVE-2026-31709)', '[CVE-2026-46052](https://nvd.nist.gov/vuln/detail/CVE-2026-46052)', '[CVE-2026-45996](https://nvd.nist.gov/vuln/detail/CVE-2026-45996)', '[CVE-2026-31700](https://nvd.nist.gov/vuln/detail/CVE-2026-31700)', '[CVE-2026-31712](https://nvd.nist.gov/vuln/detail/CVE-2026-31712)', '[CVE-2026-45999](https://nvd.nist.gov/vuln/detail/CVE-2026-45999)', '[CVE-2026-45991](https://nvd.nist.gov/vuln/detail/CVE-2026-45991)', '[CVE-2026-46190](https://nvd.nist.gov/vuln/detail/CVE-2026-46190)', '[CVE-2026-46125](https://nvd.nist.gov/vuln/detail/CVE-2026-46125)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux-esx', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information

linux-esx-6.1.176-1.ph5.x86_64.rpm | size : 17M , sha256 : 6cf89bee76f459c2ed279d99aee635a54d7513dfa92d53751a6becd60e63848d , build time : Sat, 27 Jun 2026 12:48:36 UTC

linux-esx-devel-6.1.176-1.ph5.x86_64.rpm | size : 12M , sha256 : 81b8f846e970d2c71f3d4a1129095d94af363a55108732e29b5dd90a0e5bf689 , build time : Sat, 27 Jun 2026 12:48:36 UTC

linux-esx-docs-6.1.176-1.ph5.x86_64.rpm | size : 9.3M , sha256 : a375e2fcc6ca142612f1c7e28833138d6b2e20924885b874f15b12d7f3e07135 , build time : Sat, 27 Jun 2026 12:48:36 UTC

linux-6.1.176-1.ph5.x86_64.rpm | size : 46M , sha256 : f1cbfde6108f4e8a884427f09d92eaf9162286ee1e399cf75dc02f2f7b858f2d , build time : Sat, 27 Jun 2026 12:48:22 UTC

linux-devel-6.1.176-1.ph5.x86_64.rpm | size : 13M , sha256 : c5adcfcbb17096ba53acd56dacd194665892ca702a90892d6a9f1fc967df8b67 , build time : Sat, 27 Jun 2026 12:48:22 UTC

linux-docs-6.1.176-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 04fe1ef273657122203a9e52da8153c7c146757e5c3a33d565a59ef8eea553d8 , build time : Sat, 27 Jun 2026 12:48:22 UTC

linux-drivers-gpu-6.1.176-1.ph5.x86_64.rpm | size : 5.2M , sha256 : 43f6650a527a160edb54b00e783a35f2d1968ee24d8bed76dff317c07c753d17 , build time : Sat, 27 Jun 2026 12:48:22 UTC

linux-drivers-sound-6.1.176-1.ph5.x86_64.rpm | size : 1016K , sha256 : c6d27a3d9d809bf9580bb777a37fcdb83230a6c6aa4907600303079d38c48eed , build time : Sat, 27 Jun 2026 12:48:22 UTC

linux-esx-6.1.176-1.ph5.x86_64.rpm | size : 17M , sha256 : 6cf89bee76f459c2ed279d99aee635a54d7513dfa92d53751a6becd60e63848d , build time : Sat, 27 Jun 2026 12:48:36 UTC

linux-esx-devel-6.1.176-1.ph5.x86_64.rpm | size : 12M , sha256 : 81b8f846e970d2c71f3d4a1129095d94af363a55108732e29b5dd90a0e5bf689 , build time : Sat, 27 Jun 2026 12:48:36 UTC

linux-esx-docs-6.1.176-1.ph5.x86_64.rpm | size : 9.3M , sha256 : a375e2fcc6ca142612f1c7e28833138d6b2e20924885b874f15b12d7f3e07135 , build time : Sat, 27 Jun 2026 12:48:36 UTC

linux-python3-perf-6.1.176-1.ph5.x86_64.rpm | size : 164K , sha256 : efedf8e8fd0e4a5d466f835253ab242d88c997e8d7289af743774eec7be4883a , build time : Sat, 27 Jun 2026 14:10:17 UTC

linux-tools-6.1.176-1.ph5.x86_64.rpm | size : 2.1M , sha256 : 2866de27df92f5677ec7a878ef375d72e505baa7970267766701f743e12ddc98 , build time : Sat, 27 Jun 2026 14:10:17 UTC

linux-rt-6.1.176-1.ph5.x86_64.rpm | size : 33M , sha256 : f0b63bed59d68d8f01614cc6098a3665e569854aa2b38836dbed5b5e9265cfca , build time : Sat, 27 Jun 2026 12:48:35 UTC

linux-rt-devel-6.1.176-1.ph5.x86_64.rpm | size : 12M , sha256 : 0ba83cd1b1ebcc1253bf1ca2d2327cf0d1e4674abcc4602c9be52a23e0bd893d , build time : Sat, 27 Jun 2026 12:48:35 UTC

linux-rt-docs-6.1.176-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 3f80ed181acc64ae9af77bbc217b6fd8a566e1bba55329004daace6f3f9687bd , build time : Sat, 27 Jun 2026 12:48:35 UTC

linux-rt-stalld-ebpf-plugin-6.1.176-1.ph5.x86_64.rpm | size : 84K , sha256 : 1e3c3679d7d1394b348b45231d8ed69861b517a3c3965247dae909449e3b7e3e , build time : Sat, 27 Jun 2026 12:48:35 UTC
