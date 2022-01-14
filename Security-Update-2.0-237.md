



# Moderate Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2020-0237
  
Type            : Security
  
Severity        : ['Moderate']
  
Issue date      : 2020-04-30
  
Affected Release: 2.0

## Details
  
Updates of ['linux', 'linux-secure', 'linux-esx', 'ceph', 'linux-aws'] packages of Photon OS have been released.
## Affected Packages

### Moderate
  
linux - ['[CVE-2020-12826](https://nvd.nist.gov/vuln/detail/CVE-2020-12826)']
  
linux-secure - ['[CVE-2020-12826](https://nvd.nist.gov/vuln/detail/CVE-2020-12826)']
  
linux-esx - ['[CVE-2020-12826](https://nvd.nist.gov/vuln/detail/CVE-2020-12826)']
  
ceph - ['[CVE-2018-16846](https://nvd.nist.gov/vuln/detail/CVE-2018-16846)', 
'[CVE-2018-14662](https://nvd.nist.gov/vuln/detail/CVE-2018-14662)']
  
linux-aws - ['[CVE-2020-12826](https://nvd.nist.gov/vuln/detail/CVE-2020-12826)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-secure', 'linux-esx', 'linux-aws'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
linux-4.9.220-1.ph2.x86_64.rpm | size : 20M , sha256 : 9bcada1b7d16896c892c72e5ad8c3b374e9db813d93bdc07643658147b64ec7a 
, build time : Fri, 01 May 2020 04:35:18 UTC
  
linux-docs-4.9.220-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
eedb320b06681f55cdbc1a9ec37bb19abeb730d027207e5da703d0747645a369 , build time : Fri, 01 May 2020 03:39:20 UTC
  
linux-devel-4.9.220-1.ph2.x86_64.rpm | size : 11M , sha256 : 
99e9469e7dbb829b9b64fef7596c2475d43df466afe8d65c9e18870f87654662 , build time : Fri, 01 May 2020 03:39:20 UTC
  
linux-drivers-gpu-4.9.220-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
d752bfedac92dbca319fd7bb860b28251990c39314ba61f5c2469042631f11c0 , build time : Fri, 01 May 2020 03:39:20 UTC
  
linux-sound-4.9.220-1.ph2.x86_64.rpm | size : 272K , sha256 : 
52e38e82a5f6efebdf550688d5e5781597fa0321fb95392094e68039cf085e7a , build time : Fri, 01 May 2020 03:39:20 UTC
  
linux-oprofile-4.9.220-1.ph2.x86_64.rpm | size : 52K , sha256 : 
8a83af9ac611956d9710e6262042898fbdbdb7b316998a8327e2063a653771d3 , build time : Fri, 01 May 2020 03:39:20 UTC
  
linux-tools-4.9.220-1.ph2.x86_64.rpm | size : 8.3M , sha256 : 
b6afb2f272d0b245bb98c05af2f7c0a23396c8dd97594f5f49c5e34debc49c22 , build time : Fri, 01 May 2020 03:39:20 UTC
  
linux-secure-4.9.220-1.ph2.x86_64.rpm | size : 22M , sha256 : 
01ea99688157172227b5e9a0ce65123403eacb71fc4d262ec5e80af8ec2981cc , build time : Fri, 01 May 2020 04:34:50 UTC
  
linux-secure-lkcm-4.9.220-1.ph2.x86_64.rpm | size : 28K , sha256 : 
5eedd4f1bee7c58dc490e51d126202b305d4e4983bea9af3d926dc6e79a83ab3 , build time : Fri, 01 May 2020 03:31:44 UTC
  
linux-secure-docs-4.9.220-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
0ce32dee20ab8c2f821a4b22fb7c8b59d9721c3dadb5179509e37a5fd82b0f61 , build time : Fri, 01 May 2020 03:31:44 UTC
  
linux-secure-devel-4.9.220-1.ph2.x86_64.rpm | size : 11M , sha256 : 
7862ccbecdda663d72c193e01410da476e720ba179d0f2b2794dbfdd094ecad2 , build time : Fri, 01 May 2020 03:31:44 UTC
  
linux-esx-4.9.220-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
ca1a83c865126a23731729300ab718d2f8ff7060e43e92d5be1a92c464008a6c , build time : Fri, 01 May 2020 04:35:34 UTC
  
linux-esx-docs-4.9.220-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
b3fb9d23b84b037339ba3508a5844f35306563bd26f1bf4ae8963efe5b46dbe9 , build time : Fri, 01 May 2020 03:27:53 UTC
  
linux-esx-devel-4.9.220-1.ph2.x86_64.rpm | size : 11M , sha256 : 
168cd9c65772c0b97c44e90fe3f1c2fc8fbadf26e2d8dfc992c620d3aabe61b3 , build time : Fri, 01 May 2020 03:27:53 UTC
  
ceph-12.2.13-1.ph2.x86_64.rpm | size : 8.0K , sha256 : e5bbd14fed9639e3f896cdabbf498ef0cb0f6e5a4e0bb1abb6b31a5024e60827 
, build time : Fri, 01 May 2020 03:42:32 UTC
  
ceph-base-12.2.13-1.ph2.x86_64.rpm | size : 3.7M , sha256 : 
3745928b17348e674fcc97ad99b1a2a56e27b03e8a53cf471952a2e52760a70c , build time : Fri, 01 May 2020 03:42:32 UTC
  
ceph-common-12.2.13-1.ph2.x86_64.rpm | size : 23M , sha256 : 
dcd333268189bab8780ef65ca330d3c59ac1046fa7b2be7d2114399b0b405257 , build time : Fri, 01 May 2020 03:42:32 UTC
  
ceph-mds-12.2.13-1.ph2.x86_64.rpm | size : 5.4M , sha256 : 
ff041aaff726d1406447d2d2445fe3146f7ea10ec11d16e866a336c1f4909e32 , build time : Fri, 01 May 2020 03:42:32 UTC
  
ceph-mon-12.2.13-1.ph2.x86_64.rpm | size : 5.9M , sha256 : 
87f4c8fc7330fc43ca9f73bc582e3e1be52de902b336c91556c6860c4815e45a , build time : Fri, 01 May 2020 03:42:32 UTC
  
ceph-mgr-12.2.13-1.ph2.x86_64.rpm | size : 5.0M , sha256 : 
33972a55c8801f826b1b10556dd7e174a60c2ad0169b47e49034e884f5ec8899 , build time : Fri, 01 May 2020 03:42:32 UTC
  
ceph-fuse-12.2.13-1.ph2.x86_64.rpm | size : 3.7M , sha256 : 
41f628392f0d0da621c1effbd2faeda0dc66e0f062f71c17aada212d1a92e477 , build time : Fri, 01 May 2020 03:42:32 UTC
  
rbd-fuse-12.2.13-1.ph2.x86_64.rpm | size : 24K , sha256 : 
74c0c8a93ea5e398d6ebba42a4589677a93627d7fe34d350f355eec0a12ddfe7 , build time : Fri, 01 May 2020 03:42:32 UTC
  
rbd-mirror-12.2.13-1.ph2.x86_64.rpm | size : 2.3M , sha256 : 
60703f6e72d2f0383d98e8ab050d041d1adc393701ccfaead3cea5465afd89a1 , build time : Fri, 01 May 2020 03:42:32 UTC
  
rbd-nbd-12.2.13-1.ph2.x86_64.rpm | size : 112K , sha256 : 
1aa48a16b6523328682635b4c4b32af7aa18db04976d4c79472ce982e9c9c70f , build time : Fri, 01 May 2020 03:42:32 UTC
  
ceph-radosgw-12.2.13-1.ph2.x86_64.rpm | size : 9.0M , sha256 : 
a239852beb027c42e61f1297f5a70860ee5afc6d2306500b4a7a9fa69eb72aab , build time : Fri, 01 May 2020 03:42:32 UTC
  
ceph-osd-12.2.13-1.ph2.x86_64.rpm | size : 14M , sha256 : 
c31c1fee0c17ac05df34bcce634eb792562a833f997f3c6efe4a7734c84c79ee , build time : Fri, 01 May 2020 03:42:32 UTC
  
librados2-12.2.13-1.ph2.x86_64.rpm | size : 548K , sha256 : 
413284b0a2675b9e5506747483df6afbd684649b6ed54343384a098ee8d6a7e4 , build time : Fri, 01 May 2020 03:42:32 UTC
  
librados-devel-12.2.13-1.ph2.x86_64.rpm | size : 100K , sha256 : 
ad6769aeeeb7eaa89164ce4771992da796fef9bb893d1abe04e859e5fd658be6 , build time : Fri, 01 May 2020 03:42:32 UTC
  
librgw2-12.2.13-1.ph2.x86_64.rpm | size : 2.7M , sha256 : 
4194f10ff6acc8f2ab153a066dc37fd2cbe88d3ad96356e43f365f4730aedfee , build time : Fri, 01 May 2020 03:42:32 UTC
  
librgw-devel-12.2.13-1.ph2.x86_64.rpm | size : 12K , sha256 : 
627c0f513be1035f2a559b954d227ebdf1c594b8b938823bc0c6634a39a1a368 , build time : Fri, 01 May 2020 03:42:32 UTC
  
python-rgw-12.2.13-1.ph2.x86_64.rpm | size : 132K , sha256 : 
bb99621eae061f6c34e4c8a1542b72b69ec9a6a233ad12429e7165ec38dd89f5 , build time : Fri, 01 May 2020 03:42:32 UTC
  
python3-rgw-12.2.13-1.ph2.x86_64.rpm | size : 132K , sha256 : 
69be125e7c1aa89f16d624669d3cd67bfe1f9176be802efd34c5b5ef1ddc5302 , build time : Fri, 01 May 2020 03:42:32 UTC
  
python-rados-12.2.13-1.ph2.x86_64.rpm | size : 396K , sha256 : 
c3d5a2adca62413bb27ff6d7b58af4c33b3134bb821568aee5d07a43637018db , build time : Fri, 01 May 2020 03:42:32 UTC
  
python3-rados-12.2.13-1.ph2.x86_64.rpm | size : 420K , sha256 : 
5d8d41c8e006a965451505af3678b52b2947d44d9288f4fe92a708863ee38577 , build time : Fri, 01 May 2020 03:42:32 UTC
  
libceph-common-12.2.13-1.ph2.x86_64.rpm | size : 3.6M , sha256 : 
1be0b4e1834a8cd2b7da8b3211b94e51d5500e5e5ad001041784475308159d88 , build time : Fri, 01 May 2020 03:42:32 UTC
  
libradosstriper1-12.2.13-1.ph2.x86_64.rpm | size : 460K , sha256 : 
32fb9fcaf55c15c5f1fb8d3e610b6f7013890d44c4e4f5255aaa9ed11ae50d5a , build time : Fri, 01 May 2020 03:42:32 UTC
  
libradosstriper-devel-12.2.13-1.ph2.x86_64.rpm | size : 16K , sha256 : 
ad4dd3cedb3f509fcde9e45fbfec2f0a2ec3951400cd0a113914d481660467e6 , build time : Fri, 01 May 2020 03:42:32 UTC
  
librbd1-12.2.13-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
c43537f1b2d02c4123db50243b792cd7c88f175c8717f891ffc3e7de7074f22c , build time : Fri, 01 May 2020 03:42:32 UTC
  
librbd-devel-12.2.13-1.ph2.x86_64.rpm | size : 20K , sha256 : 
1599dec701c9715515f291c7bff9ab928c33f40bfafdfb463cc8f96731363eae , build time : Fri, 01 May 2020 03:42:32 UTC
  
python-rbd-12.2.13-1.ph2.x86_64.rpm | size : 216K , sha256 : 
9dcc1b61e140a837a1131230828cc160ddf7987648618e1bc69515174fbc5599 , build time : Fri, 01 May 2020 03:42:32 UTC
  
python3-rbd-12.2.13-1.ph2.x86_64.rpm | size : 220K , sha256 : 
59cb4076a07bba63c4010a3ef5e4c131e54011131d6c8087cb52babc06162f9c , build time : Fri, 01 May 2020 03:42:32 UTC
  
libcephfs2-12.2.13-1.ph2.x86_64.rpm | size : 568K , sha256 : 
05244aba9242ef4607fedfc57d157641ad145b328978007b200f39c62b7e5a2f , build time : Fri, 01 May 2020 03:42:32 UTC
  
libcephfs-devel-12.2.13-1.ph2.x86_64.rpm | size : 24K , sha256 : 
5368053004643debf4aa13c930763a8d4b0ae5d3f5599134049d663455635d4f , build time : Fri, 01 May 2020 03:42:32 UTC
  
python-cephfs-12.2.13-1.ph2.x86_64.rpm | size : 340K , sha256 : 
8fbb845dff5bf6ef7a6394ce3a3020b854b53b40d2956fb7b86ad963bb81f6d7 , build time : Fri, 01 May 2020 03:42:32 UTC
  
python3-cephfs-12.2.13-1.ph2.x86_64.rpm | size : 132K , sha256 : 
1fdf9e813e819eb4b08a5375ee958628a71002ecfb9a102f56a243b0505a2622 , build time : Fri, 01 May 2020 03:42:32 UTC
  
python3-ceph-argparse-12.2.13-1.ph2.x86_64.rpm | size : 24K , sha256 : 
76323a4cfbd03535dd2517dd164a3ef8ad1b9e292dae1d27a291134734bb0484 , build time : Fri, 01 May 2020 03:42:32 UTC
  
python-ceph-compat-12.2.13-1.ph2.x86_64.rpm | size : 8.0K , sha256 : 
d6b9c779baad81e4140d4a26ac126b49e98ab90c1725df4af08e5d645af44d19 , build time : Fri, 01 May 2020 03:42:32 UTC
  
linux-aws-4.9.220-1.ph2.x86_64.rpm | size : 17M , sha256 : 
d06d5454a5f2a8be88d7e4aa37aa084e402cf018cf5c195ec804a780c9afba31 , build time : Fri, 01 May 2020 03:39:22 UTC
  
linux-aws-docs-4.9.220-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
613e1d76287db83bb386328ded6f3bb19d6ce0195928ef285f69d123e76b3826 , build time : Fri, 01 May 2020 03:39:22 UTC
  
linux-aws-devel-4.9.220-1.ph2.x86_64.rpm | size : 11M , sha256 : 
e3deadc35ded26e529e3c6445409775426e58f2cd97c7ae9fc3473e5b9babd76 , build time : Fri, 01 May 2020 03:39:22 UTC
  
linux-aws-drivers-gpu-4.9.220-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
5cc66fb30641f7747e68be447f2ccb8f230d03c0012b67a639b761dbc7f6e7ab , build time : Fri, 01 May 2020 03:39:22 UTC
  
linux-aws-sound-4.9.220-1.ph2.x86_64.rpm | size : 268K , sha256 : 
5036f49c29262d21c17a3f75080a481c9313c2ac8ac53d5eaa4a6008b2ccb623 , build time : Fri, 01 May 2020 03:39:22 UTC
  
linux-aws-oprofile-4.9.220-1.ph2.x86_64.rpm | size : 40K , sha256 : 
5ee1d98cb422149953e58689dd10ac299b5d04318e808ac21166ddf51f7e251c , build time : Fri, 01 May 2020 03:39:22 UTC
