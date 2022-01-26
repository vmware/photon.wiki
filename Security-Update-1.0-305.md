



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2020-0305
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2020-06-25
  
Affected Release: 1.0

## Details
  
Updates of ['pcre', 'linux', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Important
  
pcre - ['[CVE-2019-20838](https://nvd.nist.gov/vuln/detail/CVE-2019-20838)']

### Moderate
  
pcre - ['[CVE-2020-14155](https://nvd.nist.gov/vuln/detail/CVE-2020-14155)', 
'[CVE-2017-16231](https://nvd.nist.gov/vuln/detail/CVE-2017-16231)']
  
linux - ['[CVE-2019-20810](https://nvd.nist.gov/vuln/detail/CVE-2019-20810)', 
'[CVE-2020-10767](https://nvd.nist.gov/vuln/detail/CVE-2020-10767)', 
'[CVE-2020-10768](https://nvd.nist.gov/vuln/detail/CVE-2020-10768)', 
'[CVE-2020-10766](https://nvd.nist.gov/vuln/detail/CVE-2020-10766)', 
'[CVE-2019-19922](https://nvd.nist.gov/vuln/detail/CVE-2019-19922)', 
'[CVE-2019-20811](https://nvd.nist.gov/vuln/detail/CVE-2019-20811)']
  
linux-esx - ['[CVE-2019-20810](https://nvd.nist.gov/vuln/detail/CVE-2019-20810)', 
'[CVE-2020-10767](https://nvd.nist.gov/vuln/detail/CVE-2020-10767)', 
'[CVE-2020-10768](https://nvd.nist.gov/vuln/detail/CVE-2020-10768)', 
'[CVE-2020-10766](https://nvd.nist.gov/vuln/detail/CVE-2020-10766)', 
'[CVE-2019-19922](https://nvd.nist.gov/vuln/detail/CVE-2019-19922)', 
'[CVE-2019-20811](https://nvd.nist.gov/vuln/detail/CVE-2019-20811)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
pcre-devel-8.44-1.ph1.x86_64.rpm | size : 756K , sha256 : 
bb51585d9aa58d12929fc88a4eaa5e32b34b53f5d3e85f17c85a4c8aaba5a578 , build time : Sat, 27 Jun 2020 02:55:24 UTC
  
pcre-8.44-1.ph1.x86_64.rpm | size : 388K , sha256 : edf7b4e7cdbccf38cff5e71096940fef314bab873fad8fed09e5e4974a6df770 , 
build time : Sat, 27 Jun 2020 02:55:24 UTC
  
pcre-devel-8.44-1.ph1.x86_64.rpm | size : 756K , sha256 : 
bb51585d9aa58d12929fc88a4eaa5e32b34b53f5d3e85f17c85a4c8aaba5a578 , build time : Sat, 27 Jun 2020 02:55:24 UTC
  
pcre-8.44-1.ph1.x86_64.rpm | size : 388K , sha256 : edf7b4e7cdbccf38cff5e71096940fef314bab873fad8fed09e5e4974a6df770 , 
build time : Sat, 27 Jun 2020 02:55:24 UTC
  
linux-dev-4.4.228-1.ph1.x86_64.rpm | size : 10M , sha256 : 
77e58f5dac6d2c6ede4ef303800649208be6ec9f3dafad29ac96a17cc0967f00 , build time : Sat, 27 Jun 2020 03:12:51 UTC
  
linux-tools-4.4.228-1.ph1.x86_64.rpm | size : 832K , sha256 : 
b82826eff53ff33082a1db3bb313959ca36c6a524aa96f7f754ac757459365cb , build time : Sat, 27 Jun 2020 03:12:51 UTC
  
linux-sound-4.4.228-1.ph1.x86_64.rpm | size : 264K , sha256 : 
aed3c68a4ad66f02f422e57bd254414409a671380822ad3987d563937fc0e5b7 , build time : Sat, 27 Jun 2020 03:12:51 UTC
  
linux-oprofile-4.4.228-1.ph1.x86_64.rpm | size : 48K , sha256 : 
c78e7cd16216ac591a9080fa02ded37f2bbd4dd4e9f60883218cfc1a74c4b1d0 , build time : Sat, 27 Jun 2020 03:12:51 UTC
  
linux-esx-devel-4.4.228-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
8bb22207d90df4665a18792cbd56d65702ee5c7617d878f3b1d845bb368bdd31 , build time : Sat, 27 Jun 2020 03:08:50 UTC
  
linux-esx-4.4.228-1.ph1.x86_64.rpm | size : 7.7M , sha256 : 
a9f87f282f0e8789f6fffade2d2e10d16d2c9f24b9d1ef5032b16102a1884ddd , build time : Sat, 27 Jun 2020 03:48:26 UTC
  
linux-4.4.228-1.ph1.x86_64.rpm | size : 19M , sha256 : 25e846d9c2f456555591d826f1e669a91ec96d92be1de997459e6b1d9da63638 
, build time : Sat, 27 Jun 2020 03:48:37 UTC
  
linux-api-headers-4.4.228-1.ph1.noarch.rpm | size : 1.1M , sha256 : 
974957eff228a2dc648399bb912e727d15e233872f4f60243335871b04691463 , build time : Sat, 27 Jun 2020 02:53:53 UTC
  
linux-drivers-gpu-4.4.228-1.ph1.x86_64.rpm | size : 1.5M , sha256 : 
0c32a380bdc8b7d3290a2adedaf87c4ba071b09bb1aac5a61de914d2fe4c3988 , build time : Sat, 27 Jun 2020 03:12:51 UTC
  
linux-docs-4.4.228-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
5d457613112705f312be635e4513b8344de1f33ecb57943afa96954d1a6969a8 , build time : Sat, 27 Jun 2020 03:12:51 UTC
  
linux-esx-docs-4.4.228-1.ph1.x86_64.rpm | size : 6.7M , sha256 : 
74e3c6749fca8ccebbd9ad20ea09b268f63df257784eb2e32f7d4cbc803045e5 , build time : Sat, 27 Jun 2020 03:08:50 UTC
  
linux-esx-4.4.228-1.ph1.x86_64.rpm | size : 7.7M , sha256 : 
a9f87f282f0e8789f6fffade2d2e10d16d2c9f24b9d1ef5032b16102a1884ddd , build time : Sat, 27 Jun 2020 03:48:26 UTC
  
linux-esx-docs-4.4.228-1.ph1.x86_64.rpm | size : 6.7M , sha256 : 
74e3c6749fca8ccebbd9ad20ea09b268f63df257784eb2e32f7d4cbc803045e5 , build time : Sat, 27 Jun 2020 03:08:50 UTC
  
linux-esx-devel-4.4.228-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
8bb22207d90df4665a18792cbd56d65702ee5c7617d878f3b1d845bb368bdd31 , build time : Sat, 27 Jun 2020 03:08:50 UTC
