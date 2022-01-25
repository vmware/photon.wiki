



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2018-0076
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2018-07-27
  
Affected Release: 2.0

## Details
  
Updates of ['linux-aws', 'linux-secure', 'vim', 'linux-esx', 'linux', 'blktrace', 'systemd'] packages of Photon OS have 
been released.
## Affected Packages

### Important
  
linux-aws - ['[CVE-2018-10878](https://nvd.nist.gov/vuln/detail/CVE-2018-10878)', 
'[CVE-2018-16276](https://nvd.nist.gov/vuln/detail/CVE-2018-16276)', 
'[CVE-2018-18559](https://nvd.nist.gov/vuln/detail/CVE-2018-18559)', 
'[CVE-2018-13405](https://nvd.nist.gov/vuln/detail/CVE-2018-13405)', 
'[CVE-2018-13406](https://nvd.nist.gov/vuln/detail/CVE-2018-13406)']
  
linux-secure - ['[CVE-2018-10878](https://nvd.nist.gov/vuln/detail/CVE-2018-10878)', 
'[CVE-2018-16276](https://nvd.nist.gov/vuln/detail/CVE-2018-16276)', 
'[CVE-2018-18559](https://nvd.nist.gov/vuln/detail/CVE-2018-18559)', 
'[CVE-2018-13405](https://nvd.nist.gov/vuln/detail/CVE-2018-13405)', 
'[CVE-2018-13406](https://nvd.nist.gov/vuln/detail/CVE-2018-13406)']
  
linux-esx - ['[CVE-2018-10878](https://nvd.nist.gov/vuln/detail/CVE-2018-10878)', 
'[CVE-2018-16276](https://nvd.nist.gov/vuln/detail/CVE-2018-16276)', 
'[CVE-2018-18559](https://nvd.nist.gov/vuln/detail/CVE-2018-18559)', 
'[CVE-2018-13405](https://nvd.nist.gov/vuln/detail/CVE-2018-13405)', 
'[CVE-2018-13406](https://nvd.nist.gov/vuln/detail/CVE-2018-13406)']
  
linux - ['[CVE-2018-10878](https://nvd.nist.gov/vuln/detail/CVE-2018-10878)', 
'[CVE-2018-16276](https://nvd.nist.gov/vuln/detail/CVE-2018-16276)', 
'[CVE-2018-13405](https://nvd.nist.gov/vuln/detail/CVE-2018-13405)', 
'[CVE-2018-13406](https://nvd.nist.gov/vuln/detail/CVE-2018-13406)']

### Moderate
  
linux-aws - ['[CVE-2018-10877](https://nvd.nist.gov/vuln/detail/CVE-2018-10877)', 
'[CVE-2018-10881](https://nvd.nist.gov/vuln/detail/CVE-2018-10881)']
  
linux-secure - ['[CVE-2018-10877](https://nvd.nist.gov/vuln/detail/CVE-2018-10877)', 
'[CVE-2018-10881](https://nvd.nist.gov/vuln/detail/CVE-2018-10881)']
  
vim - ['[CVE-2017-1000382](https://nvd.nist.gov/vuln/detail/CVE-2017-1000382)']
  
linux-esx - ['[CVE-2018-10877](https://nvd.nist.gov/vuln/detail/CVE-2018-10877)', 
'[CVE-2018-10881](https://nvd.nist.gov/vuln/detail/CVE-2018-10881)']
  
linux - ['[CVE-2018-10877](https://nvd.nist.gov/vuln/detail/CVE-2018-10877)', 
'[CVE-2018-10881](https://nvd.nist.gov/vuln/detail/CVE-2018-10881)']
  
blktrace - ['[CVE-2018-10689](https://nvd.nist.gov/vuln/detail/CVE-2018-10689)']
  
systemd - ['[CVE-2018-1049](https://nvd.nist.gov/vuln/detail/CVE-2018-1049)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-aws', 'linux-secure', 'linux-esx', 'linux', 'systemd'] after updating, a reboot is required 
for taking effect.
## Updated Packages Information
  
linux-aws-docs-4.9.114-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
048f46621bb69bc7f4a47067919e94773f28338ba058fd24b9ed5aec3edbd96f , build time : Wed, 25 Jul 2018 23:47:25 UTC
  
