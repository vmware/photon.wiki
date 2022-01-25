



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2020-0230
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2020-04-13
  
Affected Release: 2.0

## Details
  
Updates of ['linux', 'linux-esx', 'linux-aws', 'linux-secure'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2020-14381](https://nvd.nist.gov/vuln/detail/CVE-2020-14381)', 
'[CVE-2020-11668](https://nvd.nist.gov/vuln/detail/CVE-2020-11668)', 
'[CVE-2020-29370](https://nvd.nist.gov/vuln/detail/CVE-2020-29370)']
  
linux-esx - ['[CVE-2020-14381](https://nvd.nist.gov/vuln/detail/CVE-2020-14381)', 
'[CVE-2020-11668](https://nvd.nist.gov/vuln/detail/CVE-2020-11668)', 
'[CVE-2020-29370](https://nvd.nist.gov/vuln/detail/CVE-2020-29370)']
  
linux-aws - ['[CVE-2020-14381](https://nvd.nist.gov/vuln/detail/CVE-2020-14381)', 
'[CVE-2020-11668](https://nvd.nist.gov/vuln/detail/CVE-2020-11668)', 
'[CVE-2020-29370](https://nvd.nist.gov/vuln/detail/CVE-2020-29370)']
  
linux-secure - ['[CVE-2020-14381](https://nvd.nist.gov/vuln/detail/CVE-2020-14381)', 
'[CVE-2020-11668](https://nvd.nist.gov/vuln/detail/CVE-2020-11668)', 
'[CVE-2020-29370](https://nvd.nist.gov/vuln/detail/CVE-2020-29370)']

### Moderate
  
linux - ['[CVE-2020-11565](https://nvd.nist.gov/vuln/detail/CVE-2020-11565)', 
'[CVE-2020-11608](https://nvd.nist.gov/vuln/detail/CVE-2020-11608)', 
'[CVE-2020-11494](https://nvd.nist.gov/vuln/detail/CVE-2020-11494)', 
'[CVE-2020-11609](https://nvd.nist.gov/vuln/detail/CVE-2020-11609)']
  
linux-esx - ['[CVE-2020-11565](https://nvd.nist.gov/vuln/detail/CVE-2020-11565)', 
'[CVE-2020-11494](https://nvd.nist.gov/vuln/detail/CVE-2020-11494)', 
'[CVE-2020-11609](https://nvd.nist.gov/vuln/detail/CVE-2020-11609)']
  
linux-aws - ['[CVE-2020-11565](https://nvd.nist.gov/vuln/detail/CVE-2020-11565)', 
'[CVE-2020-11608](https://nvd.nist.gov/vuln/detail/CVE-2020-11608)', 
'[CVE-2020-11494](https://nvd.nist.gov/vuln/detail/CVE-2020-11494)', 
'[CVE-2020-11609](https://nvd.nist.gov/vuln/detail/CVE-2020-11609)']
  
