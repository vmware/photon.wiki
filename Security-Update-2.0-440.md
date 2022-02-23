



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2022-0440
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2022-02-07
  
Affected Release: 2.0

## Details
  
Updates of ['go', 'linux-aws', 'linux', 'polkit', 'linux-esx', 'apache-tomcat', 'linux-secure'] packages of Photon OS 
have been released.
## Affected Packages

### Important
  
go - ['[CVE-2021-44716](https://nvd.nist.gov/vuln/detail/CVE-2021-44716)', 
'[CVE-2021-44717](https://nvd.nist.gov/vuln/detail/CVE-2021-44717)']
  
linux-aws - ['[CVE-2022-0435](https://nvd.nist.gov/vuln/detail/CVE-2022-0435)', 
'[CVE-2022-0492](https://nvd.nist.gov/vuln/detail/CVE-2022-0492)']
  
linux - ['[CVE-2022-0435](https://nvd.nist.gov/vuln/detail/CVE-2022-0435)', 
'[CVE-2022-0492](https://nvd.nist.gov/vuln/detail/CVE-2022-0492)']
  
linux-esx - ['[CVE-2022-0435](https://nvd.nist.gov/vuln/detail/CVE-2022-0435)', 
'[CVE-2022-0492](https://nvd.nist.gov/vuln/detail/CVE-2022-0492)']
  
apache-tomcat - ['[CVE-2022-23181](https://nvd.nist.gov/vuln/detail/CVE-2022-23181)']
  
linux-secure - ['[CVE-2022-0435](https://nvd.nist.gov/vuln/detail/CVE-2022-0435)', 
'[CVE-2022-0492](https://nvd.nist.gov/vuln/detail/CVE-2022-0492)']

### Moderate
  