linux-aws-devel-4.9.114-1.ph2.x86_64.rpm | size : 11M , sha256 : 
3873da13971319f23928720fc5396597cfac1f750212172aebe13548ac625dd4 , build time : Wed, 25 Jul 2018 23:47:25 UTC
  
linux-aws-tools-4.9.114-1.ph2.x86_64.rpm | size : 8.2M , sha256 : 
c77088973b2291a73eaf6c2233bec1c0ef0b70874ad4c4911da05a166bc8ed4a , build time : Wed, 25 Jul 2018 23:47:25 UTC
  
linux-aws-sound-4.9.114-1.ph2.x86_64.rpm | size : 260K , sha256 : 
94ee14ddd12f1705ec9f0f2145576fa212c2a48fe8e3453cf99465067f974cba , build time : Wed, 25 Jul 2018 23:47:25 UTC
  
linux-aws-oprofile-4.9.114-1.ph2.x86_64.rpm | size : 36K , sha256 : 
d62eccbaa6131ad758fbfbf4f281dde118a1fe28cc65891f8add79473ff8e571 , build time : Wed, 25 Jul 2018 23:47:25 UTC
  
linux-aws-drivers-gpu-4.9.114-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
b6ba69fd1473a8ea0a9ca55299e00b4b1c58231bf40c7e1db9709b47e40a5e9b , build time : Wed, 25 Jul 2018 23:47:25 UTC
  
linux-aws-debuginfo-4.9.114-1.ph2.x86_64.rpm | size : 469M , sha256 : 
1aadbcecb5b1cce22c88a9093b334bf398cee72ac6d8dc7e403069448baaee01 , build time : Wed, 25 Jul 2018 23:47:25 UTC
  
linux-aws-4.9.114-1.ph2.x86_64.rpm | size : 17M , sha256 : 
e3bb13fbc99e60237924995ec47af2c69f910432377b0c10fc8cf6ba9288c0dd , build time : Wed, 25 Jul 2018 23:47:25 UTC
  
linux-aws-docs-4.9.114-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
048f46621bb69bc7f4a47067919e94773f28338ba058fd24b9ed5aec3edbd96f , build time : Wed, 25 Jul 2018 23:47:25 UTC
  
linux-aws-devel-4.9.114-1.ph2.x86_64.rpm | size : 11M , sha256 : 
3873da13971319f23928720fc5396597cfac1f750212172aebe13548ac625dd4 , build time : Wed, 25 Jul 2018 23:47:25 UTC
  
linux-aws-tools-4.9.114-1.ph2.x86_64.rpm | size : 8.2M , sha256 : 
c77088973b2291a73eaf6c2233bec1c0ef0b70874ad4c4911da05a166bc8ed4a , build time : Wed, 25 Jul 2018 23:47:25 UTC
  
linux-aws-sound-4.9.114-1.ph2.x86_64.rpm | size : 260K , sha256 : 
94ee14ddd12f1705ec9f0f2145576fa212c2a48fe8e3453cf99465067f974cba , build time : Wed, 25 Jul 2018 23:47:25 UTC
  
linux-aws-oprofile-4.9.114-1.ph2.x86_64.rpm | size : 36K , sha256 : 
d62eccbaa6131ad758fbfbf4f281dde118a1fe28cc65891f8add79473ff8e571 , build time : Wed, 25 Jul 2018 23:47:25 UTC
  
linux-aws-drivers-gpu-4.9.114-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
b6ba69fd1473a8ea0a9ca55299e00b4b1c58231bf40c7e1db9709b47e40a5e9b , build time : Wed, 25 Jul 2018 23:47:25 UTC
  
linux-aws-debuginfo-4.9.114-1.ph2.x86_64.rpm | size : 469M , sha256 : 
1aadbcecb5b1cce22c88a9093b334bf398cee72ac6d8dc7e403069448baaee01 , build time : Wed, 25 Jul 2018 23:47:25 UTC
  
linux-aws-4.9.114-1.ph2.x86_64.rpm | size : 17M , sha256 : 
e3bb13fbc99e60237924995ec47af2c69f910432377b0c10fc8cf6ba9288c0dd , build time : Wed, 25 Jul 2018 23:47:25 UTC
  
linux-secure-docs-4.9.114-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
eec8b8a5ebd509841ba60095fc426aab43807be73fcb027d2dd7830695e6d1ef , build time : Wed, 25 Jul 2018 23:39:28 UTC
  
