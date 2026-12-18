



# Important Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-91-0745

Type            : Security

Severity        : ['Important', 'Moderate', 'Low']

Issue date      : 2026-01-25

Affected Release: 5.0-91

## Details

Updates of ['linux', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Important

linux - ['[CVE-2025-40328](https://nvd.nist.gov/vuln/detail/CVE-2025-40328)', '[CVE-2025-38718](https://nvd.nist.gov/vuln/detail/CVE-2025-38718)', '[CVE-2025-68219](https://nvd.nist.gov/vuln/detail/CVE-2025-68219)', '[CVE-2026-22980](https://nvd.nist.gov/vuln/detail/CVE-2026-22980)', '[CVE-2026-22984](https://nvd.nist.gov/vuln/detail/CVE-2026-22984)']

linux-esx - ['[CVE-2025-40328](https://nvd.nist.gov/vuln/detail/CVE-2025-40328)', '[CVE-2025-68219](https://nvd.nist.gov/vuln/detail/CVE-2025-68219)', '[CVE-2026-22980](https://nvd.nist.gov/vuln/detail/CVE-2026-22980)', '[CVE-2026-22984](https://nvd.nist.gov/vuln/detail/CVE-2026-22984)']

### Moderate

linux - ['[CVE-2025-68211](https://nvd.nist.gov/vuln/detail/CVE-2025-68211)', '[CVE-2026-22994](https://nvd.nist.gov/vuln/detail/CVE-2026-22994)', '[CVE-2026-22990](https://nvd.nist.gov/vuln/detail/CVE-2026-22990)', '[CVE-2026-22976](https://nvd.nist.gov/vuln/detail/CVE-2026-22976)', '[CVE-2026-22991](https://nvd.nist.gov/vuln/detail/CVE-2026-22991)', '[CVE-2026-22982](https://nvd.nist.gov/vuln/detail/CVE-2026-22982)', '[CVE-2026-22977](https://nvd.nist.gov/vuln/detail/CVE-2026-22977)', '[CVE-2026-22979](https://nvd.nist.gov/vuln/detail/CVE-2026-22979)', '[CVE-2026-22988](https://nvd.nist.gov/vuln/detail/CVE-2026-22988)', '[CVE-2026-22992](https://nvd.nist.gov/vuln/detail/CVE-2026-22992)']

linux-esx - ['[CVE-2025-68211](https://nvd.nist.gov/vuln/detail/CVE-2025-68211)', '[CVE-2026-22994](https://nvd.nist.gov/vuln/detail/CVE-2026-22994)', '[CVE-2026-22990](https://nvd.nist.gov/vuln/detail/CVE-2026-22990)', '[CVE-2026-22976](https://nvd.nist.gov/vuln/detail/CVE-2026-22976)', '[CVE-2026-22991](https://nvd.nist.gov/vuln/detail/CVE-2026-22991)', '[CVE-2026-22982](https://nvd.nist.gov/vuln/detail/CVE-2026-22982)', '[CVE-2026-22977](https://nvd.nist.gov/vuln/detail/CVE-2026-22977)', '[CVE-2026-22979](https://nvd.nist.gov/vuln/detail/CVE-2026-22979)', '[CVE-2026-22988](https://nvd.nist.gov/vuln/detail/CVE-2026-22988)', '[CVE-2026-22992](https://nvd.nist.gov/vuln/detail/CVE-2026-22992)']

### Low

linux - ['[CVE-2026-22978](https://nvd.nist.gov/vuln/detail/CVE-2026-22978)']

linux-esx - ['[CVE-2026-22978](https://nvd.nist.gov/vuln/detail/CVE-2026-22978)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information

linux-6.1.161-1.ph5.x86_64.rpm | size : 46M , sha256 : 5fae385fa4aa2cfd135f7b99bb8c4719b5f7af3d4dcb77e57240d0076749face , build time : Sat, 24 Jan 2026 22:18:36 UTC

linux-devel-6.1.161-1.ph5.x86_64.rpm | size : 13M , sha256 : 3e52e20f0de8f641af8996b3b8e731e825166a31b831fb2f345e7bc67cda22ab , build time : Sat, 24 Jan 2026 22:18:36 UTC

linux-docs-6.1.161-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 82d005a45d74a4957119b1dbec6856b05bdc33b0ed819037f6d4b604acd83fc5 , build time : Sat, 24 Jan 2026 22:18:36 UTC

linux-drivers-gpu-6.1.161-1.ph5.x86_64.rpm | size : 5.2M , sha256 : ffa5c85019596df15b67fe5b7cb0102a273896b0f31c2a8306257e68fd72a7b6 , build time : Sat, 24 Jan 2026 22:18:36 UTC

linux-drivers-sound-6.1.161-1.ph5.x86_64.rpm | size : 1012K , sha256 : 86661fc51edb6a5cc2a88d4f7926275a8c3e0e919cca87da76f45ea7441454b8 , build time : Sat, 24 Jan 2026 22:18:36 UTC

linux-esx-6.1.161-1.ph5.x86_64.rpm | size : 17M , sha256 : 590b3cc5dd5bda84bc9e6741f030fd03e63a6ab08e55e99f0381b7e7f3a200db , build time : Sat, 24 Jan 2026 22:18:34 UTC

linux-esx-devel-6.1.161-1.ph5.x86_64.rpm | size : 12M , sha256 : fa7c19877b220d64b2e6339a31d599f10e7b9d91cfc6d6902bc0c72eff8b6606 , build time : Sat, 24 Jan 2026 22:18:34 UTC

linux-esx-docs-6.1.161-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 42fe8f37f4200915cddbf6c613a017b83354e8b7efd1b39e7642a725e8ccec56 , build time : Sat, 24 Jan 2026 22:18:34 UTC

linux-python3-perf-6.1.161-1.ph5.x86_64.rpm | size : 220K , sha256 : 6a61906d21378037f12bcf23ba4fdc93d1f18a0b4655bae9004dca477a633cd6 , build time : Sat, 24 Jan 2026 22:18:36 UTC

linux-rt-6.1.161-1.ph5.x86_64.rpm | size : 33M , sha256 : 613bab153aafa06c0b0621e2cac3bfa04a6ee6fd5e32586910daa84648129765 , build time : Sat, 24 Jan 2026 22:18:38 UTC

linux-rt-devel-6.1.161-1.ph5.x86_64.rpm | size : 12M , sha256 : e6850815dd2e5dcea14a43ebb4d5c141c8581d9afb316311e1b0a89b0422ad33 , build time : Sat, 24 Jan 2026 22:18:38 UTC

linux-rt-docs-6.1.161-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 27170d24e97e3e17d3b1f71d54368f73300c8c37ae1615f8dbe1776eac948595 , build time : Sat, 24 Jan 2026 22:18:38 UTC

linux-rt-stalld-ebpf-plugin-6.1.161-1.ph5.x86_64.rpm | size : 80K , sha256 : 18e0b9ed0c834fad7ecc9ecccab7a64d58082c49e0aa9b0ef7ece61950a2949b , build time : Sat, 24 Jan 2026 22:18:38 UTC

linux-tools-6.1.161-1.ph5.x86_64.rpm | size : 2.1M , sha256 : c98fe9dbb679f10bcdf004a4142880348a2939e083aa30eeda40d9190052001c , build time : Sat, 24 Jan 2026 22:18:36 UTC

linux-esx-6.1.161-1.ph5.x86_64.rpm | size : 17M , sha256 : 590b3cc5dd5bda84bc9e6741f030fd03e63a6ab08e55e99f0381b7e7f3a200db , build time : Sat, 24 Jan 2026 22:18:34 UTC

linux-esx-devel-6.1.161-1.ph5.x86_64.rpm | size : 12M , sha256 : fa7c19877b220d64b2e6339a31d599f10e7b9d91cfc6d6902bc0c72eff8b6606 , build time : Sat, 24 Jan 2026 22:18:34 UTC

linux-esx-docs-6.1.161-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 42fe8f37f4200915cddbf6c613a017b83354e8b7efd1b39e7642a725e8ccec56 , build time : Sat, 24 Jan 2026 22:18:34 UTC
