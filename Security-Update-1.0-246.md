



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2019-0246
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate', 'Low']
  
Issue date      : 2019-07-26
  
Affected Release: 1.0

## Details
  
Updates of ['python3', 'unzip', 'python2', 'libxslt', 'libpng', 'gnupg'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
libpng - ['[CVE-2017-12652](https://nvd.nist.gov/vuln/detail/CVE-2017-12652)']

### Important
  
libxslt - ['[CVE-2019-13117](https://nvd.nist.gov/vuln/detail/CVE-2019-13117)', 
'[CVE-2019-13118](https://nvd.nist.gov/vuln/detail/CVE-2019-13118)']
  
gnupg - ['[CVE-2019-13050](https://nvd.nist.gov/vuln/detail/CVE-2019-13050)']

### Moderate
  
python3 - ['[CVE-2018-20852](https://nvd.nist.gov/vuln/detail/CVE-2018-20852)']
  
python2 - ['[CVE-2018-20852](https://nvd.nist.gov/vuln/detail/CVE-2018-20852)']

### Low
  
unzip - ['[CVE-2019-13232](https://nvd.nist.gov/vuln/detail/CVE-2019-13232)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
python3-3.5.6-8.ph1.x86_64.rpm | size : 1.1M , sha256 : 17d568f7140d81261f1e51666b8dce31b6e172cdc5c508e4fcb7f5fbbbb5d263
 , build time : Thu, 25 Jul 2019 04:00:24 UTC
  
python3-tools-3.5.6-8.ph1.x86_64.rpm | size : 168K , sha256 : 
70554201d6a827e7fe23ccd705494aea1eb54cd22bdbd1d88e269347e062478f , build time : Thu, 25 Jul 2019 04:00:24 UTC
  
python3-devel-3.5.6-8.ph1.x86_64.rpm | size : 160K , sha256 : 
cd419eef44d461ea37e54acfeee45ae493a293f281a9e0b11cd7ec3a19fbe4fb , build time : Thu, 25 Jul 2019 04:00:24 UTC
  
python3-libs-3.5.6-8.ph1.x86_64.rpm | size : 8.8M , sha256 : 
bb2aa34bc9897ba008ccf8bf9f57c42ba51e655029e4fbd498acb062b1df3a90 , build time : Thu, 25 Jul 2019 04:00:24 UTC
  
python3-debuginfo-3.5.6-8.ph1.x86_64.rpm | size : 7.2M , sha256 : 
37e705296097053b73eb8fef11322838c1f9f8824fc5114b4ece730dc95c5c5e , build time : Thu, 25 Jul 2019 04:00:24 UTC
  
unzip-6.0-11.ph1.x86_64.rpm | size : 128K , sha256 : 7d8173625c52cdeba786733fa9057eeb1a3a16565e8c0d362546621ed57a674a , 
build time : Thu, 25 Jul 2019 04:01:45 UTC
  
python2-libs-2.7.15-9.ph1.x86_64.rpm | size : 5.6M , sha256 : 
c330f11b76d680faf9d36a96b65791d8d2ead91e0478ebee5262201f52498f29 , build time : Thu, 25 Jul 2019 04:00:10 UTC
  
python2-devel-2.7.15-9.ph1.x86_64.rpm | size : 1.1M , sha256 : 
7b5eeecc4388f5be25511dade2f795e655c9b738ee01ba05f8ebb17527115e50 , build time : Thu, 25 Jul 2019 04:00:10 UTC
  
python2-debuginfo-2.7.15-9.ph1.x86_64.rpm | size : 5.4M , sha256 : 
ccdd7ab49d571ef06a4d310dc2946b57f33b7a6fa3cef4faf6d041c3f20a4e80 , build time : Thu, 25 Jul 2019 04:00:10 UTC
  
python2-2.7.15-9.ph1.x86_64.rpm | size : 776K , sha256 : 
36081839d58a0be83e05f0645b2df6b3bad741901673688e3241038ea1267459 , build time : Thu, 25 Jul 2019 04:00:10 UTC
  
python2-tools-2.7.15-9.ph1.x86_64.rpm | size : 16K , sha256 : 
9d8f9a52897e83a3f3d66331b21f960a2d31ca83946fd000665014e9ece9851c , build time : Thu, 25 Jul 2019 04:00:10 UTC
  
libxslt-devel-1.1.29-6.ph1.x86_64.rpm | size : 336K , sha256 : 
9e124549e90368ae55468376161bdf22322a15008b3caa72c5a554ee61c79af0 , build time : Thu, 25 Jul 2019 04:02:04 UTC
  
libxslt-debuginfo-1.1.29-6.ph1.x86_64.rpm | size : 636K , sha256 : 
52540a0f40602ad2d6df0c0c13e31345ff17d59cd015e74416726ecc6734e0b1 , build time : Thu, 25 Jul 2019 04:02:04 UTC
  
libxslt-1.1.29-6.ph1.x86_64.rpm | size : 180K , sha256 : 
0e692b85e46e65e17fd35b1c5fd27f01320acd3ff698534206016fde50311544 , build time : Thu, 25 Jul 2019 04:02:04 UTC
  
libpng-devel-1.6.35-1.ph1.x86_64.rpm | size : 56K , sha256 : 
eaed10973227abc8c20f844f5d1a801f153423494724303eab2c80bebc7c2ed8 , build time : Thu, 25 Jul 2019 04:01:59 UTC
  
libpng-1.6.35-1.ph1.x86_64.rpm | size : 224K , sha256 : 2d8c10d5593096eda2722c0a800708d9521e387c2a0ebed16d8e2804a3282b89
 , build time : Thu, 25 Jul 2019 04:01:59 UTC
  
libpng-debuginfo-1.6.35-1.ph1.x86_64.rpm | size : 604K , sha256 : 
2a7954e2285daf78cde078257130f41826ce6545f6f19a7b3044c7ab5e325e8c , build time : Thu, 25 Jul 2019 04:01:59 UTC
  
gnupg-debuginfo-2.2.17-1.ph1.x86_64.rpm | size : 7.9M , sha256 : 
3767e215e56a24939d17b904bdaf840aa3754a64144810f65a7bae7e519f16a5 , build time : Thu, 25 Jul 2019 04:04:13 UTC
  
gnupg-2.2.17-1.ph1.x86_64.rpm | size : 4.1M , sha256 : 60c8222a01c4a92277700bcc0a4de2e345657e805b0fada0a9df17b83645d16a 
, build time : Thu, 25 Jul 2019 04:04:13 UTC