linux-secure-debuginfo-4.9.114-1.ph2.x86_64.rpm | size : 180M , sha256 : 
5d565f5bbe68a02278f1c2457283d1dfe95ec31c2017d3f92379f68d0018812f , build time : Wed, 25 Jul 2018 23:39:28 UTC
  
linux-secure-4.9.114-1.ph2.x86_64.rpm | size : 21M , sha256 : 
9e2b0493d91421bde8504b4af330526b64c7642511c18073011711d52c99cbb3 , build time : Thu, 26 Jul 2018 01:27:07 UTC
  
linux-secure-lkcm-4.9.114-1.ph2.x86_64.rpm | size : 24K , sha256 : 
6a9a74915f8f799368a7d5dd39a56d7f39758e86b041c66a2cc0d4acfb3a8b79 , build time : Wed, 25 Jul 2018 23:39:28 UTC
  
linux-secure-devel-4.9.114-1.ph2.x86_64.rpm | size : 11M , sha256 : 
508c6c6e7b5a24158a28c51b19ba01ea74d8a0b99d9df4c9dac6f7e5ef8553c4 , build time : Wed, 25 Jul 2018 23:39:28 UTC
  
linux-secure-docs-4.9.114-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
eec8b8a5ebd509841ba60095fc426aab43807be73fcb027d2dd7830695e6d1ef , build time : Wed, 25 Jul 2018 23:39:28 UTC
  
linux-secure-debuginfo-4.9.114-1.ph2.x86_64.rpm | size : 180M , sha256 : 
5d565f5bbe68a02278f1c2457283d1dfe95ec31c2017d3f92379f68d0018812f , build time : Wed, 25 Jul 2018 23:39:28 UTC
  
linux-secure-4.9.114-1.ph2.x86_64.rpm | size : 21M , sha256 : 
9e2b0493d91421bde8504b4af330526b64c7642511c18073011711d52c99cbb3 , build time : Thu, 26 Jul 2018 01:27:07 UTC
  
linux-secure-lkcm-4.9.114-1.ph2.x86_64.rpm | size : 24K , sha256 : 
6a9a74915f8f799368a7d5dd39a56d7f39758e86b041c66a2cc0d4acfb3a8b79 , build time : Wed, 25 Jul 2018 23:39:28 UTC
  
linux-secure-devel-4.9.114-1.ph2.x86_64.rpm | size : 11M , sha256 : 
508c6c6e7b5a24158a28c51b19ba01ea74d8a0b99d9df4c9dac6f7e5ef8553c4 , build time : Wed, 25 Jul 2018 23:39:28 UTC
  
vim-extra-8.0.0533-5.ph2.x86_64.rpm | size : 9.0M , sha256 : 
5ea28debb09ea323f80b9dc5dbbf1b4ad6c7558a180f270bd7e1ee12e82d4d92 , build time : Wed, 25 Jul 2018 22:30:58 UTC
  
vim-8.0.0533-5.ph2.x86_64.rpm | size : 1.2M , sha256 : e24a6a916920fbc44aeef8be1d1c700de2e206a14dfe9d6e3ee6788517eca9a5 
, build time : Wed, 25 Jul 2018 22:30:58 UTC
  
linux-esx-4.9.114-1.ph2.x86_64.rpm | size : 8.8M , sha256 : 
9deb78f962469abfdc0830baccf8ea5a5b7ac2a3a0137f155e6338297c8800be , build time : Thu, 26 Jul 2018 01:26:43 UTC
  
linux-esx-debuginfo-4.9.114-1.ph2.x86_64.rpm | size : 204M , sha256 : 
9ad83ce8afc484b1bf23af6bc3dfa7de1de42df7a4ade35dc312d4f4f273589f , build time : Wed, 25 Jul 2018 23:25:36 UTC
  
linux-esx-docs-4.9.114-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
d73e76cb61245f7d0c8a01bb0f592d5644d4ffdc7545d7ddefa02df6dada5de7 , build time : Wed, 25 Jul 2018 23:25:36 UTC
  
linux-esx-devel-4.9.114-1.ph2.x86_64.rpm | size : 11M , sha256 : 
a291fa1cf98a8f36b6a2049958a84e4bdba77903af5831a05fb84631a25684bd , build time : Wed, 25 Jul 2018 23:25:36 UTC
  
