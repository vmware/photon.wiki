



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2019-0252
  
Type            : Security
  
Severity        : ['Important', 'Moderate', 'Low']
  
Issue date      : 2019-10-01
  
Affected Release: 1.0

## Details
  
Updates of ['linux', 'tar', 'bash', 'yarn', 'linux-esx', 'python2', 'openssl', 'kubernetes'] packages of Photon OS have 
been released.
## Affected Packages

### Important
  
linux - ['[CVE-2019-14835](https://nvd.nist.gov/vuln/detail/CVE-2019-14835)']
  
tar - ['[CVE-2016-6321](https://nvd.nist.gov/vuln/detail/CVE-2016-6321)']
  
bash - ['[CVE-2012-6711](https://nvd.nist.gov/vuln/detail/CVE-2012-6711)']
  
yarn - ['[CVE-2019-5448](https://nvd.nist.gov/vuln/detail/CVE-2019-5448)']
  
linux-esx - ['[CVE-2019-14835](https://nvd.nist.gov/vuln/detail/CVE-2019-14835)']
  
python2 - ['[CVE-2019-16056](https://nvd.nist.gov/vuln/detail/CVE-2019-16056)']
  
kubernetes - ['[CVE-2019-11248](https://nvd.nist.gov/vuln/detail/CVE-2019-11248)', 
'[CVE-2019-11247](https://nvd.nist.gov/vuln/detail/CVE-2019-11247)']

### Moderate
  
openssl - ['[CVE-2019-1547](https://nvd.nist.gov/vuln/detail/CVE-2019-1547)']
  
kubernetes - ['[CVE-2019-11246](https://nvd.nist.gov/vuln/detail/CVE-2019-11246)', 
'[CVE-2019-11249](https://nvd.nist.gov/vuln/detail/CVE-2019-11249)']

### Low
  
