



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2019-3.0-0028
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate', 'Low']
  
Issue date      : 2019-09-06
  
Affected Release: 3.0

## Details
  
Updates of ['linux-esx', 'linux', 'tcpdump', 'go', 'linux-secure', 'linux-aws'] packages of Photon OS have been 
released.
## Affected Packages

### Critical
  
go - ['[CVE-2019-14809](https://nvd.nist.gov/vuln/detail/CVE-2019-14809)']

### Important
  
linux-esx - ['[CVE-2019-15538](https://nvd.nist.gov/vuln/detail/CVE-2019-15538)']
  
linux - ['[CVE-2019-15538](https://nvd.nist.gov/vuln/detail/CVE-2019-15538)']
  
linux-secure - ['[CVE-2019-15538](https://nvd.nist.gov/vuln/detail/CVE-2019-15538)']
  
linux-aws - ['[CVE-2019-15538](https://nvd.nist.gov/vuln/detail/CVE-2019-15538)']

### Moderate
  
linux-esx - ['[CVE-2019-19527](https://nvd.nist.gov/vuln/detail/CVE-2019-19527)', 
'[CVE-2019-15118](https://nvd.nist.gov/vuln/detail/CVE-2019-15118)']
  
linux - ['[CVE-2019-19527](https://nvd.nist.gov/vuln/detail/CVE-2019-19527)', 
'[CVE-2019-15118](https://nvd.nist.gov/vuln/detail/CVE-2019-15118)']
  
linux-secure - ['[CVE-2019-19527](https://nvd.nist.gov/vuln/detail/CVE-2019-19527)', 
'[CVE-2019-15118](https://nvd.nist.gov/vuln/detail/CVE-2019-15118)']
  
linux-aws - ['[CVE-2019-19527](https://nvd.nist.gov/vuln/detail/CVE-2019-19527)', 
'[CVE-2019-15118](https://nvd.nist.gov/vuln/detail/CVE-2019-15118)']

### Low
  
