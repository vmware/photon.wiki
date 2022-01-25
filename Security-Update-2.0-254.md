



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2020-0254
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2020-06-18
  
Affected Release: 2.0

## Details
  
Updates of ['linux-aws', 'expat', 'linux-secure', 'nghttp2', 'perl', 'linux-esx', 'linux', 'libjpeg-turbo'] packages of 
Photon OS have been released.
## Affected Packages

### Important
  
expat - ['[CVE-2019-15903](https://nvd.nist.gov/vuln/detail/CVE-2019-15903)']
  
nghttp2 - ['[CVE-2020-11080](https://nvd.nist.gov/vuln/detail/CVE-2020-11080)']
  
perl - ['[CVE-2020-10543](https://nvd.nist.gov/vuln/detail/CVE-2020-10543)', 
'[CVE-2020-10878](https://nvd.nist.gov/vuln/detail/CVE-2020-10878)', 
'[CVE-2020-12723](https://nvd.nist.gov/vuln/detail/CVE-2020-12723)']
  
libjpeg-turbo - ['[CVE-2020-13790](https://nvd.nist.gov/vuln/detail/CVE-2020-13790)']

### Moderate
  
linux-aws - ['[CVE-2019-19462](https://nvd.nist.gov/vuln/detail/CVE-2019-19462)', 
'[CVE-2020-10732](https://nvd.nist.gov/vuln/detail/CVE-2020-10732)']
  
linux-secure - ['[CVE-2019-19462](https://nvd.nist.gov/vuln/detail/CVE-2019-19462)', 
'[CVE-2020-10732](https://nvd.nist.gov/vuln/detail/CVE-2020-10732)']
  
linux-esx - ['[CVE-2019-19462](https://nvd.nist.gov/vuln/detail/CVE-2019-19462)', 
'[CVE-2020-10732](https://nvd.nist.gov/vuln/detail/CVE-2020-10732)']
  
