



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2018-0068
  
Type            : Security
  
Severity        : ['Critical', 'Moderate']
  
Issue date      : 2018-07-09
  
Affected Release: 2.0

## Details
  
Updates of ['linux-aws', 'linux-secure', 'linux-esx', 'linux', 'curl'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
curl - ['[CVE-2018-1000300](https://nvd.nist.gov/vuln/detail/CVE-2018-1000300)', 
'[CVE-2018-1000301](https://nvd.nist.gov/vuln/detail/CVE-2018-1000301)']

### Moderate
  
linux-aws - ['[CVE-2018-1118](https://nvd.nist.gov/vuln/detail/CVE-2018-1118)']
  
linux-secure - ['[CVE-2018-1118](https://nvd.nist.gov/vuln/detail/CVE-2018-1118)']
  
linux-esx - ['[CVE-2018-1118](https://nvd.nist.gov/vuln/detail/CVE-2018-1118)']
  
linux - ['[CVE-2018-1118](https://nvd.nist.gov/vuln/detail/CVE-2018-1118)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-aws', 'linux-secure', 'linux-esx', 'linux'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
linux-aws-drivers-gpu-4.9.111-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
f7de821212cb7427ee99b98e5fd2a56812322a56080e1b49468cf92f0d0f807b , build time : Mon, 09 Jul 2018 14:50:21 UTC
  
linux-aws-devel-4.9.111-1.ph2.x86_64.rpm | size : 11M , sha256 : 
4e93b5908d79ed22c1e05440145581fa623b8652b93f0c4033ff2d7659e2e77e , build time : Mon, 09 Jul 2018 14:50:21 UTC
  
linux-aws-debuginfo-4.9.111-1.ph2.x86_64.rpm | size : 468M , sha256 : 
62349f44028925bc6443d2e0367fa8f029bc9279ca1ae5a5ff873aa78525594b , build time : Mon, 09 Jul 2018 14:50:21 UTC
  
linux-aws-docs-4.9.111-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
eac4a1043342e4b8936613fed9ebc1279036ce9a7097b1471ffec112f9611dff , build time : Mon, 09 Jul 2018 14:50:21 UTC
  
linux-aws-sound-4.9.111-1.ph2.x86_64.rpm | size : 260K , sha256 : 
2bca65f76b5685d4b249f799f8c2304dac51c807ef2747e9d3a6267c38a45cf9 , build time : Mon, 09 Jul 2018 14:50:21 UTC
  
linux-aws-tools-4.9.111-1.ph2.x86_64.rpm | size : 8.2M , sha256 : 
508bd3d740d89453c1ccf5c953f222fab84a71e2e85f7a889c61fce73e161aa1 , build time : Mon, 09 Jul 2018 14:50:21 UTC
  
linux-aws-4.9.111-1.ph2.x86_64.rpm | size : 17M , sha256 : 
52898fbceff28e4328446ee739ae43bfae32f8e69ce0971b7b64bddca2e7414d , build time : Mon, 09 Jul 2018 14:50:21 UTC
  
linux-aws-oprofile-4.9.111-1.ph2.x86_64.rpm | size : 32K , sha256 : 
884295ef6669d2e62493fedb5cd8401af3acc35655011db695097fe9736a38b1 , build time : Mon, 09 Jul 2018 14:50:21 UTC
  
linux-secure-debuginfo-4.9.111-1.ph2.x86_64.rpm | size : 180M , sha256 : 
1b061a0645f2a8494f10d9b7472fce1adff10c0ab9783e1b8b63e656ec8ecf92 , build time : Mon, 09 Jul 2018 14:44:44 UTC
  
linux-secure-4.9.111-1.ph2.x86_64.rpm | size : 21M , sha256 : 
fcf293efc2e5eaeb0ce147b1dea347b742747b1235f488789a16784a877aa9e7 , build time : Mon, 09 Jul 2018 16:06:30 UTC
  
linux-secure-devel-4.9.111-1.ph2.x86_64.rpm | size : 11M , sha256 : 
f6ae63fd833e40f1042a237495c67e85c58bad0c5eb7a51102113a45b8c2b1db , build time : Mon, 09 Jul 2018 14:44:44 UTC
  
linux-secure-docs-4.9.111-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
44b210b9886af5a84bd8c4da6b120f02d8452be026da4a1866c21d8696250962 , build time : Mon, 09 Jul 2018 14:44:44 UTC
  
linux-secure-lkcm-4.9.111-1.ph2.x86_64.rpm | size : 24K , sha256 : 
e9618ed05565efdace0070c98ad96266df04c6ae54b3d9dcac79965f1573eb41 , build time : Mon, 09 Jul 2018 14:44:44 UTC
  
linux-esx-debuginfo-4.9.111-1.ph2.x86_64.rpm | size : 204M , sha256 : 
d466965b2a6cbbd9a7f8bc2977525bb830407656e01d79c1f079e423c7282d85 , build time : Mon, 09 Jul 2018 14:13:15 UTC
  
linux-esx-4.9.111-1.ph2.x86_64.rpm | size : 8.8M , sha256 : 
91bfd72796a9da4a86aa944b37785862d3cf1dcc19765eb53954238e63147ae9 , build time : Mon, 09 Jul 2018 16:06:13 UTC
  
linux-esx-devel-4.9.111-1.ph2.x86_64.rpm | size : 11M , sha256 : 
2d82e338699d4eecb37660cdd783c58f35f5e2161aa36db22eb667a0d9b3514d , build time : Mon, 09 Jul 2018 14:13:15 UTC
  
linux-esx-docs-4.9.111-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
5338e0ed61839339bcdbf744fecdca961eb232f42e2f0594cc6d7af04007fafd , build time : Mon, 09 Jul 2018 14:13:15 UTC
  
linux-devel-4.9.111-1.ph2.x86_64.rpm | size : 11M , sha256 : 
4a1110a4e691bdd76421f8e94a108a72a10734a06512c3817beb264d762bedd1 , build time : Mon, 09 Jul 2018 14:49:00 UTC
  
linux-esx-devel-4.9.111-1.ph2.x86_64.rpm | size : 11M , sha256 : 
2d82e338699d4eecb37660cdd783c58f35f5e2161aa36db22eb667a0d9b3514d , build time : Mon, 09 Jul 2018 14:13:15 UTC
  
linux-aws-devel-4.9.111-1.ph2.x86_64.rpm | size : 11M , sha256 : 
4e93b5908d79ed22c1e05440145581fa623b8652b93f0c4033ff2d7659e2e77e , build time : Mon, 09 Jul 2018 14:50:21 UTC
  
linux-api-headers-4.9.111-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
67248776c3e83d0a91c6aa80ec5f48549d0ddc940a34171918893240dc173eb8 , build time : Mon, 09 Jul 2018 13:30:27 UTC
  
linux-aws-sound-4.9.111-1.ph2.x86_64.rpm | size : 260K , sha256 : 
2bca65f76b5685d4b249f799f8c2304dac51c807ef2747e9d3a6267c38a45cf9 , build time : Mon, 09 Jul 2018 14:50:21 UTC
  
linux-oprofile-4.9.111-1.ph2.x86_64.rpm | size : 44K , sha256 : 
9a8f00a30816430201fc8f33b8e4cf64e91f1c77d4fd78a1ab98f7c6deb6ef96 , build time : Mon, 09 Jul 2018 14:49:00 UTC
  
linux-secure-docs-4.9.111-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
44b210b9886af5a84bd8c4da6b120f02d8452be026da4a1866c21d8696250962 , build time : Mon, 09 Jul 2018 14:44:44 UTC
  
linux-aws-oprofile-4.9.111-1.ph2.x86_64.rpm | size : 32K , sha256 : 
884295ef6669d2e62493fedb5cd8401af3acc35655011db695097fe9736a38b1 , build time : Mon, 09 Jul 2018 14:50:21 UTC
  
linux-aws-drivers-gpu-4.9.111-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
f7de821212cb7427ee99b98e5fd2a56812322a56080e1b49468cf92f0d0f807b , build time : Mon, 09 Jul 2018 14:50:21 UTC
  
linux-aws-debuginfo-4.9.111-1.ph2.x86_64.rpm | size : 468M , sha256 : 
62349f44028925bc6443d2e0367fa8f029bc9279ca1ae5a5ff873aa78525594b , build time : Mon, 09 Jul 2018 14:50:21 UTC
  
linux-4.9.111-1.ph2.x86_64.rpm | size : 19M , sha256 : 1353f4dc89507d7795c2fe855f78b749698786640ccb7a982b3dfbd69b93c503 
, build time : Mon, 09 Jul 2018 16:05:53 UTC
  
linux-aws-tools-4.9.111-1.ph2.x86_64.rpm | size : 8.2M , sha256 : 
508bd3d740d89453c1ccf5c953f222fab84a71e2e85f7a889c61fce73e161aa1 , build time : Mon, 09 Jul 2018 14:50:21 UTC
  
linux-secure-4.9.111-1.ph2.x86_64.rpm | size : 21M , sha256 : 
fcf293efc2e5eaeb0ce147b1dea347b742747b1235f488789a16784a877aa9e7 , build time : Mon, 09 Jul 2018 16:06:30 UTC
  
linux-aws-docs-4.9.111-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
eac4a1043342e4b8936613fed9ebc1279036ce9a7097b1471ffec112f9611dff , build time : Mon, 09 Jul 2018 14:50:21 UTC
  
linux-tools-4.9.111-1.ph2.x86_64.rpm | size : 8.2M , sha256 : 
3303b5462a43323c814fc8ef6b0e5280a11ad7c22f6775fe96dce340785c2149 , build time : Mon, 09 Jul 2018 14:49:00 UTC
  
linux-esx-4.9.111-1.ph2.x86_64.rpm | size : 8.8M , sha256 : 
91bfd72796a9da4a86aa944b37785862d3cf1dcc19765eb53954238e63147ae9 , build time : Mon, 09 Jul 2018 16:06:13 UTC
  
linux-aws-4.9.111-1.ph2.x86_64.rpm | size : 17M , sha256 : 
52898fbceff28e4328446ee739ae43bfae32f8e69ce0971b7b64bddca2e7414d , build time : Mon, 09 Jul 2018 14:50:21 UTC
  
linux-esx-debuginfo-4.9.111-1.ph2.x86_64.rpm | size : 204M , sha256 : 
d466965b2a6cbbd9a7f8bc2977525bb830407656e01d79c1f079e423c7282d85 , build time : Mon, 09 Jul 2018 14:13:15 UTC
  
linux-sound-4.9.111-1.ph2.x86_64.rpm | size : 264K , sha256 : 
f32b12a6bb8f9a47be0099e9d7314529f86ee64268574956f1eb74ebda67757d , build time : Mon, 09 Jul 2018 14:49:00 UTC
  
linux-docs-4.9.111-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
90e1adff6672822377eafebef090a19271551a2207f7ac98afc40a489648016d , build time : Mon, 09 Jul 2018 14:49:00 UTC
  
linux-drivers-gpu-4.9.111-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
b429cd08ef99fc8cf15d75bf65d8abba985d48ed87b8d8460a191651a2bd92df , build time : Mon, 09 Jul 2018 14:49:00 UTC
  
linux-secure-debuginfo-4.9.111-1.ph2.x86_64.rpm | size : 180M , sha256 : 
1b061a0645f2a8494f10d9b7472fce1adff10c0ab9783e1b8b63e656ec8ecf92 , build time : Mon, 09 Jul 2018 14:44:44 UTC
  
linux-debuginfo-4.9.111-1.ph2.x86_64.rpm | size : 457M , sha256 : 
aada7e7ae669a6c9bff3846933df96bad0b53a52ee2e9906c480ff2f902783d4 , build time : Mon, 09 Jul 2018 14:49:00 UTC
  
linux-esx-docs-4.9.111-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
5338e0ed61839339bcdbf744fecdca961eb232f42e2f0594cc6d7af04007fafd , build time : Mon, 09 Jul 2018 14:13:15 UTC
  
linux-secure-devel-4.9.111-1.ph2.x86_64.rpm | size : 11M , sha256 : 
f6ae63fd833e40f1042a237495c67e85c58bad0c5eb7a51102113a45b8c2b1db , build time : Mon, 09 Jul 2018 14:44:44 UTC
  
linux-secure-lkcm-4.9.111-1.ph2.x86_64.rpm | size : 24K , sha256 : 
e9618ed05565efdace0070c98ad96266df04c6ae54b3d9dcac79965f1573eb41 , build time : Mon, 09 Jul 2018 14:44:44 UTC
  
curl-7.59.0-2.ph2.x86_64.rpm | size : 180K , sha256 : 090606f38dd916e7d85e2372da07968c389d38982ef50e6ae10d4e2ded6b2c63 ,
 build time : Mon, 09 Jul 2018 13:37:40 UTC
  
curl-libs-7.59.0-2.ph2.x86_64.rpm | size : 260K , sha256 : 
e30b5a47f198fd66b00249767d7c2d7531d8f9104e1f8eb7d174f3ff51bc6d4a , build time : Mon, 09 Jul 2018 13:37:40 UTC
  
curl-devel-7.59.0-2.ph2.x86_64.rpm | size : 656K , sha256 : 
cea110c52b90b44b4cecbc194a1bcbaf33727b9b9ca61224cdcbf4d116f02eff , build time : Mon, 09 Jul 2018 13:37:40 UTC
  
curl-debuginfo-7.59.0-2.ph2.x86_64.rpm | size : 36K , sha256 : 
34ed2697d3a5f19dedf7bdb78a5ed9e614a136115a300c1bfa5c01790bacc345 , build time : Mon, 09 Jul 2018 13:37:40 UTC
