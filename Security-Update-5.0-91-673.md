



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2025-5.0-91-0673
  
Type            : Security
  
Severity        : ['Important', 'Moderate', 'Low']
  
Issue date      : 2025-11-10
  
Affected Release: 5.0-91

## Details
  
Updates of ['linux', 'linux-esx', 'libxml2', 'polkit'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2025-22022](https://nvd.nist.gov/vuln/detail/CVE-2025-22022)']
  
linux-esx - ['[CVE-2025-22022](https://nvd.nist.gov/vuln/detail/CVE-2025-22022)']

### Moderate
  
polkit - ['[CVE-2025-7519](https://nvd.nist.gov/vuln/detail/CVE-2025-7519)']

### Low
  
libxml2 - ['[CVE-2025-6170](https://nvd.nist.gov/vuln/detail/CVE-2025-6170)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-6.1.157-5.ph5.x86_64.rpm | size : 46M , sha256 : 21d822a21fd22580a6b263fc211bf99ced10fe544da7909c80eaae508bec7f36 , build time : Mon, 10 Nov 2025 07:44:31 UTC
  
linux-devel-6.1.157-5.ph5.x86_64.rpm | size : 13M , sha256 : a3af41d7e83de1b4b405f4d04eb7e0fdd56b0afa5582a3f8ed73e025d1bfebc9 , build time : Mon, 10 Nov 2025 07:44:31 UTC
  
linux-docs-6.1.157-5.ph5.x86_64.rpm | size : 9.3M , sha256 : 3e6f1161e2ba48247b492c5e41f72a481eafbb906bb85e647682df84a4327fad , build time : Mon, 10 Nov 2025 07:44:31 UTC
  
linux-drivers-gpu-6.1.157-5.ph5.x86_64.rpm | size : 5.2M , sha256 : 07455eb01bbcf1dfe8f9370636311f3aebc20114a58fcae8b7e67e687036859b , build time : Mon, 10 Nov 2025 07:44:31 UTC
  
linux-drivers-intel-i40e-2.22.18-8.0601157005.ph5.x86_64.rpm | size : 268K , sha256 : ddffe1400aea731b1c4b7ad13618d0212797b4ec7ac8eab5aaca1d1305c26285 , build time : Mon, 10 Nov 2025 08:40:25 UTC
  
linux-drivers-intel-i40e-docs-2.22.18-8.0601157005.ph5.x86_64.rpm | size : 12K , sha256 : 0db5dedfba916fb3598e911b5ee591946d0f481cad4d00233123555d3d1ce2ca , build time : Mon, 10 Nov 2025 08:40:25 UTC
  
linux-drivers-intel-iavf-4.9.5-8.0601157005.ph5.x86_64.rpm | size : 108K , sha256 : b022e33f8831bdbcaf87af1349d0c457046421cebf8831740380669f2891515f , build time : Mon, 10 Nov 2025 08:42:12 UTC
  
linux-drivers-intel-iavf-docs-4.9.5-8.0601157005.ph5.x86_64.rpm | size : 12K , sha256 : c900402b82ea11ae0b8a052dd5c444fd7c148107a4a4d6bacff57650dbec34a6 , build time : Mon, 10 Nov 2025 08:42:12 UTC
  
linux-drivers-intel-ice-1.13.7-8.0601157005.ph5.x86_64.rpm | size : 528K , sha256 : 40b26bf80d320d3ddee763a07d0f4bc6ffb5f823758ee4837d22be583212f582 , build time : Mon, 10 Nov 2025 08:42:17 UTC
  
linux-drivers-intel-ice-docs-1.13.7-8.0601157005.ph5.x86_64.rpm | size : 12K , sha256 : 09e51ca496ee67cfc12a4fe2d69ce253b2933e7d51d007e70f24931fd721b8d1 , build time : Mon, 10 Nov 2025 08:42:17 UTC
  
linux-drivers-sound-6.1.157-5.ph5.x86_64.rpm | size : 1012K , sha256 : 3992a534cfb87974bc6d63f25c5ff3c89dfc210062936b43a076f8ed12ff0446 , build time : Mon, 10 Nov 2025 07:44:31 UTC
  
linux-esx-6.1.157-5.ph5.x86_64.rpm | size : 17M , sha256 : 962416058e2d839b46c755cb2651eb590afb25dfb1f45625b719efd1f281d2d2 , build time : Mon, 10 Nov 2025 07:44:30 UTC
  
linux-esx-devel-6.1.157-5.ph5.x86_64.rpm | size : 12M , sha256 : 3651ff538c49e4d03196dbe8d25a3162aac311c5f0e4b24aec066c9090229bbe , build time : Mon, 10 Nov 2025 07:44:30 UTC
  
linux-esx-docs-6.1.157-5.ph5.x86_64.rpm | size : 9.3M , sha256 : 9cab9274fc3c2251055d5bb90e35448170583a5a16c73381d5424931202fd59b , build time : Mon, 10 Nov 2025 07:44:30 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-8.0601157005.ph5.x86_64.rpm | size : 232K , sha256 : daa48433481ebdf2dbfe78befd388ea58d063a46379b61c4c785bd07551a1074 , build time : Mon, 10 Nov 2025 08:11:57 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-8.0601157005.ph5.x86_64.rpm | size : 12K , sha256 : eb187b2868f99661615a72c4f52043949c74abbeb7da07d02cb353fed9164d21 , build time : Mon, 10 Nov 2025 08:11:57 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-8.0601157005.ph5.x86_64.rpm | size : 96K , sha256 : 338493a5dc1b2a7cc5eb579e01b3ef46d47d946fbbd652436c803632cec48d4e , build time : Mon, 10 Nov 2025 08:11:57 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-8.0601157005.ph5.x86_64.rpm | size : 12K , sha256 : 71ba5e9c4d90d75b60db6d017505d9a40b65477c052a0ed137e4f691cbbee869 , build time : Mon, 10 Nov 2025 08:11:57 UTC
  
linux-esx-drivers-intel-ice-1.13.7-8.0601157005.ph5.x86_64.rpm | size : 456K , sha256 : bd5a5396c7f8847ee792c353d2d7f67a2471c19b9db497b040acb66002028977 , build time : Mon, 10 Nov 2025 08:13:31 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-8.0601157005.ph5.x86_64.rpm | size : 12K , sha256 : 5fe47e87ce6c15663de830decf7d8a4aea49fd7ff01e48d7abb425fb2bf8e2a6 , build time : Mon, 10 Nov 2025 08:13:31 UTC
  
linux-python3-perf-6.1.157-5.ph5.x86_64.rpm | size : 216K , sha256 : dbb7819e61910476d5158abf072a3c742811dd9c2a3537afdd6d5f618080abba , build time : Mon, 10 Nov 2025 07:44:31 UTC
  
linux-rt-6.1.157-5.ph5.x86_64.rpm | size : 33M , sha256 : a451d7013032d76db67c7e77e704fe6abfc4c069ec75101d351b20c41b7cb613 , build time : Mon, 10 Nov 2025 07:51:28 UTC
  
linux-rt-devel-6.1.157-5.ph5.x86_64.rpm | size : 12M , sha256 : a4aa90a6b9545ee58f466a164ef4f78af79ff02b3c445f3c94b3f304368bcef1 , build time : Mon, 10 Nov 2025 07:51:28 UTC
  
linux-rt-docs-6.1.157-5.ph5.x86_64.rpm | size : 9.3M , sha256 : 2ead0266af03eb2fcc58015fd962ac5879a84da31800f3139b26926f65a284cf , build time : Mon, 10 Nov 2025 07:51:28 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-8.0601157005.ph5.x86_64.rpm | size : 252K , sha256 : 6ae09d598d3b622e1d5c907a9b98b770bd153e2a11323bd425cb21b34a6063d6 , build time : Mon, 10 Nov 2025 08:32:11 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-8.0601157005.ph5.x86_64.rpm | size : 256K , sha256 : 5afd9300bf2ef01b720d628cda7537f592fe3683731d0ceca4ef0bd4327d1696 , build time : Mon, 10 Nov 2025 08:32:11 UTC
  
linux-rt-drivers-intel-i40e-2.25.7-6.0601157005.ph5.x86_64.rpm | size : 260K , sha256 : b0c5ab66107d2d0c61dcdd0b8919f75aece3e1088576e5433765be79b239972a , build time : Mon, 10 Nov 2025 08:32:11 UTC
  
linux-rt-drivers-intel-i40e-docs-2.22.18-8.0601157005.ph5.x86_64.rpm | size : 12K , sha256 : 43a7f09e240893cfd02812d03bfcc9faa111140381ff265ce25afb65b51ac099 , build time : Mon, 10 Nov 2025 08:32:11 UTC
  
linux-rt-drivers-intel-i40e-docs-2.23.17-8.0601157005.ph5.x86_64.rpm | size : 12K , sha256 : 3ca6ff6e0a3d0101fd3a70129437a6bd4553d6eb697bd50c29114d2dcc5dc2fc , build time : Mon, 10 Nov 2025 08:32:11 UTC
  
linux-rt-drivers-intel-i40e-docs-2.25.7-6.0601157005.ph5.x86_64.rpm | size : 12K , sha256 : b3863c964162540c0f41adc1782039602165b3870f0abc4350f57c3a2e95d495 , build time : Mon, 10 Nov 2025 08:32:11 UTC
  
linux-rt-drivers-intel-iavf-4.11.1-6.0601157005.ph5.x86_64.rpm | size : 108K , sha256 : 2539bb5c9b4af4553a0cabf49968ba1599ed6f7f98e46abcc1ccde11692d1ce8 , build time : Mon, 10 Nov 2025 08:33:23 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-8.0601157005.ph5.x86_64.rpm | size : 88K , sha256 : 8465310ef3bcec6a22749e08bad37818dacfbba37513540dac0301e88d2c8b65 , build time : Mon, 10 Nov 2025 08:34:26 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-8.0601157005.ph5.x86_64.rpm | size : 100K , sha256 : a1d24a73aecb2f10e59538566084bf98ed34c4d3500352398d4023f0f8f3562c , build time : Mon, 10 Nov 2025 08:34:29 UTC
  
linux-rt-drivers-intel-iavf-4.9.5-8.0601157005.ph5.x86_64.rpm | size : 104K , sha256 : 61085198e3896f59ce623b2da7b9d3cfa4b9a4372e582e7d9a664367dc6928b7 , build time : Mon, 10 Nov 2025 08:35:22 UTC
  
linux-rt-drivers-intel-iavf-docs-4.11.1-6.0601157005.ph5.x86_64.rpm | size : 12K , sha256 : 7474a9fabdc5e5383183e7dd19381c444f4cf6db6865a2a7f1e11961972b4241 , build time : Mon, 10 Nov 2025 08:33:23 UTC
  
linux-rt-drivers-intel-iavf-docs-4.5.3-8.0601157005.ph5.x86_64.rpm | size : 12K , sha256 : a539013ceeffe28c528433c3e0ef6446274113f9e810a553bc435529adcae40e , build time : Mon, 10 Nov 2025 08:34:26 UTC
  
linux-rt-drivers-intel-iavf-docs-4.8.2-8.0601157005.ph5.x86_64.rpm | size : 12K , sha256 : c9f952912ebdac7cd3497ea6bdef4cc306da37451e6dc9a68c3f6f2510acf9aa , build time : Mon, 10 Nov 2025 08:34:29 UTC
  
linux-rt-drivers-intel-iavf-docs-4.9.5-8.0601157005.ph5.x86_64.rpm | size : 12K , sha256 : 071cf569dc81a51a6ca82c2cf4ca9a747ffcd0011e2723c8fe0a25303899efcf , build time : Mon, 10 Nov 2025 08:35:22 UTC
  
linux-rt-drivers-intel-ice-1.11.14-8.0601157005.ph5.x86_64.rpm | size : 468K , sha256 : 407ea9d6e92f8a62b405232698b54cbacc6c42354d64e05ac6c02f6ea4e1d688 , build time : Mon, 10 Nov 2025 08:35:27 UTC
  
linux-rt-drivers-intel-ice-1.12.7-8.0601157005.ph5.x86_64.rpm | size : 480K , sha256 : eb8873da42afc8de2c27fc1fbbac9d044ce0c4af3e352f80586854cac3a6c649 , build time : Mon, 10 Nov 2025 08:37:20 UTC
  
linux-rt-drivers-intel-ice-1.13.7-8.0601157005.ph5.x86_64.rpm | size : 496K , sha256 : a38b76ec89213814b5f4b7d37c65c579e6586d7bd93b0659a86021d75c4cbf6d , build time : Mon, 10 Nov 2025 08:37:25 UTC
  
linux-rt-drivers-intel-ice-1.14.9-6.0601157005.ph5.x86_64.rpm | size : 500K , sha256 : edd0dc14e43eb0eddc1a81656103859600f2f98cc93a5463306799997756f69d , build time : Mon, 10 Nov 2025 08:38:46 UTC
  
linux-rt-drivers-intel-ice-1.9.11-8.0601157005.ph5.x86_64.rpm | size : 420K , sha256 : b3c4324b6aaa06b11b9e26ea86acaff8965fc319c57f42d486db83d2476c1bc9 , build time : Mon, 10 Nov 2025 08:39:50 UTC
  
linux-rt-drivers-intel-ice-docs-1.11.14-8.0601157005.ph5.x86_64.rpm | size : 12K , sha256 : 8b7afcff0b1c8ea3cd5889aa1316dd42b14f8803128715232d6daeadbce2c168 , build time : Mon, 10 Nov 2025 08:35:27 UTC
  
linux-rt-drivers-intel-ice-docs-1.12.7-8.0601157005.ph5.x86_64.rpm | size : 12K , sha256 : d858e4ee6887d114d4701598e9898f04b0625e7e6d5f6f2e1a3294849a9c8256 , build time : Mon, 10 Nov 2025 08:37:20 UTC
  
linux-rt-drivers-intel-ice-docs-1.13.7-8.0601157005.ph5.x86_64.rpm | size : 12K , sha256 : 7bc79e303187b0d3fbf6516185096d7d91b160a9076321b51849e67722e309ce , build time : Mon, 10 Nov 2025 08:37:25 UTC
  
linux-rt-drivers-intel-ice-docs-1.14.9-6.0601157005.ph5.x86_64.rpm | size : 52K , sha256 : f479bb9f3f0565ba359ea144d560052536d86a519a2b14045dc2f6b41bbe64b6 , build time : Mon, 10 Nov 2025 08:38:46 UTC
  
linux-rt-drivers-intel-ice-docs-1.9.11-8.0601157005.ph5.x86_64.rpm | size : 12K , sha256 : f5faf37b26abe22291526a3d026c39c9de020f068f25f98116380993ab4d9c40 , build time : Mon, 10 Nov 2025 08:39:50 UTC
  
linux-rt-stalld-ebpf-plugin-6.1.157-5.ph5.x86_64.rpm | size : 80K , sha256 : d18064076b9a689b0ed391400639a80b7d1c169f25d3b0a92f9daaaf371cf637 , build time : Mon, 10 Nov 2025 07:51:28 UTC
  
linux-tools-6.1.157-5.ph5.x86_64.rpm | size : 2.1M , sha256 : 5c2ed7ac5cd8fb7f2a04b4656982b3a0d05450bbd37ae720985e7377d0f7332d , build time : Mon, 10 Nov 2025 07:44:31 UTC
  
linux-esx-6.1.157-5.ph5.x86_64.rpm | size : 17M , sha256 : 962416058e2d839b46c755cb2651eb590afb25dfb1f45625b719efd1f281d2d2 , build time : Mon, 10 Nov 2025 07:44:30 UTC
  
linux-esx-devel-6.1.157-5.ph5.x86_64.rpm | size : 12M , sha256 : 3651ff538c49e4d03196dbe8d25a3162aac311c5f0e4b24aec066c9090229bbe , build time : Mon, 10 Nov 2025 07:44:30 UTC
  
linux-esx-docs-6.1.157-5.ph5.x86_64.rpm | size : 9.3M , sha256 : 9cab9274fc3c2251055d5bb90e35448170583a5a16c73381d5424931202fd59b , build time : Mon, 10 Nov 2025 07:44:30 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-8.0601157005.ph5.x86_64.rpm | size : 232K , sha256 : daa48433481ebdf2dbfe78befd388ea58d063a46379b61c4c785bd07551a1074 , build time : Mon, 10 Nov 2025 08:11:57 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-8.0601157005.ph5.x86_64.rpm | size : 12K , sha256 : eb187b2868f99661615a72c4f52043949c74abbeb7da07d02cb353fed9164d21 , build time : Mon, 10 Nov 2025 08:11:57 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-8.0601157005.ph5.x86_64.rpm | size : 96K , sha256 : 338493a5dc1b2a7cc5eb579e01b3ef46d47d946fbbd652436c803632cec48d4e , build time : Mon, 10 Nov 2025 08:11:57 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-8.0601157005.ph5.x86_64.rpm | size : 12K , sha256 : 71ba5e9c4d90d75b60db6d017505d9a40b65477c052a0ed137e4f691cbbee869 , build time : Mon, 10 Nov 2025 08:11:57 UTC
  
linux-esx-drivers-intel-ice-1.13.7-8.0601157005.ph5.x86_64.rpm | size : 456K , sha256 : bd5a5396c7f8847ee792c353d2d7f67a2471c19b9db497b040acb66002028977 , build time : Mon, 10 Nov 2025 08:13:31 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-8.0601157005.ph5.x86_64.rpm | size : 12K , sha256 : 5fe47e87ce6c15663de830decf7d8a4aea49fd7ff01e48d7abb425fb2bf8e2a6 , build time : Mon, 10 Nov 2025 08:13:31 UTC
  
libxml2-2.12.10-8.ph5.x86_64.rpm | size : 612K , sha256 : 420b6a4c6cd4b4ffab7f80a7330bb5925e6d2e20e8a80483f739f51aa4b4b30e , build time : Mon, 10 Nov 2025 07:44:06 UTC
  
libxml2-devel-2.12.10-8.ph5.x86_64.rpm | size : 372K , sha256 : da9d754fe237cc021a710550214a1e0cdc640f8b60624217434e46d9beebc998 , build time : Mon, 10 Nov 2025 07:44:06 UTC
  
polkit-121-8.ph5.x86_64.rpm | size : 156K , sha256 : 8b8b6b64b1f467efeecadbd9df49585028d53151c2e5bbc6a933e351844c354a , build time : Mon, 10 Nov 2025 07:44:09 UTC
  
polkit-devel-121-8.ph5.x86_64.rpm | size : 44K , sha256 : 7dc83af0698259a42259fa3fb236a0af3a1211a3f2478f8cac37e8e3a425d2d1 , build time : Mon, 10 Nov 2025 07:44:09 UTC
