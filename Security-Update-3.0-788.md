



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-3.0-0788
  
Type            : Security
  
Severity        : ['Important']
  
Issue date      : 2024-08-28
  
Affected Release: 3.0

## Details
  
Updates of ['linux-rt', 'linux', 'linux-aws', 'linux-secure', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-rt - ['[CVE-2024-42301](https://nvd.nist.gov/vuln/detail/CVE-2024-42301)', '[CVE-2024-42271](https://nvd.nist.gov/vuln/detail/CVE-2024-42271)', '[CVE-2024-42285](https://nvd.nist.gov/vuln/detail/CVE-2024-42285)', '[CVE-2024-43858](https://nvd.nist.gov/vuln/detail/CVE-2024-43858)', '[CVE-2024-27397](https://nvd.nist.gov/vuln/detail/CVE-2024-27397)', '[CVE-2024-42284](https://nvd.nist.gov/vuln/detail/CVE-2024-42284)']
  
linux - ['[CVE-2024-42301](https://nvd.nist.gov/vuln/detail/CVE-2024-42301)', '[CVE-2024-42271](https://nvd.nist.gov/vuln/detail/CVE-2024-42271)', '[CVE-2024-42285](https://nvd.nist.gov/vuln/detail/CVE-2024-42285)', '[CVE-2024-43858](https://nvd.nist.gov/vuln/detail/CVE-2024-43858)', '[CVE-2024-27397](https://nvd.nist.gov/vuln/detail/CVE-2024-27397)', '[CVE-2024-42284](https://nvd.nist.gov/vuln/detail/CVE-2024-42284)']
  
linux-aws - ['[CVE-2024-42301](https://nvd.nist.gov/vuln/detail/CVE-2024-42301)', '[CVE-2024-42271](https://nvd.nist.gov/vuln/detail/CVE-2024-42271)', '[CVE-2024-42285](https://nvd.nist.gov/vuln/detail/CVE-2024-42285)', '[CVE-2024-43858](https://nvd.nist.gov/vuln/detail/CVE-2024-43858)', '[CVE-2024-27397](https://nvd.nist.gov/vuln/detail/CVE-2024-27397)', '[CVE-2024-42284](https://nvd.nist.gov/vuln/detail/CVE-2024-42284)']
  
linux-secure - ['[CVE-2024-27397](https://nvd.nist.gov/vuln/detail/CVE-2024-27397)']
  
linux-esx - ['[CVE-2024-42301](https://nvd.nist.gov/vuln/detail/CVE-2024-42301)', '[CVE-2024-42271](https://nvd.nist.gov/vuln/detail/CVE-2024-42271)', '[CVE-2024-42285](https://nvd.nist.gov/vuln/detail/CVE-2024-42285)', '[CVE-2024-43858](https://nvd.nist.gov/vuln/detail/CVE-2024-43858)', '[CVE-2024-27397](https://nvd.nist.gov/vuln/detail/CVE-2024-27397)', '[CVE-2024-42284](https://nvd.nist.gov/vuln/detail/CVE-2024-42284)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-rt', 'linux', 'linux-aws', 'linux-secure', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-rt-4.19.320-1.ph3.x86_64.rpm | size : 21M , sha256 : 19b0b690c6ca64b0fd0918f5df75f64cc5710a05ba13ae01d23bf2568cf3d601 , build time : Tue, 27 Aug 2024 21:29:39 UTC
  
linux-rt-devel-4.19.320-1.ph3.x86_64.rpm | size : 13M , sha256 : 49b72125bc3955133f80ce97871ad56d47d1af0691f217d99b1ac15505a0f660 , build time : Tue, 27 Aug 2024 21:02:17 UTC
  
linux-rt-docs-4.19.320-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 155c9dd473d689effad5a9ce6d73aff2d70a6c055d6ff8586c21cf04277e32ee , build time : Tue, 27 Aug 2024 21:02:17 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.320-1.ph3.x86_64.rpm | size : 224K , sha256 : cb06f2633955e5cb46860afe107417070ef9a6ca9843661ddfc649235d752a6b , build time : Tue, 27 Aug 2024 21:02:17 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.320-1.ph3.x86_64.rpm | size : 224K , sha256 : 8ed48ecaae0792c6085aa7400c628e436373e24b0230bf361ae3acb1225f7d68 , build time : Tue, 27 Aug 2024 21:02:17 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-4.19.320-1.ph3.x86_64.rpm | size : 228K , sha256 : c0b86d7ccf4375e0a52a48ed787c1bdad7b212d6dd27829e2f66b7e641234688 , build time : Tue, 27 Aug 2024 21:02:17 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-4.19.320-1.ph3.x86_64.rpm | size : 228K , sha256 : 062e7b475881f65b656c1ff811c8d35beb99173f7bde211be35dea828dbe3543 , build time : Tue, 27 Aug 2024 21:02:17 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.320-1.ph3.x86_64.rpm | size : 84K , sha256 : 9821a4c69122e8c7a764ce03039a6888b280e099200e49354bbecfb4d80382e2 , build time : Tue, 27 Aug 2024 21:02:17 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.320-1.ph3.x86_64.rpm | size : 92K , sha256 : 8d38c0c95ab478c4b718edbf10133ee945b3f7177fe27482f97fd07ad210f45d , build time : Tue, 27 Aug 2024 21:02:17 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.320-1.ph3.x86_64.rpm | size : 96K , sha256 : 679da18e71fd520c9a848cdb9813c7e558b384631e3da2b499e4b0ed31703851 , build time : Tue, 27 Aug 2024 21:02:17 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-4.19.320-1.ph3.x86_64.rpm | size : 104K , sha256 : dd8e69f26bd0788ffcac4ae945129063160cb13ad3570a07838e6f5ce51b047e , build time : Tue, 27 Aug 2024 21:02:17 UTC
  
linux-rt-drivers-intel-iavf-4.9.1-4.19.320-1.ph3.x86_64.rpm | size : 108K , sha256 : 0435a5b812009bf8c86c8aedbac9611265ba7124bf1be1effa65b8328ffb1ea4 , build time : Tue, 27 Aug 2024 21:02:17 UTC
  
linux-rt-drivers-intel-iavf-4.9.5-4.19.320-1.ph3.x86_64.rpm | size : 108K , sha256 : 71d615f6f7d9d425e51f0fdb050ec18274b789974c269b32a1a1564b59fdec5d , build time : Tue, 27 Aug 2024 21:02:17 UTC
  
linux-rt-drivers-intel-ice-1.11.14-4.19.320-1.ph3.x86_64.rpm | size : 420K , sha256 : d17c5b21b86ba8b28c32092cdff427dab60c78919b64f2f19ecb59a1913d6b57 , build time : Tue, 27 Aug 2024 21:02:17 UTC
  
linux-rt-drivers-intel-ice-1.12.7-4.19.320-1.ph3.x86_64.rpm | size : 432K , sha256 : b4f7b988800fd6e10a219c8a8a68879871e70879121a813d3930e0bfa2cd1e3a , build time : Tue, 27 Aug 2024 21:02:17 UTC
  
linux-rt-drivers-intel-ice-1.13.7-4.19.320-1.ph3.x86_64.rpm | size : 440K , sha256 : 49e51755899a22cc8a2b29bdfa7bef1b36cd139548bdf7c8f8a44b4cd2c06624 , build time : Tue, 27 Aug 2024 21:02:17 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.320-1.ph3.x86_64.rpm | size : 348K , sha256 : cebc817971a7f812a159352d728e08564427425d2a2f3d7464a1c00da69a45d0 , build time : Tue, 27 Aug 2024 21:02:17 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.320-1.ph3.x86_64.rpm | size : 376K , sha256 : d8122334c4e43059842035aa51d81f3620c9457d0c46792276537e891df70ac4 , build time : Tue, 27 Aug 2024 21:02:17 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.320-1.ph3.x86_64.rpm | size : 380K , sha256 : 9e5c719416ec0fb6f5a8c7a6ac86b9302335e1c63ec180656c2a3c7e33d5555d , build time : Tue, 27 Aug 2024 21:02:17 UTC
  
linux-4.19.320-1.ph3.x86_64.rpm | size : 23M , sha256 : dc390594a9f7f985449b1a7ae7879428bb4d304482dbafb00b01fb61640c8171 , build time : Tue, 27 Aug 2024 21:30:23 UTC
  
linux-aws-4.19.320-1.ph3.x86_64.rpm | size : 17M , sha256 : c438d24e935c636638e1b46d223c555da588ff9fdb08526fc2f45b21bef425dd , build time : Tue, 27 Aug 2024 20:58:37 UTC
  
linux-aws-devel-4.19.320-1.ph3.x86_64.rpm | size : 13M , sha256 : 0c38b9ffc240ec53fbea91b5f59529cc9586830fefd6266acdf85aaea601c4db , build time : Tue, 27 Aug 2024 20:58:37 UTC
  
linux-aws-docs-4.19.320-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 691cb2799c2400eb3d130918de245a05cd90024827c5cfd24df45d858ec849ac , build time : Tue, 27 Aug 2024 20:58:37 UTC
  
linux-aws-drivers-gpu-4.19.320-1.ph3.x86_64.rpm | size : 1.6M , sha256 : bdf59125b676c4a0aa0e3d98e4df0c203c19f0edb5d1046080113c84fa727213 , build time : Tue, 27 Aug 2024 20:58:37 UTC
  
linux-aws-hmacgen-4.19.320-1.ph3.x86_64.rpm | size : 36K , sha256 : ed7e951c8e4ad293bc15b45806bc205033046999bb46d1e273b6a2a80fdd658e , build time : Tue, 27 Aug 2024 20:58:37 UTC
  
linux-aws-oprofile-4.19.320-1.ph3.x86_64.rpm | size : 48K , sha256 : ba75878665b340dbd12377437b1ef3df9f3cd2b575a318cf3228963a6d05661d , build time : Tue, 27 Aug 2024 20:58:37 UTC
  
linux-aws-sound-4.19.320-1.ph3.x86_64.rpm | size : 264K , sha256 : 1cfe7db0ee3aaeeca3b8883dee32e50dd899d8c13988957d0bcc72a7afc6c9dc , build time : Tue, 27 Aug 2024 20:58:37 UTC
  
linux-devel-4.19.320-1.ph3.x86_64.rpm | size : 13M , sha256 : 161338d48def4ae1c44c5b18768821b9052b28af855b7c01652406c078560a16 , build time : Tue, 27 Aug 2024 21:01:50 UTC
  
linux-docs-4.19.320-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 6a2a46e4102bed89e639f1da68c97249a7e99f9c5da7886e42b4bd12be5f0c54 , build time : Tue, 27 Aug 2024 21:01:50 UTC
  
linux-drivers-gpu-4.19.320-1.ph3.x86_64.rpm | size : 1.6M , sha256 : 3d4c277f377fed60815b6f946a0b2e77a36e90d701af1fd685690af3b1cfd088 , build time : Tue, 27 Aug 2024 21:01:50 UTC
  
linux-drivers-intel-sgx-4.19.320-1.ph3.x86_64.rpm | size : 64K , sha256 : a0a64e5376b411a7b25ec4d8fa376b137db59191e18da64e7ef5f44608c072df , build time : Tue, 27 Aug 2024 21:01:50 UTC
  
linux-drivers-sound-4.19.320-1.ph3.x86_64.rpm | size : 576K , sha256 : 64bdfe350e964dae7a1e9d41856c7ce4de501ecdfd96ef2b104cc4f63d0e9d80 , build time : Tue, 27 Aug 2024 21:01:50 UTC
  
linux-esx-4.19.320-1.ph3.x86_64.rpm | size : 12M , sha256 : 7e2f1c4de2144bce413208fbefd9e18808f288d92eac15fd56ca70da70bc1d02 , build time : Tue, 27 Aug 2024 21:31:26 UTC
  
linux-esx-devel-4.19.320-1.ph3.x86_64.rpm | size : 13M , sha256 : bf296620ca2afd95aec9e1dbb1b1ccf187d4edb050874b5ab7ea7b72fa235d7b , build time : Tue, 27 Aug 2024 20:57:51 UTC
  
linux-esx-docs-4.19.320-1.ph3.x86_64.rpm | size : 8.3M , sha256 : f1bfd51e2e2e4a85b7a41a91607a4794c19d5b02f16e059efcd945e35ceaa475 , build time : Tue, 27 Aug 2024 20:57:51 UTC
  
linux-esx-hmacgen-4.19.320-1.ph3.x86_64.rpm | size : 52K , sha256 : 410219a8badb323f99d74aa4d0670a6664e8cdb4d34e7d97be37616d1de9cc32 , build time : Tue, 27 Aug 2024 20:57:51 UTC
  
linux-hmacgen-4.19.320-1.ph3.x86_64.rpm | size : 56K , sha256 : cc899f850e464b4d06b1f7806d85473018696f761384a3be69700f3a55d05066 , build time : Tue, 27 Aug 2024 21:01:50 UTC
  
linux-oprofile-4.19.320-1.ph3.x86_64.rpm | size : 72K , sha256 : 8df24351fff3bea87b3d13e3ca5d65de0b8143ab8268f1a88195908768b992e2 , build time : Tue, 27 Aug 2024 21:01:50 UTC
  
linux-python3-perf-4.19.320-1.ph3.x86_64.rpm | size : 176K , sha256 : 1c7211a1cf689e484ffd14e386c398adc4055a1ea941fdbabbdfb8c2f52c7b95 , build time : Tue, 27 Aug 2024 21:01:50 UTC
  
linux-rt-4.19.320-1.ph3.x86_64.rpm | size : 21M , sha256 : 19b0b690c6ca64b0fd0918f5df75f64cc5710a05ba13ae01d23bf2568cf3d601 , build time : Tue, 27 Aug 2024 21:29:39 UTC
  
linux-rt-devel-4.19.320-1.ph3.x86_64.rpm | size : 13M , sha256 : 49b72125bc3955133f80ce97871ad56d47d1af0691f217d99b1ac15505a0f660 , build time : Tue, 27 Aug 2024 21:02:17 UTC
  
linux-rt-docs-4.19.320-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 155c9dd473d689effad5a9ce6d73aff2d70a6c055d6ff8586c21cf04277e32ee , build time : Tue, 27 Aug 2024 21:02:17 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.320-1.ph3.x86_64.rpm | size : 224K , sha256 : cb06f2633955e5cb46860afe107417070ef9a6ca9843661ddfc649235d752a6b , build time : Tue, 27 Aug 2024 21:02:17 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.320-1.ph3.x86_64.rpm | size : 224K , sha256 : 8ed48ecaae0792c6085aa7400c628e436373e24b0230bf361ae3acb1225f7d68 , build time : Tue, 27 Aug 2024 21:02:17 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-4.19.320-1.ph3.x86_64.rpm | size : 228K , sha256 : c0b86d7ccf4375e0a52a48ed787c1bdad7b212d6dd27829e2f66b7e641234688 , build time : Tue, 27 Aug 2024 21:02:17 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-4.19.320-1.ph3.x86_64.rpm | size : 228K , sha256 : 062e7b475881f65b656c1ff811c8d35beb99173f7bde211be35dea828dbe3543 , build time : Tue, 27 Aug 2024 21:02:17 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.320-1.ph3.x86_64.rpm | size : 84K , sha256 : 9821a4c69122e8c7a764ce03039a6888b280e099200e49354bbecfb4d80382e2 , build time : Tue, 27 Aug 2024 21:02:17 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.320-1.ph3.x86_64.rpm | size : 92K , sha256 : 8d38c0c95ab478c4b718edbf10133ee945b3f7177fe27482f97fd07ad210f45d , build time : Tue, 27 Aug 2024 21:02:17 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.320-1.ph3.x86_64.rpm | size : 96K , sha256 : 679da18e71fd520c9a848cdb9813c7e558b384631e3da2b499e4b0ed31703851 , build time : Tue, 27 Aug 2024 21:02:17 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-4.19.320-1.ph3.x86_64.rpm | size : 104K , sha256 : dd8e69f26bd0788ffcac4ae945129063160cb13ad3570a07838e6f5ce51b047e , build time : Tue, 27 Aug 2024 21:02:17 UTC
  
linux-rt-drivers-intel-iavf-4.9.1-4.19.320-1.ph3.x86_64.rpm | size : 108K , sha256 : 0435a5b812009bf8c86c8aedbac9611265ba7124bf1be1effa65b8328ffb1ea4 , build time : Tue, 27 Aug 2024 21:02:17 UTC
  
linux-rt-drivers-intel-iavf-4.9.5-4.19.320-1.ph3.x86_64.rpm | size : 108K , sha256 : 71d615f6f7d9d425e51f0fdb050ec18274b789974c269b32a1a1564b59fdec5d , build time : Tue, 27 Aug 2024 21:02:17 UTC
  
linux-rt-drivers-intel-ice-1.11.14-4.19.320-1.ph3.x86_64.rpm | size : 420K , sha256 : d17c5b21b86ba8b28c32092cdff427dab60c78919b64f2f19ecb59a1913d6b57 , build time : Tue, 27 Aug 2024 21:02:17 UTC
  
linux-rt-drivers-intel-ice-1.12.7-4.19.320-1.ph3.x86_64.rpm | size : 432K , sha256 : b4f7b988800fd6e10a219c8a8a68879871e70879121a813d3930e0bfa2cd1e3a , build time : Tue, 27 Aug 2024 21:02:17 UTC
  
linux-rt-drivers-intel-ice-1.13.7-4.19.320-1.ph3.x86_64.rpm | size : 440K , sha256 : 49e51755899a22cc8a2b29bdfa7bef1b36cd139548bdf7c8f8a44b4cd2c06624 , build time : Tue, 27 Aug 2024 21:02:17 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.320-1.ph3.x86_64.rpm | size : 348K , sha256 : cebc817971a7f812a159352d728e08564427425d2a2f3d7464a1c00da69a45d0 , build time : Tue, 27 Aug 2024 21:02:17 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.320-1.ph3.x86_64.rpm | size : 376K , sha256 : d8122334c4e43059842035aa51d81f3620c9457d0c46792276537e891df70ac4 , build time : Tue, 27 Aug 2024 21:02:17 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.320-1.ph3.x86_64.rpm | size : 380K , sha256 : 9e5c719416ec0fb6f5a8c7a6ac86b9302335e1c63ec180656c2a3c7e33d5555d , build time : Tue, 27 Aug 2024 21:02:17 UTC
  
linux-secure-4.19.320-1.ph3.x86_64.rpm | size : 24M , sha256 : 3db47d52dbfc44e78a7c4b562fdd0e15160b918e975dde208f034d0afeb8f19b , build time : Tue, 27 Aug 2024 21:29:39 UTC
  
linux-secure-devel-4.19.320-1.ph3.x86_64.rpm | size : 13M , sha256 : b5a645d035e016b5cf0f6d05cc959bfcf0ff6a95c935ec9b4684815f2a0155d4 , build time : Tue, 27 Aug 2024 20:59:15 UTC
  
linux-secure-docs-4.19.320-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 0516025b4edce94f7f2a31fe2adb8bf34b6286ece3af4106df4671acbd8a7b23 , build time : Tue, 27 Aug 2024 20:59:15 UTC
  
linux-secure-hmacgen-4.19.320-1.ph3.x86_64.rpm | size : 40K , sha256 : 5a8b02530e07547710537b3c73de45d808f013965c6baf8b8cb5d2e46bd38856 , build time : Tue, 27 Aug 2024 20:59:15 UTC
  
linux-secure-lkcm-4.19.320-1.ph3.x86_64.rpm | size : 44K , sha256 : e1653381a23a9643dd7cc7f44d189b3bed7c5c431b76fabd0c3187106b6f9bd0 , build time : Tue, 27 Aug 2024 20:59:15 UTC
  
linux-tools-4.19.320-1.ph3.x86_64.rpm | size : 9.8M , sha256 : a7dc0d32bffbc793141a9b5622ad3c0977166a027652cd966653ff9799851d61 , build time : Tue, 27 Aug 2024 21:01:50 UTC
  
linux-aws-4.19.320-1.ph3.x86_64.rpm | size : 17M , sha256 : c438d24e935c636638e1b46d223c555da588ff9fdb08526fc2f45b21bef425dd , build time : Tue, 27 Aug 2024 20:58:37 UTC
  
linux-aws-devel-4.19.320-1.ph3.x86_64.rpm | size : 13M , sha256 : 0c38b9ffc240ec53fbea91b5f59529cc9586830fefd6266acdf85aaea601c4db , build time : Tue, 27 Aug 2024 20:58:37 UTC
  
linux-aws-docs-4.19.320-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 691cb2799c2400eb3d130918de245a05cd90024827c5cfd24df45d858ec849ac , build time : Tue, 27 Aug 2024 20:58:37 UTC
  
linux-aws-drivers-gpu-4.19.320-1.ph3.x86_64.rpm | size : 1.6M , sha256 : bdf59125b676c4a0aa0e3d98e4df0c203c19f0edb5d1046080113c84fa727213 , build time : Tue, 27 Aug 2024 20:58:37 UTC
  
linux-aws-hmacgen-4.19.320-1.ph3.x86_64.rpm | size : 36K , sha256 : ed7e951c8e4ad293bc15b45806bc205033046999bb46d1e273b6a2a80fdd658e , build time : Tue, 27 Aug 2024 20:58:37 UTC
  
linux-aws-oprofile-4.19.320-1.ph3.x86_64.rpm | size : 48K , sha256 : ba75878665b340dbd12377437b1ef3df9f3cd2b575a318cf3228963a6d05661d , build time : Tue, 27 Aug 2024 20:58:37 UTC
  
linux-aws-sound-4.19.320-1.ph3.x86_64.rpm | size : 264K , sha256 : 1cfe7db0ee3aaeeca3b8883dee32e50dd899d8c13988957d0bcc72a7afc6c9dc , build time : Tue, 27 Aug 2024 20:58:37 UTC
  
linux-secure-4.19.320-1.ph3.x86_64.rpm | size : 24M , sha256 : 3db47d52dbfc44e78a7c4b562fdd0e15160b918e975dde208f034d0afeb8f19b , build time : Tue, 27 Aug 2024 21:29:39 UTC
  
linux-secure-devel-4.19.320-1.ph3.x86_64.rpm | size : 13M , sha256 : b5a645d035e016b5cf0f6d05cc959bfcf0ff6a95c935ec9b4684815f2a0155d4 , build time : Tue, 27 Aug 2024 20:59:15 UTC
  
linux-secure-docs-4.19.320-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 0516025b4edce94f7f2a31fe2adb8bf34b6286ece3af4106df4671acbd8a7b23 , build time : Tue, 27 Aug 2024 20:59:15 UTC
  
linux-secure-hmacgen-4.19.320-1.ph3.x86_64.rpm | size : 40K , sha256 : 5a8b02530e07547710537b3c73de45d808f013965c6baf8b8cb5d2e46bd38856 , build time : Tue, 27 Aug 2024 20:59:15 UTC
  
linux-secure-lkcm-4.19.320-1.ph3.x86_64.rpm | size : 44K , sha256 : e1653381a23a9643dd7cc7f44d189b3bed7c5c431b76fabd0c3187106b6f9bd0 , build time : Tue, 27 Aug 2024 20:59:15 UTC
  
linux-esx-4.19.320-1.ph3.x86_64.rpm | size : 12M , sha256 : 7e2f1c4de2144bce413208fbefd9e18808f288d92eac15fd56ca70da70bc1d02 , build time : Tue, 27 Aug 2024 21:31:26 UTC
  
linux-esx-devel-4.19.320-1.ph3.x86_64.rpm | size : 13M , sha256 : bf296620ca2afd95aec9e1dbb1b1ccf187d4edb050874b5ab7ea7b72fa235d7b , build time : Tue, 27 Aug 2024 20:57:51 UTC
  
linux-esx-docs-4.19.320-1.ph3.x86_64.rpm | size : 8.3M , sha256 : f1bfd51e2e2e4a85b7a41a91607a4794c19d5b02f16e059efcd945e35ceaa475 , build time : Tue, 27 Aug 2024 20:57:51 UTC
  
linux-esx-hmacgen-4.19.320-1.ph3.x86_64.rpm | size : 52K , sha256 : 410219a8badb323f99d74aa4d0670a6664e8cdb4d34e7d97be37616d1de9cc32 , build time : Tue, 27 Aug 2024 20:57:51 UTC
