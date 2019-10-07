# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-2.0-0177    
Type : Security   
Severity : {'Moderate', 'Low', 'Important', 'Critical'}    
Issued on : 2019-09-30   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'fuse', 'kubernetes', 'curl', 'openssl', 'python2'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
curl - ['[CVE-2019-5481](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-5481)', '[CVE-2019-5482](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-5482)']    
### Important    
python2 - ['[CVE-2019-16056](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-16056)']    
fuse - ['[CVE-2018-10906](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-10906)']    
kubernetes - ['[CVE-2019-11248](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-11248)', '[CVE-2019-11247](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-11247)', '[CVE-2019-11245](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-11245)']    
### Moderate    
kubernetes - ['[CVE-2019-11246](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-11246)', '[CVE-2019-11249](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-11249)']   
### Low   
openssl - ['[CVE-2019-1563](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-1563)', '[CVE-2019-1547](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-1547)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
fuse-debuginfo-2.9.7-3.ph2.x86_64.rpm , sha256 : cfd2284d65450d86ef9c0b6925e4fb4d28a148e551d43b03f1a9562d4011307b , size : 388K , build_date : Sat, 28 Sep 2019 05:41:17 UTC    
fuse-2.9.7-3.ph2.x86_64.rpm , sha256 : 303b9a5562fc0b55313da73e28f9142320ac13f49efdd20bf75afce88d324278 , size : 117K , build_date : Sat, 28 Sep 2019 05:41:17 UTC    
fuse-devel-2.9.7-3.ph2.x86_64.rpm , sha256 : 50baa953959b3c3fe33706c345cdc7499c6c99a8eb13da8d792206e4c14a5d61 , size : 70K , build_date : Sat, 28 Sep 2019 05:41:17 UTC    
kubernetes-kubectl-extras-1.14.6-1.ph2.x86_64.rpm , sha256 : 77902cf8a8c6b21d9a7490108021f5d4a31e57884274b324d90377b4f35c717a , size : 36M , build_date : Sat, 28 Sep 2019 05:57:44 UTC    
kubernetes-kubeadm-1.12.10-1.ph2.x86_64.rpm , sha256 : 0982cd69be38d64f8c6954790de525aa105a9e3613dff3b2dcd3fcc2fce20732 , size : 11M , build_date : Sat, 28 Sep 2019 05:59:34 UTC    
kubernetes-kubeadm-1.13.10-1.ph2.x86_64.rpm , sha256 : 9485707e6d3cad8eec6a2710586630f06e1077adc3e14d84c66be7c8bc85ec8e , size : 11M , build_date : Sat, 28 Sep 2019 05:58:24 UTC    
kubernetes-pause-1.14.6-1.ph2.x86_64.rpm , sha256 : 1f2e35c9be3e49337d3bb33937878e438db61d310955ed3058ffd2d5aed82ffa , size : 281K , build_date : Sat, 28 Sep 2019 05:57:44 UTC    
kubernetes-debuginfo-1.12.10-1.ph2.x86_64.rpm , sha256 : 575530c339ba7b47612876731904ce02c19d605da123e887414a58037b0d7f51 , size : 139M , build_date : Sat, 28 Sep 2019 05:59:34 UTC    
kubernetes-pause-1.12.10-1.ph2.x86_64.rpm , sha256 : 134ae57d6d5563dae6affc6cb6439e80538e7d02f680bd2c1554d18e2ae0668a , size : 281K , build_date : Sat, 28 Sep 2019 05:59:34 UTC    
kubernetes-1.13.10-1.ph2.x86_64.rpm , sha256 : 6c50ba8fe0350d9c134179fbca1d4a6bd047a9953b856fb22cd661c2ff4848f1 , size : 181M , build_date : Sat, 28 Sep 2019 05:58:24 UTC    
kubernetes-kubectl-extras-1.12.10-1.ph2.x86_64.rpm , sha256 : 9af3ac428773ed25efe849316dcd5e105f1345a7ddc7008d492add7aae346ac7 , size : 51M , build_date : Sat, 28 Sep 2019 05:59:34 UTC    
kubernetes-1.14.6-1.ph2.x86_64.rpm , sha256 : 39081f2b9554a9fc6b1353dd49a3e9581e785c6782b75016216aa073319cf97b , size : 184M , build_date : Sat, 28 Sep 2019 05:57:44 UTC    
kubernetes-pause-1.13.10-1.ph2.x86_64.rpm , sha256 : 0851e40fb897ac0ec66dcdf40f40634772bd7f8c0b61656ca042cf6c46b276f4 , size : 281K , build_date : Sat, 28 Sep 2019 05:58:24 UTC    
kubernetes-kubeadm-1.14.6-1.ph2.x86_64.rpm , sha256 : 117fcaa73bf09bc31653855c7a6f7a660a5fefe0cad1f814c3be0ba976872b6a , size : 11M , build_date : Sat, 28 Sep 2019 05:57:44 UTC    
kubernetes-1.12.10-1.ph2.x86_64.rpm , sha256 : 1486d58221e970363a46376f4b15374e586f3a0ade4b73c25c2cdc40cc4ff2ef , size : 186M , build_date : Sat, 28 Sep 2019 05:59:34 UTC    
kubernetes-kubectl-extras-1.13.10-1.ph2.x86_64.rpm , sha256 : f349c54b3d672a532a3df50f391a599dac10fb4832ad55c3c5d4888415ee0813 , size : 35M , build_date : Sat, 28 Sep 2019 05:58:24 UTC    
curl-debuginfo-7.59.0-9.ph2.x86_64.rpm , sha256 : 9e719eb60e44493dcf3240558a833c469d8f59f27b210447e827c1478a1088aa , size : 36K , build_date : Sat, 28 Sep 2019 05:42:29 UTC    
curl-devel-7.59.0-9.ph2.x86_64.rpm , sha256 : b43318be950ee2526fde52595a6cea2390bda464faf582794c0c5d59c1162e4a , size : 657K , build_date : Sat, 28 Sep 2019 05:42:29 UTC    
curl-libs-7.59.0-9.ph2.x86_64.rpm , sha256 : 1e82ac91b217da2bbed1a391c120c332608757441d3b6d022de39db6dc04389b , size : 260K , build_date : Sat, 28 Sep 2019 05:42:29 UTC    
curl-7.59.0-9.ph2.x86_64.rpm , sha256 : 244b89c0df0cca77d64b52b2e65114f7413a8efca17af983179ed99a0e50d9c1 , size : 179K , build_date : Sat, 28 Sep 2019 05:42:29 UTC    
openssl-c_rehash-1.0.2t-1.ph2.x86_64.rpm , sha256 : 607eea3fdd04fc18c2855b2348d7ab4c051297ec046187b08286dedd092db6ad , size : 12K , build_date : Sat, 28 Sep 2019 05:21:03 UTC    
openssl-perl-1.0.2t-1.ph2.x86_64.rpm , sha256 : 72c62e65b64e6ef1f8b83f2633422e805233aced7a5a9cb02d4daaeeac91aaf2 , size : 14K , build_date : Sat, 28 Sep 2019 05:21:03 UTC    
openssl-debuginfo-1.0.2t-1.ph2.x86_64.rpm , sha256 : 875eb77285cd24f3d0229a51f0009179488a22e4daf5766741574352b55d018e , size : 6.5M , build_date : Sat, 28 Sep 2019 05:21:03 UTC    
openssl-1.0.2t-1.ph2.x86_64.rpm , sha256 : 09b903eb16f58f5a01cb22353b94b5a5809b37352cfdb0341e4280857b4266ec , size : 2.1M , build_date : Sat, 28 Sep 2019 05:21:03 UTC    
openssl-devel-1.0.2t-1.ph2.x86_64.rpm , sha256 : 0cf3b0920079076863021b6a15b424081e79786174c9f427bb1673c267ae7f17 , size : 3.2M , build_date : Sat, 28 Sep 2019 05:21:03 UTC    
python2-libs-2.7.15-10.ph2.x86_64.rpm , sha256 : d07eaa12864c61da09baab93361e6d7e8ab594dfe87d558b54931af4001f8384 , size : 5.7M , build_date : Sat, 28 Sep 2019 05:26:43 UTC    
python2-2.7.15-10.ph2.x86_64.rpm , sha256 : 435af16cbe14be2080636e0e829c4bbd4e973fb3003c26a0cc64941bddef69e4 , size : 773K , build_date : Sat, 28 Sep 2019 05:26:43 UTC    
python2-tools-2.7.15-10.ph2.x86_64.rpm , sha256 : a3f80f249b021cdba3facbb415b7a0e9734e81a226de456a1cbd42e2508d9139 , size : 9.8K , build_date : Sat, 28 Sep 2019 05:26:43 UTC    
python2-test-2.7.15-10.ph2.x86_64.rpm , sha256 : 6973ae529ccc53b44a90028fe570bf72d7ff82a6d8760c1b07ddaa8d3ae355c2 , size : 2.6M , build_date : Sat, 28 Sep 2019 05:26:43 UTC    
python2-devel-2.7.15-10.ph2.x86_64.rpm , sha256 : baf79baa5c58f7644d597a862ab83f2d1330a7d3dcc02d385650fc5cd1fe3a94 , size : 1.1M , build_date : Sat, 28 Sep 2019 05:26:43 UTC    
python2-debuginfo-2.7.15-10.ph2.x86_64.rpm , sha256 : 245d31ee4a5940ff74da031d725e197f8fb553014d392981849008e572921753 , size : 6.1M , build_date : Sat, 28 Sep 2019 05:26:43 UTC    
