



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-3.0-0270
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2021-07-21
  
Affected Release: 3.0

## Details
  
Updates of ['systemd', 'linux-rt', 'linux-secure', 'linux', 'linux-esx', 'linux-aws'] packages of Photon OS have been 
released.
## Affected Packages

### Important
  
linux-rt - ['[CVE-2021-33909](https://nvd.nist.gov/vuln/detail/CVE-2021-33909)']
  
linux-secure - ['[CVE-2021-33909](https://nvd.nist.gov/vuln/detail/CVE-2021-33909)']
  
linux - ['[CVE-2021-33909](https://nvd.nist.gov/vuln/detail/CVE-2021-33909)']
  
linux-esx - ['[CVE-2021-33909](https://nvd.nist.gov/vuln/detail/CVE-2021-33909)']
  
linux-aws - ['[CVE-2021-33909](https://nvd.nist.gov/vuln/detail/CVE-2021-33909)']

### Moderate
  
systemd - ['[CVE-2021-33910](https://nvd.nist.gov/vuln/detail/CVE-2021-33910)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['systemd', 'linux-rt', 'linux-secure', 'linux', 'linux-esx', 'linux-aws'] after updating, a reboot 
is required for taking effect.
## Updated Packages Information
  
systemd-239-33.ph3.x86_64.rpm | size : 6.6M , sha256 : 975c3e5e7f62916a5a8f2caca6fc0a17211e9420bc83174feb6074d339848cd1 
, build time : Wed, 21 Jul 2021 02:18:49 UTC
  
systemd-devel-239-33.ph3.x86_64.rpm | size : 296K , sha256 : 
763df4943c726a347408dd5b39f8d534233a04b9921843abfc202ecce537c6d7 , build time : Wed, 21 Jul 2021 02:18:49 UTC
  
systemd-lang-239-33.ph3.x86_64.rpm | size : 100K , sha256 : 
1998d9f01943e67c9d8cc3cf6eb4ba55d4d3fbc026a913cbb03cf8e1c1e12e91 , build time : Wed, 21 Jul 2021 02:18:49 UTC
  
linux-rt-4.19.191-4.ph3.x86_64.rpm | size : 22M , sha256 : 
47baa1d0b3c738ee1ac87c7b64a9c28614ea7c65a78edf04f95ca1cac9f60342 , build time : Wed, 21 Jul 2021 03:54:36 UTC
  
linux-rt-devel-4.19.191-4.ph3.x86_64.rpm | size : 13M , sha256 : 
1bfc5e73e7b8bc684e8ef7bfc5d26736ac390b42506b08161017870bac6617d5 , build time : Wed, 21 Jul 2021 02:55:09 UTC
  
linux-rt-docs-4.19.191-4.ph3.x86_64.rpm | size : 8.2M , sha256 : 
95d755b7447f844ff87299ebfa8b398c55e366052bd5426a15a9fe7a92061b88 , build time : Wed, 21 Jul 2021 02:55:09 UTC
  
linux-secure-4.19.191-5.ph3.x86_64.rpm | size : 24M , sha256 : 
e633434f58368b933fd44eb696ddfbfc9250293bb0a1a160966052e62b8c352e , build time : Wed, 21 Jul 2021 03:52:55 UTC
  
linux-secure-devel-4.19.191-5.ph3.x86_64.rpm | size : 13M , sha256 : 
eee2465005f89fae733083bd0644c58adebb95b672e5941a722c3760d00daf3b , build time : Wed, 21 Jul 2021 02:53:25 UTC
  
linux-secure-docs-4.19.191-5.ph3.x86_64.rpm | size : 8.2M , sha256 : 
70885eb1ce38bbf9b218765af46556963aeda5b2be7c6b015f8bad9f739023fc , build time : Wed, 21 Jul 2021 02:53:25 UTC
  
linux-secure-hmacgen-4.19.191-5.ph3.x86_64.rpm | size : 32K , sha256 : 
be7e5e09d69bf6118b4dc89d1ca025b14fac47e3556629ea6605b13c9ffdd399 , build time : Wed, 21 Jul 2021 02:53:25 UTC
  
linux-secure-lkcm-4.19.191-5.ph3.x86_64.rpm | size : 32K , sha256 : 
66628eb15734d50be2c47df752f48e78f039ab0a93ac0bd1776bcee8542960e6 , build time : Wed, 21 Jul 2021 02:53:25 UTC
  
linux-4.19.191-3.ph3.x86_64.rpm | size : 22M , sha256 : 53fe55d8ea740122e9842d7f63ecdaf7a88e95fbb272b96a248c1d3efa08393e
 , build time : Wed, 21 Jul 2021 03:52:45 UTC
  
linux-aws-4.19.191-3.ph3.x86_64.rpm | size : 17M , sha256 : 
838f54fe3f46ae5466b5d4b2b5a8a2f3d607f97d0f5e629c3f5723ca23359aef , build time : Wed, 21 Jul 2021 02:56:07 UTC
  
linux-aws-devel-4.19.191-3.ph3.x86_64.rpm | size : 17M , sha256 : 
cdcb8c2c94c667446520107a6b294128d2be1808b14d1ec8dc62eb38670f2055 , build time : Wed, 21 Jul 2021 02:56:07 UTC
  
linux-aws-docs-4.19.191-3.ph3.x86_64.rpm | size : 8.2M , sha256 : 
af40ba6f1fa52a19e47e125eb1dc35999b91ca8927b837052fa65649cf65fe07 , build time : Wed, 21 Jul 2021 02:56:07 UTC
  
linux-aws-drivers-gpu-4.19.191-3.ph3.x86_64.rpm | size : 1.5M , sha256 : 
bae3d6439a1cd32326c1d763766d0468c0e61d3e776b5e533dbce27a1bd27a43 , build time : Wed, 21 Jul 2021 02:56:07 UTC
  
linux-aws-hmacgen-4.19.191-3.ph3.x86_64.rpm | size : 24K , sha256 : 
42b3f963dfb713143934af8e81239a48ad3a19a2744d94e233076dbb108e51af , build time : Wed, 21 Jul 2021 02:56:07 UTC
  
linux-aws-oprofile-4.19.191-3.ph3.x86_64.rpm | size : 40K , sha256 : 
0fe58df447f678acc3c5b8c02c61e7ac4a691222b1f6f5b795cd42bedbcc7313 , build time : Wed, 21 Jul 2021 02:56:07 UTC
  
linux-aws-sound-4.19.191-3.ph3.x86_64.rpm | size : 248K , sha256 : 
c5dbee9fbccfb558310dc909d3506614d2f9f95d5cd17ef143c8597477f189c1 , build time : Wed, 21 Jul 2021 02:56:07 UTC
  
linux-devel-4.19.191-3.ph3.x86_64.rpm | size : 13M , sha256 : 
660734a42e0b51ca86d751dd39a44f11285a30827440c0ea32f44b8298b41ae7 , build time : Wed, 21 Jul 2021 02:59:16 UTC
  
linux-docs-4.19.191-3.ph3.x86_64.rpm | size : 8.3M , sha256 : 
beea31ce04544f40004dfdf7e71a66074db7690edd32c310203882044fbbc260 , build time : Wed, 21 Jul 2021 02:59:16 UTC
  
linux-drivers-gpu-4.19.191-3.ph3.x86_64.rpm | size : 1.5M , sha256 : 
cdef506808ab99c82bea8881daf89bed96b6513f379ce8b58327832ad3aa43dc , build time : Wed, 21 Jul 2021 02:59:16 UTC
  
linux-drivers-intel-sgx-4.19.191-3.ph3.x86_64.rpm | size : 52K , sha256 : 
9358862734067434112240e74cf2b2f23e7d877f6ba96ef8f90db63aca727705 , build time : Wed, 21 Jul 2021 02:59:16 UTC
  
linux-drivers-sound-4.19.191-3.ph3.x86_64.rpm | size : 544K , sha256 : 
d63e4b74c14c51611830fafa3464dbe956accfbd58f290bc4a65dd09de66e35f , build time : Wed, 21 Jul 2021 02:59:16 UTC
  
linux-esx-4.19.191-5.ph3.x86_64.rpm | size : 11M , sha256 : 
ba14cf7ddef4276c3af7fb79e04d8db59b2f918482c21b051ae09b4163c28958 , build time : Wed, 21 Jul 2021 03:53:55 UTC
  
linux-esx-devel-4.19.191-5.ph3.x86_64.rpm | size : 12M , sha256 : 
a11a1485a0fbf489a02bff35d39e11764d156d33482eb5758cfd031e8e34402c , build time : Wed, 21 Jul 2021 02:51:22 UTC
  
linux-esx-docs-4.19.191-5.ph3.x86_64.rpm | size : 8.3M , sha256 : 
d789c03bb16921d362709120ea8793b1ac191dd519b830b144bc71ab237c9eaf , build time : Wed, 21 Jul 2021 02:51:22 UTC
  
linux-esx-hmacgen-4.19.191-5.ph3.x86_64.rpm | size : 40K , sha256 : 
3950637758caffcc2249ccc5570cf11a0221e86652701c9ac65bf7b9c309c053 , build time : Wed, 21 Jul 2021 02:51:22 UTC
  
linux-hmacgen-4.19.191-3.ph3.x86_64.rpm | size : 44K , sha256 : 
60b745f47b485f52a68831ec013eac90ec929e378ae23ffd3f6d35217ca82fa7 , build time : Wed, 21 Jul 2021 02:59:16 UTC
  
linux-oprofile-4.19.191-3.ph3.x86_64.rpm | size : 56K , sha256 : 
0c008f6c5ef90443fcc2028c96cadac984bede5c8c25f209f6013730a0706c12 , build time : Wed, 21 Jul 2021 02:59:16 UTC
  
linux-python3-perf-4.19.191-3.ph3.x86_64.rpm | size : 164K , sha256 : 
96f1c4d24d1321307c9ff437eafe47c8f0a942de1c8d85f82b6706ab37bd9535 , build time : Wed, 21 Jul 2021 02:59:16 UTC
  
linux-rt-4.19.191-4.ph3.x86_64.rpm | size : 22M , sha256 : 
47baa1d0b3c738ee1ac87c7b64a9c28614ea7c65a78edf04f95ca1cac9f60342 , build time : Wed, 21 Jul 2021 03:54:36 UTC
  
linux-rt-devel-4.19.191-4.ph3.x86_64.rpm | size : 13M , sha256 : 
1bfc5e73e7b8bc684e8ef7bfc5d26736ac390b42506b08161017870bac6617d5 , build time : Wed, 21 Jul 2021 02:55:09 UTC
  
linux-rt-docs-4.19.191-4.ph3.x86_64.rpm | size : 8.2M , sha256 : 
95d755b7447f844ff87299ebfa8b398c55e366052bd5426a15a9fe7a92061b88 , build time : Wed, 21 Jul 2021 02:55:09 UTC
  
linux-secure-4.19.191-5.ph3.x86_64.rpm | size : 24M , sha256 : 
e633434f58368b933fd44eb696ddfbfc9250293bb0a1a160966052e62b8c352e , build time : Wed, 21 Jul 2021 03:52:55 UTC
  
linux-secure-devel-4.19.191-5.ph3.x86_64.rpm | size : 13M , sha256 : 
eee2465005f89fae733083bd0644c58adebb95b672e5941a722c3760d00daf3b , build time : Wed, 21 Jul 2021 02:53:25 UTC
  
linux-secure-docs-4.19.191-5.ph3.x86_64.rpm | size : 8.2M , sha256 : 
70885eb1ce38bbf9b218765af46556963aeda5b2be7c6b015f8bad9f739023fc , build time : Wed, 21 Jul 2021 02:53:25 UTC
  
linux-secure-hmacgen-4.19.191-5.ph3.x86_64.rpm | size : 32K , sha256 : 
be7e5e09d69bf6118b4dc89d1ca025b14fac47e3556629ea6605b13c9ffdd399 , build time : Wed, 21 Jul 2021 02:53:25 UTC
  
linux-secure-lkcm-4.19.191-5.ph3.x86_64.rpm | size : 32K , sha256 : 
66628eb15734d50be2c47df752f48e78f039ab0a93ac0bd1776bcee8542960e6 , build time : Wed, 21 Jul 2021 02:53:25 UTC
  
linux-tools-4.19.191-3.ph3.x86_64.rpm | size : 9.8M , sha256 : 
4ff67e3f7aef30fa1713ad39da0e7fd4ea2c20d5b57497dc8f8c72028b40819c , build time : Wed, 21 Jul 2021 02:59:16 UTC
  
linux-esx-4.19.191-5.ph3.x86_64.rpm | size : 11M , sha256 : 
ba14cf7ddef4276c3af7fb79e04d8db59b2f918482c21b051ae09b4163c28958 , build time : Wed, 21 Jul 2021 03:53:55 UTC
  
linux-esx-devel-4.19.191-5.ph3.x86_64.rpm | size : 12M , sha256 : 
a11a1485a0fbf489a02bff35d39e11764d156d33482eb5758cfd031e8e34402c , build time : Wed, 21 Jul 2021 02:51:22 UTC
  
linux-esx-docs-4.19.191-5.ph3.x86_64.rpm | size : 8.3M , sha256 : 
d789c03bb16921d362709120ea8793b1ac191dd519b830b144bc71ab237c9eaf , build time : Wed, 21 Jul 2021 02:51:22 UTC
  
linux-esx-hmacgen-4.19.191-5.ph3.x86_64.rpm | size : 40K , sha256 : 
3950637758caffcc2249ccc5570cf11a0221e86652701c9ac65bf7b9c309c053 , build time : Wed, 21 Jul 2021 02:51:22 UTC
  
linux-aws-4.19.191-3.ph3.x86_64.rpm | size : 17M , sha256 : 
838f54fe3f46ae5466b5d4b2b5a8a2f3d607f97d0f5e629c3f5723ca23359aef , build time : Wed, 21 Jul 2021 02:56:07 UTC
  
linux-aws-devel-4.19.191-3.ph3.x86_64.rpm | size : 17M , sha256 : 
cdcb8c2c94c667446520107a6b294128d2be1808b14d1ec8dc62eb38670f2055 , build time : Wed, 21 Jul 2021 02:56:07 UTC
  
linux-aws-docs-4.19.191-3.ph3.x86_64.rpm | size : 8.2M , sha256 : 
af40ba6f1fa52a19e47e125eb1dc35999b91ca8927b837052fa65649cf65fe07 , build time : Wed, 21 Jul 2021 02:56:07 UTC
  
linux-aws-drivers-gpu-4.19.191-3.ph3.x86_64.rpm | size : 1.5M , sha256 : 
bae3d6439a1cd32326c1d763766d0468c0e61d3e776b5e533dbce27a1bd27a43 , build time : Wed, 21 Jul 2021 02:56:07 UTC
  
linux-aws-hmacgen-4.19.191-3.ph3.x86_64.rpm | size : 24K , sha256 : 
42b3f963dfb713143934af8e81239a48ad3a19a2744d94e233076dbb108e51af , build time : Wed, 21 Jul 2021 02:56:07 UTC
  
linux-aws-oprofile-4.19.191-3.ph3.x86_64.rpm | size : 40K , sha256 : 
0fe58df447f678acc3c5b8c02c61e7ac4a691222b1f6f5b795cd42bedbcc7313 , build time : Wed, 21 Jul 2021 02:56:07 UTC
  
linux-aws-sound-4.19.191-3.ph3.x86_64.rpm | size : 248K , sha256 : 
c5dbee9fbccfb558310dc909d3506614d2f9f95d5cd17ef143c8597477f189c1 , build time : Wed, 21 Jul 2021 02:56:07 UTC
