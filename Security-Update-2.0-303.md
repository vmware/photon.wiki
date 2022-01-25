



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2020-0303
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2020-12-01
  
Affected Release: 2.0

## Details
  
Updates of ['linux-aws', 'glibc', 'linux-secure', 'linux-esx', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-aws - ['[CVE-2020-14351](https://nvd.nist.gov/vuln/detail/CVE-2020-14351)', 
'[CVE-2020-27815](https://nvd.nist.gov/vuln/detail/CVE-2020-27815)']
  
linux-secure - ['[CVE-2020-14351](https://nvd.nist.gov/vuln/detail/CVE-2020-14351)']
  
linux-esx - ['[CVE-2020-14351](https://nvd.nist.gov/vuln/detail/CVE-2020-14351)']
  
linux - ['[CVE-2020-14351](https://nvd.nist.gov/vuln/detail/CVE-2020-14351)']

### Moderate
  
linux-aws - ['[CVE-2020-27675](https://nvd.nist.gov/vuln/detail/CVE-2020-27675)', 
'[CVE-2020-27673](https://nvd.nist.gov/vuln/detail/CVE-2020-27673)']
  
glibc - ['[CVE-2019-7309](https://nvd.nist.gov/vuln/detail/CVE-2019-7309)']
  
linux-secure - ['[CVE-2020-27675](https://nvd.nist.gov/vuln/detail/CVE-2020-27675)', 
'[CVE-2020-27673](https://nvd.nist.gov/vuln/detail/CVE-2020-27673)']
  
linux-esx - ['[CVE-2020-27675](https://nvd.nist.gov/vuln/detail/CVE-2020-27675)', 
'[CVE-2020-27673](https://nvd.nist.gov/vuln/detail/CVE-2020-27673)']
  
linux - ['[CVE-2020-27675](https://nvd.nist.gov/vuln/detail/CVE-2020-27675)', 
'[CVE-2020-27673](https://nvd.nist.gov/vuln/detail/CVE-2020-27673)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-aws', 'glibc', 'linux-secure', 'linux-esx', 'linux'] after updating, a reboot is required for
 taking effect.
## Updated Packages Information
  
linux-aws-devel-4.9.246-1.ph2.x86_64.rpm | size : 11M , sha256 : 
ca6ef1b6929891d1b59236f73bedba30704add539ee3f8957b66e73897e4ba67 , build time : Thu, 03 Dec 2020 03:31:00 UTC
  
linux-aws-4.9.246-1.ph2.x86_64.rpm | size : 17M , sha256 : 
8676fb4ccc52e31059c0d16875c8f46350319907292f076f999b534c2845772a , build time : Thu, 03 Dec 2020 03:31:00 UTC
  
linux-aws-oprofile-4.9.246-1.ph2.x86_64.rpm | size : 40K , sha256 : 
cc43e64de549e378468c8b1f4f3e72d2438efd3a3582120c9ef923bb7f735a1f , build time : Thu, 03 Dec 2020 03:31:00 UTC
  
linux-aws-docs-4.9.246-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
8020da3e19e5531d61f10f87d5c668ca71fffed3b4d7c21b4670faa50e6c3853 , build time : Thu, 03 Dec 2020 03:31:00 UTC
  
linux-aws-drivers-gpu-4.9.246-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
38e131fe6bac0377054c5a6b660c4a1544100efc2c1c38490b3b30bf1c3e3a60 , build time : Thu, 03 Dec 2020 03:31:00 UTC
  
linux-aws-sound-4.9.246-1.ph2.x86_64.rpm | size : 268K , sha256 : 
3468da43a1e10f9a73e6c920d64fbe7fd8e2738aa41b31e520c09724a2ef8504 , build time : Thu, 03 Dec 2020 03:31:00 UTC
  
linux-aws-devel-4.9.246-1.ph2.x86_64.rpm | size : 11M , sha256 : 
ca6ef1b6929891d1b59236f73bedba30704add539ee3f8957b66e73897e4ba67 , build time : Thu, 03 Dec 2020 03:31:00 UTC
  
linux-aws-4.9.246-1.ph2.x86_64.rpm | size : 17M , sha256 : 
8676fb4ccc52e31059c0d16875c8f46350319907292f076f999b534c2845772a , build time : Thu, 03 Dec 2020 03:31:00 UTC
  
linux-aws-oprofile-4.9.246-1.ph2.x86_64.rpm | size : 40K , sha256 : 
cc43e64de549e378468c8b1f4f3e72d2438efd3a3582120c9ef923bb7f735a1f , build time : Thu, 03 Dec 2020 03:31:00 UTC
  
linux-aws-docs-4.9.246-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
8020da3e19e5531d61f10f87d5c668ca71fffed3b4d7c21b4670faa50e6c3853 , build time : Thu, 03 Dec 2020 03:31:00 UTC
  
linux-aws-drivers-gpu-4.9.246-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
38e131fe6bac0377054c5a6b660c4a1544100efc2c1c38490b3b30bf1c3e3a60 , build time : Thu, 03 Dec 2020 03:31:00 UTC
  
linux-aws-sound-4.9.246-1.ph2.x86_64.rpm | size : 268K , sha256 : 
3468da43a1e10f9a73e6c920d64fbe7fd8e2738aa41b31e520c09724a2ef8504 , build time : Thu, 03 Dec 2020 03:31:00 UTC
  
glibc-tools-2.26-19.ph2.x86_64.rpm | size : 396K , sha256 : 
d9dc1e5a89434650db28ffaf6e13450646b736c9fdc948b99d6010d0cc7db4d4 , build time : Thu, 03 Dec 2020 02:54:04 UTC
  
glibc-devel-2.26-19.ph2.x86_64.rpm | size : 3.0M , sha256 : 
bb757d68b0dc7c2bb7e9125c420a3a368058921a1315981b1ee445475fa73f31 , build time : Thu, 03 Dec 2020 02:54:04 UTC
  
glibc-iconv-2.26-19.ph2.x86_64.rpm | size : 2.6M , sha256 : 
a80bbb3a7909a9a9aff5c256fbf415e1f85740e7af393dd2ebaeae3d3aa49dd0 , build time : Thu, 03 Dec 2020 02:54:04 UTC
  
glibc-i18n-2.26-19.ph2.x86_64.rpm | size : 3.4M , sha256 : 
0758af6bfa72875d629b8e723617198529154cfafc2128fdf3f18f8e277ab7d5 , build time : Thu, 03 Dec 2020 02:54:04 UTC
  
glibc-nscd-2.26-19.ph2.x86_64.rpm | size : 80K , sha256 : 
1a2badd76ff02235cf16f91b50875f3ac2b5ed8c7bc7d5d0ddf46d3895c0c16e , build time : Thu, 03 Dec 2020 02:54:04 UTC
  
glibc-lang-2.26-19.ph2.x86_64.rpm | size : 1.4M , sha256 : 
2e3df2e1bb73b9a873848594d2ce37091362698364bd90e38eb4fd52fef22c4c , build time : Thu, 03 Dec 2020 02:54:04 UTC
  
glibc-2.26-19.ph2.x86_64.rpm | size : 3.5M , sha256 : 73d6b71bccf522a0dd2236496c457d04a759017a3f70fb24ab9cb3744b498ea2 ,
 build time : Thu, 03 Dec 2020 02:54:04 UTC
  
linux-secure-devel-4.9.246-1.ph2.x86_64.rpm | size : 11M , sha256 : 
c437814f83f4f27daf987b70204c55e0faed08db4b817bc495e1e70ed5f8b026 , build time : Thu, 03 Dec 2020 03:27:34 UTC
  
linux-secure-lkcm-4.9.246-1.ph2.x86_64.rpm | size : 32K , sha256 : 
0b87c8bc97afaf337c2429722c0c61a19cf24e6eb7d23d25bd31dea71abab801 , build time : Thu, 03 Dec 2020 03:27:34 UTC
  
linux-secure-4.9.246-1.ph2.x86_64.rpm | size : 22M , sha256 : 
3bd175cc563d05804064e71adaedd10e74f7598b102a0b9b2ff56941ea20e3c7 , build time : Thu, 03 Dec 2020 04:28:42 UTC
  
linux-secure-docs-4.9.246-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
fe73fb0785a6b76435725214dfa72ec050f267144b1810809dc4d30149b5166f , build time : Thu, 03 Dec 2020 03:27:34 UTC
  
linux-secure-devel-4.9.246-1.ph2.x86_64.rpm | size : 11M , sha256 : 
c437814f83f4f27daf987b70204c55e0faed08db4b817bc495e1e70ed5f8b026 , build time : Thu, 03 Dec 2020 03:27:34 UTC
  
linux-secure-lkcm-4.9.246-1.ph2.x86_64.rpm | size : 32K , sha256 : 
0b87c8bc97afaf337c2429722c0c61a19cf24e6eb7d23d25bd31dea71abab801 , build time : Thu, 03 Dec 2020 03:27:34 UTC
  
linux-secure-4.9.246-1.ph2.x86_64.rpm | size : 22M , sha256 : 
3bd175cc563d05804064e71adaedd10e74f7598b102a0b9b2ff56941ea20e3c7 , build time : Thu, 03 Dec 2020 04:28:42 UTC
  
linux-secure-docs-4.9.246-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
fe73fb0785a6b76435725214dfa72ec050f267144b1810809dc4d30149b5166f , build time : Thu, 03 Dec 2020 03:27:34 UTC
  
linux-esx-docs-4.9.246-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
f0fe072f7ac8e63693357b8d13dffd9a4dbfd31364da40da7a01ba77e71b47c5 , build time : Thu, 03 Dec 2020 03:25:59 UTC
  
linux-esx-devel-4.9.246-1.ph2.x86_64.rpm | size : 11M , sha256 : 
a812826bed380757ad78aa474f6e8f69b3929aaa1bf4428676408efa57b1c9b4 , build time : Thu, 03 Dec 2020 03:25:59 UTC
  
linux-esx-4.9.246-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
59cceb9186e681a02f460f15fab9f6b6ffa2d58d01d4a00c1322926dc4a3a074 , build time : Thu, 03 Dec 2020 04:29:32 UTC
  
linux-esx-docs-4.9.246-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
f0fe072f7ac8e63693357b8d13dffd9a4dbfd31364da40da7a01ba77e71b47c5 , build time : Thu, 03 Dec 2020 03:25:59 UTC
  
linux-esx-devel-4.9.246-1.ph2.x86_64.rpm | size : 11M , sha256 : 
a812826bed380757ad78aa474f6e8f69b3929aaa1bf4428676408efa57b1c9b4 , build time : Thu, 03 Dec 2020 03:25:59 UTC
  
linux-esx-4.9.246-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
59cceb9186e681a02f460f15fab9f6b6ffa2d58d01d4a00c1322926dc4a3a074 , build time : Thu, 03 Dec 2020 04:29:32 UTC
  
linux-tools-4.9.246-1.ph2.x86_64.rpm | size : 8.3M , sha256 : 
f6c08b0e6c852bd0d269d667b43bdd0ce1de5c901df73515b57b494ed61e0312 , build time : Thu, 03 Dec 2020 03:32:33 UTC
  
linux-esx-devel-4.9.246-1.ph2.x86_64.rpm | size : 11M , sha256 : 
a812826bed380757ad78aa474f6e8f69b3929aaa1bf4428676408efa57b1c9b4 , build time : Thu, 03 Dec 2020 03:25:59 UTC
  
linux-aws-drivers-gpu-4.9.246-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
38e131fe6bac0377054c5a6b660c4a1544100efc2c1c38490b3b30bf1c3e3a60 , build time : Thu, 03 Dec 2020 03:31:00 UTC
  
linux-secure-docs-4.9.246-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
fe73fb0785a6b76435725214dfa72ec050f267144b1810809dc4d30149b5166f , build time : Thu, 03 Dec 2020 03:27:34 UTC
  
linux-devel-4.9.246-1.ph2.x86_64.rpm | size : 11M , sha256 : 
a9a330c7105e3709ee0114dcdf070b0c689ff5641d33d049843679112d3075e7 , build time : Thu, 03 Dec 2020 03:32:33 UTC
  
linux-drivers-gpu-4.9.246-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
f2cff37502045a4ece88e78515fab1af8e2ca37bd93c0a577d6a420deecde2a3 , build time : Thu, 03 Dec 2020 03:32:33 UTC
  
linux-esx-4.9.246-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
59cceb9186e681a02f460f15fab9f6b6ffa2d58d01d4a00c1322926dc4a3a074 , build time : Thu, 03 Dec 2020 04:29:32 UTC
  
linux-esx-docs-4.9.246-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
f0fe072f7ac8e63693357b8d13dffd9a4dbfd31364da40da7a01ba77e71b47c5 , build time : Thu, 03 Dec 2020 03:25:59 UTC
  
linux-aws-oprofile-4.9.246-1.ph2.x86_64.rpm | size : 40K , sha256 : 
cc43e64de549e378468c8b1f4f3e72d2438efd3a3582120c9ef923bb7f735a1f , build time : Thu, 03 Dec 2020 03:31:00 UTC
  
linux-sound-4.9.246-1.ph2.x86_64.rpm | size : 276K , sha256 : 
01dd7235862b854539bd628374ed99e2e9b1cd1724256bf4250953931171027a , build time : Thu, 03 Dec 2020 03:32:33 UTC
  
linux-oprofile-4.9.246-1.ph2.x86_64.rpm | size : 52K , sha256 : 
de806c8951f855f845eda1b87ef00ee66816bb0c1f4bbd4c026278e8ec436ff9 , build time : Thu, 03 Dec 2020 03:32:33 UTC
  
linux-aws-devel-4.9.246-1.ph2.x86_64.rpm | size : 11M , sha256 : 
ca6ef1b6929891d1b59236f73bedba30704add539ee3f8957b66e73897e4ba67 , build time : Thu, 03 Dec 2020 03:31:00 UTC
  
linux-aws-4.9.246-1.ph2.x86_64.rpm | size : 17M , sha256 : 
8676fb4ccc52e31059c0d16875c8f46350319907292f076f999b534c2845772a , build time : Thu, 03 Dec 2020 03:31:00 UTC
  
linux-4.9.246-1.ph2.x86_64.rpm | size : 20M , sha256 : 6fbe3c2377d30b2e78f03787d8266126d63c0952b073f7710f7ef55da79beae3 
, build time : Thu, 03 Dec 2020 04:29:09 UTC
  
linux-aws-docs-4.9.246-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
8020da3e19e5531d61f10f87d5c668ca71fffed3b4d7c21b4670faa50e6c3853 , build time : Thu, 03 Dec 2020 03:31:00 UTC
  
linux-secure-4.9.246-1.ph2.x86_64.rpm | size : 22M , sha256 : 
3bd175cc563d05804064e71adaedd10e74f7598b102a0b9b2ff56941ea20e3c7 , build time : Thu, 03 Dec 2020 04:28:42 UTC
  
linux-docs-4.9.246-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
5650ee4755f74b8a14ff255f5f14cf5024226b333b896eb56ce2fd1b4d4b892c , build time : Thu, 03 Dec 2020 03:32:33 UTC
  
linux-api-headers-4.9.246-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
5fb87decc333ec2a32164a3ac3026318526d549d917209184d503cf8218b7eb8 , build time : Thu, 03 Dec 2020 02:47:38 UTC
  
linux-secure-lkcm-4.9.246-1.ph2.x86_64.rpm | size : 32K , sha256 : 
0b87c8bc97afaf337c2429722c0c61a19cf24e6eb7d23d25bd31dea71abab801 , build time : Thu, 03 Dec 2020 03:27:34 UTC
  
linux-aws-sound-4.9.246-1.ph2.x86_64.rpm | size : 268K , sha256 : 
3468da43a1e10f9a73e6c920d64fbe7fd8e2738aa41b31e520c09724a2ef8504 , build time : Thu, 03 Dec 2020 03:31:00 UTC
  
linux-secure-devel-4.9.246-1.ph2.x86_64.rpm | size : 11M , sha256 : 
c437814f83f4f27daf987b70204c55e0faed08db4b817bc495e1e70ed5f8b026 , build time : Thu, 03 Dec 2020 03:27:34 UTC
  
linux-tools-4.9.246-1.ph2.x86_64.rpm | size : 8.3M , sha256 : 
f6c08b0e6c852bd0d269d667b43bdd0ce1de5c901df73515b57b494ed61e0312 , build time : Thu, 03 Dec 2020 03:32:33 UTC
  
linux-esx-devel-4.9.246-1.ph2.x86_64.rpm | size : 11M , sha256 : 
a812826bed380757ad78aa474f6e8f69b3929aaa1bf4428676408efa57b1c9b4 , build time : Thu, 03 Dec 2020 03:25:59 UTC
  
linux-aws-drivers-gpu-4.9.246-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
38e131fe6bac0377054c5a6b660c4a1544100efc2c1c38490b3b30bf1c3e3a60 , build time : Thu, 03 Dec 2020 03:31:00 UTC
  
linux-secure-docs-4.9.246-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
fe73fb0785a6b76435725214dfa72ec050f267144b1810809dc4d30149b5166f , build time : Thu, 03 Dec 2020 03:27:34 UTC
  
linux-devel-4.9.246-1.ph2.x86_64.rpm | size : 11M , sha256 : 
a9a330c7105e3709ee0114dcdf070b0c689ff5641d33d049843679112d3075e7 , build time : Thu, 03 Dec 2020 03:32:33 UTC
  
linux-drivers-gpu-4.9.246-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
f2cff37502045a4ece88e78515fab1af8e2ca37bd93c0a577d6a420deecde2a3 , build time : Thu, 03 Dec 2020 03:32:33 UTC
  
linux-esx-4.9.246-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
59cceb9186e681a02f460f15fab9f6b6ffa2d58d01d4a00c1322926dc4a3a074 , build time : Thu, 03 Dec 2020 04:29:32 UTC
  
linux-esx-docs-4.9.246-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
f0fe072f7ac8e63693357b8d13dffd9a4dbfd31364da40da7a01ba77e71b47c5 , build time : Thu, 03 Dec 2020 03:25:59 UTC
  
linux-aws-oprofile-4.9.246-1.ph2.x86_64.rpm | size : 40K , sha256 : 
cc43e64de549e378468c8b1f4f3e72d2438efd3a3582120c9ef923bb7f735a1f , build time : Thu, 03 Dec 2020 03:31:00 UTC
  
linux-sound-4.9.246-1.ph2.x86_64.rpm | size : 276K , sha256 : 
01dd7235862b854539bd628374ed99e2e9b1cd1724256bf4250953931171027a , build time : Thu, 03 Dec 2020 03:32:33 UTC
  
linux-oprofile-4.9.246-1.ph2.x86_64.rpm | size : 52K , sha256 : 
de806c8951f855f845eda1b87ef00ee66816bb0c1f4bbd4c026278e8ec436ff9 , build time : Thu, 03 Dec 2020 03:32:33 UTC
  
linux-aws-devel-4.9.246-1.ph2.x86_64.rpm | size : 11M , sha256 : 
ca6ef1b6929891d1b59236f73bedba30704add539ee3f8957b66e73897e4ba67 , build time : Thu, 03 Dec 2020 03:31:00 UTC
  
linux-aws-4.9.246-1.ph2.x86_64.rpm | size : 17M , sha256 : 
8676fb4ccc52e31059c0d16875c8f46350319907292f076f999b534c2845772a , build time : Thu, 03 Dec 2020 03:31:00 UTC
  
linux-4.9.246-1.ph2.x86_64.rpm | size : 20M , sha256 : 6fbe3c2377d30b2e78f03787d8266126d63c0952b073f7710f7ef55da79beae3 
, build time : Thu, 03 Dec 2020 04:29:09 UTC
  
linux-aws-docs-4.9.246-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
8020da3e19e5531d61f10f87d5c668ca71fffed3b4d7c21b4670faa50e6c3853 , build time : Thu, 03 Dec 2020 03:31:00 UTC
  
linux-secure-4.9.246-1.ph2.x86_64.rpm | size : 22M , sha256 : 
3bd175cc563d05804064e71adaedd10e74f7598b102a0b9b2ff56941ea20e3c7 , build time : Thu, 03 Dec 2020 04:28:42 UTC
  
linux-docs-4.9.246-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
5650ee4755f74b8a14ff255f5f14cf5024226b333b896eb56ce2fd1b4d4b892c , build time : Thu, 03 Dec 2020 03:32:33 UTC
  
linux-api-headers-4.9.246-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
5fb87decc333ec2a32164a3ac3026318526d549d917209184d503cf8218b7eb8 , build time : Thu, 03 Dec 2020 02:47:38 UTC
  
linux-secure-lkcm-4.9.246-1.ph2.x86_64.rpm | size : 32K , sha256 : 
0b87c8bc97afaf337c2429722c0c61a19cf24e6eb7d23d25bd31dea71abab801 , build time : Thu, 03 Dec 2020 03:27:34 UTC
  
linux-aws-sound-4.9.246-1.ph2.x86_64.rpm | size : 268K , sha256 : 
3468da43a1e10f9a73e6c920d64fbe7fd8e2738aa41b31e520c09724a2ef8504 , build time : Thu, 03 Dec 2020 03:31:00 UTC
  
linux-secure-devel-4.9.246-1.ph2.x86_64.rpm | size : 11M , sha256 : 
c437814f83f4f27daf987b70204c55e0faed08db4b817bc495e1e70ed5f8b026 , build time : Thu, 03 Dec 2020 03:27:34 UTC
