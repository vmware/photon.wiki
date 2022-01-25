



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2018-0009
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate', 'Low']
  
Issue date      : 2018-01-04
  
Affected Release: 2.0

## Details
  
Updates of ['linux-aws', 'glibc', 'linux-secure', 'rpm', 'rsync', 'linux-esx', 'linux', 'curl'] packages of Photon OS 
have been released.
## Affected Packages

### Critical
  
rsync - ['[CVE-2017-17434](https://nvd.nist.gov/vuln/detail/CVE-2017-17434)']
  
curl - ['[CVE-2017-8818](https://nvd.nist.gov/vuln/detail/CVE-2017-8818)']

### Important
  
glibc - ['[CVE-2017-17426](https://nvd.nist.gov/vuln/detail/CVE-2017-17426)']
  
linux-secure - ['[CVE-2017-8824](https://nvd.nist.gov/vuln/detail/CVE-2017-8824)', 
'[CVE-2017-17450](https://nvd.nist.gov/vuln/detail/CVE-2017-17450)', 
'[CVE-2017-16995](https://nvd.nist.gov/vuln/detail/CVE-2017-16995)', 
'[CVE-2017-17448](https://nvd.nist.gov/vuln/detail/CVE-2017-17448)', 
'[CVE-2017-17712](https://nvd.nist.gov/vuln/detail/CVE-2017-17712)']
  
rpm - ['[CVE-2017-7501](https://nvd.nist.gov/vuln/detail/CVE-2017-7501)']
  
linux-esx - ['[CVE-2017-8824](https://nvd.nist.gov/vuln/detail/CVE-2017-8824)', 
'[CVE-2017-17450](https://nvd.nist.gov/vuln/detail/CVE-2017-17450)', 
'[CVE-2017-16995](https://nvd.nist.gov/vuln/detail/CVE-2017-16995)', 
'[CVE-2017-17448](https://nvd.nist.gov/vuln/detail/CVE-2017-17448)', 
'[CVE-2017-17712](https://nvd.nist.gov/vuln/detail/CVE-2017-17712)']
  
linux - ['[CVE-2017-8824](https://nvd.nist.gov/vuln/detail/CVE-2017-8824)', 
'[CVE-2017-17450](https://nvd.nist.gov/vuln/detail/CVE-2017-17450)', 
'[CVE-2017-16995](https://nvd.nist.gov/vuln/detail/CVE-2017-16995)', 
'[CVE-2017-17448](https://nvd.nist.gov/vuln/detail/CVE-2017-17448)', 
'[CVE-2017-17712](https://nvd.nist.gov/vuln/detail/CVE-2017-17712)']

### Moderate
  
linux-aws - ['[CVE-2017-15129](https://nvd.nist.gov/vuln/detail/CVE-2017-15129)', 
'[CVE-2017-17862](https://nvd.nist.gov/vuln/detail/CVE-2017-17862)', 
'[CVE-2017-17449](https://nvd.nist.gov/vuln/detail/CVE-2017-17449)']
  
linux-secure - ['[CVE-2017-17862](https://nvd.nist.gov/vuln/detail/CVE-2017-17862)', 
'[CVE-2017-15129](https://nvd.nist.gov/vuln/detail/CVE-2017-15129)', 
'[CVE-2017-17449](https://nvd.nist.gov/vuln/detail/CVE-2017-17449)']
  
linux-esx - ['[CVE-2017-17862](https://nvd.nist.gov/vuln/detail/CVE-2017-17862)', 
'[CVE-2017-15129](https://nvd.nist.gov/vuln/detail/CVE-2017-15129)', 
'[CVE-2017-17449](https://nvd.nist.gov/vuln/detail/CVE-2017-17449)']
  
linux - ['[CVE-2017-17862](https://nvd.nist.gov/vuln/detail/CVE-2017-17862)', 
'[CVE-2017-15129](https://nvd.nist.gov/vuln/detail/CVE-2017-15129)', 
'[CVE-2017-17449](https://nvd.nist.gov/vuln/detail/CVE-2017-17449)']

### Low
  
rsync - ['[CVE-2017-17433](https://nvd.nist.gov/vuln/detail/CVE-2017-17433)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-aws', 'glibc', 'linux-secure', 'linux-esx', 'linux'] after updating, a reboot is required for
 taking effect.