linux-esx-4.9.114-1.ph2.x86_64.rpm | size : 8.8M , sha256 : 
9deb78f962469abfdc0830baccf8ea5a5b7ac2a3a0137f155e6338297c8800be , build time : Thu, 26 Jul 2018 01:26:43 UTC
  
linux-esx-debuginfo-4.9.114-1.ph2.x86_64.rpm | size : 204M , sha256 : 
9ad83ce8afc484b1bf23af6bc3dfa7de1de42df7a4ade35dc312d4f4f273589f , build time : Wed, 25 Jul 2018 23:25:36 UTC
  
linux-esx-docs-4.9.114-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
d73e76cb61245f7d0c8a01bb0f592d5644d4ffdc7545d7ddefa02df6dada5de7 , build time : Wed, 25 Jul 2018 23:25:36 UTC
  
linux-esx-devel-4.9.114-1.ph2.x86_64.rpm | size : 11M , sha256 : 
a291fa1cf98a8f36b6a2049958a84e4bdba77903af5831a05fb84631a25684bd , build time : Wed, 25 Jul 2018 23:25:36 UTC
  
linux-aws-docs-4.9.114-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
048f46621bb69bc7f4a47067919e94773f28338ba058fd24b9ed5aec3edbd96f , build time : Wed, 25 Jul 2018 23:47:25 UTC
  
linux-secure-docs-4.9.114-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
eec8b8a5ebd509841ba60095fc426aab43807be73fcb027d2dd7830695e6d1ef , build time : Wed, 25 Jul 2018 23:39:28 UTC
  
linux-aws-oprofile-4.9.114-1.ph2.x86_64.rpm | size : 36K , sha256 : 
d62eccbaa6131ad758fbfbf4f281dde118a1fe28cc65891f8add79473ff8e571 , build time : Wed, 25 Jul 2018 23:47:25 UTC
  
linux-esx-devel-4.9.114-1.ph2.x86_64.rpm | size : 11M , sha256 : 
a291fa1cf98a8f36b6a2049958a84e4bdba77903af5831a05fb84631a25684bd , build time : Wed, 25 Jul 2018 23:25:36 UTC
  
linux-aws-drivers-gpu-4.9.114-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
b6ba69fd1473a8ea0a9ca55299e00b4b1c58231bf40c7e1db9709b47e40a5e9b , build time : Wed, 25 Jul 2018 23:47:25 UTC
  
linux-devel-4.9.114-1.ph2.x86_64.rpm | size : 11M , sha256 : 
99d119c4211bc30eedd4a6f48af20b3f4bde393a9d527068fed31c5e9a431c78 , build time : Wed, 25 Jul 2018 23:55:01 UTC
  
linux-secure-4.9.114-1.ph2.x86_64.rpm | size : 21M , sha256 : 
9e2b0493d91421bde8504b4af330526b64c7642511c18073011711d52c99cbb3 , build time : Thu, 26 Jul 2018 01:27:07 UTC
  
linux-esx-debuginfo-4.9.114-1.ph2.x86_64.rpm | size : 204M , sha256 : 
9ad83ce8afc484b1bf23af6bc3dfa7de1de42df7a4ade35dc312d4f4f273589f , build time : Wed, 25 Jul 2018 23:25:36 UTC
  
linux-secure-lkcm-4.9.114-1.ph2.x86_64.rpm | size : 24K , sha256 : 
6a9a74915f8f799368a7d5dd39a56d7f39758e86b041c66a2cc0d4acfb3a8b79 , build time : Wed, 25 Jul 2018 23:39:28 UTC
  
linux-esx-docs-4.9.114-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
d73e76cb61245f7d0c8a01bb0f592d5644d4ffdc7545d7ddefa02df6dada5de7 , build time : Wed, 25 Jul 2018 23:25:36 UTC
  
linux-aws-debuginfo-4.9.114-1.ph2.x86_64.rpm | size : 469M , sha256 : 
1aadbcecb5b1cce22c88a9093b334bf398cee72ac6d8dc7e403069448baaee01 , build time : Wed, 25 Jul 2018 23:47:25 UTC
  
