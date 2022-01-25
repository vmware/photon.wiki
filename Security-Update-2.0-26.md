



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2018-0026
  
Type            : Security
  
Severity        : ['Important']
  
Issue date      : 2018-03-19
  
Affected Release: 2.0

## Details
  
Updates of ['systemd', 'go'] packages of Photon OS have been released.
## Affected Packages

### Important
  
systemd - ['[CVE-2017-18078](https://nvd.nist.gov/vuln/detail/CVE-2017-18078)']
  
go - ['[CVE-2018-6574](https://nvd.nist.gov/vuln/detail/CVE-2018-6574)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['systemd'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
systemd-devel-233-12.ph2.x86_64.rpm | size : 252K , sha256 : 
1066358e117662800f2af9c2153711eb09abb2889807a09682ebc9cbcb549bcb , build time : Sat, 17 Mar 2018 13:58:54 UTC
  
systemd-233-12.ph2.x86_64.rpm | size : 6.0M , sha256 : abc0a56394109f0079afc189779f28df0859957b958a2da2aa25bb02563c0988 
, build time : Sat, 17 Mar 2018 13:58:54 UTC
  
systemd-lang-233-12.ph2.x86_64.rpm | size : 80K , sha256 : 
de3a8909621893c0dbd1657fc3c0d22eec7ba7ceee54685fc9a17ac5cf8db877 , build time : Sat, 17 Mar 2018 13:58:54 UTC
  
systemd-debuginfo-233-12.ph2.x86_64.rpm | size : 23M , sha256 : 
40b3158af6f78e7e3c5687fe5a97f4fe059cb372af6a588cf7d6624220c7d3ec , build time : Sat, 17 Mar 2018 13:58:54 UTC
  
go-1.9.4-1.ph2.x86_64.rpm | size : 66M , sha256 : 72acb1cccb006d616911e597aefa807d60e30e45f4c314050e924550f004bce6 , 
build time : Sat, 17 Mar 2018 13:58:12 UTC
  
go-debuginfo-1.9.4-1.ph2.x86_64.rpm | size : 11M , sha256 : 
e3cf10eed5415539b5aca1747d0dfc455423d8eebad5830d2e17b9d020da9cf1 , build time : Sat, 17 Mar 2018 13:58:12 UTC
