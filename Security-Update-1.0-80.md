



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2017-0080
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2017-10-24
  
Affected Release: 1.0

## Details
  
Updates of ['libgcrypt', 'strongswan', 'libtar', 'unzip', 'glibc', 'openjdk'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
openjdk - ['[CVE-2017-10285](https://nvd.nist.gov/vuln/detail/CVE-2017-10285)', 
'[CVE-2017-10346](https://nvd.nist.gov/vuln/detail/CVE-2017-10346)']

### Important
  
openjdk - ['[CVE-2017-10388](https://nvd.nist.gov/vuln/detail/CVE-2017-10388)', 
'[CVE-2017-10309](https://nvd.nist.gov/vuln/detail/CVE-2017-10309)']

### Moderate
  
libgcrypt - ['[CVE-2017-9526](https://nvd.nist.gov/vuln/detail/CVE-2017-9526)']
  
strongswan - ['[CVE-2017-11185](https://nvd.nist.gov/vuln/detail/CVE-2017-11185)']
  
libtar - ['[CVE-2013-4420](https://nvd.nist.gov/vuln/detail/CVE-2013-4420)']
  
unzip - ['[CVE-2016-9844](https://nvd.nist.gov/vuln/detail/CVE-2016-9844)', 
'[CVE-2014-9913](https://nvd.nist.gov/vuln/detail/CVE-2014-9913)']
  
glibc - ['[CVE-2017-12133](https://nvd.nist.gov/vuln/detail/CVE-2017-12133)']
  
openjdk - ['[CVE-2017-10281](https://nvd.nist.gov/vuln/detail/CVE-2017-10281)', 
'[CVE-2017-10295](https://nvd.nist.gov/vuln/detail/CVE-2017-10295)', 
'[CVE-2017-10349](https://nvd.nist.gov/vuln/detail/CVE-2017-10349)', 
'[CVE-2017-10350](https://nvd.nist.gov/vuln/detail/CVE-2017-10350)', 
'[CVE-2017-10355](https://nvd.nist.gov/vuln/detail/CVE-2017-10355)', 
'[CVE-2017-10357](https://nvd.nist.gov/vuln/detail/CVE-2017-10357)', 
'[CVE-2017-10293](https://nvd.nist.gov/vuln/detail/CVE-2017-10293)', 
'[CVE-2017-10356](https://nvd.nist.gov/vuln/detail/CVE-2017-10356)', 
'[CVE-2017-10348](https://nvd.nist.gov/vuln/detail/CVE-2017-10348)', 
'[CVE-2017-3252](https://nvd.nist.gov/vuln/detail/CVE-2017-3252)', 
'[CVE-2017-10347](https://nvd.nist.gov/vuln/detail/CVE-2017-10347)', 
'[CVE-2017-10274](https://nvd.nist.gov/vuln/detail/CVE-2017-10274)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['glibc'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
libgcrypt-devel-1.7.6-3.ph1.x86_64.rpm | size : 28K , sha256 : 
94709c659047744bd8ae166b702bd94f85e42909680b66d7056aaa274d269175 , build time : Tue, 24 Oct 2017 00:50:00 UTC
  
libgcrypt-1.7.6-3.ph1.x86_64.rpm | size : 480K , sha256 : 
5fc27487ebef30e42460fcdae8f18bf2989ef330eb4c24d869f5dc6ffb6ede71 , build time : Tue, 24 Oct 2017 00:50:00 UTC
  
libgcrypt-debuginfo-1.7.6-3.ph1.x86_64.rpm | size : 1.6M , sha256 : 
ab022cc2308676f9172c768176eeebdb6851f7c9dc99fb8db9cb3671ba6e4766 , build time : Tue, 24 Oct 2017 00:50:00 UTC
  
strongswan-debuginfo-5.5.1-2.ph1.x86_64.rpm | size : 6.9M , sha256 : 
dfe83d53c3d5d0bf6d4573cbddde538ef8c915f526df4734be8b7a0e8e5b1ea8 , build time : Tue, 24 Oct 2017 00:51:41 UTC
  
strongswan-5.5.1-2.ph1.x86_64.rpm | size : 1004K , sha256 : 
3e9ab1530a3d01c0fb8db12fc56748b0829f8720d762a1de662f1546f0cd513d , build time : Tue, 24 Oct 2017 00:51:41 UTC
  
libtar-1.2.20-3.ph1.x86_64.rpm | size : 32K , sha256 : e97b53da3d4eef4c316049a80019de6009f1d28d801e36bb061721c9373a387a 
, build time : Tue, 24 Oct 2017 00:49:48 UTC
  
libtar-devel-1.2.20-3.ph1.x86_64.rpm | size : 32K , sha256 : 
497ffd3a968f5b0e14549d6c9402c44759aa460a1590d1373c34d0f02f629b92 , build time : Tue, 24 Oct 2017 00:49:48 UTC
  
unzip-6.0-8.ph1.x86_64.rpm | size : 124K , sha256 : fc30b2f60281d7c99daad059ff006b51c493af203741aefe4a290bf8b6991b00 , 
build time : Tue, 24 Oct 2017 00:49:31 UTC
  
glibc-lang-2.22-14.ph1.x86_64.rpm | size : 1.4M , sha256 : 
9892f39dead66a50939475b19605201092c5587559654581b8d3cc885aed52e3 , build time : Tue, 24 Oct 2017 00:47:27 UTC
  
glibc-devel-2.22-14.ph1.x86_64.rpm | size : 12M , sha256 : 
a8fe6cf132d844e78245ad3fd04c11abd01a380f100c57b839504dcf0554c849 , build time : Tue, 24 Oct 2017 00:47:27 UTC
  
glibc-2.22-14.ph1.x86_64.rpm | size : 19M , sha256 : cc26ced92969e86828f6e8329c2d1195c91808404c079bf8ea7961572e8c4034 , 
build time : Tue, 24 Oct 2017 00:47:27 UTC
  
openjdk-debuginfo-1.8.0.151-1.ph1.x86_64.rpm | size : 2.2M , sha256 : 
6471d045445b86a9e16cdf938529c198086c8b7fdcc29a0d2e824bf8b474b3fe , build time : Tue, 24 Oct 2017 01:07:53 UTC
  
openjdk-doc-1.8.0.151-1.ph1.x86_64.rpm | size : 2.4M , sha256 : 
252e1d305f8235bc0b2548b868d23ddeaac72f9201c04558a337b13fb770f362 , build time : Tue, 24 Oct 2017 01:07:53 UTC
  
openjdk-src-1.8.0.151-1.ph1.x86_64.rpm | size : 22M , sha256 : 
3e7c3ba8353be6fb8ed7624973c2f249076d8afcc70e710ccb29ca7bcb5f5a32 , build time : Tue, 24 Oct 2017 01:07:53 UTC
  
openjdk-1.8.0.151-1.ph1.x86_64.rpm | size : 12M , sha256 : 
2d14692646ea41a6660ad2c54a703c85192b32228709c85f43c03cae0f5ad1fa , build time : Tue, 24 Oct 2017 01:07:53 UTC
  
openjdk-sample-1.8.0.151-1.ph1.x86_64.rpm | size : 456K , sha256 : 
fee3f90d7823f1df6c905d0d119c07a578317df04ff466171e4820cc01849888 , build time : Tue, 24 Oct 2017 01:07:53 UTC
  
openjdk-debuginfo-1.8.0.151-1.ph1.x86_64.rpm | size : 2.2M , sha256 : 
6471d045445b86a9e16cdf938529c198086c8b7fdcc29a0d2e824bf8b474b3fe , build time : Tue, 24 Oct 2017 01:07:53 UTC
  
openjdk-doc-1.8.0.151-1.ph1.x86_64.rpm | size : 2.4M , sha256 : 
252e1d305f8235bc0b2548b868d23ddeaac72f9201c04558a337b13fb770f362 , build time : Tue, 24 Oct 2017 01:07:53 UTC
  
openjdk-src-1.8.0.151-1.ph1.x86_64.rpm | size : 22M , sha256 : 
3e7c3ba8353be6fb8ed7624973c2f249076d8afcc70e710ccb29ca7bcb5f5a32 , build time : Tue, 24 Oct 2017 01:07:53 UTC
  
openjdk-1.8.0.151-1.ph1.x86_64.rpm | size : 12M , sha256 : 
2d14692646ea41a6660ad2c54a703c85192b32228709c85f43c03cae0f5ad1fa , build time : Tue, 24 Oct 2017 01:07:53 UTC
  
openjdk-sample-1.8.0.151-1.ph1.x86_64.rpm | size : 456K , sha256 : 
fee3f90d7823f1df6c905d0d119c07a578317df04ff466171e4820cc01849888 , build time : Tue, 24 Oct 2017 01:07:53 UTC
  
openjdk-debuginfo-1.8.0.151-1.ph1.x86_64.rpm | size : 2.2M , sha256 : 
6471d045445b86a9e16cdf938529c198086c8b7fdcc29a0d2e824bf8b474b3fe , build time : Tue, 24 Oct 2017 01:07:53 UTC
  
openjdk-doc-1.8.0.151-1.ph1.x86_64.rpm | size : 2.4M , sha256 : 
252e1d305f8235bc0b2548b868d23ddeaac72f9201c04558a337b13fb770f362 , build time : Tue, 24 Oct 2017 01:07:53 UTC
  
openjdk-src-1.8.0.151-1.ph1.x86_64.rpm | size : 22M , sha256 : 
3e7c3ba8353be6fb8ed7624973c2f249076d8afcc70e710ccb29ca7bcb5f5a32 , build time : Tue, 24 Oct 2017 01:07:53 UTC
  
openjdk-1.8.0.151-1.ph1.x86_64.rpm | size : 12M , sha256 : 
2d14692646ea41a6660ad2c54a703c85192b32228709c85f43c03cae0f5ad1fa , build time : Tue, 24 Oct 2017 01:07:53 UTC
  
openjdk-sample-1.8.0.151-1.ph1.x86_64.rpm | size : 456K , sha256 : 
fee3f90d7823f1df6c905d0d119c07a578317df04ff466171e4820cc01849888 , build time : Tue, 24 Oct 2017 01:07:53 UTC
