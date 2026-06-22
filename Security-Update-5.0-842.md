



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2026-5.0-0842
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate', 'Low']
  
Issue date      : 2026-05-07
  
Affected Release: 5.0

## Details
  
Updates of ['dotnet-runtime', 'linux-esx', 'mysql', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
linux-esx - ['[CVE-2026-43067](https://nvd.nist.gov/vuln/detail/CVE-2026-43067)']
  
linux - ['[CVE-2026-43067](https://nvd.nist.gov/vuln/detail/CVE-2026-43067)']

### Important
  
dotnet-runtime - ['[CVE-2026-32203](https://nvd.nist.gov/vuln/detail/CVE-2026-32203)', '[CVE-2026-26171](https://nvd.nist.gov/vuln/detail/CVE-2026-26171)', '[CVE-2026-32178](https://nvd.nist.gov/vuln/detail/CVE-2026-32178)', '[CVE-2026-33116](https://nvd.nist.gov/vuln/detail/CVE-2026-33116)']
  
linux-esx - ['[CVE-2026-45956](https://nvd.nist.gov/vuln/detail/CVE-2026-45956)']
  
linux - ['[CVE-2026-45956](https://nvd.nist.gov/vuln/detail/CVE-2026-45956)']

### Moderate
  
dotnet-runtime - ['[CVE-2025-55248](https://nvd.nist.gov/vuln/detail/CVE-2025-55248)']
  
linux-esx - ['[CVE-2025-71232](https://nvd.nist.gov/vuln/detail/CVE-2025-71232)', '[CVE-2025-68291](https://nvd.nist.gov/vuln/detail/CVE-2025-68291)', '[CVE-2025-71235](https://nvd.nist.gov/vuln/detail/CVE-2025-71235)', '[CVE-2025-71237](https://nvd.nist.gov/vuln/detail/CVE-2025-71237)', '[CVE-2026-23229](https://nvd.nist.gov/vuln/detail/CVE-2026-23229)', '[CVE-2026-31628](https://nvd.nist.gov/vuln/detail/CVE-2026-31628)', '[CVE-2026-23230](https://nvd.nist.gov/vuln/detail/CVE-2026-23230)']
  
mysql - ['[CVE-2026-34270](https://nvd.nist.gov/vuln/detail/CVE-2026-34270)', '[CVE-2026-34308](https://nvd.nist.gov/vuln/detail/CVE-2026-34308)', '[CVE-2026-34303](https://nvd.nist.gov/vuln/detail/CVE-2026-34303)', '[CVE-2026-21998](https://nvd.nist.gov/vuln/detail/CVE-2026-21998)', '[CVE-2026-22015](https://nvd.nist.gov/vuln/detail/CVE-2026-22015)', '[CVE-2026-35238](https://nvd.nist.gov/vuln/detail/CVE-2026-35238)', '[CVE-2026-22017](https://nvd.nist.gov/vuln/detail/CVE-2026-22017)', '[CVE-2026-35236](https://nvd.nist.gov/vuln/detail/CVE-2026-35236)', '[CVE-2026-22002](https://nvd.nist.gov/vuln/detail/CVE-2026-22002)', '[CVE-2026-35240](https://nvd.nist.gov/vuln/detail/CVE-2026-35240)', '[CVE-2026-34271](https://nvd.nist.gov/vuln/detail/CVE-2026-34271)', '[CVE-2026-22005](https://nvd.nist.gov/vuln/detail/CVE-2026-22005)', '[CVE-2026-22004](https://nvd.nist.gov/vuln/detail/CVE-2026-22004)', '[CVE-2026-34276](https://nvd.nist.gov/vuln/detail/CVE-2026-34276)', '[CVE-2026-34304](https://nvd.nist.gov/vuln/detail/CVE-2026-34304)', '[CVE-2026-22009](https://nvd.nist.gov/vuln/detail/CVE-2026-22009)', '[CVE-2026-35239](https://nvd.nist.gov/vuln/detail/CVE-2026-35239)', '[CVE-2026-35237](https://nvd.nist.gov/vuln/detail/CVE-2026-35237)']
  
linux - ['[CVE-2025-71232](https://nvd.nist.gov/vuln/detail/CVE-2025-71232)', '[CVE-2025-68291](https://nvd.nist.gov/vuln/detail/CVE-2025-68291)', '[CVE-2025-71235](https://nvd.nist.gov/vuln/detail/CVE-2025-71235)', '[CVE-2025-71237](https://nvd.nist.gov/vuln/detail/CVE-2025-71237)', '[CVE-2026-23229](https://nvd.nist.gov/vuln/detail/CVE-2026-23229)', '[CVE-2026-31628](https://nvd.nist.gov/vuln/detail/CVE-2026-31628)', '[CVE-2026-23230](https://nvd.nist.gov/vuln/detail/CVE-2026-23230)']

### Low
  
mysql - ['[CVE-2026-22001](https://nvd.nist.gov/vuln/detail/CVE-2026-22001)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-esx', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
dotnet-runtime-8.0.26-1.ph5.x86_64.rpm | size : 25M , sha256 : ce5d57b089e829f5099d516fd26b1d90db8e144815c39384528ffa2756035f4f , build time : Wed, 06 May 2026 21:28:03 UTC
  
linux-esx-6.12.78-4.ph5.x86_64.rpm | size : 19M , sha256 : 2d2cd8455ae4146d49c5f686d985de17b18f17b5337000d2b250377a55612a20 , build time : Wed, 06 May 2026 22:29:31 UTC
  
linux-esx-devel-6.12.78-4.ph5.x86_64.rpm | size : 13M , sha256 : 9c6aa2d94ad410fb4e3b6372a21f42a1b1d58117a4e4f94275b7fcdeeee1db10 , build time : Wed, 06 May 2026 22:29:31 UTC
  
linux-esx-docs-6.12.78-4.ph5.x86_64.rpm | size : 11M , sha256 : 893f6729183197659ca77eab8305efe670e3762b4103271c43b2617aee9d73da , build time : Wed, 06 May 2026 22:29:31 UTC
  
linux-esx-drivers-intel-i40e-2.28.10-1.0612078004.ph5.x86_64.rpm | size : 228K , sha256 : ad27228c3e676f37ab5385ea1971897ef6b68c978f1c41d5e1cb35475114d8b4 , build time : Wed, 06 May 2026 23:05:51 UTC
  
linux-esx-drivers-intel-i40e-docs-2.28.10-1.0612078004.ph5.x86_64.rpm | size : 40K , sha256 : d848619f687ac6075e699972e791385a413fb879a496c81324f732de699220d3 , build time : Wed, 06 May 2026 23:05:51 UTC
  
linux-esx-drivers-intel-iavf-4.13.16-1.0612078004.ph5.x86_64.rpm | size : 104K , sha256 : 29d1e7dad3e6f62dcf4b9b93d2e3197899f15497c1780bbe218d7c7c28ed72a6 , build time : Wed, 06 May 2026 23:05:57 UTC
  
linux-esx-drivers-intel-iavf-docs-4.13.16-1.0612078004.ph5.x86_64.rpm | size : 20K , sha256 : 52ba6ed5b765892b8dce0d85ce4f2a4aee22849ea7665d7f1b3c4968016a606a , build time : Wed, 06 May 2026 23:05:57 UTC
  
linux-esx-drivers-intel-ice-2.3.10-1.0612078004.ph5.x86_64.rpm | size : 476K , sha256 : 6a84c6bc854c09186388030d524ee00433c58375685cc451be2cb5fa650eb851 , build time : Wed, 06 May 2026 23:05:45 UTC
  
linux-esx-drivers-intel-ice-docs-2.3.10-1.0612078004.ph5.x86_64.rpm | size : 52K , sha256 : a70c2f3d0f89f22754438d7095362209a6115998759b2bae6ba91cba32b1a242 , build time : Wed, 06 May 2026 23:05:45 UTC
  
mysql-8.4.9-1.ph5.x86_64.rpm | size : 30M , sha256 : c66bc08640d923b45ce2c8ec62abbee034e19a678dc063a51184458971df3194 , build time : Wed, 06 May 2026 21:28:06 UTC
  
mysql-devel-8.4.9-1.ph5.x86_64.rpm | size : 96K , sha256 : acee398b330e228f8c8afff161e4b44a1aa0d08727e63c9dc28d7740180c4ca6 , build time : Wed, 06 May 2026 21:28:06 UTC
  
mysql-icu-data-files-8.4.9-1.ph5.x86_64.rpm | size : 12K , sha256 : d6bc6360f88459bc5643e0f7e4141723ac1bcdd59fe1adcd5a7a79dc8792f7a3 , build time : Wed, 06 May 2026 21:28:06 UTC
  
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
