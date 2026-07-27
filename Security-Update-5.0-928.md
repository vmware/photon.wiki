



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2026-5.0-0928
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2026-07-23
  
Affected Release: 5.0

## Details
  
Updates of ['linux', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2026-46093](https://nvd.nist.gov/vuln/detail/CVE-2026-46093)']
  
linux-esx - ['[CVE-2026-46093](https://nvd.nist.gov/vuln/detail/CVE-2026-46093)']

### Moderate
  
linux - ['[CVE-2025-21807](https://nvd.nist.gov/vuln/detail/CVE-2025-21807)', '[CVE-2026-53226](https://nvd.nist.gov/vuln/detail/CVE-2026-53226)', '[CVE-2026-53027](https://nvd.nist.gov/vuln/detail/CVE-2026-53027)']
  
linux-esx - ['[CVE-2025-21807](https://nvd.nist.gov/vuln/detail/CVE-2025-21807)', '[CVE-2026-53226](https://nvd.nist.gov/vuln/detail/CVE-2026-53226)', '[CVE-2026-53027](https://nvd.nist.gov/vuln/detail/CVE-2026-53027)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-6.12.96-1.ph5.x86_64.rpm | size : 52M , sha256 : 38f36aab87c9a4d433e2fb32f0c45ac48b4676f5c59480c6ed2285241f073eb7 , build time : Wed, 22 Jul 2026 23:04:05 UTC
  
linux-devel-6.12.96-1.ph5.x86_64.rpm | size : 14M , sha256 : aa77d4c4b2ee2f2bc07d0eebd953d81a2e15a64fce700eb9761ffe44996ee3d6 , build time : Wed, 22 Jul 2026 23:04:05 UTC
  
linux-docs-6.12.96-1.ph5.x86_64.rpm | size : 11M , sha256 : a285e6b45466a08eea4294bae2b498b77157cedfa8f4cd078df01070ae774f48 , build time : Wed, 22 Jul 2026 23:04:05 UTC
  
linux-drivers-gpu-6.12.96-1.ph5.x86_64.rpm | size : 7.9M , sha256 : 60381bb411eb7426e35603e01e143e1c1d016f95481d40018f9e0edec7cff85a , build time : Wed, 22 Jul 2026 23:04:05 UTC
  
linux-drivers-intel-i40e-2.28.10-1.0612096001.ph5.x86_64.rpm | size : 288K , sha256 : 1ed8598f6e29e618e889c8afa02675e6a64061890f1f7019800bdec7f4f489a6 , build time : Wed, 22 Jul 2026 23:56:58 UTC
  
linux-drivers-intel-i40e-docs-2.28.10-1.0612096001.ph5.x86_64.rpm | size : 40K , sha256 : 82aef46c80a4d9756731edbddd3b1f38e76e80951a6ef40a2b0b68b1c0f6729e , build time : Wed, 22 Jul 2026 23:56:58 UTC
  
linux-drivers-intel-iavf-4.13.16-1.0612096001.ph5.x86_64.rpm | size : 120K , sha256 : 6afa43445318318e32deb340106d7cb8c46f2bb12b054d452edc8db8351e709c , build time : Wed, 22 Jul 2026 23:56:40 UTC
  
linux-drivers-intel-iavf-docs-4.13.16-1.0612096001.ph5.x86_64.rpm | size : 20K , sha256 : bb5c33d189f8e4f0ae114c526381530c863b963e7f0682307923b534f82f4643 , build time : Wed, 22 Jul 2026 23:56:40 UTC
  
linux-drivers-intel-ice-2.3.10-1.0612096001.ph5.x86_64.rpm | size : 592K , sha256 : 1ef01895b34bbdb235c632b1a504a882d5c10f92dc304d8c41a69a5e7ffbc4ff , build time : Wed, 22 Jul 2026 23:56:49 UTC
  
linux-drivers-intel-ice-docs-2.3.10-1.0612096001.ph5.x86_64.rpm | size : 52K , sha256 : 7786a359fde85d6f13c3469318f72fd88fd379b02d9d9ed2e2db9539e496fefe , build time : Wed, 22 Jul 2026 23:56:49 UTC
  
linux-drivers-sound-6.12.96-1.ph5.x86_64.rpm | size : 972K , sha256 : a43f0fd6a8c5392bdee55f034ec6f36e68793d83995b216752020c9e8e6f5161 , build time : Wed, 22 Jul 2026 23:04:05 UTC
  
linux-esx-6.12.96-1.ph5.x86_64.rpm | size : 19M , sha256 : eaadcdf7b2923187677e0996b710342d619b6f328e21247bbb8e54472ed5b26a , build time : Wed, 22 Jul 2026 23:03:56 UTC
  
linux-esx-devel-6.12.96-1.ph5.x86_64.rpm | size : 13M , sha256 : e2429fc360d1291191f3f728ec868e9c5d8b74b1a8dea3766862da8fded57b18 , build time : Wed, 22 Jul 2026 23:03:56 UTC
  
linux-esx-docs-6.12.96-1.ph5.x86_64.rpm | size : 11M , sha256 : 230742bc62500d35dd6b7d1c35b584d6dbc36b3236259b99c07c19fde889af27 , build time : Wed, 22 Jul 2026 23:03:56 UTC
  
linux-esx-drivers-intel-i40e-2.28.10-1.0612096001.ph5.x86_64.rpm | size : 228K , sha256 : 4d359e2481b9501f75f06d79f1116823bac497ba348943babfa3bd8d6f440be7 , build time : Wed, 22 Jul 2026 23:33:39 UTC
  
linux-esx-drivers-intel-i40e-docs-2.28.10-1.0612096001.ph5.x86_64.rpm | size : 40K , sha256 : d8e60c898c63ec6525f1f724a2086fb2bf9279ebbadad776f7026753f96e123e , build time : Wed, 22 Jul 2026 23:33:39 UTC
  
linux-esx-drivers-intel-iavf-4.13.16-1.0612096001.ph5.x86_64.rpm | size : 100K , sha256 : 4f887214895e06221e96be79f4176821170bba60b60c06b173322337631781a6 , build time : Wed, 22 Jul 2026 23:33:49 UTC
  
linux-esx-drivers-intel-iavf-docs-4.13.16-1.0612096001.ph5.x86_64.rpm | size : 20K , sha256 : 8be492adeafc314245a6f8811573d66052651bc946cde38b4214bc26f3b84fcc , build time : Wed, 22 Jul 2026 23:33:49 UTC
  
linux-esx-drivers-intel-ice-2.3.10-1.0612096001.ph5.x86_64.rpm | size : 476K , sha256 : 86151f0aeae6249f660c55ccc65b20fee6426c452306b8dbdd701f843e4f2f2c , build time : Wed, 22 Jul 2026 23:33:45 UTC
  
linux-esx-drivers-intel-ice-docs-2.3.10-1.0612096001.ph5.x86_64.rpm | size : 52K , sha256 : 93c5a7774dcaadb26bf99bbb9ae26025d23c43cd63346ef7aa2748e417038686 , build time : Wed, 22 Jul 2026 23:33:45 UTC
  
linux-python3-perf-6.12.96-1.ph5.x86_64.rpm | size : 1.7M , sha256 : c7f4f1058da397d58749e14ac16fc66ad57983bfac6edc1ed09d3f98db7fd80c , build time : Wed, 22 Jul 2026 23:04:05 UTC
  
linux-tools-6.12.96-1.ph5.x86_64.rpm | size : 2.4M , sha256 : 3fad99a94d4cd9bc3d5960cb77e3823613a1f8b407261d704cb99c4cffb8c1fb , build time : Wed, 22 Jul 2026 23:04:05 UTC
  
linux-esx-6.12.96-1.ph5.x86_64.rpm | size : 19M , sha256 : eaadcdf7b2923187677e0996b710342d619b6f328e21247bbb8e54472ed5b26a , build time : Wed, 22 Jul 2026 23:03:56 UTC
  
linux-esx-devel-6.12.96-1.ph5.x86_64.rpm | size : 13M , sha256 : e2429fc360d1291191f3f728ec868e9c5d8b74b1a8dea3766862da8fded57b18 , build time : Wed, 22 Jul 2026 23:03:56 UTC
  
linux-esx-docs-6.12.96-1.ph5.x86_64.rpm | size : 11M , sha256 : 230742bc62500d35dd6b7d1c35b584d6dbc36b3236259b99c07c19fde889af27 , build time : Wed, 22 Jul 2026 23:03:56 UTC
  
linux-esx-drivers-intel-i40e-2.28.10-1.0612096001.ph5.x86_64.rpm | size : 228K , sha256 : 4d359e2481b9501f75f06d79f1116823bac497ba348943babfa3bd8d6f440be7 , build time : Wed, 22 Jul 2026 23:33:39 UTC
  
linux-esx-drivers-intel-i40e-docs-2.28.10-1.0612096001.ph5.x86_64.rpm | size : 40K , sha256 : d8e60c898c63ec6525f1f724a2086fb2bf9279ebbadad776f7026753f96e123e , build time : Wed, 22 Jul 2026 23:33:39 UTC
  
linux-esx-drivers-intel-iavf-4.13.16-1.0612096001.ph5.x86_64.rpm | size : 100K , sha256 : 4f887214895e06221e96be79f4176821170bba60b60c06b173322337631781a6 , build time : Wed, 22 Jul 2026 23:33:49 UTC
  
linux-esx-drivers-intel-iavf-docs-4.13.16-1.0612096001.ph5.x86_64.rpm | size : 20K , sha256 : 8be492adeafc314245a6f8811573d66052651bc946cde38b4214bc26f3b84fcc , build time : Wed, 22 Jul 2026 23:33:49 UTC
  
linux-esx-drivers-intel-ice-2.3.10-1.0612096001.ph5.x86_64.rpm | size : 476K , sha256 : 86151f0aeae6249f660c55ccc65b20fee6426c452306b8dbdd701f843e4f2f2c , build time : Wed, 22 Jul 2026 23:33:45 UTC
  
linux-esx-drivers-intel-ice-docs-2.3.10-1.0612096001.ph5.x86_64.rpm | size : 52K , sha256 : 93c5a7774dcaadb26bf99bbb9ae26025d23c43cd63346ef7aa2748e417038686 , build time : Wed, 22 Jul 2026 23:33:45 UTC