## Updated Packages Information
  
glibc-debuginfo-2.26-7.ph2.x86_64.rpm | size : 17M , sha256 : 
f8285302275a27a2bb1bca54a3d074ca0c372e4a1f0888e21ce07a30397c9d5b , build time : Thu, 04 Jan 2018 00:39:35 UTC
  
glibc-nscd-2.26-7.ph2.x86_64.rpm | size : 80K , sha256 : 
e9844c9aab3302ec72430042d44c913e98b3b51a4180ae18e43ff93d67a9040c , build time : Thu, 04 Jan 2018 00:39:35 UTC
  
glibc-tools-2.26-7.ph2.x86_64.rpm | size : 392K , sha256 : 
76a9d80f6800aec4e278da8189a944c9ee29fbc78e178b3ebffd3e21117b2f0c , build time : Thu, 04 Jan 2018 00:39:35 UTC
  
glibc-i18n-2.26-7.ph2.x86_64.rpm | size : 3.4M , sha256 : 
e526b38551977c5610479bcff70f05eb0ffff348e0391f29f833880bcd8c2456 , build time : Thu, 04 Jan 2018 00:39:35 UTC
  
glibc-iconv-2.26-7.ph2.x86_64.rpm | size : 2.6M , sha256 : 
accc5f2466aa6c9894cb3adea27d5400041273529912dbd00601ae3807dcdce8 , build time : Thu, 04 Jan 2018 00:39:35 UTC
  
glibc-devel-2.26-7.ph2.x86_64.rpm | size : 3.0M , sha256 : 
a1847d6e8b77836526a44f4b9ebfad30cd3a54c9158fa1944be97cdedd6fcdc4 , build time : Thu, 04 Jan 2018 00:39:35 UTC
  
glibc-lang-2.26-7.ph2.x86_64.rpm | size : 1.4M , sha256 : 
f76ee8145c0d49abe019e7c956cfcfb3e326072be3ffdfbd35d58980d63a255e , build time : Thu, 04 Jan 2018 00:39:35 UTC
  
glibc-2.26-7.ph2.x86_64.rpm | size : 3.5M , sha256 : d05f6bc75bcd0e80c86edc915f1040a11864019c777efbba74c593795e99e0db , 
build time : Thu, 04 Jan 2018 00:39:35 UTC
  
linux-secure-debuginfo-4.9.74-1.ph2.x86_64.rpm | size : 179M , sha256 : 
3d0fe050e6c7fd056824126d209eab8aac7f47db687579f85e0b75bbc95a5476 , build time : Thu, 04 Jan 2018 01:42:02 UTC
  
linux-secure-4.9.74-1.ph2.x86_64.rpm | size : 21M , sha256 : 
d578040f302570840fa73a0c39bf90f089740753f6c6fb7038263a061abe4b3c , build time : Thu, 04 Jan 2018 03:33:17 UTC
  
linux-secure-docs-4.9.74-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
9cbb983fda93f90b1ac8ecc2a22afa12de050a5b02c415fcfdba8bf0b8150cb1 , build time : Thu, 04 Jan 2018 01:42:02 UTC
  
linux-secure-lkcm-4.9.74-1.ph2.x86_64.rpm | size : 20K , sha256 : 
fe342ee83d9a4fe140d42d8aef7a38bbde6ee610e00c9a3177289ff3800070d7 , build time : Thu, 04 Jan 2018 01:42:02 UTC
  
linux-secure-devel-4.9.74-1.ph2.x86_64.rpm | size : 11M , sha256 : 
d59ccc2e996af78cf0c350ad5d5dd49ee5fa5a2f897c2f21eeb1cb0f7cd33130 , build time : Thu, 04 Jan 2018 01:42:02 UTC
  
linux-secure-debuginfo-4.9.74-1.ph2.x86_64.rpm | size : 179M , sha256 : 
3d0fe050e6c7fd056824126d209eab8aac7f47db687579f85e0b75bbc95a5476 , build time : Thu, 04 Jan 2018 01:42:02 UTC
  
linux-secure-4.9.74-1.ph2.x86_64.rpm | size : 21M , sha256 : 
d578040f302570840fa73a0c39bf90f089740753f6c6fb7038263a061abe4b3c , build time : Thu, 04 Jan 2018 03:33:17 UTC
  
