



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2020-0294
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2020-11-06
  
Affected Release: 2.0

## Details
  
Updates of ['linux-aws', 'mysql', 'linux-secure', 'linux-esx', 'linux', 'libarchive'] packages of Photon OS have been 
released.
## Affected Packages

### Important
  
linux-aws - ['[CVE-2020-25705](https://nvd.nist.gov/vuln/detail/CVE-2020-25705)']
  
linux-secure - ['[CVE-2020-25705](https://nvd.nist.gov/vuln/detail/CVE-2020-25705)']
  
linux-esx - ['[CVE-2020-25705](https://nvd.nist.gov/vuln/detail/CVE-2020-25705)']
  
linux - ['[CVE-2020-25705](https://nvd.nist.gov/vuln/detail/CVE-2020-25705)']

### Moderate
  
mysql - ['[CVE-2020-14760](https://nvd.nist.gov/vuln/detail/CVE-2020-14760)', 
'[CVE-2020-14790](https://nvd.nist.gov/vuln/detail/CVE-2020-14790)', 
'[CVE-2020-14765](https://nvd.nist.gov/vuln/detail/CVE-2020-14765)', 
'[CVE-2020-14769](https://nvd.nist.gov/vuln/detail/CVE-2020-14769)', 
'[CVE-2020-14776](https://nvd.nist.gov/vuln/detail/CVE-2020-14776)', 
'[CVE-2020-14827](https://nvd.nist.gov/vuln/detail/CVE-2020-14827)', 
'[CVE-2020-14812](https://nvd.nist.gov/vuln/detail/CVE-2020-14812)', 
'[CVE-2020-14867](https://nvd.nist.gov/vuln/detail/CVE-2020-14867)', 
'[CVE-2020-14775](https://nvd.nist.gov/vuln/detail/CVE-2020-14775)', 
'[CVE-2020-14793](https://nvd.nist.gov/vuln/detail/CVE-2020-14793)', 
'[CVE-2020-14789](https://nvd.nist.gov/vuln/detail/CVE-2020-14789)', 
'[CVE-2020-14672](https://nvd.nist.gov/vuln/detail/CVE-2020-14672)', 
'[CVE-2020-14869](https://nvd.nist.gov/vuln/detail/CVE-2020-14869)']
  
