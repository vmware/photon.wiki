



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-91-1013

Type            : Security

Severity        : ['Critical', 'Important', 'Moderate']

Issue date      : 2026-09-23

Affected Release: 5.0-91

## Details

Updates of ['linux', 'linux-esx', 'unbound'] packages of Photon OS have been released.
## Affected Packages

### Critical

linux - ['[CVE-2026-46325](https://nvd.nist.gov/vuln/detail/CVE-2026-46325)']

linux-esx - ['[CVE-2026-46325](https://nvd.nist.gov/vuln/detail/CVE-2026-46325)']

unbound - ['[CVE-2026-81642](https://nvd.nist.gov/vuln/detail/CVE-2026-81642)', '[CVE-2026-82717](https://nvd.nist.gov/vuln/detail/CVE-2026-82717)']

### Important

linux - ['[CVE-2026-68258](https://nvd.nist.gov/vuln/detail/CVE-2026-68258)']

linux-esx - ['[CVE-2026-68258](https://nvd.nist.gov/vuln/detail/CVE-2026-68258)']

unbound - ['[CVE-2026-80225](https://nvd.nist.gov/vuln/detail/CVE-2026-80225)', '[CVE-2026-81634](https://nvd.nist.gov/vuln/detail/CVE-2026-81634)', '[CVE-2026-85501](https://nvd.nist.gov/vuln/detail/CVE-2026-85501)']

### Moderate

linux - ['[CVE-2026-68242](https://nvd.nist.gov/vuln/detail/CVE-2026-68242)']

linux-esx - ['[CVE-2026-68242](https://nvd.nist.gov/vuln/detail/CVE-2026-68242)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information

linux-6.12.109-9.ph5.x86_64.rpm | size : 52M , sha256 : ee1f7b5d6b1e54b2f438e960f98e79e1a2b0c645dbe1dc9aa03d0fb6bfece1c5 , build time : Wed, 23 Sep 2026 17:45:59 UTC

linux-devel-6.12.109-9.ph5.x86_64.rpm | size : 14M , sha256 : e85f7eac56f6814bf2a03290abb8e8394db5bf1fea27f63d18a9101f1f5c44f5 , build time : Wed, 23 Sep 2026 17:45:59 UTC

linux-docs-6.12.109-9.ph5.x86_64.rpm | size : 11M , sha256 : 5f3b2b4438a641bb7b3fcd3a4f87d438064082ee0a8201fcc5db7f1ebaf9fe08 , build time : Wed, 23 Sep 2026 17:45:59 UTC

linux-drivers-gpu-6.12.109-9.ph5.x86_64.rpm | size : 7.8M , sha256 : 6f0e4fa8fbb80ed67c5a9640d40b14d877d6941b9b16e0ca2b8c8916c9562579 , build time : Wed, 23 Sep 2026 17:45:59 UTC

linux-drivers-sound-6.12.109-9.ph5.x86_64.rpm | size : 972K , sha256 : 10541add2b47e160a4fad7efbb7e66e72f83aeb5914f7695e43db7fe60ab1d09 , build time : Wed, 23 Sep 2026 17:45:59 UTC

linux-python3-perf-6.12.109-9.ph5.x86_64.rpm | size : 1.7M , sha256 : ebae7850753c44a7684889e12d8cc13544f6f7ffc163f010a37edeb26f952838 , build time : Wed, 23 Sep 2026 17:45:59 UTC

linux-tools-6.12.109-9.ph5.x86_64.rpm | size : 2.4M , sha256 : 9acf3c4076bf92c7d8d80eb88ae25d130ef600109f567728cbc97484d60db0c2 , build time : Wed, 23 Sep 2026 17:45:59 UTC

linux-esx-6.12.109-10.ph5.x86_64.rpm | size : 19M , sha256 : abd3cf660c02f555e1482335f2406e9561504eb25df6951787f43bf4d7d31cc1 , build time : Wed, 23 Sep 2026 17:45:54 UTC

linux-esx-devel-6.12.109-10.ph5.x86_64.rpm | size : 13M , sha256 : 316e4b737c750ee845eb8791fb2ccac502549bdc56cd78ff09ad0194d180ac51 , build time : Wed, 23 Sep 2026 17:45:54 UTC

linux-esx-docs-6.12.109-10.ph5.x86_64.rpm | size : 11M , sha256 : 7744391e1c2b22188cfdf7a76fc39d3bc781e0f81e4fd410dc0b6f9e7f72ff17 , build time : Wed, 23 Sep 2026 17:45:54 UTC

unbound-1.26.1-1.ph5.x86_64.rpm | size : 948K , sha256 : b02b27eea680be41aca7d0a048a0d745bb2047c7fe7c98a7eeae0156d77f7719 , build time : Wed, 23 Sep 2026 17:45:19 UTC

unbound-devel-1.26.1-1.ph5.x86_64.rpm | size : 24K , sha256 : 3527e3676a8edd44094b1affec04f5ecda63a90d67fe98f8289838a5b11c21e3 , build time : Wed, 23 Sep 2026 17:45:19 UTC

unbound-docs-1.26.1-1.ph5.x86_64.rpm | size : 96K , sha256 : 5c3f7f7310c38bb075d69f6e18e09059e068d6356fa4c722587413534cd71d86 , build time : Wed, 23 Sep 2026 17:45:19 UTC