linux-secure-docs-4.9.74-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
9cbb983fda93f90b1ac8ecc2a22afa12de050a5b02c415fcfdba8bf0b8150cb1 , build time : Thu, 04 Jan 2018 01:42:02 UTC
  
linux-secure-lkcm-4.9.74-1.ph2.x86_64.rpm | size : 20K , sha256 : 
fe342ee83d9a4fe140d42d8aef7a38bbde6ee610e00c9a3177289ff3800070d7 , build time : Thu, 04 Jan 2018 01:42:02 UTC
  
linux-secure-devel-4.9.74-1.ph2.x86_64.rpm | size : 11M , sha256 : 
d59ccc2e996af78cf0c350ad5d5dd49ee5fa5a2f897c2f21eeb1cb0f7cd33130 , build time : Thu, 04 Jan 2018 01:42:02 UTC
  
rpm-lang-4.13.0.1-7.ph2.x86_64.rpm | size : 520K , sha256 : 
068c114b980e2474f97ed592be878fe09773ee584ab55a9ddf5b9f3d04a8c27b , build time : Thu, 04 Jan 2018 00:42:29 UTC
  
rpm-build-4.13.0.1-7.ph2.x86_64.rpm | size : 196K , sha256 : 
93bb8663d92594f4d7c0e03bd78aa90cf83feb3a076057022c904af716123a1b , build time : Thu, 04 Jan 2018 00:42:29 UTC
  
rpm-debuginfo-4.13.0.1-7.ph2.x86_64.rpm | size : 2.1M , sha256 : 
1dd90d22def1d739b87de8b7448dc2087dfd644e7152e8693bad97efbe761d68 , build time : Thu, 04 Jan 2018 00:42:29 UTC
  
rpm-devel-4.13.0.1-7.ph2.x86_64.rpm | size : 88K , sha256 : 
92d7d58033843696363a2cdeee0f8d874dce6155bf4de5d8da3d8c6c3234a86f , build time : Thu, 04 Jan 2018 00:42:29 UTC
  
rpm-4.13.0.1-7.ph2.x86_64.rpm | size : 80K , sha256 : dda27dcde9c2f927d118ef4215eda9bb999bb86c71ade9248938670aa19b421d ,
 build time : Thu, 04 Jan 2018 00:42:29 UTC
  
rpm-libs-4.13.0.1-7.ph2.x86_64.rpm | size : 320K , sha256 : 
4d1fe36671e28b59d6e9c316dca2074a15814a09d82d22ef441c8b877081f110 , build time : Thu, 04 Jan 2018 00:42:29 UTC
  
rsync-debuginfo-3.1.2-5.ph2.x86_64.rpm | size : 828K , sha256 : 
bd1c3f4945313a47fa7a098ad7d9b1f3a239585bd7e602634435b0723e14383e , build time : Thu, 04 Jan 2018 00:50:24 UTC
  
rsync-3.1.2-5.ph2.x86_64.rpm | size : 324K , sha256 : 9b1697c342078b7113175a1646b4488c8db93354faa53d43988132f0bb394e30 ,
 build time : Thu, 04 Jan 2018 00:50:24 UTC
  
rsync-debuginfo-3.1.2-5.ph2.x86_64.rpm | size : 828K , sha256 : 
bd1c3f4945313a47fa7a098ad7d9b1f3a239585bd7e602634435b0723e14383e , build time : Thu, 04 Jan 2018 00:50:24 UTC
  
rsync-3.1.2-5.ph2.x86_64.rpm | size : 324K , sha256 : 9b1697c342078b7113175a1646b4488c8db93354faa53d43988132f0bb394e30 ,
 build time : Thu, 04 Jan 2018 00:50:24 UTC
  
linux-esx-devel-4.9.74-1.ph2.x86_64.rpm | size : 11M , sha256 : 
57867346a6bd7ce3a8d223bd1ef74597120d3b153c8dc2b9123af2cac7c69b3c , build time : Thu, 04 Jan 2018 01:23:32 UTC
  
linux-esx-docs-4.9.74-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
9534ac905d41d8a711e750f00fd03526992fc147d9523bc6475a26717d59d1d8 , build time : Thu, 04 Jan 2018 01:23:32 UTC
  
