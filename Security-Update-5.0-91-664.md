



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2025-5.0-91-0664

Type            : Security

Severity        : ['Critical', 'Important', 'Moderate']

Issue date      : 2025-10-31

Affected Release: 5.0-91

## Details

Updates of ['ImageMagick', 'linux-rt', 'linux-esx', 'linux', 'strongswan'] packages of Photon OS have been released.
## Affected Packages

### Critical

ImageMagick - ['[CVE-2025-53014](https://nvd.nist.gov/vuln/detail/CVE-2025-53014)', '[CVE-2025-57807](https://nvd.nist.gov/vuln/detail/CVE-2025-57807)', '[CVE-2025-53101](https://nvd.nist.gov/vuln/detail/CVE-2025-53101)']

### Important

ImageMagick - ['[CVE-2025-53015](https://nvd.nist.gov/vuln/detail/CVE-2025-53015)', '[CVE-2025-55212](https://nvd.nist.gov/vuln/detail/CVE-2025-55212)', '[CVE-2025-55298](https://nvd.nist.gov/vuln/detail/CVE-2025-55298)', '[CVE-2025-53019](https://nvd.nist.gov/vuln/detail/CVE-2025-53019)', '[CVE-2025-62171](https://nvd.nist.gov/vuln/detail/CVE-2025-62171)', '[CVE-2025-55154](https://nvd.nist.gov/vuln/detail/CVE-2025-55154)', '[CVE-2025-43965](https://nvd.nist.gov/vuln/detail/CVE-2025-43965)', '[CVE-2025-57803](https://nvd.nist.gov/vuln/detail/CVE-2025-57803)']

strongswan - ['[BDSA-2025-14741](https://nvd.nist.gov/vuln/detail/BDSA-2025-14741)', '[CVE-2025-62291](https://nvd.nist.gov/vuln/detail/CVE-2025-62291)']

### Moderate

ImageMagick - ['[CVE-2025-55005](https://nvd.nist.gov/vuln/detail/CVE-2025-55005)', '[CVE-2025-55160](https://nvd.nist.gov/vuln/detail/CVE-2025-55160)', '[CVE-2025-55004](https://nvd.nist.gov/vuln/detail/CVE-2025-55004)', '[CVE-2025-46393](https://nvd.nist.gov/vuln/detail/CVE-2025-46393)', '[CVE-2025-62594](https://nvd.nist.gov/vuln/detail/CVE-2025-62594)']

linux-rt - ['[CVE-2023-47233](https://nvd.nist.gov/vuln/detail/CVE-2023-47233)']

linux-esx - ['[CVE-2023-47233](https://nvd.nist.gov/vuln/detail/CVE-2023-47233)', '[CVE-2024-49922](https://nvd.nist.gov/vuln/detail/CVE-2024-49922)', '[CVE-2024-49968](https://nvd.nist.gov/vuln/detail/CVE-2024-49968)', '[CVE-2024-49988](https://nvd.nist.gov/vuln/detail/CVE-2024-49988)']

