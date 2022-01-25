



# Moderate Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2020-0237
  
Type            : Security
  
Severity        : ['Moderate']
  
Issue date      : 2020-04-30
  
Affected Release: 2.0

## Details
  
Updates of ['linux-aws', 'linux-secure', 'linux-esx', 'linux', 'ceph'] packages of Photon OS have been released.
## Affected Packages

### Moderate
  
linux-aws - ['[CVE-2020-12826](https://nvd.nist.gov/vuln/detail/CVE-2020-12826)']
  
linux-secure - ['[CVE-2020-12826](https://nvd.nist.gov/vuln/detail/CVE-2020-12826)']
  
linux-esx - ['[CVE-2020-12826](https://nvd.nist.gov/vuln/detail/CVE-2020-12826)']
  
linux - ['[CVE-2020-12826](https://nvd.nist.gov/vuln/detail/CVE-2020-12826)']
  
ceph - ['[CVE-2018-16846](https://nvd.nist.gov/vuln/detail/CVE-2018-16846)', 
'[CVE-2018-14662](https://nvd.nist.gov/vuln/detail/CVE-2018-14662)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-aws', 'linux-secure', 'linux-esx', 'linux'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
linux-aws-4.9.220-1.ph2.x86_64.rpm | size : 17M , sha256 : 
d06d5454a5f2a8be88d7e4aa37aa084e402cf018cf5c195ec804a780c9afba31 , build time : Fri, 01 May 2020 03:39:22 UTC
  
linux-aws-oprofile-4.9.220-1.ph2.x86_64.rpm | size : 40K , sha256 : 
5ee1d98cb422149953e58689dd10ac299b5d04318e808ac21166ddf51f7e251c , build time : Fri, 01 May 2020 03:39:22 UTC
  
linux-aws-debuginfo-4.9.220-1.ph2.x86_64.rpm | size : 461M , sha256 : 
495a42ba773f3e8c133b8f4e02fbab576be1b0afd6cdc445471145c7c475e319 , build time : Fri, 01 May 2020 03:39:22 UTC
  
linux-aws-sound-4.9.220-1.ph2.x86_64.rpm | size : 268K , sha256 : 
5036f49c29262d21c17a3f75080a481c9313c2ac8ac53d5eaa4a6008b2ccb623 , build time : Fri, 01 May 2020 03:39:22 UTC
  
linux-aws-drivers-gpu-4.9.220-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
5cc66fb30641f7747e68be447f2ccb8f230d03c0012b67a639b761dbc7f6e7ab , build time : Fri, 01 May 2020 03:39:22 UTC
  
linux-aws-docs-4.9.220-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
613e1d76287db83bb386328ded6f3bb19d6ce0195928ef285f69d123e76b3826 , build time : Fri, 01 May 2020 03:39:22 UTC
  
linux-aws-devel-4.9.220-1.ph2.x86_64.rpm | size : 11M , sha256 : 
e3deadc35ded26e529e3c6445409775426e58f2cd97c7ae9fc3473e5b9babd76 , build time : Fri, 01 May 2020 03:39:22 UTC
  
linux-secure-devel-4.9.220-1.ph2.x86_64.rpm | size : 11M , sha256 : 
7862ccbecdda663d72c193e01410da476e720ba179d0f2b2794dbfdd094ecad2 , build time : Fri, 01 May 2020 03:31:44 UTC
  
linux-secure-lkcm-4.9.220-1.ph2.x86_64.rpm | size : 28K , sha256 : 
5eedd4f1bee7c58dc490e51d126202b305d4e4983bea9af3d926dc6e79a83ab3 , build time : Fri, 01 May 2020 03:31:44 UTC
  
linux-secure-4.9.220-1.ph2.x86_64.rpm | size : 22M , sha256 : 
01ea99688157172227b5e9a0ce65123403eacb71fc4d262ec5e80af8ec2981cc , build time : Fri, 01 May 2020 04:34:50 UTC
  
linux-secure-debuginfo-4.9.220-1.ph2.x86_64.rpm | size : 180M , sha256 : 
a69122cd508f22274f09a8077e59dce5d578b269b3c9544a9e5637cb97d3ce6b , build time : Fri, 01 May 2020 03:31:44 UTC
  
linux-secure-docs-4.9.220-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
0ce32dee20ab8c2f821a4b22fb7c8b59d9721c3dadb5179509e37a5fd82b0f61 , build time : Fri, 01 May 2020 03:31:44 UTC
  
linux-esx-docs-4.9.220-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
b3fb9d23b84b037339ba3508a5844f35306563bd26f1bf4ae8963efe5b46dbe9 , build time : Fri, 01 May 2020 03:27:53 UTC
  
linux-esx-devel-4.9.220-1.ph2.x86_64.rpm | size : 11M , sha256 : 
168cd9c65772c0b97c44e90fe3f1c2fc8fbadf26e2d8dfc992c620d3aabe61b3 , build time : Fri, 01 May 2020 03:27:53 UTC
  
linux-esx-debuginfo-4.9.220-1.ph2.x86_64.rpm | size : 206M , sha256 : 
6f9a07392eab9b979c84e51e71868a34d19741e24297125c0e9590ad1225eb6f , build time : Fri, 01 May 2020 03:27:53 UTC
  
linux-esx-4.9.220-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
ca1a83c865126a23731729300ab718d2f8ff7060e43e92d5be1a92c464008a6c , build time : Fri, 01 May 2020 04:35:34 UTC
  
linux-esx-debuginfo-4.9.220-1.ph2.x86_64.rpm | size : 206M , sha256 : 
6f9a07392eab9b979c84e51e71868a34d19741e24297125c0e9590ad1225eb6f , build time : Fri, 01 May 2020 03:27:53 UTC
  
linux-aws-oprofile-4.9.220-1.ph2.x86_64.rpm | size : 40K , sha256 : 
5ee1d98cb422149953e58689dd10ac299b5d04318e808ac21166ddf51f7e251c , build time : Fri, 01 May 2020 03:39:22 UTC
  
linux-sound-4.9.220-1.ph2.x86_64.rpm | size : 272K , sha256 : 
52e38e82a5f6efebdf550688d5e5781597fa0321fb95392094e68039cf085e7a , build time : Fri, 01 May 2020 03:39:20 UTC
  
linux-aws-drivers-gpu-4.9.220-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
5cc66fb30641f7747e68be447f2ccb8f230d03c0012b67a639b761dbc7f6e7ab , build time : Fri, 01 May 2020 03:39:22 UTC
  
linux-oprofile-4.9.220-1.ph2.x86_64.rpm | size : 52K , sha256 : 
8a83af9ac611956d9710e6262042898fbdbdb7b316998a8327e2063a653771d3 , build time : Fri, 01 May 2020 03:39:20 UTC
  
linux-esx-4.9.220-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
ca1a83c865126a23731729300ab718d2f8ff7060e43e92d5be1a92c464008a6c , build time : Fri, 01 May 2020 04:35:34 UTC
  
linux-docs-4.9.220-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
eedb320b06681f55cdbc1a9ec37bb19abeb730d027207e5da703d0747645a369 , build time : Fri, 01 May 2020 03:39:20 UTC
  
linux-aws-sound-4.9.220-1.ph2.x86_64.rpm | size : 268K , sha256 : 
5036f49c29262d21c17a3f75080a481c9313c2ac8ac53d5eaa4a6008b2ccb623 , build time : Fri, 01 May 2020 03:39:22 UTC
  
linux-api-headers-4.9.220-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
607e4e933eac0e3b6f89da7c52f42a0fbc79594a6ab57c5de86397346108be58 , build time : Fri, 01 May 2020 02:47:51 UTC
  
linux-secure-lkcm-4.9.220-1.ph2.x86_64.rpm | size : 28K , sha256 : 
5eedd4f1bee7c58dc490e51d126202b305d4e4983bea9af3d926dc6e79a83ab3 , build time : Fri, 01 May 2020 03:31:44 UTC
  
linux-secure-4.9.220-1.ph2.x86_64.rpm | size : 22M , sha256 : 
01ea99688157172227b5e9a0ce65123403eacb71fc4d262ec5e80af8ec2981cc , build time : Fri, 01 May 2020 04:34:50 UTC
  
linux-esx-docs-4.9.220-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
b3fb9d23b84b037339ba3508a5844f35306563bd26f1bf4ae8963efe5b46dbe9 , build time : Fri, 01 May 2020 03:27:53 UTC
  
linux-4.9.220-1.ph2.x86_64.rpm | size : 20M , sha256 : 9bcada1b7d16896c892c72e5ad8c3b374e9db813d93bdc07643658147b64ec7a 
, build time : Fri, 01 May 2020 04:35:18 UTC
  
linux-aws-4.9.220-1.ph2.x86_64.rpm | size : 17M , sha256 : 
d06d5454a5f2a8be88d7e4aa37aa084e402cf018cf5c195ec804a780c9afba31 , build time : Fri, 01 May 2020 03:39:22 UTC
  
linux-esx-devel-4.9.220-1.ph2.x86_64.rpm | size : 11M , sha256 : 
168cd9c65772c0b97c44e90fe3f1c2fc8fbadf26e2d8dfc992c620d3aabe61b3 , build time : Fri, 01 May 2020 03:27:53 UTC
  
linux-secure-devel-4.9.220-1.ph2.x86_64.rpm | size : 11M , sha256 : 
7862ccbecdda663d72c193e01410da476e720ba179d0f2b2794dbfdd094ecad2 , build time : Fri, 01 May 2020 03:31:44 UTC
  
linux-aws-debuginfo-4.9.220-1.ph2.x86_64.rpm | size : 461M , sha256 : 
495a42ba773f3e8c133b8f4e02fbab576be1b0afd6cdc445471145c7c475e319 , build time : Fri, 01 May 2020 03:39:22 UTC
  
linux-debuginfo-4.9.220-1.ph2.x86_64.rpm | size : 476M , sha256 : 
f82032b18842f7e15662ab62303b31998143fa2b19f1eb28c3cd16b4d505b2d1 , build time : Fri, 01 May 2020 03:39:20 UTC
  
linux-tools-4.9.220-1.ph2.x86_64.rpm | size : 8.3M , sha256 : 
b6afb2f272d0b245bb98c05af2f7c0a23396c8dd97594f5f49c5e34debc49c22 , build time : Fri, 01 May 2020 03:39:20 UTC
  
linux-aws-docs-4.9.220-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
613e1d76287db83bb386328ded6f3bb19d6ce0195928ef285f69d123e76b3826 , build time : Fri, 01 May 2020 03:39:22 UTC
  
linux-secure-debuginfo-4.9.220-1.ph2.x86_64.rpm | size : 180M , sha256 : 
a69122cd508f22274f09a8077e59dce5d578b269b3c9544a9e5637cb97d3ce6b , build time : Fri, 01 May 2020 03:31:44 UTC
  
linux-drivers-gpu-4.9.220-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
d752bfedac92dbca319fd7bb860b28251990c39314ba61f5c2469042631f11c0 , build time : Fri, 01 May 2020 03:39:20 UTC
  
linux-aws-devel-4.9.220-1.ph2.x86_64.rpm | size : 11M , sha256 : 
e3deadc35ded26e529e3c6445409775426e58f2cd97c7ae9fc3473e5b9babd76 , build time : Fri, 01 May 2020 03:39:22 UTC
  
linux-devel-4.9.220-1.ph2.x86_64.rpm | size : 11M , sha256 : 
99e9469e7dbb829b9b64fef7596c2475d43df466afe8d65c9e18870f87654662 , build time : Fri, 01 May 2020 03:39:20 UTC
  
linux-secure-docs-4.9.220-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
0ce32dee20ab8c2f821a4b22fb7c8b59d9721c3dadb5179509e37a5fd82b0f61 , build time : Fri, 01 May 2020 03:31:44 UTC
  
ceph-base-12.2.13-1.ph2.x86_64.rpm | size : 3.7M , sha256 : 
3745928b17348e674fcc97ad99b1a2a56e27b03e8a53cf471952a2e52760a70c , build time : Fri, 01 May 2020 03:42:32 UTC
  
ceph-mds-12.2.13-1.ph2.x86_64.rpm | size : 5.4M , sha256 : 
ff041aaff726d1406447d2d2445fe3146f7ea10ec11d16e866a336c1f4909e32 , build time : Fri, 01 May 2020 03:42:32 UTC
  
ceph-mgr-12.2.13-1.ph2.x86_64.rpm | size : 5.0M , sha256 : 
33972a55c8801f826b1b10556dd7e174a60c2ad0169b47e49034e884f5ec8899 , build time : Fri, 01 May 2020 03:42:32 UTC
  
ceph-fuse-12.2.13-1.ph2.x86_64.rpm | size : 3.7M , sha256 : 
41f628392f0d0da621c1effbd2faeda0dc66e0f062f71c17aada212d1a92e477 , build time : Fri, 01 May 2020 03:42:32 UTC
  
ceph-mon-12.2.13-1.ph2.x86_64.rpm | size : 5.9M , sha256 : 
87f4c8fc7330fc43ca9f73bc582e3e1be52de902b336c91556c6860c4815e45a , build time : Fri, 01 May 2020 03:42:32 UTC
  
ceph-osd-12.2.13-1.ph2.x86_64.rpm | size : 14M , sha256 : 
c31c1fee0c17ac05df34bcce634eb792562a833f997f3c6efe4a7734c84c79ee , build time : Fri, 01 May 2020 03:42:32 UTC
  
ceph-radosgw-12.2.13-1.ph2.x86_64.rpm | size : 9.0M , sha256 : 
a239852beb027c42e61f1297f5a70860ee5afc6d2306500b4a7a9fa69eb72aab , build time : Fri, 01 May 2020 03:42:32 UTC
  
ceph-12.2.13-1.ph2.x86_64.rpm | size : 8.0K , sha256 : e5bbd14fed9639e3f896cdabbf498ef0cb0f6e5a4e0bb1abb6b31a5024e60827 
, build time : Fri, 01 May 2020 03:42:32 UTC
  
ceph-common-12.2.13-1.ph2.x86_64.rpm | size : 23M , sha256 : 
dcd333268189bab8780ef65ca330d3c59ac1046fa7b2be7d2114399b0b405257 , build time : Fri, 01 May 2020 03:42:32 UTC
