



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-91-1026

Type            : Security

Severity        : ['Critical', 'Important']

Issue date      : 2026-10-08

Affected Release: 5.0-91

## Details

Updates of ['linux', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Critical

linux - ['[BDSA-2026-36331](https://nvd.nist.gov/vuln/detail/BDSA-2026-36331)', '[CVE-2026-72139](https://nvd.nist.gov/vuln/detail/CVE-2026-72139)']

linux-esx - ['[BDSA-2026-36331](https://nvd.nist.gov/vuln/detail/BDSA-2026-36331)']

### Important

linux - ['[BDSA-2026-36328](https://nvd.nist.gov/vuln/detail/BDSA-2026-36328)', '[BDSA-2026-36522](https://nvd.nist.gov/vuln/detail/BDSA-2026-36522)', '[BDSA-2026-36357](https://nvd.nist.gov/vuln/detail/BDSA-2026-36357)', '[BDSA-2026-36461](https://nvd.nist.gov/vuln/detail/BDSA-2026-36461)', '[CVE-2024-14040](https://nvd.nist.gov/vuln/detail/CVE-2024-14040)', '[CVE-2026-63879](https://nvd.nist.gov/vuln/detail/CVE-2026-63879)']

linux-esx - ['[BDSA-2026-36328](https://nvd.nist.gov/vuln/detail/BDSA-2026-36328)', '[BDSA-2026-36522](https://nvd.nist.gov/vuln/detail/BDSA-2026-36522)', '[BDSA-2026-36357](https://nvd.nist.gov/vuln/detail/BDSA-2026-36357)', '[BDSA-2026-36461](https://nvd.nist.gov/vuln/detail/BDSA-2026-36461)', '[CVE-2026-63879](https://nvd.nist.gov/vuln/detail/CVE-2026-63879)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information

linux-6.12.112-1.ph5.x86_64.rpm | size : 52M , sha256 : b34647ed25cda3976302e827d5d2696848c83b53385521a7d5f0862602bb94f2 , build time : Thu, 08 Oct 2026 07:09:30 UTC

linux-devel-6.12.112-1.ph5.x86_64.rpm | size : 14M , sha256 : e6de8e7e6cce744a153cd5a9bd7abf56d0055c224f03442d4bdef7c2215eabd4 , build time : Thu, 08 Oct 2026 07:09:30 UTC

linux-docs-6.12.112-1.ph5.x86_64.rpm | size : 11M , sha256 : 7a5f68f757bbd3a0ba279457f5ecebcfb8a7f2e8131d079d3f957da869155146 , build time : Thu, 08 Oct 2026 07:09:30 UTC

linux-drivers-gpu-6.12.112-1.ph5.x86_64.rpm | size : 7.7M , sha256 : f5d2e3c2afe69c411a9a31d068ed4b9f3b9fcfefad625ec5917d55f0c27a0a91 , build time : Thu, 08 Oct 2026 07:09:30 UTC

linux-drivers-intel-i40e-2.30.18-2.0612112001.ph5.x86_64.rpm | size : 288K , sha256 : 2bc2e992e16c185057cef1cbfd51346df98c66f6da6c80c1e73acbb8e946f63e , build time : Thu, 08 Oct 2026 08:02:41 UTC

linux-drivers-intel-i40e-docs-2.30.18-2.0612112001.ph5.x86_64.rpm | size : 40K , sha256 : 5280200e8bac8febdccf101e55891489da8cda2049c553f062b10afdaa2911ee , build time : Thu, 08 Oct 2026 08:02:41 UTC

linux-drivers-intel-iavf-4.13.16-2.0612112001.ph5.x86_64.rpm | size : 120K , sha256 : 9f22e3e07aff642bb57033a5fef9ac2061f4661002dc23c55807ecd41fecb2f1 , build time : Thu, 08 Oct 2026 08:02:23 UTC

linux-drivers-intel-iavf-docs-4.13.16-2.0612112001.ph5.x86_64.rpm | size : 20K , sha256 : 5a4eb6cbe85e1195d31b5342af6ebaf4a3ab68f0132192e3406705b103acb6d4 , build time : Thu, 08 Oct 2026 08:02:23 UTC

linux-drivers-intel-ice-2.3.10-2.0612112001.ph5.x86_64.rpm | size : 592K , sha256 : d25102e94ec104b818d1496dd6c306a4b48c3841a8d47faf922bca37817b6fc7 , build time : Thu, 08 Oct 2026 08:02:51 UTC

linux-drivers-intel-ice-docs-2.3.10-2.0612112001.ph5.x86_64.rpm | size : 52K , sha256 : e880a58eb5fd8db2040faad6daa60b399ce34871c2801039564b7e0e0ea3673a , build time : Thu, 08 Oct 2026 08:02:51 UTC

linux-drivers-sound-6.12.112-1.ph5.x86_64.rpm | size : 972K , sha256 : 7debfeab6b1910897ba49eb386ed904c32b3e1b6e7b27783244e5801adeb5f25 , build time : Thu, 08 Oct 2026 07:09:30 UTC

linux-esx-6.12.112-1.ph5.x86_64.rpm | size : 19M , sha256 : 46126db3385cac66d873d101880c5bbae7d1e26d9de329a432684c8558bd478a , build time : Thu, 08 Oct 2026 07:09:25 UTC

linux-esx-devel-6.12.112-1.ph5.x86_64.rpm | size : 13M , sha256 : caa6ffde80000c47232ce1f2f966488b7f50b9918e02d6a6cc5720310306137c , build time : Thu, 08 Oct 2026 07:09:25 UTC

linux-esx-docs-6.12.112-1.ph5.x86_64.rpm | size : 11M , sha256 : 49758111096f3aea43083c7c4309a59f73f5b3ea8585416ccd2e03c404158498 , build time : Thu, 08 Oct 2026 07:09:25 UTC

linux-esx-drivers-bcm-bnxt_en-238.1.138.5-1.0612112001.ph5.x86_64.rpm | size : 556K , sha256 : 3bc58672a614ac94fcd0ca83999ec135c4b6f1a035833531baf045c9f5327e58 , build time : Thu, 08 Oct 2026 07:39:03 UTC

linux-esx-drivers-intel-i40e-2.30.18-2.0612112001.ph5.x86_64.rpm | size : 228K , sha256 : 3a0cbaaa174d785562d5db7b1cb58ff3e96627d3e44c76c782e58785cc96dd6c , build time : Thu, 08 Oct 2026 07:39:32 UTC

linux-esx-drivers-intel-i40e-docs-2.30.18-2.0612112001.ph5.x86_64.rpm | size : 40K , sha256 : 76fd8eeeee96200b8f0a30f867abec249895a6af5cc381a65131d07960f45726 , build time : Thu, 08 Oct 2026 07:39:32 UTC

linux-esx-drivers-intel-iavf-4.13.16-2.0612112001.ph5.x86_64.rpm | size : 100K , sha256 : d16d9773d46219258b08e9657db6b53f0e387e178425de092508aa7b4883e128 , build time : Thu, 08 Oct 2026 07:39:15 UTC

linux-esx-drivers-intel-iavf-docs-4.13.16-2.0612112001.ph5.x86_64.rpm | size : 20K , sha256 : 421e322171b9c75b8d36222883f61e29e34e26442272c509eeda22ad28899c00 , build time : Thu, 08 Oct 2026 07:39:15 UTC

linux-esx-drivers-intel-ice-2.3.10-2.0612112001.ph5.x86_64.rpm | size : 472K , sha256 : 5ebc74331c5f311244856619406d7051e55b8a21466641d62c0e09ecd9906116 , build time : Thu, 08 Oct 2026 07:39:24 UTC

linux-esx-drivers-intel-ice-docs-2.3.10-2.0612112001.ph5.x86_64.rpm | size : 52K , sha256 : dbcadcfd22ffb0a08fe42c4bc9c7ee82ede03d07540cec537aca637cd8da93bc , build time : Thu, 08 Oct 2026 07:39:24 UTC

linux-python3-perf-6.12.112-1.ph5.x86_64.rpm | size : 1.7M , sha256 : 0c1188f7cfa309d5678249d05e496444299cd0ae3baa49137d24eabf63ba791d , build time : Thu, 08 Oct 2026 07:09:30 UTC

linux-tools-6.12.112-1.ph5.x86_64.rpm | size : 2.4M , sha256 : 27658eca768315c72a3e98dcdf92d95772b70a74674e7cdc09866f5c4d5103e7 , build time : Thu, 08 Oct 2026 07:09:30 UTC

linux-esx-6.12.112-1.ph5.x86_64.rpm | size : 19M , sha256 : 46126db3385cac66d873d101880c5bbae7d1e26d9de329a432684c8558bd478a , build time : Thu, 08 Oct 2026 07:09:25 UTC

linux-esx-devel-6.12.112-1.ph5.x86_64.rpm | size : 13M , sha256 : caa6ffde80000c47232ce1f2f966488b7f50b9918e02d6a6cc5720310306137c , build time : Thu, 08 Oct 2026 07:09:25 UTC

linux-esx-docs-6.12.112-1.ph5.x86_64.rpm | size : 11M , sha256 : 49758111096f3aea43083c7c4309a59f73f5b3ea8585416ccd2e03c404158498 , build time : Thu, 08 Oct 2026 07:09:25 UTC

linux-esx-drivers-bcm-bnxt_en-238.1.138.5-1.0612112001.ph5.x86_64.rpm | size : 556K , sha256 : 3bc58672a614ac94fcd0ca83999ec135c4b6f1a035833531baf045c9f5327e58 , build time : Thu, 08 Oct 2026 07:39:03 UTC

linux-esx-drivers-intel-i40e-2.30.18-2.0612112001.ph5.x86_64.rpm | size : 228K , sha256 : 3a0cbaaa174d785562d5db7b1cb58ff3e96627d3e44c76c782e58785cc96dd6c , build time : Thu, 08 Oct 2026 07:39:32 UTC

linux-esx-drivers-intel-i40e-docs-2.30.18-2.0612112001.ph5.x86_64.rpm | size : 40K , sha256 : 76fd8eeeee96200b8f0a30f867abec249895a6af5cc381a65131d07960f45726 , build time : Thu, 08 Oct 2026 07:39:32 UTC

linux-esx-drivers-intel-iavf-4.13.16-2.0612112001.ph5.x86_64.rpm | size : 100K , sha256 : d16d9773d46219258b08e9657db6b53f0e387e178425de092508aa7b4883e128 , build time : Thu, 08 Oct 2026 07:39:15 UTC

linux-esx-drivers-intel-iavf-docs-4.13.16-2.0612112001.ph5.x86_64.rpm | size : 20K , sha256 : 421e322171b9c75b8d36222883f61e29e34e26442272c509eeda22ad28899c00 , build time : Thu, 08 Oct 2026 07:39:15 UTC

linux-esx-drivers-intel-ice-2.3.10-2.0612112001.ph5.x86_64.rpm | size : 472K , sha256 : 5ebc74331c5f311244856619406d7051e55b8a21466641d62c0e09ecd9906116 , build time : Thu, 08 Oct 2026 07:39:24 UTC

linux-esx-drivers-intel-ice-docs-2.3.10-2.0612112001.ph5.x86_64.rpm | size : 52K , sha256 : dbcadcfd22ffb0a08fe42c4bc9c7ee82ede03d07540cec537aca637cd8da93bc , build time : Thu, 08 Oct 2026 07:39:24 UTC
