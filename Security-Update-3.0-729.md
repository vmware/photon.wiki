



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-3.0-0729
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2024-02-22
  
Affected Release: 3.0

## Details
  
Updates of ['linux-secure', 'linux-esx', 'linux', 'linux-aws', 'linux-rt'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-secure - ['[CVE-2023-46838](https://nvd.nist.gov/vuln/detail/CVE-2023-46838)']
  
linux-esx - ['[CVE-2023-46838](https://nvd.nist.gov/vuln/detail/CVE-2023-46838)']
  
linux - ['[CVE-2023-52451](https://nvd.nist.gov/vuln/detail/CVE-2023-52451)', '[CVE-2023-46838](https://nvd.nist.gov/vuln/detail/CVE-2023-46838)', '[CVE-2023-52439](https://nvd.nist.gov/vuln/detail/CVE-2023-52439)']
  
linux-aws - ['[CVE-2023-46838](https://nvd.nist.gov/vuln/detail/CVE-2023-46838)']
  
linux-rt - ['[CVE-2023-46838](https://nvd.nist.gov/vuln/detail/CVE-2023-46838)']

### Moderate
  
linux - ['[CVE-2023-52443](https://nvd.nist.gov/vuln/detail/CVE-2023-52443)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-secure', 'linux-esx', 'linux', 'linux-aws', 'linux-rt'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-secure-4.19.306-1.ph3.x86_64.rpm | size : 24M , sha256 : 55a7674e74ed11a11d4c96f2d6b0ef8384a0de762b21dbead76e981cac4e2eab , build time : Wed, 21 Feb 2024 21:31:41 UTC
  
linux-secure-devel-4.19.306-1.ph3.x86_64.rpm | size : 13M , sha256 : 94f1ed1b7e91339039a232a835099a3e5491d922b62694ee7926345e7727f4ff , build time : Wed, 21 Feb 2024 19:02:04 UTC
  
linux-secure-docs-4.19.306-1.ph3.x86_64.rpm | size : 8.2M , sha256 : fec89516e42e7df8d9a6eecf45b2118ca66cd8caf5c6bc20559cdb2716e10f88 , build time : Wed, 21 Feb 2024 19:02:04 UTC
  
linux-secure-hmacgen-4.19.306-1.ph3.x86_64.rpm | size : 40K , sha256 : 642a6f26449aaa22235a6c2dabc798a0b249b6a02746aea1773ea35dca892b67 , build time : Wed, 21 Feb 2024 19:02:04 UTC
  
linux-secure-lkcm-4.19.306-1.ph3.x86_64.rpm | size : 40K , sha256 : 8dbb99d216aeea44198194a21cdb589fe9484a210bf66fa3ba93c9ff8e2bebde , build time : Wed, 21 Feb 2024 19:02:04 UTC
  
linux-esx-4.19.306-1.ph3.x86_64.rpm | size : 12M , sha256 : 0a142a29f5577b2fba1bea754fe57f5626b5d46e5b6f21b1cf886767d153578d , build time : Wed, 21 Feb 2024 21:30:58 UTC
  
linux-esx-devel-4.19.306-1.ph3.x86_64.rpm | size : 13M , sha256 : 3e2c24fd6eefa06c07ad76b668963f088ca609889c0b3db73a0831c0e0c12cee , build time : Wed, 21 Feb 2024 19:00:34 UTC
  
linux-esx-docs-4.19.306-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 0fbc60cdd2a1150634fb60af0ded06cbca0e6e342c64437cf2f6521668b5ca9f , build time : Wed, 21 Feb 2024 19:00:34 UTC
  
linux-esx-hmacgen-4.19.306-1.ph3.x86_64.rpm | size : 52K , sha256 : 7d99106f82bd3a980994b48d880eb94983691910f70ae6fa2d03fab3a38c4afa , build time : Wed, 21 Feb 2024 19:00:34 UTC
  
linux-4.19.306-1.ph3.x86_64.rpm | size : 23M , sha256 : 4589578a7a69d442956c0fa595134843920a0de47fc47129207d48fa06ee8bd6 , build time : Wed, 21 Feb 2024 21:30:54 UTC
  
linux-api-headers-4.19.306-1.ph3.noarch.rpm | size : 1.4M , sha256 : 027e17c341ea1d8c54d734f2e06258725be93b7755e039471d1c1f530ab9fe73 , build time : Wed, 21 Feb 2024 18:29:42 UTC
  
linux-aws-4.19.306-1.ph3.x86_64.rpm | size : 17M , sha256 : 2be551f7d14c03d85737e43ecc14853d3d30938c05deb0bcbfe88ef0976d8361 , build time : Wed, 21 Feb 2024 19:01:27 UTC
  
linux-aws-devel-4.19.306-1.ph3.x86_64.rpm | size : 13M , sha256 : 6e55ccd8eee76ae3669945aca487d301f9034734b1dcdbc75f18875b43562290 , build time : Wed, 21 Feb 2024 19:01:27 UTC
  
linux-aws-docs-4.19.306-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 3ad08760e1031bf3cec9b1f5712c82d7e0eb46c00bdf515ac877afd2ca360ba6 , build time : Wed, 21 Feb 2024 19:01:27 UTC
  
linux-aws-drivers-gpu-4.19.306-1.ph3.x86_64.rpm | size : 1.6M , sha256 : be0acbcc6c7e9b21e450c0b2111b3cc8594186aa272f3f81a499ff43e959c2c3 , build time : Wed, 21 Feb 2024 19:01:27 UTC
  
linux-aws-hmacgen-4.19.306-1.ph3.x86_64.rpm | size : 32K , sha256 : 08a9c3bc479a0d37691bab487d74067e7bd88776a6a120d56180e28f14671b64 , build time : Wed, 21 Feb 2024 19:01:27 UTC
  
linux-aws-oprofile-4.19.306-1.ph3.x86_64.rpm | size : 48K , sha256 : 045c993731d2193fa347e07fb1ccbe189109175366993094f5e83af04129a906 , build time : Wed, 21 Feb 2024 19:01:27 UTC
  
linux-aws-sound-4.19.306-1.ph3.x86_64.rpm | size : 264K , sha256 : 73c821348cbfe3fff01e8640355e045202dbb00bf368e8aa138b46d394e3639b , build time : Wed, 21 Feb 2024 19:01:27 UTC
  
linux-devel-4.19.306-1.ph3.x86_64.rpm | size : 13M , sha256 : 829ae08a5851bd7a8d7aabd6d21e124f5d3aae7ea12fbd81ddd951666820dc38 , build time : Wed, 21 Feb 2024 19:04:35 UTC
  
linux-docs-4.19.306-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 9d48d0ba6f6b8d2a137046901ef0bb222b60535aa09ae77f7bc3d5a29ddbba8f , build time : Wed, 21 Feb 2024 19:04:35 UTC
  
linux-drivers-gpu-4.19.306-1.ph3.x86_64.rpm | size : 1.6M , sha256 : 769d05e84dcc678780d00e2a69869add0558a8e39d218e41abbf0dfb3e07acf9 , build time : Wed, 21 Feb 2024 19:04:35 UTC
  
linux-drivers-intel-sgx-4.19.306-1.ph3.x86_64.rpm | size : 64K , sha256 : a2d1d4b831abd0ff7ff4302410a38c5bbfe716974527a664b809148503c6f677 , build time : Wed, 21 Feb 2024 19:04:35 UTC
  
linux-drivers-sound-4.19.306-1.ph3.x86_64.rpm | size : 572K , sha256 : cfa4848ca7331b776f405ac0d9e640addc7935c087eaa40c4410ce11fd201faf , build time : Wed, 21 Feb 2024 19:04:35 UTC
  
linux-esx-4.19.306-1.ph3.x86_64.rpm | size : 12M , sha256 : 0a142a29f5577b2fba1bea754fe57f5626b5d46e5b6f21b1cf886767d153578d , build time : Wed, 21 Feb 2024 21:30:58 UTC
  
linux-esx-devel-4.19.306-1.ph3.x86_64.rpm | size : 13M , sha256 : 3e2c24fd6eefa06c07ad76b668963f088ca609889c0b3db73a0831c0e0c12cee , build time : Wed, 21 Feb 2024 19:00:34 UTC
  
linux-esx-docs-4.19.306-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 0fbc60cdd2a1150634fb60af0ded06cbca0e6e342c64437cf2f6521668b5ca9f , build time : Wed, 21 Feb 2024 19:00:34 UTC
  
linux-esx-hmacgen-4.19.306-1.ph3.x86_64.rpm | size : 52K , sha256 : 7d99106f82bd3a980994b48d880eb94983691910f70ae6fa2d03fab3a38c4afa , build time : Wed, 21 Feb 2024 19:00:34 UTC
  
linux-hmacgen-4.19.306-1.ph3.x86_64.rpm | size : 52K , sha256 : a70ec662ae806889e29410e6b886f817e46b2007e9b78b42fd4b878ab6f7e75c , build time : Wed, 21 Feb 2024 19:04:35 UTC
  
linux-oprofile-4.19.306-1.ph3.x86_64.rpm | size : 68K , sha256 : de911056518086d39af344716656031238d1071f4f9cbf1941b1a910b30d10f3 , build time : Wed, 21 Feb 2024 19:04:35 UTC
  
linux-python3-perf-4.19.306-1.ph3.x86_64.rpm | size : 176K , sha256 : b7a9b189c9e185282bfdb8919a100f5babdea99dc459b0fa49387f2279e58307 , build time : Wed, 21 Feb 2024 19:04:35 UTC
  
linux-rt-4.19.306-1.ph3.x86_64.rpm | size : 21M , sha256 : 6cf84154d92422771f104b7da77282d44e9092049bf431f84eaa52af38b3d5d7 , build time : Wed, 21 Feb 2024 21:30:52 UTC
  
linux-rt-devel-4.19.306-1.ph3.x86_64.rpm | size : 13M , sha256 : c8ea49edae24d3da1bc912d67abfbef91e93ef12670b8ad86a2b9ddec6e15d8f , build time : Wed, 21 Feb 2024 19:05:03 UTC
  
linux-rt-docs-4.19.306-1.ph3.x86_64.rpm | size : 8.2M , sha256 : f49cff8b008fc89ed5e2263bae145fc133b87514c908fd3ac61380b2ea8ba06a , build time : Wed, 21 Feb 2024 19:05:03 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.306-1.ph3.x86_64.rpm | size : 220K , sha256 : e3520c94e53048658495e57c7f07388b109a79e58cceddf7d5697cb8f681b20b , build time : Wed, 21 Feb 2024 19:05:03 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.306-1.ph3.x86_64.rpm | size : 224K , sha256 : 84545bd7d295bcaf1e1e52c45e58646d9dcaa6d5f38686643401bfd91b6b9834 , build time : Wed, 21 Feb 2024 19:05:03 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-4.19.306-1.ph3.x86_64.rpm | size : 228K , sha256 : 873822e2377aef43e77a43bfc11390b54f5b3ba73c6b7006b4b8afda4840608d , build time : Wed, 21 Feb 2024 19:05:03 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-4.19.306-1.ph3.x86_64.rpm | size : 228K , sha256 : c2c92369290ed82fb5f56ca1bfd4f492583e3a52a3a44930e531270178439ef3 , build time : Wed, 21 Feb 2024 19:05:03 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.306-1.ph3.x86_64.rpm | size : 84K , sha256 : b2a985710d4ca7e8dd248e5935a323c9c835dcf5bd4b1cb88a45f796b6544662 , build time : Wed, 21 Feb 2024 19:05:03 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.306-1.ph3.x86_64.rpm | size : 92K , sha256 : f88dc6f6d6a294394be7b6cb6cff78dc1822fe2c4205c85a4d4677da0f01afae , build time : Wed, 21 Feb 2024 19:05:03 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.306-1.ph3.x86_64.rpm | size : 92K , sha256 : d6a6f7ff914ef862d238004ef96a5c9a76d28c12c51332cdc229309282c93984 , build time : Wed, 21 Feb 2024 19:05:03 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-4.19.306-1.ph3.x86_64.rpm | size : 100K , sha256 : ca95a34184163683afad0474d98b811d469a1a268c48341f3c06ab5258e83dec , build time : Wed, 21 Feb 2024 19:05:03 UTC
  
linux-rt-drivers-intel-iavf-4.9.1-4.19.306-1.ph3.x86_64.rpm | size : 104K , sha256 : 613835772e9ce03bb78005982c8c69ddb8230484ad6bd39b8dcfc9bb160bfc37 , build time : Wed, 21 Feb 2024 19:05:03 UTC
  
linux-rt-drivers-intel-iavf-4.9.5-4.19.306-1.ph3.x86_64.rpm | size : 104K , sha256 : d65cedfd1ff93b431dc45a50a61a16ae2384853df8f120c6b95acc5e575b6d3a , build time : Wed, 21 Feb 2024 19:05:03 UTC
  
linux-rt-drivers-intel-ice-1.11.14-4.19.306-1.ph3.x86_64.rpm | size : 416K , sha256 : c14fa4830b3d69a2a149d55074b6481427d9dff0a6ebe0ab36a9843016d63a0d , build time : Wed, 21 Feb 2024 19:05:03 UTC
  
linux-rt-drivers-intel-ice-1.12.7-4.19.306-1.ph3.x86_64.rpm | size : 432K , sha256 : d5dc7331bd174f55f66bf39b4631f31ef183b6c684ad9bb2c732f5c71ecbc22c , build time : Wed, 21 Feb 2024 19:05:03 UTC
  
linux-rt-drivers-intel-ice-1.13.7-4.19.306-1.ph3.x86_64.rpm | size : 440K , sha256 : c97609bd75d37094cfe9e1acebfb3bbe179dfc10584f02135f29b42891c11d3e , build time : Wed, 21 Feb 2024 19:05:03 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.306-1.ph3.x86_64.rpm | size : 348K , sha256 : 4a8f1a25eecf8ee4c3bd5e876b4ee937b8b6322d2870fcc7086c2182bb69c639 , build time : Wed, 21 Feb 2024 19:05:03 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.306-1.ph3.x86_64.rpm | size : 372K , sha256 : fab861e48535131fb00dee79ee3db67431e1fd8e9a7a790b3173a3318b7e34e2 , build time : Wed, 21 Feb 2024 19:05:03 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.306-1.ph3.x86_64.rpm | size : 380K , sha256 : a5e4c4e0b6e450daebe74f228c684b29b8e77aeac79f41dc1acac39fc4f97df9 , build time : Wed, 21 Feb 2024 19:05:03 UTC
  
linux-secure-4.19.306-1.ph3.x86_64.rpm | size : 24M , sha256 : 55a7674e74ed11a11d4c96f2d6b0ef8384a0de762b21dbead76e981cac4e2eab , build time : Wed, 21 Feb 2024 21:31:41 UTC
  
linux-secure-devel-4.19.306-1.ph3.x86_64.rpm | size : 13M , sha256 : 94f1ed1b7e91339039a232a835099a3e5491d922b62694ee7926345e7727f4ff , build time : Wed, 21 Feb 2024 19:02:04 UTC
  
linux-secure-docs-4.19.306-1.ph3.x86_64.rpm | size : 8.2M , sha256 : fec89516e42e7df8d9a6eecf45b2118ca66cd8caf5c6bc20559cdb2716e10f88 , build time : Wed, 21 Feb 2024 19:02:04 UTC
  
linux-secure-hmacgen-4.19.306-1.ph3.x86_64.rpm | size : 40K , sha256 : 642a6f26449aaa22235a6c2dabc798a0b249b6a02746aea1773ea35dca892b67 , build time : Wed, 21 Feb 2024 19:02:04 UTC
  
linux-secure-lkcm-4.19.306-1.ph3.x86_64.rpm | size : 40K , sha256 : 8dbb99d216aeea44198194a21cdb589fe9484a210bf66fa3ba93c9ff8e2bebde , build time : Wed, 21 Feb 2024 19:02:04 UTC
  
linux-tools-4.19.306-1.ph3.x86_64.rpm | size : 9.8M , sha256 : 5eb36b818aef14604754137ce9fb33530affbc1bab7139068adea7b993bc3b38 , build time : Wed, 21 Feb 2024 19:04:35 UTC
  
linux-aws-4.19.306-1.ph3.x86_64.rpm | size : 17M , sha256 : 2be551f7d14c03d85737e43ecc14853d3d30938c05deb0bcbfe88ef0976d8361 , build time : Wed, 21 Feb 2024 19:01:27 UTC
  
linux-aws-devel-4.19.306-1.ph3.x86_64.rpm | size : 13M , sha256 : 6e55ccd8eee76ae3669945aca487d301f9034734b1dcdbc75f18875b43562290 , build time : Wed, 21 Feb 2024 19:01:27 UTC
  
linux-aws-docs-4.19.306-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 3ad08760e1031bf3cec9b1f5712c82d7e0eb46c00bdf515ac877afd2ca360ba6 , build time : Wed, 21 Feb 2024 19:01:27 UTC
  
linux-aws-drivers-gpu-4.19.306-1.ph3.x86_64.rpm | size : 1.6M , sha256 : be0acbcc6c7e9b21e450c0b2111b3cc8594186aa272f3f81a499ff43e959c2c3 , build time : Wed, 21 Feb 2024 19:01:27 UTC
  
linux-aws-hmacgen-4.19.306-1.ph3.x86_64.rpm | size : 32K , sha256 : 08a9c3bc479a0d37691bab487d74067e7bd88776a6a120d56180e28f14671b64 , build time : Wed, 21 Feb 2024 19:01:27 UTC
  
linux-aws-oprofile-4.19.306-1.ph3.x86_64.rpm | size : 48K , sha256 : 045c993731d2193fa347e07fb1ccbe189109175366993094f5e83af04129a906 , build time : Wed, 21 Feb 2024 19:01:27 UTC
  
linux-aws-sound-4.19.306-1.ph3.x86_64.rpm | size : 264K , sha256 : 73c821348cbfe3fff01e8640355e045202dbb00bf368e8aa138b46d394e3639b , build time : Wed, 21 Feb 2024 19:01:27 UTC
  
linux-rt-4.19.306-1.ph3.x86_64.rpm | size : 21M , sha256 : 6cf84154d92422771f104b7da77282d44e9092049bf431f84eaa52af38b3d5d7 , build time : Wed, 21 Feb 2024 21:30:52 UTC
  
linux-rt-devel-4.19.306-1.ph3.x86_64.rpm | size : 13M , sha256 : c8ea49edae24d3da1bc912d67abfbef91e93ef12670b8ad86a2b9ddec6e15d8f , build time : Wed, 21 Feb 2024 19:05:03 UTC
  
linux-rt-docs-4.19.306-1.ph3.x86_64.rpm | size : 8.2M , sha256 : f49cff8b008fc89ed5e2263bae145fc133b87514c908fd3ac61380b2ea8ba06a , build time : Wed, 21 Feb 2024 19:05:03 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.306-1.ph3.x86_64.rpm | size : 220K , sha256 : e3520c94e53048658495e57c7f07388b109a79e58cceddf7d5697cb8f681b20b , build time : Wed, 21 Feb 2024 19:05:03 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.306-1.ph3.x86_64.rpm | size : 224K , sha256 : 84545bd7d295bcaf1e1e52c45e58646d9dcaa6d5f38686643401bfd91b6b9834 , build time : Wed, 21 Feb 2024 19:05:03 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-4.19.306-1.ph3.x86_64.rpm | size : 228K , sha256 : 873822e2377aef43e77a43bfc11390b54f5b3ba73c6b7006b4b8afda4840608d , build time : Wed, 21 Feb 2024 19:05:03 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-4.19.306-1.ph3.x86_64.rpm | size : 228K , sha256 : c2c92369290ed82fb5f56ca1bfd4f492583e3a52a3a44930e531270178439ef3 , build time : Wed, 21 Feb 2024 19:05:03 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.306-1.ph3.x86_64.rpm | size : 84K , sha256 : b2a985710d4ca7e8dd248e5935a323c9c835dcf5bd4b1cb88a45f796b6544662 , build time : Wed, 21 Feb 2024 19:05:03 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.306-1.ph3.x86_64.rpm | size : 92K , sha256 : f88dc6f6d6a294394be7b6cb6cff78dc1822fe2c4205c85a4d4677da0f01afae , build time : Wed, 21 Feb 2024 19:05:03 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.306-1.ph3.x86_64.rpm | size : 92K , sha256 : d6a6f7ff914ef862d238004ef96a5c9a76d28c12c51332cdc229309282c93984 , build time : Wed, 21 Feb 2024 19:05:03 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-4.19.306-1.ph3.x86_64.rpm | size : 100K , sha256 : ca95a34184163683afad0474d98b811d469a1a268c48341f3c06ab5258e83dec , build time : Wed, 21 Feb 2024 19:05:03 UTC
  
linux-rt-drivers-intel-iavf-4.9.1-4.19.306-1.ph3.x86_64.rpm | size : 104K , sha256 : 613835772e9ce03bb78005982c8c69ddb8230484ad6bd39b8dcfc9bb160bfc37 , build time : Wed, 21 Feb 2024 19:05:03 UTC
  
linux-rt-drivers-intel-iavf-4.9.5-4.19.306-1.ph3.x86_64.rpm | size : 104K , sha256 : d65cedfd1ff93b431dc45a50a61a16ae2384853df8f120c6b95acc5e575b6d3a , build time : Wed, 21 Feb 2024 19:05:03 UTC
  
linux-rt-drivers-intel-ice-1.11.14-4.19.306-1.ph3.x86_64.rpm | size : 416K , sha256 : c14fa4830b3d69a2a149d55074b6481427d9dff0a6ebe0ab36a9843016d63a0d , build time : Wed, 21 Feb 2024 19:05:03 UTC
  
linux-rt-drivers-intel-ice-1.12.7-4.19.306-1.ph3.x86_64.rpm | size : 432K , sha256 : d5dc7331bd174f55f66bf39b4631f31ef183b6c684ad9bb2c732f5c71ecbc22c , build time : Wed, 21 Feb 2024 19:05:03 UTC
  
linux-rt-drivers-intel-ice-1.13.7-4.19.306-1.ph3.x86_64.rpm | size : 440K , sha256 : c97609bd75d37094cfe9e1acebfb3bbe179dfc10584f02135f29b42891c11d3e , build time : Wed, 21 Feb 2024 19:05:03 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.306-1.ph3.x86_64.rpm | size : 348K , sha256 : 4a8f1a25eecf8ee4c3bd5e876b4ee937b8b6322d2870fcc7086c2182bb69c639 , build time : Wed, 21 Feb 2024 19:05:03 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.306-1.ph3.x86_64.rpm | size : 372K , sha256 : fab861e48535131fb00dee79ee3db67431e1fd8e9a7a790b3173a3318b7e34e2 , build time : Wed, 21 Feb 2024 19:05:03 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.306-1.ph3.x86_64.rpm | size : 380K , sha256 : a5e4c4e0b6e450daebe74f228c684b29b8e77aeac79f41dc1acac39fc4f97df9 , build time : Wed, 21 Feb 2024 19:05:03 UTC
