



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2019-0237
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2019-06-12
  
Affected Release: 1.0

## Details
  
Updates of ['libvirt', 'wget', 'python3', 'glib', 'curl', 'openssh', 'sqlite-autoconf', 'binutils', 'python2', 
'zookeeper', 'vim', 'gnupg'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
wget - ['[CVE-2019-5953](https://nvd.nist.gov/vuln/detail/CVE-2019-5953)']
  
glib - ['[CVE-2019-12450](https://nvd.nist.gov/vuln/detail/CVE-2019-12450)']
  
sqlite-autoconf - ['[CVE-2019-8457](https://nvd.nist.gov/vuln/detail/CVE-2019-8457)']

### Important
  
wget - ['[CVE-2018-20483](https://nvd.nist.gov/vuln/detail/CVE-2018-20483)']
  
curl - ['[CVE-2019-5436](https://nvd.nist.gov/vuln/detail/CVE-2019-5436)']
  
vim - ['[CVE-2019-12735](https://nvd.nist.gov/vuln/detail/CVE-2019-12735)']
  
gnupg - ['[CVE-2018-1000858](https://nvd.nist.gov/vuln/detail/CVE-2018-1000858)']

### Moderate
  
libvirt - ['[CVE-2019-3840](https://nvd.nist.gov/vuln/detail/CVE-2019-3840)']
  
wget - ['[CVE-2018-0494](https://nvd.nist.gov/vuln/detail/CVE-2018-0494)']
  
python3 - ['[CVE-2019-9740](https://nvd.nist.gov/vuln/detail/CVE-2019-9740)', 
'[CVE-2019-9947](https://nvd.nist.gov/vuln/detail/CVE-2019-9947)']
  
openssh - ['[CVE-2019-6110](https://nvd.nist.gov/vuln/detail/CVE-2019-6110)']
  
binutils - ['[CVE-2019-9073](https://nvd.nist.gov/vuln/detail/CVE-2019-9073)', 
'[CVE-2018-19932](https://nvd.nist.gov/vuln/detail/CVE-2018-19932)', 
'[CVE-2019-9071](https://nvd.nist.gov/vuln/detail/CVE-2019-9071)', 
'[CVE-2018-20002](https://nvd.nist.gov/vuln/detail/CVE-2018-20002)']
  
python2 - ['[CVE-2019-9740](https://nvd.nist.gov/vuln/detail/CVE-2019-9740)']
  
zookeeper - ['[CVE-2019-0201](https://nvd.nist.gov/vuln/detail/CVE-2019-0201)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
libvirt-docs-3.2.0-5.ph1.x86_64.rpm | size : 6.3M , sha256 : 
859b055f23c4327203f3be3bc8aa8de53370e689e363509852c8f90d798034f7 , build time : Wed, 12 Jun 2019 18:30:17 UTC
  
libvirt-3.2.0-5.ph1.x86_64.rpm | size : 5.4M , sha256 : c21f140e880729cfbf395af17064cbc7ca0d26ea556dca292e335cd586b7a80b
 , build time : Wed, 12 Jun 2019 18:30:17 UTC
  
libvirt-devel-3.2.0-5.ph1.x86_64.rpm | size : 68K , sha256 : 
8f2ddf283fa2ced015b841a2dab254bc1538e3800c9c6d4746eb388fcd8affe9 , build time : Wed, 12 Jun 2019 18:30:17 UTC
  
libvirt-debuginfo-3.2.0-5.ph1.x86_64.rpm | size : 17M , sha256 : 
b50eee75af5c4bfd6a00ade24ca44db9024fc44e35f0142d4d1d140bb9917301 , build time : Wed, 12 Jun 2019 18:30:17 UTC
  
wget-debuginfo-1.20.3-1.ph1.x86_64.rpm | size : 1.1M , sha256 : 
6362ddafda0a8f4c462bc73035e6a1373ebc620aa4b8de29d1a300b2f9ad7efc , build time : Wed, 12 Jun 2019 18:21:11 UTC
  
wget-1.20.3-1.ph1.x86_64.rpm | size : 1.1M , sha256 : c4a69b8558f35f7f316d5e4dcf5acf1c2408b321c02eb26c9629bc0333b0b318 ,
 build time : Wed, 12 Jun 2019 18:21:11 UTC
  
wget-debuginfo-1.20.3-1.ph1.x86_64.rpm | size : 1.1M , sha256 : 
6362ddafda0a8f4c462bc73035e6a1373ebc620aa4b8de29d1a300b2f9ad7efc , build time : Wed, 12 Jun 2019 18:21:11 UTC
  
wget-1.20.3-1.ph1.x86_64.rpm | size : 1.1M , sha256 : c4a69b8558f35f7f316d5e4dcf5acf1c2408b321c02eb26c9629bc0333b0b318 ,
 build time : Wed, 12 Jun 2019 18:21:11 UTC
  
wget-debuginfo-1.20.3-1.ph1.x86_64.rpm | size : 1.1M , sha256 : 
6362ddafda0a8f4c462bc73035e6a1373ebc620aa4b8de29d1a300b2f9ad7efc , build time : Wed, 12 Jun 2019 18:21:11 UTC
  
wget-1.20.3-1.ph1.x86_64.rpm | size : 1.1M , sha256 : c4a69b8558f35f7f316d5e4dcf5acf1c2408b321c02eb26c9629bc0333b0b318 ,
 build time : Wed, 12 Jun 2019 18:21:11 UTC
  
python3-tools-3.5.6-6.ph1.x86_64.rpm | size : 168K , sha256 : 
8d7f1fd4e2966e6b6369b65cdc5fe7e5cf92f9d6d324430608f21b0cd05517b2 , build time : Wed, 12 Jun 2019 18:17:23 UTC
  
python3-devel-3.5.6-6.ph1.x86_64.rpm | size : 160K , sha256 : 
91b9b0dfd5ae280eed95909f67e53c92386900b94584e2edf36575a972823f68 , build time : Wed, 12 Jun 2019 18:17:23 UTC
  
python3-debuginfo-3.5.6-6.ph1.x86_64.rpm | size : 7.2M , sha256 : 
bf7921f9b90422289fd1b0e1c468ce98a70ff6fde1a31f949478f846bb4b1ad5 , build time : Wed, 12 Jun 2019 18:17:23 UTC
  
python3-libs-3.5.6-6.ph1.x86_64.rpm | size : 9.8M , sha256 : 
7351030ea3c1a89ff9893cc5502381ea00c91c76de61137cbab7f12e75839e07 , build time : Wed, 12 Jun 2019 18:17:23 UTC
  
python3-3.5.6-6.ph1.x86_64.rpm | size : 1.1M , sha256 : 01613008f8e61ea09d42d7985f9fb17462f6d9a5acce57c75463fb22d956bb76
 , build time : Wed, 12 Jun 2019 18:17:23 UTC
  
glib-debuginfo-2.47.6-4.ph1.x86_64.rpm | size : 5.6M , sha256 : 
4a9f132ce757bb4662bbb7447b8e4b0dc9f28a9267f9f434a925a442cb13af5c , build time : Wed, 12 Jun 2019 18:22:15 UTC
  
glib-schemas-2.47.6-4.ph1.x86_64.rpm | size : 40K , sha256 : 
fa62e782a03bef7bd7a44ea4d98cc44caaff22e84d9412f48699b96eca2c97e0 , build time : Wed, 12 Jun 2019 18:22:15 UTC
  
glib-devel-2.47.6-4.ph1.x86_64.rpm | size : 4.9M , sha256 : 
3664d811f51e4608118f06c0559caa0f6ee4dfa9b205276e3917c24ac2b7d86a , build time : Wed, 12 Jun 2019 18:22:15 UTC
  
glib-2.47.6-4.ph1.x86_64.rpm | size : 1.3M , sha256 : 44e0ebffd2fc7fa054220384ad9e854fe79dd288dd9290e1a47e4aba16412ab8 ,
 build time : Wed, 12 Jun 2019 18:22:15 UTC
  
curl-debuginfo-7.59.0-8.ph1.x86_64.rpm | size : 36K , sha256 : 
5ac8721390841957d4870f841277364c1159c9bb627801c15cbe85980b74e1b2 , build time : Wed, 12 Jun 2019 18:21:35 UTC
  
curl-7.59.0-8.ph1.x86_64.rpm | size : 1.1M , sha256 : 6d3c2c801edd54363d5d7b5ae170554f2b0cefc2eeeef9ff367f71374ee221d0 ,
 build time : Wed, 12 Jun 2019 18:21:35 UTC
  
openssh-7.4p1-10.ph1.x86_64.rpm | size : 2.0M , sha256 : 
7059e28254081ad008f2816766697e2e1bdfdba4fc7b5628cbbd3521ff04cc3d , build time : Wed, 12 Jun 2019 18:29:07 UTC
  
openssh-debuginfo-7.4p1-10.ph1.x86_64.rpm | size : 4.3M , sha256 : 
0199ce5a5f1b96e06260a0f69fe1dee543c41515f12cd118d7d6ecf96b25346f , build time : Wed, 12 Jun 2019 18:29:07 UTC
  
sqlite-autoconf-debuginfo-3.27.2-3.ph1.x86_64.rpm | size : 5.1M , sha256 : 
50b71fb34e129913ad37487e084bfc25c41c890e74678d30326ad0405c17b87e , build time : Wed, 12 Jun 2019 18:12:57 UTC
  
sqlite-autoconf-3.27.2-3.ph1.x86_64.rpm | size : 1.5M , sha256 : 
65a5ba3e5a37243db57eda71b36098218b75826cd51d48060b2c2762585b893a , build time : Wed, 12 Jun 2019 18:12:57 UTC
  
binutils-devel-2.31-6.ph1.x86_64.rpm | size : 756K , sha256 : 
f9da8855b133469d6909dd6b5688b1995b127abe6ca6380e160c1ac43a27782f , build time : Wed, 12 Jun 2019 18:09:53 UTC
  
binutils-debuginfo-2.31-6.ph1.x86_64.rpm | size : 44M , sha256 : 
775c46c1783c7d7e3d61c8f4e0cf5d6e0ea3790f765cb0cc03b9a31396044cbf , build time : Wed, 12 Jun 2019 18:09:53 UTC
  
binutils-2.31-6.ph1.x86_64.rpm | size : 8.2M , sha256 : dcf1c84f38808f4959057983e6420cac382d75a7c3893c19484c0f51e7de3e9c
 , build time : Wed, 12 Jun 2019 18:09:53 UTC
  
python2-debuginfo-2.7.15-7.ph1.x86_64.rpm | size : 5.4M , sha256 : 
bbfb4e47edbdd51377f28535ad40690df75ba67f9b1d5c64041be0e1c45c47c7 , build time : Wed, 12 Jun 2019 18:16:59 UTC
  
python2-libs-2.7.15-7.ph1.x86_64.rpm | size : 5.6M , sha256 : 
dc4db84d40034313b1b4f5de8b3167da110e8618306bd9568c67893bb691f2e2 , build time : Wed, 12 Jun 2019 18:16:59 UTC
  
python2-devel-2.7.15-7.ph1.x86_64.rpm | size : 1.1M , sha256 : 
f1c435134985a55fa13da8f6a0adb7a11a7f349c13a4a16e8500139e06058a60 , build time : Wed, 12 Jun 2019 18:16:59 UTC
  
python2-tools-2.7.15-7.ph1.x86_64.rpm | size : 16K , sha256 : 
74059e258d280cd16026f389c960256fb115f4d5f53ab0c23c99fcc0b10ead48 , build time : Wed, 12 Jun 2019 18:16:59 UTC
  
python2-2.7.15-7.ph1.x86_64.rpm | size : 776K , sha256 : 
e49ee95a724a4ac75e4e45c54925647c7c5b992787b552de7045b6f46f87ec94 , build time : Wed, 12 Jun 2019 18:16:59 UTC
  
zookeeper-3.4.14-1.ph1.x86_64.rpm | size : 3.1M , sha256 : 
c0ee6f70d61d7554ffdcd8907dfdb9ad4e043621e3c8f0003a8df511f7c5e5f2 , build time : Wed, 12 Jun 2019 18:24:09 UTC
  
vim-extra-7.4-12.ph1.x86_64.rpm | size : 8.3M , sha256 : 
e40c89ad5a6c232535a2b1ecebf3b1bb094a5bb6abad8ee0d0b41ccaef1c8824 , build time : Wed, 12 Jun 2019 18:22:25 UTC
  
vim-7.4-12.ph1.x86_64.rpm | size : 1.1M , sha256 : 6c75e0483b32025a09cb6b6cc2aead48040e9bea1f8fd8571107dd81388c44bd , 
build time : Wed, 12 Jun 2019 18:22:25 UTC
  
gnupg-2.2.15-1.ph1.x86_64.rpm | size : 4.1M , sha256 : cc6ba152d53ba1ef3cab79345c4c9f5202543c78b6442b88a39869b2d8983b8b 
, build time : Wed, 12 Jun 2019 18:25:09 UTC
  
gnupg-debuginfo-2.2.15-1.ph1.x86_64.rpm | size : 7.9M , sha256 : 
62cbc1aa5417283dcd598e0c2a03ae2c050f50b168f95f998a21bf31841eecf4 , build time : Wed, 12 Jun 2019 18:25:09 UTC
