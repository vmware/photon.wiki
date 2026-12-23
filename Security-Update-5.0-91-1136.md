



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-91-1136

Type            : Security

Severity        : ['Critical', 'Important']

Issue date      : 2026-12-22

Affected Release: 5.0-91

## Details

Updates of ['linux', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Critical

linux - ['[CVE-2026-139120](https://nvd.nist.gov/vuln/detail/CVE-2026-139120)', '[CVE-2026-146029](https://nvd.nist.gov/vuln/detail/CVE-2026-146029)', '[CVE-2026-146174](https://nvd.nist.gov/vuln/detail/CVE-2026-146174)']

### Important

linux - ['BDSA-2026-36327', 'BDSA-2026-36358', 'BDSA-2026-36360', 'BDSA-2026-36361', 'BDSA-2026-36373', 'BDSA-2026-36386', 'BDSA-2026-36393', 'BDSA-2026-36447', 'BDSA-2026-36468', 'BDSA-2026-36471', 'BDSA-2026-36479', 'BDSA-2026-36490', 'BDSA-2026-36493', 'BDSA-2026-36515', 'BDSA-2026-36615', 'BDSA-2026-36855', '[CVE-2023-7356](https://nvd.nist.gov/vuln/detail/CVE-2023-7356)', '[CVE-2026-100082](https://nvd.nist.gov/vuln/detail/CVE-2026-100082)', '[CVE-2026-146036](https://nvd.nist.gov/vuln/detail/CVE-2026-146036)', '[CVE-2026-146038](https://nvd.nist.gov/vuln/detail/CVE-2026-146038)', '[CVE-2026-146061](https://nvd.nist.gov/vuln/detail/CVE-2026-146061)', '[CVE-2026-146128](https://nvd.nist.gov/vuln/detail/CVE-2026-146128)', '[CVE-2026-146151](https://nvd.nist.gov/vuln/detail/CVE-2026-146151)', '[CVE-2026-146163](https://nvd.nist.gov/vuln/detail/CVE-2026-146163)', '[CVE-2026-146168](https://nvd.nist.gov/vuln/detail/CVE-2026-146168)', '[CVE-2026-146178](https://nvd.nist.gov/vuln/detail/CVE-2026-146178)', '[CVE-2026-146180](https://nvd.nist.gov/vuln/detail/CVE-2026-146180)', '[CVE-2026-146212](https://nvd.nist.gov/vuln/detail/CVE-2026-146212)', '[CVE-2026-17523](https://nvd.nist.gov/vuln/detail/CVE-2026-17523)', '[CVE-2026-23221](https://nvd.nist.gov/vuln/detail/CVE-2026-23221)', '[CVE-2026-23226](https://nvd.nist.gov/vuln/detail/CVE-2026-23226)', '[CVE-2026-31513](https://nvd.nist.gov/vuln/detail/CVE-2026-31513)', '[CVE-2026-63909](https://nvd.nist.gov/vuln/detail/CVE-2026-63909)', '[CVE-2026-72203](https://nvd.nist.gov/vuln/detail/CVE-2026-72203)', '[CVE-2026-74753](https://nvd.nist.gov/vuln/detail/CVE-2026-74753)', '[CVE-2026-80579](https://nvd.nist.gov/vuln/detail/CVE-2026-80579)', '[CVE-2026-80590](https://nvd.nist.gov/vuln/detail/CVE-2026-80590)', '[CVE-2026-93813](https://nvd.nist.gov/vuln/detail/CVE-2026-93813)', '[CVE-2026-98285](https://nvd.nist.gov/vuln/detail/CVE-2026-98285)', '[CVE-2026-98829](https://nvd.nist.gov/vuln/detail/CVE-2026-98829)', '[CVE-2026-99224](https://nvd.nist.gov/vuln/detail/CVE-2026-99224)', '[CVE-2026-99233](https://nvd.nist.gov/vuln/detail/CVE-2026-99233)', '[CVE-2026-99239](https://nvd.nist.gov/vuln/detail/CVE-2026-99239)', '[CVE-2026-99288](https://nvd.nist.gov/vuln/detail/CVE-2026-99288)', '[CVE-2026-99567](https://nvd.nist.gov/vuln/detail/CVE-2026-99567)']

linux-esx - ['BDSA-2026-36327', 'BDSA-2026-36358', 'BDSA-2026-36360', 'BDSA-2026-36361', 'BDSA-2026-36373', 'BDSA-2026-36386', 'BDSA-2026-36393', 'BDSA-2026-36447', 'BDSA-2026-36468', 'BDSA-2026-36471', 'BDSA-2026-36479', 'BDSA-2026-36490', 'BDSA-2026-36493', 'BDSA-2026-36515', 'BDSA-2026-36615', 'BDSA-2026-36855', '[CVE-2026-100082](https://nvd.nist.gov/vuln/detail/CVE-2026-100082)', '[CVE-2026-23221](https://nvd.nist.gov/vuln/detail/CVE-2026-23221)', '[CVE-2026-23226](https://nvd.nist.gov/vuln/detail/CVE-2026-23226)', '[CVE-2026-31513](https://nvd.nist.gov/vuln/detail/CVE-2026-31513)', '[CVE-2026-72203](https://nvd.nist.gov/vuln/detail/CVE-2026-72203)', '[CVE-2026-74753](https://nvd.nist.gov/vuln/detail/CVE-2026-74753)', '[CVE-2026-80579](https://nvd.nist.gov/vuln/detail/CVE-2026-80579)', '[CVE-2026-80590](https://nvd.nist.gov/vuln/detail/CVE-2026-80590)', '[CVE-2026-93813](https://nvd.nist.gov/vuln/detail/CVE-2026-93813)', '[CVE-2026-98285](https://nvd.nist.gov/vuln/detail/CVE-2026-98285)', '[CVE-2026-98829](https://nvd.nist.gov/vuln/detail/CVE-2026-98829)', '[CVE-2026-99288](https://nvd.nist.gov/vuln/detail/CVE-2026-99288)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information

bpftool-6.12.123-1.ph5.x86_64.rpm | size : 364K , sha256 : 34261bf07c9a51e9807c9fdbfd14425ac52f2860e513a15980f63872287ef73e , build time : Mon, 21 Dec 2026 23:50:10 UTC

linux-6.12.123-1.ph5.x86_64.rpm | size : 52M , sha256 : e8f9aca235c4660716fc27cce7a5976c6e65c59f1a747c01193aaa746394af7d , build time : Mon, 21 Dec 2026 23:50:10 UTC

linux-devel-6.12.123-1.ph5.x86_64.rpm | size : 14M , sha256 : 711fbf98bdce463db8ef30cbf84a58784055623b5e3aeb6b18008913d6fce9ee , build time : Mon, 21 Dec 2026 23:50:10 UTC

linux-docs-6.12.123-1.ph5.x86_64.rpm | size : 11M , sha256 : ad6c6aa56c5f1d718a9b60e8b6e59e3457da38baf039cd565c6350f6f1370710 , build time : Mon, 21 Dec 2026 23:50:10 UTC

linux-drivers-gpu-6.12.123-1.ph5.x86_64.rpm | size : 7.8M , sha256 : 7f673d51c947042662443a3a6f23e676e3c13f6791ee9d3819b7e1701386296f , build time : Mon, 21 Dec 2026 23:50:10 UTC

linux-drivers-sound-6.12.123-1.ph5.x86_64.rpm | size : 984K , sha256 : b66261a360887afcbe511885afdc76ffd2fa5d1e83f1bec86d0cd188064a25d4 , build time : Mon, 21 Dec 2026 23:50:10 UTC

linux-python3-perf-6.12.123-1.ph5.x86_64.rpm | size : 1.7M , sha256 : 8e79eb3d96b054d78ae564ff75076633483b39561493c92a3dac83b13309d4c5 , build time : Mon, 21 Dec 2026 23:50:10 UTC

linux-tools-6.12.123-1.ph5.x86_64.rpm | size : 2.4M , sha256 : 1c47a351a99da7bf6582ed18a7f408158b213b88fd0b305f1aed9e3ac53b41e8 , build time : Mon, 21 Dec 2026 23:50:10 UTC

linux-esx-6.12.123-1.ph5.x86_64.rpm | size : 19M , sha256 : 7830c43b85805846ea7c18c7d8f1598d839ccb6079d9c12322b602422a27fa7f , build time : Mon, 21 Dec 2026 23:50:15 UTC

linux-esx-devel-6.12.123-1.ph5.x86_64.rpm | size : 13M , sha256 : 89c6861494b146fae3c694c281598eba0497efd80df5e3df3b47658569134584 , build time : Mon, 21 Dec 2026 23:50:15 UTC

linux-esx-docs-6.12.123-1.ph5.x86_64.rpm | size : 11M , sha256 : 3396ab9bf6dfeb5036493a36af45a6627ea5d1b0a3443eae4f26aa386c20c218 , build time : Mon, 21 Dec 2026 23:50:15 UTC
