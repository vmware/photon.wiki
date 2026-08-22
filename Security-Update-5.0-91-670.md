



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2025-5.0-91-0670
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2025-11-07
  
Affected Release: 5.0-91

## Details
  
Updates of ['binutils', 'linux-esx', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-esx - ['[CVE-2025-38022](https://nvd.nist.gov/vuln/detail/CVE-2025-38022)']
  
linux - ['[CVE-2025-38022](https://nvd.nist.gov/vuln/detail/CVE-2025-38022)']

### Moderate
  
binutils - ['[CVE-2025-11839](https://nvd.nist.gov/vuln/detail/CVE-2025-11839)', '[CVE-2025-11840](https://nvd.nist.gov/vuln/detail/CVE-2025-11840)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-esx', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
binutils-2.39-14.ph5.x86_64.rpm | size : 4.6M , sha256 : 9e8f2ef80b389d671014409b7c0fef4a89a9d0f2c19cbd7b812c07e4c70a39fc , build time : Thu, 06 Nov 2025 21:46:55 UTC
  
binutils-devel-2.39-14.ph5.x86_64.rpm | size : 1.2M , sha256 : 9a5087a2e5447b4e817bdb57fe6415c93bf2e744bd5bbe8f08ad7701c0c00f81 , build time : Thu, 06 Nov 2025 21:46:55 UTC
  
binutils-libs-2.39-14.ph5.x86_64.rpm | size : 956K , sha256 : d9432ccb3521fc46fae0d5e456b742aa7257d9ef5bb7aa4cbd5bb0dc66c50080 , build time : Thu, 06 Nov 2025 21:46:55 UTC
  
linux-esx-6.1.157-4.ph5.x86_64.rpm | size : 17M , sha256 : a42c41ab6115a0a67bbed3b6f720e96d3bc2b0bd589947206d1664ba5c7dfec6 , build time : Thu, 06 Nov 2025 21:51:00 UTC
  
linux-esx-devel-6.1.157-4.ph5.x86_64.rpm | size : 12M , sha256 : ac6f1a83bd1a0766368fe591cfa4d47ba4f3811a852cbaf04e86b83b5c104089 , build time : Thu, 06 Nov 2025 21:51:00 UTC
  
linux-esx-docs-6.1.157-4.ph5.x86_64.rpm | size : 9.3M , sha256 : 32f6bf47e40c6c8dfa35a9055d1384cc3ad940d0b6b825f59ab2fb97fc346ad6 , build time : Thu, 06 Nov 2025 21:51:00 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-8.0601157004.ph5.x86_64.rpm | size : 232K , sha256 : 2abd62a72fbde99aa4feac3851f8930a8f88d32a077bde00fba952d1cc75bad0 , build time : Thu, 06 Nov 2025 22:25:04 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-8.0601157004.ph5.x86_64.rpm | size : 12K , sha256 : 59c17b83eba3f22224b8c038263c46ef1e6e4d574a8127792d1581667a9cc063 , build time : Thu, 06 Nov 2025 22:25:04 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-8.0601157004.ph5.x86_64.rpm | size : 96K , sha256 : 400567523ea8d3020840e21fcf374b604b90ca9b762e1d1960b11ecff2be287e , build time : Thu, 06 Nov 2025 22:25:04 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-8.0601157004.ph5.x86_64.rpm | size : 12K , sha256 : 41dc6d92a9417eb0f32a57cf15bdbb9826dfce588fdd6083d308af238f924dad , build time : Thu, 06 Nov 2025 22:25:04 UTC
  
linux-esx-drivers-intel-ice-1.13.7-8.0601157004.ph5.x86_64.rpm | size : 456K , sha256 : 2fb8b3013ce9dba1fc6af851d0c3a51678fc5566c112b5ca6d8c827d87bf41b3 , build time : Thu, 06 Nov 2025 22:26:02 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-8.0601157004.ph5.x86_64.rpm | size : 12K , sha256 : ad08d18cb611701cc4beca4013d11d9e08c870025df4a9996b9dd58c1e026d9e , build time : Thu, 06 Nov 2025 22:26:02 UTC
  
linux-6.1.157-4.ph5.x86_64.rpm | size : 46M , sha256 : 9d7bae4308a8b1d0597d9febd1724682c2a06f8c537a139690668c8c3cc3f60d , build time : Thu, 06 Nov 2025 21:51:01 UTC
  
linux-devel-6.1.157-4.ph5.x86_64.rpm | size : 13M , sha256 : dbe4756f11ad714f10a67a18ed52f303129484f0d5e93514e57ae861356c914e , build time : Thu, 06 Nov 2025 21:51:01 UTC
  
linux-docs-6.1.157-4.ph5.x86_64.rpm | size : 9.3M , sha256 : b8cd28109627289c5f6d1954d0b967c9e45d46e1e898d6eb68339a5714ddeaee , build time : Thu, 06 Nov 2025 21:51:01 UTC
  
linux-drivers-gpu-6.1.157-4.ph5.x86_64.rpm | size : 5.2M , sha256 : 907b4752002641597696144ee2334ede93138e9a211f8f4a8512f670b4789510 , build time : Thu, 06 Nov 2025 21:51:01 UTC
  
linux-drivers-intel-i40e-2.22.18-8.0601157004.ph5.x86_64.rpm | size : 268K , sha256 : 1e4e8bb9426753c6e6b299adeb44aabd38607f8bb19fcc9c2ec1013ba9a1c0a6 , build time : Thu, 06 Nov 2025 22:50:30 UTC
  
linux-drivers-intel-i40e-docs-2.22.18-8.0601157004.ph5.x86_64.rpm | size : 12K , sha256 : 9d98e99b02ef79222db285ed62dcb362385205a06fc3fd8b3f462d705c561b7c , build time : Thu, 06 Nov 2025 22:50:30 UTC
  
linux-drivers-intel-iavf-4.9.5-8.0601157004.ph5.x86_64.rpm | size : 108K , sha256 : d9a9bcf1280bac1400af9247e4a1a36f5e6da0d86669135a0b0f03b7b79f6ee6 , build time : Thu, 06 Nov 2025 22:50:30 UTC
  
linux-drivers-intel-iavf-docs-4.9.5-8.0601157004.ph5.x86_64.rpm | size : 12K , sha256 : 9e6654bcc728700f7ba6a39ff9af12b9dedbcd92354be64ba9160c95198ee3c8 , build time : Thu, 06 Nov 2025 22:50:30 UTC
  
linux-drivers-intel-ice-1.13.7-8.0601157004.ph5.x86_64.rpm | size : 528K , sha256 : 0a2f5b04b4d2418e0c4a78356b32e35eaf1fa4c877a6c8d0908588207a51e7a8 , build time : Thu, 06 Nov 2025 22:50:30 UTC
  
linux-drivers-intel-ice-docs-1.13.7-8.0601157004.ph5.x86_64.rpm | size : 12K , sha256 : 9a2514a2fd82c7a75095c13aaa9f6548f6c16bef56bdaebcea2d74b223576312 , build time : Thu, 06 Nov 2025 22:50:30 UTC
  
linux-drivers-sound-6.1.157-4.ph5.x86_64.rpm | size : 1012K , sha256 : ffa70db0234dd9fd6d0ab1267871077f73392df1cc67ef82a598a4c01f5267cb , build time : Thu, 06 Nov 2025 21:51:01 UTC
  
linux-esx-6.1.157-4.ph5.x86_64.rpm | size : 17M , sha256 : a42c41ab6115a0a67bbed3b6f720e96d3bc2b0bd589947206d1664ba5c7dfec6 , build time : Thu, 06 Nov 2025 21:51:00 UTC
  
linux-esx-devel-6.1.157-4.ph5.x86_64.rpm | size : 12M , sha256 : ac6f1a83bd1a0766368fe591cfa4d47ba4f3811a852cbaf04e86b83b5c104089 , build time : Thu, 06 Nov 2025 21:51:00 UTC
  
linux-esx-docs-6.1.157-4.ph5.x86_64.rpm | size : 9.3M , sha256 : 32f6bf47e40c6c8dfa35a9055d1384cc3ad940d0b6b825f59ab2fb97fc346ad6 , build time : Thu, 06 Nov 2025 21:51:00 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-8.0601157004.ph5.x86_64.rpm | size : 232K , sha256 : 2abd62a72fbde99aa4feac3851f8930a8f88d32a077bde00fba952d1cc75bad0 , build time : Thu, 06 Nov 2025 22:25:04 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-8.0601157004.ph5.x86_64.rpm | size : 12K , sha256 : 59c17b83eba3f22224b8c038263c46ef1e6e4d574a8127792d1581667a9cc063 , build time : Thu, 06 Nov 2025 22:25:04 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-8.0601157004.ph5.x86_64.rpm | size : 96K , sha256 : 400567523ea8d3020840e21fcf374b604b90ca9b762e1d1960b11ecff2be287e , build time : Thu, 06 Nov 2025 22:25:04 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-8.0601157004.ph5.x86_64.rpm | size : 12K , sha256 : 41dc6d92a9417eb0f32a57cf15bdbb9826dfce588fdd6083d308af238f924dad , build time : Thu, 06 Nov 2025 22:25:04 UTC
  
linux-esx-drivers-intel-ice-1.13.7-8.0601157004.ph5.x86_64.rpm | size : 456K , sha256 : 2fb8b3013ce9dba1fc6af851d0c3a51678fc5566c112b5ca6d8c827d87bf41b3 , build time : Thu, 06 Nov 2025 22:26:02 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-8.0601157004.ph5.x86_64.rpm | size : 12K , sha256 : ad08d18cb611701cc4beca4013d11d9e08c870025df4a9996b9dd58c1e026d9e , build time : Thu, 06 Nov 2025 22:26:02 UTC
  
linux-python3-perf-6.1.157-4.ph5.x86_64.rpm | size : 216K , sha256 : 9c118d5270014cee18bd5bddd5ee70450d5a84dfb85a2321a9c4f551a27c187d , build time : Thu, 06 Nov 2025 21:51:01 UTC
  
linux-rt-6.1.157-4.ph5.x86_64.rpm | size : 33M , sha256 : 928a3da2d7a0ce8c88b38ee37a8353333e3c99f77152f9ae3381789db8335372 , build time : Thu, 06 Nov 2025 21:51:02 UTC
  
linux-rt-devel-6.1.157-4.ph5.x86_64.rpm | size : 12M , sha256 : 88456e576a8d9790fe8c3531b3f15fa74303874b5bcea92f3425ef8aa2c44c16 , build time : Thu, 06 Nov 2025 21:51:02 UTC
  
linux-rt-docs-6.1.157-4.ph5.x86_64.rpm | size : 9.3M , sha256 : ceb7b7e67bcef1c40b97f8fe46802d305f4d33c4f2b673763f970b1949865310 , build time : Thu, 06 Nov 2025 21:51:02 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-8.0601157004.ph5.x86_64.rpm | size : 252K , sha256 : 476fcfc2b0a42a104ed02439cf648ef928d2c8de4d20fd74ff5c38c6552e148d , build time : Thu, 06 Nov 2025 22:40:54 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-8.0601157004.ph5.x86_64.rpm | size : 256K , sha256 : fa674792fcb5dcce0c7e413a2882eaf2dfdcca8452fd1c117a0b724465b03087 , build time : Thu, 06 Nov 2025 22:40:55 UTC
  
linux-rt-drivers-intel-i40e-2.25.7-6.0601157004.ph5.x86_64.rpm | size : 264K , sha256 : bb9f9f2868b3ed14c551d8870d20c96b56582e009e7b7e20aef13d32626c714c , build time : Thu, 06 Nov 2025 22:40:55 UTC
  
linux-rt-drivers-intel-i40e-docs-2.22.18-8.0601157004.ph5.x86_64.rpm | size : 12K , sha256 : f5d157bd6c9a18f9fe300c646fcc0ccbd5dce13ef9f8fff73d177ae573ed9caf , build time : Thu, 06 Nov 2025 22:40:54 UTC
  
linux-rt-drivers-intel-i40e-docs-2.23.17-8.0601157004.ph5.x86_64.rpm | size : 12K , sha256 : 287d5f2ae76b9fbcd7bf8da6b7ee4244e25796d7c3dca4538e338dbf96af2eaf , build time : Thu, 06 Nov 2025 22:40:55 UTC
  
linux-rt-drivers-intel-i40e-docs-2.25.7-6.0601157004.ph5.x86_64.rpm | size : 12K , sha256 : 9b1761e665276519a57d909236ea76f416a7430969287d1970964a74537af2b6 , build time : Thu, 06 Nov 2025 22:40:55 UTC
  
linux-rt-drivers-intel-iavf-4.11.1-6.0601157004.ph5.x86_64.rpm | size : 108K , sha256 : 4ca37119fced2e0476e043fb63320abeec3387a5cee52445c8b5bbb39765dac7 , build time : Thu, 06 Nov 2025 22:42:01 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-8.0601157004.ph5.x86_64.rpm | size : 88K , sha256 : beaf318ddfc6aad8a0fcafef14456784e4e89507c6d1897f34b7c7dea562c4b8 , build time : Thu, 06 Nov 2025 22:42:04 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-8.0601157004.ph5.x86_64.rpm | size : 100K , sha256 : 2cc9cd8fe270518e6af01d0a6b85a00fff2799a9d64c7f6f281422e380983529 , build time : Thu, 06 Nov 2025 22:42:04 UTC
  
linux-rt-drivers-intel-iavf-4.9.5-8.0601157004.ph5.x86_64.rpm | size : 104K , sha256 : 9da2d1960052258bba34596a1769564c7c0cdc0d19042dc6d9a01fb1762796ee , build time : Thu, 06 Nov 2025 22:42:57 UTC
  
linux-rt-drivers-intel-iavf-docs-4.11.1-6.0601157004.ph5.x86_64.rpm | size : 12K , sha256 : 21ac90c951948ba9bc7143337619769c20601a57412302164e8f5482c834f0bd , build time : Thu, 06 Nov 2025 22:42:01 UTC
  
linux-rt-drivers-intel-iavf-docs-4.5.3-8.0601157004.ph5.x86_64.rpm | size : 12K , sha256 : b0ac44295ade1d7895f9cee67c3356d729a7a892decbbc22fb11f9687d30e684 , build time : Thu, 06 Nov 2025 22:42:04 UTC
  
linux-rt-drivers-intel-iavf-docs-4.8.2-8.0601157004.ph5.x86_64.rpm | size : 12K , sha256 : 700176d076b2099df3f90050c5b424a621460dde8d667fe17485b138d6dbb448 , build time : Thu, 06 Nov 2025 22:42:04 UTC
  
linux-rt-drivers-intel-iavf-docs-4.9.5-8.0601157004.ph5.x86_64.rpm | size : 12K , sha256 : 05e639559d2ade977bca1dcc3ee17abbb155583ca7d3b988f110ef9949886400 , build time : Thu, 06 Nov 2025 22:42:57 UTC
  
linux-rt-drivers-intel-ice-1.11.14-8.0601157004.ph5.x86_64.rpm | size : 464K , sha256 : f48e19cf510ed6fab2d4f18215fd1fb1ce620fb43fe08fbea04e03178d973235 , build time : Thu, 06 Nov 2025 22:42:59 UTC
  
linux-rt-drivers-intel-ice-1.12.7-8.0601157004.ph5.x86_64.rpm | size : 480K , sha256 : 463052edd8030f5cd36cb0e49f15b59852cad223a2af6a6068631e9918d75309 , build time : Thu, 06 Nov 2025 22:42:59 UTC
  
linux-rt-drivers-intel-ice-1.13.7-8.0601157004.ph5.x86_64.rpm | size : 492K , sha256 : 7a95ad4048483eb14e4287a89ead0bd486e1e5d336029fd8720d9186a6d473df , build time : Thu, 06 Nov 2025 22:43:57 UTC
  
linux-rt-drivers-intel-ice-1.14.9-6.0601157004.ph5.x86_64.rpm | size : 500K , sha256 : 4f3d83e2edf7965cec066b2432b8e044bfbcc6ecb4634b75e9cfa63d539dde93 , build time : Thu, 06 Nov 2025 22:44:27 UTC
  
linux-rt-drivers-intel-ice-1.9.11-8.0601157004.ph5.x86_64.rpm | size : 420K , sha256 : d7f256554735344da669564df300fdf000adc5cc9445ba76de999309c009c8be , build time : Thu, 06 Nov 2025 22:44:35 UTC
  
linux-rt-drivers-intel-ice-docs-1.11.14-8.0601157004.ph5.x86_64.rpm | size : 12K , sha256 : 017ff3a0372ffc9dffcb93302e2cbc7c48093f9ca084ff45e30de23fffd29ca7 , build time : Thu, 06 Nov 2025 22:42:59 UTC
  
linux-rt-drivers-intel-ice-docs-1.12.7-8.0601157004.ph5.x86_64.rpm | size : 12K , sha256 : 7b7b5e366e888fd6b6c5fba16b546ae4a62e1972b558de184a47c609c73c7c70 , build time : Thu, 06 Nov 2025 22:42:59 UTC
  
linux-rt-drivers-intel-ice-docs-1.13.7-8.0601157004.ph5.x86_64.rpm | size : 12K , sha256 : 51cc3240673e108ddd0f07bc5c01ddef150ef0ba2d9148eb6baff9756372f933 , build time : Thu, 06 Nov 2025 22:43:57 UTC
  
linux-rt-drivers-intel-ice-docs-1.14.9-6.0601157004.ph5.x86_64.rpm | size : 52K , sha256 : e02fc713ccf9175127ee128d9cfb80ff8b6beff8e8ba587e579c37045a6d2aca , build time : Thu, 06 Nov 2025 22:44:27 UTC
  
linux-rt-drivers-intel-ice-docs-1.9.11-8.0601157004.ph5.x86_64.rpm | size : 12K , sha256 : 8cec391dc9c6a749cc5f384d97fd57617bfa2ed4b76dd0ecb280a9333ad16351 , build time : Thu, 06 Nov 2025 22:44:35 UTC
  
linux-rt-stalld-ebpf-plugin-6.1.157-4.ph5.x86_64.rpm | size : 80K , sha256 : 3bfb43dd86696ddc96fd621c102d681994fabda607c695c2ae19a546e47d23d2 , build time : Thu, 06 Nov 2025 21:51:02 UTC
  
linux-tools-6.1.157-4.ph5.x86_64.rpm | size : 2.1M , sha256 : 76b2a5d4dd225625367a9ba32d67ba6ee34cbd64b42a96b58bbcbbeb4808134e , build time : Thu, 06 Nov 2025 21:51:01 UTC
