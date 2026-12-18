



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-92-1078

Type            : Security

Severity        : ['Critical', 'Important']

Issue date      : 2026-11-13

Affected Release: 5.0-92

## Details

Updates of ['linux', 'curl', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Critical

curl - ['[BDSA-2026-37215](https://nvd.nist.gov/vuln/detail/BDSA-2026-37215)', '[CVE-2026-86413](https://nvd.nist.gov/vuln/detail/CVE-2026-86413)', '[BDSA-2026-37211](https://nvd.nist.gov/vuln/detail/BDSA-2026-37211)', '[BDSA-2026-37247](https://nvd.nist.gov/vuln/detail/BDSA-2026-37247)', '[CVE-2026-87866](https://nvd.nist.gov/vuln/detail/CVE-2026-87866)', '[BDSA-2026-37245](https://nvd.nist.gov/vuln/detail/BDSA-2026-37245)']

### Important

linux - ['[CVE-2026-100080](https://nvd.nist.gov/vuln/detail/CVE-2026-100080)', '[CVE-2026-100082](https://nvd.nist.gov/vuln/detail/CVE-2026-100082)']

curl - ['[BDSA-2026-37251](https://nvd.nist.gov/vuln/detail/BDSA-2026-37251)', '[CVE-2026-107929](https://nvd.nist.gov/vuln/detail/CVE-2026-107929)', '[CVE-2026-87863](https://nvd.nist.gov/vuln/detail/CVE-2026-87863)', '[CVE-2026-92392](https://nvd.nist.gov/vuln/detail/CVE-2026-92392)', '[BDSA-2026-37255](https://nvd.nist.gov/vuln/detail/BDSA-2026-37255)', '[CVE-2026-92386](https://nvd.nist.gov/vuln/detail/CVE-2026-92386)', '[CVE-2026-86415](https://nvd.nist.gov/vuln/detail/CVE-2026-86415)', '[CVE-2026-92387](https://nvd.nist.gov/vuln/detail/CVE-2026-92387)', '[CVE-2026-92391](https://nvd.nist.gov/vuln/detail/CVE-2026-92391)', '[CVE-2026-86410](https://nvd.nist.gov/vuln/detail/CVE-2026-86410)', '[CVE-2026-92390](https://nvd.nist.gov/vuln/detail/CVE-2026-92390)', '[CVE-2026-87865](https://nvd.nist.gov/vuln/detail/CVE-2026-87865)', '[BDSA-2026-37183](https://nvd.nist.gov/vuln/detail/BDSA-2026-37183)', '[BDSA-2026-37222](https://nvd.nist.gov/vuln/detail/BDSA-2026-37222)', '[CVE-2026-107928](https://nvd.nist.gov/vuln/detail/CVE-2026-107928)']

linux-esx - ['[CVE-2026-100080](https://nvd.nist.gov/vuln/detail/CVE-2026-100080)', '[CVE-2026-100082](https://nvd.nist.gov/vuln/detail/CVE-2026-100082)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information

linux-6.12.116-1.ph5.x86_64.rpm | size : 52M , sha256 : 948d922492cd5ab752b9330dc3d312313cf0c6c5f0e985e546a64f7b8b3dca3b , build time : Fri, 13 Nov 2026 07:48:33 UTC

linux-devel-6.12.116-1.ph5.x86_64.rpm | size : 14M , sha256 : d852bc4378f6cf6c3c3d5f2ca2d8bc4e54b91991ae963ed43ad82c929446c9ce , build time : Fri, 13 Nov 2026 07:48:33 UTC

linux-docs-6.12.116-1.ph5.x86_64.rpm | size : 11M , sha256 : 09fa17841fc7ab61c09990f42e234db6aac36e732b643e8343bde0359716a377 , build time : Fri, 13 Nov 2026 07:48:33 UTC

linux-drivers-gpu-6.12.116-1.ph5.x86_64.rpm | size : 7.7M , sha256 : 0274168e375cf390d7701087c8fa7df7b6fce43c7a27e1bfd7044e6a7b7b918a , build time : Fri, 13 Nov 2026 07:48:33 UTC

linux-drivers-sound-6.12.116-1.ph5.x86_64.rpm | size : 976K , sha256 : 64cf7018ae6c0f77bbdba0f7fbbaea88e6d8cdeba6971bb73d06698471206953 , build time : Fri, 13 Nov 2026 07:48:33 UTC

linux-esx-6.12.116-1.ph5.x86_64.rpm | size : 19M , sha256 : 95c888be4696412ec7514275a3b1061338f05f5efbefaaaf25ac9514503d6099 , build time : Fri, 13 Nov 2026 07:46:40 UTC

linux-esx-devel-6.12.116-1.ph5.x86_64.rpm | size : 13M , sha256 : 520d0c958244c1f866b00bd44e084a08984eb7b813004ac3494f41eb37ffce8c , build time : Fri, 13 Nov 2026 07:46:40 UTC

linux-esx-docs-6.12.116-1.ph5.x86_64.rpm | size : 11M , sha256 : ef7e244c7debb85f4b55efc0ce633a17067f541f83637f28f0a29ef9d7d6af55 , build time : Fri, 13 Nov 2026 07:46:40 UTC

linux-python3-perf-6.12.116-1.ph5.x86_64.rpm | size : 1.7M , sha256 : f3431573640c051f7ccf15948ef5635abcb5e9f93c7bf5f8eb72baf03b294cc2 , build time : Fri, 13 Nov 2026 07:48:33 UTC

linux-tools-6.12.116-1.ph5.x86_64.rpm | size : 2.4M , sha256 : ea9f35cc0d68ff3df16a213775a5359b884035168ea87314551ec22457cae4b1 , build time : Fri, 13 Nov 2026 07:48:33 UTC

curl-8.23.0-1.ph5.x86_64.rpm | size : 288K , sha256 : ad5bc4aa195ddccd018311d23928b3f4504faea864844bf72e81290418bbc5cb , build time : Fri, 13 Nov 2026 07:46:16 UTC

curl-devel-8.23.0-1.ph5.x86_64.rpm | size : 852K , sha256 : fbe9e28884baf0894ad1fdc37fe069bb9732bc3bd53e0b0b93e549b85f26d17b , build time : Fri, 13 Nov 2026 07:46:16 UTC

curl-libs-8.23.0-1.ph5.x86_64.rpm | size : 416K , sha256 : ff4200c7d21047b4d637c855e46a7c434634ad3eaa7caaff7a2791f110c6e0bc , build time : Fri, 13 Nov 2026 07:46:16 UTC

linux-esx-6.12.116-1.ph5.x86_64.rpm | size : 19M , sha256 : 95c888be4696412ec7514275a3b1061338f05f5efbefaaaf25ac9514503d6099 , build time : Fri, 13 Nov 2026 07:46:40 UTC

linux-esx-devel-6.12.116-1.ph5.x86_64.rpm | size : 13M , sha256 : 520d0c958244c1f866b00bd44e084a08984eb7b813004ac3494f41eb37ffce8c , build time : Fri, 13 Nov 2026 07:46:40 UTC

linux-esx-docs-6.12.116-1.ph5.x86_64.rpm | size : 11M , sha256 : ef7e244c7debb85f4b55efc0ce633a17067f541f83637f28f0a29ef9d7d6af55 , build time : Fri, 13 Nov 2026 07:46:40 UTC