linux-esx-4.9.74-1.ph2.x86_64.rpm | size : 7.8M , sha256 : 
2d9e40d7926e91875a145e29e8f8fb05d6b39de0e9584586b30a2d7b7024598e , build time : Thu, 04 Jan 2018 03:33:02 UTC
  
linux-esx-debuginfo-4.9.74-1.ph2.x86_64.rpm | size : 202M , sha256 : 
8a34d86a05dc033dc4a76ce32e709c36acbb8d58b82829ee5f4f19e79934775f , build time : Thu, 04 Jan 2018 01:23:32 UTC
  
linux-esx-devel-4.9.74-1.ph2.x86_64.rpm | size : 11M , sha256 : 
57867346a6bd7ce3a8d223bd1ef74597120d3b153c8dc2b9123af2cac7c69b3c , build time : Thu, 04 Jan 2018 01:23:32 UTC
  
linux-esx-docs-4.9.74-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
9534ac905d41d8a711e750f00fd03526992fc147d9523bc6475a26717d59d1d8 , build time : Thu, 04 Jan 2018 01:23:32 UTC
  
linux-esx-4.9.74-1.ph2.x86_64.rpm | size : 7.8M , sha256 : 
2d9e40d7926e91875a145e29e8f8fb05d6b39de0e9584586b30a2d7b7024598e , build time : Thu, 04 Jan 2018 03:33:02 UTC
  
linux-esx-debuginfo-4.9.74-1.ph2.x86_64.rpm | size : 202M , sha256 : 
8a34d86a05dc033dc4a76ce32e709c36acbb8d58b82829ee5f4f19e79934775f , build time : Thu, 04 Jan 2018 01:23:32 UTC
  
linux-4.9.74-1.ph2.x86_64.rpm | size : 19M , sha256 : cc157e4609b15e07a30da7ece992bd1f9b1b63317d6d6bfbd312451853ad38d4 ,
 build time : Thu, 04 Jan 2018 03:32:43 UTC
  
linux-esx-devel-4.9.74-1.ph2.x86_64.rpm | size : 11M , sha256 : 
57867346a6bd7ce3a8d223bd1ef74597120d3b153c8dc2b9123af2cac7c69b3c , build time : Thu, 04 Jan 2018 01:23:32 UTC
  
linux-secure-debuginfo-4.9.74-1.ph2.x86_64.rpm | size : 179M , sha256 : 
3d0fe050e6c7fd056824126d209eab8aac7f47db687579f85e0b75bbc95a5476 , build time : Thu, 04 Jan 2018 01:42:02 UTC
  
linux-secure-4.9.74-1.ph2.x86_64.rpm | size : 21M , sha256 : 
d578040f302570840fa73a0c39bf90f089740753f6c6fb7038263a061abe4b3c , build time : Thu, 04 Jan 2018 03:33:17 UTC
  
linux-secure-lkcm-4.9.74-1.ph2.x86_64.rpm | size : 20K , sha256 : 
fe342ee83d9a4fe140d42d8aef7a38bbde6ee610e00c9a3177289ff3800070d7 , build time : Thu, 04 Jan 2018 01:42:02 UTC
  
linux-api-headers-4.9.74-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
f2fc39a556ed1da42494f7f3ea789ad3d30747da08e815263973073e6b41c43b , build time : Thu, 04 Jan 2018 00:30:34 UTC
  
linux-secure-docs-4.9.74-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
9cbb983fda93f90b1ac8ecc2a22afa12de050a5b02c415fcfdba8bf0b8150cb1 , build time : Thu, 04 Jan 2018 01:42:02 UTC
  
linux-debuginfo-4.9.74-1.ph2.x86_64.rpm | size : 453M , sha256 : 
a936df2b470ecd8f32a0765cdc1acf09ac78abee075f81a989673ed7569fe291 , build time : Thu, 04 Jan 2018 01:42:05 UTC
  
linux-oprofile-4.9.74-1.ph2.x86_64.rpm | size : 44K , sha256 : 
d5f936b59537782e2886d9a6a9e7aecf815f150e874c0c6e40febc9569191fbd , build time : Thu, 04 Jan 2018 01:42:05 UTC
  