linux-debuginfo-4.9.114-1.ph2.x86_64.rpm | size : 458M , sha256 : 
cc1e4b9315e3a0f390f1c73535b87c00d8a6bca2084263af5b18a6cce611f1aa , build time : Wed, 25 Jul 2018 23:55:01 UTC
  
linux-aws-tools-4.9.114-1.ph2.x86_64.rpm | size : 8.2M , sha256 : 
c77088973b2291a73eaf6c2233bec1c0ef0b70874ad4c4911da05a166bc8ed4a , build time : Wed, 25 Jul 2018 23:47:25 UTC
  
linux-docs-4.9.114-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
57958042ce05c83d09b35c10b2b09de0c3d9444fb1c13cb4b65167b4cd7e1ac1 , build time : Wed, 25 Jul 2018 23:55:01 UTC
  
linux-secure-debuginfo-4.9.114-1.ph2.x86_64.rpm | size : 180M , sha256 : 
5d565f5bbe68a02278f1c2457283d1dfe95ec31c2017d3f92379f68d0018812f , build time : Wed, 25 Jul 2018 23:39:28 UTC
  
linux-aws-4.9.114-1.ph2.x86_64.rpm | size : 17M , sha256 : 
e3bb13fbc99e60237924995ec47af2c69f910432377b0c10fc8cf6ba9288c0dd , build time : Wed, 25 Jul 2018 23:47:25 UTC
  
linux-esx-4.9.114-1.ph2.x86_64.rpm | size : 8.8M , sha256 : 
9deb78f962469abfdc0830baccf8ea5a5b7ac2a3a0137f155e6338297c8800be , build time : Thu, 26 Jul 2018 01:26:43 UTC
  
linux-aws-sound-4.9.114-1.ph2.x86_64.rpm | size : 260K , sha256 : 
94ee14ddd12f1705ec9f0f2145576fa212c2a48fe8e3453cf99465067f974cba , build time : Wed, 25 Jul 2018 23:47:25 UTC
  
linux-aws-devel-4.9.114-1.ph2.x86_64.rpm | size : 11M , sha256 : 
3873da13971319f23928720fc5396597cfac1f750212172aebe13548ac625dd4 , build time : Wed, 25 Jul 2018 23:47:25 UTC
  
linux-tools-4.9.114-1.ph2.x86_64.rpm | size : 8.2M , sha256 : 
c7102186c00942014bbf80f6cfc3fbe5d8a8f77762c2402c7bb6972ffe4e7e48 , build time : Wed, 25 Jul 2018 23:55:01 UTC
  
linux-drivers-gpu-4.9.114-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
d26a1dc7edb9af5fb3ef9c2bf7076f2c7e48d2bc185a6e14edd2900daf63d096 , build time : Wed, 25 Jul 2018 23:55:01 UTC
  
linux-oprofile-4.9.114-1.ph2.x86_64.rpm | size : 44K , sha256 : 
dfd758f8181294e9129c8b980608081a949db43cf41c711cbca42265faf6579d , build time : Wed, 25 Jul 2018 23:55:01 UTC
  
linux-sound-4.9.114-1.ph2.x86_64.rpm | size : 268K , sha256 : 
fed3af89e04116f09d706ce5bcf3367d23f7fc31ce439a7389f1735eb9b6dd72 , build time : Wed, 25 Jul 2018 23:55:01 UTC
  
linux-4.9.114-1.ph2.x86_64.rpm | size : 19M , sha256 : 0538823e6408a33210614246a7226cc1fdde910984270c04dad19c814838436a 
, build time : Thu, 26 Jul 2018 01:26:21 UTC
  
linux-secure-devel-4.9.114-1.ph2.x86_64.rpm | size : 11M , sha256 : 
508c6c6e7b5a24158a28c51b19ba01ea74d8a0b99d9df4c9dac6f7e5ef8553c4 , build time : Wed, 25 Jul 2018 23:39:28 UTC
  
linux-api-headers-4.9.114-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
edfd0f45bb19f1f7ad91d55c6d7162fc719f547a381c5ac92da6fc6212df8321 , build time : Wed, 25 Jul 2018 22:16:02 UTC
  
linux-aws-docs-4.9.114-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
048f46621bb69bc7f4a47067919e94773f28338ba058fd24b9ed5aec3edbd96f , build time : Wed, 25 Jul 2018 23:47:25 UTC
  
