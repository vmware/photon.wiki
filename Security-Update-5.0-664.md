



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2025-5.0-0664
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2025-10-31
  
Affected Release: 5.0

## Details
  
Updates of ['linux-esx', 'linux-rt', 'strongswan', 'ImageMagick', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
strongswan - ['[BDSA-2025-14741](https://nvd.nist.gov/vuln/detail/BDSA-2025-14741)']
  
ImageMagick - ['[CVE-2025-57807](https://nvd.nist.gov/vuln/detail/CVE-2025-57807)', '[CVE-2025-53014](https://nvd.nist.gov/vuln/detail/CVE-2025-53014)', '[CVE-2025-53101](https://nvd.nist.gov/vuln/detail/CVE-2025-53101)']

### Important
  
strongswan - ['[CVE-2025-62291](https://nvd.nist.gov/vuln/detail/CVE-2025-62291)']
  
ImageMagick - ['[CVE-2025-43965](https://nvd.nist.gov/vuln/detail/CVE-2025-43965)', '[CVE-2025-53015](https://nvd.nist.gov/vuln/detail/CVE-2025-53015)', '[CVE-2025-55154](https://nvd.nist.gov/vuln/detail/CVE-2025-55154)', '[CVE-2025-62171](https://nvd.nist.gov/vuln/detail/CVE-2025-62171)', '[CVE-2025-57803](https://nvd.nist.gov/vuln/detail/CVE-2025-57803)', '[CVE-2025-55212](https://nvd.nist.gov/vuln/detail/CVE-2025-55212)', '[CVE-2025-55298](https://nvd.nist.gov/vuln/detail/CVE-2025-55298)', '[CVE-2025-53019](https://nvd.nist.gov/vuln/detail/CVE-2025-53019)']

### Moderate
  
linux-esx - ['[CVE-2023-47233](https://nvd.nist.gov/vuln/detail/CVE-2023-47233)', '[CVE-2024-49968](https://nvd.nist.gov/vuln/detail/CVE-2024-49968)', '[CVE-2024-49922](https://nvd.nist.gov/vuln/detail/CVE-2024-49922)', '[CVE-2024-49988](https://nvd.nist.gov/vuln/detail/CVE-2024-49988)']
  
linux-rt - ['[CVE-2023-47233](https://nvd.nist.gov/vuln/detail/CVE-2023-47233)']
  
ImageMagick - ['[CVE-2025-55004](https://nvd.nist.gov/vuln/detail/CVE-2025-55004)', '[CVE-2025-46393](https://nvd.nist.gov/vuln/detail/CVE-2025-46393)', '[CVE-2025-55160](https://nvd.nist.gov/vuln/detail/CVE-2025-55160)', '[CVE-2025-62594](https://nvd.nist.gov/vuln/detail/CVE-2025-62594)', '[CVE-2025-55005](https://nvd.nist.gov/vuln/detail/CVE-2025-55005)']
  
linux - ['[CVE-2023-47233](https://nvd.nist.gov/vuln/detail/CVE-2023-47233)', '[CVE-2024-49968](https://nvd.nist.gov/vuln/detail/CVE-2024-49968)', '[CVE-2024-49922](https://nvd.nist.gov/vuln/detail/CVE-2024-49922)', '[CVE-2024-49988](https://nvd.nist.gov/vuln/detail/CVE-2024-49988)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-esx', 'linux-rt', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-esx-6.1.157-3.ph5.x86_64.rpm | size : 17M , sha256 : 27699e49be9dc8fa2ead08374210234d7304335d9487d9d62ba19761a1bbdfb4 , build time : Fri, 31 Oct 2025 07:39:57 UTC
  
linux-esx-devel-6.1.157-3.ph5.x86_64.rpm | size : 12M , sha256 : e51cc8f5f3510cea41024337433670faa2de48130cb69129a4bf3bae5fd028cd , build time : Fri, 31 Oct 2025 07:39:57 UTC
  
linux-esx-docs-6.1.157-3.ph5.x86_64.rpm | size : 9.3M , sha256 : fe7d2aebd4a270a1735f8f3116d80e1f493a54f1a994c6d63c212d8205617d1b , build time : Fri, 31 Oct 2025 07:39:57 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-8.0601157003.ph5.x86_64.rpm | size : 232K , sha256 : e0b5d8922b5820a95e4c88c35fe9b87ec5e3a96dd8b86ba55e550c2f4e00426c , build time : Fri, 31 Oct 2025 08:12:12 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-8.0601157003.ph5.x86_64.rpm | size : 12K , sha256 : 95ae9cab95c06f0bd7bdf3030af16ce43640300e4808eccc02db8f75f8b4871e , build time : Fri, 31 Oct 2025 08:12:12 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-8.0601157003.ph5.x86_64.rpm | size : 96K , sha256 : 5cb2542918a00572cf4e529e9c34e916077c558c0c7516232698fa8ada148258 , build time : Fri, 31 Oct 2025 08:12:12 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-8.0601157003.ph5.x86_64.rpm | size : 12K , sha256 : 852d43db6eb5a3a5e5312d72fce606c3e4d57aa16acea811a7863b017f5c04cc , build time : Fri, 31 Oct 2025 08:12:12 UTC
  
linux-esx-drivers-intel-ice-1.13.7-8.0601157003.ph5.x86_64.rpm | size : 456K , sha256 : b0f9d63b03691dfc50dc62ce81d15c4c83177ce0ca1dd1031d2d1858723781bc , build time : Fri, 31 Oct 2025 08:13:04 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-8.0601157003.ph5.x86_64.rpm | size : 12K , sha256 : 5e2fd9712c8b833d3993bdf2eb7ee4655018f8ef7366e978b3686aa8a726824f , build time : Fri, 31 Oct 2025 08:13:04 UTC
  
linux-rt-6.1.157-3.ph5.x86_64.rpm | size : 33M , sha256 : b2c3ecc8917b8e45a63785cd0c919bbe3d463d3164a553612f9849a245ea7f74 , build time : Fri, 31 Oct 2025 07:40:00 UTC
  
linux-rt-devel-6.1.157-3.ph5.x86_64.rpm | size : 12M , sha256 : 76bcc954360d22aa4a8cbe7e708aedf4174007aa06d18db0f50f88426fab1b5c , build time : Fri, 31 Oct 2025 07:40:00 UTC
  
linux-rt-docs-6.1.157-3.ph5.x86_64.rpm | size : 9.3M , sha256 : e578a4103aca390f22824d5edaafb603269d4d3337ab4139db0f41278165ea72 , build time : Fri, 31 Oct 2025 07:40:00 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-8.0601157003.ph5.x86_64.rpm | size : 252K , sha256 : df9b29b59766434e90e5e56a0a1b5eab5f44d2cb7e1b652d5caa7b04e5e29b70 , build time : Fri, 31 Oct 2025 08:25:49 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-8.0601157003.ph5.x86_64.rpm | size : 256K , sha256 : 15488a3227939a038ef21e3d18fd82f8ce681824ca62c162834ab54c6cb307f2 , build time : Fri, 31 Oct 2025 08:25:50 UTC
  
linux-rt-drivers-intel-i40e-2.25.7-6.0601157003.ph5.x86_64.rpm | size : 260K , sha256 : a1ef8cd7c0dd66933e56b5906fcfd2b246673034d9d2b12aa61d95413c4cb76f , build time : Fri, 31 Oct 2025 08:25:50 UTC
  
linux-rt-drivers-intel-i40e-docs-2.22.18-8.0601157003.ph5.x86_64.rpm | size : 12K , sha256 : 0b3420bebae8750614273f173caeb319451763ec208e6116a3ae870fffd48b2b , build time : Fri, 31 Oct 2025 08:25:49 UTC
  
linux-rt-drivers-intel-i40e-docs-2.23.17-8.0601157003.ph5.x86_64.rpm | size : 12K , sha256 : bcd26f8b6786650c5ef4ee7139941c6b3f237c81e088ad92cdfaeb5903e6217b , build time : Fri, 31 Oct 2025 08:25:50 UTC
  
linux-rt-drivers-intel-i40e-docs-2.25.7-6.0601157003.ph5.x86_64.rpm | size : 12K , sha256 : 25abd0ad1043cadcb56020f12e2a714871069e460cdd3ffe852468be0386e677 , build time : Fri, 31 Oct 2025 08:25:50 UTC
  
linux-rt-drivers-intel-iavf-4.11.1-6.0601157003.ph5.x86_64.rpm | size : 108K , sha256 : 5ccf6ccb9404584ca513b8a9b026484035ced33885e8c475b95e7eb8bdc10b38 , build time : Fri, 31 Oct 2025 08:27:00 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-8.0601157003.ph5.x86_64.rpm | size : 88K , sha256 : fb4bcfa2ca8bb96e3ab45d2d3b6fcb08159aeeaa67b54a786eb613bc3b369e08 , build time : Fri, 31 Oct 2025 08:27:07 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-8.0601157003.ph5.x86_64.rpm | size : 100K , sha256 : 6553ebdfc9b35ce49d64f9d98767b931a55a435b27f9e550c6a8609c0d7f1c86 , build time : Fri, 31 Oct 2025 08:27:07 UTC
  
linux-rt-drivers-intel-iavf-4.9.5-8.0601157003.ph5.x86_64.rpm | size : 104K , sha256 : b146491b5d0508b63aa4d87a52578f3a798d89d7bf1b49879cb4c76deeb16d8b , build time : Fri, 31 Oct 2025 08:27:58 UTC
  
linux-rt-drivers-intel-iavf-docs-4.11.1-6.0601157003.ph5.x86_64.rpm | size : 12K , sha256 : 38c22f5c47437ead70f24ddd89f0f10f9106578802246cd71cb2d687a903077b , build time : Fri, 31 Oct 2025 08:27:00 UTC
  
linux-rt-drivers-intel-iavf-docs-4.5.3-8.0601157003.ph5.x86_64.rpm | size : 12K , sha256 : 7862c954f8a0e91b7440e4d759cd06943503a51cc14ccd863470e173e9b5d058 , build time : Fri, 31 Oct 2025 08:27:07 UTC
  
linux-rt-drivers-intel-iavf-docs-4.8.2-8.0601157003.ph5.x86_64.rpm | size : 12K , sha256 : 5d648cd408222a40c8ebb6fd4f5b383c75042462300609e3e334eb5d290e35f6 , build time : Fri, 31 Oct 2025 08:27:07 UTC
  
linux-rt-drivers-intel-iavf-docs-4.9.5-8.0601157003.ph5.x86_64.rpm | size : 12K , sha256 : 0a82f5fa324a45b4c3eba79b472620bd8fd11269ac3d23cca10092adb05b2351 , build time : Fri, 31 Oct 2025 08:27:58 UTC
  
linux-rt-drivers-intel-ice-1.11.14-8.0601157003.ph5.x86_64.rpm | size : 464K , sha256 : 6225aca762c79b509bcf6744e4f8bc507bdada0a2dca498885ba9810aca9dee6 , build time : Fri, 31 Oct 2025 08:27:59 UTC
  
linux-rt-drivers-intel-ice-1.12.7-8.0601157003.ph5.x86_64.rpm | size : 480K , sha256 : ac84d708af35a8f84a3c6a6f34c70f7b2c44e1317d06443c99f01005ec31c114 , build time : Fri, 31 Oct 2025 08:28:07 UTC
  
linux-rt-drivers-intel-ice-1.13.7-8.0601157003.ph5.x86_64.rpm | size : 496K , sha256 : da9fb94ab7ed3311c74a720ecb7742248c02465475bed393c25b95cfe0b8a387 , build time : Fri, 31 Oct 2025 08:28:58 UTC
  
linux-rt-drivers-intel-ice-1.14.9-6.0601157003.ph5.x86_64.rpm | size : 500K , sha256 : 27de5bfd26bff419036cd1b705ab4c6d72dd9c0c83946f4bfe65a640993a3995 , build time : Fri, 31 Oct 2025 08:29:24 UTC
  
linux-rt-drivers-intel-ice-1.9.11-8.0601157003.ph5.x86_64.rpm | size : 420K , sha256 : 803b489d220eb0ce75ba2606b1a53f068ead796b0d5ac8de94da529f200c9713 , build time : Fri, 31 Oct 2025 08:29:38 UTC
  
linux-rt-drivers-intel-ice-docs-1.11.14-8.0601157003.ph5.x86_64.rpm | size : 12K , sha256 : 731025f4bb68b114ac6eb886005f6a74615714b7b32fe71e6489ff2c224f611c , build time : Fri, 31 Oct 2025 08:27:59 UTC
  
linux-rt-drivers-intel-ice-docs-1.12.7-8.0601157003.ph5.x86_64.rpm | size : 12K , sha256 : 8e1eef759a8d56ddf2d7118afe9e413d01e6c196ae25b09ee21a925649a1957a , build time : Fri, 31 Oct 2025 08:28:07 UTC
  
linux-rt-drivers-intel-ice-docs-1.13.7-8.0601157003.ph5.x86_64.rpm | size : 12K , sha256 : d1f1992dfeb5966555ffe08f1d0af8a940c5c6cfe6a5a61abb5380b6ebc85041 , build time : Fri, 31 Oct 2025 08:28:58 UTC
  
linux-rt-drivers-intel-ice-docs-1.14.9-6.0601157003.ph5.x86_64.rpm | size : 52K , sha256 : ab60f5d9c862ebebf949fde38132cab90ad69f36bb48539defd26ea2556a698f , build time : Fri, 31 Oct 2025 08:29:24 UTC
  
linux-rt-drivers-intel-ice-docs-1.9.11-8.0601157003.ph5.x86_64.rpm | size : 12K , sha256 : c18b48db7f73892b27d719f23babd15635595cfc3264526cf00da667c58b5a60 , build time : Fri, 31 Oct 2025 08:29:38 UTC
  
linux-rt-stalld-ebpf-plugin-6.1.157-3.ph5.x86_64.rpm | size : 80K , sha256 : 403403e1a692a3c712da89026922519d9983f98e3e0bea0b64f9fdfb6f9d5555 , build time : Fri, 31 Oct 2025 07:40:00 UTC
  
strongswan-5.9.8-6.ph5.x86_64.rpm | size : 1.2M , sha256 : e8b83a48a98269e29a06d2962acf0de82b8cd5549286156cccedc34e544a7765 , build time : Fri, 31 Oct 2025 07:39:29 UTC
  
ImageMagick-7.1.2.8-1.ph5.x86_64.rpm | size : 64K , sha256 : 210abd5694e98b3cb3a454e302169e47a1b793d990fdc149b1bc804f89dc5718 , build time : Fri, 31 Oct 2025 07:48:44 UTC
  
ImageMagick-c++-7.1.2.8-1.ph5.x86_64.rpm | size : 180K , sha256 : ba37cb032bfd577f70093657f7a25492d4b62061f400367ce29968da04115ba3 , build time : Fri, 31 Oct 2025 07:48:44 UTC
  
ImageMagick-c++-devel-7.1.2.8-1.ph5.x86_64.rpm | size : 60K , sha256 : ec05eadfdec0f33d2d547eba67e11a6a8aa724f30b60d2c604a43b653f0e6baa , build time : Fri, 31 Oct 2025 07:48:44 UTC
  
ImageMagick-devel-7.1.2.8-1.ph5.x86_64.rpm | size : 92K , sha256 : 24bdc56710cc972fbe90c289d1fa698f4523a16c2cd9cce5dbff2c4d9b3d6564 , build time : Fri, 31 Oct 2025 07:48:44 UTC
  
ImageMagick-doc-7.1.2.8-1.ph5.x86_64.rpm | size : 5.9M , sha256 : 489977c3ffefdcd7de2124c4d58fcf71bba0fa3f4c12379e729deb1a8270220c , build time : Fri, 31 Oct 2025 07:48:44 UTC
  
ImageMagick-libs-7.1.2.8-1.ph5.x86_64.rpm | size : 1.8M , sha256 : c36f486b001aedbff31a575bcb9672bc515117ddc40f9ada2bfac8ba7f80a5ac , build time : Fri, 31 Oct 2025 07:48:44 UTC
  
linux-6.1.157-3.ph5.x86_64.rpm | size : 46M , sha256 : c16041997eed867e4a2440bc925e680a2dc9efa79b91c8054ef902634ea1d5db , build time : Fri, 31 Oct 2025 07:39:59 UTC
  
linux-devel-6.1.157-3.ph5.x86_64.rpm | size : 13M , sha256 : 9cabc44838029eb71739823984ff32ee650d7a85d834c1c8e9af09826defbd74 , build time : Fri, 31 Oct 2025 07:39:59 UTC
  
linux-docs-6.1.157-3.ph5.x86_64.rpm | size : 9.3M , sha256 : abd124c256c24ab44cd16061bdf716d237f69d7eb7d26c431a075929a22af4f2 , build time : Fri, 31 Oct 2025 07:39:59 UTC
  
linux-drivers-gpu-6.1.157-3.ph5.x86_64.rpm | size : 5.2M , sha256 : 07cdc38428baadf8e984a1f29c942aeea1416964cf62f30a68c7f612086a2406 , build time : Fri, 31 Oct 2025 07:39:59 UTC
  
linux-drivers-intel-i40e-2.22.18-8.0601157003.ph5.x86_64.rpm | size : 268K , sha256 : e720ad40e168161c87be726a62764731a423153049a9bcaee2c95780ed727032 , build time : Fri, 31 Oct 2025 08:34:38 UTC
  
linux-drivers-intel-i40e-docs-2.22.18-8.0601157003.ph5.x86_64.rpm | size : 12K , sha256 : 586156af53b4dbf8ad47b4837606e296a06b6e1b149f44031a55724da2a069cf , build time : Fri, 31 Oct 2025 08:34:38 UTC
  
linux-drivers-intel-iavf-4.9.5-8.0601157003.ph5.x86_64.rpm | size : 108K , sha256 : 7d8258ddf6043944f013b8269fde6ce94f83ad7e2cf289aab8bded8bee590867 , build time : Fri, 31 Oct 2025 08:34:38 UTC
  
linux-drivers-intel-iavf-docs-4.9.5-8.0601157003.ph5.x86_64.rpm | size : 12K , sha256 : 03c7cfafa82f2041170fc26ac3d9bb16b4588d5c92e2eb901a8d2ed8d89a3527 , build time : Fri, 31 Oct 2025 08:34:38 UTC
  
linux-drivers-intel-ice-1.13.7-8.0601157003.ph5.x86_64.rpm | size : 528K , sha256 : 9537d1f77b576d6e090a404cb2285f8841ec6d78497177c824259202ccacbe78 , build time : Fri, 31 Oct 2025 08:34:38 UTC
  
linux-drivers-intel-ice-docs-1.13.7-8.0601157003.ph5.x86_64.rpm | size : 12K , sha256 : 3c6f79738535bd12ee09c1c9c6b2539f3f64550083d0abb89532da9cded00315 , build time : Fri, 31 Oct 2025 08:34:38 UTC
  
linux-drivers-sound-6.1.157-3.ph5.x86_64.rpm | size : 1012K , sha256 : d4b1b6abd3339346e0ce12db19cac44be04c930ca2077a649a40095c28a26e08 , build time : Fri, 31 Oct 2025 07:39:59 UTC
  
linux-esx-6.1.157-3.ph5.x86_64.rpm | size : 17M , sha256 : 27699e49be9dc8fa2ead08374210234d7304335d9487d9d62ba19761a1bbdfb4 , build time : Fri, 31 Oct 2025 07:39:57 UTC
  
linux-esx-devel-6.1.157-3.ph5.x86_64.rpm | size : 12M , sha256 : e51cc8f5f3510cea41024337433670faa2de48130cb69129a4bf3bae5fd028cd , build time : Fri, 31 Oct 2025 07:39:57 UTC
  
linux-esx-docs-6.1.157-3.ph5.x86_64.rpm | size : 9.3M , sha256 : fe7d2aebd4a270a1735f8f3116d80e1f493a54f1a994c6d63c212d8205617d1b , build time : Fri, 31 Oct 2025 07:39:57 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-8.0601157003.ph5.x86_64.rpm | size : 232K , sha256 : e0b5d8922b5820a95e4c88c35fe9b87ec5e3a96dd8b86ba55e550c2f4e00426c , build time : Fri, 31 Oct 2025 08:12:12 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-8.0601157003.ph5.x86_64.rpm | size : 12K , sha256 : 95ae9cab95c06f0bd7bdf3030af16ce43640300e4808eccc02db8f75f8b4871e , build time : Fri, 31 Oct 2025 08:12:12 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-8.0601157003.ph5.x86_64.rpm | size : 96K , sha256 : 5cb2542918a00572cf4e529e9c34e916077c558c0c7516232698fa8ada148258 , build time : Fri, 31 Oct 2025 08:12:12 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-8.0601157003.ph5.x86_64.rpm | size : 12K , sha256 : 852d43db6eb5a3a5e5312d72fce606c3e4d57aa16acea811a7863b017f5c04cc , build time : Fri, 31 Oct 2025 08:12:12 UTC
  
linux-esx-drivers-intel-ice-1.13.7-8.0601157003.ph5.x86_64.rpm | size : 456K , sha256 : b0f9d63b03691dfc50dc62ce81d15c4c83177ce0ca1dd1031d2d1858723781bc , build time : Fri, 31 Oct 2025 08:13:04 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-8.0601157003.ph5.x86_64.rpm | size : 12K , sha256 : 5e2fd9712c8b833d3993bdf2eb7ee4655018f8ef7366e978b3686aa8a726824f , build time : Fri, 31 Oct 2025 08:13:04 UTC
  
linux-python3-perf-6.1.157-3.ph5.x86_64.rpm | size : 216K , sha256 : 43e00f6b02c175617d472e9ee5a40563886dc7495295d882f7df4493269ac525 , build time : Fri, 31 Oct 2025 07:39:59 UTC
  
linux-rt-6.1.157-3.ph5.x86_64.rpm | size : 33M , sha256 : b2c3ecc8917b8e45a63785cd0c919bbe3d463d3164a553612f9849a245ea7f74 , build time : Fri, 31 Oct 2025 07:40:00 UTC
  
linux-rt-devel-6.1.157-3.ph5.x86_64.rpm | size : 12M , sha256 : 76bcc954360d22aa4a8cbe7e708aedf4174007aa06d18db0f50f88426fab1b5c , build time : Fri, 31 Oct 2025 07:40:00 UTC
  
linux-rt-docs-6.1.157-3.ph5.x86_64.rpm | size : 9.3M , sha256 : e578a4103aca390f22824d5edaafb603269d4d3337ab4139db0f41278165ea72 , build time : Fri, 31 Oct 2025 07:40:00 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-8.0601157003.ph5.x86_64.rpm | size : 252K , sha256 : df9b29b59766434e90e5e56a0a1b5eab5f44d2cb7e1b652d5caa7b04e5e29b70 , build time : Fri, 31 Oct 2025 08:25:49 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-8.0601157003.ph5.x86_64.rpm | size : 256K , sha256 : 15488a3227939a038ef21e3d18fd82f8ce681824ca62c162834ab54c6cb307f2 , build time : Fri, 31 Oct 2025 08:25:50 UTC
  
linux-rt-drivers-intel-i40e-2.25.7-6.0601157003.ph5.x86_64.rpm | size : 260K , sha256 : a1ef8cd7c0dd66933e56b5906fcfd2b246673034d9d2b12aa61d95413c4cb76f , build time : Fri, 31 Oct 2025 08:25:50 UTC
  
linux-rt-drivers-intel-i40e-docs-2.22.18-8.0601157003.ph5.x86_64.rpm | size : 12K , sha256 : 0b3420bebae8750614273f173caeb319451763ec208e6116a3ae870fffd48b2b , build time : Fri, 31 Oct 2025 08:25:49 UTC
  
linux-rt-drivers-intel-i40e-docs-2.23.17-8.0601157003.ph5.x86_64.rpm | size : 12K , sha256 : bcd26f8b6786650c5ef4ee7139941c6b3f237c81e088ad92cdfaeb5903e6217b , build time : Fri, 31 Oct 2025 08:25:50 UTC
  
linux-rt-drivers-intel-i40e-docs-2.25.7-6.0601157003.ph5.x86_64.rpm | size : 12K , sha256 : 25abd0ad1043cadcb56020f12e2a714871069e460cdd3ffe852468be0386e677 , build time : Fri, 31 Oct 2025 08:25:50 UTC
  
linux-rt-drivers-intel-iavf-4.11.1-6.0601157003.ph5.x86_64.rpm | size : 108K , sha256 : 5ccf6ccb9404584ca513b8a9b026484035ced33885e8c475b95e7eb8bdc10b38 , build time : Fri, 31 Oct 2025 08:27:00 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-8.0601157003.ph5.x86_64.rpm | size : 88K , sha256 : fb4bcfa2ca8bb96e3ab45d2d3b6fcb08159aeeaa67b54a786eb613bc3b369e08 , build time : Fri, 31 Oct 2025 08:27:07 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-8.0601157003.ph5.x86_64.rpm | size : 100K , sha256 : 6553ebdfc9b35ce49d64f9d98767b931a55a435b27f9e550c6a8609c0d7f1c86 , build time : Fri, 31 Oct 2025 08:27:07 UTC
  
linux-rt-drivers-intel-iavf-4.9.5-8.0601157003.ph5.x86_64.rpm | size : 104K , sha256 : b146491b5d0508b63aa4d87a52578f3a798d89d7bf1b49879cb4c76deeb16d8b , build time : Fri, 31 Oct 2025 08:27:58 UTC
  
linux-rt-drivers-intel-iavf-docs-4.11.1-6.0601157003.ph5.x86_64.rpm | size : 12K , sha256 : 38c22f5c47437ead70f24ddd89f0f10f9106578802246cd71cb2d687a903077b , build time : Fri, 31 Oct 2025 08:27:00 UTC
  
linux-rt-drivers-intel-iavf-docs-4.5.3-8.0601157003.ph5.x86_64.rpm | size : 12K , sha256 : 7862c954f8a0e91b7440e4d759cd06943503a51cc14ccd863470e173e9b5d058 , build time : Fri, 31 Oct 2025 08:27:07 UTC
  
linux-rt-drivers-intel-iavf-docs-4.8.2-8.0601157003.ph5.x86_64.rpm | size : 12K , sha256 : 5d648cd408222a40c8ebb6fd4f5b383c75042462300609e3e334eb5d290e35f6 , build time : Fri, 31 Oct 2025 08:27:07 UTC
  
linux-rt-drivers-intel-iavf-docs-4.9.5-8.0601157003.ph5.x86_64.rpm | size : 12K , sha256 : 0a82f5fa324a45b4c3eba79b472620bd8fd11269ac3d23cca10092adb05b2351 , build time : Fri, 31 Oct 2025 08:27:58 UTC
  
linux-rt-drivers-intel-ice-1.11.14-8.0601157003.ph5.x86_64.rpm | size : 464K , sha256 : 6225aca762c79b509bcf6744e4f8bc507bdada0a2dca498885ba9810aca9dee6 , build time : Fri, 31 Oct 2025 08:27:59 UTC
  
linux-rt-drivers-intel-ice-1.12.7-8.0601157003.ph5.x86_64.rpm | size : 480K , sha256 : ac84d708af35a8f84a3c6a6f34c70f7b2c44e1317d06443c99f01005ec31c114 , build time : Fri, 31 Oct 2025 08:28:07 UTC
  
linux-rt-drivers-intel-ice-1.13.7-8.0601157003.ph5.x86_64.rpm | size : 496K , sha256 : da9fb94ab7ed3311c74a720ecb7742248c02465475bed393c25b95cfe0b8a387 , build time : Fri, 31 Oct 2025 08:28:58 UTC
  
linux-rt-drivers-intel-ice-1.14.9-6.0601157003.ph5.x86_64.rpm | size : 500K , sha256 : 27de5bfd26bff419036cd1b705ab4c6d72dd9c0c83946f4bfe65a640993a3995 , build time : Fri, 31 Oct 2025 08:29:24 UTC
  
linux-rt-drivers-intel-ice-1.9.11-8.0601157003.ph5.x86_64.rpm | size : 420K , sha256 : 803b489d220eb0ce75ba2606b1a53f068ead796b0d5ac8de94da529f200c9713 , build time : Fri, 31 Oct 2025 08:29:38 UTC
  
linux-rt-drivers-intel-ice-docs-1.11.14-8.0601157003.ph5.x86_64.rpm | size : 12K , sha256 : 731025f4bb68b114ac6eb886005f6a74615714b7b32fe71e6489ff2c224f611c , build time : Fri, 31 Oct 2025 08:27:59 UTC
  
linux-rt-drivers-intel-ice-docs-1.12.7-8.0601157003.ph5.x86_64.rpm | size : 12K , sha256 : 8e1eef759a8d56ddf2d7118afe9e413d01e6c196ae25b09ee21a925649a1957a , build time : Fri, 31 Oct 2025 08:28:07 UTC
  
linux-rt-drivers-intel-ice-docs-1.13.7-8.0601157003.ph5.x86_64.rpm | size : 12K , sha256 : d1f1992dfeb5966555ffe08f1d0af8a940c5c6cfe6a5a61abb5380b6ebc85041 , build time : Fri, 31 Oct 2025 08:28:58 UTC
  
linux-rt-drivers-intel-ice-docs-1.14.9-6.0601157003.ph5.x86_64.rpm | size : 52K , sha256 : ab60f5d9c862ebebf949fde38132cab90ad69f36bb48539defd26ea2556a698f , build time : Fri, 31 Oct 2025 08:29:24 UTC
  
linux-rt-drivers-intel-ice-docs-1.9.11-8.0601157003.ph5.x86_64.rpm | size : 12K , sha256 : c18b48db7f73892b27d719f23babd15635595cfc3264526cf00da667c58b5a60 , build time : Fri, 31 Oct 2025 08:29:38 UTC
  
linux-rt-stalld-ebpf-plugin-6.1.157-3.ph5.x86_64.rpm | size : 80K , sha256 : 403403e1a692a3c712da89026922519d9983f98e3e0bea0b64f9fdfb6f9d5555 , build time : Fri, 31 Oct 2025 07:40:00 UTC
  
linux-tools-6.1.157-3.ph5.x86_64.rpm | size : 2.1M , sha256 : b281737b53350d24a7485d53f717c3c349871999ac2d5a37d034c3d59e958d64 , build time : Fri, 31 Oct 2025 07:39:59 UTC
