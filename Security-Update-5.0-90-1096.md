



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-90-1096

Type            : Security

Severity        : ['Critical', 'Important', 'Moderate']

Issue date      : 2026-11-26

Affected Release: 5.0-90

## Details

Updates of ['sqlite', 'podman', 'krb5', 'gpsd', 'rubygem-fluentd'] packages of Photon OS have been released.
## Affected Packages

### Critical

podman - ['[CVE-2026-94603](https://nvd.nist.gov/vuln/detail/CVE-2026-94603)']

gpsd - ['[CVE-2026-58459](https://nvd.nist.gov/vuln/detail/CVE-2026-58459)']

rubygem-fluentd - ['[CVE-2026-44024](https://nvd.nist.gov/vuln/detail/CVE-2026-44024)']

### Important

sqlite - ['[CVE-2026-119373](https://nvd.nist.gov/vuln/detail/CVE-2026-119373)', '[CVE-2026-119379](https://nvd.nist.gov/vuln/detail/CVE-2026-119379)', '[CVE-2026-119374](https://nvd.nist.gov/vuln/detail/CVE-2026-119374)']

rubygem-fluentd - ['[CVE-2026-44025](https://nvd.nist.gov/vuln/detail/CVE-2026-44025)', '[CVE-2026-44160](https://nvd.nist.gov/vuln/detail/CVE-2026-44160)', '[CVE-2026-44161](https://nvd.nist.gov/vuln/detail/CVE-2026-44161)']

### Moderate

sqlite - ['[CVE-2026-11822](https://nvd.nist.gov/vuln/detail/CVE-2026-11822)', '[CVE-2025-29088](https://nvd.nist.gov/vuln/detail/CVE-2025-29088)']

krb5 - ['[BDSA-2026-39991](https://nvd.nist.gov/vuln/detail/BDSA-2026-39991)']

## Solution

Update the affected packages (tdnf update package)

## Updated Packages Information

sqlite-3.54.1-1.ph5.x86_64.rpm | size : 820K , sha256 : 15780f0db2d162fd16552e5bd766782a10aa94cd0d2f43bc59991dc33f1fc6e4 , build time : Thu, 26 Nov 2026 12:46:17 UTC

sqlite-devel-3.54.1-1.ph5.x86_64.rpm | size : 160K , sha256 : ca7184a671140ebac11e09501a15361eef759f11e3fbefe40ea70b4f813bfe83 , build time : Thu, 26 Nov 2026 12:46:17 UTC

sqlite-libs-3.54.1-1.ph5.x86_64.rpm | size : 612K , sha256 : 4dd98a6acdf0cce2a74814fd367881cd48c4cf6dc6e8c7607e4c7d35be6b245f , build time : Thu, 26 Nov 2026 12:46:17 UTC

podman-4.5.1-13.1.3.ph5.x86_64.rpm | size : 15M , sha256 : 7dc9e6104e95865a4c7e0c90935ed1e49da7b73f49754f8f4b1bf8a8639bb49e , build time : Thu, 26 Nov 2026 13:04:57 UTC

podman-gvproxy-4.5.1-13.1.3.ph5.x86_64.rpm | size : 3.7M , sha256 : e9290d902344315b929dd1ca7c743c735dba17fb821d6719e592ea70243f8140 , build time : Thu, 26 Nov 2026 13:04:57 UTC

podman-plugins-4.5.1-13.1.3.ph5.x86_64.rpm | size : 1.4M , sha256 : 779bd22efabec3bb7c6aafc4dfd8519f09f035d8ac2604b5ba4051543104cda6 , build time : Thu, 26 Nov 2026 13:04:57 UTC

podman-remote-4.5.1-13.1.3.ph5.x86_64.rpm | size : 9.7M , sha256 : 851cffda5a60e5f6aa2fd5c9e785d4d0f9fe8e6ce6b5713958ca1ed74966ada8 , build time : Thu, 26 Nov 2026 13:04:57 UTC

podman-tests-4.5.1-13.1.3.ph5.x86_64.rpm | size : 156K , sha256 : 49b25482a577004b269f95f9f1c8f6d04ae515ea9fde83c51920ea0fd45a1844 , build time : Thu, 26 Nov 2026 13:04:57 UTC

krb5-1.20.2-16.ph5.x86_64.rpm | size : 1.1M , sha256 : 2189e8c4e262a5271a3c9f90da11dde0826285eb9f7f81522f15a655f99c09dc , build time : Thu, 26 Nov 2026 12:46:16 UTC

krb5-devel-1.20.2-16.ph5.x86_64.rpm | size : 140K , sha256 : c4f94dc4e13d63063294cb45ddd09eae6dc4c7b9656684b0ac14f8363d47ab72 , build time : Thu, 26 Nov 2026 12:46:16 UTC

krb5-doc-1.20.2-16.ph5.x86_64.rpm | size : 96K , sha256 : ffd371b3b7a1c8bfcf9dc4fb2b94c072be072f9f7ef73cec696e41fa14c4a20d , build time : Thu, 26 Nov 2026 12:46:16 UTC

krb5-lang-1.20.2-16.ph5.x86_64.rpm | size : 64K , sha256 : d822cb1987cd7054bfdd1d8a97c17b90b969ec36263f356d2bd8a6eab60013e8 , build time : Thu, 26 Nov 2026 12:46:16 UTC

gpsd-3.25-7.1.2.ph5.x86_64.rpm | size : 488K , sha256 : a183d365eafdf7825b805ea385abd35bdd9b02d8294deae1f5a5dc6b282deb81 , build time : Thu, 26 Nov 2026 13:07:32 UTC

gpsd-clients-3.25-7.1.2.ph5.x86_64.rpm | size : 452K , sha256 : d0ec8da2ef69c4d5a5a5a750db047ba126378efb21c87fb8008a6aaabac6474d , build time : Thu, 26 Nov 2026 13:07:32 UTC

gpsd-devel-3.25-7.1.2.ph5.x86_64.rpm | size : 40K , sha256 : e647b4815e56f3da4bfbd54ffa8d41e10c66a097b1eb29db0fbc952c29c58c0c , build time : Thu, 26 Nov 2026 13:07:32 UTC

gpsd-libs-3.25-7.1.2.ph5.x86_64.rpm | size : 88K , sha256 : e116f01f42e1da8f192ae7d74b7e7f6c14d36747843bc349e75d8263e5728721 , build time : Thu, 26 Nov 2026 13:07:32 UTC

rubygem-fluentd-1.18.0-1.1.3.ph5.noarch.rpm | size : 1.1M , sha256 : 711c38a4be2bdd339eab5731e53e5ad2f4c8071f697dba3c886bd823fcb776e7 , build time : Thu, 26 Nov 2026 13:06:25 UTC
