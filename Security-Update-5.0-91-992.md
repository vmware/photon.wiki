



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-91-0992

Type            : Security

Severity        : ['Critical', 'Important']

Issue date      : 2026-09-08

Affected Release: 5.0-91

## Details

Updates of ['linux-esx', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Critical

linux-esx - ['[CVE-2026-64160](https://nvd.nist.gov/vuln/detail/CVE-2026-64160)']

linux - ['[CVE-2026-64160](https://nvd.nist.gov/vuln/detail/CVE-2026-64160)']

### Important

linux-esx - ['[CVE-2026-64036](https://nvd.nist.gov/vuln/detail/CVE-2026-64036)', '[CVE-2026-64078](https://nvd.nist.gov/vuln/detail/CVE-2026-64078)']

linux - ['[CVE-2026-64036](https://nvd.nist.gov/vuln/detail/CVE-2026-64036)', '[CVE-2026-64078](https://nvd.nist.gov/vuln/detail/CVE-2026-64078)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux-esx', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information

linux-esx-6.12.107-8.ph5.x86_64.rpm | size : 19M , sha256 : 6b521c70124faddb40d2c3582389b6d14f0117780e0b83727e51fe71ae1bc19e , build time : Tue, 08 Sep 2026 20:56:05 UTC

linux-esx-devel-6.12.107-8.ph5.x86_64.rpm | size : 13M , sha256 : 8f08b3a39ff1fcf09918d9bcf8a297fb872b7e2b621a533e1b459b4da465b221 , build time : Tue, 08 Sep 2026 20:56:05 UTC

linux-esx-docs-6.12.107-8.ph5.x86_64.rpm | size : 11M , sha256 : 347f9b583048576a56c983ddf446c60a783ab5725244dbde5b55ab789e5f52f0 , build time : Tue, 08 Sep 2026 20:56:05 UTC

linux-esx-drivers-bcm-bnxt_en-238.1.138.5-1.0612107008.ph5.x86_64.rpm | size : 556K , sha256 : ac9612ed29609f1988775bbdbadc284c581066a235bbc2f41a47d665cada4a3e , build time : Tue, 08 Sep 2026 21:24:46 UTC

linux-esx-drivers-intel-i40e-2.30.18-2.0612107008.ph5.x86_64.rpm | size : 228K , sha256 : 230781da7481ebea06d163872286579f6f29ea1ba8cb66d51f6709d6a472e1ab , build time : Tue, 08 Sep 2026 21:24:58 UTC

linux-esx-drivers-intel-i40e-docs-2.30.18-2.0612107008.ph5.x86_64.rpm | size : 40K , sha256 : 9444fdaa3a907ffa4032e3a34994bc1c09d04ab9af0040b22a3b203e156ca00b , build time : Tue, 08 Sep 2026 21:24:58 UTC

linux-esx-drivers-intel-iavf-4.13.16-2.0612107008.ph5.x86_64.rpm | size : 100K , sha256 : 06751161f81c19f8df606a86ee487e40a116b209a39cfbe88cdc4483b6140e99 , build time : Tue, 08 Sep 2026 21:25:07 UTC

linux-esx-drivers-intel-iavf-docs-4.13.16-2.0612107008.ph5.x86_64.rpm | size : 24K , sha256 : cad3bd710ef744e20c0a9983640ca7a9b75caf785a6430980217c1bd9104b91c , build time : Tue, 08 Sep 2026 21:25:07 UTC

linux-esx-drivers-intel-ice-2.3.10-2.0612107008.ph5.x86_64.rpm | size : 476K , sha256 : 8f188fc3208282df4456ad4698870c4753425a78544717f62d3458b2cc325c1d , build time : Tue, 08 Sep 2026 21:25:16 UTC

linux-esx-drivers-intel-ice-docs-2.3.10-2.0612107008.ph5.x86_64.rpm | size : 56K , sha256 : 411654a945824bce08c0725155177d25e2f4da2dfe6cf5785b13f9b8bc8d65f0 , build time : Tue, 08 Sep 2026 21:25:16 UTC

linux-6.12.107-8.ph5.x86_64.rpm | size : 52M , sha256 : 341cac72c92397e2cb27b5131cd0ba8d0e20791c7edaa48e294917fe8008d885 , build time : Tue, 08 Sep 2026 20:56:06 UTC

linux-devel-6.12.107-8.ph5.x86_64.rpm | size : 14M , sha256 : dc0dda6028c4682a9f42d0f8d0d972e3983b856b77d2994cd0fe3645d915e2be , build time : Tue, 08 Sep 2026 20:56:06 UTC

linux-docs-6.12.107-8.ph5.x86_64.rpm | size : 11M , sha256 : 3a1518605e1587f58a7aab8ee42847fcc7aff137acd2728e7b3e15b13739cb4c , build time : Tue, 08 Sep 2026 20:56:06 UTC

linux-drivers-gpu-6.12.107-8.ph5.x86_64.rpm | size : 7.8M , sha256 : ff7dcabdb9d7f5d3af447708053a102560d600d404dd89d966e775880dafe145 , build time : Tue, 08 Sep 2026 20:56:06 UTC

linux-drivers-intel-i40e-2.30.18-2.0612107008.ph5.x86_64.rpm | size : 292K , sha256 : dbab3da7f6a9ece70775ac87fc95a62839b4364df6d11a1c48846bb8bdd41d19 , build time : Tue, 08 Sep 2026 21:47:19 UTC

linux-drivers-intel-i40e-docs-2.30.18-2.0612107008.ph5.x86_64.rpm | size : 40K , sha256 : f44e462e6bab576634dcd3f0a76fe3711e448aa2b83e86b55610c535c9e589d9 , build time : Tue, 08 Sep 2026 21:47:19 UTC

linux-drivers-intel-iavf-4.13.16-2.0612107008.ph5.x86_64.rpm | size : 120K , sha256 : 8897a1747e3c77273a263d92c8f89b8e23048c5ae54f3d2fa0cce4e9559a9161 , build time : Tue, 08 Sep 2026 21:47:37 UTC

linux-drivers-intel-iavf-docs-4.13.16-2.0612107008.ph5.x86_64.rpm | size : 24K , sha256 : 1625077f07d53db7f43581799a9727bb8f796dabb4e07241acaa967415d8c094 , build time : Tue, 08 Sep 2026 21:47:37 UTC

linux-drivers-intel-ice-2.3.10-2.0612107008.ph5.x86_64.rpm | size : 592K , sha256 : 11237e07f1e28726bd168b10f5e915ab4f4e4e20dc5239ca92783453fdabe0fc , build time : Tue, 08 Sep 2026 21:47:29 UTC

linux-drivers-intel-ice-docs-2.3.10-2.0612107008.ph5.x86_64.rpm | size : 56K , sha256 : 96b67f592bf3235f4981572f98429a5a3db33018597705ba38e021f01a0e4bee , build time : Tue, 08 Sep 2026 21:47:29 UTC

linux-drivers-sound-6.12.107-8.ph5.x86_64.rpm | size : 972K , sha256 : 0abc85f98cabb42161d5216901deaad394df747ca1cf73fb6769ac7eb83de684 , build time : Tue, 08 Sep 2026 20:56:06 UTC

linux-esx-6.12.107-8.ph5.x86_64.rpm | size : 19M , sha256 : 6b521c70124faddb40d2c3582389b6d14f0117780e0b83727e51fe71ae1bc19e , build time : Tue, 08 Sep 2026 20:56:05 UTC

linux-esx-devel-6.12.107-8.ph5.x86_64.rpm | size : 13M , sha256 : 8f08b3a39ff1fcf09918d9bcf8a297fb872b7e2b621a533e1b459b4da465b221 , build time : Tue, 08 Sep 2026 20:56:05 UTC

linux-esx-docs-6.12.107-8.ph5.x86_64.rpm | size : 11M , sha256 : 347f9b583048576a56c983ddf446c60a783ab5725244dbde5b55ab789e5f52f0 , build time : Tue, 08 Sep 2026 20:56:05 UTC

linux-esx-drivers-bcm-bnxt_en-238.1.138.5-1.0612107008.ph5.x86_64.rpm | size : 556K , sha256 : ac9612ed29609f1988775bbdbadc284c581066a235bbc2f41a47d665cada4a3e , build time : Tue, 08 Sep 2026 21:24:46 UTC

linux-esx-drivers-intel-i40e-2.30.18-2.0612107008.ph5.x86_64.rpm | size : 228K , sha256 : 230781da7481ebea06d163872286579f6f29ea1ba8cb66d51f6709d6a472e1ab , build time : Tue, 08 Sep 2026 21:24:58 UTC

linux-esx-drivers-intel-i40e-docs-2.30.18-2.0612107008.ph5.x86_64.rpm | size : 40K , sha256 : 9444fdaa3a907ffa4032e3a34994bc1c09d04ab9af0040b22a3b203e156ca00b , build time : Tue, 08 Sep 2026 21:24:58 UTC

linux-esx-drivers-intel-iavf-4.13.16-2.0612107008.ph5.x86_64.rpm | size : 100K , sha256 : 06751161f81c19f8df606a86ee487e40a116b209a39cfbe88cdc4483b6140e99 , build time : Tue, 08 Sep 2026 21:25:07 UTC

linux-esx-drivers-intel-iavf-docs-4.13.16-2.0612107008.ph5.x86_64.rpm | size : 24K , sha256 : cad3bd710ef744e20c0a9983640ca7a9b75caf785a6430980217c1bd9104b91c , build time : Tue, 08 Sep 2026 21:25:07 UTC

linux-esx-drivers-intel-ice-2.3.10-2.0612107008.ph5.x86_64.rpm | size : 476K , sha256 : 8f188fc3208282df4456ad4698870c4753425a78544717f62d3458b2cc325c1d , build time : Tue, 08 Sep 2026 21:25:16 UTC

linux-esx-drivers-intel-ice-docs-2.3.10-2.0612107008.ph5.x86_64.rpm | size : 56K , sha256 : 411654a945824bce08c0725155177d25e2f4da2dfe6cf5785b13f9b8bc8d65f0 , build time : Tue, 08 Sep 2026 21:25:16 UTC

linux-python3-perf-6.12.107-8.ph5.x86_64.rpm | size : 1.7M , sha256 : bbc9097ca594256dc39bb3fa3e6ecadb20c4030f3ca679e965d67c65c50b2ea4 , build time : Tue, 08 Sep 2026 20:56:06 UTC

linux-tools-6.12.107-8.ph5.x86_64.rpm | size : 2.4M , sha256 : 2657bce2f705e3dbcb73a0f0ec25ce19203eb64b70cafe238e6e820821e26198 , build time : Tue, 08 Sep 2026 20:56:06 UTC
