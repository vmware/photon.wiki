



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2019-0177
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate', 'Low']
  
Issue date      : 2019-09-30
  
Affected Release: 2.0

## Details
  
Updates of ['fuse3', 'fuse', 'openssl', 'python2', 'kubernetes', 'curl'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
curl - ['[CVE-2019-5482](https://nvd.nist.gov/vuln/detail/CVE-2019-5482)', 
'[CVE-2019-5481](https://nvd.nist.gov/vuln/detail/CVE-2019-5481)']

### Important
  
fuse3 - ['[CVE-2018-10906](https://nvd.nist.gov/vuln/detail/CVE-2018-10906)']
  
fuse - ['[CVE-2018-10906](https://nvd.nist.gov/vuln/detail/CVE-2018-10906)']
  
python2 - ['[CVE-2019-16056](https://nvd.nist.gov/vuln/detail/CVE-2019-16056)']
  
kubernetes - ['[CVE-2019-11245](https://nvd.nist.gov/vuln/detail/CVE-2019-11245)', 
'[CVE-2019-11247](https://nvd.nist.gov/vuln/detail/CVE-2019-11247)', 
'[CVE-2019-11248](https://nvd.nist.gov/vuln/detail/CVE-2019-11248)']

### Moderate
  
openssl - ['[CVE-2019-1547](https://nvd.nist.gov/vuln/detail/CVE-2019-1547)']
  
kubernetes - ['[CVE-2019-11249](https://nvd.nist.gov/vuln/detail/CVE-2019-11249)', 
'[CVE-2019-11246](https://nvd.nist.gov/vuln/detail/CVE-2019-11246)']

### Low
  
openssl - ['[CVE-2019-1563](https://nvd.nist.gov/vuln/detail/CVE-2019-1563)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
fuse3-3.0.1-3.ph2.x86_64.rpm | size : 112K , sha256 : aa96e355a9d5e85e966c6604044a61c3ec93e65764a8b22b6e1a0ddf5e911fc7 ,
 build time : Sat, 28 Sep 2019 05:41:18 UTC
  
fuse3-devel-3.0.1-3.ph2.x86_64.rpm | size : 40K , sha256 : 
1e71a26ded31d1e59b73e0953d12b4d04949a3bfd2902e8374d8a0415f550112 , build time : Sat, 28 Sep 2019 05:41:18 UTC
  
fuse3-debuginfo-3.0.1-3.ph2.x86_64.rpm | size : 364K , sha256 : 
813ae4908da58c27f33aea070611e4b1147fd8c716846448faddc1b3d6a9433e , build time : Sat, 28 Sep 2019 05:41:18 UTC
  
fuse-2.9.7-3.ph2.x86_64.rpm | size : 120K , sha256 : 303b9a5562fc0b55313da73e28f9142320ac13f49efdd20bf75afce88d324278 , 
build time : Sat, 28 Sep 2019 05:41:17 UTC
  
fuse-devel-2.9.7-3.ph2.x86_64.rpm | size : 72K , sha256 : 
50baa953959b3c3fe33706c345cdc7499c6c99a8eb13da8d792206e4c14a5d61 , build time : Sat, 28 Sep 2019 05:41:17 UTC
  
fuse-debuginfo-2.9.7-3.ph2.x86_64.rpm | size : 388K , sha256 : 
cfd2284d65450d86ef9c0b6925e4fb4d28a148e551d43b03f1a9562d4011307b , build time : Sat, 28 Sep 2019 05:41:17 UTC
  
openssl-perl-1.0.2t-1.ph2.x86_64.rpm | size : 16K , sha256 : 
72c62e65b64e6ef1f8b83f2633422e805233aced7a5a9cb02d4daaeeac91aaf2 , build time : Sat, 28 Sep 2019 05:21:03 UTC
  
openssl-1.0.2t-1.ph2.x86_64.rpm | size : 2.1M , sha256 : 
09b903eb16f58f5a01cb22353b94b5a5809b37352cfdb0341e4280857b4266ec , build time : Sat, 28 Sep 2019 05:21:03 UTC
  
openssl-devel-1.0.2t-1.ph2.x86_64.rpm | size : 3.2M , sha256 : 
0cf3b0920079076863021b6a15b424081e79786174c9f427bb1673c267ae7f17 , build time : Sat, 28 Sep 2019 05:21:03 UTC
  
openssl-debuginfo-1.0.2t-1.ph2.x86_64.rpm | size : 6.5M , sha256 : 
875eb77285cd24f3d0229a51f0009179488a22e4daf5766741574352b55d018e , build time : Sat, 28 Sep 2019 05:21:03 UTC
  
openssl-c_rehash-1.0.2t-1.ph2.x86_64.rpm | size : 12K , sha256 : 
607eea3fdd04fc18c2855b2348d7ab4c051297ec046187b08286dedd092db6ad , build time : Sat, 28 Sep 2019 05:21:03 UTC
  
openssl-perl-1.0.2t-1.ph2.x86_64.rpm | size : 16K , sha256 : 
72c62e65b64e6ef1f8b83f2633422e805233aced7a5a9cb02d4daaeeac91aaf2 , build time : Sat, 28 Sep 2019 05:21:03 UTC
  
openssl-1.0.2t-1.ph2.x86_64.rpm | size : 2.1M , sha256 : 
09b903eb16f58f5a01cb22353b94b5a5809b37352cfdb0341e4280857b4266ec , build time : Sat, 28 Sep 2019 05:21:03 UTC
  
openssl-devel-1.0.2t-1.ph2.x86_64.rpm | size : 3.2M , sha256 : 
0cf3b0920079076863021b6a15b424081e79786174c9f427bb1673c267ae7f17 , build time : Sat, 28 Sep 2019 05:21:03 UTC
  
openssl-debuginfo-1.0.2t-1.ph2.x86_64.rpm | size : 6.5M , sha256 : 
875eb77285cd24f3d0229a51f0009179488a22e4daf5766741574352b55d018e , build time : Sat, 28 Sep 2019 05:21:03 UTC
  
openssl-c_rehash-1.0.2t-1.ph2.x86_64.rpm | size : 12K , sha256 : 
607eea3fdd04fc18c2855b2348d7ab4c051297ec046187b08286dedd092db6ad , build time : Sat, 28 Sep 2019 05:21:03 UTC
  
python2-debuginfo-2.7.15-10.ph2.x86_64.rpm | size : 6.1M , sha256 : 
245d31ee4a5940ff74da031d725e197f8fb553014d392981849008e572921753 , build time : Sat, 28 Sep 2019 05:26:43 UTC
  
python2-2.7.15-10.ph2.x86_64.rpm | size : 776K , sha256 : 
435af16cbe14be2080636e0e829c4bbd4e973fb3003c26a0cc64941bddef69e4 , build time : Sat, 28 Sep 2019 05:26:43 UTC
  
python2-devel-2.7.15-10.ph2.x86_64.rpm | size : 1.1M , sha256 : 
baf79baa5c58f7644d597a862ab83f2d1330a7d3dcc02d385650fc5cd1fe3a94 , build time : Sat, 28 Sep 2019 05:26:43 UTC
  
python2-test-2.7.15-10.ph2.x86_64.rpm | size : 2.6M , sha256 : 
6973ae529ccc53b44a90028fe570bf72d7ff82a6d8760c1b07ddaa8d3ae355c2 , build time : Sat, 28 Sep 2019 05:26:43 UTC
  
python2-libs-2.7.15-10.ph2.x86_64.rpm | size : 5.7M , sha256 : 
d07eaa12864c61da09baab93361e6d7e8ab594dfe87d558b54931af4001f8384 , build time : Sat, 28 Sep 2019 05:26:43 UTC
  
python2-tools-2.7.15-10.ph2.x86_64.rpm | size : 12K , sha256 : 
a3f80f249b021cdba3facbb415b7a0e9734e81a226de456a1cbd42e2508d9139 , build time : Sat, 28 Sep 2019 05:26:43 UTC
  
kubernetes-kubeadm-1.13.10-1.ph2.x86_64.rpm | size : 11M , sha256 : 
9485707e6d3cad8eec6a2710586630f06e1077adc3e14d84c66be7c8bc85ec8e , build time : Sat, 28 Sep 2019 05:58:24 UTC
  
kubernetes-1.13.10-1.ph2.x86_64.rpm | size : 181M , sha256 : 
6c50ba8fe0350d9c134179fbca1d4a6bd047a9953b856fb22cd661c2ff4848f1 , build time : Sat, 28 Sep 2019 05:58:24 UTC
  
kubernetes-kubectl-extras-1.13.10-1.ph2.x86_64.rpm | size : 35M , sha256 : 
f349c54b3d672a532a3df50f391a599dac10fb4832ad55c3c5d4888415ee0813 , build time : Sat, 28 Sep 2019 05:58:24 UTC
  
kubernetes-pause-1.13.10-1.ph2.x86_64.rpm | size : 284K , sha256 : 
0851e40fb897ac0ec66dcdf40f40634772bd7f8c0b61656ca042cf6c46b276f4 , build time : Sat, 28 Sep 2019 05:58:24 UTC
  
kubernetes-kubeadm-1.13.10-1.ph2.x86_64.rpm | size : 11M , sha256 : 
9485707e6d3cad8eec6a2710586630f06e1077adc3e14d84c66be7c8bc85ec8e , build time : Sat, 28 Sep 2019 05:58:24 UTC
  
kubernetes-1.13.10-1.ph2.x86_64.rpm | size : 181M , sha256 : 
6c50ba8fe0350d9c134179fbca1d4a6bd047a9953b856fb22cd661c2ff4848f1 , build time : Sat, 28 Sep 2019 05:58:24 UTC
  
kubernetes-kubectl-extras-1.13.10-1.ph2.x86_64.rpm | size : 35M , sha256 : 
f349c54b3d672a532a3df50f391a599dac10fb4832ad55c3c5d4888415ee0813 , build time : Sat, 28 Sep 2019 05:58:24 UTC
  
kubernetes-pause-1.13.10-1.ph2.x86_64.rpm | size : 284K , sha256 : 
0851e40fb897ac0ec66dcdf40f40634772bd7f8c0b61656ca042cf6c46b276f4 , build time : Sat, 28 Sep 2019 05:58:24 UTC
  
curl-debuginfo-7.59.0-9.ph2.x86_64.rpm | size : 36K , sha256 : 
9e719eb60e44493dcf3240558a833c469d8f59f27b210447e827c1478a1088aa , build time : Sat, 28 Sep 2019 05:42:29 UTC
  
curl-7.59.0-9.ph2.x86_64.rpm | size : 180K , sha256 : 244b89c0df0cca77d64b52b2e65114f7413a8efca17af983179ed99a0e50d9c1 ,
 build time : Sat, 28 Sep 2019 05:42:29 UTC
  
curl-devel-7.59.0-9.ph2.x86_64.rpm | size : 660K , sha256 : 
b43318be950ee2526fde52595a6cea2390bda464faf582794c0c5d59c1162e4a , build time : Sat, 28 Sep 2019 05:42:29 UTC
  
curl-libs-7.59.0-9.ph2.x86_64.rpm | size : 260K , sha256 : 
1e82ac91b217da2bbed1a391c120c332608757441d3b6d022de39db6dc04389b , build time : Sat, 28 Sep 2019 05:42:29 UTC