polkit - ['[CVE-2021-4115](https://nvd.nist.gov/vuln/detail/CVE-2021-4115)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-aws', 'linux', 'linux-esx', 'linux-secure'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
go-1.17.2-2.ph2.x86_64.rpm | size : 136M , sha256 : 0457305b5c86efbf9fe36f19e95194b9929c9f3732bf2f30c2f224c5cfbde581 , 
build time : Thu, 17 Feb 2022 03:10:16 UTC
  
linux-aws-devel-4.9.297-4.ph2.x86_64.rpm | size : 12M , sha256 : 
1edd8168ab5d850c9963c549018268e1e77e22bdf981a75f103b04a4103a3acb , build time : Thu, 17 Feb 2022 04:06:50 UTC
  
linux-aws-docs-4.9.297-4.ph2.x86_64.rpm | size : 7.4M , sha256 : 
165b670d47786816f148b5f68c5c0322515e106424d57c0bc8e5e2dacadfc4af , build time : Thu, 17 Feb 2022 04:06:50 UTC
  
linux-aws-4.9.297-4.ph2.x86_64.rpm | size : 16M , sha256 : 
ed352a9ef58bf91756ed01e803b566283fbdb2018c20670bc4db9d12effbe3ee , build time : Thu, 17 Feb 2022 04:06:50 UTC
  
linux-aws-sound-4.9.297-4.ph2.x86_64.rpm | size : 252K , sha256 : 
484015ea7c0963dadacf04344898f50e7506a2ac95a61abeb4b3396f2830c013 , build time : Thu, 17 Feb 2022 04:06:50 UTC
  
linux-aws-oprofile-4.9.297-4.ph2.x86_64.rpm | size : 40K , sha256 : 
63428446893550f2aa058d970f9c3fa437340b37d6e70746ea41e5908094c826 , build time : Thu, 17 Feb 2022 04:06:50 UTC
  
linux-aws-drivers-gpu-4.9.297-4.ph2.x86_64.rpm | size : 1.4M , sha256 : 
d74099de3e1a4dbca79c96c952295d1b4701ced0e9c03430f45c0c1bd971776c , build time : Thu, 17 Feb 2022 04:06:50 UTC
  
linux-secure-devel-4.9.297-4.ph2.x86_64.rpm | size : 12M , sha256 : 
70d9ded3349f22232929371254a07d0a8dc15570341ea884ec1124a58c2ad763 , build time : Thu, 17 Feb 2022 03:24:04 UTC
  
linux-secure-docs-4.9.297-4.ph2.x86_64.rpm | size : 7.5M , sha256 : 
1cc2e42744664355242f255b0048d8fa8f86f9c2c7d54dc570d8271a1fa0c1ed , build time : Thu, 17 Feb 2022 03:24:04 UTC
  
linux-esx-docs-4.9.297-4.ph2.x86_64.rpm | size : 7.4M , sha256 : 
f6b8b9380b1e1ea24b478dd8d9e136282582cfa808fe0271a3a507d1cdf38609 , build time : Thu, 17 Feb 2022 03:15:19 UTC
  
linux-4.9.297-4.ph2.x86_64.rpm | size : 19M , sha256 : bf767f142bfbc25590e69519c93ab13afe98c928f2918d03313f627ab3d64301 
, build time : Thu, 17 Feb 2022 04:46:09 UTC
  
linux-sound-4.9.297-4.ph2.x86_64.rpm | size : 256K , sha256 : 
6b8b52f1f8aa7f2dad16892b363d05b1036343ca3058b90f7d77b3e747c46898 , build time : Thu, 17 Feb 2022 04:07:55 UTC
  
linux-aws-docs-4.9.297-4.ph2.x86_64.rpm | size : 7.4M , sha256 : 
165b670d47786816f148b5f68c5c0322515e106424d57c0bc8e5e2dacadfc4af , build time : Thu, 17 Feb 2022 04:06:50 UTC
  
linux-aws-drivers-gpu-4.9.297-4.ph2.x86_64.rpm | size : 1.4M , sha256 : 
d74099de3e1a4dbca79c96c952295d1b4701ced0e9c03430f45c0c1bd971776c , build time : Thu, 17 Feb 2022 04:06:50 UTC
  
linux-aws-devel-4.9.297-4.ph2.x86_64.rpm | size : 12M , sha256 : 
1edd8168ab5d850c9963c549018268e1e77e22bdf981a75f103b04a4103a3acb , build time : Thu, 17 Feb 2022 04:06:50 UTC
  
linux-oprofile-4.9.297-4.ph2.x86_64.rpm | size : 52K , sha256 : 
c215fb089498161a409cc206e66ca1d9ce68f59cbc7e0f3ef1a9b51fd87f7adf , build time : Thu, 17 Feb 2022 04:07:55 UTC
  
linux-aws-oprofile-4.9.297-4.ph2.x86_64.rpm | size : 40K , sha256 : 
63428446893550f2aa058d970f9c3fa437340b37d6e70746ea41e5908094c826 , build time : Thu, 17 Feb 2022 04:06:50 UTC
  
linux-esx-devel-4.9.297-4.ph2.x86_64.rpm | size : 11M , sha256 : 
79037b31477781d4c58bfd87f81092b2949d56cbcec6209de4a996079460873e , build time : Thu, 17 Feb 2022 03:15:19 UTC
  
linux-esx-4.9.297-4.ph2.x86_64.rpm | size : 8.5M , sha256 : 
69cde441c6e7b5d7a798705ba15f7df553d19a0d1a09ff7606183080dc7c9195 , build time : Thu, 17 Feb 2022 04:47:02 UTC
  
linux-secure-4.9.297-4.ph2.x86_64.rpm | size : 22M , sha256 : 
f9094c914b9ce60e16e8011e6a83d02f5629afe602d8c04c639eb084829cabb0 , build time : Thu, 17 Feb 2022 04:46:59 UTC
  
linux-tools-4.9.297-4.ph2.x86_64.rpm | size : 8.4M , sha256 : 
887d3a5c62a8041a4fa0e2ae52b9c328681d3b5cdefe3d3ac91f4b7e622f1116 , build time : Thu, 17 Feb 2022 04:07:55 UTC
  
linux-docs-4.9.297-4.ph2.x86_64.rpm | size : 7.4M , sha256 : 
e1c6dc7639b36b2f91e9a42a7765749041c26358f030ee74eb60615c567a6f26 , build time : Thu, 17 Feb 2022 04:07:55 UTC
  
linux-secure-lkcm-4.9.297-4.ph2.x86_64.rpm | size : 32K , sha256 : 
fb6b0f733f406185b20445435d1413383efb147e41a173c1a195a6698cb931c4 , build time : Thu, 17 Feb 2022 03:24:04 UTC
  
linux-devel-4.9.297-4.ph2.x86_64.rpm | size : 12M , sha256 : 
6b8f23379dd650b05e9a68d3ef6be5281d13ad8537ede808976d5794fe9d92ac , build time : Thu, 17 Feb 2022 04:07:55 UTC
  
linux-aws-sound-4.9.297-4.ph2.x86_64.rpm | size : 252K , sha256 : 
484015ea7c0963dadacf04344898f50e7506a2ac95a61abeb4b3396f2830c013 , build time : Thu, 17 Feb 2022 04:06:50 UTC
  
linux-drivers-gpu-4.9.297-4.ph2.x86_64.rpm | size : 1.4M , sha256 : 
f5fa65ea3bfea54a5889f2cf5868fe36628de1e3baeb0ea4a515b9d31c383578 , build time : Thu, 17 Feb 2022 04:07:55 UTC
  
linux-aws-4.9.297-4.ph2.x86_64.rpm | size : 16M , sha256 : 
ed352a9ef58bf91756ed01e803b566283fbdb2018c20670bc4db9d12effbe3ee , build time : Thu, 17 Feb 2022 04:06:50 UTC
  
polkit-0.113-9.ph2.x86_64.rpm | size : 164K , sha256 : 4e75ff9e27806b61bb31eb16a0b7ace05c253f1a837154bb51f5ad805a256a4e 
, build time : Thu, 17 Feb 2022 03:43:52 UTC
  
polkit-devel-0.113-9.ph2.x86_64.rpm | size : 92K , sha256 : 
0bbbe301ec23f4327b2d1020b032a9510c19d7480323a851be2e197beafccc6d , build time : Thu, 17 Feb 2022 03:43:52 UTC
  
linux-esx-devel-4.9.297-4.ph2.x86_64.rpm | size : 11M , sha256 : 
79037b31477781d4c58bfd87f81092b2949d56cbcec6209de4a996079460873e , build time : Thu, 17 Feb 2022 03:15:19 UTC
  
linux-esx-4.9.297-4.ph2.x86_64.rpm | size : 8.5M , sha256 : 
69cde441c6e7b5d7a798705ba15f7df553d19a0d1a09ff7606183080dc7c9195 , build time : Thu, 17 Feb 2022 04:47:02 UTC
  
linux-esx-docs-4.9.297-4.ph2.x86_64.rpm | size : 7.4M , sha256 : 
f6b8b9380b1e1ea24b478dd8d9e136282582cfa808fe0271a3a507d1cdf38609 , build time : Thu, 17 Feb 2022 03:15:19 UTC
  
apache-tomcat-8.5.72-2.ph2.noarch.rpm | size : 8.3M , sha256 : 
b122e6445cb7dc0b681d50cc04dec947edcbc5450f175f8d9fc29545713d9030 , build time : Thu, 17 Feb 2022 03:00:06 UTC
  
linux-secure-devel-4.9.297-4.ph2.x86_64.rpm | size : 12M , sha256 : 
70d9ded3349f22232929371254a07d0a8dc15570341ea884ec1124a58c2ad763 , build time : Thu, 17 Feb 2022 03:24:04 UTC
  
linux-secure-docs-4.9.297-4.ph2.x86_64.rpm | size : 7.5M , sha256 : 
1cc2e42744664355242f255b0048d8fa8f86f9c2c7d54dc570d8271a1fa0c1ed , build time : Thu, 17 Feb 2022 03:24:04 UTC
  
linux-secure-4.9.297-4.ph2.x86_64.rpm | size : 22M , sha256 : 
f9094c914b9ce60e16e8011e6a83d02f5629afe602d8c04c639eb084829cabb0 , build time : Thu, 17 Feb 2022 04:46:59 UTC
  
linux-secure-lkcm-4.9.297-4.ph2.x86_64.rpm | size : 32K , sha256 : 
fb6b0f733f406185b20445435d1413383efb147e41a173c1a195a6698cb931c4 , build time : Thu, 17 Feb 2022 03:24:04 UTC