openssl - ['[CVE-2019-1563](https://nvd.nist.gov/vuln/detail/CVE-2019-1563)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-esx-debuginfo-4.4.193-1.ph1.x86_64.rpm | size : 192M , sha256 : 
cc6649fca494625eecf4f3bb688cd34d41185016063e1a9861e0679a9ac11773 , build time : Sat, 28 Sep 2019 04:24:36 UTC
  
linux-debuginfo-4.4.193-1.ph1.x86_64.rpm | size : 427M , sha256 : 
9cef0620417552067b89070d2afce651e0d2a1efc5ffd798063e276afbc53545 , build time : Sat, 28 Sep 2019 04:28:20 UTC
  
linux-sound-4.4.193-1.ph1.x86_64.rpm | size : 264K , sha256 : 
82d29270a4ac44ce113a95fc023801ed2bddaa553b5a73ce7078b4a4e1f2176b , build time : Sat, 28 Sep 2019 04:28:20 UTC
  
linux-tools-4.4.193-1.ph1.x86_64.rpm | size : 832K , sha256 : 
df82cb8e56af183214dbe13bc01e2df048861ac340d4cea0f2ce15e5d46e3fe8 , build time : Sat, 28 Sep 2019 04:28:20 UTC
  
linux-esx-devel-4.4.193-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
b8fcae9f41ae7f09ab38c5f13286897aa0500b92fa1b46995717058de3028054 , build time : Sat, 28 Sep 2019 04:24:36 UTC
  
linux-oprofile-4.4.193-1.ph1.x86_64.rpm | size : 48K , sha256 : 
f86b9e97352a3ecb47d72581c52f0e691b860127635365949ee65c4f10e0843b , build time : Sat, 28 Sep 2019 04:28:20 UTC
  
linux-drivers-gpu-4.4.193-1.ph1.x86_64.rpm | size : 1.5M , sha256 : 
07186e1bc1648a74b1a491c26b88ce3eea3e168c5ff76b084a60d749e44c0e5d , build time : Sat, 28 Sep 2019 04:28:20 UTC
  
linux-esx-docs-4.4.193-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
5d0dd4541cdef3f110e3d762114ec1325dc082b7029be529c1673d5e64fcb509 , build time : Sat, 28 Sep 2019 04:24:36 UTC
  
linux-api-headers-4.4.193-1.ph1.noarch.rpm | size : 1.1M , sha256 : 
baab51a7a18aa3d0431d7ac73aae536142ea2a847911864a4937ba2d9e1d2d1e , build time : Sat, 28 Sep 2019 03:58:29 UTC
  
linux-docs-4.4.193-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
dc69ed6e56fe0bc47cbcf702d3a2887760f905435df860bc128f9d7d27757b93 , build time : Sat, 28 Sep 2019 04:28:20 UTC
  
linux-dev-4.4.193-1.ph1.x86_64.rpm | size : 10M , sha256 : 
be5aad2d4f473ce24a141836ec4a5af30601e2f4aa904a7bc6567947ad1ec107 , build time : Sat, 28 Sep 2019 04:28:20 UTC
  
linux-esx-4.4.193-1.ph1.x86_64.rpm | size : 7.7M , sha256 : 
a9409df681fb4ce680cef996f82f79600700d7b57e859e2e87d2e2da43559030 , build time : Sat, 28 Sep 2019 04:24:36 UTC
  
linux-4.4.193-1.ph1.x86_64.rpm | size : 19M , sha256 : 7501c89a45200e379bbc6c25d4d0c96d90d1c9d6323b7efd9d7677798bc75309 
, build time : Sat, 28 Sep 2019 04:28:20 UTC
  
tar-1.29-4.ph1.x86_64.rpm | size : 1.3M , sha256 : 1436edb1ffe1206fe12f31fe37d296101eb9c6aaec23ac51b8dd4360f87cd5ee , 
build time : Sat, 28 Sep 2019 04:01:07 UTC
  
tar-debuginfo-1.29-4.ph1.x86_64.rpm | size : 988K , sha256 : 
977f1e9b0e91575cc2eade4c346dcbd1636c96dd23dab6c407183253b698edd4 , build time : Sat, 28 Sep 2019 04:01:07 UTC
  
bash-lang-4.3.48-4.ph1.x86_64.rpm | size : 1.2M , sha256 : 
26de654f627847deb06eb3a50b8554d88149887fce83b511cb2a953fd933b558 , build time : Sat, 28 Sep 2019 03:59:25 UTC
  
bash-4.3.48-4.ph1.x86_64.rpm | size : 880K , sha256 : 800e975bf09642450e86e3807e4f57ab4f3531a71ef27f15b02d6bbb24037a16 ,
 build time : Sat, 28 Sep 2019 03:59:25 UTC
  
bash-debuginfo-4.3.48-4.ph1.x86_64.rpm | size : 1.4M , sha256 : 
f2580f1446cce1e6750fa3beeffc4eae2f42c5e56e4031086c5904d363876f6c , build time : Sat, 28 Sep 2019 03:59:25 UTC
  
yarn-1.10.1-2.ph1.x86_64.rpm | size : 32M , sha256 : 42efe56916848eb6bd58fb4b0ae217d1bd0854ac31d0db6f86a367e5df45177b , 
build time : Sat, 28 Sep 2019 04:23:44 UTC
  
linux-esx-docs-4.4.193-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
5d0dd4541cdef3f110e3d762114ec1325dc082b7029be529c1673d5e64fcb509 , build time : Sat, 28 Sep 2019 04:24:36 UTC
  
linux-esx-4.4.193-1.ph1.x86_64.rpm | size : 7.7M , sha256 : 
a9409df681fb4ce680cef996f82f79600700d7b57e859e2e87d2e2da43559030 , build time : Sat, 28 Sep 2019 04:24:36 UTC
  
linux-esx-devel-4.4.193-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
b8fcae9f41ae7f09ab38c5f13286897aa0500b92fa1b46995717058de3028054 , build time : Sat, 28 Sep 2019 04:24:36 UTC
  
linux-esx-debuginfo-4.4.193-1.ph1.x86_64.rpm | size : 192M , sha256 : 
cc6649fca494625eecf4f3bb688cd34d41185016063e1a9861e0679a9ac11773 , build time : Sat, 28 Sep 2019 04:24:36 UTC
  
python2-debuginfo-2.7.15-10.ph1.x86_64.rpm | size : 5.4M , sha256 : 
5189b4fa068b880f529176a5aea376484daf9d01927d9f6efb3c563753133deb , build time : Sat, 28 Sep 2019 04:06:20 UTC
  
python2-tools-2.7.15-10.ph1.x86_64.rpm | size : 16K , sha256 : 
71a6154a0a68ad193637407125453c971d2ef5570428e2ad55b9a74a08efea4e , build time : Sat, 28 Sep 2019 04:06:20 UTC
  
python2-devel-2.7.15-10.ph1.x86_64.rpm | size : 1.1M , sha256 : 
7b7ba328e3710edfff63b84cf036490722fd95965a9f17b4b6282b9a059653b6 , build time : Sat, 28 Sep 2019 04:06:20 UTC
  
python2-libs-2.7.15-10.ph1.x86_64.rpm | size : 5.6M , sha256 : 
3635455861b2957fd779fd91219cec34121a494f91c028a04e208ecf33e4b1d6 , build time : Sat, 28 Sep 2019 04:06:20 UTC
  
python2-2.7.15-10.ph1.x86_64.rpm | size : 776K , sha256 : 
5f25edd7327b13ba17d7eb087f7ad8eb29c5f5e646d9643be2bf30180808a88e , build time : Sat, 28 Sep 2019 04:06:20 UTC
  
openssl-1.0.2t-1.ph1.x86_64.rpm | size : 3.2M , sha256 : 
e9dfe7c1c584ed5f7db0c566df0ad046d15d96889c130ced080a226c1901319c , build time : Sat, 28 Sep 2019 04:03:43 UTC
  
openssl-perl-1.0.2t-1.ph1.x86_64.rpm | size : 16K , sha256 : 
cac7a2f200db9819b578bb3c104e94e243ab69634133b8feb79aed7ec3cb59cb , build time : Sat, 28 Sep 2019 04:03:43 UTC
  
openssl-devel-1.0.2t-1.ph1.x86_64.rpm | size : 3.2M , sha256 : 
8be1eadcb7af74b75fd8488444ac5b63a15cc822e456e92c4790f4ec2252d2b4 , build time : Sat, 28 Sep 2019 04:03:43 UTC
  
openssl-debuginfo-1.0.2t-1.ph1.x86_64.rpm | size : 6.1M , sha256 : 
a991321ca36f395b06027fd424842fe899ab75a4a3209c99b8bec6e12d094b6f , build time : Sat, 28 Sep 2019 04:03:43 UTC
  
openssl-c_rehash-1.0.2t-1.ph1.x86_64.rpm | size : 12K , sha256 : 
325f55673c1d6771923bb7a156ee95d307d50cccc13b8cb319abe38068e5ccd9 , build time : Sat, 28 Sep 2019 04:03:43 UTC
  
openssl-1.0.2t-1.ph1.x86_64.rpm | size : 3.2M , sha256 : 
e9dfe7c1c584ed5f7db0c566df0ad046d15d96889c130ced080a226c1901319c , build time : Sat, 28 Sep 2019 04:03:43 UTC
  
openssl-perl-1.0.2t-1.ph1.x86_64.rpm | size : 16K , sha256 : 
cac7a2f200db9819b578bb3c104e94e243ab69634133b8feb79aed7ec3cb59cb , build time : Sat, 28 Sep 2019 04:03:43 UTC
  
openssl-devel-1.0.2t-1.ph1.x86_64.rpm | size : 3.2M , sha256 : 
8be1eadcb7af74b75fd8488444ac5b63a15cc822e456e92c4790f4ec2252d2b4 , build time : Sat, 28 Sep 2019 04:03:43 UTC
  
openssl-debuginfo-1.0.2t-1.ph1.x86_64.rpm | size : 6.1M , sha256 : 
a991321ca36f395b06027fd424842fe899ab75a4a3209c99b8bec6e12d094b6f , build time : Sat, 28 Sep 2019 04:03:43 UTC
  
openssl-c_rehash-1.0.2t-1.ph1.x86_64.rpm | size : 12K , sha256 : 
325f55673c1d6771923bb7a156ee95d307d50cccc13b8cb319abe38068e5ccd9 , build time : Sat, 28 Sep 2019 04:03:43 UTC
  
kubernetes-kubeadm-1.12.10-1.ph1.x86_64.rpm | size : 11M , sha256 : 
7f1aa3b9670c585d339c4e4ec9e88e013c3b3bcbb1368d2067052f396c39ae8e , build time : Sat, 28 Sep 2019 04:18:56 UTC
  
kubernetes-debuginfo-1.12.10-1.ph1.x86_64.rpm | size : 122M , sha256 : 
402d56b848a4090f85f98339ea7f4be9c1da6ff21fd1e1dc58dbb256f8754478 , build time : Sat, 28 Sep 2019 04:18:56 UTC
  
kubernetes-pause-1.12.10-1.ph1.x86_64.rpm | size : 316K , sha256 : 
47f3113a16050486b39190303cb7a8e93cebc259a37f8bb6d3beee90b887ed41 , build time : Sat, 28 Sep 2019 04:18:56 UTC
  
kubernetes-1.12.10-1.ph1.x86_64.rpm | size : 188M , sha256 : 
b4116fd5d3eede268bcb901b43c04efa087ecd3e4442fbb60d35c43f78b418bf , build time : Sat, 28 Sep 2019 04:18:56 UTC
  
kubernetes-kubectl-extras-1.12.10-1.ph1.x86_64.rpm | size : 50M , sha256 : 
557610f5796f08263391424f3ea0bb17a24c33356e20687fd7768d0188bb6fb4 , build time : Sat, 28 Sep 2019 04:18:56 UTC
  
kubernetes-kubeadm-1.12.10-1.ph1.x86_64.rpm | size : 11M , sha256 : 
7f1aa3b9670c585d339c4e4ec9e88e013c3b3bcbb1368d2067052f396c39ae8e , build time : Sat, 28 Sep 2019 04:18:56 UTC
  
kubernetes-debuginfo-1.12.10-1.ph1.x86_64.rpm | size : 122M , sha256 : 
402d56b848a4090f85f98339ea7f4be9c1da6ff21fd1e1dc58dbb256f8754478 , build time : Sat, 28 Sep 2019 04:18:56 UTC
  
kubernetes-pause-1.12.10-1.ph1.x86_64.rpm | size : 316K , sha256 : 
47f3113a16050486b39190303cb7a8e93cebc259a37f8bb6d3beee90b887ed41 , build time : Sat, 28 Sep 2019 04:18:56 UTC
  
kubernetes-1.12.10-1.ph1.x86_64.rpm | size : 188M , sha256 : 
b4116fd5d3eede268bcb901b43c04efa087ecd3e4442fbb60d35c43f78b418bf , build time : Sat, 28 Sep 2019 04:18:56 UTC
  
kubernetes-kubectl-extras-1.12.10-1.ph1.x86_64.rpm | size : 50M , sha256 : 
557610f5796f08263391424f3ea0bb17a24c33356e20687fd7768d0188bb6fb4 , build time : Sat, 28 Sep 2019 04:18:56 UTC