libarchive - ['[CVE-2020-21674](https://nvd.nist.gov/vuln/detail/CVE-2020-21674)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-aws', 'linux-secure', 'linux-esx', 'linux'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
linux-aws-docs-4.9.241-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
59154e71d4da8d2929d691a5d135b67e5c2e218521ac7c0dbbb0f986daa2532f , build time : Thu, 05 Nov 2020 05:50:46 UTC
  
linux-aws-oprofile-4.9.241-1.ph2.x86_64.rpm | size : 40K , sha256 : 
62bfced2a7f982f08633b945cec5ffb2a16ad4812d8d85d88779e727fc829d56 , build time : Thu, 05 Nov 2020 05:50:46 UTC
  
linux-aws-4.9.241-1.ph2.x86_64.rpm | size : 18M , sha256 : 
e6657e89784d4d008c534cf8d984d2dd55c43f1040425862fb2b580adcf5e329 , build time : Thu, 05 Nov 2020 05:50:46 UTC
  
linux-aws-devel-4.9.241-1.ph2.x86_64.rpm | size : 11M , sha256 : 
dff5eb75eea26ba35cbfd7e981b62ef5d75fa50b36f254a30d82b30db2dc2101 , build time : Thu, 05 Nov 2020 05:50:46 UTC
  
linux-aws-drivers-gpu-4.9.241-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
59957bbe9a1210db19a7828293e7181c1f1b326fa92402eb94208750bf1e2cc4 , build time : Thu, 05 Nov 2020 05:50:46 UTC
  
linux-aws-sound-4.9.241-1.ph2.x86_64.rpm | size : 268K , sha256 : 
1339c4afa3f9c96332dea696025f2d85891c6ba2e510cb5668d3fcb43fca1beb , build time : Thu, 05 Nov 2020 05:50:46 UTC
  
mysql-devel-5.7.32-1.ph2.x86_64.rpm | size : 1.7M , sha256 : 
a935999ac9480ba7666d5c3716c0ef1552d97b8d388cf9348d90bf59db13ccf8 , build time : Thu, 05 Nov 2020 05:44:43 UTC
  
mysql-5.7.32-1.ph2.x86_64.rpm | size : 47M , sha256 : 54687ca0d86dcad4c0e15eecbe3bd0e8ed00047addbd2c8f5504ef00b158b92f ,
 build time : Thu, 05 Nov 2020 05:44:43 UTC
  
linux-secure-devel-4.9.241-1.ph2.x86_64.rpm | size : 11M , sha256 : 
a0bfd17bc71688af6865f100b18ca934495f43d181e1c28ce1bc08c5535989cd , build time : Thu, 05 Nov 2020 05:48:08 UTC
  
linux-secure-docs-4.9.241-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
79e20a51e81aa0c8a9f941ec31e5e03ff8b3fd1a3cb617a5b884493a92c2c37a , build time : Thu, 05 Nov 2020 05:48:08 UTC
  
linux-secure-4.9.241-1.ph2.x86_64.rpm | size : 22M , sha256 : 
a6db02b2d5e2014b15ab9b347ee3ed7c4daf3558339c329025b1384662b715e0 , build time : Thu, 05 Nov 2020 08:58:58 UTC
  
linux-secure-lkcm-4.9.241-1.ph2.x86_64.rpm | size : 32K , sha256 : 
6309d086ad5ff0cae1e5d230b37144fa7eb753ab78f0b14ac62498239dca67dc , build time : Thu, 05 Nov 2020 05:48:08 UTC
  
linux-esx-devel-4.9.241-1.ph2.x86_64.rpm | size : 11M , sha256 : 
155b85c46c6822ff75f4283ec8704bce7248be2d299aba519c6e30357ea24e43 , build time : Thu, 05 Nov 2020 05:46:19 UTC
  
linux-esx-docs-4.9.241-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
284e8eea117129cd3b2257a19a48cdcc7420be8d7b06a0fbebd3fbd76f6cc1b1 , build time : Thu, 05 Nov 2020 05:46:19 UTC
  
linux-esx-4.9.241-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
5bbde50d77f9d303eddea53edfa7cd9432a884219558cdbe3fb7680cbbb83bf3 , build time : Thu, 05 Nov 2020 08:58:06 UTC
  
linux-sound-4.9.241-1.ph2.x86_64.rpm | size : 276K , sha256 : 
27ac539b7035600660205e9bab1afd9bfa1f32aada6d2038b5afe2744eaf4470 , build time : Thu, 05 Nov 2020 05:51:54 UTC
  
linux-aws-docs-4.9.241-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
59154e71d4da8d2929d691a5d135b67e5c2e218521ac7c0dbbb0f986daa2532f , build time : Thu, 05 Nov 2020 05:50:46 UTC
  
linux-aws-oprofile-4.9.241-1.ph2.x86_64.rpm | size : 40K , sha256 : 
62bfced2a7f982f08633b945cec5ffb2a16ad4812d8d85d88779e727fc829d56 , build time : Thu, 05 Nov 2020 05:50:46 UTC
  
linux-devel-4.9.241-1.ph2.x86_64.rpm | size : 11M , sha256 : 
19c5e96b5f4ade0f3973f531a20949bc728d4084757df2eb27a2f626244811f1 , build time : Thu, 05 Nov 2020 05:51:54 UTC
  
linux-docs-4.9.241-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
25467be125091782e822b617cc38a4db5b751d555ccc00c5b3b80d0f9f17200f , build time : Thu, 05 Nov 2020 05:51:54 UTC
  
linux-drivers-gpu-4.9.241-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
9dcd99e1645981ee64d211126e57a50aeb484b884354d74dbea59cf3c620f0b6 , build time : Thu, 05 Nov 2020 05:51:54 UTC
  
linux-secure-4.9.241-1.ph2.x86_64.rpm | size : 22M , sha256 : 
a6db02b2d5e2014b15ab9b347ee3ed7c4daf3558339c329025b1384662b715e0 , build time : Thu, 05 Nov 2020 08:58:58 UTC
  
linux-oprofile-4.9.241-1.ph2.x86_64.rpm | size : 52K , sha256 : 
9f3e8b2a97728bd2605f4e73b39b3ecb559b3967dd6f4dc89145c20951c258b6 , build time : Thu, 05 Nov 2020 05:51:54 UTC
  
linux-esx-docs-4.9.241-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
284e8eea117129cd3b2257a19a48cdcc7420be8d7b06a0fbebd3fbd76f6cc1b1 , build time : Thu, 05 Nov 2020 05:46:19 UTC
  
linux-secure-lkcm-4.9.241-1.ph2.x86_64.rpm | size : 32K , sha256 : 
6309d086ad5ff0cae1e5d230b37144fa7eb753ab78f0b14ac62498239dca67dc , build time : Thu, 05 Nov 2020 05:48:08 UTC
  
linux-aws-4.9.241-1.ph2.x86_64.rpm | size : 18M , sha256 : 
e6657e89784d4d008c534cf8d984d2dd55c43f1040425862fb2b580adcf5e329 , build time : Thu, 05 Nov 2020 05:50:46 UTC
  
linux-api-headers-4.9.241-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
7a810ef55ffac742b6724c258e0237999ae871afd5b6e5c7aeea6236750ee127 , build time : Thu, 05 Nov 2020 02:48:44 UTC
  
linux-secure-devel-4.9.241-1.ph2.x86_64.rpm | size : 11M , sha256 : 
a0bfd17bc71688af6865f100b18ca934495f43d181e1c28ce1bc08c5535989cd , build time : Thu, 05 Nov 2020 05:48:08 UTC
  
linux-4.9.241-1.ph2.x86_64.rpm | size : 20M , sha256 : a4e71d561c5f08879ff0b35222eac4a62c6cfed9ab17c9bbfee9c3b20a0cf51f 
, build time : Thu, 05 Nov 2020 08:58:31 UTC
  
linux-esx-4.9.241-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
5bbde50d77f9d303eddea53edfa7cd9432a884219558cdbe3fb7680cbbb83bf3 , build time : Thu, 05 Nov 2020 08:58:06 UTC
  
linux-aws-sound-4.9.241-1.ph2.x86_64.rpm | size : 268K , sha256 : 
1339c4afa3f9c96332dea696025f2d85891c6ba2e510cb5668d3fcb43fca1beb , build time : Thu, 05 Nov 2020 05:50:46 UTC
  
linux-esx-devel-4.9.241-1.ph2.x86_64.rpm | size : 11M , sha256 : 
155b85c46c6822ff75f4283ec8704bce7248be2d299aba519c6e30357ea24e43 , build time : Thu, 05 Nov 2020 05:46:19 UTC
  
linux-tools-4.9.241-1.ph2.x86_64.rpm | size : 8.3M , sha256 : 
67d62f9c8343e71d68ae1b7d013767ce23dcf14a007c4892c4de0755e4d868ed , build time : Thu, 05 Nov 2020 05:51:54 UTC
  
linux-secure-docs-4.9.241-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
79e20a51e81aa0c8a9f941ec31e5e03ff8b3fd1a3cb617a5b884493a92c2c37a , build time : Thu, 05 Nov 2020 05:48:08 UTC
  
linux-aws-devel-4.9.241-1.ph2.x86_64.rpm | size : 11M , sha256 : 
dff5eb75eea26ba35cbfd7e981b62ef5d75fa50b36f254a30d82b30db2dc2101 , build time : Thu, 05 Nov 2020 05:50:46 UTC
  
linux-aws-drivers-gpu-4.9.241-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
59957bbe9a1210db19a7828293e7181c1f1b326fa92402eb94208750bf1e2cc4 , build time : Thu, 05 Nov 2020 05:50:46 UTC
  
libarchive-devel-3.3.1-7.ph2.x86_64.rpm | size : 164K , sha256 : 
cfe6f5f46ecf6c18a11cf211bb4f2052f2c4f68aacb182b8ecc6a1b84096c081 , build time : Thu, 05 Nov 2020 05:06:16 UTC
  
libarchive-3.3.1-7.ph2.x86_64.rpm | size : 384K , sha256 : 
bc8519c97f11c1a45f4400fe215db02b947c320b95813851173f6330d60de418 , build time : Thu, 05 Nov 2020 05:06:16 UTC
