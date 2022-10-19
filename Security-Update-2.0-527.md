



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2022-0527
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2022-10-15
  
Affected Release: 2.0

## Details
  
Updates of ['paramiko', 'linux', 'linux-aws'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2022-34918](https://nvd.nist.gov/vuln/detail/CVE-2022-34918)']
  
linux-aws - ['[CVE-2022-34918](https://nvd.nist.gov/vuln/detail/CVE-2022-34918)']

### Moderate
  
paramiko - ['[CVE-2022-24302](https://nvd.nist.gov/vuln/detail/CVE-2022-24302)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-aws'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
paramiko-2.1.5-3.ph2.noarch.rpm | size : 360K , sha256 : 
daf096552e8d34e1de59bbe4c6a35e0c51fb151329841a0ec54d3c24acadc576 , build time : Sat, 15 Oct 2022 03:05:11 UTC
  
linux-aws-4.9.326-5.ph2.x86_64.rpm | size : 16M , sha256 : 
a8009c73079db75af0f17bd02de57cedb6e659c614eb05edc9fc9044bcc138fb , build time : Sat, 15 Oct 2022 03:33:01 UTC
  
linux-aws-drivers-gpu-4.9.326-5.ph2.x86_64.rpm | size : 1.4M , sha256 : 
69ce5f8ec2cd85e50dcd59e07af6b589af4285fc0c973bb8dfa237bb83ce53e8 , build time : Sat, 15 Oct 2022 03:33:01 UTC
  
linux-secure-4.9.326-5.ph2.x86_64.rpm | size : 22M , sha256 : 
8bea280421faac13e792fc717adaa4f1af7dc4a59ed455822878262488477dd9 , build time : Sat, 15 Oct 2022 04:10:22 UTC
  
linux-docs-4.9.326-5.ph2.x86_64.rpm | size : 7.4M , sha256 : 
81e6377c62e05a3c4fb10a77b587563f326a6411f1c6cb94a2ecf5eaec766295 , build time : Sat, 15 Oct 2022 03:34:50 UTC
  
linux-devel-4.9.326-5.ph2.x86_64.rpm | size : 12M , sha256 : 
4f1eeb24a9978b0a86e52a83343511b690fb7bea15737a0b3ef85629a8874080 , build time : Sat, 15 Oct 2022 03:34:50 UTC
  
linux-secure-docs-4.9.326-5.ph2.x86_64.rpm | size : 7.5M , sha256 : 
22b2c5a13df42de2cf61903ce8a8f26ac3491715aef651ca34ecbd8de586e473 , build time : Sat, 15 Oct 2022 03:32:14 UTC
  
linux-aws-devel-4.9.326-5.ph2.x86_64.rpm | size : 12M , sha256 : 
b82c375af0dd0dc4c64d9866994d41db3e41c6ae45b2dc3a67842c028d677392 , build time : Sat, 15 Oct 2022 03:33:01 UTC
  
linux-oprofile-4.9.326-5.ph2.x86_64.rpm | size : 56K , sha256 : 
6b86e5645d19a4203b06adfdeeed272c099f777652d3918df26216945aeb6541 , build time : Sat, 15 Oct 2022 03:34:50 UTC
  
linux-aws-docs-4.9.326-5.ph2.x86_64.rpm | size : 7.4M , sha256 : 
3501b6579cc9603e773162aa9eafdb804a06cfdb0d0574dbebba34e72fa68060 , build time : Sat, 15 Oct 2022 03:33:01 UTC
  
linux-drivers-gpu-4.9.326-5.ph2.x86_64.rpm | size : 1.4M , sha256 : 
ea6abc30450a3ffe5edbc8a228be66cabd2ad2340a3f81b2dfcc993363018f01 , build time : Sat, 15 Oct 2022 03:34:50 UTC
  
linux-aws-sound-4.9.326-5.ph2.x86_64.rpm | size : 252K , sha256 : 
d8f1287c63866af0c2c8cf206bd9d05e56f1e463cb637af1f5644cddb585ec64 , build time : Sat, 15 Oct 2022 03:33:01 UTC
  
linux-4.9.326-5.ph2.x86_64.rpm | size : 19M , sha256 : 1adbc5b986bccd911007c8438c804bc05ba17d399f793d70deb3a8e5ef62dfba 
, build time : Sat, 15 Oct 2022 04:10:23 UTC
  
linux-secure-devel-4.9.326-5.ph2.x86_64.rpm | size : 12M , sha256 : 
ec1a885a89c5605c3463050541a938df484c2ff043f14e94031cf0c8a91d6010 , build time : Sat, 15 Oct 2022 03:32:14 UTC
  
linux-esx-4.9.326-5.ph2.x86_64.rpm | size : 8.5M , sha256 : 
bbe7d2b2b6407c0ce7b188f240ea3066a844789f81f4f1183dc1fcdb5b8676fb , build time : Sat, 15 Oct 2022 04:10:28 UTC
  
linux-sound-4.9.326-5.ph2.x86_64.rpm | size : 260K , sha256 : 
43f98a92b487c5005e26ae6b51b06b4758b261b68b94ff5436a6de3ba59a4708 , build time : Sat, 15 Oct 2022 03:34:50 UTC
  
linux-aws-oprofile-4.9.326-5.ph2.x86_64.rpm | size : 44K , sha256 : 
d80e692f6f253df312669933911c6d9e42d7ded776727178c47064ddfae11263 , build time : Sat, 15 Oct 2022 03:33:01 UTC
  
linux-esx-devel-4.9.326-5.ph2.x86_64.rpm | size : 11M , sha256 : 
0ea91b813cdb0385a447043c1a6fcf0864c517c8ca5ab02c020a67454485b1c8 , build time : Sat, 15 Oct 2022 03:29:24 UTC
  
linux-esx-docs-4.9.326-5.ph2.x86_64.rpm | size : 7.4M , sha256 : 
f9fdaaa1274eee7982ddaab15fe127b754287e327a0994b8d4a9a55b910f5718 , build time : Sat, 15 Oct 2022 03:29:24 UTC
  
linux-secure-lkcm-4.9.326-5.ph2.x86_64.rpm | size : 36K , sha256 : 
bdf499c280fb9b2bc292254c3e3e9e2b8d09138278dce460bc4478fd1dba39ac , build time : Sat, 15 Oct 2022 03:32:14 UTC
  
linux-tools-4.9.326-5.ph2.x86_64.rpm | size : 8.5M , sha256 : 
4740c896a5493af681e41c708474ac796d620bd356222f6f3b80a659f95b3b90 , build time : Sat, 15 Oct 2022 03:34:50 UTC
  
linux-aws-4.9.326-5.ph2.x86_64.rpm | size : 16M , sha256 : 
a8009c73079db75af0f17bd02de57cedb6e659c614eb05edc9fc9044bcc138fb , build time : Sat, 15 Oct 2022 03:33:01 UTC
  
linux-aws-sound-4.9.326-5.ph2.x86_64.rpm | size : 252K , sha256 : 
d8f1287c63866af0c2c8cf206bd9d05e56f1e463cb637af1f5644cddb585ec64 , build time : Sat, 15 Oct 2022 03:33:01 UTC
  
linux-aws-devel-4.9.326-5.ph2.x86_64.rpm | size : 12M , sha256 : 
b82c375af0dd0dc4c64d9866994d41db3e41c6ae45b2dc3a67842c028d677392 , build time : Sat, 15 Oct 2022 03:33:01 UTC
  
linux-aws-oprofile-4.9.326-5.ph2.x86_64.rpm | size : 44K , sha256 : 
d80e692f6f253df312669933911c6d9e42d7ded776727178c47064ddfae11263 , build time : Sat, 15 Oct 2022 03:33:01 UTC
  
linux-aws-drivers-gpu-4.9.326-5.ph2.x86_64.rpm | size : 1.4M , sha256 : 
69ce5f8ec2cd85e50dcd59e07af6b589af4285fc0c973bb8dfa237bb83ce53e8 , build time : Sat, 15 Oct 2022 03:33:01 UTC
  
linux-aws-docs-4.9.326-5.ph2.x86_64.rpm | size : 7.4M , sha256 : 
3501b6579cc9603e773162aa9eafdb804a06cfdb0d0574dbebba34e72fa68060 , build time : Sat, 15 Oct 2022 03:33:01 UTC
