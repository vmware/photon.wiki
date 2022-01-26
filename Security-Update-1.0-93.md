



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2017-0093
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2017-12-18
  
Affected Release: 1.0

## Details
  
Updates of ['libvirt', 'linux', 'subversion', 'ncurses', 'apr', 'linux-esx', 'krb5'] packages of Photon OS have been 
released.
## Affected Packages

### Critical
  
krb5 - ['[CVE-2017-15088](https://nvd.nist.gov/vuln/detail/CVE-2017-15088)']

### Important
  
libvirt - ['[CVE-2017-1000256](https://nvd.nist.gov/vuln/detail/CVE-2017-1000256)']
  
linux - ['[CVE-2017-16939](https://nvd.nist.gov/vuln/detail/CVE-2017-16939)', 
'[CVE-2017-1000405](https://nvd.nist.gov/vuln/detail/CVE-2017-1000405)']
  
ncurses - ['[CVE-2017-16879](https://nvd.nist.gov/vuln/detail/CVE-2017-16879)']
  
apr - ['[CVE-2017-12613](https://nvd.nist.gov/vuln/detail/CVE-2017-12613)']
  
linux-esx - ['[CVE-2017-16939](https://nvd.nist.gov/vuln/detail/CVE-2017-16939)', 
'[CVE-2017-1000405](https://nvd.nist.gov/vuln/detail/CVE-2017-1000405)']

### Moderate
  
linux - ['[CVE-2017-18208](https://nvd.nist.gov/vuln/detail/CVE-2017-18208)']
  
subversion - ['[CVE-2016-8734](https://nvd.nist.gov/vuln/detail/CVE-2016-8734)']
  
ncurses - ['[CVE-2017-11113](https://nvd.nist.gov/vuln/detail/CVE-2017-11113)', 
'[CVE-2017-11112](https://nvd.nist.gov/vuln/detail/CVE-2017-11112)']
  