linux-tools-4.9.74-1.ph2.x86_64.rpm | size : 8.2M , sha256 : 
0ffe89d8329b4feb6d0ee0430dc2355005cf8992a16a5268317ed70476582c0e , build time : Thu, 04 Jan 2018 01:42:05 UTC
  
linux-docs-4.9.74-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
9ef637ac659fb69cb19274f9bdd15e5954fa8229c589ac33a123b981a58b0c76 , build time : Thu, 04 Jan 2018 01:42:05 UTC
  
linux-secure-devel-4.9.74-1.ph2.x86_64.rpm | size : 11M , sha256 : 
d59ccc2e996af78cf0c350ad5d5dd49ee5fa5a2f897c2f21eeb1cb0f7cd33130 , build time : Thu, 04 Jan 2018 01:42:02 UTC
  
linux-devel-4.9.74-1.ph2.x86_64.rpm | size : 11M , sha256 : 
0fc3190176feb58ea63bff2fc9f543718983159706adc738ea7f8e1303ae6da9 , build time : Thu, 04 Jan 2018 01:42:05 UTC
  
linux-sound-4.9.74-1.ph2.x86_64.rpm | size : 260K , sha256 : 
34f32c0d6f16a506e3894eceda2fbddc7e1d8295a3f00c11f61b38949eee0960 , build time : Thu, 04 Jan 2018 01:42:05 UTC
  
linux-drivers-gpu-4.9.74-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
7046b11779cf45dabf0cc48ae8a5fbc5faedab5e815e09f1e2c2166e4180b8b3 , build time : Thu, 04 Jan 2018 01:42:05 UTC
  
linux-esx-docs-4.9.74-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
9534ac905d41d8a711e750f00fd03526992fc147d9523bc6475a26717d59d1d8 , build time : Thu, 04 Jan 2018 01:23:32 UTC
  
linux-esx-4.9.74-1.ph2.x86_64.rpm | size : 7.8M , sha256 : 
2d9e40d7926e91875a145e29e8f8fb05d6b39de0e9584586b30a2d7b7024598e , build time : Thu, 04 Jan 2018 03:33:02 UTC
  
linux-esx-debuginfo-4.9.74-1.ph2.x86_64.rpm | size : 202M , sha256 : 
8a34d86a05dc033dc4a76ce32e709c36acbb8d58b82829ee5f4f19e79934775f , build time : Thu, 04 Jan 2018 01:23:32 UTC
  
linux-4.9.74-1.ph2.x86_64.rpm | size : 19M , sha256 : cc157e4609b15e07a30da7ece992bd1f9b1b63317d6d6bfbd312451853ad38d4 ,
 build time : Thu, 04 Jan 2018 03:32:43 UTC
  
linux-esx-devel-4.9.74-1.ph2.x86_64.rpm | size : 11M , sha256 : 
57867346a6bd7ce3a8d223bd1ef74597120d3b153c8dc2b9123af2cac7c69b3c , build time : Thu, 04 Jan 2018 01:23:32 UTC
  
linux-secure-debuginfo-4.9.74-1.ph2.x86_64.rpm | size : 179M , sha256 : 
3d0fe050e6c7fd056824126d209eab8aac7f47db687579f85e0b75bbc95a5476 , build time : Thu, 04 Jan 2018 01:42:02 UTC
  
linux-secure-4.9.74-1.ph2.x86_64.rpm | size : 21M , sha256 : 
d578040f302570840fa73a0c39bf90f089740753f6c6fb7038263a061abe4b3c , build time : Thu, 04 Jan 2018 03:33:17 UTC
  
linux-secure-lkcm-4.9.74-1.ph2.x86_64.rpm | size : 20K , sha256 : 
fe342ee83d9a4fe140d42d8aef7a38bbde6ee610e00c9a3177289ff3800070d7 , build time : Thu, 04 Jan 2018 01:42:02 UTC
  
linux-api-headers-4.9.74-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
f2fc39a556ed1da42494f7f3ea789ad3d30747da08e815263973073e6b41c43b , build time : Thu, 04 Jan 2018 00:30:34 UTC
  