linux - ['[CVE-2023-47233](https://nvd.nist.gov/vuln/detail/CVE-2023-47233)', '[CVE-2024-49922](https://nvd.nist.gov/vuln/detail/CVE-2024-49922)', '[CVE-2024-49968](https://nvd.nist.gov/vuln/detail/CVE-2024-49968)', '[CVE-2024-49988](https://nvd.nist.gov/vuln/detail/CVE-2024-49988)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux-rt', 'linux-esx', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information

ImageMagick-7.1.2.8-1.ph5.x86_64.rpm | size : 64K , sha256 : 210abd5694e98b3cb3a454e302169e47a1b793d990fdc149b1bc804f89dc5718 , build time : Fri, 31 Oct 2025 07:48:44 UTC

ImageMagick-c++-7.1.2.8-1.ph5.x86_64.rpm | size : 180K , sha256 : ba37cb032bfd577f70093657f7a25492d4b62061f400367ce29968da04115ba3 , build time : Fri, 31 Oct 2025 07:48:44 UTC

ImageMagick-c++-devel-7.1.2.8-1.ph5.x86_64.rpm | size : 60K , sha256 : ec05eadfdec0f33d2d547eba67e11a6a8aa724f30b60d2c604a43b653f0e6baa , build time : Fri, 31 Oct 2025 07:48:44 UTC

ImageMagick-devel-7.1.2.8-1.ph5.x86_64.rpm | size : 92K , sha256 : 24bdc56710cc972fbe90c289d1fa698f4523a16c2cd9cce5dbff2c4d9b3d6564 , build time : Fri, 31 Oct 2025 07:48:44 UTC

ImageMagick-doc-7.1.2.8-1.ph5.x86_64.rpm | size : 5.9M , sha256 : 489977c3ffefdcd7de2124c4d58fcf71bba0fa3f4c12379e729deb1a8270220c , build time : Fri, 31 Oct 2025 07:48:44 UTC

ImageMagick-libs-7.1.2.8-1.ph5.x86_64.rpm | size : 1.8M , sha256 : c36f486b001aedbff31a575bcb9672bc515117ddc40f9ada2bfac8ba7f80a5ac , build time : Fri, 31 Oct 2025 07:48:44 UTC

linux-rt-6.1.157-3.ph5.x86_64.rpm | size : 33M , sha256 : b2c3ecc8917b8e45a63785cd0c919bbe3d463d3164a553612f9849a245ea7f74 , build time : Fri, 31 Oct 2025 07:40:00 UTC

linux-rt-devel-6.1.157-3.ph5.x86_64.rpm | size : 12M , sha256 : 76bcc954360d22aa4a8cbe7e708aedf4174007aa06d18db0f50f88426fab1b5c , build time : Fri, 31 Oct 2025 07:40:00 UTC

linux-rt-docs-6.1.157-3.ph5.x86_64.rpm | size : 9.3M , sha256 : e578a4103aca390f22824d5edaafb603269d4d3337ab4139db0f41278165ea72 , build time : Fri, 31 Oct 2025 07:40:00 UTC

linux-rt-stalld-ebpf-plugin-6.1.157-3.ph5.x86_64.rpm | size : 80K , sha256 : 403403e1a692a3c712da89026922519d9983f98e3e0bea0b64f9fdfb6f9d5555 , build time : Fri, 31 Oct 2025 07:40:00 UTC

linux-esx-6.1.157-3.ph5.x86_64.rpm | size : 17M , sha256 : 27699e49be9dc8fa2ead08374210234d7304335d9487d9d62ba19761a1bbdfb4 , build time : Fri, 31 Oct 2025 07:39:57 UTC

linux-esx-devel-6.1.157-3.ph5.x86_64.rpm | size : 12M , sha256 : e51cc8f5f3510cea41024337433670faa2de48130cb69129a4bf3bae5fd028cd , build time : Fri, 31 Oct 2025 07:39:57 UTC

linux-esx-docs-6.1.157-3.ph5.x86_64.rpm | size : 9.3M , sha256 : fe7d2aebd4a270a1735f8f3116d80e1f493a54f1a994c6d63c212d8205617d1b , build time : Fri, 31 Oct 2025 07:39:57 UTC

linux-6.1.157-3.ph5.x86_64.rpm | size : 46M , sha256 : c16041997eed867e4a2440bc925e680a2dc9efa79b91c8054ef902634ea1d5db , build time : Fri, 31 Oct 2025 07:39:59 UTC

linux-devel-6.1.157-3.ph5.x86_64.rpm | size : 13M , sha256 : 9cabc44838029eb71739823984ff32ee650d7a85d834c1c8e9af09826defbd74 , build time : Fri, 31 Oct 2025 07:39:59 UTC

linux-docs-6.1.157-3.ph5.x86_64.rpm | size : 9.3M , sha256 : abd124c256c24ab44cd16061bdf716d237f69d7eb7d26c431a075929a22af4f2 , build time : Fri, 31 Oct 2025 07:39:59 UTC

linux-drivers-gpu-6.1.157-3.ph5.x86_64.rpm | size : 5.2M , sha256 : 07cdc38428baadf8e984a1f29c942aeea1416964cf62f30a68c7f612086a2406 , build time : Fri, 31 Oct 2025 07:39:59 UTC

linux-drivers-sound-6.1.157-3.ph5.x86_64.rpm | size : 1012K , sha256 : d4b1b6abd3339346e0ce12db19cac44be04c930ca2077a649a40095c28a26e08 , build time : Fri, 31 Oct 2025 07:39:59 UTC

linux-esx-6.1.157-3.ph5.x86_64.rpm | size : 17M , sha256 : 27699e49be9dc8fa2ead08374210234d7304335d9487d9d62ba19761a1bbdfb4 , build time : Fri, 31 Oct 2025 07:39:57 UTC

linux-esx-devel-6.1.157-3.ph5.x86_64.rpm | size : 12M , sha256 : e51cc8f5f3510cea41024337433670faa2de48130cb69129a4bf3bae5fd028cd , build time : Fri, 31 Oct 2025 07:39:57 UTC

linux-esx-docs-6.1.157-3.ph5.x86_64.rpm | size : 9.3M , sha256 : fe7d2aebd4a270a1735f8f3116d80e1f493a54f1a994c6d63c212d8205617d1b , build time : Fri, 31 Oct 2025 07:39:57 UTC

linux-python3-perf-6.1.157-3.ph5.x86_64.rpm | size : 216K , sha256 : 43e00f6b02c175617d472e9ee5a40563886dc7495295d882f7df4493269ac525 , build time : Fri, 31 Oct 2025 07:39:59 UTC

linux-rt-6.1.157-3.ph5.x86_64.rpm | size : 33M , sha256 : b2c3ecc8917b8e45a63785cd0c919bbe3d463d3164a553612f9849a245ea7f74 , build time : Fri, 31 Oct 2025 07:40:00 UTC

linux-rt-devel-6.1.157-3.ph5.x86_64.rpm | size : 12M , sha256 : 76bcc954360d22aa4a8cbe7e708aedf4174007aa06d18db0f50f88426fab1b5c , build time : Fri, 31 Oct 2025 07:40:00 UTC

linux-rt-docs-6.1.157-3.ph5.x86_64.rpm | size : 9.3M , sha256 : e578a4103aca390f22824d5edaafb603269d4d3337ab4139db0f41278165ea72 , build time : Fri, 31 Oct 2025 07:40:00 UTC

linux-rt-stalld-ebpf-plugin-6.1.157-3.ph5.x86_64.rpm | size : 80K , sha256 : 403403e1a692a3c712da89026922519d9983f98e3e0bea0b64f9fdfb6f9d5555 , build time : Fri, 31 Oct 2025 07:40:00 UTC

linux-tools-6.1.157-3.ph5.x86_64.rpm | size : 2.1M , sha256 : b281737b53350d24a7485d53f717c3c349871999ac2d5a37d034c3d59e958d64 , build time : Fri, 31 Oct 2025 07:39:59 UTC

strongswan-5.9.8-6.ph5.x86_64.rpm | size : 1.2M , sha256 : e8b83a48a98269e29a06d2962acf0de82b8cd5549286156cccedc34e544a7765 , build time : Fri, 31 Oct 2025 07:39:29 UTC