linux-secure-docs-4.9.114-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
eec8b8a5ebd509841ba60095fc426aab43807be73fcb027d2dd7830695e6d1ef , build time : Wed, 25 Jul 2018 23:39:28 UTC
  
linux-aws-oprofile-4.9.114-1.ph2.x86_64.rpm | size : 36K , sha256 : 
d62eccbaa6131ad758fbfbf4f281dde118a1fe28cc65891f8add79473ff8e571 , build time : Wed, 25 Jul 2018 23:47:25 UTC
  
linux-esx-devel-4.9.114-1.ph2.x86_64.rpm | size : 11M , sha256 : 
a291fa1cf98a8f36b6a2049958a84e4bdba77903af5831a05fb84631a25684bd , build time : Wed, 25 Jul 2018 23:25:36 UTC
  
linux-aws-drivers-gpu-4.9.114-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
b6ba69fd1473a8ea0a9ca55299e00b4b1c58231bf40c7e1db9709b47e40a5e9b , build time : Wed, 25 Jul 2018 23:47:25 UTC
  
linux-devel-4.9.114-1.ph2.x86_64.rpm | size : 11M , sha256 : 
99d119c4211bc30eedd4a6f48af20b3f4bde393a9d527068fed31c5e9a431c78 , build time : Wed, 25 Jul 2018 23:55:01 UTC
  
linux-secure-4.9.114-1.ph2.x86_64.rpm | size : 21M , sha256 : 
9e2b0493d91421bde8504b4af330526b64c7642511c18073011711d52c99cbb3 , build time : Thu, 26 Jul 2018 01:27:07 UTC
  
linux-esx-debuginfo-4.9.114-1.ph2.x86_64.rpm | size : 204M , sha256 : 
9ad83ce8afc484b1bf23af6bc3dfa7de1de42df7a4ade35dc312d4f4f273589f , build time : Wed, 25 Jul 2018 23:25:36 UTC
  
linux-secure-lkcm-4.9.114-1.ph2.x86_64.rpm | size : 24K , sha256 : 
6a9a74915f8f799368a7d5dd39a56d7f39758e86b041c66a2cc0d4acfb3a8b79 , build time : Wed, 25 Jul 2018 23:39:28 UTC
  
linux-esx-docs-4.9.114-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
d73e76cb61245f7d0c8a01bb0f592d5644d4ffdc7545d7ddefa02df6dada5de7 , build time : Wed, 25 Jul 2018 23:25:36 UTC
  
linux-aws-debuginfo-4.9.114-1.ph2.x86_64.rpm | size : 469M , sha256 : 
1aadbcecb5b1cce22c88a9093b334bf398cee72ac6d8dc7e403069448baaee01 , build time : Wed, 25 Jul 2018 23:47:25 UTC
  
linux-debuginfo-4.9.114-1.ph2.x86_64.rpm | size : 458M , sha256 : 
cc1e4b9315e3a0f390f1c73535b87c00d8a6bca2084263af5b18a6cce611f1aa , build time : Wed, 25 Jul 2018 23:55:01 UTC
  
linux-aws-tools-4.9.114-1.ph2.x86_64.rpm | size : 8.2M , sha256 : 
c77088973b2291a73eaf6c2233bec1c0ef0b70874ad4c4911da05a166bc8ed4a , build time : Wed, 25 Jul 2018 23:47:25 UTC
  
linux-docs-4.9.114-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
57958042ce05c83d09b35c10b2b09de0c3d9444fb1c13cb4b65167b4cd7e1ac1 , build time : Wed, 25 Jul 2018 23:55:01 UTC
  
linux-secure-debuginfo-4.9.114-1.ph2.x86_64.rpm | size : 180M , sha256 : 
5d565f5bbe68a02278f1c2457283d1dfe95ec31c2017d3f92379f68d0018812f , build time : Wed, 25 Jul 2018 23:39:28 UTC
  
linux-aws-4.9.114-1.ph2.x86_64.rpm | size : 17M , sha256 : 
e3bb13fbc99e60237924995ec47af2c69f910432377b0c10fc8cf6ba9288c0dd , build time : Wed, 25 Jul 2018 23:47:25 UTC
  
linux-esx-4.9.114-1.ph2.x86_64.rpm | size : 8.8M , sha256 : 
9deb78f962469abfdc0830baccf8ea5a5b7ac2a3a0137f155e6338297c8800be , build time : Thu, 26 Jul 2018 01:26:43 UTC
  