linux-secure - ['[CVE-2020-11565](https://nvd.nist.gov/vuln/detail/CVE-2020-11565)', 
'[CVE-2020-11608](https://nvd.nist.gov/vuln/detail/CVE-2020-11608)', 
'[CVE-2020-11494](https://nvd.nist.gov/vuln/detail/CVE-2020-11494)', 
'[CVE-2020-11609](https://nvd.nist.gov/vuln/detail/CVE-2020-11609)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx', 'linux-aws', 'linux-secure'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
linux-aws-sound-4.9.219-1.ph2.x86_64.rpm | size : 268K , sha256 : 
0ed3be9b7d8416a1570a995094b92ca78528b5e6f14f53dd169b6afbb29ced23 , build time : Wed, 15 Apr 2020 03:25:26 UTC
  
linux-aws-oprofile-4.9.219-1.ph2.x86_64.rpm | size : 40K , sha256 : 
dc6d4793af2aaad16741b93fbc8a142f9cb54cc71a65e310545ad1af8c40b5f9 , build time : Wed, 15 Apr 2020 03:25:26 UTC
  
linux-aws-drivers-gpu-4.9.219-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
4e52ebf85daaded2aba8e4e22384ce0c1280951eeba382423bb18397e00dc1eb , build time : Wed, 15 Apr 2020 03:25:26 UTC
  
linux-esx-docs-4.9.219-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
037ae7ef3cff6a50a78e5cb891b935b97abfd76ee3864ab783e2f93d797020b7 , build time : Wed, 15 Apr 2020 03:22:24 UTC
  
linux-drivers-gpu-4.9.219-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
bb8ec39a168dd7bb377689559f5dbe8f47f699f470c00342d79b3644708c5f04 , build time : Wed, 15 Apr 2020 03:26:15 UTC
  
linux-secure-4.9.219-1.ph2.x86_64.rpm | size : 22M , sha256 : 
d040439a93e6e71239aedacd25c40203aae02ab11fdf2907ecf2456148616a4d , build time : Wed, 15 Apr 2020 04:19:53 UTC
  
linux-api-headers-4.9.219-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
6b57b810e0ad1ecd0822879621d2dccea8f209cb1404657ee4a3b13ea834fe26 , build time : Wed, 15 Apr 2020 02:47:33 UTC
  
linux-devel-4.9.219-1.ph2.x86_64.rpm | size : 11M , sha256 : 
b7050acc786c4b3985d339073ed08a857436e08f4c3c29bdf2f68b2df27488e7 , build time : Wed, 15 Apr 2020 03:26:15 UTC
  
linux-esx-4.9.219-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
903e36303a27a558ab2881ca72c89c8a6b93da11f7788882292482e8b0712a34 , build time : Wed, 15 Apr 2020 04:19:37 UTC
  
linux-aws-debuginfo-4.9.219-1.ph2.x86_64.rpm | size : 461M , sha256 : 
2d62f5cb1cd41fc8e3206e10711c37250012054b727c0df1bba5236ee88fe8f3 , build time : Wed, 15 Apr 2020 03:25:26 UTC
  
linux-aws-devel-4.9.219-1.ph2.x86_64.rpm | size : 11M , sha256 : 
071e613215a6978baf1d6629d339b6715663be670f4eec0e06183dbf3a25d7db , build time : Wed, 15 Apr 2020 03:25:26 UTC
  
linux-4.9.219-1.ph2.x86_64.rpm | size : 20M , sha256 : 79860d68035879dc1d07e322bffa3b2621ecba0263a563c1d5ac27985abd299d 
, build time : Wed, 15 Apr 2020 04:19:11 UTC
  
linux-tools-4.9.219-1.ph2.x86_64.rpm | size : 8.3M , sha256 : 
01d96566783d55373b2192f9fa48e3b042dc440af6a6fbbb663ace1eeb62c116 , build time : Wed, 15 Apr 2020 03:26:15 UTC
  
linux-secure-debuginfo-4.9.219-1.ph2.x86_64.rpm | size : 180M , sha256 : 
77ed50aa1cfa5b8262f8dc49e04a7b055387fa9e7d10013dffa6f5bf5c49367a , build time : Wed, 15 Apr 2020 03:22:07 UTC
  
linux-secure-lkcm-4.9.219-1.ph2.x86_64.rpm | size : 28K , sha256 : 
a0a51c3e4297755b00ca0b78d053c69a85f592f13e1f889ba537543cc7880a25 , build time : Wed, 15 Apr 2020 03:22:07 UTC
  
linux-sound-4.9.219-1.ph2.x86_64.rpm | size : 272K , sha256 : 
f8d3fc9b9ea693705e3f32abe7024566e268b23ff732f348d2408fdf299e2331 , build time : Wed, 15 Apr 2020 03:26:15 UTC
  
linux-secure-docs-4.9.219-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
2ca4c4f385c5ceee47ba823432ecf66eae8db628390f673f410eec0cab4e1fa1 , build time : Wed, 15 Apr 2020 03:22:07 UTC
  
linux-debuginfo-4.9.219-1.ph2.x86_64.rpm | size : 476M , sha256 : 
37caec87c38c7bb6728c70e1b6007fd9af9b5f9e565df779847e2d47865133fc , build time : Wed, 15 Apr 2020 03:26:15 UTC
  
linux-esx-devel-4.9.219-1.ph2.x86_64.rpm | size : 11M , sha256 : 
9e6137955abb9e119cf81d33aea04918a3ae9916b9e11b469052bd23cdbe7846 , build time : Wed, 15 Apr 2020 03:22:24 UTC
  
linux-secure-devel-4.9.219-1.ph2.x86_64.rpm | size : 11M , sha256 : 
b40f9857933aa28dfc317698fe7409744c33616546648dac64e2e7d79d395a44 , build time : Wed, 15 Apr 2020 03:22:07 UTC
  
linux-aws-docs-4.9.219-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
7c4272847c16f5c53e6754cbd53d0b83a346512ad688b2093a738fb342f258ad , build time : Wed, 15 Apr 2020 03:25:26 UTC
  
linux-aws-4.9.219-1.ph2.x86_64.rpm | size : 17M , sha256 : 
16871acff19cb1ef62e836dd0281b134b5b3b34d33cdb549ac1bba81718275e2 , build time : Wed, 15 Apr 2020 03:25:26 UTC
  
linux-docs-4.9.219-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
b8489fa3cfaf7ef24b650bf7ba3687a080ef421543a096f3aa680ae06d8687dc , build time : Wed, 15 Apr 2020 03:26:15 UTC
  
linux-oprofile-4.9.219-1.ph2.x86_64.rpm | size : 52K , sha256 : 
aabed33fed342a955b29c386eb9e8aad245a1ed2a21f11670e08dc5aa9540cb1 , build time : Wed, 15 Apr 2020 03:26:15 UTC
  
linux-esx-debuginfo-4.9.219-1.ph2.x86_64.rpm | size : 206M , sha256 : 
ad3ef8570398ee3f11f159b467bb693eb1fbfcb3ac0c9634dec0dd90e31ae9b6 , build time : Wed, 15 Apr 2020 03:22:24 UTC
  
linux-aws-sound-4.9.219-1.ph2.x86_64.rpm | size : 268K , sha256 : 
0ed3be9b7d8416a1570a995094b92ca78528b5e6f14f53dd169b6afbb29ced23 , build time : Wed, 15 Apr 2020 03:25:26 UTC
  
linux-aws-oprofile-4.9.219-1.ph2.x86_64.rpm | size : 40K , sha256 : 
dc6d4793af2aaad16741b93fbc8a142f9cb54cc71a65e310545ad1af8c40b5f9 , build time : Wed, 15 Apr 2020 03:25:26 UTC
  
linux-aws-drivers-gpu-4.9.219-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
4e52ebf85daaded2aba8e4e22384ce0c1280951eeba382423bb18397e00dc1eb , build time : Wed, 15 Apr 2020 03:25:26 UTC
  
linux-esx-docs-4.9.219-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
037ae7ef3cff6a50a78e5cb891b935b97abfd76ee3864ab783e2f93d797020b7 , build time : Wed, 15 Apr 2020 03:22:24 UTC
  
linux-drivers-gpu-4.9.219-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
bb8ec39a168dd7bb377689559f5dbe8f47f699f470c00342d79b3644708c5f04 , build time : Wed, 15 Apr 2020 03:26:15 UTC
  
linux-secure-4.9.219-1.ph2.x86_64.rpm | size : 22M , sha256 : 
d040439a93e6e71239aedacd25c40203aae02ab11fdf2907ecf2456148616a4d , build time : Wed, 15 Apr 2020 04:19:53 UTC
  
linux-api-headers-4.9.219-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
6b57b810e0ad1ecd0822879621d2dccea8f209cb1404657ee4a3b13ea834fe26 , build time : Wed, 15 Apr 2020 02:47:33 UTC
  
linux-devel-4.9.219-1.ph2.x86_64.rpm | size : 11M , sha256 : 
b7050acc786c4b3985d339073ed08a857436e08f4c3c29bdf2f68b2df27488e7 , build time : Wed, 15 Apr 2020 03:26:15 UTC
  
linux-esx-4.9.219-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
903e36303a27a558ab2881ca72c89c8a6b93da11f7788882292482e8b0712a34 , build time : Wed, 15 Apr 2020 04:19:37 UTC
  
linux-aws-debuginfo-4.9.219-1.ph2.x86_64.rpm | size : 461M , sha256 : 
2d62f5cb1cd41fc8e3206e10711c37250012054b727c0df1bba5236ee88fe8f3 , build time : Wed, 15 Apr 2020 03:25:26 UTC
  
linux-aws-devel-4.9.219-1.ph2.x86_64.rpm | size : 11M , sha256 : 
071e613215a6978baf1d6629d339b6715663be670f4eec0e06183dbf3a25d7db , build time : Wed, 15 Apr 2020 03:25:26 UTC
  
linux-4.9.219-1.ph2.x86_64.rpm | size : 20M , sha256 : 79860d68035879dc1d07e322bffa3b2621ecba0263a563c1d5ac27985abd299d 
, build time : Wed, 15 Apr 2020 04:19:11 UTC
  
linux-tools-4.9.219-1.ph2.x86_64.rpm | size : 8.3M , sha256 : 
01d96566783d55373b2192f9fa48e3b042dc440af6a6fbbb663ace1eeb62c116 , build time : Wed, 15 Apr 2020 03:26:15 UTC
  
linux-secure-debuginfo-4.9.219-1.ph2.x86_64.rpm | size : 180M , sha256 : 
77ed50aa1cfa5b8262f8dc49e04a7b055387fa9e7d10013dffa6f5bf5c49367a , build time : Wed, 15 Apr 2020 03:22:07 UTC
  
linux-secure-lkcm-4.9.219-1.ph2.x86_64.rpm | size : 28K , sha256 : 
a0a51c3e4297755b00ca0b78d053c69a85f592f13e1f889ba537543cc7880a25 , build time : Wed, 15 Apr 2020 03:22:07 UTC
  
linux-sound-4.9.219-1.ph2.x86_64.rpm | size : 272K , sha256 : 
f8d3fc9b9ea693705e3f32abe7024566e268b23ff732f348d2408fdf299e2331 , build time : Wed, 15 Apr 2020 03:26:15 UTC
  
linux-secure-docs-4.9.219-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
2ca4c4f385c5ceee47ba823432ecf66eae8db628390f673f410eec0cab4e1fa1 , build time : Wed, 15 Apr 2020 03:22:07 UTC
  
linux-debuginfo-4.9.219-1.ph2.x86_64.rpm | size : 476M , sha256 : 
37caec87c38c7bb6728c70e1b6007fd9af9b5f9e565df779847e2d47865133fc , build time : Wed, 15 Apr 2020 03:26:15 UTC
  
linux-esx-devel-4.9.219-1.ph2.x86_64.rpm | size : 11M , sha256 : 
9e6137955abb9e119cf81d33aea04918a3ae9916b9e11b469052bd23cdbe7846 , build time : Wed, 15 Apr 2020 03:22:24 UTC
  
linux-secure-devel-4.9.219-1.ph2.x86_64.rpm | size : 11M , sha256 : 
b40f9857933aa28dfc317698fe7409744c33616546648dac64e2e7d79d395a44 , build time : Wed, 15 Apr 2020 03:22:07 UTC
  
linux-aws-docs-4.9.219-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
7c4272847c16f5c53e6754cbd53d0b83a346512ad688b2093a738fb342f258ad , build time : Wed, 15 Apr 2020 03:25:26 UTC
  
linux-aws-4.9.219-1.ph2.x86_64.rpm | size : 17M , sha256 : 
16871acff19cb1ef62e836dd0281b134b5b3b34d33cdb549ac1bba81718275e2 , build time : Wed, 15 Apr 2020 03:25:26 UTC
  
linux-docs-4.9.219-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
b8489fa3cfaf7ef24b650bf7ba3687a080ef421543a096f3aa680ae06d8687dc , build time : Wed, 15 Apr 2020 03:26:15 UTC
  
linux-oprofile-4.9.219-1.ph2.x86_64.rpm | size : 52K , sha256 : 
aabed33fed342a955b29c386eb9e8aad245a1ed2a21f11670e08dc5aa9540cb1 , build time : Wed, 15 Apr 2020 03:26:15 UTC
  
linux-esx-debuginfo-4.9.219-1.ph2.x86_64.rpm | size : 206M , sha256 : 
ad3ef8570398ee3f11f159b467bb693eb1fbfcb3ac0c9634dec0dd90e31ae9b6 , build time : Wed, 15 Apr 2020 03:22:24 UTC
  
linux-esx-docs-4.9.219-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
037ae7ef3cff6a50a78e5cb891b935b97abfd76ee3864ab783e2f93d797020b7 , build time : Wed, 15 Apr 2020 03:22:24 UTC
  
linux-esx-devel-4.9.219-1.ph2.x86_64.rpm | size : 11M , sha256 : 
9e6137955abb9e119cf81d33aea04918a3ae9916b9e11b469052bd23cdbe7846 , build time : Wed, 15 Apr 2020 03:22:24 UTC
  
linux-esx-4.9.219-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
903e36303a27a558ab2881ca72c89c8a6b93da11f7788882292482e8b0712a34 , build time : Wed, 15 Apr 2020 04:19:37 UTC
  
linux-esx-debuginfo-4.9.219-1.ph2.x86_64.rpm | size : 206M , sha256 : 
ad3ef8570398ee3f11f159b467bb693eb1fbfcb3ac0c9634dec0dd90e31ae9b6 , build time : Wed, 15 Apr 2020 03:22:24 UTC
  
linux-esx-docs-4.9.219-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
037ae7ef3cff6a50a78e5cb891b935b97abfd76ee3864ab783e2f93d797020b7 , build time : Wed, 15 Apr 2020 03:22:24 UTC
  
linux-esx-devel-4.9.219-1.ph2.x86_64.rpm | size : 11M , sha256 : 
9e6137955abb9e119cf81d33aea04918a3ae9916b9e11b469052bd23cdbe7846 , build time : Wed, 15 Apr 2020 03:22:24 UTC
  
linux-esx-4.9.219-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
903e36303a27a558ab2881ca72c89c8a6b93da11f7788882292482e8b0712a34 , build time : Wed, 15 Apr 2020 04:19:37 UTC
  
linux-esx-debuginfo-4.9.219-1.ph2.x86_64.rpm | size : 206M , sha256 : 
ad3ef8570398ee3f11f159b467bb693eb1fbfcb3ac0c9634dec0dd90e31ae9b6 , build time : Wed, 15 Apr 2020 03:22:24 UTC
  
linux-aws-sound-4.9.219-1.ph2.x86_64.rpm | size : 268K , sha256 : 
0ed3be9b7d8416a1570a995094b92ca78528b5e6f14f53dd169b6afbb29ced23 , build time : Wed, 15 Apr 2020 03:25:26 UTC
  
linux-aws-oprofile-4.9.219-1.ph2.x86_64.rpm | size : 40K , sha256 : 
dc6d4793af2aaad16741b93fbc8a142f9cb54cc71a65e310545ad1af8c40b5f9 , build time : Wed, 15 Apr 2020 03:25:26 UTC
  
linux-aws-drivers-gpu-4.9.219-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
4e52ebf85daaded2aba8e4e22384ce0c1280951eeba382423bb18397e00dc1eb , build time : Wed, 15 Apr 2020 03:25:26 UTC
  
linux-aws-debuginfo-4.9.219-1.ph2.x86_64.rpm | size : 461M , sha256 : 
2d62f5cb1cd41fc8e3206e10711c37250012054b727c0df1bba5236ee88fe8f3 , build time : Wed, 15 Apr 2020 03:25:26 UTC
  
linux-aws-docs-4.9.219-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
7c4272847c16f5c53e6754cbd53d0b83a346512ad688b2093a738fb342f258ad , build time : Wed, 15 Apr 2020 03:25:26 UTC
  
linux-aws-devel-4.9.219-1.ph2.x86_64.rpm | size : 11M , sha256 : 
071e613215a6978baf1d6629d339b6715663be670f4eec0e06183dbf3a25d7db , build time : Wed, 15 Apr 2020 03:25:26 UTC
  
linux-aws-4.9.219-1.ph2.x86_64.rpm | size : 17M , sha256 : 
16871acff19cb1ef62e836dd0281b134b5b3b34d33cdb549ac1bba81718275e2 , build time : Wed, 15 Apr 2020 03:25:26 UTC
  
linux-aws-sound-4.9.219-1.ph2.x86_64.rpm | size : 268K , sha256 : 
0ed3be9b7d8416a1570a995094b92ca78528b5e6f14f53dd169b6afbb29ced23 , build time : Wed, 15 Apr 2020 03:25:26 UTC
  
linux-aws-oprofile-4.9.219-1.ph2.x86_64.rpm | size : 40K , sha256 : 
dc6d4793af2aaad16741b93fbc8a142f9cb54cc71a65e310545ad1af8c40b5f9 , build time : Wed, 15 Apr 2020 03:25:26 UTC
  
linux-aws-drivers-gpu-4.9.219-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
4e52ebf85daaded2aba8e4e22384ce0c1280951eeba382423bb18397e00dc1eb , build time : Wed, 15 Apr 2020 03:25:26 UTC
  
linux-aws-debuginfo-4.9.219-1.ph2.x86_64.rpm | size : 461M , sha256 : 
2d62f5cb1cd41fc8e3206e10711c37250012054b727c0df1bba5236ee88fe8f3 , build time : Wed, 15 Apr 2020 03:25:26 UTC
  
linux-aws-docs-4.9.219-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
7c4272847c16f5c53e6754cbd53d0b83a346512ad688b2093a738fb342f258ad , build time : Wed, 15 Apr 2020 03:25:26 UTC
  
linux-aws-devel-4.9.219-1.ph2.x86_64.rpm | size : 11M , sha256 : 
071e613215a6978baf1d6629d339b6715663be670f4eec0e06183dbf3a25d7db , build time : Wed, 15 Apr 2020 03:25:26 UTC
  
linux-aws-4.9.219-1.ph2.x86_64.rpm | size : 17M , sha256 : 
16871acff19cb1ef62e836dd0281b134b5b3b34d33cdb549ac1bba81718275e2 , build time : Wed, 15 Apr 2020 03:25:26 UTC
  
linux-secure-debuginfo-4.9.219-1.ph2.x86_64.rpm | size : 180M , sha256 : 
77ed50aa1cfa5b8262f8dc49e04a7b055387fa9e7d10013dffa6f5bf5c49367a , build time : Wed, 15 Apr 2020 03:22:07 UTC
  
linux-secure-lkcm-4.9.219-1.ph2.x86_64.rpm | size : 28K , sha256 : 
a0a51c3e4297755b00ca0b78d053c69a85f592f13e1f889ba537543cc7880a25 , build time : Wed, 15 Apr 2020 03:22:07 UTC
  
linux-secure-docs-4.9.219-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
2ca4c4f385c5ceee47ba823432ecf66eae8db628390f673f410eec0cab4e1fa1 , build time : Wed, 15 Apr 2020 03:22:07 UTC
  
linux-secure-devel-4.9.219-1.ph2.x86_64.rpm | size : 11M , sha256 : 
b40f9857933aa28dfc317698fe7409744c33616546648dac64e2e7d79d395a44 , build time : Wed, 15 Apr 2020 03:22:07 UTC
  
linux-secure-4.9.219-1.ph2.x86_64.rpm | size : 22M , sha256 : 
d040439a93e6e71239aedacd25c40203aae02ab11fdf2907ecf2456148616a4d , build time : Wed, 15 Apr 2020 04:19:53 UTC
  
linux-secure-debuginfo-4.9.219-1.ph2.x86_64.rpm | size : 180M , sha256 : 
77ed50aa1cfa5b8262f8dc49e04a7b055387fa9e7d10013dffa6f5bf5c49367a , build time : Wed, 15 Apr 2020 03:22:07 UTC
  
linux-secure-lkcm-4.9.219-1.ph2.x86_64.rpm | size : 28K , sha256 : 
a0a51c3e4297755b00ca0b78d053c69a85f592f13e1f889ba537543cc7880a25 , build time : Wed, 15 Apr 2020 03:22:07 UTC
  
linux-secure-docs-4.9.219-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
2ca4c4f385c5ceee47ba823432ecf66eae8db628390f673f410eec0cab4e1fa1 , build time : Wed, 15 Apr 2020 03:22:07 UTC
  
linux-secure-devel-4.9.219-1.ph2.x86_64.rpm | size : 11M , sha256 : 
b40f9857933aa28dfc317698fe7409744c33616546648dac64e2e7d79d395a44 , build time : Wed, 15 Apr 2020 03:22:07 UTC
  
linux-secure-4.9.219-1.ph2.x86_64.rpm | size : 22M , sha256 : 
d040439a93e6e71239aedacd25c40203aae02ab11fdf2907ecf2456148616a4d , build time : Wed, 15 Apr 2020 04:19:53 UTC
