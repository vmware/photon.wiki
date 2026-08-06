



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2026-5.0-91-0763
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2026-02-16
  
Affected Release: 5.0-91

## Details
  
Updates of ['go', 'openjdk21', 'python3-wheel', 'linux-esx', 'glib', 'linux', 'python-wheel'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
go - ['[CVE-2025-68121](https://nvd.nist.gov/vuln/detail/CVE-2025-68121)']

### Important
  
go - ['[CVE-2025-61732](https://nvd.nist.gov/vuln/detail/CVE-2025-61732)', '[CVE-2025-58187](https://nvd.nist.gov/vuln/detail/CVE-2025-58187)', '[CVE-2025-68119](https://nvd.nist.gov/vuln/detail/CVE-2025-68119)', '[CVE-2025-61726](https://nvd.nist.gov/vuln/detail/CVE-2025-61726)', '[CVE-2025-47907](https://nvd.nist.gov/vuln/detail/CVE-2025-47907)', '[CVE-2025-61731](https://nvd.nist.gov/vuln/detail/CVE-2025-61731)', '[CVE-2025-61729](https://nvd.nist.gov/vuln/detail/CVE-2025-61729)', '[CVE-2025-58188](https://nvd.nist.gov/vuln/detail/CVE-2025-58188)', '[CVE-2025-61723](https://nvd.nist.gov/vuln/detail/CVE-2025-61723)', '[CVE-2025-61725](https://nvd.nist.gov/vuln/detail/CVE-2025-61725)']
  
openjdk21 - ['[CVE-2026-21945](https://nvd.nist.gov/vuln/detail/CVE-2026-21945)', '[CVE-2026-21932](https://nvd.nist.gov/vuln/detail/CVE-2026-21932)']
  
python3-wheel - ['[CVE-2022-40898](https://nvd.nist.gov/vuln/detail/CVE-2022-40898)']
  
linux-esx - ['[CVE-2025-68190](https://nvd.nist.gov/vuln/detail/CVE-2025-68190)', '[CVE-2024-25743](https://nvd.nist.gov/vuln/detail/CVE-2024-25743)']
  
linux - ['[CVE-2025-68190](https://nvd.nist.gov/vuln/detail/CVE-2025-68190)', '[CVE-2024-25743](https://nvd.nist.gov/vuln/detail/CVE-2024-25743)']
  
python-wheel - ['[CVE-2022-40898](https://nvd.nist.gov/vuln/detail/CVE-2022-40898)']

### Moderate
  
go - ['[CVE-2025-47906](https://nvd.nist.gov/vuln/detail/CVE-2025-47906)', '[CVE-2025-58185](https://nvd.nist.gov/vuln/detail/CVE-2025-58185)', '[CVE-2025-47912](https://nvd.nist.gov/vuln/detail/CVE-2025-47912)', '[CVE-2025-58189](https://nvd.nist.gov/vuln/detail/CVE-2025-58189)', '[CVE-2025-58183](https://nvd.nist.gov/vuln/detail/CVE-2025-58183)', '[CVE-2025-58186](https://nvd.nist.gov/vuln/detail/CVE-2025-58186)', '[CVE-2025-61730](https://nvd.nist.gov/vuln/detail/CVE-2025-61730)', '[CVE-2025-61728](https://nvd.nist.gov/vuln/detail/CVE-2025-61728)', '[CVE-2025-61727](https://nvd.nist.gov/vuln/detail/CVE-2025-61727)', '[CVE-2025-61724](https://nvd.nist.gov/vuln/detail/CVE-2025-61724)']
  
openjdk21 - ['[CVE-2026-21925](https://nvd.nist.gov/vuln/detail/CVE-2026-21925)', '[CVE-2026-21933](https://nvd.nist.gov/vuln/detail/CVE-2026-21933)']
  
linux-esx - ['[CVE-2024-25742](https://nvd.nist.gov/vuln/detail/CVE-2024-25742)']
  
glib - ['[CVE-2026-1484](https://nvd.nist.gov/vuln/detail/CVE-2026-1484)']
  
linux - ['[CVE-2024-25742](https://nvd.nist.gov/vuln/detail/CVE-2024-25742)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-esx', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
go-1.24.13-1.ph5.x86_64.rpm | size : 46M , sha256 : b45bd5239fcb937a9b24e065244f28dbb1da42dc730a26c706287074d7162a20 , build time : Mon, 16 Feb 2026 11:23:36 UTC
  
openjdk21-21.0.10-1.ph5.x86_64.rpm | size : 4.9M , sha256 : 2bbb69d175b708ed4a398bee411b031c9f377b4f019182cb3a9070e0d8509f2d , build time : Mon, 16 Feb 2026 12:07:42 UTC
  
openjdk21-doc-21.0.10-1.ph5.x86_64.rpm | size : 3.3M , sha256 : fe01e370f687b2443be0acd883965ecff689411c253595647415d5215d440558 , build time : Mon, 16 Feb 2026 12:07:42 UTC
  
openjdk21-jre-21.0.10-1.ph5.x86_64.rpm | size : 168M , sha256 : 5db963fe928360f42c4ef4eb038ca7074f6b3d9ca78c7cf081306c01103900fa , build time : Mon, 16 Feb 2026 12:07:42 UTC
  
openjdk21-src-21.0.10-1.ph5.x86_64.rpm | size : 47M , sha256 : bad785d79eaa4961d9f25d33f79584fbdf483c681da67d4c13871674989e9b58 , build time : Mon, 16 Feb 2026 12:07:42 UTC
  
python3-wheel-0.37.1-4.ph5.noarch.rpm | size : 92K , sha256 : fd52b6633091a33ff4cecf374b3f3fbb4a521a7b897026756155f511b521ff9c , build time : Mon, 16 Feb 2026 11:23:49 UTC
  
linux-esx-6.1.161-7.ph5.x86_64.rpm | size : 17M , sha256 : 99a909dbbba5657daa28fe7fb1656a6ea0387a54c59d7bb4bf2a3d7f1d018c5f , build time : Mon, 16 Feb 2026 11:26:15 UTC
  
linux-esx-devel-6.1.161-7.ph5.x86_64.rpm | size : 12M , sha256 : 932d5fcdd170d144fd4c25600bf24dbc91ca6f9ecf874b99b40bfc3fb0cc31e3 , build time : Mon, 16 Feb 2026 11:26:15 UTC
  
linux-esx-docs-6.1.161-7.ph5.x86_64.rpm | size : 9.3M , sha256 : d97527a1eafcc41a3c13f39c563065dd384ae263a823079684a5c6eff900b5d2 , build time : Mon, 16 Feb 2026 11:26:15 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-10.0601161007.ph5.x86_64.rpm | size : 232K , sha256 : 08b080c438f189959a3e890e91835567e483b0666536b91b576d22d476b192c9 , build time : Mon, 16 Feb 2026 12:35:59 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-10.0601161007.ph5.x86_64.rpm | size : 12K , sha256 : ba17eea9365f524c8811e40ace5d8e60dbb410cc15bb72ca2080846c388095cd , build time : Mon, 16 Feb 2026 12:35:59 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-9.0601161007.ph5.x86_64.rpm | size : 96K , sha256 : 058698797b5fe250b8198b53373ffe1ab2c8a905aa77014e0e91b16c4cb34607 , build time : Mon, 16 Feb 2026 12:36:46 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-9.0601161007.ph5.x86_64.rpm | size : 12K , sha256 : 3a31e768d6ff2f90fa4cfaf03b60e1144c379e9111216fef93b18dea214bfd08 , build time : Mon, 16 Feb 2026 12:36:46 UTC
  
linux-esx-drivers-intel-ice-1.13.7-9.0601161007.ph5.x86_64.rpm | size : 456K , sha256 : 4df9bd3931284de222313426a8b50e0e2f2509038332f91cea709931d28938d2 , build time : Mon, 16 Feb 2026 12:37:50 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-9.0601161007.ph5.x86_64.rpm | size : 12K , sha256 : 0b25348bb71813069f9bf3fc69361475987ad19771026547d8f3bbd0e9c8c177 , build time : Mon, 16 Feb 2026 12:37:50 UTC
  
glib-2.75.2-14.ph5.x86_64.rpm | size : 1.3M , sha256 : 0f9246c67877063d3e018782fb69fffbed9a28894b337cbb5d527ee0f5803a9c , build time : Mon, 16 Feb 2026 11:23:51 UTC
  
glib-devel-2.75.2-14.ph5.x86_64.rpm | size : 3.2M , sha256 : 295568024e408a12dcab2c7ecc45b4c9350a28c0a9f56dbc4607a284aac4462d , build time : Mon, 16 Feb 2026 11:23:51 UTC
  
glib-schemas-2.75.2-14.ph5.x86_64.rpm | size : 44K , sha256 : ec2e5d068633615acbf428b54c5ac0284564a0abea5d7ca274260502f9b3ea78 , build time : Mon, 16 Feb 2026 11:23:51 UTC
  
linux-6.1.161-8.ph5.x86_64.rpm | size : 46M , sha256 : 9eff5608559498da8e7d4966f401ce6877cb15a28f5ee66b412414233ccc9f8d , build time : Mon, 16 Feb 2026 11:26:15 UTC
  
linux-devel-6.1.161-8.ph5.x86_64.rpm | size : 13M , sha256 : 7fd5f6359a4e4c65c15e2be2d065f77d75368a2edf8f2e9b6cec8ff82b0d3d64 , build time : Mon, 16 Feb 2026 11:26:15 UTC
  
linux-docs-6.1.161-8.ph5.x86_64.rpm | size : 9.3M , sha256 : 46ab25fcd978be2e70760bd19849c752d5b051a23a82208ed2ddb2d32a0a6c51 , build time : Mon, 16 Feb 2026 11:26:15 UTC
  
linux-drivers-gpu-6.1.161-8.ph5.x86_64.rpm | size : 5.2M , sha256 : 287ec985102d2f68ade8eebd586eec57405037e6eb9758ec3b606ae435394084 , build time : Mon, 16 Feb 2026 11:26:15 UTC
  
linux-drivers-intel-i40e-2.22.18-10.0601161008.ph5.x86_64.rpm | size : 268K , sha256 : f9397f40f634026e696449fb41aab3aaebc317386a53821c39eb0b152c1efe59 , build time : Mon, 16 Feb 2026 12:52:03 UTC
  
linux-drivers-intel-i40e-docs-2.22.18-10.0601161008.ph5.x86_64.rpm | size : 12K , sha256 : 6e67b12bf27984dd39d1cea3557f2ba5153db4655a34c270bfa30f489cbf76be , build time : Mon, 16 Feb 2026 12:52:03 UTC
  
linux-drivers-intel-iavf-4.9.5-9.0601161008.ph5.x86_64.rpm | size : 108K , sha256 : 873b7f6c3457138fd64305ed25d7ec047fc3138b78ba7d27b053a7617cacae07 , build time : Mon, 16 Feb 2026 12:52:54 UTC
  
linux-drivers-intel-iavf-docs-4.9.5-9.0601161008.ph5.x86_64.rpm | size : 12K , sha256 : 3ec034aaa2e45a52a7a2551b7026539ddfb4731d7ee0db827d72900d3ddafddc , build time : Mon, 16 Feb 2026 12:52:54 UTC
  
linux-drivers-intel-ice-1.13.7-9.0601161008.ph5.x86_64.rpm | size : 528K , sha256 : 8187d55bca51f9029705355c321709984e034a2f9eb95196da06694023b7bd59 , build time : Mon, 16 Feb 2026 12:53:37 UTC
  
linux-drivers-intel-ice-docs-1.13.7-9.0601161008.ph5.x86_64.rpm | size : 12K , sha256 : 1825ade5817cf1d1ba1ab99aadaf3bb57eb6371109e61ac9fea046814cb8bfc2 , build time : Mon, 16 Feb 2026 12:53:37 UTC
  
linux-drivers-sound-6.1.161-8.ph5.x86_64.rpm | size : 1016K , sha256 : 45203d1c8cf8d343489e0baddd0bf98a1a936b00058942a79f7e63e082ad7cb9 , build time : Mon, 16 Feb 2026 11:26:15 UTC
  
linux-esx-6.1.161-7.ph5.x86_64.rpm | size : 17M , sha256 : 99a909dbbba5657daa28fe7fb1656a6ea0387a54c59d7bb4bf2a3d7f1d018c5f , build time : Mon, 16 Feb 2026 11:26:15 UTC
  
linux-esx-devel-6.1.161-7.ph5.x86_64.rpm | size : 12M , sha256 : 932d5fcdd170d144fd4c25600bf24dbc91ca6f9ecf874b99b40bfc3fb0cc31e3 , build time : Mon, 16 Feb 2026 11:26:15 UTC
  
linux-esx-docs-6.1.161-7.ph5.x86_64.rpm | size : 9.3M , sha256 : d97527a1eafcc41a3c13f39c563065dd384ae263a823079684a5c6eff900b5d2 , build time : Mon, 16 Feb 2026 11:26:15 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-10.0601161007.ph5.x86_64.rpm | size : 232K , sha256 : 08b080c438f189959a3e890e91835567e483b0666536b91b576d22d476b192c9 , build time : Mon, 16 Feb 2026 12:35:59 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-10.0601161007.ph5.x86_64.rpm | size : 12K , sha256 : ba17eea9365f524c8811e40ace5d8e60dbb410cc15bb72ca2080846c388095cd , build time : Mon, 16 Feb 2026 12:35:59 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-9.0601161007.ph5.x86_64.rpm | size : 96K , sha256 : 058698797b5fe250b8198b53373ffe1ab2c8a905aa77014e0e91b16c4cb34607 , build time : Mon, 16 Feb 2026 12:36:46 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-9.0601161007.ph5.x86_64.rpm | size : 12K , sha256 : 3a31e768d6ff2f90fa4cfaf03b60e1144c379e9111216fef93b18dea214bfd08 , build time : Mon, 16 Feb 2026 12:36:46 UTC
  
linux-esx-drivers-intel-ice-1.13.7-9.0601161007.ph5.x86_64.rpm | size : 456K , sha256 : 4df9bd3931284de222313426a8b50e0e2f2509038332f91cea709931d28938d2 , build time : Mon, 16 Feb 2026 12:37:50 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-9.0601161007.ph5.x86_64.rpm | size : 12K , sha256 : 0b25348bb71813069f9bf3fc69361475987ad19771026547d8f3bbd0e9c8c177 , build time : Mon, 16 Feb 2026 12:37:50 UTC
  
linux-python3-perf-6.1.161-8.ph5.x86_64.rpm | size : 220K , sha256 : 13ebf928d9ddf646b156d68c568d9dc1c43449f16d51c103d2a08d86663499c0 , build time : Mon, 16 Feb 2026 11:26:15 UTC
  
linux-rt-6.1.161-7.ph5.x86_64.rpm | size : 33M , sha256 : 96d3928b7913a66e4fbb8f1dcc40b128e9265942febf055fe782850c383d777f , build time : Mon, 16 Feb 2026 11:26:17 UTC
  
linux-rt-devel-6.1.161-7.ph5.x86_64.rpm | size : 12M , sha256 : b46f83ee99b12c16d8f4b65e398f7e7df9d1c85930a9d6f5bc105c596ed30c2e , build time : Mon, 16 Feb 2026 11:26:17 UTC
  
linux-rt-docs-6.1.161-7.ph5.x86_64.rpm | size : 9.3M , sha256 : 2c7944389f1ec8b545e03ad36f1b7f104afaf3bd2af757bd97252e12aa1f9a10 , build time : Mon, 16 Feb 2026 11:26:17 UTC
  
linux-rt-drivers-intel-i40e-2.25.7-8.0601161007.ph5.x86_64.rpm | size : 260K , sha256 : fa57543157618d225d46b5b61b743079e73fbf5d4afd01621dd23d4cf64b4f1b , build time : Mon, 16 Feb 2026 12:37:57 UTC
  
linux-rt-drivers-intel-i40e-docs-2.25.7-8.0601161007.ph5.x86_64.rpm | size : 12K , sha256 : 8484bf44208ebcd6b436e1b4739841159e7b490b33873ac6d7f10c685a21219f , build time : Mon, 16 Feb 2026 12:37:57 UTC
  
linux-rt-drivers-intel-iavf-4.11.1-7.0601161007.ph5.x86_64.rpm | size : 108K , sha256 : 7e1c0ae9352ac02f0473597f1edd15412d2dcebbcc956beec7ebff8887dca46b , build time : Mon, 16 Feb 2026 12:39:48 UTC
  
linux-rt-drivers-intel-iavf-docs-4.11.1-7.0601161007.ph5.x86_64.rpm | size : 12K , sha256 : 5b69e4d001c0af1494ea2972f3c1a61d81425d75ef5c1a871277d0afd175b411 , build time : Mon, 16 Feb 2026 12:39:48 UTC
  
linux-rt-drivers-intel-ice-1.14.9-7.0601161007.ph5.x86_64.rpm | size : 500K , sha256 : 2d786af45965c1825c96181ea0c64eaa00af82e4d21193bc59d9721e2d732867 , build time : Mon, 16 Feb 2026 12:41:12 UTC
  
linux-rt-drivers-intel-ice-docs-1.14.9-7.0601161007.ph5.x86_64.rpm | size : 48K , sha256 : 94ed72b2d514260e08d9b91ed4de37e9658def740f58850219cc728599b8f1bb , build time : Mon, 16 Feb 2026 12:41:12 UTC
  
linux-rt-stalld-ebpf-plugin-6.1.161-7.ph5.x86_64.rpm | size : 80K , sha256 : 280bbf3b0287843fa87d8ad55ac2e29f8f5d5765826d234500fc53f70a79e235 , build time : Mon, 16 Feb 2026 11:26:17 UTC
  
linux-tools-6.1.161-8.ph5.x86_64.rpm | size : 2.1M , sha256 : e1fa563cb548959a49fe562297eb6faacd8fd66b278c7532339cc26ac81d3d6a , build time : Mon, 16 Feb 2026 11:26:15 UTC
