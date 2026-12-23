



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-92-0976

Type            : Security

Severity        : ['Critical', 'Important', 'Moderate', 'Low']

Issue date      : 2026-08-31

Affected Release: 5.0-92

## Details

Updates of ['linux', 'linux-esx', 'python3-PyJWT'] packages of Photon OS have been released.
## Affected Packages

### Critical

linux - ['[CVE-2026-68082](https://nvd.nist.gov/vuln/detail/CVE-2026-68082)']

linux-esx - ['[CVE-2026-68082](https://nvd.nist.gov/vuln/detail/CVE-2026-68082)']

### Important

python3-PyJWT - ['[CVE-2025-45768](https://nvd.nist.gov/vuln/detail/CVE-2025-45768)', '[CVE-2026-32597](https://nvd.nist.gov/vuln/detail/CVE-2026-32597)', '[CVE-2026-48526](https://nvd.nist.gov/vuln/detail/CVE-2026-48526)']

### Moderate

python3-PyJWT - ['[CVE-2026-48522](https://nvd.nist.gov/vuln/detail/CVE-2026-48522)', '[CVE-2026-48525](https://nvd.nist.gov/vuln/detail/CVE-2026-48525)']

### Low

python3-PyJWT - ['[CVE-2026-48524](https://nvd.nist.gov/vuln/detail/CVE-2026-48524)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information

bpftool-6.12.103-10.ph5.x86_64.rpm | size : 360K , sha256 : d4c6a38d19010c7e5389927cadbc8509c28323ca3210a960d8e3ce8f51a8274e , build time : Mon, 31 Aug 2026 10:05:08 UTC

linux-6.12.103-10.ph5.x86_64.rpm | size : 52M , sha256 : db5b13fa5fe69f8015d1058ee3569d695562d160a8b7a6be46f53772d9540ec4 , build time : Mon, 31 Aug 2026 10:05:08 UTC

linux-devel-6.12.103-10.ph5.x86_64.rpm | size : 14M , sha256 : a34eae6d8e3e763e093dce4cc985beac30bc8dd9604453cfdb1eb98a0d5537ba , build time : Mon, 31 Aug 2026 10:05:08 UTC

linux-docs-6.12.103-10.ph5.x86_64.rpm | size : 11M , sha256 : bd8754b6c69bdcea80357449f4d7e9e974cb84fffb0acd35c40f8d0174569086 , build time : Mon, 31 Aug 2026 10:05:08 UTC

linux-drivers-gpu-6.12.103-10.ph5.x86_64.rpm | size : 7.7M , sha256 : d6c18da4858367c9d813432d3c34ab1209caf48acdd1900bf5ddcb678c7e21be , build time : Mon, 31 Aug 2026 10:05:08 UTC

linux-drivers-sound-6.12.103-10.ph5.x86_64.rpm | size : 972K , sha256 : 47882330b74720bdd772303ae48e70c0fbebeb1322b1c86fe0ccd9c39d837a51 , build time : Mon, 31 Aug 2026 10:05:08 UTC

linux-python3-perf-6.12.103-10.ph5.x86_64.rpm | size : 1.7M , sha256 : 7784bc0e201543a68369735223153e350a6aa7ac57480c0ec2baef64ed697ad3 , build time : Mon, 31 Aug 2026 10:05:08 UTC

linux-tools-6.12.103-10.ph5.x86_64.rpm | size : 2.4M , sha256 : 6e86277b94b5c617aef2194b006260eeb3c136a5d87b0b7fc34a00d8db4c0807 , build time : Mon, 31 Aug 2026 10:05:08 UTC

linux-esx-6.12.103-11.ph5.x86_64.rpm | size : 19M , sha256 : af4db6c1677aa7beb14e9df7df196de867464f18959d8e1de16ad933b536c181 , build time : Mon, 31 Aug 2026 10:05:14 UTC

linux-esx-devel-6.12.103-11.ph5.x86_64.rpm | size : 13M , sha256 : c94188e2b617c8dff4dfcbba2eccee058d715e1e1e2a7981c26ab71b38b30f3f , build time : Mon, 31 Aug 2026 10:05:14 UTC

linux-esx-docs-6.12.103-11.ph5.x86_64.rpm | size : 11M , sha256 : 8b8097a01e5b5c659b51c82460bd6fdf8e4259d7548684a8a93c377fdee0a5a7 , build time : Mon, 31 Aug 2026 10:05:14 UTC

python3-PyJWT-2.8.0-5.ph5.noarch.rpm | size : 68K , sha256 : 445e3d95501de3424070350688628a5035f9291d9741e2f9da3915ce7c59a8b1 , build time : Mon, 31 Aug 2026 10:04:38 UTC