linux-esx - ['[CVE-2017-18208](https://nvd.nist.gov/vuln/detail/CVE-2017-18208)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
libvirt-docs-3.2.0-3.ph1.x86_64.rpm | size : 6.3M , sha256 : 
d982d5e96d676bd4d67db29918206728c7ddc83e7a2b0779d0a5242efb9e26f0 , build time : Sat, 16 Dec 2017 04:12:42 UTC
  
libvirt-debuginfo-3.2.0-3.ph1.x86_64.rpm | size : 17M , sha256 : 
3068768a9aac5dc44dbd0ad9a4fccbaf0c0164ffd3d2ce6041519c320b68fd52 , build time : Sat, 16 Dec 2017 04:12:42 UTC
  
libvirt-3.2.0-3.ph1.x86_64.rpm | size : 5.3M , sha256 : 0c0a6a80db4ac834952e91d974dbcb0c95e206f0ab054382f2b2960cae6c928a
 , build time : Sat, 16 Dec 2017 04:12:42 UTC
  
libvirt-devel-3.2.0-3.ph1.x86_64.rpm | size : 68K , sha256 : 
5dfb7aa7937580d0ff197a622123c2e78df98db0317bd42171dc633b0d11df2b , build time : Sat, 16 Dec 2017 04:12:42 UTC
  
linux-esx-debuginfo-4.4.104-1.ph1.x86_64.rpm | size : 159M , sha256 : 
e40135c9ebbde58db101a3fb52b2316a78ce4ec7408ca4492716884ad13fa03d , build time : Sat, 16 Dec 2017 04:21:42 UTC
  
linux-4.4.104-1.ph1.x86_64.rpm | size : 18M , sha256 : cab61eccd677e198824c372f063a2d1b3e74ea4403ceeea528d236e265455bfd 
, build time : Sat, 16 Dec 2017 04:26:16 UTC
  
linux-tools-4.4.104-1.ph1.x86_64.rpm | size : 764K , sha256 : 
84307b33ed29879c908b1ac8ac1870511774c5e1b24d3809059876e35222c0f3 , build time : Sat, 16 Dec 2017 04:26:16 UTC
  
linux-esx-devel-4.4.104-1.ph1.x86_64.rpm | size : 9.7M , sha256 : 
5f24a2cc23aa4f5ec6d1bcedcd9113913963590567ad8e668dacb5b630b2a116 , build time : Sat, 16 Dec 2017 04:21:42 UTC
  
linux-esx-4.4.104-1.ph1.x86_64.rpm | size : 7.5M , sha256 : 
53d2f09397e4c0b312ae15081fb3cb050111d4a6ac3b60d667fe815d5ea7d43a , build time : Sat, 16 Dec 2017 04:21:42 UTC
  
linux-dev-4.4.104-1.ph1.x86_64.rpm | size : 10M , sha256 : 
6ba569c177117c4fca8efc89b223d93431cd2dc0daf0863bf68e1f96dd6121f3 , build time : Sat, 16 Dec 2017 04:26:16 UTC
  
linux-sound-4.4.104-1.ph1.x86_64.rpm | size : 256K , sha256 : 
041811b73c661630ee98092623fdfe17140eadd663438c296c66e0d63d78b52e , build time : Sat, 16 Dec 2017 04:26:16 UTC
  
linux-drivers-gpu-4.4.104-1.ph1.x86_64.rpm | size : 1.4M , sha256 : 
b2b52fa23b39cd123ee55e96b17d9bc2cf3c53265113be716a5ab25802b700ab , build time : Sat, 16 Dec 2017 04:26:16 UTC
  
linux-esx-docs-4.4.104-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
8c4aa89e7590926b0febe0f970b7255e518dedae5f403f34b2946d8cc4c23ee9 , build time : Sat, 16 Dec 2017 04:21:42 UTC
  
linux-api-headers-4.4.104-1.ph1.noarch.rpm | size : 1.1M , sha256 : 
a3fb0abfc8a75c99d32ac5c9f87ffece4a01969a64c5032c150ad2b3a1fdd9a4 , build time : Sat, 16 Dec 2017 03:52:18 UTC
  
linux-docs-4.4.104-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
3f143adaaa28cc29b15944c7ae6bd9f8683a90dd65bf00fc6838999a429b91d8 , build time : Sat, 16 Dec 2017 04:26:16 UTC
  
linux-debuginfo-4.4.104-1.ph1.x86_64.rpm | size : 350M , sha256 : 
ce5f88ee68264478fbf5137060b83beb5438a59d3e4aab6c81780af3e082ebed , build time : Sat, 16 Dec 2017 04:26:16 UTC
  
linux-oprofile-4.4.104-1.ph1.x86_64.rpm | size : 40K , sha256 : 
f55b3dfa8b83dad94bb48098289d4291d4944cee4a16b33b23d5037c22df71b1 , build time : Sat, 16 Dec 2017 04:26:16 UTC
  
linux-esx-debuginfo-4.4.104-1.ph1.x86_64.rpm | size : 159M , sha256 : 
e40135c9ebbde58db101a3fb52b2316a78ce4ec7408ca4492716884ad13fa03d , build time : Sat, 16 Dec 2017 04:21:42 UTC
  
linux-4.4.104-1.ph1.x86_64.rpm | size : 18M , sha256 : cab61eccd677e198824c372f063a2d1b3e74ea4403ceeea528d236e265455bfd 
, build time : Sat, 16 Dec 2017 04:26:16 UTC
  
linux-tools-4.4.104-1.ph1.x86_64.rpm | size : 764K , sha256 : 
84307b33ed29879c908b1ac8ac1870511774c5e1b24d3809059876e35222c0f3 , build time : Sat, 16 Dec 2017 04:26:16 UTC
  
linux-esx-devel-4.4.104-1.ph1.x86_64.rpm | size : 9.7M , sha256 : 
5f24a2cc23aa4f5ec6d1bcedcd9113913963590567ad8e668dacb5b630b2a116 , build time : Sat, 16 Dec 2017 04:21:42 UTC
  
linux-esx-4.4.104-1.ph1.x86_64.rpm | size : 7.5M , sha256 : 
53d2f09397e4c0b312ae15081fb3cb050111d4a6ac3b60d667fe815d5ea7d43a , build time : Sat, 16 Dec 2017 04:21:42 UTC
  
linux-dev-4.4.104-1.ph1.x86_64.rpm | size : 10M , sha256 : 
6ba569c177117c4fca8efc89b223d93431cd2dc0daf0863bf68e1f96dd6121f3 , build time : Sat, 16 Dec 2017 04:26:16 UTC
  
linux-sound-4.4.104-1.ph1.x86_64.rpm | size : 256K , sha256 : 
041811b73c661630ee98092623fdfe17140eadd663438c296c66e0d63d78b52e , build time : Sat, 16 Dec 2017 04:26:16 UTC
  
linux-drivers-gpu-4.4.104-1.ph1.x86_64.rpm | size : 1.4M , sha256 : 
b2b52fa23b39cd123ee55e96b17d9bc2cf3c53265113be716a5ab25802b700ab , build time : Sat, 16 Dec 2017 04:26:16 UTC
  
linux-esx-docs-4.4.104-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
8c4aa89e7590926b0febe0f970b7255e518dedae5f403f34b2946d8cc4c23ee9 , build time : Sat, 16 Dec 2017 04:21:42 UTC
  
linux-api-headers-4.4.104-1.ph1.noarch.rpm | size : 1.1M , sha256 : 
a3fb0abfc8a75c99d32ac5c9f87ffece4a01969a64c5032c150ad2b3a1fdd9a4 , build time : Sat, 16 Dec 2017 03:52:18 UTC
  
linux-docs-4.4.104-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
3f143adaaa28cc29b15944c7ae6bd9f8683a90dd65bf00fc6838999a429b91d8 , build time : Sat, 16 Dec 2017 04:26:16 UTC
  
linux-debuginfo-4.4.104-1.ph1.x86_64.rpm | size : 350M , sha256 : 
ce5f88ee68264478fbf5137060b83beb5438a59d3e4aab6c81780af3e082ebed , build time : Sat, 16 Dec 2017 04:26:16 UTC
  
linux-oprofile-4.4.104-1.ph1.x86_64.rpm | size : 40K , sha256 : 
f55b3dfa8b83dad94bb48098289d4291d4944cee4a16b33b23d5037c22df71b1 , build time : Sat, 16 Dec 2017 04:26:16 UTC
  
subversion-debuginfo-1.9.4-4.ph1.x86_64.rpm | size : 7.4M , sha256 : 
06e861881eb7a90e10514f8478d58f48bb9b5b618d2e4b6d46e1eb3f4ec405a0 , build time : Sat, 16 Dec 2017 04:06:17 UTC
  
subversion-devel-1.9.4-4.ph1.x86_64.rpm | size : 352K , sha256 : 
0261761867b02e55e07c9ae251e91be0df706d53c43b515ee04b6b7ee63d1af3 , build time : Sat, 16 Dec 2017 04:06:17 UTC
  
subversion-1.9.4-4.ph1.x86_64.rpm | size : 2.7M , sha256 : 
9878418fbf6d04f3426822934151f97c5464d50b6832cb7cadcd6cc64e7e888d , build time : Sat, 16 Dec 2017 04:06:17 UTC
  
ncurses-devel-6.0-8.ph1.x86_64.rpm | size : 408K , sha256 : 
2972ca49fb741f243e6275f3742a7349802e242acdf25ea4ca5ffe0af7bb7c23 , build time : Sat, 16 Dec 2017 03:54:02 UTC
  
ncurses-debuginfo-6.0-8.ph1.x86_64.rpm | size : 72K , sha256 : 
a01253371b62279899f48093d08e339e82c3d5188b0679b181e7e1df8d81769e , build time : Sat, 16 Dec 2017 03:54:02 UTC
  
ncurses-6.0-8.ph1.x86_64.rpm | size : 2.1M , sha256 : 6ea5f00803d2145f998cd8ca673485e0b1b3bb4d5bb410859d18834b3480d376 ,
 build time : Sat, 16 Dec 2017 03:54:02 UTC
  
ncurses-compat-6.0-8.ph1.x86_64.rpm | size : 244K , sha256 : 
8805c35106fc1846259ce23abc001d1b8125f868436f9f4c1fc1e4738b82aa48 , build time : Sat, 16 Dec 2017 03:54:02 UTC
  
ncurses-devel-6.0-8.ph1.x86_64.rpm | size : 408K , sha256 : 
2972ca49fb741f243e6275f3742a7349802e242acdf25ea4ca5ffe0af7bb7c23 , build time : Sat, 16 Dec 2017 03:54:02 UTC
  
ncurses-debuginfo-6.0-8.ph1.x86_64.rpm | size : 72K , sha256 : 
a01253371b62279899f48093d08e339e82c3d5188b0679b181e7e1df8d81769e , build time : Sat, 16 Dec 2017 03:54:02 UTC
  
ncurses-6.0-8.ph1.x86_64.rpm | size : 2.1M , sha256 : 6ea5f00803d2145f998cd8ca673485e0b1b3bb4d5bb410859d18834b3480d376 ,
 build time : Sat, 16 Dec 2017 03:54:02 UTC
  
ncurses-compat-6.0-8.ph1.x86_64.rpm | size : 244K , sha256 : 
8805c35106fc1846259ce23abc001d1b8125f868436f9f4c1fc1e4738b82aa48 , build time : Sat, 16 Dec 2017 03:54:02 UTC
  
apr-devel-1.5.2-7.ph1.x86_64.rpm | size : 220K , sha256 : 
372f0f2f12812e17c96f1e524fb546908bde9faa76a7e2265ee3c41a78f58424 , build time : Sat, 16 Dec 2017 03:55:35 UTC
  
apr-1.5.2-7.ph1.x86_64.rpm | size : 192K , sha256 : d11e472ef0a0ef2202ccc38062700566e3a56c19fc77661a45945265b5a47339 , 
build time : Sat, 16 Dec 2017 03:55:35 UTC
  
apr-debuginfo-1.5.2-7.ph1.x86_64.rpm | size : 516K , sha256 : 
01157760be3a823452f02ff360f26af09ff0eb4be25eee6967ecf029b1371452 , build time : Sat, 16 Dec 2017 03:55:35 UTC
  
linux-esx-debuginfo-4.4.104-1.ph1.x86_64.rpm | size : 159M , sha256 : 
e40135c9ebbde58db101a3fb52b2316a78ce4ec7408ca4492716884ad13fa03d , build time : Sat, 16 Dec 2017 04:21:42 UTC
  
linux-esx-4.4.104-1.ph1.x86_64.rpm | size : 7.5M , sha256 : 
53d2f09397e4c0b312ae15081fb3cb050111d4a6ac3b60d667fe815d5ea7d43a , build time : Sat, 16 Dec 2017 04:21:42 UTC
  
linux-esx-docs-4.4.104-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
8c4aa89e7590926b0febe0f970b7255e518dedae5f403f34b2946d8cc4c23ee9 , build time : Sat, 16 Dec 2017 04:21:42 UTC
  
linux-esx-devel-4.4.104-1.ph1.x86_64.rpm | size : 9.7M , sha256 : 
5f24a2cc23aa4f5ec6d1bcedcd9113913963590567ad8e668dacb5b630b2a116 , build time : Sat, 16 Dec 2017 04:21:42 UTC
  
linux-esx-debuginfo-4.4.104-1.ph1.x86_64.rpm | size : 159M , sha256 : 
e40135c9ebbde58db101a3fb52b2316a78ce4ec7408ca4492716884ad13fa03d , build time : Sat, 16 Dec 2017 04:21:42 UTC
  
linux-esx-4.4.104-1.ph1.x86_64.rpm | size : 7.5M , sha256 : 
53d2f09397e4c0b312ae15081fb3cb050111d4a6ac3b60d667fe815d5ea7d43a , build time : Sat, 16 Dec 2017 04:21:42 UTC
  
linux-esx-docs-4.4.104-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
8c4aa89e7590926b0febe0f970b7255e518dedae5f403f34b2946d8cc4c23ee9 , build time : Sat, 16 Dec 2017 04:21:42 UTC
  
linux-esx-devel-4.4.104-1.ph1.x86_64.rpm | size : 9.7M , sha256 : 
5f24a2cc23aa4f5ec6d1bcedcd9113913963590567ad8e668dacb5b630b2a116 , build time : Sat, 16 Dec 2017 04:21:42 UTC
  
krb5-1.16-1.ph1.x86_64.rpm | size : 1.6M , sha256 : 50edef4bcfb5f8d0a20077af47cfb7e47c09eb8b70d37ce7b258adb0259c8620 , 
build time : Sat, 16 Dec 2017 03:58:36 UTC
  
krb5-debuginfo-1.16-1.ph1.x86_64.rpm | size : 4.7M , sha256 : 
a4f19e0fcd7cfc44bf4d45c212eb7b337d1cd80105378ac8b405be6f53b0f50d , build time : Sat, 16 Dec 2017 03:58:36 UTC
