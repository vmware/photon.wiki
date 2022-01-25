



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2019-0178
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2019-09-23
  
Affected Release: 2.0

## Details
  
Updates of ['linux-aws', 'linux-secure', 'linux-esx', 'linux', 'httpd'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
linux-aws - ['[CVE-2017-7895](https://nvd.nist.gov/vuln/detail/CVE-2017-7895)']
  
httpd - ['[CVE-2019-10082](https://nvd.nist.gov/vuln/detail/CVE-2019-10082)']

### Important
  
linux-aws - ['[CVE-2019-16995](https://nvd.nist.gov/vuln/detail/CVE-2019-16995)', 
'[CVE-2019-14835](https://nvd.nist.gov/vuln/detail/CVE-2019-14835)', 
'[CVE-2019-3846](https://nvd.nist.gov/vuln/detail/CVE-2019-3846)', 
'[CVE-2019-15538](https://nvd.nist.gov/vuln/detail/CVE-2019-15538)']
  
linux-secure - ['[CVE-2019-16995](https://nvd.nist.gov/vuln/detail/CVE-2019-16995)', 
'[CVE-2019-14835](https://nvd.nist.gov/vuln/detail/CVE-2019-14835)', 
'[CVE-2019-15538](https://nvd.nist.gov/vuln/detail/CVE-2019-15538)']
  
linux-esx - ['[CVE-2019-16995](https://nvd.nist.gov/vuln/detail/CVE-2019-16995)', 
'[CVE-2019-14835](https://nvd.nist.gov/vuln/detail/CVE-2019-14835)', 
'[CVE-2019-15538](https://nvd.nist.gov/vuln/detail/CVE-2019-15538)']
  
linux - ['[CVE-2019-16995](https://nvd.nist.gov/vuln/detail/CVE-2019-16995)', 
'[CVE-2019-14835](https://nvd.nist.gov/vuln/detail/CVE-2019-14835)', 
'[CVE-2019-15538](https://nvd.nist.gov/vuln/detail/CVE-2019-15538)']
  
httpd - ['[CVE-2019-10081](https://nvd.nist.gov/vuln/detail/CVE-2019-10081)']

### Moderate
  
linux-aws - ['[CVE-2019-15902](https://nvd.nist.gov/vuln/detail/CVE-2019-15902)', 
'[CVE-2019-10638](https://nvd.nist.gov/vuln/detail/CVE-2019-10638)', 
'[CVE-2019-15118](https://nvd.nist.gov/vuln/detail/CVE-2019-15118)', 
'[CVE-2019-16994](https://nvd.nist.gov/vuln/detail/CVE-2019-16994)', 
'[CVE-2019-17351](https://nvd.nist.gov/vuln/detail/CVE-2019-17351)']
  
linux-secure - ['[CVE-2019-15902](https://nvd.nist.gov/vuln/detail/CVE-2019-15902)', 
'[CVE-2019-10638](https://nvd.nist.gov/vuln/detail/CVE-2019-10638)', 
'[CVE-2019-15118](https://nvd.nist.gov/vuln/detail/CVE-2019-15118)', 
'[CVE-2019-16994](https://nvd.nist.gov/vuln/detail/CVE-2019-16994)', 
'[CVE-2019-17351](https://nvd.nist.gov/vuln/detail/CVE-2019-17351)']
  
linux-esx - ['[CVE-2019-15902](https://nvd.nist.gov/vuln/detail/CVE-2019-15902)', 
'[CVE-2019-10638](https://nvd.nist.gov/vuln/detail/CVE-2019-10638)', 
'[CVE-2019-15118](https://nvd.nist.gov/vuln/detail/CVE-2019-15118)', 
'[CVE-2019-16994](https://nvd.nist.gov/vuln/detail/CVE-2019-16994)', 
'[CVE-2019-17351](https://nvd.nist.gov/vuln/detail/CVE-2019-17351)']
  
linux - ['[CVE-2019-15902](https://nvd.nist.gov/vuln/detail/CVE-2019-15902)', 
'[CVE-2019-10638](https://nvd.nist.gov/vuln/detail/CVE-2019-10638)', 
'[CVE-2019-15118](https://nvd.nist.gov/vuln/detail/CVE-2019-15118)', 
'[CVE-2019-16994](https://nvd.nist.gov/vuln/detail/CVE-2019-16994)', 
'[CVE-2019-17351](https://nvd.nist.gov/vuln/detail/CVE-2019-17351)']
  
httpd - ['[CVE-2019-10098](https://nvd.nist.gov/vuln/detail/CVE-2019-10098)', 
'[CVE-2019-10092](https://nvd.nist.gov/vuln/detail/CVE-2019-10092)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-aws', 'linux-secure', 'linux-esx', 'linux'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
linux-aws-oprofile-4.9.193-1.ph2.x86_64.rpm | size : 36K , sha256 : 
fadc2f05cb182be2aead99e06a6aa3cf46f7db7d8411b12be79437eeae5734af , build time : Thu, 03 Oct 2019 05:48:09 UTC
  
linux-aws-drivers-gpu-4.9.193-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
fb3a7abe674e80132ab5265542e57fd63863ffff124b78763b010fe9208f1be6 , build time : Thu, 03 Oct 2019 05:48:09 UTC
  
linux-aws-sound-4.9.193-1.ph2.x86_64.rpm | size : 264K , sha256 : 
70a2c69dadfb67f689c8bb12db32ade8621dc6e18b38ea4dc1c60fa7e28b8000 , build time : Thu, 03 Oct 2019 05:48:09 UTC
  
linux-aws-4.9.193-1.ph2.x86_64.rpm | size : 17M , sha256 : 
c34e87ef1bc41b7f16e13f31da375b7b2e97f04a8286c866e2a2d9c21c9f5615 , build time : Thu, 03 Oct 2019 05:48:09 UTC
  
linux-aws-debuginfo-4.9.193-1.ph2.x86_64.rpm | size : 461M , sha256 : 
36d38d1506c1bc3863ed1fb1bcbf6f7b3e0bdabaf7cdd5bb7f0378c569f0e335 , build time : Thu, 03 Oct 2019 05:48:09 UTC
  
linux-aws-devel-4.9.193-1.ph2.x86_64.rpm | size : 11M , sha256 : 
892865e0e0287278ad3da02f46215339543243fbd2fd9c73e44513e581be4972 , build time : Thu, 03 Oct 2019 05:48:09 UTC
  
linux-aws-docs-4.9.193-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
82a32b8179f6cde1d1ee2f0fa881d26e38183231284e6d5cb70eb16d8dad3a5b , build time : Thu, 03 Oct 2019 05:48:09 UTC
  
linux-aws-oprofile-4.9.193-1.ph2.x86_64.rpm | size : 36K , sha256 : 
fadc2f05cb182be2aead99e06a6aa3cf46f7db7d8411b12be79437eeae5734af , build time : Thu, 03 Oct 2019 05:48:09 UTC
  
linux-aws-drivers-gpu-4.9.193-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
fb3a7abe674e80132ab5265542e57fd63863ffff124b78763b010fe9208f1be6 , build time : Thu, 03 Oct 2019 05:48:09 UTC
  
linux-aws-sound-4.9.193-1.ph2.x86_64.rpm | size : 264K , sha256 : 
70a2c69dadfb67f689c8bb12db32ade8621dc6e18b38ea4dc1c60fa7e28b8000 , build time : Thu, 03 Oct 2019 05:48:09 UTC
  
linux-aws-4.9.193-1.ph2.x86_64.rpm | size : 17M , sha256 : 
c34e87ef1bc41b7f16e13f31da375b7b2e97f04a8286c866e2a2d9c21c9f5615 , build time : Thu, 03 Oct 2019 05:48:09 UTC
  
linux-aws-debuginfo-4.9.193-1.ph2.x86_64.rpm | size : 461M , sha256 : 
36d38d1506c1bc3863ed1fb1bcbf6f7b3e0bdabaf7cdd5bb7f0378c569f0e335 , build time : Thu, 03 Oct 2019 05:48:09 UTC
  
linux-aws-devel-4.9.193-1.ph2.x86_64.rpm | size : 11M , sha256 : 
892865e0e0287278ad3da02f46215339543243fbd2fd9c73e44513e581be4972 , build time : Thu, 03 Oct 2019 05:48:09 UTC
  
linux-aws-docs-4.9.193-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
82a32b8179f6cde1d1ee2f0fa881d26e38183231284e6d5cb70eb16d8dad3a5b , build time : Thu, 03 Oct 2019 05:48:09 UTC
  
linux-aws-oprofile-4.9.193-1.ph2.x86_64.rpm | size : 36K , sha256 : 
fadc2f05cb182be2aead99e06a6aa3cf46f7db7d8411b12be79437eeae5734af , build time : Thu, 03 Oct 2019 05:48:09 UTC
  
linux-aws-drivers-gpu-4.9.193-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
fb3a7abe674e80132ab5265542e57fd63863ffff124b78763b010fe9208f1be6 , build time : Thu, 03 Oct 2019 05:48:09 UTC
  
linux-aws-sound-4.9.193-1.ph2.x86_64.rpm | size : 264K , sha256 : 
70a2c69dadfb67f689c8bb12db32ade8621dc6e18b38ea4dc1c60fa7e28b8000 , build time : Thu, 03 Oct 2019 05:48:09 UTC
  
linux-aws-4.9.193-1.ph2.x86_64.rpm | size : 17M , sha256 : 
c34e87ef1bc41b7f16e13f31da375b7b2e97f04a8286c866e2a2d9c21c9f5615 , build time : Thu, 03 Oct 2019 05:48:09 UTC
  
linux-aws-debuginfo-4.9.193-1.ph2.x86_64.rpm | size : 461M , sha256 : 
36d38d1506c1bc3863ed1fb1bcbf6f7b3e0bdabaf7cdd5bb7f0378c569f0e335 , build time : Thu, 03 Oct 2019 05:48:09 UTC
  
linux-aws-devel-4.9.193-1.ph2.x86_64.rpm | size : 11M , sha256 : 
892865e0e0287278ad3da02f46215339543243fbd2fd9c73e44513e581be4972 , build time : Thu, 03 Oct 2019 05:48:09 UTC
  
linux-aws-docs-4.9.193-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
82a32b8179f6cde1d1ee2f0fa881d26e38183231284e6d5cb70eb16d8dad3a5b , build time : Thu, 03 Oct 2019 05:48:09 UTC
  
linux-secure-4.9.193-1.ph2.x86_64.rpm | size : 22M , sha256 : 
be0615c408788a64d3cf62ad0ee95a15e39ad231d283e34e58aa9f769ea8aa35 , build time : Thu, 03 Oct 2019 21:39:13 UTC
  
linux-secure-devel-4.9.193-1.ph2.x86_64.rpm | size : 11M , sha256 : 
5a4287091a3427a9551e5d6bac53f022d9c26a53b25eae61573468f44dc76839 , build time : Thu, 03 Oct 2019 05:46:19 UTC
  
linux-secure-docs-4.9.193-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
3b0b413bebe273e26ab091e1577d82e28d468ddfbadf8f12e0064e235e83d525 , build time : Thu, 03 Oct 2019 05:46:19 UTC
  
linux-secure-lkcm-4.9.193-1.ph2.x86_64.rpm | size : 28K , sha256 : 
b7680eac8f500465ad087e542c59f1b456aa6d70515dd77d713cbb4f1d7eb483 , build time : Thu, 03 Oct 2019 05:46:19 UTC
  
linux-secure-debuginfo-4.9.193-1.ph2.x86_64.rpm | size : 179M , sha256 : 
6cac0ce003a1e757a3ea486a75bc1c8398a030aed35a4266cfe15f181336bf91 , build time : Thu, 03 Oct 2019 05:46:19 UTC
  
linux-secure-4.9.193-1.ph2.x86_64.rpm | size : 22M , sha256 : 
be0615c408788a64d3cf62ad0ee95a15e39ad231d283e34e58aa9f769ea8aa35 , build time : Thu, 03 Oct 2019 21:39:13 UTC
  
linux-secure-devel-4.9.193-1.ph2.x86_64.rpm | size : 11M , sha256 : 
5a4287091a3427a9551e5d6bac53f022d9c26a53b25eae61573468f44dc76839 , build time : Thu, 03 Oct 2019 05:46:19 UTC
  
linux-secure-docs-4.9.193-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
3b0b413bebe273e26ab091e1577d82e28d468ddfbadf8f12e0064e235e83d525 , build time : Thu, 03 Oct 2019 05:46:19 UTC
  
linux-secure-lkcm-4.9.193-1.ph2.x86_64.rpm | size : 28K , sha256 : 
b7680eac8f500465ad087e542c59f1b456aa6d70515dd77d713cbb4f1d7eb483 , build time : Thu, 03 Oct 2019 05:46:19 UTC
  
linux-secure-debuginfo-4.9.193-1.ph2.x86_64.rpm | size : 179M , sha256 : 
6cac0ce003a1e757a3ea486a75bc1c8398a030aed35a4266cfe15f181336bf91 , build time : Thu, 03 Oct 2019 05:46:19 UTC
  
linux-esx-4.9.193-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
c213384076b2bcccdee9f3e6e92a5ae58c92a9f23e09482f4a37858fcee2d5be , build time : Thu, 03 Oct 2019 21:39:02 UTC
  
linux-esx-debuginfo-4.9.193-1.ph2.x86_64.rpm | size : 205M , sha256 : 
993d3a64d3f2933cd081104d5fc936d1b08f6a95dd1fe46b7f49f1f937cc0c83 , build time : Thu, 03 Oct 2019 05:44:26 UTC
  
linux-esx-docs-4.9.193-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
60dfa21d32778c59e95dde4cdec29e2508afaafe7d352e0867c39b1dcc896aa4 , build time : Thu, 03 Oct 2019 05:44:26 UTC
  
linux-esx-devel-4.9.193-1.ph2.x86_64.rpm | size : 11M , sha256 : 
11fb69ed59aee15dc23bc6a2da756b49482297007f2f90dd3278181ada633dfb , build time : Thu, 03 Oct 2019 05:44:26 UTC
  
linux-esx-4.9.193-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
c213384076b2bcccdee9f3e6e92a5ae58c92a9f23e09482f4a37858fcee2d5be , build time : Thu, 03 Oct 2019 21:39:02 UTC
  
linux-esx-debuginfo-4.9.193-1.ph2.x86_64.rpm | size : 205M , sha256 : 
993d3a64d3f2933cd081104d5fc936d1b08f6a95dd1fe46b7f49f1f937cc0c83 , build time : Thu, 03 Oct 2019 05:44:26 UTC
  
linux-esx-docs-4.9.193-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
60dfa21d32778c59e95dde4cdec29e2508afaafe7d352e0867c39b1dcc896aa4 , build time : Thu, 03 Oct 2019 05:44:26 UTC
  
linux-esx-devel-4.9.193-1.ph2.x86_64.rpm | size : 11M , sha256 : 
11fb69ed59aee15dc23bc6a2da756b49482297007f2f90dd3278181ada633dfb , build time : Thu, 03 Oct 2019 05:44:26 UTC
  
linux-aws-oprofile-4.9.193-1.ph2.x86_64.rpm | size : 36K , sha256 : 
fadc2f05cb182be2aead99e06a6aa3cf46f7db7d8411b12be79437eeae5734af , build time : Thu, 03 Oct 2019 05:48:09 UTC
  
linux-aws-drivers-gpu-4.9.193-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
fb3a7abe674e80132ab5265542e57fd63863ffff124b78763b010fe9208f1be6 , build time : Thu, 03 Oct 2019 05:48:09 UTC
  
linux-secure-lkcm-4.9.193-1.ph2.x86_64.rpm | size : 28K , sha256 : 
b7680eac8f500465ad087e542c59f1b456aa6d70515dd77d713cbb4f1d7eb483 , build time : Thu, 03 Oct 2019 05:46:19 UTC
  
linux-devel-4.9.193-1.ph2.x86_64.rpm | size : 11M , sha256 : 
fa33ab95458e0fa6ecf173f8212dd9dab7e1022a68abc4c6efcb80f2f7c30169 , build time : Thu, 03 Oct 2019 05:49:16 UTC
  
linux-sound-4.9.193-1.ph2.x86_64.rpm | size : 272K , sha256 : 
610b03c97849aeab952899f8c674b19d6cea76a16ac5e5b7c48318d44842b730 , build time : Thu, 03 Oct 2019 05:49:16 UTC
  
linux-drivers-gpu-4.9.193-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
2dc5efacf8ce6702ccb2ea116bbe8df69965b03f954e3799721b9d3139a65ad7 , build time : Thu, 03 Oct 2019 05:49:16 UTC
  
linux-esx-docs-4.9.193-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
60dfa21d32778c59e95dde4cdec29e2508afaafe7d352e0867c39b1dcc896aa4 , build time : Thu, 03 Oct 2019 05:44:26 UTC
  
linux-docs-4.9.193-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
a9c7e54bd3f9a5a2a84cc3deaf49d3cb6f94b7a134abe69209edae1e2828f89a , build time : Thu, 03 Oct 2019 05:49:16 UTC
  
linux-esx-4.9.193-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
c213384076b2bcccdee9f3e6e92a5ae58c92a9f23e09482f4a37858fcee2d5be , build time : Thu, 03 Oct 2019 21:39:02 UTC
  
linux-aws-docs-4.9.193-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
82a32b8179f6cde1d1ee2f0fa881d26e38183231284e6d5cb70eb16d8dad3a5b , build time : Thu, 03 Oct 2019 05:48:09 UTC
  
linux-debuginfo-4.9.193-1.ph2.x86_64.rpm | size : 476M , sha256 : 
069ae28ea1dace2cf5aaf20d09e95050bf530e9dfd8619ce979d1e5e397fc4fb , build time : Thu, 03 Oct 2019 05:49:16 UTC
  
linux-esx-devel-4.9.193-1.ph2.x86_64.rpm | size : 11M , sha256 : 
11fb69ed59aee15dc23bc6a2da756b49482297007f2f90dd3278181ada633dfb , build time : Thu, 03 Oct 2019 05:44:26 UTC
  
linux-esx-debuginfo-4.9.193-1.ph2.x86_64.rpm | size : 205M , sha256 : 
993d3a64d3f2933cd081104d5fc936d1b08f6a95dd1fe46b7f49f1f937cc0c83 , build time : Thu, 03 Oct 2019 05:44:26 UTC
  
linux-oprofile-4.9.193-1.ph2.x86_64.rpm | size : 48K , sha256 : 
5c3872a5b5fbee5ded2f3ed9bf89f12979e4937ac551df758f19305dba672e7b , build time : Thu, 03 Oct 2019 05:49:16 UTC
  
linux-secure-devel-4.9.193-1.ph2.x86_64.rpm | size : 11M , sha256 : 
5a4287091a3427a9551e5d6bac53f022d9c26a53b25eae61573468f44dc76839 , build time : Thu, 03 Oct 2019 05:46:19 UTC
  
linux-aws-debuginfo-4.9.193-1.ph2.x86_64.rpm | size : 461M , sha256 : 
36d38d1506c1bc3863ed1fb1bcbf6f7b3e0bdabaf7cdd5bb7f0378c569f0e335 , build time : Thu, 03 Oct 2019 05:48:09 UTC
  
linux-api-headers-4.9.193-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
0b529d03d28e63eafafb760a85630fffb1dce7a0b9668804e38df4ac9d1de4f6 , build time : Thu, 03 Oct 2019 05:10:42 UTC
  
linux-4.9.193-1.ph2.x86_64.rpm | size : 20M , sha256 : c73046700627d61b5233290314defe45eaad685e9f5739bdc206059aab3a686b 
, build time : Thu, 03 Oct 2019 21:38:51 UTC
  
linux-aws-devel-4.9.193-1.ph2.x86_64.rpm | size : 11M , sha256 : 
892865e0e0287278ad3da02f46215339543243fbd2fd9c73e44513e581be4972 , build time : Thu, 03 Oct 2019 05:48:09 UTC
  
linux-secure-debuginfo-4.9.193-1.ph2.x86_64.rpm | size : 179M , sha256 : 
6cac0ce003a1e757a3ea486a75bc1c8398a030aed35a4266cfe15f181336bf91 , build time : Thu, 03 Oct 2019 05:46:19 UTC
  
linux-tools-4.9.193-1.ph2.x86_64.rpm | size : 8.3M , sha256 : 
1f60607ae2503bc31142f41d3acb646b3f3343134712e931a9de5f7d647cd45e , build time : Thu, 03 Oct 2019 05:49:16 UTC
  
linux-aws-sound-4.9.193-1.ph2.x86_64.rpm | size : 264K , sha256 : 
70a2c69dadfb67f689c8bb12db32ade8621dc6e18b38ea4dc1c60fa7e28b8000 , build time : Thu, 03 Oct 2019 05:48:09 UTC
  
linux-aws-4.9.193-1.ph2.x86_64.rpm | size : 17M , sha256 : 
c34e87ef1bc41b7f16e13f31da375b7b2e97f04a8286c866e2a2d9c21c9f5615 , build time : Thu, 03 Oct 2019 05:48:09 UTC
  
linux-secure-4.9.193-1.ph2.x86_64.rpm | size : 22M , sha256 : 
be0615c408788a64d3cf62ad0ee95a15e39ad231d283e34e58aa9f769ea8aa35 , build time : Thu, 03 Oct 2019 21:39:13 UTC
  
linux-secure-docs-4.9.193-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
3b0b413bebe273e26ab091e1577d82e28d468ddfbadf8f12e0064e235e83d525 , build time : Thu, 03 Oct 2019 05:46:19 UTC
  
linux-aws-oprofile-4.9.193-1.ph2.x86_64.rpm | size : 36K , sha256 : 
fadc2f05cb182be2aead99e06a6aa3cf46f7db7d8411b12be79437eeae5734af , build time : Thu, 03 Oct 2019 05:48:09 UTC
  
linux-aws-drivers-gpu-4.9.193-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
fb3a7abe674e80132ab5265542e57fd63863ffff124b78763b010fe9208f1be6 , build time : Thu, 03 Oct 2019 05:48:09 UTC
  
linux-secure-lkcm-4.9.193-1.ph2.x86_64.rpm | size : 28K , sha256 : 
b7680eac8f500465ad087e542c59f1b456aa6d70515dd77d713cbb4f1d7eb483 , build time : Thu, 03 Oct 2019 05:46:19 UTC
  
linux-devel-4.9.193-1.ph2.x86_64.rpm | size : 11M , sha256 : 
fa33ab95458e0fa6ecf173f8212dd9dab7e1022a68abc4c6efcb80f2f7c30169 , build time : Thu, 03 Oct 2019 05:49:16 UTC
  
linux-sound-4.9.193-1.ph2.x86_64.rpm | size : 272K , sha256 : 
610b03c97849aeab952899f8c674b19d6cea76a16ac5e5b7c48318d44842b730 , build time : Thu, 03 Oct 2019 05:49:16 UTC
  
linux-drivers-gpu-4.9.193-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
2dc5efacf8ce6702ccb2ea116bbe8df69965b03f954e3799721b9d3139a65ad7 , build time : Thu, 03 Oct 2019 05:49:16 UTC
  
linux-esx-docs-4.9.193-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
60dfa21d32778c59e95dde4cdec29e2508afaafe7d352e0867c39b1dcc896aa4 , build time : Thu, 03 Oct 2019 05:44:26 UTC
  
linux-docs-4.9.193-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
a9c7e54bd3f9a5a2a84cc3deaf49d3cb6f94b7a134abe69209edae1e2828f89a , build time : Thu, 03 Oct 2019 05:49:16 UTC
  
linux-esx-4.9.193-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
c213384076b2bcccdee9f3e6e92a5ae58c92a9f23e09482f4a37858fcee2d5be , build time : Thu, 03 Oct 2019 21:39:02 UTC
  
linux-aws-docs-4.9.193-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
82a32b8179f6cde1d1ee2f0fa881d26e38183231284e6d5cb70eb16d8dad3a5b , build time : Thu, 03 Oct 2019 05:48:09 UTC
  
linux-debuginfo-4.9.193-1.ph2.x86_64.rpm | size : 476M , sha256 : 
069ae28ea1dace2cf5aaf20d09e95050bf530e9dfd8619ce979d1e5e397fc4fb , build time : Thu, 03 Oct 2019 05:49:16 UTC
  
linux-esx-devel-4.9.193-1.ph2.x86_64.rpm | size : 11M , sha256 : 
11fb69ed59aee15dc23bc6a2da756b49482297007f2f90dd3278181ada633dfb , build time : Thu, 03 Oct 2019 05:44:26 UTC
  
linux-esx-debuginfo-4.9.193-1.ph2.x86_64.rpm | size : 205M , sha256 : 
993d3a64d3f2933cd081104d5fc936d1b08f6a95dd1fe46b7f49f1f937cc0c83 , build time : Thu, 03 Oct 2019 05:44:26 UTC
  
linux-oprofile-4.9.193-1.ph2.x86_64.rpm | size : 48K , sha256 : 
5c3872a5b5fbee5ded2f3ed9bf89f12979e4937ac551df758f19305dba672e7b , build time : Thu, 03 Oct 2019 05:49:16 UTC
  
linux-secure-devel-4.9.193-1.ph2.x86_64.rpm | size : 11M , sha256 : 
5a4287091a3427a9551e5d6bac53f022d9c26a53b25eae61573468f44dc76839 , build time : Thu, 03 Oct 2019 05:46:19 UTC
  
linux-aws-debuginfo-4.9.193-1.ph2.x86_64.rpm | size : 461M , sha256 : 
36d38d1506c1bc3863ed1fb1bcbf6f7b3e0bdabaf7cdd5bb7f0378c569f0e335 , build time : Thu, 03 Oct 2019 05:48:09 UTC
  
linux-api-headers-4.9.193-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
0b529d03d28e63eafafb760a85630fffb1dce7a0b9668804e38df4ac9d1de4f6 , build time : Thu, 03 Oct 2019 05:10:42 UTC
  
linux-4.9.193-1.ph2.x86_64.rpm | size : 20M , sha256 : c73046700627d61b5233290314defe45eaad685e9f5739bdc206059aab3a686b 
, build time : Thu, 03 Oct 2019 21:38:51 UTC
  
linux-aws-devel-4.9.193-1.ph2.x86_64.rpm | size : 11M , sha256 : 
892865e0e0287278ad3da02f46215339543243fbd2fd9c73e44513e581be4972 , build time : Thu, 03 Oct 2019 05:48:09 UTC
  
linux-secure-debuginfo-4.9.193-1.ph2.x86_64.rpm | size : 179M , sha256 : 
6cac0ce003a1e757a3ea486a75bc1c8398a030aed35a4266cfe15f181336bf91 , build time : Thu, 03 Oct 2019 05:46:19 UTC
  
linux-tools-4.9.193-1.ph2.x86_64.rpm | size : 8.3M , sha256 : 
1f60607ae2503bc31142f41d3acb646b3f3343134712e931a9de5f7d647cd45e , build time : Thu, 03 Oct 2019 05:49:16 UTC
  
linux-aws-sound-4.9.193-1.ph2.x86_64.rpm | size : 264K , sha256 : 
70a2c69dadfb67f689c8bb12db32ade8621dc6e18b38ea4dc1c60fa7e28b8000 , build time : Thu, 03 Oct 2019 05:48:09 UTC
  
linux-aws-4.9.193-1.ph2.x86_64.rpm | size : 17M , sha256 : 
c34e87ef1bc41b7f16e13f31da375b7b2e97f04a8286c866e2a2d9c21c9f5615 , build time : Thu, 03 Oct 2019 05:48:09 UTC
  
linux-secure-4.9.193-1.ph2.x86_64.rpm | size : 22M , sha256 : 
be0615c408788a64d3cf62ad0ee95a15e39ad231d283e34e58aa9f769ea8aa35 , build time : Thu, 03 Oct 2019 21:39:13 UTC
  
linux-secure-docs-4.9.193-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
3b0b413bebe273e26ab091e1577d82e28d468ddfbadf8f12e0064e235e83d525 , build time : Thu, 03 Oct 2019 05:46:19 UTC
  
httpd-devel-2.4.41-1.ph2.x86_64.rpm | size : 196K , sha256 : 
1c30ffe7f109464d9cff156123157f6e24f65bb27fdbf736a35e57dde209fffe , build time : Thu, 03 Oct 2019 05:29:39 UTC
  
httpd-tools-2.4.41-1.ph2.x86_64.rpm | size : 20K , sha256 : 
b016e95c6135c7b7c359c6bcd52e30389b72dcb36cd38c31aad2220ff2fc752d , build time : Thu, 03 Oct 2019 05:29:39 UTC
  
httpd-docs-2.4.41-1.ph2.x86_64.rpm | size : 5.4M , sha256 : 
b7becc67c537945e596bb0913fc9e3e77edad6328dfe6eb5049b19ddfb80b80f , build time : Thu, 03 Oct 2019 05:29:39 UTC
  
httpd-2.4.41-1.ph2.x86_64.rpm | size : 1.9M , sha256 : a1dfa5435127f900ee835264d93412aee6d274a64a77f456887441acbabc49ee 
, build time : Thu, 03 Oct 2019 05:29:39 UTC
  
httpd-debuginfo-2.4.41-1.ph2.x86_64.rpm | size : 5.3M , sha256 : 
66d72595f5a15702dcaaf0167177f3ac06aa2030dfbfa7949a77623d515033a1 , build time : Thu, 03 Oct 2019 05:29:39 UTC
  
httpd-devel-2.4.41-1.ph2.x86_64.rpm | size : 196K , sha256 : 
1c30ffe7f109464d9cff156123157f6e24f65bb27fdbf736a35e57dde209fffe , build time : Thu, 03 Oct 2019 05:29:39 UTC
  
httpd-tools-2.4.41-1.ph2.x86_64.rpm | size : 20K , sha256 : 
b016e95c6135c7b7c359c6bcd52e30389b72dcb36cd38c31aad2220ff2fc752d , build time : Thu, 03 Oct 2019 05:29:39 UTC
  
httpd-docs-2.4.41-1.ph2.x86_64.rpm | size : 5.4M , sha256 : 
b7becc67c537945e596bb0913fc9e3e77edad6328dfe6eb5049b19ddfb80b80f , build time : Thu, 03 Oct 2019 05:29:39 UTC
  
httpd-2.4.41-1.ph2.x86_64.rpm | size : 1.9M , sha256 : a1dfa5435127f900ee835264d93412aee6d274a64a77f456887441acbabc49ee 
, build time : Thu, 03 Oct 2019 05:29:39 UTC
  
httpd-debuginfo-2.4.41-1.ph2.x86_64.rpm | size : 5.3M , sha256 : 
66d72595f5a15702dcaaf0167177f3ac06aa2030dfbfa7949a77623d515033a1 , build time : Thu, 03 Oct 2019 05:29:39 UTC
  
httpd-devel-2.4.41-1.ph2.x86_64.rpm | size : 196K , sha256 : 
1c30ffe7f109464d9cff156123157f6e24f65bb27fdbf736a35e57dde209fffe , build time : Thu, 03 Oct 2019 05:29:39 UTC
  
httpd-tools-2.4.41-1.ph2.x86_64.rpm | size : 20K , sha256 : 
b016e95c6135c7b7c359c6bcd52e30389b72dcb36cd38c31aad2220ff2fc752d , build time : Thu, 03 Oct 2019 05:29:39 UTC
  
httpd-docs-2.4.41-1.ph2.x86_64.rpm | size : 5.4M , sha256 : 
b7becc67c537945e596bb0913fc9e3e77edad6328dfe6eb5049b19ddfb80b80f , build time : Thu, 03 Oct 2019 05:29:39 UTC
  
httpd-2.4.41-1.ph2.x86_64.rpm | size : 1.9M , sha256 : a1dfa5435127f900ee835264d93412aee6d274a64a77f456887441acbabc49ee 
, build time : Thu, 03 Oct 2019 05:29:39 UTC
  
httpd-debuginfo-2.4.41-1.ph2.x86_64.rpm | size : 5.3M , sha256 : 
66d72595f5a15702dcaaf0167177f3ac06aa2030dfbfa7949a77623d515033a1 , build time : Thu, 03 Oct 2019 05:29:39 UTC