tcpdump - ['[CVE-2019-1010220](https://nvd.nist.gov/vuln/detail/CVE-2019-1010220)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-esx', 'linux', 'linux-secure', 'linux-aws'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
linux-esx-4.19.69-1.ph3.x86_64.rpm | size : 9.7M , sha256 : 
f31f812137b43543d3a9680c66184307bf29d9cc4050ee561baf72630ecce54a , build time : Fri, 06 Sep 2019 02:33:10 UTC
  
linux-esx-debuginfo-4.19.69-1.ph3.x86_64.rpm | size : 246M , sha256 : 
5aef9a9074063c00bc90e3028d67e377d8ff46ea205e74bfa1cfeee312c681f9 , build time : Thu, 05 Sep 2019 23:54:59 UTC
  
linux-esx-devel-4.19.69-1.ph3.x86_64.rpm | size : 12M , sha256 : 
1ed3381c77d87ccdcb7a6b5be7269e329a9156696a0a2ab741c714fc3627483c , build time : Thu, 05 Sep 2019 23:54:59 UTC
  
linux-esx-docs-4.19.69-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
19ab08092cab369396f6f89191908e3d0941b60bf4e571a964186fbdcf2ed82e , build time : Thu, 05 Sep 2019 23:54:59 UTC
  
linux-esx-4.19.69-1.ph3.x86_64.rpm | size : 9.7M , sha256 : 
f31f812137b43543d3a9680c66184307bf29d9cc4050ee561baf72630ecce54a , build time : Fri, 06 Sep 2019 02:33:10 UTC
  
linux-esx-debuginfo-4.19.69-1.ph3.x86_64.rpm | size : 246M , sha256 : 
5aef9a9074063c00bc90e3028d67e377d8ff46ea205e74bfa1cfeee312c681f9 , build time : Thu, 05 Sep 2019 23:54:59 UTC
  
linux-esx-devel-4.19.69-1.ph3.x86_64.rpm | size : 12M , sha256 : 
1ed3381c77d87ccdcb7a6b5be7269e329a9156696a0a2ab741c714fc3627483c , build time : Thu, 05 Sep 2019 23:54:59 UTC
  
linux-esx-docs-4.19.69-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
19ab08092cab369396f6f89191908e3d0941b60bf4e571a964186fbdcf2ed82e , build time : Thu, 05 Sep 2019 23:54:59 UTC
  
linux-esx-4.19.69-1.ph3.x86_64.rpm | size : 9.7M , sha256 : 
f31f812137b43543d3a9680c66184307bf29d9cc4050ee561baf72630ecce54a , build time : Fri, 06 Sep 2019 02:33:10 UTC
  
linux-esx-debuginfo-4.19.69-1.ph3.x86_64.rpm | size : 246M , sha256 : 
5aef9a9074063c00bc90e3028d67e377d8ff46ea205e74bfa1cfeee312c681f9 , build time : Thu, 05 Sep 2019 23:54:59 UTC
  
linux-esx-devel-4.19.69-1.ph3.x86_64.rpm | size : 12M , sha256 : 
1ed3381c77d87ccdcb7a6b5be7269e329a9156696a0a2ab741c714fc3627483c , build time : Thu, 05 Sep 2019 23:54:59 UTC
  
linux-esx-docs-4.19.69-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
19ab08092cab369396f6f89191908e3d0941b60bf4e571a964186fbdcf2ed82e , build time : Thu, 05 Sep 2019 23:54:59 UTC
  
linux-esx-4.19.69-1.ph3.x86_64.rpm | size : 9.7M , sha256 : 
f31f812137b43543d3a9680c66184307bf29d9cc4050ee561baf72630ecce54a , build time : Fri, 06 Sep 2019 02:33:10 UTC
  
linux-esx-debuginfo-4.19.69-1.ph3.x86_64.rpm | size : 246M , sha256 : 
5aef9a9074063c00bc90e3028d67e377d8ff46ea205e74bfa1cfeee312c681f9 , build time : Thu, 05 Sep 2019 23:54:59 UTC
  
linux-esx-devel-4.19.69-1.ph3.x86_64.rpm | size : 12M , sha256 : 
1ed3381c77d87ccdcb7a6b5be7269e329a9156696a0a2ab741c714fc3627483c , build time : Thu, 05 Sep 2019 23:54:59 UTC
  
linux-esx-docs-4.19.69-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
19ab08092cab369396f6f89191908e3d0941b60bf4e571a964186fbdcf2ed82e , build time : Thu, 05 Sep 2019 23:54:59 UTC
  
linux-esx-4.19.69-1.ph3.x86_64.rpm | size : 9.7M , sha256 : 
f31f812137b43543d3a9680c66184307bf29d9cc4050ee561baf72630ecce54a , build time : Fri, 06 Sep 2019 02:33:10 UTC
  
linux-esx-debuginfo-4.19.69-1.ph3.x86_64.rpm | size : 246M , sha256 : 
5aef9a9074063c00bc90e3028d67e377d8ff46ea205e74bfa1cfeee312c681f9 , build time : Thu, 05 Sep 2019 23:54:59 UTC
  
linux-esx-devel-4.19.69-1.ph3.x86_64.rpm | size : 12M , sha256 : 
1ed3381c77d87ccdcb7a6b5be7269e329a9156696a0a2ab741c714fc3627483c , build time : Thu, 05 Sep 2019 23:54:59 UTC
  
linux-esx-docs-4.19.69-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
19ab08092cab369396f6f89191908e3d0941b60bf4e571a964186fbdcf2ed82e , build time : Thu, 05 Sep 2019 23:54:59 UTC
  
linux-esx-4.19.69-1.ph3.x86_64.rpm | size : 9.7M , sha256 : 
f31f812137b43543d3a9680c66184307bf29d9cc4050ee561baf72630ecce54a , build time : Fri, 06 Sep 2019 02:33:10 UTC
  
linux-esx-debuginfo-4.19.69-1.ph3.x86_64.rpm | size : 246M , sha256 : 
5aef9a9074063c00bc90e3028d67e377d8ff46ea205e74bfa1cfeee312c681f9 , build time : Thu, 05 Sep 2019 23:54:59 UTC
  
linux-esx-devel-4.19.69-1.ph3.x86_64.rpm | size : 12M , sha256 : 
1ed3381c77d87ccdcb7a6b5be7269e329a9156696a0a2ab741c714fc3627483c , build time : Thu, 05 Sep 2019 23:54:59 UTC
  
linux-esx-docs-4.19.69-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
19ab08092cab369396f6f89191908e3d0941b60bf4e571a964186fbdcf2ed82e , build time : Thu, 05 Sep 2019 23:54:59 UTC
  
linux-4.19.69-1.ph3.x86_64.rpm | size : 21M , sha256 : bf53f0b7f80fd88ca2240a91036c5de56e1e0aec5a2d3e773578187a9d1442dd 
, build time : Fri, 06 Sep 2019 02:33:01 UTC
  
linux-api-headers-4.19.69-1.ph3.noarch.rpm | size : 1.4M , sha256 : 
6068e56d06333f852f07f80e8f07859f786eea75bcec391abaa72eb8f41d89fb , build time : Thu, 05 Sep 2019 23:39:05 UTC
  
linux-aws-4.19.69-1.ph3.x86_64.rpm | size : 17M , sha256 : 
824693dc573a082461fa66d4a7d5b40e64e4c7c471dd089ddbbcfb0a06542562 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-debuginfo-4.19.69-1.ph3.x86_64.rpm | size : 467M , sha256 : 
56dd61662e073476dcb8c585ab770a2b95d2189c36e83d2b683d7e970fbcc352 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-devel-4.19.69-1.ph3.x86_64.rpm | size : 16M , sha256 : 
b0ec65c857d3124f8399cb6d6bfe3d7f6905aee478ac029268e8723aa2526d57 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-docs-4.19.69-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
26b0dca40de325cd2fa36588a6e16df7532d3643cb29ec27b7ce39e598497a73 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-drivers-gpu-4.19.69-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
74b6579273bc95e934904f5e490c3c7c25d2917a76a7b356b27acfc4b6664cb0 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-oprofile-4.19.69-1.ph3.x86_64.rpm | size : 32K , sha256 : 
dc035dc9f627bb55c0391cc5f9973e7a02b3ede6ef35fd7061f0d8011d143816 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-sound-4.19.69-1.ph3.x86_64.rpm | size : 240K , sha256 : 
13aa9033cb04465d599eef62f2c46b94165968268df517710166ecad5c52b688 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-debuginfo-4.19.69-1.ph3.x86_64.rpm | size : 555M , sha256 : 
bc0fa8f4464214350bd0454a40bb5efb58c0f17b736d375ae7527002096b41ac , build time : Fri, 06 Sep 2019 00:24:33 UTC
  
linux-devel-4.19.69-1.ph3.x86_64.rpm | size : 17M , sha256 : 
11f625832679a1d97d3b337b6c3e7533c1c7c1b114f8878d8b4068f715fe7e07 , build time : Fri, 06 Sep 2019 00:24:33 UTC
  
linux-docs-4.19.69-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
5343e95a38215599327b6b72ed79611fe7a9fb5d0440949dcc243640df3b9aef , build time : Fri, 06 Sep 2019 00:24:33 UTC
  
linux-drivers-gpu-4.19.69-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
e91b90b86e50c77b29e54dd86dc453ee7ddcfe7e3faca6db12ff63bc15f9e2ac , build time : Fri, 06 Sep 2019 00:24:33 UTC
  
linux-drivers-sound-4.19.69-1.ph3.x86_64.rpm | size : 532K , sha256 : 
7d0ae202329afde3615d4ab8aa99b962dc18756073bada02e9775bc1d2affc33 , build time : Fri, 06 Sep 2019 00:24:33 UTC
  
linux-esx-4.19.69-1.ph3.x86_64.rpm | size : 9.7M , sha256 : 
f31f812137b43543d3a9680c66184307bf29d9cc4050ee561baf72630ecce54a , build time : Fri, 06 Sep 2019 02:33:10 UTC
  
linux-esx-debuginfo-4.19.69-1.ph3.x86_64.rpm | size : 246M , sha256 : 
5aef9a9074063c00bc90e3028d67e377d8ff46ea205e74bfa1cfeee312c681f9 , build time : Thu, 05 Sep 2019 23:54:59 UTC
  
linux-esx-devel-4.19.69-1.ph3.x86_64.rpm | size : 12M , sha256 : 
1ed3381c77d87ccdcb7a6b5be7269e329a9156696a0a2ab741c714fc3627483c , build time : Thu, 05 Sep 2019 23:54:59 UTC
  
linux-esx-docs-4.19.69-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
19ab08092cab369396f6f89191908e3d0941b60bf4e571a964186fbdcf2ed82e , build time : Thu, 05 Sep 2019 23:54:59 UTC
  
linux-firmware-20190830-1.ph3.noarch.rpm | size : 10M , sha256 : 
f07d7c1df7160dcb1f36db8d138f99ef1494a3ce9d28a86766f08b49ff669846 , build time : Thu, 05 Sep 2019 23:40:35 UTC
  
linux-oprofile-4.19.69-1.ph3.x86_64.rpm | size : 48K , sha256 : 
18f158c33aadca056628ab4ae67b6f279dfbf2e62d601f9921042e88344ec5ec , build time : Fri, 06 Sep 2019 00:24:33 UTC
  
linux-secure-4.19.69-1.ph3.x86_64.rpm | size : 23M , sha256 : 
d045bfca8307fae2f02406e0ebd191e9d1d7f52745080a352c287c112e1860cf , build time : Fri, 06 Sep 2019 02:33:18 UTC
  
linux-secure-debuginfo-4.19.69-1.ph3.x86_64.rpm | size : 204M , sha256 : 
09b141c163559a653b2645266a95ac1df3c675d96b7a19ba69fbf4fad31d1b3f , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-secure-devel-4.19.69-1.ph3.x86_64.rpm | size : 13M , sha256 : 
a8cf12da81b44e252d06a2e73e66ad985565d6dfffbbb169d94a84facbd99619 , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-secure-docs-4.19.69-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
d228f1c03711c41b1095b16685c6ae3a690f5e4a7b4c0e7296b176dc3d002666 , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-secure-lkcm-4.19.69-1.ph3.x86_64.rpm | size : 24K , sha256 : 
b131d74a170fc0c8a262c6fdc1a6184e75ce65146636c3811b83f3df6bad0a23 , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-tools-4.19.69-1.ph3.x86_64.rpm | size : 9.6M , sha256 : 
a2209d4ba6fb4083de6775c35834b8f9ad73119a0f2048311fa4945f9bdca195 , build time : Fri, 06 Sep 2019 00:24:33 UTC
  
linux-4.19.69-1.ph3.x86_64.rpm | size : 21M , sha256 : bf53f0b7f80fd88ca2240a91036c5de56e1e0aec5a2d3e773578187a9d1442dd 
, build time : Fri, 06 Sep 2019 02:33:01 UTC
  
linux-api-headers-4.19.69-1.ph3.noarch.rpm | size : 1.4M , sha256 : 
6068e56d06333f852f07f80e8f07859f786eea75bcec391abaa72eb8f41d89fb , build time : Thu, 05 Sep 2019 23:39:05 UTC
  
linux-aws-4.19.69-1.ph3.x86_64.rpm | size : 17M , sha256 : 
824693dc573a082461fa66d4a7d5b40e64e4c7c471dd089ddbbcfb0a06542562 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-debuginfo-4.19.69-1.ph3.x86_64.rpm | size : 467M , sha256 : 
56dd61662e073476dcb8c585ab770a2b95d2189c36e83d2b683d7e970fbcc352 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-devel-4.19.69-1.ph3.x86_64.rpm | size : 16M , sha256 : 
b0ec65c857d3124f8399cb6d6bfe3d7f6905aee478ac029268e8723aa2526d57 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-docs-4.19.69-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
26b0dca40de325cd2fa36588a6e16df7532d3643cb29ec27b7ce39e598497a73 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-drivers-gpu-4.19.69-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
74b6579273bc95e934904f5e490c3c7c25d2917a76a7b356b27acfc4b6664cb0 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-oprofile-4.19.69-1.ph3.x86_64.rpm | size : 32K , sha256 : 
dc035dc9f627bb55c0391cc5f9973e7a02b3ede6ef35fd7061f0d8011d143816 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-sound-4.19.69-1.ph3.x86_64.rpm | size : 240K , sha256 : 
13aa9033cb04465d599eef62f2c46b94165968268df517710166ecad5c52b688 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-debuginfo-4.19.69-1.ph3.x86_64.rpm | size : 555M , sha256 : 
bc0fa8f4464214350bd0454a40bb5efb58c0f17b736d375ae7527002096b41ac , build time : Fri, 06 Sep 2019 00:24:33 UTC
  
linux-devel-4.19.69-1.ph3.x86_64.rpm | size : 17M , sha256 : 
11f625832679a1d97d3b337b6c3e7533c1c7c1b114f8878d8b4068f715fe7e07 , build time : Fri, 06 Sep 2019 00:24:33 UTC
  
linux-docs-4.19.69-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
5343e95a38215599327b6b72ed79611fe7a9fb5d0440949dcc243640df3b9aef , build time : Fri, 06 Sep 2019 00:24:33 UTC
  
linux-drivers-gpu-4.19.69-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
e91b90b86e50c77b29e54dd86dc453ee7ddcfe7e3faca6db12ff63bc15f9e2ac , build time : Fri, 06 Sep 2019 00:24:33 UTC
  
linux-drivers-sound-4.19.69-1.ph3.x86_64.rpm | size : 532K , sha256 : 
7d0ae202329afde3615d4ab8aa99b962dc18756073bada02e9775bc1d2affc33 , build time : Fri, 06 Sep 2019 00:24:33 UTC
  
linux-esx-4.19.69-1.ph3.x86_64.rpm | size : 9.7M , sha256 : 
f31f812137b43543d3a9680c66184307bf29d9cc4050ee561baf72630ecce54a , build time : Fri, 06 Sep 2019 02:33:10 UTC
  
linux-esx-debuginfo-4.19.69-1.ph3.x86_64.rpm | size : 246M , sha256 : 
5aef9a9074063c00bc90e3028d67e377d8ff46ea205e74bfa1cfeee312c681f9 , build time : Thu, 05 Sep 2019 23:54:59 UTC
  
linux-esx-devel-4.19.69-1.ph3.x86_64.rpm | size : 12M , sha256 : 
1ed3381c77d87ccdcb7a6b5be7269e329a9156696a0a2ab741c714fc3627483c , build time : Thu, 05 Sep 2019 23:54:59 UTC
  
linux-esx-docs-4.19.69-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
19ab08092cab369396f6f89191908e3d0941b60bf4e571a964186fbdcf2ed82e , build time : Thu, 05 Sep 2019 23:54:59 UTC
  
linux-firmware-20190830-1.ph3.noarch.rpm | size : 10M , sha256 : 
f07d7c1df7160dcb1f36db8d138f99ef1494a3ce9d28a86766f08b49ff669846 , build time : Thu, 05 Sep 2019 23:40:35 UTC
  
linux-oprofile-4.19.69-1.ph3.x86_64.rpm | size : 48K , sha256 : 
18f158c33aadca056628ab4ae67b6f279dfbf2e62d601f9921042e88344ec5ec , build time : Fri, 06 Sep 2019 00:24:33 UTC
  
linux-secure-4.19.69-1.ph3.x86_64.rpm | size : 23M , sha256 : 
d045bfca8307fae2f02406e0ebd191e9d1d7f52745080a352c287c112e1860cf , build time : Fri, 06 Sep 2019 02:33:18 UTC
  
linux-secure-debuginfo-4.19.69-1.ph3.x86_64.rpm | size : 204M , sha256 : 
09b141c163559a653b2645266a95ac1df3c675d96b7a19ba69fbf4fad31d1b3f , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-secure-devel-4.19.69-1.ph3.x86_64.rpm | size : 13M , sha256 : 
a8cf12da81b44e252d06a2e73e66ad985565d6dfffbbb169d94a84facbd99619 , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-secure-docs-4.19.69-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
d228f1c03711c41b1095b16685c6ae3a690f5e4a7b4c0e7296b176dc3d002666 , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-secure-lkcm-4.19.69-1.ph3.x86_64.rpm | size : 24K , sha256 : 
b131d74a170fc0c8a262c6fdc1a6184e75ce65146636c3811b83f3df6bad0a23 , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-tools-4.19.69-1.ph3.x86_64.rpm | size : 9.6M , sha256 : 
a2209d4ba6fb4083de6775c35834b8f9ad73119a0f2048311fa4945f9bdca195 , build time : Fri, 06 Sep 2019 00:24:33 UTC
  
linux-4.19.69-1.ph3.x86_64.rpm | size : 21M , sha256 : bf53f0b7f80fd88ca2240a91036c5de56e1e0aec5a2d3e773578187a9d1442dd 
, build time : Fri, 06 Sep 2019 02:33:01 UTC
  
linux-api-headers-4.19.69-1.ph3.noarch.rpm | size : 1.4M , sha256 : 
6068e56d06333f852f07f80e8f07859f786eea75bcec391abaa72eb8f41d89fb , build time : Thu, 05 Sep 2019 23:39:05 UTC
  
linux-aws-4.19.69-1.ph3.x86_64.rpm | size : 17M , sha256 : 
824693dc573a082461fa66d4a7d5b40e64e4c7c471dd089ddbbcfb0a06542562 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-debuginfo-4.19.69-1.ph3.x86_64.rpm | size : 467M , sha256 : 
56dd61662e073476dcb8c585ab770a2b95d2189c36e83d2b683d7e970fbcc352 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-devel-4.19.69-1.ph3.x86_64.rpm | size : 16M , sha256 : 
b0ec65c857d3124f8399cb6d6bfe3d7f6905aee478ac029268e8723aa2526d57 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-docs-4.19.69-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
26b0dca40de325cd2fa36588a6e16df7532d3643cb29ec27b7ce39e598497a73 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-drivers-gpu-4.19.69-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
74b6579273bc95e934904f5e490c3c7c25d2917a76a7b356b27acfc4b6664cb0 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-oprofile-4.19.69-1.ph3.x86_64.rpm | size : 32K , sha256 : 
dc035dc9f627bb55c0391cc5f9973e7a02b3ede6ef35fd7061f0d8011d143816 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-sound-4.19.69-1.ph3.x86_64.rpm | size : 240K , sha256 : 
13aa9033cb04465d599eef62f2c46b94165968268df517710166ecad5c52b688 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-debuginfo-4.19.69-1.ph3.x86_64.rpm | size : 555M , sha256 : 
bc0fa8f4464214350bd0454a40bb5efb58c0f17b736d375ae7527002096b41ac , build time : Fri, 06 Sep 2019 00:24:33 UTC
  
linux-devel-4.19.69-1.ph3.x86_64.rpm | size : 17M , sha256 : 
11f625832679a1d97d3b337b6c3e7533c1c7c1b114f8878d8b4068f715fe7e07 , build time : Fri, 06 Sep 2019 00:24:33 UTC
  
linux-docs-4.19.69-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
5343e95a38215599327b6b72ed79611fe7a9fb5d0440949dcc243640df3b9aef , build time : Fri, 06 Sep 2019 00:24:33 UTC
  
linux-drivers-gpu-4.19.69-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
e91b90b86e50c77b29e54dd86dc453ee7ddcfe7e3faca6db12ff63bc15f9e2ac , build time : Fri, 06 Sep 2019 00:24:33 UTC
  
linux-drivers-sound-4.19.69-1.ph3.x86_64.rpm | size : 532K , sha256 : 
7d0ae202329afde3615d4ab8aa99b962dc18756073bada02e9775bc1d2affc33 , build time : Fri, 06 Sep 2019 00:24:33 UTC
  
linux-esx-4.19.69-1.ph3.x86_64.rpm | size : 9.7M , sha256 : 
f31f812137b43543d3a9680c66184307bf29d9cc4050ee561baf72630ecce54a , build time : Fri, 06 Sep 2019 02:33:10 UTC
  
linux-esx-debuginfo-4.19.69-1.ph3.x86_64.rpm | size : 246M , sha256 : 
5aef9a9074063c00bc90e3028d67e377d8ff46ea205e74bfa1cfeee312c681f9 , build time : Thu, 05 Sep 2019 23:54:59 UTC
  
linux-esx-devel-4.19.69-1.ph3.x86_64.rpm | size : 12M , sha256 : 
1ed3381c77d87ccdcb7a6b5be7269e329a9156696a0a2ab741c714fc3627483c , build time : Thu, 05 Sep 2019 23:54:59 UTC
  
linux-esx-docs-4.19.69-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
19ab08092cab369396f6f89191908e3d0941b60bf4e571a964186fbdcf2ed82e , build time : Thu, 05 Sep 2019 23:54:59 UTC
  
linux-firmware-20190830-1.ph3.noarch.rpm | size : 10M , sha256 : 
f07d7c1df7160dcb1f36db8d138f99ef1494a3ce9d28a86766f08b49ff669846 , build time : Thu, 05 Sep 2019 23:40:35 UTC
  
linux-oprofile-4.19.69-1.ph3.x86_64.rpm | size : 48K , sha256 : 
18f158c33aadca056628ab4ae67b6f279dfbf2e62d601f9921042e88344ec5ec , build time : Fri, 06 Sep 2019 00:24:33 UTC
  
linux-secure-4.19.69-1.ph3.x86_64.rpm | size : 23M , sha256 : 
d045bfca8307fae2f02406e0ebd191e9d1d7f52745080a352c287c112e1860cf , build time : Fri, 06 Sep 2019 02:33:18 UTC
  
linux-secure-debuginfo-4.19.69-1.ph3.x86_64.rpm | size : 204M , sha256 : 
09b141c163559a653b2645266a95ac1df3c675d96b7a19ba69fbf4fad31d1b3f , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-secure-devel-4.19.69-1.ph3.x86_64.rpm | size : 13M , sha256 : 
a8cf12da81b44e252d06a2e73e66ad985565d6dfffbbb169d94a84facbd99619 , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-secure-docs-4.19.69-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
d228f1c03711c41b1095b16685c6ae3a690f5e4a7b4c0e7296b176dc3d002666 , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-secure-lkcm-4.19.69-1.ph3.x86_64.rpm | size : 24K , sha256 : 
b131d74a170fc0c8a262c6fdc1a6184e75ce65146636c3811b83f3df6bad0a23 , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-tools-4.19.69-1.ph3.x86_64.rpm | size : 9.6M , sha256 : 
a2209d4ba6fb4083de6775c35834b8f9ad73119a0f2048311fa4945f9bdca195 , build time : Fri, 06 Sep 2019 00:24:33 UTC
  
linux-4.19.69-1.ph3.x86_64.rpm | size : 21M , sha256 : bf53f0b7f80fd88ca2240a91036c5de56e1e0aec5a2d3e773578187a9d1442dd 
, build time : Fri, 06 Sep 2019 02:33:01 UTC
  
linux-api-headers-4.19.69-1.ph3.noarch.rpm | size : 1.4M , sha256 : 
6068e56d06333f852f07f80e8f07859f786eea75bcec391abaa72eb8f41d89fb , build time : Thu, 05 Sep 2019 23:39:05 UTC
  
linux-aws-4.19.69-1.ph3.x86_64.rpm | size : 17M , sha256 : 
824693dc573a082461fa66d4a7d5b40e64e4c7c471dd089ddbbcfb0a06542562 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-debuginfo-4.19.69-1.ph3.x86_64.rpm | size : 467M , sha256 : 
56dd61662e073476dcb8c585ab770a2b95d2189c36e83d2b683d7e970fbcc352 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-devel-4.19.69-1.ph3.x86_64.rpm | size : 16M , sha256 : 
b0ec65c857d3124f8399cb6d6bfe3d7f6905aee478ac029268e8723aa2526d57 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-docs-4.19.69-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
26b0dca40de325cd2fa36588a6e16df7532d3643cb29ec27b7ce39e598497a73 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-drivers-gpu-4.19.69-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
74b6579273bc95e934904f5e490c3c7c25d2917a76a7b356b27acfc4b6664cb0 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-oprofile-4.19.69-1.ph3.x86_64.rpm | size : 32K , sha256 : 
dc035dc9f627bb55c0391cc5f9973e7a02b3ede6ef35fd7061f0d8011d143816 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-sound-4.19.69-1.ph3.x86_64.rpm | size : 240K , sha256 : 
13aa9033cb04465d599eef62f2c46b94165968268df517710166ecad5c52b688 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-debuginfo-4.19.69-1.ph3.x86_64.rpm | size : 555M , sha256 : 
bc0fa8f4464214350bd0454a40bb5efb58c0f17b736d375ae7527002096b41ac , build time : Fri, 06 Sep 2019 00:24:33 UTC
  
linux-devel-4.19.69-1.ph3.x86_64.rpm | size : 17M , sha256 : 
11f625832679a1d97d3b337b6c3e7533c1c7c1b114f8878d8b4068f715fe7e07 , build time : Fri, 06 Sep 2019 00:24:33 UTC
  
linux-docs-4.19.69-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
5343e95a38215599327b6b72ed79611fe7a9fb5d0440949dcc243640df3b9aef , build time : Fri, 06 Sep 2019 00:24:33 UTC
  
linux-drivers-gpu-4.19.69-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
e91b90b86e50c77b29e54dd86dc453ee7ddcfe7e3faca6db12ff63bc15f9e2ac , build time : Fri, 06 Sep 2019 00:24:33 UTC
  
linux-drivers-sound-4.19.69-1.ph3.x86_64.rpm | size : 532K , sha256 : 
7d0ae202329afde3615d4ab8aa99b962dc18756073bada02e9775bc1d2affc33 , build time : Fri, 06 Sep 2019 00:24:33 UTC
  
linux-esx-4.19.69-1.ph3.x86_64.rpm | size : 9.7M , sha256 : 
f31f812137b43543d3a9680c66184307bf29d9cc4050ee561baf72630ecce54a , build time : Fri, 06 Sep 2019 02:33:10 UTC
  
linux-esx-debuginfo-4.19.69-1.ph3.x86_64.rpm | size : 246M , sha256 : 
5aef9a9074063c00bc90e3028d67e377d8ff46ea205e74bfa1cfeee312c681f9 , build time : Thu, 05 Sep 2019 23:54:59 UTC
  
linux-esx-devel-4.19.69-1.ph3.x86_64.rpm | size : 12M , sha256 : 
1ed3381c77d87ccdcb7a6b5be7269e329a9156696a0a2ab741c714fc3627483c , build time : Thu, 05 Sep 2019 23:54:59 UTC
  
linux-esx-docs-4.19.69-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
19ab08092cab369396f6f89191908e3d0941b60bf4e571a964186fbdcf2ed82e , build time : Thu, 05 Sep 2019 23:54:59 UTC
  
linux-firmware-20190830-1.ph3.noarch.rpm | size : 10M , sha256 : 
f07d7c1df7160dcb1f36db8d138f99ef1494a3ce9d28a86766f08b49ff669846 , build time : Thu, 05 Sep 2019 23:40:35 UTC
  
linux-oprofile-4.19.69-1.ph3.x86_64.rpm | size : 48K , sha256 : 
18f158c33aadca056628ab4ae67b6f279dfbf2e62d601f9921042e88344ec5ec , build time : Fri, 06 Sep 2019 00:24:33 UTC
  
linux-secure-4.19.69-1.ph3.x86_64.rpm | size : 23M , sha256 : 
d045bfca8307fae2f02406e0ebd191e9d1d7f52745080a352c287c112e1860cf , build time : Fri, 06 Sep 2019 02:33:18 UTC
  
linux-secure-debuginfo-4.19.69-1.ph3.x86_64.rpm | size : 204M , sha256 : 
09b141c163559a653b2645266a95ac1df3c675d96b7a19ba69fbf4fad31d1b3f , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-secure-devel-4.19.69-1.ph3.x86_64.rpm | size : 13M , sha256 : 
a8cf12da81b44e252d06a2e73e66ad985565d6dfffbbb169d94a84facbd99619 , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-secure-docs-4.19.69-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
d228f1c03711c41b1095b16685c6ae3a690f5e4a7b4c0e7296b176dc3d002666 , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-secure-lkcm-4.19.69-1.ph3.x86_64.rpm | size : 24K , sha256 : 
b131d74a170fc0c8a262c6fdc1a6184e75ce65146636c3811b83f3df6bad0a23 , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-tools-4.19.69-1.ph3.x86_64.rpm | size : 9.6M , sha256 : 
a2209d4ba6fb4083de6775c35834b8f9ad73119a0f2048311fa4945f9bdca195 , build time : Fri, 06 Sep 2019 00:24:33 UTC
  
linux-4.19.69-1.ph3.x86_64.rpm | size : 21M , sha256 : bf53f0b7f80fd88ca2240a91036c5de56e1e0aec5a2d3e773578187a9d1442dd 
, build time : Fri, 06 Sep 2019 02:33:01 UTC
  
linux-api-headers-4.19.69-1.ph3.noarch.rpm | size : 1.4M , sha256 : 
6068e56d06333f852f07f80e8f07859f786eea75bcec391abaa72eb8f41d89fb , build time : Thu, 05 Sep 2019 23:39:05 UTC
  
linux-aws-4.19.69-1.ph3.x86_64.rpm | size : 17M , sha256 : 
824693dc573a082461fa66d4a7d5b40e64e4c7c471dd089ddbbcfb0a06542562 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-debuginfo-4.19.69-1.ph3.x86_64.rpm | size : 467M , sha256 : 
56dd61662e073476dcb8c585ab770a2b95d2189c36e83d2b683d7e970fbcc352 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-devel-4.19.69-1.ph3.x86_64.rpm | size : 16M , sha256 : 
b0ec65c857d3124f8399cb6d6bfe3d7f6905aee478ac029268e8723aa2526d57 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-docs-4.19.69-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
26b0dca40de325cd2fa36588a6e16df7532d3643cb29ec27b7ce39e598497a73 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-drivers-gpu-4.19.69-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
74b6579273bc95e934904f5e490c3c7c25d2917a76a7b356b27acfc4b6664cb0 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-oprofile-4.19.69-1.ph3.x86_64.rpm | size : 32K , sha256 : 
dc035dc9f627bb55c0391cc5f9973e7a02b3ede6ef35fd7061f0d8011d143816 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-sound-4.19.69-1.ph3.x86_64.rpm | size : 240K , sha256 : 
13aa9033cb04465d599eef62f2c46b94165968268df517710166ecad5c52b688 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-debuginfo-4.19.69-1.ph3.x86_64.rpm | size : 555M , sha256 : 
bc0fa8f4464214350bd0454a40bb5efb58c0f17b736d375ae7527002096b41ac , build time : Fri, 06 Sep 2019 00:24:33 UTC
  
linux-devel-4.19.69-1.ph3.x86_64.rpm | size : 17M , sha256 : 
11f625832679a1d97d3b337b6c3e7533c1c7c1b114f8878d8b4068f715fe7e07 , build time : Fri, 06 Sep 2019 00:24:33 UTC
  
linux-docs-4.19.69-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
5343e95a38215599327b6b72ed79611fe7a9fb5d0440949dcc243640df3b9aef , build time : Fri, 06 Sep 2019 00:24:33 UTC
  
linux-drivers-gpu-4.19.69-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
e91b90b86e50c77b29e54dd86dc453ee7ddcfe7e3faca6db12ff63bc15f9e2ac , build time : Fri, 06 Sep 2019 00:24:33 UTC
  
linux-drivers-sound-4.19.69-1.ph3.x86_64.rpm | size : 532K , sha256 : 
7d0ae202329afde3615d4ab8aa99b962dc18756073bada02e9775bc1d2affc33 , build time : Fri, 06 Sep 2019 00:24:33 UTC
  
linux-esx-4.19.69-1.ph3.x86_64.rpm | size : 9.7M , sha256 : 
f31f812137b43543d3a9680c66184307bf29d9cc4050ee561baf72630ecce54a , build time : Fri, 06 Sep 2019 02:33:10 UTC
  
linux-esx-debuginfo-4.19.69-1.ph3.x86_64.rpm | size : 246M , sha256 : 
5aef9a9074063c00bc90e3028d67e377d8ff46ea205e74bfa1cfeee312c681f9 , build time : Thu, 05 Sep 2019 23:54:59 UTC
  
linux-esx-devel-4.19.69-1.ph3.x86_64.rpm | size : 12M , sha256 : 
1ed3381c77d87ccdcb7a6b5be7269e329a9156696a0a2ab741c714fc3627483c , build time : Thu, 05 Sep 2019 23:54:59 UTC
  
linux-esx-docs-4.19.69-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
19ab08092cab369396f6f89191908e3d0941b60bf4e571a964186fbdcf2ed82e , build time : Thu, 05 Sep 2019 23:54:59 UTC
  
linux-firmware-20190830-1.ph3.noarch.rpm | size : 10M , sha256 : 
f07d7c1df7160dcb1f36db8d138f99ef1494a3ce9d28a86766f08b49ff669846 , build time : Thu, 05 Sep 2019 23:40:35 UTC
  
linux-oprofile-4.19.69-1.ph3.x86_64.rpm | size : 48K , sha256 : 
18f158c33aadca056628ab4ae67b6f279dfbf2e62d601f9921042e88344ec5ec , build time : Fri, 06 Sep 2019 00:24:33 UTC
  
linux-secure-4.19.69-1.ph3.x86_64.rpm | size : 23M , sha256 : 
d045bfca8307fae2f02406e0ebd191e9d1d7f52745080a352c287c112e1860cf , build time : Fri, 06 Sep 2019 02:33:18 UTC
  
linux-secure-debuginfo-4.19.69-1.ph3.x86_64.rpm | size : 204M , sha256 : 
09b141c163559a653b2645266a95ac1df3c675d96b7a19ba69fbf4fad31d1b3f , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-secure-devel-4.19.69-1.ph3.x86_64.rpm | size : 13M , sha256 : 
a8cf12da81b44e252d06a2e73e66ad985565d6dfffbbb169d94a84facbd99619 , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-secure-docs-4.19.69-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
d228f1c03711c41b1095b16685c6ae3a690f5e4a7b4c0e7296b176dc3d002666 , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-secure-lkcm-4.19.69-1.ph3.x86_64.rpm | size : 24K , sha256 : 
b131d74a170fc0c8a262c6fdc1a6184e75ce65146636c3811b83f3df6bad0a23 , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-tools-4.19.69-1.ph3.x86_64.rpm | size : 9.6M , sha256 : 
a2209d4ba6fb4083de6775c35834b8f9ad73119a0f2048311fa4945f9bdca195 , build time : Fri, 06 Sep 2019 00:24:33 UTC
  
linux-4.19.69-1.ph3.x86_64.rpm | size : 21M , sha256 : bf53f0b7f80fd88ca2240a91036c5de56e1e0aec5a2d3e773578187a9d1442dd 
, build time : Fri, 06 Sep 2019 02:33:01 UTC
  
linux-api-headers-4.19.69-1.ph3.noarch.rpm | size : 1.4M , sha256 : 
6068e56d06333f852f07f80e8f07859f786eea75bcec391abaa72eb8f41d89fb , build time : Thu, 05 Sep 2019 23:39:05 UTC
  
linux-aws-4.19.69-1.ph3.x86_64.rpm | size : 17M , sha256 : 
824693dc573a082461fa66d4a7d5b40e64e4c7c471dd089ddbbcfb0a06542562 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-debuginfo-4.19.69-1.ph3.x86_64.rpm | size : 467M , sha256 : 
56dd61662e073476dcb8c585ab770a2b95d2189c36e83d2b683d7e970fbcc352 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-devel-4.19.69-1.ph3.x86_64.rpm | size : 16M , sha256 : 
b0ec65c857d3124f8399cb6d6bfe3d7f6905aee478ac029268e8723aa2526d57 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-docs-4.19.69-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
26b0dca40de325cd2fa36588a6e16df7532d3643cb29ec27b7ce39e598497a73 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-drivers-gpu-4.19.69-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
74b6579273bc95e934904f5e490c3c7c25d2917a76a7b356b27acfc4b6664cb0 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-oprofile-4.19.69-1.ph3.x86_64.rpm | size : 32K , sha256 : 
dc035dc9f627bb55c0391cc5f9973e7a02b3ede6ef35fd7061f0d8011d143816 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-sound-4.19.69-1.ph3.x86_64.rpm | size : 240K , sha256 : 
13aa9033cb04465d599eef62f2c46b94165968268df517710166ecad5c52b688 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-debuginfo-4.19.69-1.ph3.x86_64.rpm | size : 555M , sha256 : 
bc0fa8f4464214350bd0454a40bb5efb58c0f17b736d375ae7527002096b41ac , build time : Fri, 06 Sep 2019 00:24:33 UTC
  
linux-devel-4.19.69-1.ph3.x86_64.rpm | size : 17M , sha256 : 
11f625832679a1d97d3b337b6c3e7533c1c7c1b114f8878d8b4068f715fe7e07 , build time : Fri, 06 Sep 2019 00:24:33 UTC
  
linux-docs-4.19.69-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
5343e95a38215599327b6b72ed79611fe7a9fb5d0440949dcc243640df3b9aef , build time : Fri, 06 Sep 2019 00:24:33 UTC
  
linux-drivers-gpu-4.19.69-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
e91b90b86e50c77b29e54dd86dc453ee7ddcfe7e3faca6db12ff63bc15f9e2ac , build time : Fri, 06 Sep 2019 00:24:33 UTC
  
linux-drivers-sound-4.19.69-1.ph3.x86_64.rpm | size : 532K , sha256 : 
7d0ae202329afde3615d4ab8aa99b962dc18756073bada02e9775bc1d2affc33 , build time : Fri, 06 Sep 2019 00:24:33 UTC
  
linux-esx-4.19.69-1.ph3.x86_64.rpm | size : 9.7M , sha256 : 
f31f812137b43543d3a9680c66184307bf29d9cc4050ee561baf72630ecce54a , build time : Fri, 06 Sep 2019 02:33:10 UTC
  
linux-esx-debuginfo-4.19.69-1.ph3.x86_64.rpm | size : 246M , sha256 : 
5aef9a9074063c00bc90e3028d67e377d8ff46ea205e74bfa1cfeee312c681f9 , build time : Thu, 05 Sep 2019 23:54:59 UTC
  
linux-esx-devel-4.19.69-1.ph3.x86_64.rpm | size : 12M , sha256 : 
1ed3381c77d87ccdcb7a6b5be7269e329a9156696a0a2ab741c714fc3627483c , build time : Thu, 05 Sep 2019 23:54:59 UTC
  
linux-esx-docs-4.19.69-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
19ab08092cab369396f6f89191908e3d0941b60bf4e571a964186fbdcf2ed82e , build time : Thu, 05 Sep 2019 23:54:59 UTC
  
linux-firmware-20190830-1.ph3.noarch.rpm | size : 10M , sha256 : 
f07d7c1df7160dcb1f36db8d138f99ef1494a3ce9d28a86766f08b49ff669846 , build time : Thu, 05 Sep 2019 23:40:35 UTC
  
linux-oprofile-4.19.69-1.ph3.x86_64.rpm | size : 48K , sha256 : 
18f158c33aadca056628ab4ae67b6f279dfbf2e62d601f9921042e88344ec5ec , build time : Fri, 06 Sep 2019 00:24:33 UTC
  
linux-secure-4.19.69-1.ph3.x86_64.rpm | size : 23M , sha256 : 
d045bfca8307fae2f02406e0ebd191e9d1d7f52745080a352c287c112e1860cf , build time : Fri, 06 Sep 2019 02:33:18 UTC
  
linux-secure-debuginfo-4.19.69-1.ph3.x86_64.rpm | size : 204M , sha256 : 
09b141c163559a653b2645266a95ac1df3c675d96b7a19ba69fbf4fad31d1b3f , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-secure-devel-4.19.69-1.ph3.x86_64.rpm | size : 13M , sha256 : 
a8cf12da81b44e252d06a2e73e66ad985565d6dfffbbb169d94a84facbd99619 , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-secure-docs-4.19.69-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
d228f1c03711c41b1095b16685c6ae3a690f5e4a7b4c0e7296b176dc3d002666 , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-secure-lkcm-4.19.69-1.ph3.x86_64.rpm | size : 24K , sha256 : 
b131d74a170fc0c8a262c6fdc1a6184e75ce65146636c3811b83f3df6bad0a23 , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-tools-4.19.69-1.ph3.x86_64.rpm | size : 9.6M , sha256 : 
a2209d4ba6fb4083de6775c35834b8f9ad73119a0f2048311fa4945f9bdca195 , build time : Fri, 06 Sep 2019 00:24:33 UTC
  
tcpdump-4.9.2-3.ph3.x86_64.rpm | size : 872K , sha256 : 28439158505fd503db9ea03b8ff57d14abcebc4aec3253901fa95e6b44fa7cc6
 , build time : Thu, 05 Sep 2019 23:50:04 UTC
  
tcpdump-debuginfo-4.9.2-3.ph3.x86_64.rpm | size : 2.4M , sha256 : 
c7913d69de94a5fe898924284c6f87780958324ef57af6fe77009178eb1d0423 , build time : Thu, 05 Sep 2019 23:50:04 UTC
  
go-1.10.7-3.ph3.x86_64.rpm | size : 93M , sha256 : aeb2daeace399350898131358bf765b713de78be9288539e49f9f6ab32252d78 , 
build time : Thu, 05 Sep 2019 23:49:57 UTC
  
go-1.11.13-1.ph3.x86_64.rpm | size : 149M , sha256 : 3d5705ecdfff5a5d8f399b72346f3361cca58db67011d591368f8b93ac2fd098 , 
build time : Thu, 05 Sep 2019 23:50:34 UTC
  
go-1.9.7-6.ph3.x86_64.rpm | size : 67M , sha256 : 62136559dc934ea2d42dd843d00dca0e262b2dfc7f58d525bd15180523e6e1ab , 
build time : Thu, 05 Sep 2019 23:48:34 UTC
  
go-debuginfo-1.10.7-3.ph3.x86_64.rpm | size : 16M , sha256 : 
1149414a14c48e4ecf013af2cf623033199076136b515a55bf9be5566667624a , build time : Thu, 05 Sep 2019 23:49:57 UTC
  
go-debuginfo-1.9.7-6.ph3.x86_64.rpm | size : 11M , sha256 : 
3b64c0dec791e0eebe8f404eba4fc36a5d622c3a47a8dba44562140c39906107 , build time : Thu, 05 Sep 2019 23:48:34 UTC
  
linux-secure-4.19.69-1.ph3.x86_64.rpm | size : 23M , sha256 : 
d045bfca8307fae2f02406e0ebd191e9d1d7f52745080a352c287c112e1860cf , build time : Fri, 06 Sep 2019 02:33:18 UTC
  
linux-secure-debuginfo-4.19.69-1.ph3.x86_64.rpm | size : 204M , sha256 : 
09b141c163559a653b2645266a95ac1df3c675d96b7a19ba69fbf4fad31d1b3f , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-secure-devel-4.19.69-1.ph3.x86_64.rpm | size : 13M , sha256 : 
a8cf12da81b44e252d06a2e73e66ad985565d6dfffbbb169d94a84facbd99619 , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-secure-docs-4.19.69-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
d228f1c03711c41b1095b16685c6ae3a690f5e4a7b4c0e7296b176dc3d002666 , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-secure-lkcm-4.19.69-1.ph3.x86_64.rpm | size : 24K , sha256 : 
b131d74a170fc0c8a262c6fdc1a6184e75ce65146636c3811b83f3df6bad0a23 , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-secure-4.19.69-1.ph3.x86_64.rpm | size : 23M , sha256 : 
d045bfca8307fae2f02406e0ebd191e9d1d7f52745080a352c287c112e1860cf , build time : Fri, 06 Sep 2019 02:33:18 UTC
  
linux-secure-debuginfo-4.19.69-1.ph3.x86_64.rpm | size : 204M , sha256 : 
09b141c163559a653b2645266a95ac1df3c675d96b7a19ba69fbf4fad31d1b3f , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-secure-devel-4.19.69-1.ph3.x86_64.rpm | size : 13M , sha256 : 
a8cf12da81b44e252d06a2e73e66ad985565d6dfffbbb169d94a84facbd99619 , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-secure-docs-4.19.69-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
d228f1c03711c41b1095b16685c6ae3a690f5e4a7b4c0e7296b176dc3d002666 , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-secure-lkcm-4.19.69-1.ph3.x86_64.rpm | size : 24K , sha256 : 
b131d74a170fc0c8a262c6fdc1a6184e75ce65146636c3811b83f3df6bad0a23 , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-secure-4.19.69-1.ph3.x86_64.rpm | size : 23M , sha256 : 
d045bfca8307fae2f02406e0ebd191e9d1d7f52745080a352c287c112e1860cf , build time : Fri, 06 Sep 2019 02:33:18 UTC
  
linux-secure-debuginfo-4.19.69-1.ph3.x86_64.rpm | size : 204M , sha256 : 
09b141c163559a653b2645266a95ac1df3c675d96b7a19ba69fbf4fad31d1b3f , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-secure-devel-4.19.69-1.ph3.x86_64.rpm | size : 13M , sha256 : 
a8cf12da81b44e252d06a2e73e66ad985565d6dfffbbb169d94a84facbd99619 , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-secure-docs-4.19.69-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
d228f1c03711c41b1095b16685c6ae3a690f5e4a7b4c0e7296b176dc3d002666 , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-secure-lkcm-4.19.69-1.ph3.x86_64.rpm | size : 24K , sha256 : 
b131d74a170fc0c8a262c6fdc1a6184e75ce65146636c3811b83f3df6bad0a23 , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-secure-4.19.69-1.ph3.x86_64.rpm | size : 23M , sha256 : 
d045bfca8307fae2f02406e0ebd191e9d1d7f52745080a352c287c112e1860cf , build time : Fri, 06 Sep 2019 02:33:18 UTC
  
linux-secure-debuginfo-4.19.69-1.ph3.x86_64.rpm | size : 204M , sha256 : 
09b141c163559a653b2645266a95ac1df3c675d96b7a19ba69fbf4fad31d1b3f , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-secure-devel-4.19.69-1.ph3.x86_64.rpm | size : 13M , sha256 : 
a8cf12da81b44e252d06a2e73e66ad985565d6dfffbbb169d94a84facbd99619 , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-secure-docs-4.19.69-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
d228f1c03711c41b1095b16685c6ae3a690f5e4a7b4c0e7296b176dc3d002666 , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-secure-lkcm-4.19.69-1.ph3.x86_64.rpm | size : 24K , sha256 : 
b131d74a170fc0c8a262c6fdc1a6184e75ce65146636c3811b83f3df6bad0a23 , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-secure-4.19.69-1.ph3.x86_64.rpm | size : 23M , sha256 : 
d045bfca8307fae2f02406e0ebd191e9d1d7f52745080a352c287c112e1860cf , build time : Fri, 06 Sep 2019 02:33:18 UTC
  
linux-secure-debuginfo-4.19.69-1.ph3.x86_64.rpm | size : 204M , sha256 : 
09b141c163559a653b2645266a95ac1df3c675d96b7a19ba69fbf4fad31d1b3f , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-secure-devel-4.19.69-1.ph3.x86_64.rpm | size : 13M , sha256 : 
a8cf12da81b44e252d06a2e73e66ad985565d6dfffbbb169d94a84facbd99619 , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-secure-docs-4.19.69-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
d228f1c03711c41b1095b16685c6ae3a690f5e4a7b4c0e7296b176dc3d002666 , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-secure-lkcm-4.19.69-1.ph3.x86_64.rpm | size : 24K , sha256 : 
b131d74a170fc0c8a262c6fdc1a6184e75ce65146636c3811b83f3df6bad0a23 , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-secure-4.19.69-1.ph3.x86_64.rpm | size : 23M , sha256 : 
d045bfca8307fae2f02406e0ebd191e9d1d7f52745080a352c287c112e1860cf , build time : Fri, 06 Sep 2019 02:33:18 UTC
  
linux-secure-debuginfo-4.19.69-1.ph3.x86_64.rpm | size : 204M , sha256 : 
09b141c163559a653b2645266a95ac1df3c675d96b7a19ba69fbf4fad31d1b3f , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-secure-devel-4.19.69-1.ph3.x86_64.rpm | size : 13M , sha256 : 
a8cf12da81b44e252d06a2e73e66ad985565d6dfffbbb169d94a84facbd99619 , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-secure-docs-4.19.69-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
d228f1c03711c41b1095b16685c6ae3a690f5e4a7b4c0e7296b176dc3d002666 , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-secure-lkcm-4.19.69-1.ph3.x86_64.rpm | size : 24K , sha256 : 
b131d74a170fc0c8a262c6fdc1a6184e75ce65146636c3811b83f3df6bad0a23 , build time : Thu, 05 Sep 2019 23:59:37 UTC
  
linux-aws-4.19.69-1.ph3.x86_64.rpm | size : 17M , sha256 : 
824693dc573a082461fa66d4a7d5b40e64e4c7c471dd089ddbbcfb0a06542562 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-debuginfo-4.19.69-1.ph3.x86_64.rpm | size : 467M , sha256 : 
56dd61662e073476dcb8c585ab770a2b95d2189c36e83d2b683d7e970fbcc352 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-devel-4.19.69-1.ph3.x86_64.rpm | size : 16M , sha256 : 
b0ec65c857d3124f8399cb6d6bfe3d7f6905aee478ac029268e8723aa2526d57 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-docs-4.19.69-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
26b0dca40de325cd2fa36588a6e16df7532d3643cb29ec27b7ce39e598497a73 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-drivers-gpu-4.19.69-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
74b6579273bc95e934904f5e490c3c7c25d2917a76a7b356b27acfc4b6664cb0 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-oprofile-4.19.69-1.ph3.x86_64.rpm | size : 32K , sha256 : 
dc035dc9f627bb55c0391cc5f9973e7a02b3ede6ef35fd7061f0d8011d143816 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-sound-4.19.69-1.ph3.x86_64.rpm | size : 240K , sha256 : 
13aa9033cb04465d599eef62f2c46b94165968268df517710166ecad5c52b688 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-4.19.69-1.ph3.x86_64.rpm | size : 17M , sha256 : 
824693dc573a082461fa66d4a7d5b40e64e4c7c471dd089ddbbcfb0a06542562 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-debuginfo-4.19.69-1.ph3.x86_64.rpm | size : 467M , sha256 : 
56dd61662e073476dcb8c585ab770a2b95d2189c36e83d2b683d7e970fbcc352 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-devel-4.19.69-1.ph3.x86_64.rpm | size : 16M , sha256 : 
b0ec65c857d3124f8399cb6d6bfe3d7f6905aee478ac029268e8723aa2526d57 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-docs-4.19.69-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
26b0dca40de325cd2fa36588a6e16df7532d3643cb29ec27b7ce39e598497a73 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-drivers-gpu-4.19.69-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
74b6579273bc95e934904f5e490c3c7c25d2917a76a7b356b27acfc4b6664cb0 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-oprofile-4.19.69-1.ph3.x86_64.rpm | size : 32K , sha256 : 
dc035dc9f627bb55c0391cc5f9973e7a02b3ede6ef35fd7061f0d8011d143816 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-sound-4.19.69-1.ph3.x86_64.rpm | size : 240K , sha256 : 
13aa9033cb04465d599eef62f2c46b94165968268df517710166ecad5c52b688 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-4.19.69-1.ph3.x86_64.rpm | size : 17M , sha256 : 
824693dc573a082461fa66d4a7d5b40e64e4c7c471dd089ddbbcfb0a06542562 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-debuginfo-4.19.69-1.ph3.x86_64.rpm | size : 467M , sha256 : 
56dd61662e073476dcb8c585ab770a2b95d2189c36e83d2b683d7e970fbcc352 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-devel-4.19.69-1.ph3.x86_64.rpm | size : 16M , sha256 : 
b0ec65c857d3124f8399cb6d6bfe3d7f6905aee478ac029268e8723aa2526d57 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-docs-4.19.69-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
26b0dca40de325cd2fa36588a6e16df7532d3643cb29ec27b7ce39e598497a73 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-drivers-gpu-4.19.69-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
74b6579273bc95e934904f5e490c3c7c25d2917a76a7b356b27acfc4b6664cb0 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-oprofile-4.19.69-1.ph3.x86_64.rpm | size : 32K , sha256 : 
dc035dc9f627bb55c0391cc5f9973e7a02b3ede6ef35fd7061f0d8011d143816 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-sound-4.19.69-1.ph3.x86_64.rpm | size : 240K , sha256 : 
13aa9033cb04465d599eef62f2c46b94165968268df517710166ecad5c52b688 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-4.19.69-1.ph3.x86_64.rpm | size : 17M , sha256 : 
824693dc573a082461fa66d4a7d5b40e64e4c7c471dd089ddbbcfb0a06542562 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-debuginfo-4.19.69-1.ph3.x86_64.rpm | size : 467M , sha256 : 
56dd61662e073476dcb8c585ab770a2b95d2189c36e83d2b683d7e970fbcc352 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-devel-4.19.69-1.ph3.x86_64.rpm | size : 16M , sha256 : 
b0ec65c857d3124f8399cb6d6bfe3d7f6905aee478ac029268e8723aa2526d57 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-docs-4.19.69-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
26b0dca40de325cd2fa36588a6e16df7532d3643cb29ec27b7ce39e598497a73 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-drivers-gpu-4.19.69-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
74b6579273bc95e934904f5e490c3c7c25d2917a76a7b356b27acfc4b6664cb0 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-oprofile-4.19.69-1.ph3.x86_64.rpm | size : 32K , sha256 : 
dc035dc9f627bb55c0391cc5f9973e7a02b3ede6ef35fd7061f0d8011d143816 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-sound-4.19.69-1.ph3.x86_64.rpm | size : 240K , sha256 : 
13aa9033cb04465d599eef62f2c46b94165968268df517710166ecad5c52b688 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-4.19.69-1.ph3.x86_64.rpm | size : 17M , sha256 : 
824693dc573a082461fa66d4a7d5b40e64e4c7c471dd089ddbbcfb0a06542562 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-debuginfo-4.19.69-1.ph3.x86_64.rpm | size : 467M , sha256 : 
56dd61662e073476dcb8c585ab770a2b95d2189c36e83d2b683d7e970fbcc352 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-devel-4.19.69-1.ph3.x86_64.rpm | size : 16M , sha256 : 
b0ec65c857d3124f8399cb6d6bfe3d7f6905aee478ac029268e8723aa2526d57 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-docs-4.19.69-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
26b0dca40de325cd2fa36588a6e16df7532d3643cb29ec27b7ce39e598497a73 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-drivers-gpu-4.19.69-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
74b6579273bc95e934904f5e490c3c7c25d2917a76a7b356b27acfc4b6664cb0 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-oprofile-4.19.69-1.ph3.x86_64.rpm | size : 32K , sha256 : 
dc035dc9f627bb55c0391cc5f9973e7a02b3ede6ef35fd7061f0d8011d143816 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-sound-4.19.69-1.ph3.x86_64.rpm | size : 240K , sha256 : 
13aa9033cb04465d599eef62f2c46b94165968268df517710166ecad5c52b688 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-4.19.69-1.ph3.x86_64.rpm | size : 17M , sha256 : 
824693dc573a082461fa66d4a7d5b40e64e4c7c471dd089ddbbcfb0a06542562 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-debuginfo-4.19.69-1.ph3.x86_64.rpm | size : 467M , sha256 : 
56dd61662e073476dcb8c585ab770a2b95d2189c36e83d2b683d7e970fbcc352 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-devel-4.19.69-1.ph3.x86_64.rpm | size : 16M , sha256 : 
b0ec65c857d3124f8399cb6d6bfe3d7f6905aee478ac029268e8723aa2526d57 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-docs-4.19.69-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
26b0dca40de325cd2fa36588a6e16df7532d3643cb29ec27b7ce39e598497a73 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-drivers-gpu-4.19.69-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
74b6579273bc95e934904f5e490c3c7c25d2917a76a7b356b27acfc4b6664cb0 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-oprofile-4.19.69-1.ph3.x86_64.rpm | size : 32K , sha256 : 
dc035dc9f627bb55c0391cc5f9973e7a02b3ede6ef35fd7061f0d8011d143816 , build time : Fri, 06 Sep 2019 00:22:48 UTC
  
linux-aws-sound-4.19.69-1.ph3.x86_64.rpm | size : 240K , sha256 : 
13aa9033cb04465d599eef62f2c46b94165968268df517710166ecad5c52b688 , build time : Fri, 06 Sep 2019 00:22:48 UTC
