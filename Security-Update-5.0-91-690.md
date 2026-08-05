



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2025-5.0-91-0690
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2025-11-25
  
Affected Release: 5.0-91

## Details
  
Updates of ['squid', 'linux', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Important
  
squid - ['[CVE-2025-62168](https://nvd.nist.gov/vuln/detail/CVE-2025-62168)']
  
linux - ['[CVE-2025-40110](https://nvd.nist.gov/vuln/detail/CVE-2025-40110)']
  
linux-esx - ['[CVE-2025-40110](https://nvd.nist.gov/vuln/detail/CVE-2025-40110)']

### Moderate
  
squid - ['[CVE-2025-59362](https://nvd.nist.gov/vuln/detail/CVE-2025-59362)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
squid-6.12-5.ph5.x86_64.rpm | size : 3.1M , sha256 : 1d3df8bc2c3d6cc66c1770f0795886ef501d1f8310bccbca02adbfd5ec9acdd4 , build time : Tue, 25 Nov 2025 06:08:45 UTC
  
linux-6.1.158-5.ph5.x86_64.rpm | size : 46M , sha256 : c8b0e133d07715eb94fe2fecc0f906fa1eea43af52f7e0551ecacb9214b8a785 , build time : Tue, 25 Nov 2025 06:09:16 UTC
  
linux-devel-6.1.158-5.ph5.x86_64.rpm | size : 13M , sha256 : 4f30d3ebe7a8d4d4e7323fca06a8dedc1006de36372aad4fac4d094b56429cdb , build time : Tue, 25 Nov 2025 06:09:16 UTC
  
linux-docs-6.1.158-5.ph5.x86_64.rpm | size : 9.3M , sha256 : 12ae4c4efe63e82b897810dd395f27d8aab227705ef19bdc0d160532c83d8ce3 , build time : Tue, 25 Nov 2025 06:09:16 UTC
  
linux-drivers-gpu-6.1.158-5.ph5.x86_64.rpm | size : 5.2M , sha256 : 3f4cdcda71525948aa8643c299aca510fab7c14d756e5dd414b3b23ddbff5ea6 , build time : Tue, 25 Nov 2025 06:09:16 UTC
  
linux-drivers-intel-i40e-2.22.18-9.0601158005.ph5.x86_64.rpm | size : 268K , sha256 : 5b27660f83d53048da8c424a8cff6333cdad75213afcb5ea54aad8597f492b4e , build time : Tue, 25 Nov 2025 07:06:09 UTC
  
linux-drivers-intel-i40e-docs-2.22.18-9.0601158005.ph5.x86_64.rpm | size : 12K , sha256 : 23f903f3f5abc9a73b3c8bba76320d6b67344010f9c3bc5dc02179fdacef3555 , build time : Tue, 25 Nov 2025 07:06:09 UTC
  
linux-drivers-intel-iavf-4.9.5-8.0601158005.ph5.x86_64.rpm | size : 108K , sha256 : 84c126bf0e785fcc0c092d6fc79fe4f8915cf430e4eeba5cbcf673ac7e1067a8 , build time : Tue, 25 Nov 2025 07:06:09 UTC
  
linux-drivers-intel-iavf-docs-4.9.5-8.0601158005.ph5.x86_64.rpm | size : 12K , sha256 : c67ec6b5b76641c06db10509717f428d34f31cca41909c3ce00d0fdbc0465871 , build time : Tue, 25 Nov 2025 07:06:09 UTC
  
linux-drivers-intel-ice-1.13.7-8.0601158005.ph5.x86_64.rpm | size : 528K , sha256 : aa98f4dc3d0a4ec5d878d302eea33aae4a0212348ffde8fb45919cc1382da174 , build time : Tue, 25 Nov 2025 07:06:08 UTC
  
linux-drivers-intel-ice-docs-1.13.7-8.0601158005.ph5.x86_64.rpm | size : 12K , sha256 : 5614c0408204a721824dfaad15f8cab0d43dc7021cf93b5eb63f3a9a9130b87b , build time : Tue, 25 Nov 2025 07:06:08 UTC
  
linux-drivers-sound-6.1.158-5.ph5.x86_64.rpm | size : 1012K , sha256 : 9ca98689f84b93faf16688a7374c20b8849a0aaccdd7cae702819e2dd2d0d71b , build time : Tue, 25 Nov 2025 06:09:16 UTC
  
linux-esx-6.1.158-5.ph5.x86_64.rpm | size : 17M , sha256 : 79853e9b54b63ed64e0d1bdad5c459c9aab1701144846c2fbe4bd7c4d4b4d76d , build time : Tue, 25 Nov 2025 06:09:15 UTC
  
linux-esx-devel-6.1.158-5.ph5.x86_64.rpm | size : 12M , sha256 : eb09f2a7dd4742af06c0cb5ddfce4c7cf24d68007da1f749225ac811fc49feba , build time : Tue, 25 Nov 2025 06:09:15 UTC
  
linux-esx-docs-6.1.158-5.ph5.x86_64.rpm | size : 9.3M , sha256 : 0c07cdea1c3b43676e32c503cd13a078be298f86d02e2a77b3f19366f7422636 , build time : Tue, 25 Nov 2025 06:09:15 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-9.0601158005.ph5.x86_64.rpm | size : 232K , sha256 : c004c632aa286c6bd62f50f9d409d904012692e9b82cae2544273c4da98610ed , build time : Tue, 25 Nov 2025 06:41:29 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-9.0601158005.ph5.x86_64.rpm | size : 12K , sha256 : fee0753429609a4ae5f0f0cb203b0e5aa7f740b46b27aef20fbda551be193605 , build time : Tue, 25 Nov 2025 06:41:29 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-8.0601158005.ph5.x86_64.rpm | size : 96K , sha256 : 366a0177e05c270a98dd7579cfa3661242ca78348a1a04c352a243d74d4a7a43 , build time : Tue, 25 Nov 2025 06:41:29 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-8.0601158005.ph5.x86_64.rpm | size : 12K , sha256 : 45b33f2af9474e3191c9db1052d308f54a701f9f9a9144151f803aeb0179eee8 , build time : Tue, 25 Nov 2025 06:41:29 UTC
  
linux-esx-drivers-intel-ice-1.13.7-8.0601158005.ph5.x86_64.rpm | size : 456K , sha256 : 27e7be2f68366f4ef05e28026133fe4bb984158193eaa323762b59d7d24e8fbf , build time : Tue, 25 Nov 2025 06:42:18 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-8.0601158005.ph5.x86_64.rpm | size : 12K , sha256 : 2243447640448af869ded48c918d6a4e14ac251548d9184a34b69d355019c86a , build time : Tue, 25 Nov 2025 06:42:18 UTC
  
linux-python3-perf-6.1.158-5.ph5.x86_64.rpm | size : 216K , sha256 : 4da571ed306c991c29615ed2e13e939fa157f20decb57b332acd0a547be09910 , build time : Tue, 25 Nov 2025 06:09:16 UTC
  
linux-rt-6.1.158-5.ph5.x86_64.rpm | size : 33M , sha256 : 6d500caa8db7c903d4dd421d603f7e8d2c1e273c551e4e83ea43439d40aae659 , build time : Tue, 25 Nov 2025 06:09:17 UTC
  
linux-rt-devel-6.1.158-5.ph5.x86_64.rpm | size : 12M , sha256 : 5702877424c9abd347e29d955aadb50d907fbbba931d215c9846dbc878d22806 , build time : Tue, 25 Nov 2025 06:09:17 UTC
  
linux-rt-docs-6.1.158-5.ph5.x86_64.rpm | size : 9.3M , sha256 : bbcb5a281aa9d3bd8e4a67e0809cc1c4ae7a96a4681eaf4907322898a595b2a6 , build time : Tue, 25 Nov 2025 06:09:17 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-9.0601158005.ph5.x86_64.rpm | size : 252K , sha256 : 6da0fe6f4b50be664de3ebb6a987e30b7a8081fe81ba9e1414499712dabc7e03 , build time : Tue, 25 Nov 2025 06:55:08 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-9.0601158005.ph5.x86_64.rpm | size : 256K , sha256 : edda2a0f207b1035cf2c70593b9590176eedd78d6b744e0460dd8b9c3f4392a0 , build time : Tue, 25 Nov 2025 06:55:08 UTC
  
linux-rt-drivers-intel-i40e-2.25.7-7.0601158005.ph5.x86_64.rpm | size : 260K , sha256 : 3a10bfe0629ca93a0011f20e15d1f1ccf115dc1ac1eb5630ffb56527a1946c56 , build time : Tue, 25 Nov 2025 06:55:09 UTC
  
linux-rt-drivers-intel-i40e-docs-2.22.18-9.0601158005.ph5.x86_64.rpm | size : 12K , sha256 : ffe15034c89c3b18283c745a5ebfb1ddd749c67ecbead168204020a3859bdc37 , build time : Tue, 25 Nov 2025 06:55:08 UTC
  
linux-rt-drivers-intel-i40e-docs-2.23.17-9.0601158005.ph5.x86_64.rpm | size : 12K , sha256 : 4b9f9b12b0533948f27a55fea02438a9333a909c5fe2bfb6ec4213ab5f05ed5e , build time : Tue, 25 Nov 2025 06:55:08 UTC
  
linux-rt-drivers-intel-i40e-docs-2.25.7-7.0601158005.ph5.x86_64.rpm | size : 12K , sha256 : 0db94dfa3e16813892331f4f1f37cff71338f9b8bf3183dc6b66ffcc0baa54a7 , build time : Tue, 25 Nov 2025 06:55:09 UTC
  
linux-rt-drivers-intel-iavf-4.11.1-6.0601158005.ph5.x86_64.rpm | size : 108K , sha256 : d42e4ebce938127988607988559120883c8c456ccebb48182a05d74cf0d1f405 , build time : Tue, 25 Nov 2025 06:56:09 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-8.0601158005.ph5.x86_64.rpm | size : 88K , sha256 : cad975e08b0b98427065e740be9bcfa89ba63c645076ec1b3bba58b781358217 , build time : Tue, 25 Nov 2025 06:56:14 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-8.0601158005.ph5.x86_64.rpm | size : 100K , sha256 : ffd089b2555120ee7af6bc1ab1a25eab95456638fbaf50af0c5322d58a2ee729 , build time : Tue, 25 Nov 2025 06:56:14 UTC
  
linux-rt-drivers-intel-iavf-4.9.5-8.0601158005.ph5.x86_64.rpm | size : 104K , sha256 : f15ad45feee4e827906540a9f8c17e7fd5a927b145cf1e24424ba45b13a9b142 , build time : Tue, 25 Nov 2025 06:56:57 UTC
  
linux-rt-drivers-intel-iavf-docs-4.11.1-6.0601158005.ph5.x86_64.rpm | size : 12K , sha256 : a44edc1b88d4a3d30745d2559c5e33edb938784b2f75af663cb1c709ff0fd81f , build time : Tue, 25 Nov 2025 06:56:09 UTC
  
linux-rt-drivers-intel-iavf-docs-4.5.3-8.0601158005.ph5.x86_64.rpm | size : 12K , sha256 : eba78aa357d54fcbe6cbceced17691bc86e56ce3abb436c031019e6d3dd5b240 , build time : Tue, 25 Nov 2025 06:56:14 UTC
  
linux-rt-drivers-intel-iavf-docs-4.8.2-8.0601158005.ph5.x86_64.rpm | size : 12K , sha256 : 74021ca7cc229f72cfb951b54b62580fe2d6ab68c75f60cf33b21413fe53f6a5 , build time : Tue, 25 Nov 2025 06:56:14 UTC
  
linux-rt-drivers-intel-iavf-docs-4.9.5-8.0601158005.ph5.x86_64.rpm | size : 12K , sha256 : 929dcbafbd69ae99d6e6cbc862f1e48f83513ea112473f5a9a47340ef187272c , build time : Tue, 25 Nov 2025 06:56:57 UTC
  
linux-rt-drivers-intel-ice-1.11.14-8.0601158005.ph5.x86_64.rpm | size : 464K , sha256 : e6deb44a85990cc809af7d8473d831c4d52623d48d3c95c04d64d23873d62ea9 , build time : Tue, 25 Nov 2025 06:57:03 UTC
  
linux-rt-drivers-intel-ice-1.12.7-8.0601158005.ph5.x86_64.rpm | size : 480K , sha256 : 66b6e61540dc39a6899c104c6b85c91edb83e3fcdd2610d2a7d10fe403a739a2 , build time : Tue, 25 Nov 2025 06:57:04 UTC
  
linux-rt-drivers-intel-ice-1.13.7-8.0601158005.ph5.x86_64.rpm | size : 492K , sha256 : f5140496fa498f53245c1f25a9dcb25c99fc0d3e12c27bf36f2faae6b36cc896 , build time : Tue, 25 Nov 2025 06:57:46 UTC
  
linux-rt-drivers-intel-ice-1.14.9-6.0601158005.ph5.x86_64.rpm | size : 500K , sha256 : f0478e77fa66007932d698f91ef009a4604d995edddf2e1e5a866fa59ea2e8d7 , build time : Tue, 25 Nov 2025 06:58:21 UTC
  
linux-rt-drivers-intel-ice-1.9.11-8.0601158005.ph5.x86_64.rpm | size : 420K , sha256 : 6b4b3ed9348086d48ce7fc7803bb671d6f2c0fa97b5685dea37e5c4ac8d58d5d , build time : Tue, 25 Nov 2025 06:58:35 UTC
  
linux-rt-drivers-intel-ice-docs-1.11.14-8.0601158005.ph5.x86_64.rpm | size : 12K , sha256 : b00341557a888a200dc60c52370c3100bb1a0227382c193b9f37aa1b4b7563d7 , build time : Tue, 25 Nov 2025 06:57:03 UTC
  
linux-rt-drivers-intel-ice-docs-1.12.7-8.0601158005.ph5.x86_64.rpm | size : 12K , sha256 : 91ece87a6a735b0c837f3a57b30e0780b4ddfb1390c10b1450842792dcff9978 , build time : Tue, 25 Nov 2025 06:57:04 UTC
  
linux-rt-drivers-intel-ice-docs-1.13.7-8.0601158005.ph5.x86_64.rpm | size : 12K , sha256 : 879dbe622b096e5546ddbc6045d4af765ac9d54ba963fa412f1fc4e5dda5fcc7 , build time : Tue, 25 Nov 2025 06:57:46 UTC
  
linux-rt-drivers-intel-ice-docs-1.14.9-6.0601158005.ph5.x86_64.rpm | size : 52K , sha256 : b92e80540a2a7d78d299cb19c6cf272b52db049920aa9dc68468b311cae47326 , build time : Tue, 25 Nov 2025 06:58:21 UTC
  
linux-rt-drivers-intel-ice-docs-1.9.11-8.0601158005.ph5.x86_64.rpm | size : 12K , sha256 : 2b7d95e276886900671caa1b0a6490f0191c734b28c7fbdec23e9f7370f13030 , build time : Tue, 25 Nov 2025 06:58:35 UTC
  
linux-rt-stalld-ebpf-plugin-6.1.158-5.ph5.x86_64.rpm | size : 80K , sha256 : dec08525c3281f49c7c9f862505938e4ccfca4d4e3e32c9ecca2ca5608f6b436 , build time : Tue, 25 Nov 2025 06:09:17 UTC
  
linux-tools-6.1.158-5.ph5.x86_64.rpm | size : 2.1M , sha256 : 0508b56be232c3ffa5fdd7fdf556a113e16328ac065bcb25ff3436ef47d1342b , build time : Tue, 25 Nov 2025 06:09:16 UTC
  
linux-esx-6.1.158-5.ph5.x86_64.rpm | size : 17M , sha256 : 79853e9b54b63ed64e0d1bdad5c459c9aab1701144846c2fbe4bd7c4d4b4d76d , build time : Tue, 25 Nov 2025 06:09:15 UTC
  
linux-esx-devel-6.1.158-5.ph5.x86_64.rpm | size : 12M , sha256 : eb09f2a7dd4742af06c0cb5ddfce4c7cf24d68007da1f749225ac811fc49feba , build time : Tue, 25 Nov 2025 06:09:15 UTC
  
linux-esx-docs-6.1.158-5.ph5.x86_64.rpm | size : 9.3M , sha256 : 0c07cdea1c3b43676e32c503cd13a078be298f86d02e2a77b3f19366f7422636 , build time : Tue, 25 Nov 2025 06:09:15 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-9.0601158005.ph5.x86_64.rpm | size : 232K , sha256 : c004c632aa286c6bd62f50f9d409d904012692e9b82cae2544273c4da98610ed , build time : Tue, 25 Nov 2025 06:41:29 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-9.0601158005.ph5.x86_64.rpm | size : 12K , sha256 : fee0753429609a4ae5f0f0cb203b0e5aa7f740b46b27aef20fbda551be193605 , build time : Tue, 25 Nov 2025 06:41:29 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-8.0601158005.ph5.x86_64.rpm | size : 96K , sha256 : 366a0177e05c270a98dd7579cfa3661242ca78348a1a04c352a243d74d4a7a43 , build time : Tue, 25 Nov 2025 06:41:29 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-8.0601158005.ph5.x86_64.rpm | size : 12K , sha256 : 45b33f2af9474e3191c9db1052d308f54a701f9f9a9144151f803aeb0179eee8 , build time : Tue, 25 Nov 2025 06:41:29 UTC
  
linux-esx-drivers-intel-ice-1.13.7-8.0601158005.ph5.x86_64.rpm | size : 456K , sha256 : 27e7be2f68366f4ef05e28026133fe4bb984158193eaa323762b59d7d24e8fbf , build time : Tue, 25 Nov 2025 06:42:18 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-8.0601158005.ph5.x86_64.rpm | size : 12K , sha256 : 2243447640448af869ded48c918d6a4e14ac251548d9184a34b69d355019c86a , build time : Tue, 25 Nov 2025 06:42:18 UTC
