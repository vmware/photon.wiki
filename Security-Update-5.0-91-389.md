



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-5.0-91-0389
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2024-10-25
  
Affected Release: 5.0-91

## Details
  
Updates of ['linux-esx', 'linux', 'linux-rt', 'unbound'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-esx - ['[CVE-2024-47670](https://nvd.nist.gov/vuln/detail/CVE-2024-47670)', '[CVE-2024-46786](https://nvd.nist.gov/vuln/detail/CVE-2024-46786)', '[CVE-2024-46811](https://nvd.nist.gov/vuln/detail/CVE-2024-46811)', '[CVE-2024-50193](https://nvd.nist.gov/vuln/detail/CVE-2024-50193)']
  
linux - ['[CVE-2024-47670](https://nvd.nist.gov/vuln/detail/CVE-2024-47670)', '[CVE-2024-46786](https://nvd.nist.gov/vuln/detail/CVE-2024-46786)', '[CVE-2024-46811](https://nvd.nist.gov/vuln/detail/CVE-2024-46811)', '[CVE-2024-50193](https://nvd.nist.gov/vuln/detail/CVE-2024-50193)']
  
linux-rt - ['[CVE-2024-46786](https://nvd.nist.gov/vuln/detail/CVE-2024-46786)']

### Moderate
  
linux-esx - ['[CVE-2024-44931](https://nvd.nist.gov/vuln/detail/CVE-2024-44931)', '[CVE-2024-27017](https://nvd.nist.gov/vuln/detail/CVE-2024-27017)', '[CVE-2024-47673](https://nvd.nist.gov/vuln/detail/CVE-2024-47673)', '[CVE-2024-46834](https://nvd.nist.gov/vuln/detail/CVE-2024-46834)', '[CVE-2024-46841](https://nvd.nist.gov/vuln/detail/CVE-2024-46841)', '[CVE-2024-46809](https://nvd.nist.gov/vuln/detail/CVE-2024-46809)', '[CVE-2024-47671](https://nvd.nist.gov/vuln/detail/CVE-2024-47671)', '[CVE-2024-47672](https://nvd.nist.gov/vuln/detail/CVE-2024-47672)', '[CVE-2024-41016](https://nvd.nist.gov/vuln/detail/CVE-2024-41016)']
  
linux - ['[CVE-2024-44931](https://nvd.nist.gov/vuln/detail/CVE-2024-44931)', '[CVE-2024-27017](https://nvd.nist.gov/vuln/detail/CVE-2024-27017)', '[CVE-2024-47673](https://nvd.nist.gov/vuln/detail/CVE-2024-47673)', '[CVE-2024-46834](https://nvd.nist.gov/vuln/detail/CVE-2024-46834)', '[CVE-2024-46841](https://nvd.nist.gov/vuln/detail/CVE-2024-46841)', '[CVE-2024-46809](https://nvd.nist.gov/vuln/detail/CVE-2024-46809)', '[CVE-2024-47671](https://nvd.nist.gov/vuln/detail/CVE-2024-47671)', '[CVE-2024-47672](https://nvd.nist.gov/vuln/detail/CVE-2024-47672)', '[CVE-2024-41016](https://nvd.nist.gov/vuln/detail/CVE-2024-41016)']
  
unbound - ['[CVE-2024-8508](https://nvd.nist.gov/vuln/detail/CVE-2024-8508)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-esx', 'linux', 'linux-rt'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-esx-6.1.112-1.ph5.x86_64.rpm | size : 16M , sha256 : 80cd94253646589932d3e2d6944ee8b0c44056ccf116d2b194abd0be023211c5 , build time : Fri, 25 Oct 2024 13:56:15 UTC
  
linux-esx-devel-6.1.112-1.ph5.x86_64.rpm | size : 12M , sha256 : abbcf606ebe85971f19a4bb5b8458bf49be0b02ba7b02bb8f28ab2bcfae6465a , build time : Fri, 25 Oct 2024 12:39:37 UTC
  
linux-esx-docs-6.1.112-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 114474df7c63798b8dbe2976bc9c4c6cea6da1b184b0db356b2a89dcb1f86361 , build time : Fri, 25 Oct 2024 12:39:37 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-4.0601112001.ph5.x86_64.rpm | size : 228K , sha256 : 23d7683a3b87108e99c6cca6c16bda115e3a16de775554c31650128f35648de5 , build time : Fri, 25 Oct 2024 13:10:47 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-4.0601112001.ph5.x86_64.rpm | size : 12K , sha256 : 953e34e9b695fc0988b08ec2c6a7d52e4d3832f0c03719e5f1f6497634c8d913 , build time : Fri, 25 Oct 2024 13:10:47 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-4.0601112001.ph5.x86_64.rpm | size : 96K , sha256 : 754b5a4d50ff18a225c69a2bcf30b0c41daa66f13201762d754103789d422e08 , build time : Fri, 25 Oct 2024 13:10:47 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-4.0601112001.ph5.x86_64.rpm | size : 12K , sha256 : 33fbabbdac16b27f8d39e11385b426a548c092a1f40afbffc649697e1abfe43c , build time : Fri, 25 Oct 2024 13:10:47 UTC
  
linux-esx-drivers-intel-ice-1.13.7-4.0601112001.ph5.x86_64.rpm | size : 456K , sha256 : 29d753486ccb2511218ede49bb7c68bc1ee2e533e14c816f66c4146758c6a656 , build time : Fri, 25 Oct 2024 13:10:47 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-4.0601112001.ph5.x86_64.rpm | size : 12K , sha256 : bfbc1e331eed9c50711402a5a0440c5f390c36449bcdd5cddd3fdcd1a1212f25 , build time : Fri, 25 Oct 2024 13:10:47 UTC
  
linux-6.1.112-1.ph5.x86_64.rpm | size : 47M , sha256 : 7cd389118fb13a921f9dd1ce3ba236ede3fc691c5762c6c05e9ef8e751ff2998 , build time : Fri, 25 Oct 2024 13:56:14 UTC
  
linux-devel-6.1.112-1.ph5.x86_64.rpm | size : 13M , sha256 : 394091f0d1aa76bf36f340eed8705344a12fdb5146a60ebfe052b35ff407aadc , build time : Fri, 25 Oct 2024 12:39:48 UTC
  
linux-docs-6.1.112-1.ph5.x86_64.rpm | size : 9.3M , sha256 : cd7c6d3ac3eded0aaad00a1a59cd9e4b794d3e7bbd96c6dc92e18d16ea3751f4 , build time : Fri, 25 Oct 2024 12:39:48 UTC
  
linux-drivers-gpu-6.1.112-1.ph5.x86_64.rpm | size : 6.0M , sha256 : 518dfad8fb7533f82446884b1cce46f61fb1e25d39314ea816de659bfc897b2b , build time : Fri, 25 Oct 2024 12:39:48 UTC
  
linux-drivers-intel-i40e-2.22.18-4.0601112001.ph5.x86_64.rpm | size : 268K , sha256 : 38b068c764ba8d8865e5fbc35eefb0bbeb17d87b48470e3e2786be1b2fa9381b , build time : Fri, 25 Oct 2024 13:41:35 UTC
  
linux-drivers-intel-i40e-docs-2.22.18-4.0601112001.ph5.x86_64.rpm | size : 12K , sha256 : cfd118c472d7c3b4f440749f6e6f515ccae7afdcedb26793c70f9e8f437f3c51 , build time : Fri, 25 Oct 2024 13:41:35 UTC
  
linux-drivers-intel-iavf-4.9.5-4.0601112001.ph5.x86_64.rpm | size : 108K , sha256 : 3ff34d18c24921703c2f4f66f2f0f417f4409a4b6c949e6979467424016af1f2 , build time : Fri, 25 Oct 2024 13:41:35 UTC
  
linux-drivers-intel-iavf-docs-4.9.5-4.0601112001.ph5.x86_64.rpm | size : 12K , sha256 : 6151bd1c0e44cc264456903a9c60dad719a2259b5f489fac0fe7f5968f2c0082 , build time : Fri, 25 Oct 2024 13:41:35 UTC
  
linux-drivers-intel-ice-1.13.7-4.0601112001.ph5.x86_64.rpm | size : 528K , sha256 : 63556262df9ce203e9fb976d26f02e6994ed67a4ea3ff44ef2d37f28d6464c6b , build time : Fri, 25 Oct 2024 13:41:35 UTC
  
linux-drivers-intel-ice-docs-1.13.7-4.0601112001.ph5.x86_64.rpm | size : 12K , sha256 : 53451900311d4fde4ccdf7271c8bd7cf843cc62bb6dbbb53d2d130267789153e , build time : Fri, 25 Oct 2024 13:41:35 UTC
  
linux-drivers-sound-6.1.112-1.ph5.x86_64.rpm | size : 1000K , sha256 : 06fa1350aaeaea79458de9fd1082453d310e44886c2f2f20e69196f0a77dc8ca , build time : Fri, 25 Oct 2024 12:39:48 UTC
  
linux-esx-6.1.112-1.ph5.x86_64.rpm | size : 16M , sha256 : 80cd94253646589932d3e2d6944ee8b0c44056ccf116d2b194abd0be023211c5 , build time : Fri, 25 Oct 2024 13:56:15 UTC
  
linux-esx-devel-6.1.112-1.ph5.x86_64.rpm | size : 12M , sha256 : abbcf606ebe85971f19a4bb5b8458bf49be0b02ba7b02bb8f28ab2bcfae6465a , build time : Fri, 25 Oct 2024 12:39:37 UTC
  
linux-esx-docs-6.1.112-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 114474df7c63798b8dbe2976bc9c4c6cea6da1b184b0db356b2a89dcb1f86361 , build time : Fri, 25 Oct 2024 12:39:37 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-4.0601112001.ph5.x86_64.rpm | size : 228K , sha256 : 23d7683a3b87108e99c6cca6c16bda115e3a16de775554c31650128f35648de5 , build time : Fri, 25 Oct 2024 13:10:47 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-4.0601112001.ph5.x86_64.rpm | size : 12K , sha256 : 953e34e9b695fc0988b08ec2c6a7d52e4d3832f0c03719e5f1f6497634c8d913 , build time : Fri, 25 Oct 2024 13:10:47 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-4.0601112001.ph5.x86_64.rpm | size : 96K , sha256 : 754b5a4d50ff18a225c69a2bcf30b0c41daa66f13201762d754103789d422e08 , build time : Fri, 25 Oct 2024 13:10:47 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-4.0601112001.ph5.x86_64.rpm | size : 12K , sha256 : 33fbabbdac16b27f8d39e11385b426a548c092a1f40afbffc649697e1abfe43c , build time : Fri, 25 Oct 2024 13:10:47 UTC
  
linux-esx-drivers-intel-ice-1.13.7-4.0601112001.ph5.x86_64.rpm | size : 456K , sha256 : 29d753486ccb2511218ede49bb7c68bc1ee2e533e14c816f66c4146758c6a656 , build time : Fri, 25 Oct 2024 13:10:47 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-4.0601112001.ph5.x86_64.rpm | size : 12K , sha256 : bfbc1e331eed9c50711402a5a0440c5f390c36449bcdd5cddd3fdcd1a1212f25 , build time : Fri, 25 Oct 2024 13:10:47 UTC
  
linux-python3-perf-6.1.112-1.ph5.x86_64.rpm | size : 204K , sha256 : 99a034764137785ad4bac27f75334003f7273e6366afcfed3bfbd84bccd23d2d , build time : Fri, 25 Oct 2024 12:39:48 UTC
  
linux-rt-6.1.112-1.ph5.x86_64.rpm | size : 33M , sha256 : a42a625020578c9d3ffc0eba3cc6242d21825269a9ef9948f53c2d9e4bf20df5 , build time : Fri, 25 Oct 2024 13:55:19 UTC
  
linux-rt-devel-6.1.112-1.ph5.x86_64.rpm | size : 12M , sha256 : 81700b302942cf49aa7d2fed48417693efa503eeb1a3b091c1f6de3a94281609 , build time : Fri, 25 Oct 2024 12:40:14 UTC
  
linux-rt-docs-6.1.112-1.ph5.x86_64.rpm | size : 9.3M , sha256 : f3dae23cbdedb6b40395b60be7f97934d05e712df24baacce4d8be9223c6380d , build time : Fri, 25 Oct 2024 12:40:14 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-4.0601112001.ph5.x86_64.rpm | size : 252K , sha256 : b2a9d103d95a35d08b45a0a95ec5d2d107fef09d452bb737dcb3fa943ecb94c6 , build time : Fri, 25 Oct 2024 13:29:28 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-4.0601112001.ph5.x86_64.rpm | size : 252K , sha256 : b09a8cf7d1cdc42d61ae0879f99afa297debc28b64f56cfda99689141a05ec73 , build time : Fri, 25 Oct 2024 13:29:28 UTC
  
linux-rt-drivers-intel-i40e-2.25.7-2.0601112001.ph5.x86_64.rpm | size : 260K , sha256 : ec18d550dca4743c2bfa39935effbe833f237471a1f1d19c53b94650546e6bcc , build time : Fri, 25 Oct 2024 13:29:28 UTC
  
linux-rt-drivers-intel-i40e-docs-2.22.18-4.0601112001.ph5.x86_64.rpm | size : 12K , sha256 : ae24ce8e9e3be2ca778c22696362f3791203e56dfe39526ee611d130ee132ce4 , build time : Fri, 25 Oct 2024 13:29:28 UTC
  
linux-rt-drivers-intel-i40e-docs-2.23.17-4.0601112001.ph5.x86_64.rpm | size : 12K , sha256 : 452eb4f2c5520a4b572cf3d679036e4061b4a1596993963cd5a876afb224e603 , build time : Fri, 25 Oct 2024 13:29:28 UTC
  
linux-rt-drivers-intel-i40e-docs-2.25.7-2.0601112001.ph5.x86_64.rpm | size : 12K , sha256 : de5be5238d0aaf99251b3b642c6e44123fe60bd5e42be628dacccf8fae0cf200 , build time : Fri, 25 Oct 2024 13:29:28 UTC
  
linux-rt-drivers-intel-iavf-4.11.1-2.0601112001.ph5.x86_64.rpm | size : 108K , sha256 : 6ea37598a7056792f3def0d5a4d94849e9e2e76a4d560a7f845fe0a4ff2fb192 , build time : Fri, 25 Oct 2024 13:29:28 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.0601112001.ph5.x86_64.rpm | size : 84K , sha256 : a6c117717c0ef1a09901810127085788478b30743c2795f0bf784232edb9f64f , build time : Fri, 25 Oct 2024 13:29:28 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-4.0601112001.ph5.x86_64.rpm | size : 96K , sha256 : a88ea5dd4c59f0d131145e3de0da0c8c8bf3c0c5d553e611217117c66569deb9 , build time : Fri, 25 Oct 2024 13:29:28 UTC
  
linux-rt-drivers-intel-iavf-4.9.5-4.0601112001.ph5.x86_64.rpm | size : 104K , sha256 : 5f48ab77b86457ec33c04f49eda2efa20a00cbd91973e0fa46c14a66ac0175a9 , build time : Fri, 25 Oct 2024 13:29:28 UTC
  
linux-rt-drivers-intel-iavf-docs-4.11.1-2.0601112001.ph5.x86_64.rpm | size : 12K , sha256 : 174b75d9c74d9f711ff01432b17cfff1ce8c977b1b594afd203b567b3b97e100 , build time : Fri, 25 Oct 2024 13:29:28 UTC
  
linux-rt-drivers-intel-iavf-docs-4.5.3-4.0601112001.ph5.x86_64.rpm | size : 12K , sha256 : 083fd767c55979751c45544f0636492f402c3a64e87c9beb6eed07b336fd818d , build time : Fri, 25 Oct 2024 13:29:28 UTC
  
linux-rt-drivers-intel-iavf-docs-4.8.2-4.0601112001.ph5.x86_64.rpm | size : 12K , sha256 : f7ca605e93c408fa07a7eb84d315394a8ec250112a9dc0959a4a5fcb4c398d78 , build time : Fri, 25 Oct 2024 13:29:28 UTC
  
linux-rt-drivers-intel-iavf-docs-4.9.5-4.0601112001.ph5.x86_64.rpm | size : 12K , sha256 : fed082188ffc124414b01a1b6361c1415848b9914b92b089c0648aad4eb17b94 , build time : Fri, 25 Oct 2024 13:29:28 UTC
  
linux-rt-drivers-intel-ice-1.11.14-4.0601112001.ph5.x86_64.rpm | size : 464K , sha256 : b7219043ab7c02d3e8759088d1147498f3a7afeb49703229cc73d3bb35fd22ca , build time : Fri, 25 Oct 2024 13:30:12 UTC
  
linux-rt-drivers-intel-ice-1.12.7-4.0601112001.ph5.x86_64.rpm | size : 480K , sha256 : a26bff52cba55990f4b0e00b68429eb14472f648929d45a74c168fecaef7b002 , build time : Fri, 25 Oct 2024 13:30:36 UTC
  
linux-rt-drivers-intel-ice-1.13.7-4.0601112001.ph5.x86_64.rpm | size : 492K , sha256 : 388d986af9752ee513549930f2eaaa4e86e2986a4c9f470080ef0cb25a00dd04 , build time : Fri, 25 Oct 2024 13:30:36 UTC
  
linux-rt-drivers-intel-ice-1.14.9-2.0601112001.ph5.x86_64.rpm | size : 500K , sha256 : 0492073df41f50429d760ae8eebc6bc230b6bf16bcc5413d4ccc74e3a9b3b678 , build time : Fri, 25 Oct 2024 13:30:36 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.0601112001.ph5.x86_64.rpm | size : 420K , sha256 : e66ab1193ac91416e3e8102aefa9f1f2cc785b99ea1541575cfbd12a554b6531 , build time : Fri, 25 Oct 2024 13:30:46 UTC
  
linux-rt-drivers-intel-ice-docs-1.11.14-4.0601112001.ph5.x86_64.rpm | size : 12K , sha256 : 15e66ea89bed931f872d37a412e94236e24be11cfd2fc8999402d68e527960ff , build time : Fri, 25 Oct 2024 13:30:12 UTC
  
linux-rt-drivers-intel-ice-docs-1.12.7-4.0601112001.ph5.x86_64.rpm | size : 12K , sha256 : 5f8487784f08e8acfd28c37438053bc797d994de1e2e09c8112b44f4e9c790e8 , build time : Fri, 25 Oct 2024 13:30:36 UTC
  
linux-rt-drivers-intel-ice-docs-1.13.7-4.0601112001.ph5.x86_64.rpm | size : 12K , sha256 : fd924f3c1d25f0e227264573ffe2386405e494dbfa9689e75147305991f3c799 , build time : Fri, 25 Oct 2024 13:30:36 UTC
  
linux-rt-drivers-intel-ice-docs-1.14.9-2.0601112001.ph5.x86_64.rpm | size : 48K , sha256 : a5d9b629de627c07e52a61b30220a774488afe875fcf19e58e737328b32f679e , build time : Fri, 25 Oct 2024 13:30:36 UTC
  
linux-rt-drivers-intel-ice-docs-1.9.11-4.0601112001.ph5.x86_64.rpm | size : 12K , sha256 : a581105323c3681f13e6b6178d0f321ba333a04429e5966e2ec99d572b079323 , build time : Fri, 25 Oct 2024 13:30:46 UTC
  
linux-rt-stalld-ebpf-plugin-6.1.112-1.ph5.x86_64.rpm | size : 96K , sha256 : 3a77d624e23d783fc8d7adebd470319331e00e08c847491a349368195f8ab710 , build time : Fri, 25 Oct 2024 12:40:14 UTC
  
linux-tools-6.1.112-1.ph5.x86_64.rpm | size : 2.2M , sha256 : 58772ca7b1797a3bdd97901c99b9df89860dd07fa5a0bbb3b3140b7e32b7894a , build time : Fri, 25 Oct 2024 12:39:48 UTC
  
linux-rt-6.1.112-1.ph5.x86_64.rpm | size : 33M , sha256 : a42a625020578c9d3ffc0eba3cc6242d21825269a9ef9948f53c2d9e4bf20df5 , build time : Fri, 25 Oct 2024 13:55:19 UTC
  
linux-rt-devel-6.1.112-1.ph5.x86_64.rpm | size : 12M , sha256 : 81700b302942cf49aa7d2fed48417693efa503eeb1a3b091c1f6de3a94281609 , build time : Fri, 25 Oct 2024 12:40:14 UTC
  
linux-rt-docs-6.1.112-1.ph5.x86_64.rpm | size : 9.3M , sha256 : f3dae23cbdedb6b40395b60be7f97934d05e712df24baacce4d8be9223c6380d , build time : Fri, 25 Oct 2024 12:40:14 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-4.0601112001.ph5.x86_64.rpm | size : 252K , sha256 : b2a9d103d95a35d08b45a0a95ec5d2d107fef09d452bb737dcb3fa943ecb94c6 , build time : Fri, 25 Oct 2024 13:29:28 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-4.0601112001.ph5.x86_64.rpm | size : 252K , sha256 : b09a8cf7d1cdc42d61ae0879f99afa297debc28b64f56cfda99689141a05ec73 , build time : Fri, 25 Oct 2024 13:29:28 UTC
  
linux-rt-drivers-intel-i40e-2.25.7-2.0601112001.ph5.x86_64.rpm | size : 260K , sha256 : ec18d550dca4743c2bfa39935effbe833f237471a1f1d19c53b94650546e6bcc , build time : Fri, 25 Oct 2024 13:29:28 UTC
  
linux-rt-drivers-intel-i40e-docs-2.22.18-4.0601112001.ph5.x86_64.rpm | size : 12K , sha256 : ae24ce8e9e3be2ca778c22696362f3791203e56dfe39526ee611d130ee132ce4 , build time : Fri, 25 Oct 2024 13:29:28 UTC
  
linux-rt-drivers-intel-i40e-docs-2.23.17-4.0601112001.ph5.x86_64.rpm | size : 12K , sha256 : 452eb4f2c5520a4b572cf3d679036e4061b4a1596993963cd5a876afb224e603 , build time : Fri, 25 Oct 2024 13:29:28 UTC
  
linux-rt-drivers-intel-i40e-docs-2.25.7-2.0601112001.ph5.x86_64.rpm | size : 12K , sha256 : de5be5238d0aaf99251b3b642c6e44123fe60bd5e42be628dacccf8fae0cf200 , build time : Fri, 25 Oct 2024 13:29:28 UTC
  
linux-rt-drivers-intel-iavf-4.11.1-2.0601112001.ph5.x86_64.rpm | size : 108K , sha256 : 6ea37598a7056792f3def0d5a4d94849e9e2e76a4d560a7f845fe0a4ff2fb192 , build time : Fri, 25 Oct 2024 13:29:28 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.0601112001.ph5.x86_64.rpm | size : 84K , sha256 : a6c117717c0ef1a09901810127085788478b30743c2795f0bf784232edb9f64f , build time : Fri, 25 Oct 2024 13:29:28 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-4.0601112001.ph5.x86_64.rpm | size : 96K , sha256 : a88ea5dd4c59f0d131145e3de0da0c8c8bf3c0c5d553e611217117c66569deb9 , build time : Fri, 25 Oct 2024 13:29:28 UTC
  
linux-rt-drivers-intel-iavf-4.9.5-4.0601112001.ph5.x86_64.rpm | size : 104K , sha256 : 5f48ab77b86457ec33c04f49eda2efa20a00cbd91973e0fa46c14a66ac0175a9 , build time : Fri, 25 Oct 2024 13:29:28 UTC
  
linux-rt-drivers-intel-iavf-docs-4.11.1-2.0601112001.ph5.x86_64.rpm | size : 12K , sha256 : 174b75d9c74d9f711ff01432b17cfff1ce8c977b1b594afd203b567b3b97e100 , build time : Fri, 25 Oct 2024 13:29:28 UTC
  
linux-rt-drivers-intel-iavf-docs-4.5.3-4.0601112001.ph5.x86_64.rpm | size : 12K , sha256 : 083fd767c55979751c45544f0636492f402c3a64e87c9beb6eed07b336fd818d , build time : Fri, 25 Oct 2024 13:29:28 UTC
  
linux-rt-drivers-intel-iavf-docs-4.8.2-4.0601112001.ph5.x86_64.rpm | size : 12K , sha256 : f7ca605e93c408fa07a7eb84d315394a8ec250112a9dc0959a4a5fcb4c398d78 , build time : Fri, 25 Oct 2024 13:29:28 UTC
  
linux-rt-drivers-intel-iavf-docs-4.9.5-4.0601112001.ph5.x86_64.rpm | size : 12K , sha256 : fed082188ffc124414b01a1b6361c1415848b9914b92b089c0648aad4eb17b94 , build time : Fri, 25 Oct 2024 13:29:28 UTC
  
linux-rt-drivers-intel-ice-1.11.14-4.0601112001.ph5.x86_64.rpm | size : 464K , sha256 : b7219043ab7c02d3e8759088d1147498f3a7afeb49703229cc73d3bb35fd22ca , build time : Fri, 25 Oct 2024 13:30:12 UTC
  
linux-rt-drivers-intel-ice-1.12.7-4.0601112001.ph5.x86_64.rpm | size : 480K , sha256 : a26bff52cba55990f4b0e00b68429eb14472f648929d45a74c168fecaef7b002 , build time : Fri, 25 Oct 2024 13:30:36 UTC
  
linux-rt-drivers-intel-ice-1.13.7-4.0601112001.ph5.x86_64.rpm | size : 492K , sha256 : 388d986af9752ee513549930f2eaaa4e86e2986a4c9f470080ef0cb25a00dd04 , build time : Fri, 25 Oct 2024 13:30:36 UTC
  
linux-rt-drivers-intel-ice-1.14.9-2.0601112001.ph5.x86_64.rpm | size : 500K , sha256 : 0492073df41f50429d760ae8eebc6bc230b6bf16bcc5413d4ccc74e3a9b3b678 , build time : Fri, 25 Oct 2024 13:30:36 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.0601112001.ph5.x86_64.rpm | size : 420K , sha256 : e66ab1193ac91416e3e8102aefa9f1f2cc785b99ea1541575cfbd12a554b6531 , build time : Fri, 25 Oct 2024 13:30:46 UTC
  
linux-rt-drivers-intel-ice-docs-1.11.14-4.0601112001.ph5.x86_64.rpm | size : 12K , sha256 : 15e66ea89bed931f872d37a412e94236e24be11cfd2fc8999402d68e527960ff , build time : Fri, 25 Oct 2024 13:30:12 UTC
  
linux-rt-drivers-intel-ice-docs-1.12.7-4.0601112001.ph5.x86_64.rpm | size : 12K , sha256 : 5f8487784f08e8acfd28c37438053bc797d994de1e2e09c8112b44f4e9c790e8 , build time : Fri, 25 Oct 2024 13:30:36 UTC
  
linux-rt-drivers-intel-ice-docs-1.13.7-4.0601112001.ph5.x86_64.rpm | size : 12K , sha256 : fd924f3c1d25f0e227264573ffe2386405e494dbfa9689e75147305991f3c799 , build time : Fri, 25 Oct 2024 13:30:36 UTC
  
linux-rt-drivers-intel-ice-docs-1.14.9-2.0601112001.ph5.x86_64.rpm | size : 48K , sha256 : a5d9b629de627c07e52a61b30220a774488afe875fcf19e58e737328b32f679e , build time : Fri, 25 Oct 2024 13:30:36 UTC
  
linux-rt-drivers-intel-ice-docs-1.9.11-4.0601112001.ph5.x86_64.rpm | size : 12K , sha256 : a581105323c3681f13e6b6178d0f321ba333a04429e5966e2ec99d572b079323 , build time : Fri, 25 Oct 2024 13:30:46 UTC
  
linux-rt-stalld-ebpf-plugin-6.1.112-1.ph5.x86_64.rpm | size : 96K , sha256 : 3a77d624e23d783fc8d7adebd470319331e00e08c847491a349368195f8ab710 , build time : Fri, 25 Oct 2024 12:40:14 UTC
  
unbound-1.21.0-2.ph5.x86_64.rpm | size : 876K , sha256 : 28a13c9e3218bbba31b6a6e1e56d8e00ec479549c4024410571ecf2cc6ffa77f , build time : Fri, 25 Oct 2024 12:39:42 UTC
  
unbound-devel-1.21.0-2.ph5.x86_64.rpm | size : 20K , sha256 : 5a2c3426ae0e3a87b322829156390fc5423b0475968adad6d377080884e95ae4 , build time : Fri, 25 Oct 2024 12:39:42 UTC
  
unbound-docs-1.21.0-2.ph5.x86_64.rpm | size : 80K , sha256 : bdb895665eb04ab3a741fd5cfac85433e9cbaafccb36729278ce24f65a795770 , build time : Fri, 25 Oct 2024 12:39:42 UTC