linux - ['[CVE-2019-19462](https://nvd.nist.gov/vuln/detail/CVE-2019-19462)', 
'[CVE-2020-10732](https://nvd.nist.gov/vuln/detail/CVE-2020-10732)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-aws', 'linux-secure', 'linux-esx', 'linux'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
linux-aws-docs-4.9.226-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
d99750e1ec857b5f4fef3120e4fa179b0445e155461163dc1cef77151cf54071 , build time : Thu, 18 Jun 2020 03:27:06 UTC
  
linux-aws-oprofile-4.9.226-1.ph2.x86_64.rpm | size : 40K , sha256 : 
15de754d847a536ee052d08b56c672ec4470e1423d15f23d0598271ffae0bd2f , build time : Thu, 18 Jun 2020 03:27:06 UTC
  
linux-aws-sound-4.9.226-1.ph2.x86_64.rpm | size : 268K , sha256 : 
7750e5d6d22dcebd0d5f9508c45ba80688775bbee357548557c69d9bb70b9e53 , build time : Thu, 18 Jun 2020 03:27:06 UTC
  
linux-aws-drivers-gpu-4.9.226-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
7769daac730a77d331d7b3a05dc786ae2be7320f1153388ca870421f29835d8e , build time : Thu, 18 Jun 2020 03:27:06 UTC
  
linux-aws-4.9.226-1.ph2.x86_64.rpm | size : 17M , sha256 : 
145edee3be2977a7f7d1bb11fa96aacce31e61867b79d8864d2bd41bafa2efa9 , build time : Thu, 18 Jun 2020 03:27:06 UTC
  
linux-aws-devel-4.9.226-1.ph2.x86_64.rpm | size : 11M , sha256 : 
2d30486e800b4507752c79a9683dea10c6b0e9d8da511388b388c4d5ea4c011a , build time : Thu, 18 Jun 2020 03:27:06 UTC
  
expat-libs-2.2.9-1.ph2.x86_64.rpm | size : 76K , sha256 : 
ca277fa6a37d95a27317f1c66d44e25a20b87e75eb96e381672bc736df583c87 , build time : Thu, 18 Jun 2020 02:49:32 UTC
  
expat-2.2.9-1.ph2.x86_64.rpm | size : 36K , sha256 : a2c2211912cbefa21026d26856fa58b3d1d5de9d8db388c8f3446efe7d302b92 , 
build time : Thu, 18 Jun 2020 02:49:32 UTC
  
expat-devel-2.2.9-1.ph2.x86_64.rpm | size : 24K , sha256 : 
7aad76ef1c948aa4375feb58801edb4d76896620ebabf8c6f8f92fab4256f723 , build time : Thu, 18 Jun 2020 02:49:32 UTC
  
linux-secure-docs-4.9.226-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
83bc4e9a49456fee9f2d989a37fe6b776156097cf4b659960e9c76af0ea383a1 , build time : Thu, 18 Jun 2020 03:23:55 UTC
  
linux-secure-4.9.226-1.ph2.x86_64.rpm | size : 22M , sha256 : 
a14116d3b6ddc6011da58dcc95c313dc54a83a9f5122d948f751d42c109f827a , build time : Thu, 18 Jun 2020 04:22:12 UTC
  
linux-secure-lkcm-4.9.226-1.ph2.x86_64.rpm | size : 28K , sha256 : 
b53bc32758a0c6a5c4bdcb8dd23daa8a801b80c607c5fa3d27e4fd01a63070e3 , build time : Thu, 18 Jun 2020 03:23:55 UTC
  
linux-secure-devel-4.9.226-1.ph2.x86_64.rpm | size : 11M , sha256 : 
9834395e2910744f27e42f24c59bbbf8fe6fc7eefe451fec743b4a2bbddc69f6 , build time : Thu, 18 Jun 2020 03:23:55 UTC
  
nghttp2-1.41.0-1.ph2.x86_64.rpm | size : 136K , sha256 : 
b6e3e2d0bcc55c3cc3dcdf2a00d5e58aa4fdf493ad743dc865df3473239bd7af , build time : Thu, 18 Jun 2020 02:58:52 UTC
  
nghttp2-devel-1.41.0-1.ph2.x86_64.rpm | size : 44K , sha256 : 
ff87b8717ff4094153e2e9216dd5fcd03cace2c39bf8fa47654a0f61b11045fb , build time : Thu, 18 Jun 2020 02:58:52 UTC
  
perl-5.24.1-10.ph2.x86_64.rpm | size : 18M , sha256 : 54d2583e047d7b1852e45b1ff24a71e3a7c88e5378c3d62d0929c7f6f1757bdd ,
 build time : Thu, 18 Jun 2020 02:52:21 UTC
  
linux-esx-devel-4.9.226-1.ph2.x86_64.rpm | size : 11M , sha256 : 
cc9f30a174bbc157c871ff23b4e7868882efab66a015009edc2957ac1de168c3 , build time : Thu, 18 Jun 2020 03:23:58 UTC
  
linux-esx-4.9.226-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
481976aaae2a0126d97819dd3e0e82340ecaf25050b47b341ac516d304d4e579 , build time : Thu, 18 Jun 2020 04:21:40 UTC
  
linux-esx-docs-4.9.226-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
9c72c2b5450b96e63dd36f14eda1d4c6b6ad09745361d8495ab105c771f28c91 , build time : Thu, 18 Jun 2020 03:23:58 UTC
  
linux-devel-4.9.226-1.ph2.x86_64.rpm | size : 11M , sha256 : 
d9953fa60d866378e88f42604d1d7483b9ef7a8b1c2dcc3035942684c83ee22e , build time : Thu, 18 Jun 2020 03:28:04 UTC
  
linux-secure-docs-4.9.226-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
83bc4e9a49456fee9f2d989a37fe6b776156097cf4b659960e9c76af0ea383a1 , build time : Thu, 18 Jun 2020 03:23:55 UTC
  
linux-drivers-gpu-4.9.226-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
a7177d96741fa89d05e3e784823c3b5905d6cf1db3fc58c6e89ebd61786e7f9a , build time : Thu, 18 Jun 2020 03:28:04 UTC
  
linux-aws-devel-4.9.226-1.ph2.x86_64.rpm | size : 11M , sha256 : 
2d30486e800b4507752c79a9683dea10c6b0e9d8da511388b388c4d5ea4c011a , build time : Thu, 18 Jun 2020 03:27:06 UTC
  
linux-sound-4.9.226-1.ph2.x86_64.rpm | size : 272K , sha256 : 
68134abf8743ac07929e09117c4ff147ac8140b87ff1c89f2735f1d7211e4e83 , build time : Thu, 18 Jun 2020 03:28:04 UTC
  
linux-oprofile-4.9.226-1.ph2.x86_64.rpm | size : 52K , sha256 : 
f97664a70602cc5eafa88012a3f41e1506d113f14a3910f696e6ca4129aa45cf , build time : Thu, 18 Jun 2020 03:28:04 UTC
  
linux-aws-docs-4.9.226-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
d99750e1ec857b5f4fef3120e4fa179b0445e155461163dc1cef77151cf54071 , build time : Thu, 18 Jun 2020 03:27:06 UTC
  
linux-tools-4.9.226-1.ph2.x86_64.rpm | size : 8.3M , sha256 : 
8b021cd255155910a695dfb0c090d3fdd6cf73bf63622c0bcf32c60dd9a0a43e , build time : Thu, 18 Jun 2020 03:28:04 UTC
  
linux-secure-4.9.226-1.ph2.x86_64.rpm | size : 22M , sha256 : 
a14116d3b6ddc6011da58dcc95c313dc54a83a9f5122d948f751d42c109f827a , build time : Thu, 18 Jun 2020 04:22:12 UTC
  
linux-esx-docs-4.9.226-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
9c72c2b5450b96e63dd36f14eda1d4c6b6ad09745361d8495ab105c771f28c91 , build time : Thu, 18 Jun 2020 03:23:58 UTC
  
linux-aws-4.9.226-1.ph2.x86_64.rpm | size : 17M , sha256 : 
145edee3be2977a7f7d1bb11fa96aacce31e61867b79d8864d2bd41bafa2efa9 , build time : Thu, 18 Jun 2020 03:27:06 UTC
  
linux-esx-4.9.226-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
481976aaae2a0126d97819dd3e0e82340ecaf25050b47b341ac516d304d4e579 , build time : Thu, 18 Jun 2020 04:21:40 UTC
  
linux-secure-devel-4.9.226-1.ph2.x86_64.rpm | size : 11M , sha256 : 
9834395e2910744f27e42f24c59bbbf8fe6fc7eefe451fec743b4a2bbddc69f6 , build time : Thu, 18 Jun 2020 03:23:55 UTC
  
linux-aws-oprofile-4.9.226-1.ph2.x86_64.rpm | size : 40K , sha256 : 
15de754d847a536ee052d08b56c672ec4470e1423d15f23d0598271ffae0bd2f , build time : Thu, 18 Jun 2020 03:27:06 UTC
  
linux-aws-drivers-gpu-4.9.226-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
7769daac730a77d331d7b3a05dc786ae2be7320f1153388ca870421f29835d8e , build time : Thu, 18 Jun 2020 03:27:06 UTC
  
linux-esx-devel-4.9.226-1.ph2.x86_64.rpm | size : 11M , sha256 : 
cc9f30a174bbc157c871ff23b4e7868882efab66a015009edc2957ac1de168c3 , build time : Thu, 18 Jun 2020 03:23:58 UTC
  
linux-api-headers-4.9.226-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
032c88e95d7f6106fd14e39cd33ba921e977c9d12bb3fe079a4b0e7bf27bcc0d , build time : Thu, 18 Jun 2020 02:47:27 UTC
  
linux-docs-4.9.226-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
bd5f9eb952dae0b6a8be5850c00aa950737ec92cf464ead2a6c9639894f3929d , build time : Thu, 18 Jun 2020 03:28:04 UTC
  
linux-4.9.226-1.ph2.x86_64.rpm | size : 20M , sha256 : 4879cfcaa61a10c9cf711144bf71539504da7f748bf879d274438c32fa9b61b0 
, build time : Thu, 18 Jun 2020 04:21:42 UTC
  
linux-aws-sound-4.9.226-1.ph2.x86_64.rpm | size : 268K , sha256 : 
7750e5d6d22dcebd0d5f9508c45ba80688775bbee357548557c69d9bb70b9e53 , build time : Thu, 18 Jun 2020 03:27:06 UTC
  
linux-secure-lkcm-4.9.226-1.ph2.x86_64.rpm | size : 28K , sha256 : 
b53bc32758a0c6a5c4bdcb8dd23daa8a801b80c607c5fa3d27e4fd01a63070e3 , build time : Thu, 18 Jun 2020 03:23:55 UTC
  
libjpeg-turbo-2.0.0-3.ph2.x86_64.rpm | size : 648K , sha256 : 
c7b57549bc2143cc14ee7fc685bbf5f2c0d90b823722c3fc63c771306ef4f769 , build time : Thu, 18 Jun 2020 02:58:16 UTC
  
libjpeg-turbo-devel-2.0.0-3.ph2.x86_64.rpm | size : 44K , sha256 : 
6736270483b0b52226111e1e58d47d21447342240b87df12f09283a2e3803849 , build time : Thu, 18 Jun 2020 02:58:16 UTC