linux-secure-docs-4.9.74-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
9cbb983fda93f90b1ac8ecc2a22afa12de050a5b02c415fcfdba8bf0b8150cb1 , build time : Thu, 04 Jan 2018 01:42:02 UTC
  
linux-debuginfo-4.9.74-1.ph2.x86_64.rpm | size : 453M , sha256 : 
a936df2b470ecd8f32a0765cdc1acf09ac78abee075f81a989673ed7569fe291 , build time : Thu, 04 Jan 2018 01:42:05 UTC
  
linux-oprofile-4.9.74-1.ph2.x86_64.rpm | size : 44K , sha256 : 
d5f936b59537782e2886d9a6a9e7aecf815f150e874c0c6e40febc9569191fbd , build time : Thu, 04 Jan 2018 01:42:05 UTC
  
linux-tools-4.9.74-1.ph2.x86_64.rpm | size : 8.2M , sha256 : 
0ffe89d8329b4feb6d0ee0430dc2355005cf8992a16a5268317ed70476582c0e , build time : Thu, 04 Jan 2018 01:42:05 UTC
  
linux-docs-4.9.74-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
9ef637ac659fb69cb19274f9bdd15e5954fa8229c589ac33a123b981a58b0c76 , build time : Thu, 04 Jan 2018 01:42:05 UTC
  
linux-secure-devel-4.9.74-1.ph2.x86_64.rpm | size : 11M , sha256 : 
d59ccc2e996af78cf0c350ad5d5dd49ee5fa5a2f897c2f21eeb1cb0f7cd33130 , build time : Thu, 04 Jan 2018 01:42:02 UTC
  
linux-devel-4.9.74-1.ph2.x86_64.rpm | size : 11M , sha256 : 
0fc3190176feb58ea63bff2fc9f543718983159706adc738ea7f8e1303ae6da9 , build time : Thu, 04 Jan 2018 01:42:05 UTC
  
linux-sound-4.9.74-1.ph2.x86_64.rpm | size : 260K , sha256 : 
34f32c0d6f16a506e3894eceda2fbddc7e1d8295a3f00c11f61b38949eee0960 , build time : Thu, 04 Jan 2018 01:42:05 UTC
  
linux-drivers-gpu-4.9.74-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
7046b11779cf45dabf0cc48ae8a5fbc5faedab5e815e09f1e2c2166e4180b8b3 , build time : Thu, 04 Jan 2018 01:42:05 UTC
  
linux-esx-docs-4.9.74-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
9534ac905d41d8a711e750f00fd03526992fc147d9523bc6475a26717d59d1d8 , build time : Thu, 04 Jan 2018 01:23:32 UTC
  
linux-esx-4.9.74-1.ph2.x86_64.rpm | size : 7.8M , sha256 : 
2d9e40d7926e91875a145e29e8f8fb05d6b39de0e9584586b30a2d7b7024598e , build time : Thu, 04 Jan 2018 03:33:02 UTC
  
linux-esx-debuginfo-4.9.74-1.ph2.x86_64.rpm | size : 202M , sha256 : 
8a34d86a05dc033dc4a76ce32e709c36acbb8d58b82829ee5f4f19e79934775f , build time : Thu, 04 Jan 2018 01:23:32 UTC
  
curl-debuginfo-7.56.1-2.ph2.x86_64.rpm | size : 36K , sha256 : 
4227d6021abc67cf51da79c6fd45af32f88b99668b3bf6db87f8d0aaad4d1adf , build time : Thu, 04 Jan 2018 00:50:24 UTC
  
curl-devel-7.56.1-2.ph2.x86_64.rpm | size : 644K , sha256 : 
5629dd37ac7d3da132757d71f4697d097ec596f02e10662e8eaca02afe424285 , build time : Thu, 04 Jan 2018 00:50:24 UTC
  
curl-7.56.1-2.ph2.x86_64.rpm | size : 176K , sha256 : 7f577289f9e75c31de0c8c15db889aca779a57342b59f25ab81587596f7b7c0c ,
 build time : Thu, 04 Jan 2018 00:50:24 UTC
  
curl-libs-7.56.1-2.ph2.x86_64.rpm | size : 256K , sha256 : 
2775f1fd65db169e47eb281c0adf39130652f7ec881bf6f9e602457cc7becc20 , build time : Thu, 04 Jan 2018 00:50:24 UTC
