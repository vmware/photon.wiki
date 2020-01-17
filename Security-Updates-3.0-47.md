# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2020-3.0-0047    
Type : Security    
Severity : {'Important', 'Critical'}    
Issued on : 2020-01-16    
Affected Versions : Photon OS 3.0    
   
## Details   
An update of {'git', 'oniguruma', 'haproxy', 'libssh2', 'unbound', 'ruby', 'libxslt'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
git - ['[CVE-2019-19604](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19604)']    
oniguruma - ['[CVE-2019-19012](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19012)', '[CVE-2019-19203](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19203)', '[CVE-2019-19204](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19204)']    
haproxy - ['[CVE-2019-19330](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19330)']    
unbound - ['[CVE-2019-18934](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-18934)']    
ruby - ['[CVE-2019-15845](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15845)', '[CVE-2019-16255](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-16255)']    
### Important    
oniguruma - ['[CVE-2019-19246](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19246)']    
libssh2 - ['[CVE-2019-17498](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-17498)']    
ruby - ['[CVE-2019-16201](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-16201)']    
libxslt - ['[CVE-2019-5815](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-5815)']    
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
git-debuginfo-2.23.1-1.ph3.aarch64.rpm , sha256 : 309bc5accadb44263b29539c52732a97455f42e3fd070b873cf84862a6055ff0 , size : 43M , build_date : Wed, 15 Jan 2020 03:24:43 UTC    
git-2.23.1-1.ph3.aarch64.rpm , sha256 : 30e27aecf366d4c445cad6f162e20923ccba5219e1362691dabcd79eba93e484 , size : 11M , build_date : Wed, 15 Jan 2020 03:24:43 UTC    
git-lang-2.23.1-1.ph3.aarch64.rpm , sha256 : 623007dfee7d837e7df47fad8c6b202917647e205c1f410790fb57fdff193aa6 , size : 2.0M , build_date : Wed, 15 Jan 2020 03:24:43 UTC    
git-lang-2.23.1-1.ph3.x86_64.rpm , sha256 : 239c1a892f91f0cac18b3e8af87c7ecc521ba1dbf85b89b67b1755d44180b483 , size : 2.0M , build_date : Wed, 15 Jan 2020 03:28:04 UTC    
git-2.23.1-1.ph3.x86_64.rpm , sha256 : 6965272943512952570b3145a2aba66c0b382d8b6ec3c0b064983df8a64978a2 , size : 12M , build_date : Wed, 15 Jan 2020 03:28:04 UTC    
git-2.23.1-1.ph3.src.rpm , sha256 : 72f5971728d24b4786687d5cc9f2b003095875cc64a89c27d7eb3b5624a183fc , size : 5.5M , build_date : Wed, 15 Jan 2020 03:28:04 UTC    
git-debuginfo-2.23.1-1.ph3.x86_64.rpm , sha256 : 30b7e432f7e068df54c02411fb08f8ba026e152ca58927a22b045f6ddb965994 , size : 42M , build_date : Wed, 15 Jan 2020 03:28:04 UTC    
git-2.23.1-1.ph3.src.rpm , sha256 : 29eb7c3d1cff376f95a35964114a70e52f5bbcb4066f21600208ab921d3cfec3 , size : 5.5M , build_date : Wed, 15 Jan 2020 03:24:43 UTC    
oniguruma-debuginfo-6.9.3-2.ph3.aarch64.rpm , sha256 : d3713ef9c864d9abbd4501d02799f990fda729fbda74c968a1de6c9783710728 , size : 636K , build_date : Wed, 15 Jan 2020 03:20:30 UTC    
oniguruma-devel-6.9.3-2.ph3.aarch64.rpm , sha256 : 5b84cea4ab55ba40a5845cd87a4fef9771813380c6073a0aa70e2d46f206a367 , size : 29K , build_date : Wed, 15 Jan 2020 03:20:30 UTC    
oniguruma-6.9.3-2.ph3.aarch64.rpm , sha256 : 468f561a311bea506b4bf7a0479f1295a411ab9dda5c086d0de454ca4a85d90b , size : 184K , build_date : Wed, 15 Jan 2020 03:20:30 UTC    
oniguruma-devel-6.9.3-2.ph3.x86_64.rpm , sha256 : a5968240bffdada178edbce41093cba3a77e8576c768236d04a1b20dc5233439 , size : 29K , build_date : Wed, 15 Jan 2020 03:17:47 UTC    
oniguruma-6.9.3-2.ph3.x86_64.rpm , sha256 : 7d10b63abd6a94712ae9aeebacf264377b898112273804911b0f832eeb44aa8e , size : 196K , build_date : Wed, 15 Jan 2020 03:17:47 UTC    
oniguruma-6.9.3-2.ph3.src.rpm , sha256 : a5c4bd965ab087b5282aea4da276837b54bbadea1e0e612d6dac03c0c82b37ee , size : 883K , build_date : Wed, 15 Jan 2020 03:17:47 UTC    
oniguruma-debuginfo-6.9.3-2.ph3.x86_64.rpm , sha256 : 638d8e293c88b49865fe1ba62d1ec5a39b706460a0997cb81d4c3d91c8e0abb5 , size : 622K , build_date : Wed, 15 Jan 2020 03:17:47 UTC    
oniguruma-6.9.3-2.ph3.src.rpm , sha256 : 461e0fb1e654e667a4b25a3860b6f0ff9571838b0e0a7a837b271c9ca3fbaf22 , size : 883K , build_date : Wed, 15 Jan 2020 03:20:30 UTC    
haproxy-debuginfo-2.0.10-1.ph3.aarch64.rpm , sha256 : 32a6b605614c8c6b5c04107a8a7881cd8eef7e37263e074287eb10ded5806eac , size : 6.0M , build_date : Wed, 15 Jan 2020 03:23:07 UTC    
haproxy-doc-2.0.10-1.ph3.aarch64.rpm , sha256 : f531b8b8ea269e08987da296cb2c2cbb92960f58bbe197fa0300c152ba1e75d9 , size : 399K , build_date : Wed, 15 Jan 2020 03:23:07 UTC    
haproxy-2.0.10-1.ph3.aarch64.rpm , sha256 : 50c26b8d192fb7dece3416a5af376801144b73bebe3b83d1ffbbbd3a2260401e , size : 817K , build_date : Wed, 15 Jan 2020 03:23:07 UTC    
haproxy-doc-2.0.10-1.ph3.x86_64.rpm , sha256 : 98ab216d055b63dcf04077e1d7137437f6d55a11bbf4788d057867dde2e8f8b4 , size : 399K , build_date : Wed, 15 Jan 2020 03:32:25 UTC    
haproxy-2.0.10-1.ph3.x86_64.rpm , sha256 : 0a1bfff1a8256df1b89ade65e3c3b000caa3a52f13ec2c4d0ada5e8297a9a723 , size : 849K , build_date : Wed, 15 Jan 2020 03:32:25 UTC    
haproxy-2.0.10-1.ph3.src.rpm , sha256 : 4bbc780b820d7a10d6e31cd32759c3b99ff9055c6699e76b7218a288dc016558 , size : 2.5M , build_date : Wed, 15 Jan 2020 03:32:25 UTC    
haproxy-debuginfo-2.0.10-1.ph3.x86_64.rpm , sha256 : 4af6aad2fd36b18dab2ac75668c4e1164c1b3668971b98c0da502f777b42ae2e , size : 5.9M , build_date : Wed, 15 Jan 2020 03:32:25 UTC    
haproxy-2.0.10-1.ph3.src.rpm , sha256 : 52ab9ad8c64e7420ca49e9f3b34b53818152d4634a88df714b16c3b35e664665 , size : 2.5M , build_date : Wed, 15 Jan 2020 03:23:07 UTC    
libssh2-debuginfo-1.9.0-2.ph3.aarch64.rpm , sha256 : 0222a96775ac6fa22e44cb48b7adcc57af26e0266a84c4d074b192930df024f1 , size : 518K , build_date : Wed, 15 Jan 2020 03:20:43 UTC    
libssh2-devel-1.9.0-2.ph3.aarch64.rpm , sha256 : d6ff234ff2ea02568fc3e40ca95ba44200f3357304d7a9edcf9f1f6922d22990 , size : 138K , build_date : Wed, 15 Jan 2020 03:20:43 UTC    
libssh2-1.9.0-2.ph3.aarch64.rpm , sha256 : c3ece62f588a32a99ba915b4726eb17e7b449ebd75887d3a2401caf4b876416b , size : 102K , build_date : Wed, 15 Jan 2020 03:20:43 UTC    
libssh2-devel-1.9.0-2.ph3.x86_64.rpm , sha256 : 35921aa53c4caf6f582b8afb79d8f778d4146a8ef0ae0d2df7d479a7a88230a4 , size : 138K , build_date : Wed, 15 Jan 2020 03:17:57 UTC    
libssh2-1.9.0-2.ph3.x86_64.rpm , sha256 : 9d198e2b42cecdbe5c37749a4d30d59d571b2ce2e15deae920bf65347ee4cea9 , size : 110K , build_date : Wed, 15 Jan 2020 03:17:57 UTC    
libssh2-1.9.0-2.ph3.src.rpm , sha256 : 456d8fffd22da5d916a5d516407226293cea0182fd3b578b4ef55fc684298525 , size : 876K , build_date : Wed, 15 Jan 2020 03:17:57 UTC    
libssh2-debuginfo-1.9.0-2.ph3.x86_64.rpm , sha256 : 1405fb62ab409cb9e270d0a526cd97d281b3066a2706a35290af5d25a9168324 , size : 506K , build_date : Wed, 15 Jan 2020 03:17:57 UTC    
libssh2-1.9.0-2.ph3.src.rpm , sha256 : 46adcc6fd950d07947c66e39504714a48e6e790b134474e5d7204e7e365f4891 , size : 876K , build_date : Wed, 15 Jan 2020 03:20:43 UTC    
unbound-debuginfo-1.8.0-3.ph3.aarch64.rpm , sha256 : 39ea6aff7d219d8d05fc79dcb953b78230a4a0a8600b682b73301eefd3ab9311 , size : 5.6M , build_date : Wed, 15 Jan 2020 03:25:47 UTC    
unbound-devel-1.8.0-3.ph3.aarch64.rpm , sha256 : a20db6f341da3a725bb665f51e7a3d33b88cdc7a0eb2c197c3f72618cdb91b32 , size : 17K , build_date : Wed, 15 Jan 2020 03:25:47 UTC    
unbound-docs-1.8.0-3.ph3.aarch64.rpm , sha256 : 174d7676fca480c391be4f34d4a7b0051d6381899eb84d79cae5cd4138342fc8 , size : 63K , build_date : Wed, 15 Jan 2020 03:25:47 UTC    
unbound-1.8.0-3.ph3.aarch64.rpm , sha256 : 8999ba50fbc99bb88c2bba2c6e305a2edffa4f750b65ac7eb27632f534e871de , size : 1.6M , build_date : Wed, 15 Jan 2020 03:25:47 UTC    
unbound-docs-1.8.0-3.ph3.x86_64.rpm , sha256 : 0a68d848baa5a285e32b3a22ec1c1a15be96a818231672d0bc4d9f16c2e613ba , size : 63K , build_date : Wed, 15 Jan 2020 03:34:29 UTC    
unbound-devel-1.8.0-3.ph3.x86_64.rpm , sha256 : c6545ebed0b727c6392600012e7710788553286e432e6e1899bf9387f0570c99 , size : 17K , build_date : Wed, 15 Jan 2020 03:34:29 UTC    
unbound-1.8.0-3.ph3.x86_64.rpm , sha256 : 8ac23285b20c8acf32859bffd50e4e649c7c90cd3647d45dad998f8561783f28 , size : 1.7M , build_date : Wed, 15 Jan 2020 03:34:29 UTC    
unbound-1.8.0-3.ph3.src.rpm , sha256 : 6c194487e5c8e37fded06818b8ab9b818c70670af67a5a46f35e1bc80545c87c , size : 5.4M , build_date : Wed, 15 Jan 2020 03:34:29 UTC    
unbound-debuginfo-1.8.0-3.ph3.x86_64.rpm , sha256 : 3575f9e3d655164c2f29f8d4f0deaa995ac2023656f795a8be9d70f390cfb37a , size : 5.4M , build_date : Wed, 15 Jan 2020 03:34:29 UTC    
unbound-1.8.0-3.ph3.src.rpm , sha256 : eb6040c303d5a219201f2b9dd0000451ad50612c535058c6a96f4d524be4621e , size : 5.4M , build_date : Wed, 15 Jan 2020 03:25:47 UTC    
ruby-debuginfo-2.5.7-1.ph3.aarch64.rpm , sha256 : 469c046c80d51485cc4573860c4cec6c1573788e8853de25906e43134aecc61c , size : 9.9M , build_date : Wed, 15 Jan 2020 03:28:45 UTC    
ruby-2.5.7-1.ph3.aarch64.rpm , sha256 : a050ba4c07b0783a7dd1691e4ccc808edfc95bf2ccf16e0b065c8ae40298bf39 , size : 9.2M , build_date : Wed, 15 Jan 2020 03:28:45 UTC    
ruby-2.5.7-1.ph3.x86_64.rpm , sha256 : 048a4ab4ba3955737128968bec84d3bac3822e1104ca66a44878144e836d06e6 , size : 9.4M , build_date : Wed, 15 Jan 2020 03:34:37 UTC    
ruby-2.5.7-1.ph3.src.rpm , sha256 : 7f60ec23f6e3b81fe7496c337b922c759c8294f7076fdbdb1b74603c04ab3e22 , size : 13M , build_date : Wed, 15 Jan 2020 03:34:37 UTC    
ruby-debuginfo-2.5.7-1.ph3.x86_64.rpm , sha256 : d5d28dd0563f708ca1538a4b3f871682ae19cbbbdede10489562919e89f73717 , size : 9.8M , build_date : Wed, 15 Jan 2020 03:34:37 UTC    
ruby-2.5.7-1.ph3.src.rpm , sha256 : 6fa5c3a22082b1e8e0707b6be4ef2886ed2e20e943447f1b8819f5f5cb77dbe4 , size : 13M , build_date : Wed, 15 Jan 2020 03:28:45 UTC    
libxslt-debuginfo-1.1.32-6.ph3.aarch64.rpm , sha256 : 241f483ac694751a5bd8ed42457ef7dc33faa12736181cfe16d4e4d07061c748 , size : 711K , build_date : Wed, 15 Jan 2020 03:20:32 UTC    
libxslt-devel-1.1.32-6.ph3.aarch64.rpm , sha256 : 4b425af8d559db737437cd7f29dba01f2b5814a2bc60604082d93250b2264165 , size : 346K , build_date : Wed, 15 Jan 2020 03:20:32 UTC    
libxslt-1.1.32-6.ph3.aarch64.rpm , sha256 : 391845e65c6e86a28e4ba7a0cb6218bb34d271892a4288b813799e50db95fe1a , size : 155K , build_date : Wed, 15 Jan 2020 03:20:32 UTC    
libxslt-devel-1.1.32-6.ph3.x86_64.rpm , sha256 : 419a9d314ddea92e4fc5ca0554596df98ecbf6ef30c7de2c149dc36d0b45500f , size : 346K , build_date : Wed, 15 Jan 2020 03:17:56 UTC    
libxslt-1.1.32-6.ph3.x86_64.rpm , sha256 : d5eb19fc718735c912828af34c2bb52a723e04df5bfe55132b3aa575eaac684f , size : 172K , build_date : Wed, 15 Jan 2020 03:17:56 UTC    
libxslt-1.1.32-6.ph3.src.rpm , sha256 : 1a1eb9f44050a4abc5d836b2d4fedae3a88f021e1dbf4a9231b6d883e46a82af , size : 3.3M , build_date : Wed, 15 Jan 2020 03:17:56 UTC    
libxslt-debuginfo-1.1.32-6.ph3.x86_64.rpm , sha256 : 0337677abae622d222d6f867851f08dd2d18ce8d380fe82f8465ce6ee5b74065 , size : 695K , build_date : Wed, 15 Jan 2020 03:17:56 UTC    
libxslt-1.1.32-6.ph3.src.rpm , sha256 : ef4e53b53bdf546a1794845d05722c2ff85cd7d034f2b21170033819aa571163 , size : 3.3M , build_date : Wed, 15 Jan 2020 03:20:32 UTC    