linux-aws-sound-4.9.114-1.ph2.x86_64.rpm | size : 260K , sha256 : 
94ee14ddd12f1705ec9f0f2145576fa212c2a48fe8e3453cf99465067f974cba , build time : Wed, 25 Jul 2018 23:47:25 UTC
  
linux-aws-devel-4.9.114-1.ph2.x86_64.rpm | size : 11M , sha256 : 
3873da13971319f23928720fc5396597cfac1f750212172aebe13548ac625dd4 , build time : Wed, 25 Jul 2018 23:47:25 UTC
  
linux-tools-4.9.114-1.ph2.x86_64.rpm | size : 8.2M , sha256 : 
c7102186c00942014bbf80f6cfc3fbe5d8a8f77762c2402c7bb6972ffe4e7e48 , build time : Wed, 25 Jul 2018 23:55:01 UTC
  
linux-drivers-gpu-4.9.114-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
d26a1dc7edb9af5fb3ef9c2bf7076f2c7e48d2bc185a6e14edd2900daf63d096 , build time : Wed, 25 Jul 2018 23:55:01 UTC
  
linux-oprofile-4.9.114-1.ph2.x86_64.rpm | size : 44K , sha256 : 
dfd758f8181294e9129c8b980608081a949db43cf41c711cbca42265faf6579d , build time : Wed, 25 Jul 2018 23:55:01 UTC
  
linux-sound-4.9.114-1.ph2.x86_64.rpm | size : 268K , sha256 : 
fed3af89e04116f09d706ce5bcf3367d23f7fc31ce439a7389f1735eb9b6dd72 , build time : Wed, 25 Jul 2018 23:55:01 UTC
  
linux-4.9.114-1.ph2.x86_64.rpm | size : 19M , sha256 : 0538823e6408a33210614246a7226cc1fdde910984270c04dad19c814838436a 
, build time : Thu, 26 Jul 2018 01:26:21 UTC
  
linux-secure-devel-4.9.114-1.ph2.x86_64.rpm | size : 11M , sha256 : 
508c6c6e7b5a24158a28c51b19ba01ea74d8a0b99d9df4c9dac6f7e5ef8553c4 , build time : Wed, 25 Jul 2018 23:39:28 UTC
  
linux-api-headers-4.9.114-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
edfd0f45bb19f1f7ad91d55c6d7162fc719f547a381c5ac92da6fc6212df8321 , build time : Wed, 25 Jul 2018 22:16:02 UTC
  
blktrace-1.1.0-3.ph2.x86_64.rpm | size : 188K , sha256 : 
464e2808ccd30bc9056ff3f1f0855a245057ce9445a9e0bb7b6baa4428b2d6b8 , build time : Wed, 25 Jul 2018 22:22:33 UTC
  
blktrace-debuginfo-1.1.0-3.ph2.x86_64.rpm | size : 464K , sha256 : 
d69abe668075e8f2b02f0f6495e0e3a823945cc09a2abfc23264ae566f8522ea , build time : Wed, 25 Jul 2018 22:22:33 UTC
  
systemd-devel-233-15.ph2.x86_64.rpm | size : 252K , sha256 : 
056d42900e9af5d1d4b5bcaea033881fa5c47d2e8b1d94e51c24e557f5ae5533 , build time : Wed, 25 Jul 2018 22:39:48 UTC
  
systemd-lang-233-15.ph2.x86_64.rpm | size : 80K , sha256 : 
a5f80b4b806e80312182d987d21fa05d684ae4a8f7ba700be02e5400a1a0c7d4 , build time : Wed, 25 Jul 2018 22:39:48 UTC
  
systemd-debuginfo-233-15.ph2.x86_64.rpm | size : 23M , sha256 : 
e3afcd0f4bf8af2dcd8bbddcb9aafc3dcce0246ad5d7b2506dc85eeda0cf1142 , build time : Wed, 25 Jul 2018 22:39:48 UTC
  
systemd-233-15.ph2.x86_64.rpm | size : 6.0M , sha256 : d11a1721929ac13227c14bfed2bcd1b9c9d6217cf2fd63f12b532774e25859ee 
, build time : Wed, 25 Jul 2018 22:39:48 UTC
