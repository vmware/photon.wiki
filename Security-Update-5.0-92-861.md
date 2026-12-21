



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-92-0861

Type            : Security

Severity        : ['Critical', 'Important']

Issue date      : 2026-06-02

Affected Release: 5.0-92

## Details

Updates of ['linux', 'linux-esx', 'rsync'] packages of Photon OS have been released.
## Affected Packages

### Critical

linux - ['BDSA-2026-9376', '[CVE-2026-43083](https://nvd.nist.gov/vuln/detail/CVE-2026-43083)']

linux-esx - ['BDSA-2026-9376', '[CVE-2026-43083](https://nvd.nist.gov/vuln/detail/CVE-2026-43083)']

### Important

rsync - ['[CVE-2026-41035](https://nvd.nist.gov/vuln/detail/CVE-2026-41035)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information

linux-6.12.87-2.ph5.x86_64.rpm | size : 52M , sha256 : f3ecda142881d75dc482b071f88ea7d312b36d20e55157d957646ab13ae016f0 , build time : Tue, 02 Jun 2026 10:29:34 UTC

linux-devel-6.12.87-2.ph5.x86_64.rpm | size : 14M , sha256 : ce3ae9a5c8916d78886bf73eef08d3eb3dc4f44f756879314a73a8339262bbf3 , build time : Tue, 02 Jun 2026 10:29:34 UTC

linux-docs-6.12.87-2.ph5.x86_64.rpm | size : 11M , sha256 : 06397753cd2f32e9e251471b87385c1dbe22f5fab5182a5144627cbc0ae0a685 , build time : Tue, 02 Jun 2026 10:29:34 UTC

linux-drivers-gpu-6.12.87-2.ph5.x86_64.rpm | size : 7.8M , sha256 : 456054c9c71de29bcea7ba7d5e8f84f5fcd3eb1c625bd3a9699eedfbde24cb2a , build time : Tue, 02 Jun 2026 10:29:34 UTC

linux-drivers-sound-6.12.87-2.ph5.x86_64.rpm | size : 972K , sha256 : 6bc2db6df3aafb7ef68db447fc93f38191a6aa1380a3c1fa5aa47e9204ec3b58 , build time : Tue, 02 Jun 2026 10:29:34 UTC

linux-python3-perf-6.12.87-2.ph5.x86_64.rpm | size : 1.7M , sha256 : 42d9b2bf38424c4545a069f07a4633943c95288b16a247026dbcdf53e6ce81bf , build time : Tue, 02 Jun 2026 10:29:34 UTC

linux-tools-6.12.87-2.ph5.x86_64.rpm | size : 2.4M , sha256 : 381af254f222dd66c56af6c1e4558523a56da4503d697261f6a739ed8910b0fd , build time : Tue, 02 Jun 2026 10:29:34 UTC

linux-esx-6.12.87-5.ph5.x86_64.rpm | size : 19M , sha256 : 0a7e0b7f246dc4a599d0f78defd95c81d27256379a32b0338434e7ecd50c3914 , build time : Tue, 02 Jun 2026 10:29:24 UTC

linux-esx-devel-6.12.87-5.ph5.x86_64.rpm | size : 13M , sha256 : 34f72186d1ee7cfe20834bf467ff914cd02262f25ebe0e17acb955e89cb3a108 , build time : Tue, 02 Jun 2026 10:29:24 UTC

linux-esx-docs-6.12.87-5.ph5.x86_64.rpm | size : 11M , sha256 : 4c515724fcb7a11c51ea5fe12545bd04ac01020d97c2004e4c543b7580018250 , build time : Tue, 02 Jun 2026 10:29:24 UTC

rsync-3.4.1-3.ph5.x86_64.rpm | size : 340K , sha256 : 72230b912a1ab009c6c4f8c73ee967e930feb7a6e120fb26b2ff0ca2e5d655a9 , build time : Tue, 02 Jun 2026 07:52:18 UTC
