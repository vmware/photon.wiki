



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2026-5.0-90-0842
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2026-05-07
  
Affected Release: 5.0-90

## Details
  
Updates of ['linux-esx', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
linux-esx - ['[CVE-2025-68263](https://nvd.nist.gov/vuln/detail/CVE-2025-68263)', '[CVE-2025-40257](https://nvd.nist.gov/vuln/detail/CVE-2025-40257)']

### Important
  
linux-esx - ['[CVE-2025-68349](https://nvd.nist.gov/vuln/detail/CVE-2025-68349)', '[CVE-2026-23001](https://nvd.nist.gov/vuln/detail/CVE-2026-23001)', '[CVE-2025-68255](https://nvd.nist.gov/vuln/detail/CVE-2025-68255)', '[CVE-2025-40248](https://nvd.nist.gov/vuln/detail/CVE-2025-40248)', '[CVE-2026-23268](https://nvd.nist.gov/vuln/detail/CVE-2026-23268)', '[CVE-2025-39871](https://nvd.nist.gov/vuln/detail/CVE-2025-39871)', '[CVE-2025-68362](https://nvd.nist.gov/vuln/detail/CVE-2025-68362)', '[CVE-2026-23204](https://nvd.nist.gov/vuln/detail/CVE-2026-23204)', '[CVE-2025-39863](https://nvd.nist.gov/vuln/detail/CVE-2025-39863)', '[CVE-2026-23227](https://nvd.nist.gov/vuln/detail/CVE-2026-23227)', '[CVE-2025-68254](https://nvd.nist.gov/vuln/detail/CVE-2025-68254)', '[CVE-2026-23073](https://nvd.nist.gov/vuln/detail/CVE-2026-23073)', '[CVE-2025-40254](https://nvd.nist.gov/vuln/detail/CVE-2025-40254)', '[CVE-2025-71089](https://nvd.nist.gov/vuln/detail/CVE-2025-71089)', '[CVE-2025-68724](https://nvd.nist.gov/vuln/detail/CVE-2025-68724)', '[CVE-2025-38718](https://nvd.nist.gov/vuln/detail/CVE-2025-38718)', '[CVE-2025-38704](https://nvd.nist.gov/vuln/detail/CVE-2025-38704)', '[CVE-2025-40276](https://nvd.nist.gov/vuln/detail/CVE-2025-40276)']
  
linux - ['[CVE-2025-40276](https://nvd.nist.gov/vuln/detail/CVE-2025-40276)']

### Moderate
  
linux-esx - ['[CVE-2026-23093](https://nvd.nist.gov/vuln/detail/CVE-2026-23093)', '[CVE-2025-68351](https://nvd.nist.gov/vuln/detail/CVE-2025-68351)', '[CVE-2026-23066](https://nvd.nist.gov/vuln/detail/CVE-2026-23066)', '[CVE-2025-68749](https://nvd.nist.gov/vuln/detail/CVE-2025-68749)', '[CVE-2026-23004](https://nvd.nist.gov/vuln/detail/CVE-2026-23004)', '[CVE-2026-23011](https://nvd.nist.gov/vuln/detail/CVE-2026-23011)']
  
linux - ['[CVE-2026-23093](https://nvd.nist.gov/vuln/detail/CVE-2026-23093)', '[CVE-2026-23066](https://nvd.nist.gov/vuln/detail/CVE-2026-23066)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-esx', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-esx-6.12.78-4.ph5.x86_64.rpm | size : 19M , sha256 : 2d2cd8455ae4146d49c5f686d985de17b18f17b5337000d2b250377a55612a20 , build time : Wed, 06 May 2026 22:29:31 UTC
  
linux-esx-devel-6.12.78-4.ph5.x86_64.rpm | size : 13M , sha256 : 9c6aa2d94ad410fb4e3b6372a21f42a1b1d58117a4e4f94275b7fcdeeee1db10 , build time : Wed, 06 May 2026 22:29:31 UTC
  
linux-esx-docs-6.12.78-4.ph5.x86_64.rpm | size : 11M , sha256 : 893f6729183197659ca77eab8305efe670e3762b4103271c43b2617aee9d73da , build time : Wed, 06 May 2026 22:29:31 UTC
  
linux-esx-drivers-intel-i40e-2.28.10-1.0612078004.ph5.x86_64.rpm | size : 228K , sha256 : ad27228c3e676f37ab5385ea1971897ef6b68c978f1c41d5e1cb35475114d8b4 , build time : Wed, 06 May 2026 23:05:51 UTC
  
linux-esx-drivers-intel-i40e-docs-2.28.10-1.0612078004.ph5.x86_64.rpm | size : 40K , sha256 : d848619f687ac6075e699972e791385a413fb879a496c81324f732de699220d3 , build time : Wed, 06 May 2026 23:05:51 UTC
  
linux-esx-drivers-intel-iavf-4.13.16-1.0612078004.ph5.x86_64.rpm | size : 104K , sha256 : 29d1e7dad3e6f62dcf4b9b93d2e3197899f15497c1780bbe218d7c7c28ed72a6 , build time : Wed, 06 May 2026 23:05:57 UTC
  
linux-esx-drivers-intel-iavf-docs-4.13.16-1.0612078004.ph5.x86_64.rpm | size : 20K , sha256 : 52ba6ed5b765892b8dce0d85ce4f2a4aee22849ea7665d7f1b3c4968016a606a , build time : Wed, 06 May 2026 23:05:57 UTC
  
linux-esx-drivers-intel-ice-2.3.10-1.0612078004.ph5.x86_64.rpm | size : 476K , sha256 : 6a84c6bc854c09186388030d524ee00433c58375685cc451be2cb5fa650eb851 , build time : Wed, 06 May 2026 23:05:45 UTC
  
linux-esx-drivers-intel-ice-docs-2.3.10-1.0612078004.ph5.x86_64.rpm | size : 52K , sha256 : a70c2f3d0f89f22754438d7095362209a6115998759b2bae6ba91cba32b1a242 , build time : Wed, 06 May 2026 23:05:45 UTC
  
linux-6.12.78-5.ph5.x86_64.rpm | size : 52M , sha256 : 94b6ee2b86dcb05758415d1b34949c3902ebaa9fd3063b28a92a241fc69263c0 , build time : Wed, 06 May 2026 22:29:39 UTC
  
linux-devel-6.12.78-5.ph5.x86_64.rpm | size : 14M , sha256 : 89dfc0925f92dab9ca9fc27331255bf394439cc5dccaff1cc1af56ad6c24c061 , build time : Wed, 06 May 2026 22:29:39 UTC
  
linux-docs-6.12.78-5.ph5.x86_64.rpm | size : 11M , sha256 : ffca4f6a7820764f29104b69781bedd237fbf3e1ffc97e59bb238115ffec8280 , build time : Wed, 06 May 2026 22:29:39 UTC
  
linux-drivers-gpu-6.12.78-5.ph5.x86_64.rpm | size : 7.9M , sha256 : e3c2a97f3457de49057d6134d405e9ac09b94702967b8612196d101d5477c04e , build time : Wed, 06 May 2026 22:29:39 UTC
  
linux-drivers-intel-i40e-2.28.10-1.0612078005.ph5.x86_64.rpm | size : 288K , sha256 : f385bbf2163fe9cb46071b5862f7e8a6ca2db6afbc36b7be758e5b0e58874340 , build time : Wed, 06 May 2026 23:19:53 UTC
  
linux-drivers-intel-i40e-docs-2.28.10-1.0612078005.ph5.x86_64.rpm | size : 40K , sha256 : a9b157a358dbc8076a49820958e1d42fd3a450f74884c7c4b2611088ccf6a20c , build time : Wed, 06 May 2026 23:19:53 UTC
  
linux-drivers-intel-iavf-4.13.16-1.0612078005.ph5.x86_64.rpm | size : 120K , sha256 : 0817a3eab27c21103a9ea61c62a4d5773f91b31c71be0e27639ca1626a195ee1 , build time : Wed, 06 May 2026 23:19:35 UTC
  
linux-drivers-intel-iavf-docs-4.13.16-1.0612078005.ph5.x86_64.rpm | size : 20K , sha256 : f41b81046f679d1709356a712c7fbf5776aabdc75a320468f6a31c49c566715c , build time : Wed, 06 May 2026 23:19:35 UTC
  
linux-drivers-intel-ice-2.3.10-1.0612078005.ph5.x86_64.rpm | size : 592K , sha256 : 99e85dc4d992a84c468852729899d5dc84524c4927b2e7a98edda03f50510731 , build time : Wed, 06 May 2026 23:19:43 UTC
  
linux-drivers-intel-ice-docs-2.3.10-1.0612078005.ph5.x86_64.rpm | size : 52K , sha256 : 41697985ae740a9d03c7e23eb5ccc65129795b43cd7f1fd76374d23bf726b054 , build time : Wed, 06 May 2026 23:19:43 UTC
  
linux-drivers-sound-6.12.78-5.ph5.x86_64.rpm | size : 972K , sha256 : b9ae0137a203616554ff18accd2cea46cfec627ac7e2279d224ff3334f22531a , build time : Wed, 06 May 2026 22:29:39 UTC
  
linux-esx-6.12.78-4.ph5.x86_64.rpm | size : 19M , sha256 : 2d2cd8455ae4146d49c5f686d985de17b18f17b5337000d2b250377a55612a20 , build time : Wed, 06 May 2026 22:29:31 UTC
  
linux-esx-devel-6.12.78-4.ph5.x86_64.rpm | size : 13M , sha256 : 9c6aa2d94ad410fb4e3b6372a21f42a1b1d58117a4e4f94275b7fcdeeee1db10 , build time : Wed, 06 May 2026 22:29:31 UTC
  
linux-esx-docs-6.12.78-4.ph5.x86_64.rpm | size : 11M , sha256 : 893f6729183197659ca77eab8305efe670e3762b4103271c43b2617aee9d73da , build time : Wed, 06 May 2026 22:29:31 UTC
  
linux-esx-drivers-intel-i40e-2.28.10-1.0612078004.ph5.x86_64.rpm | size : 228K , sha256 : ad27228c3e676f37ab5385ea1971897ef6b68c978f1c41d5e1cb35475114d8b4 , build time : Wed, 06 May 2026 23:05:51 UTC
  
linux-esx-drivers-intel-i40e-docs-2.28.10-1.0612078004.ph5.x86_64.rpm | size : 40K , sha256 : d848619f687ac6075e699972e791385a413fb879a496c81324f732de699220d3 , build time : Wed, 06 May 2026 23:05:51 UTC
  
linux-esx-drivers-intel-iavf-4.13.16-1.0612078004.ph5.x86_64.rpm | size : 104K , sha256 : 29d1e7dad3e6f62dcf4b9b93d2e3197899f15497c1780bbe218d7c7c28ed72a6 , build time : Wed, 06 May 2026 23:05:57 UTC
  
linux-esx-drivers-intel-iavf-docs-4.13.16-1.0612078004.ph5.x86_64.rpm | size : 20K , sha256 : 52ba6ed5b765892b8dce0d85ce4f2a4aee22849ea7665d7f1b3c4968016a606a , build time : Wed, 06 May 2026 23:05:57 UTC
  
linux-esx-drivers-intel-ice-2.3.10-1.0612078004.ph5.x86_64.rpm | size : 476K , sha256 : 6a84c6bc854c09186388030d524ee00433c58375685cc451be2cb5fa650eb851 , build time : Wed, 06 May 2026 23:05:45 UTC
  
linux-esx-drivers-intel-ice-docs-2.3.10-1.0612078004.ph5.x86_64.rpm | size : 52K , sha256 : a70c2f3d0f89f22754438d7095362209a6115998759b2bae6ba91cba32b1a242 , build time : Wed, 06 May 2026 23:05:45 UTC
  
linux-python3-perf-6.12.78-5.ph5.x86_64.rpm | size : 1.7M , sha256 : c9851595b401a15269b0915d6aba597d72fdd562e6687a50ba62182dc054afaa , build time : Wed, 06 May 2026 22:29:39 UTC
  
linux-tools-6.12.78-5.ph5.x86_64.rpm | size : 2.4M , sha256 : 813dcb2185bebdd5a3aed9f8347b323f44b1b9abf32c7d1f7e0269c8ea90ae01 , build time : Wed, 06 May 2026 22:29:39 UTC
