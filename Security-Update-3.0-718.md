



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-3.0-0718
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2024-01-26
  
Affected Release: 3.0

## Details
  
Updates of ['linux-rt', 'linux', 'linux-esx', 'wireshark', 'linux-aws', 'linux-secure'] packages of Photon OS have been released.
## Affected Packages

### Important
  
wireshark - ['[CVE-2024-0208](https://nvd.nist.gov/vuln/detail/CVE-2024-0208)', '[CVE-2024-0209](https://nvd.nist.gov/vuln/detail/CVE-2024-0209)']

### Moderate
  
linux-rt - ['[CVE-2024-0340](https://nvd.nist.gov/vuln/detail/CVE-2024-0340)']
  
linux - ['[CVE-2024-0340](https://nvd.nist.gov/vuln/detail/CVE-2024-0340)']
  
linux-esx - ['[CVE-2024-0340](https://nvd.nist.gov/vuln/detail/CVE-2024-0340)']
  
linux-aws - ['[CVE-2024-0340](https://nvd.nist.gov/vuln/detail/CVE-2024-0340)']
  
linux-secure - ['[CVE-2024-0340](https://nvd.nist.gov/vuln/detail/CVE-2024-0340)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-rt', 'linux', 'linux-esx', 'linux-aws', 'linux-secure'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-rt-4.19.303-2.ph3.x86_64.rpm | size : 21M , sha256 : ea8b800468ace91d38e8f3ee84c97f72583a6c5aab15e35a39a9837b1c0b4a71 , build time : Thu, 25 Jan 2024 23:09:18 UTC
  
linux-rt-devel-4.19.303-2.ph3.x86_64.rpm | size : 13M , sha256 : 45242c73f66545e8f8c40fc41bb82844aba344902791cb17aa9495e077bfbe0f , build time : Thu, 25 Jan 2024 20:09:32 UTC
  
linux-rt-docs-4.19.303-2.ph3.x86_64.rpm | size : 8.2M , sha256 : 6705a03d46817599c6f116bcd9696c7dafd9cabf0fddfbb8bf0f749fbfc468bd , build time : Thu, 25 Jan 2024 20:09:32 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.303-2.ph3.x86_64.rpm | size : 220K , sha256 : c214c2c6d0c38808b1da22481ae7e942102de6c213089b39e3d0a3ea3fc5f5a7 , build time : Thu, 25 Jan 2024 20:09:32 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.303-2.ph3.x86_64.rpm | size : 220K , sha256 : 76f2c9023cc79b1db3c7c189df287ffe3c86c3e46ddee7d194e1ae2221d538c8 , build time : Thu, 25 Jan 2024 20:09:32 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-4.19.303-2.ph3.x86_64.rpm | size : 224K , sha256 : def7ab3f0e2eae9e827eab752290f8f13d6224d0a1cbafc9a63fd807c3f695a2 , build time : Thu, 25 Jan 2024 20:09:32 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-4.19.303-2.ph3.x86_64.rpm | size : 228K , sha256 : f1eaa073915e5c7291c1b0602b3ec00d1aadcecc00ab181186008ae5b86f20cc , build time : Thu, 25 Jan 2024 20:09:32 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.303-2.ph3.x86_64.rpm | size : 84K , sha256 : 431f2dd5176d102648f4030528c8a9a76b752da6cb0fcb7b37dd8ce3e920ba2d , build time : Thu, 25 Jan 2024 20:09:32 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.303-2.ph3.x86_64.rpm | size : 92K , sha256 : 8be097b333ebf92feff4a89bc5362bfc463a0473069b3ef783f5edea6b9b53c9 , build time : Thu, 25 Jan 2024 20:09:32 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.303-2.ph3.x86_64.rpm | size : 92K , sha256 : d2cc10efb86f4a2751fdf1cd77e41b29149595a6d575f6f850944ce615d523de , build time : Thu, 25 Jan 2024 20:09:32 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-4.19.303-2.ph3.x86_64.rpm | size : 100K , sha256 : 4dfaee2b9aa3d081be21b7c9dbf1330157d0675e84afaa3cc62b44df81c7c760 , build time : Thu, 25 Jan 2024 20:09:32 UTC
  
linux-rt-drivers-intel-iavf-4.9.1-4.19.303-2.ph3.x86_64.rpm | size : 104K , sha256 : 26fc87772a570adf1b954d04a2ee255e81c4c3cf8a805d931ea6e8b4694f9253 , build time : Thu, 25 Jan 2024 20:09:32 UTC
  
linux-rt-drivers-intel-ice-1.11.14-4.19.303-2.ph3.x86_64.rpm | size : 416K , sha256 : 8f95a9e7a8b8b9c3fd8dd72daeb3d4c9f596a1adffa29705d59bc3ef043525b5 , build time : Thu, 25 Jan 2024 20:09:32 UTC
  
linux-rt-drivers-intel-ice-1.12.7-4.19.303-2.ph3.x86_64.rpm | size : 432K , sha256 : ea7536ba6736ce4f606944f3cd474f359ec33a963eef5183bb4c640381e90179 , build time : Thu, 25 Jan 2024 20:09:32 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.303-2.ph3.x86_64.rpm | size : 348K , sha256 : 64333f3517930dae014382ea5919493f3ee6055bf7950056777b23fc3a582e07 , build time : Thu, 25 Jan 2024 20:09:32 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.303-2.ph3.x86_64.rpm | size : 372K , sha256 : 7df70f9c9c685055dbe1ca54e80c740821adc8ff3608bc77f50a58a12181fd4f , build time : Thu, 25 Jan 2024 20:09:32 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.303-2.ph3.x86_64.rpm | size : 380K , sha256 : 9c1f6cfb6807bc5ba16a93eb84020e4015362ad92193a6b09e2f23b15d668f69 , build time : Thu, 25 Jan 2024 20:09:32 UTC
  
linux-4.19.303-2.ph3.x86_64.rpm | size : 23M , sha256 : 54b10c22ab37830985f66e236cd4a7970041d3678642ee477ff1a991cf4a4a5f , build time : Thu, 25 Jan 2024 23:08:42 UTC
  
linux-aws-4.19.303-2.ph3.x86_64.rpm | size : 17M , sha256 : 08496d358306d23e149fabcb1229f41d7717b3117dab996f7c74cb8a5b70b53c , build time : Thu, 25 Jan 2024 20:06:30 UTC
  
linux-aws-devel-4.19.303-2.ph3.x86_64.rpm | size : 13M , sha256 : b7597f4ae6e0a1f38b594b8e53a0f32b1156e3c59b50473099fe3485a3a4ea41 , build time : Thu, 25 Jan 2024 20:06:30 UTC
  
linux-aws-docs-4.19.303-2.ph3.x86_64.rpm | size : 8.2M , sha256 : 737c9a170fe3ef5f91337d28f9c190cd522030831a0026dafcc329cb78f41718 , build time : Thu, 25 Jan 2024 20:06:30 UTC
  
linux-aws-drivers-gpu-4.19.303-2.ph3.x86_64.rpm | size : 1.6M , sha256 : 0011511509951070b46123dce75cd9c1ff9a9f35b0d34b34a5996ca55b52fedd , build time : Thu, 25 Jan 2024 20:06:30 UTC
  
linux-aws-hmacgen-4.19.303-2.ph3.x86_64.rpm | size : 32K , sha256 : ed32c8b4289a337368db72a6c7d8e8ddd32245fcee0bdc44c4d38563ce804281 , build time : Thu, 25 Jan 2024 20:06:30 UTC
  
linux-aws-oprofile-4.19.303-2.ph3.x86_64.rpm | size : 48K , sha256 : cd3ce14feb5eb161ff508fe98e9609d43fe10e49ab4ec30f7f724232aeeed00b , build time : Thu, 25 Jan 2024 20:06:30 UTC
  
linux-aws-sound-4.19.303-2.ph3.x86_64.rpm | size : 260K , sha256 : 5d51fb8f0ed66a76cea5f926941311f8d5e90457c14e369d8265f0a92be46538 , build time : Thu, 25 Jan 2024 20:06:30 UTC
  
linux-devel-4.19.303-2.ph3.x86_64.rpm | size : 13M , sha256 : 0941a3467176cc436754b4450caf5f0420a929b9b51bff42c5b1f277068223bc , build time : Thu, 25 Jan 2024 20:09:28 UTC
  
linux-docs-4.19.303-2.ph3.x86_64.rpm | size : 8.3M , sha256 : b148a799bc47c6c0837cf9ad660aa203d41609f258d035ffda1efcb32d71b3b0 , build time : Thu, 25 Jan 2024 20:09:28 UTC
  
linux-drivers-gpu-4.19.303-2.ph3.x86_64.rpm | size : 1.6M , sha256 : 116881d50030dc4f3d47caa372306f4a1548f9d7eb1cbc65f3c426dea55f89d5 , build time : Thu, 25 Jan 2024 20:09:28 UTC
  
linux-drivers-intel-sgx-4.19.303-2.ph3.x86_64.rpm | size : 64K , sha256 : 082ddeb5035745bba06e7660189d7500de1f0c77c31fae3ce319395192cf4e65 , build time : Thu, 25 Jan 2024 20:09:28 UTC
  
linux-drivers-sound-4.19.303-2.ph3.x86_64.rpm | size : 572K , sha256 : 5e7652dc71ab6e1c94a42c34928d68e3214c2c21fe5136163b637c31d3c47396 , build time : Thu, 25 Jan 2024 20:09:28 UTC
  
linux-esx-4.19.303-2.ph3.x86_64.rpm | size : 12M , sha256 : 34a93213f1bc8f7abcbfcac70b7cf47a595f484392f9d520f8626aa8a45306f3 , build time : Thu, 25 Jan 2024 23:08:20 UTC
  
linux-esx-devel-4.19.303-2.ph3.x86_64.rpm | size : 13M , sha256 : 61f75d8dbf80d5eed7c858b54186d9be5f7dd38004dc45d988a9cc419f6d95f0 , build time : Thu, 25 Jan 2024 20:05:29 UTC
  
linux-esx-docs-4.19.303-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 91527c2c78329e5e80eb3cd7e59ce5df559289cf2766327c2dd4ab637026f36d , build time : Thu, 25 Jan 2024 20:05:29 UTC
  
linux-esx-hmacgen-4.19.303-2.ph3.x86_64.rpm | size : 52K , sha256 : d26e35aa100ef3e56e1ff8b8616a26abcca1959c2699b75fe4098ad9129c7837 , build time : Thu, 25 Jan 2024 20:05:29 UTC
  
linux-hmacgen-4.19.303-2.ph3.x86_64.rpm | size : 52K , sha256 : 3e2c1666b5ad7601f08fc9c223fca2c4bda204a298925018b1d0d715058f0204 , build time : Thu, 25 Jan 2024 20:09:28 UTC
  
linux-oprofile-4.19.303-2.ph3.x86_64.rpm | size : 68K , sha256 : 1e71d58c2a3c5556d5584d2b9c6922dbafa4ffea7af953e498170c1062f6aa63 , build time : Thu, 25 Jan 2024 20:09:28 UTC
  
linux-python3-perf-4.19.303-2.ph3.x86_64.rpm | size : 172K , sha256 : 036884fcdb6d70700e3d50898080030013fa9edc97a2376f8fe726986494df39 , build time : Thu, 25 Jan 2024 20:09:28 UTC
  
linux-rt-4.19.303-2.ph3.x86_64.rpm | size : 21M , sha256 : ea8b800468ace91d38e8f3ee84c97f72583a6c5aab15e35a39a9837b1c0b4a71 , build time : Thu, 25 Jan 2024 23:09:18 UTC
  
linux-rt-devel-4.19.303-2.ph3.x86_64.rpm | size : 13M , sha256 : 45242c73f66545e8f8c40fc41bb82844aba344902791cb17aa9495e077bfbe0f , build time : Thu, 25 Jan 2024 20:09:32 UTC
  
linux-rt-docs-4.19.303-2.ph3.x86_64.rpm | size : 8.2M , sha256 : 6705a03d46817599c6f116bcd9696c7dafd9cabf0fddfbb8bf0f749fbfc468bd , build time : Thu, 25 Jan 2024 20:09:32 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.303-2.ph3.x86_64.rpm | size : 220K , sha256 : c214c2c6d0c38808b1da22481ae7e942102de6c213089b39e3d0a3ea3fc5f5a7 , build time : Thu, 25 Jan 2024 20:09:32 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.303-2.ph3.x86_64.rpm | size : 220K , sha256 : 76f2c9023cc79b1db3c7c189df287ffe3c86c3e46ddee7d194e1ae2221d538c8 , build time : Thu, 25 Jan 2024 20:09:32 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-4.19.303-2.ph3.x86_64.rpm | size : 224K , sha256 : def7ab3f0e2eae9e827eab752290f8f13d6224d0a1cbafc9a63fd807c3f695a2 , build time : Thu, 25 Jan 2024 20:09:32 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-4.19.303-2.ph3.x86_64.rpm | size : 228K , sha256 : f1eaa073915e5c7291c1b0602b3ec00d1aadcecc00ab181186008ae5b86f20cc , build time : Thu, 25 Jan 2024 20:09:32 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.303-2.ph3.x86_64.rpm | size : 84K , sha256 : 431f2dd5176d102648f4030528c8a9a76b752da6cb0fcb7b37dd8ce3e920ba2d , build time : Thu, 25 Jan 2024 20:09:32 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.303-2.ph3.x86_64.rpm | size : 92K , sha256 : 8be097b333ebf92feff4a89bc5362bfc463a0473069b3ef783f5edea6b9b53c9 , build time : Thu, 25 Jan 2024 20:09:32 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.303-2.ph3.x86_64.rpm | size : 92K , sha256 : d2cc10efb86f4a2751fdf1cd77e41b29149595a6d575f6f850944ce615d523de , build time : Thu, 25 Jan 2024 20:09:32 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-4.19.303-2.ph3.x86_64.rpm | size : 100K , sha256 : 4dfaee2b9aa3d081be21b7c9dbf1330157d0675e84afaa3cc62b44df81c7c760 , build time : Thu, 25 Jan 2024 20:09:32 UTC
  
linux-rt-drivers-intel-iavf-4.9.1-4.19.303-2.ph3.x86_64.rpm | size : 104K , sha256 : 26fc87772a570adf1b954d04a2ee255e81c4c3cf8a805d931ea6e8b4694f9253 , build time : Thu, 25 Jan 2024 20:09:32 UTC
  
linux-rt-drivers-intel-ice-1.11.14-4.19.303-2.ph3.x86_64.rpm | size : 416K , sha256 : 8f95a9e7a8b8b9c3fd8dd72daeb3d4c9f596a1adffa29705d59bc3ef043525b5 , build time : Thu, 25 Jan 2024 20:09:32 UTC
  
linux-rt-drivers-intel-ice-1.12.7-4.19.303-2.ph3.x86_64.rpm | size : 432K , sha256 : ea7536ba6736ce4f606944f3cd474f359ec33a963eef5183bb4c640381e90179 , build time : Thu, 25 Jan 2024 20:09:32 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.303-2.ph3.x86_64.rpm | size : 348K , sha256 : 64333f3517930dae014382ea5919493f3ee6055bf7950056777b23fc3a582e07 , build time : Thu, 25 Jan 2024 20:09:32 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.303-2.ph3.x86_64.rpm | size : 372K , sha256 : 7df70f9c9c685055dbe1ca54e80c740821adc8ff3608bc77f50a58a12181fd4f , build time : Thu, 25 Jan 2024 20:09:32 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.303-2.ph3.x86_64.rpm | size : 380K , sha256 : 9c1f6cfb6807bc5ba16a93eb84020e4015362ad92193a6b09e2f23b15d668f69 , build time : Thu, 25 Jan 2024 20:09:32 UTC
  
linux-secure-4.19.303-2.ph3.x86_64.rpm | size : 24M , sha256 : 028def4aed367fb0ba2bdb2799fa2dd9c954e32718ffaf860650720f15a878fa , build time : Thu, 25 Jan 2024 23:12:00 UTC
  
linux-secure-devel-4.19.303-2.ph3.x86_64.rpm | size : 13M , sha256 : aed3ca1e65832dddfc5d234383d68a015c84e47bf5a20aa16953e6c0e9ff047a , build time : Thu, 25 Jan 2024 20:07:08 UTC
  
linux-secure-docs-4.19.303-2.ph3.x86_64.rpm | size : 8.2M , sha256 : 385398bf3ef085fbe7d48b851967974a92ede94738693f4728ca1796efb22821 , build time : Thu, 25 Jan 2024 20:07:08 UTC
  
linux-secure-hmacgen-4.19.303-2.ph3.x86_64.rpm | size : 40K , sha256 : 87fba8e734136bd52cb8786644cd6c4f761edfaa03be5fd8ab9ccd29c6567d84 , build time : Thu, 25 Jan 2024 20:07:08 UTC
  
linux-secure-lkcm-4.19.303-2.ph3.x86_64.rpm | size : 40K , sha256 : 49b5fa1c68f2e135a64c13539125fbc3c1975d60a694cb1114caaaeff38a5b1f , build time : Thu, 25 Jan 2024 20:07:08 UTC
  
linux-tools-4.19.303-2.ph3.x86_64.rpm | size : 9.8M , sha256 : 3cc5ae4d30025b1ee5b4cd80ed430fab56d232bcc954c4c32cf3b3e23749d73d , build time : Thu, 25 Jan 2024 20:09:28 UTC
  
linux-esx-4.19.303-2.ph3.x86_64.rpm | size : 12M , sha256 : 34a93213f1bc8f7abcbfcac70b7cf47a595f484392f9d520f8626aa8a45306f3 , build time : Thu, 25 Jan 2024 23:08:20 UTC
  
linux-esx-devel-4.19.303-2.ph3.x86_64.rpm | size : 13M , sha256 : 61f75d8dbf80d5eed7c858b54186d9be5f7dd38004dc45d988a9cc419f6d95f0 , build time : Thu, 25 Jan 2024 20:05:29 UTC
  
linux-esx-docs-4.19.303-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 91527c2c78329e5e80eb3cd7e59ce5df559289cf2766327c2dd4ab637026f36d , build time : Thu, 25 Jan 2024 20:05:29 UTC
  
linux-esx-hmacgen-4.19.303-2.ph3.x86_64.rpm | size : 52K , sha256 : d26e35aa100ef3e56e1ff8b8616a26abcca1959c2699b75fe4098ad9129c7837 , build time : Thu, 25 Jan 2024 20:05:29 UTC
  
wireshark-3.6.20-1.ph3.x86_64.rpm | size : 31M , sha256 : 7472588ec6b26c426b2a6eb9fa12edb83ad745ee17932476428c4f2a5b2e35ea , build time : Thu, 25 Jan 2024 19:43:01 UTC
  
wireshark-devel-3.6.20-1.ph3.x86_64.rpm | size : 1.1M , sha256 : c49831a7a47b1b02b83402a79e969b32d4c8884370a0bb14433c74c63bc1234f , build time : Thu, 25 Jan 2024 19:43:01 UTC
  
linux-aws-4.19.303-2.ph3.x86_64.rpm | size : 17M , sha256 : 08496d358306d23e149fabcb1229f41d7717b3117dab996f7c74cb8a5b70b53c , build time : Thu, 25 Jan 2024 20:06:30 UTC
  
linux-aws-devel-4.19.303-2.ph3.x86_64.rpm | size : 13M , sha256 : b7597f4ae6e0a1f38b594b8e53a0f32b1156e3c59b50473099fe3485a3a4ea41 , build time : Thu, 25 Jan 2024 20:06:30 UTC
  
linux-aws-docs-4.19.303-2.ph3.x86_64.rpm | size : 8.2M , sha256 : 737c9a170fe3ef5f91337d28f9c190cd522030831a0026dafcc329cb78f41718 , build time : Thu, 25 Jan 2024 20:06:30 UTC
  
linux-aws-drivers-gpu-4.19.303-2.ph3.x86_64.rpm | size : 1.6M , sha256 : 0011511509951070b46123dce75cd9c1ff9a9f35b0d34b34a5996ca55b52fedd , build time : Thu, 25 Jan 2024 20:06:30 UTC
  
linux-aws-hmacgen-4.19.303-2.ph3.x86_64.rpm | size : 32K , sha256 : ed32c8b4289a337368db72a6c7d8e8ddd32245fcee0bdc44c4d38563ce804281 , build time : Thu, 25 Jan 2024 20:06:30 UTC
  
linux-aws-oprofile-4.19.303-2.ph3.x86_64.rpm | size : 48K , sha256 : cd3ce14feb5eb161ff508fe98e9609d43fe10e49ab4ec30f7f724232aeeed00b , build time : Thu, 25 Jan 2024 20:06:30 UTC
  
linux-aws-sound-4.19.303-2.ph3.x86_64.rpm | size : 260K , sha256 : 5d51fb8f0ed66a76cea5f926941311f8d5e90457c14e369d8265f0a92be46538 , build time : Thu, 25 Jan 2024 20:06:30 UTC
  
linux-secure-4.19.303-2.ph3.x86_64.rpm | size : 24M , sha256 : 028def4aed367fb0ba2bdb2799fa2dd9c954e32718ffaf860650720f15a878fa , build time : Thu, 25 Jan 2024 23:12:00 UTC
  
linux-secure-devel-4.19.303-2.ph3.x86_64.rpm | size : 13M , sha256 : aed3ca1e65832dddfc5d234383d68a015c84e47bf5a20aa16953e6c0e9ff047a , build time : Thu, 25 Jan 2024 20:07:08 UTC
  
linux-secure-docs-4.19.303-2.ph3.x86_64.rpm | size : 8.2M , sha256 : 385398bf3ef085fbe7d48b851967974a92ede94738693f4728ca1796efb22821 , build time : Thu, 25 Jan 2024 20:07:08 UTC
  
linux-secure-hmacgen-4.19.303-2.ph3.x86_64.rpm | size : 40K , sha256 : 87fba8e734136bd52cb8786644cd6c4f761edfaa03be5fd8ab9ccd29c6567d84 , build time : Thu, 25 Jan 2024 20:07:08 UTC
  
linux-secure-lkcm-4.19.303-2.ph3.x86_64.rpm | size : 40K , sha256 : 49b5fa1c68f2e135a64c13539125fbc3c1975d60a694cb1114caaaeff38a5b1f , build time : Thu, 25 Jan 2024 20:07:08 UTC
