



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2018-0088
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2018-08-28
  
Affected Release: 2.0

## Details
  
Updates of ['linux-aws', 'linux-secure', 'ntp', 'linux-esx', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
ntp - ['[CVE-2018-12327](https://nvd.nist.gov/vuln/detail/CVE-2018-12327)']

### Important
  
linux-aws - ['[CVE-2018-14678](https://nvd.nist.gov/vuln/detail/CVE-2018-14678)']
  
linux-secure - ['[CVE-2018-14678](https://nvd.nist.gov/vuln/detail/CVE-2018-14678)']
  
linux-esx - ['[CVE-2018-14678](https://nvd.nist.gov/vuln/detail/CVE-2018-14678)']
  
linux - ['[CVE-2018-14678](https://nvd.nist.gov/vuln/detail/CVE-2018-14678)']

### Moderate
  
linux-aws - ['[CVE-2018-15572](https://nvd.nist.gov/vuln/detail/CVE-2018-15572)', 
'[CVE-2018-3620](https://nvd.nist.gov/vuln/detail/CVE-2018-3620)']
  
linux-secure - ['[CVE-2018-15572](https://nvd.nist.gov/vuln/detail/CVE-2018-15572)', 
'[CVE-2018-3620](https://nvd.nist.gov/vuln/detail/CVE-2018-3620)']
  
linux-esx - ['[CVE-2018-15572](https://nvd.nist.gov/vuln/detail/CVE-2018-15572)', 
'[CVE-2018-3620](https://nvd.nist.gov/vuln/detail/CVE-2018-3620)']
  
linux - ['[CVE-2018-15572](https://nvd.nist.gov/vuln/detail/CVE-2018-15572)', 
'[CVE-2018-3620](https://nvd.nist.gov/vuln/detail/CVE-2018-3620)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-aws', 'linux-secure', 'linux-esx', 'linux'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
linux-aws-tools-4.9.124-1.ph2.x86_64.rpm | size : 8.2M , sha256 : 
2ecddcc85bbc3aaa18ae96a4e48aa08b44c7afe11e55f517b2fad967319c0ac7 , build time : Mon, 27 Aug 2018 20:32:37 UTC
  
linux-aws-drivers-gpu-4.9.124-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
a05eeacb9aceee02514df7f173b7291970fca6b91f6b77bc3093e103e24b9207 , build time : Mon, 27 Aug 2018 20:32:37 UTC
  
linux-aws-docs-4.9.124-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
c4af5753bcd72e786e6cc6868d5b66c446382131bf56074eed33a378484d8445 , build time : Mon, 27 Aug 2018 20:32:37 UTC
  
linux-aws-sound-4.9.124-1.ph2.x86_64.rpm | size : 260K , sha256 : 
9fec392238925d0120e49e6e4a85aa27bd50031ec13c6c7f572f7d232492a5f6 , build time : Mon, 27 Aug 2018 20:32:37 UTC
  
linux-aws-devel-4.9.124-1.ph2.x86_64.rpm | size : 11M , sha256 : 
425af02f479dfc60a96378efedc38203a1c1d8f9dca6fd584c07bf6093f8703e , build time : Mon, 27 Aug 2018 20:32:37 UTC
  
linux-aws-oprofile-4.9.124-1.ph2.x86_64.rpm | size : 36K , sha256 : 
db1e6c6b934bae6a7b5b81c2026e28f09b65da4225d422e8afc10bc3faa2a266 , build time : Mon, 27 Aug 2018 20:32:37 UTC
  
linux-aws-debuginfo-4.9.124-1.ph2.x86_64.rpm | size : 463M , sha256 : 
4738c4963d790524ae8fb0c4a68d72e5d0117e64e611768e09d8efc75aa73585 , build time : Mon, 27 Aug 2018 20:32:37 UTC
  
linux-aws-4.9.124-1.ph2.x86_64.rpm | size : 17M , sha256 : 
91d27116faeac059e8f2afd461b076ea74b3fe23635db557da660acd08cfef17 , build time : Mon, 27 Aug 2018 20:32:37 UTC
  
linux-aws-tools-4.9.124-1.ph2.x86_64.rpm | size : 8.2M , sha256 : 
2ecddcc85bbc3aaa18ae96a4e48aa08b44c7afe11e55f517b2fad967319c0ac7 , build time : Mon, 27 Aug 2018 20:32:37 UTC
  
linux-aws-drivers-gpu-4.9.124-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
a05eeacb9aceee02514df7f173b7291970fca6b91f6b77bc3093e103e24b9207 , build time : Mon, 27 Aug 2018 20:32:37 UTC
  
linux-aws-docs-4.9.124-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
c4af5753bcd72e786e6cc6868d5b66c446382131bf56074eed33a378484d8445 , build time : Mon, 27 Aug 2018 20:32:37 UTC
  
linux-aws-sound-4.9.124-1.ph2.x86_64.rpm | size : 260K , sha256 : 
9fec392238925d0120e49e6e4a85aa27bd50031ec13c6c7f572f7d232492a5f6 , build time : Mon, 27 Aug 2018 20:32:37 UTC
  
linux-aws-devel-4.9.124-1.ph2.x86_64.rpm | size : 11M , sha256 : 
425af02f479dfc60a96378efedc38203a1c1d8f9dca6fd584c07bf6093f8703e , build time : Mon, 27 Aug 2018 20:32:37 UTC
  
linux-aws-oprofile-4.9.124-1.ph2.x86_64.rpm | size : 36K , sha256 : 
db1e6c6b934bae6a7b5b81c2026e28f09b65da4225d422e8afc10bc3faa2a266 , build time : Mon, 27 Aug 2018 20:32:37 UTC
  
linux-aws-debuginfo-4.9.124-1.ph2.x86_64.rpm | size : 463M , sha256 : 
4738c4963d790524ae8fb0c4a68d72e5d0117e64e611768e09d8efc75aa73585 , build time : Mon, 27 Aug 2018 20:32:37 UTC
  
linux-aws-4.9.124-1.ph2.x86_64.rpm | size : 17M , sha256 : 
91d27116faeac059e8f2afd461b076ea74b3fe23635db557da660acd08cfef17 , build time : Mon, 27 Aug 2018 20:32:37 UTC
  
linux-secure-lkcm-4.9.124-1.ph2.x86_64.rpm | size : 24K , sha256 : 
c37b8172dde3f051f267ce50a15ccccbc6689c3c4f21bbbec236a4e7df5b8e27 , build time : Mon, 27 Aug 2018 20:26:28 UTC
  
linux-secure-debuginfo-4.9.124-1.ph2.x86_64.rpm | size : 178M , sha256 : 
fa266fa0b4d94babbdfcf422f7fdda6cacce0da1717586568c83f18037a5e503 , build time : Mon, 27 Aug 2018 20:26:28 UTC
  
linux-secure-docs-4.9.124-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
2b8dab0ad9d96c83da01ce683ff6ffc666d4e60e78cb1be91b1e084fc4b4afb6 , build time : Mon, 27 Aug 2018 20:26:28 UTC
  
linux-secure-devel-4.9.124-1.ph2.x86_64.rpm | size : 11M , sha256 : 
ab80b7226695e555675834744470977396a75085e5ede4b96e1968eefc6aeeb1 , build time : Mon, 27 Aug 2018 20:26:28 UTC
  
linux-secure-4.9.124-1.ph2.x86_64.rpm | size : 21M , sha256 : 
84c4714e5970d46502f1f5e971d37da3dc5cb074c4c3e05f3722d2303e7b1177 , build time : Mon, 27 Aug 2018 22:27:54 UTC
  
linux-secure-lkcm-4.9.124-1.ph2.x86_64.rpm | size : 24K , sha256 : 
c37b8172dde3f051f267ce50a15ccccbc6689c3c4f21bbbec236a4e7df5b8e27 , build time : Mon, 27 Aug 2018 20:26:28 UTC
  
linux-secure-debuginfo-4.9.124-1.ph2.x86_64.rpm | size : 178M , sha256 : 
fa266fa0b4d94babbdfcf422f7fdda6cacce0da1717586568c83f18037a5e503 , build time : Mon, 27 Aug 2018 20:26:28 UTC
  
linux-secure-docs-4.9.124-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
2b8dab0ad9d96c83da01ce683ff6ffc666d4e60e78cb1be91b1e084fc4b4afb6 , build time : Mon, 27 Aug 2018 20:26:28 UTC
  
linux-secure-devel-4.9.124-1.ph2.x86_64.rpm | size : 11M , sha256 : 
ab80b7226695e555675834744470977396a75085e5ede4b96e1968eefc6aeeb1 , build time : Mon, 27 Aug 2018 20:26:28 UTC
  
linux-secure-4.9.124-1.ph2.x86_64.rpm | size : 21M , sha256 : 
84c4714e5970d46502f1f5e971d37da3dc5cb074c4c3e05f3722d2303e7b1177 , build time : Mon, 27 Aug 2018 22:27:54 UTC
  
ntp-debuginfo-4.2.8p12-1.ph2.x86_64.rpm | size : 4.2M , sha256 : 
e6c25b8644b79e326232f46e58d9636bfa82c2cb824b02e5da9af405f5b9e9f4 , build time : Mon, 27 Aug 2018 19:13:55 UTC
  
ntp-perl-4.2.8p12-1.ph2.x86_64.rpm | size : 28K , sha256 : 
40b5d7a5215d581d635cf2fbfde7fbed0b603d18648913fac76df93d5145bb63 , build time : Mon, 27 Aug 2018 19:13:55 UTC
  
ntpstat-4.2.8p12-1.ph2.x86_64.rpm | size : 16K , sha256 : 
e411337280ee3a3d0412062338464cac8de0946b383246824291e98cf31f8ee4 , build time : Mon, 27 Aug 2018 19:13:55 UTC
  
ntp-4.2.8p12-1.ph2.x86_64.rpm | size : 3.5M , sha256 : 821f32687e5f97678273745dee3e43efb004fa13eb06b44b9f01e29fad19ef16 
, build time : Mon, 27 Aug 2018 19:13:55 UTC
  
linux-esx-devel-4.9.124-1.ph2.x86_64.rpm | size : 11M , sha256 : 
040a252108c03ae9f4d92c51bff5e9fe623215d855b5319e3fb73cc7e0769254 , build time : Mon, 27 Aug 2018 20:20:50 UTC
  
linux-esx-debuginfo-4.9.124-1.ph2.x86_64.rpm | size : 202M , sha256 : 
ee2630c4006b34fbef6b10f1159729170a43c5aa20bb0a0acf343f7ea26d03fa , build time : Mon, 27 Aug 2018 20:20:50 UTC
  
linux-esx-4.9.124-1.ph2.x86_64.rpm | size : 8.8M , sha256 : 
6e5e50c9e68bc7740c49bf37961cce0f41720a1d8d66f41717aed276a5f26737 , build time : Mon, 27 Aug 2018 22:27:36 UTC
  
linux-esx-docs-4.9.124-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
70b2883ea322f0cc536c988ad632703a17e2bbd16870a397fd5a1e50fa0ebfa0 , build time : Mon, 27 Aug 2018 20:20:50 UTC
  
linux-esx-devel-4.9.124-1.ph2.x86_64.rpm | size : 11M , sha256 : 
040a252108c03ae9f4d92c51bff5e9fe623215d855b5319e3fb73cc7e0769254 , build time : Mon, 27 Aug 2018 20:20:50 UTC
  
linux-esx-debuginfo-4.9.124-1.ph2.x86_64.rpm | size : 202M , sha256 : 
ee2630c4006b34fbef6b10f1159729170a43c5aa20bb0a0acf343f7ea26d03fa , build time : Mon, 27 Aug 2018 20:20:50 UTC
  
linux-esx-4.9.124-1.ph2.x86_64.rpm | size : 8.8M , sha256 : 
6e5e50c9e68bc7740c49bf37961cce0f41720a1d8d66f41717aed276a5f26737 , build time : Mon, 27 Aug 2018 22:27:36 UTC
  
linux-esx-docs-4.9.124-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
70b2883ea322f0cc536c988ad632703a17e2bbd16870a397fd5a1e50fa0ebfa0 , build time : Mon, 27 Aug 2018 20:20:50 UTC
  
linux-secure-lkcm-4.9.124-1.ph2.x86_64.rpm | size : 24K , sha256 : 
c37b8172dde3f051f267ce50a15ccccbc6689c3c4f21bbbec236a4e7df5b8e27 , build time : Mon, 27 Aug 2018 20:26:28 UTC
  
linux-aws-tools-4.9.124-1.ph2.x86_64.rpm | size : 8.2M , sha256 : 
2ecddcc85bbc3aaa18ae96a4e48aa08b44c7afe11e55f517b2fad967319c0ac7 , build time : Mon, 27 Aug 2018 20:32:37 UTC
  
linux-api-headers-4.9.124-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
9b7ebcb25bbeec7ad2c9a42bab4e174c0c2cccd81009d3056d5e9960c12596d0 , build time : Wed, 05 Sep 2018 13:19:39 UTC
  
linux-aws-oprofile-4.9.124-1.ph2.x86_64.rpm | size : 36K , sha256 : 
db1e6c6b934bae6a7b5b81c2026e28f09b65da4225d422e8afc10bc3faa2a266 , build time : Mon, 27 Aug 2018 20:32:37 UTC
  
linux-esx-devel-4.9.124-1.ph2.x86_64.rpm | size : 11M , sha256 : 
040a252108c03ae9f4d92c51bff5e9fe623215d855b5319e3fb73cc7e0769254 , build time : Mon, 27 Aug 2018 20:20:50 UTC
  
linux-debuginfo-4.9.124-1.ph2.x86_64.rpm | size : 472M , sha256 : 
544fe0bd2d6b8d5faceb09b7dc4f89a09436aea5ee2d2f0ee917679bb5180209 , build time : Mon, 27 Aug 2018 20:33:11 UTC
  
linux-docs-4.9.124-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
07e4a3acd10b188079c6ae6b34fc2acab8ca1b83b9b227f86905bb62913798ce , build time : Mon, 27 Aug 2018 20:33:11 UTC
  
linux-drivers-gpu-4.9.124-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
76e40af91aaa000277ace446153da2770edf7bae60ce9eb1ee10be1be1cddb60 , build time : Mon, 27 Aug 2018 20:33:11 UTC
  
linux-sound-4.9.124-1.ph2.x86_64.rpm | size : 268K , sha256 : 
ad214052b8049594aaed41c1cd0292097099aca19aa73fd2aba20dae55b248bc , build time : Mon, 27 Aug 2018 20:33:11 UTC
  
linux-aws-docs-4.9.124-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
c4af5753bcd72e786e6cc6868d5b66c446382131bf56074eed33a378484d8445 , build time : Mon, 27 Aug 2018 20:32:37 UTC
  
linux-aws-sound-4.9.124-1.ph2.x86_64.rpm | size : 260K , sha256 : 
9fec392238925d0120e49e6e4a85aa27bd50031ec13c6c7f572f7d232492a5f6 , build time : Mon, 27 Aug 2018 20:32:37 UTC
  
linux-4.9.124-1.ph2.x86_64.rpm | size : 20M , sha256 : 030d27d787815f8d2ecf387dd9c82380f9d9edd50966599c0e74c0906cbd8f52 
, build time : Mon, 27 Aug 2018 22:27:12 UTC
  
linux-aws-devel-4.9.124-1.ph2.x86_64.rpm | size : 11M , sha256 : 
425af02f479dfc60a96378efedc38203a1c1d8f9dca6fd584c07bf6093f8703e , build time : Mon, 27 Aug 2018 20:32:37 UTC
  
linux-esx-4.9.124-1.ph2.x86_64.rpm | size : 8.8M , sha256 : 
6e5e50c9e68bc7740c49bf37961cce0f41720a1d8d66f41717aed276a5f26737 , build time : Mon, 27 Aug 2018 22:27:36 UTC
  
linux-secure-4.9.124-1.ph2.x86_64.rpm | size : 21M , sha256 : 
84c4714e5970d46502f1f5e971d37da3dc5cb074c4c3e05f3722d2303e7b1177 , build time : Mon, 27 Aug 2018 22:27:54 UTC
  
linux-esx-docs-4.9.124-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
70b2883ea322f0cc536c988ad632703a17e2bbd16870a397fd5a1e50fa0ebfa0 , build time : Mon, 27 Aug 2018 20:20:50 UTC
  
linux-secure-debuginfo-4.9.124-1.ph2.x86_64.rpm | size : 178M , sha256 : 
fa266fa0b4d94babbdfcf422f7fdda6cacce0da1717586568c83f18037a5e503 , build time : Mon, 27 Aug 2018 20:26:28 UTC
  
linux-esx-debuginfo-4.9.124-1.ph2.x86_64.rpm | size : 202M , sha256 : 
ee2630c4006b34fbef6b10f1159729170a43c5aa20bb0a0acf343f7ea26d03fa , build time : Mon, 27 Aug 2018 20:20:50 UTC
  
linux-secure-devel-4.9.124-1.ph2.x86_64.rpm | size : 11M , sha256 : 
ab80b7226695e555675834744470977396a75085e5ede4b96e1968eefc6aeeb1 , build time : Mon, 27 Aug 2018 20:26:28 UTC
  
linux-oprofile-4.9.124-1.ph2.x86_64.rpm | size : 48K , sha256 : 
efd537e70a50a6f3bb167acf7ed925a51a35e389c17e534552c34150a6d45e8a , build time : Mon, 27 Aug 2018 20:33:11 UTC
  
linux-secure-docs-4.9.124-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
2b8dab0ad9d96c83da01ce683ff6ffc666d4e60e78cb1be91b1e084fc4b4afb6 , build time : Mon, 27 Aug 2018 20:26:28 UTC
  
linux-aws-drivers-gpu-4.9.124-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
a05eeacb9aceee02514df7f173b7291970fca6b91f6b77bc3093e103e24b9207 , build time : Mon, 27 Aug 2018 20:32:37 UTC
  
linux-tools-4.9.124-1.ph2.x86_64.rpm | size : 8.2M , sha256 : 
2e1c30d975443cfc0ae26893c32af631b8b72bca52565626b81dad2fbcdf260d , build time : Mon, 27 Aug 2018 20:33:11 UTC
  
linux-devel-4.9.124-1.ph2.x86_64.rpm | size : 11M , sha256 : 
2c9f3e255e3b157cf507f7054f7b11e59d6e603276c58ff51e60a5489531c0c0 , build time : Mon, 27 Aug 2018 20:33:11 UTC
  
linux-aws-debuginfo-4.9.124-1.ph2.x86_64.rpm | size : 463M , sha256 : 
4738c4963d790524ae8fb0c4a68d72e5d0117e64e611768e09d8efc75aa73585 , build time : Mon, 27 Aug 2018 20:32:37 UTC
  
linux-aws-4.9.124-1.ph2.x86_64.rpm | size : 17M , sha256 : 
91d27116faeac059e8f2afd461b076ea74b3fe23635db557da660acd08cfef17 , build time : Mon, 27 Aug 2018 20:32:37 UTC
  
linux-secure-lkcm-4.9.124-1.ph2.x86_64.rpm | size : 24K , sha256 : 
c37b8172dde3f051f267ce50a15ccccbc6689c3c4f21bbbec236a4e7df5b8e27 , build time : Mon, 27 Aug 2018 20:26:28 UTC
  
linux-aws-tools-4.9.124-1.ph2.x86_64.rpm | size : 8.2M , sha256 : 
2ecddcc85bbc3aaa18ae96a4e48aa08b44c7afe11e55f517b2fad967319c0ac7 , build time : Mon, 27 Aug 2018 20:32:37 UTC
  
linux-api-headers-4.9.124-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
9b7ebcb25bbeec7ad2c9a42bab4e174c0c2cccd81009d3056d5e9960c12596d0 , build time : Wed, 05 Sep 2018 13:19:39 UTC
  
linux-aws-oprofile-4.9.124-1.ph2.x86_64.rpm | size : 36K , sha256 : 
db1e6c6b934bae6a7b5b81c2026e28f09b65da4225d422e8afc10bc3faa2a266 , build time : Mon, 27 Aug 2018 20:32:37 UTC
  
linux-esx-devel-4.9.124-1.ph2.x86_64.rpm | size : 11M , sha256 : 
040a252108c03ae9f4d92c51bff5e9fe623215d855b5319e3fb73cc7e0769254 , build time : Mon, 27 Aug 2018 20:20:50 UTC
  
linux-debuginfo-4.9.124-1.ph2.x86_64.rpm | size : 472M , sha256 : 
544fe0bd2d6b8d5faceb09b7dc4f89a09436aea5ee2d2f0ee917679bb5180209 , build time : Mon, 27 Aug 2018 20:33:11 UTC
  
linux-docs-4.9.124-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
07e4a3acd10b188079c6ae6b34fc2acab8ca1b83b9b227f86905bb62913798ce , build time : Mon, 27 Aug 2018 20:33:11 UTC
  
linux-drivers-gpu-4.9.124-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
76e40af91aaa000277ace446153da2770edf7bae60ce9eb1ee10be1be1cddb60 , build time : Mon, 27 Aug 2018 20:33:11 UTC
  
linux-sound-4.9.124-1.ph2.x86_64.rpm | size : 268K , sha256 : 
ad214052b8049594aaed41c1cd0292097099aca19aa73fd2aba20dae55b248bc , build time : Mon, 27 Aug 2018 20:33:11 UTC
  
linux-aws-docs-4.9.124-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
c4af5753bcd72e786e6cc6868d5b66c446382131bf56074eed33a378484d8445 , build time : Mon, 27 Aug 2018 20:32:37 UTC
  
linux-aws-sound-4.9.124-1.ph2.x86_64.rpm | size : 260K , sha256 : 
9fec392238925d0120e49e6e4a85aa27bd50031ec13c6c7f572f7d232492a5f6 , build time : Mon, 27 Aug 2018 20:32:37 UTC
  
linux-4.9.124-1.ph2.x86_64.rpm | size : 20M , sha256 : 030d27d787815f8d2ecf387dd9c82380f9d9edd50966599c0e74c0906cbd8f52 
, build time : Mon, 27 Aug 2018 22:27:12 UTC
  
linux-aws-devel-4.9.124-1.ph2.x86_64.rpm | size : 11M , sha256 : 
425af02f479dfc60a96378efedc38203a1c1d8f9dca6fd584c07bf6093f8703e , build time : Mon, 27 Aug 2018 20:32:37 UTC
  
linux-esx-4.9.124-1.ph2.x86_64.rpm | size : 8.8M , sha256 : 
6e5e50c9e68bc7740c49bf37961cce0f41720a1d8d66f41717aed276a5f26737 , build time : Mon, 27 Aug 2018 22:27:36 UTC
  
linux-secure-4.9.124-1.ph2.x86_64.rpm | size : 21M , sha256 : 
84c4714e5970d46502f1f5e971d37da3dc5cb074c4c3e05f3722d2303e7b1177 , build time : Mon, 27 Aug 2018 22:27:54 UTC
  
linux-esx-docs-4.9.124-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
70b2883ea322f0cc536c988ad632703a17e2bbd16870a397fd5a1e50fa0ebfa0 , build time : Mon, 27 Aug 2018 20:20:50 UTC
  
linux-secure-debuginfo-4.9.124-1.ph2.x86_64.rpm | size : 178M , sha256 : 
fa266fa0b4d94babbdfcf422f7fdda6cacce0da1717586568c83f18037a5e503 , build time : Mon, 27 Aug 2018 20:26:28 UTC
  
linux-esx-debuginfo-4.9.124-1.ph2.x86_64.rpm | size : 202M , sha256 : 
ee2630c4006b34fbef6b10f1159729170a43c5aa20bb0a0acf343f7ea26d03fa , build time : Mon, 27 Aug 2018 20:20:50 UTC
  
linux-secure-devel-4.9.124-1.ph2.x86_64.rpm | size : 11M , sha256 : 
ab80b7226695e555675834744470977396a75085e5ede4b96e1968eefc6aeeb1 , build time : Mon, 27 Aug 2018 20:26:28 UTC
  
linux-oprofile-4.9.124-1.ph2.x86_64.rpm | size : 48K , sha256 : 
efd537e70a50a6f3bb167acf7ed925a51a35e389c17e534552c34150a6d45e8a , build time : Mon, 27 Aug 2018 20:33:11 UTC
  
linux-secure-docs-4.9.124-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
2b8dab0ad9d96c83da01ce683ff6ffc666d4e60e78cb1be91b1e084fc4b4afb6 , build time : Mon, 27 Aug 2018 20:26:28 UTC
  
linux-aws-drivers-gpu-4.9.124-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
a05eeacb9aceee02514df7f173b7291970fca6b91f6b77bc3093e103e24b9207 , build time : Mon, 27 Aug 2018 20:32:37 UTC
  
linux-tools-4.9.124-1.ph2.x86_64.rpm | size : 8.2M , sha256 : 
2e1c30d975443cfc0ae26893c32af631b8b72bca52565626b81dad2fbcdf260d , build time : Mon, 27 Aug 2018 20:33:11 UTC
  
linux-devel-4.9.124-1.ph2.x86_64.rpm | size : 11M , sha256 : 
2c9f3e255e3b157cf507f7054f7b11e59d6e603276c58ff51e60a5489531c0c0 , build time : Mon, 27 Aug 2018 20:33:11 UTC
  
linux-aws-debuginfo-4.9.124-1.ph2.x86_64.rpm | size : 463M , sha256 : 
4738c4963d790524ae8fb0c4a68d72e5d0117e64e611768e09d8efc75aa73585 , build time : Mon, 27 Aug 2018 20:32:37 UTC
  
linux-aws-4.9.124-1.ph2.x86_64.rpm | size : 17M , sha256 : 
91d27116faeac059e8f2afd461b076ea74b3fe23635db557da660acd08cfef17 , build time : Mon, 27 Aug 2018 20:32:37 UTC
