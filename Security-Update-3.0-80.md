



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2020-3.0-0080
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2020-04-14
  
Affected Release: 3.0

## Details
  
Updates of ['gnutls', 'gnupg', 'postgresql', 'file', 'PyYAML'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
PyYAML - ['[CVE-2020-1747](https://nvd.nist.gov/vuln/detail/CVE-2020-1747)']

### Important
  
gnutls - ['[CVE-2020-11501](https://nvd.nist.gov/vuln/detail/CVE-2020-11501)']
  
gnupg - ['[CVE-2019-14855](https://nvd.nist.gov/vuln/detail/CVE-2019-14855)']
  
file - ['[CVE-2019-8907](https://nvd.nist.gov/vuln/detail/CVE-2019-8907)', 
'[CVE-2019-8904](https://nvd.nist.gov/vuln/detail/CVE-2019-8904)']

### Moderate
  
postgresql - ['[CVE-2020-1720](https://nvd.nist.gov/vuln/detail/CVE-2020-1720)']
  
file - ['[CVE-2019-8906](https://nvd.nist.gov/vuln/detail/CVE-2019-8906)', 
'[CVE-2019-8905](https://nvd.nist.gov/vuln/detail/CVE-2019-8905)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
gnutls-3.6.13-1.ph3.x86_64.rpm | size : 1.6M , sha256 : e4dfcb00da894fb29ccb844365ceff2387a6f2d014d459533c87455d16e9c873
 , build time : Tue, 14 Apr 2020 09:17:20 UTC
  
gnutls-debuginfo-3.6.13-1.ph3.x86_64.rpm | size : 6.0M , sha256 : 
4c46fb10624632104c8039c4b5625d6b0792843d87f5f1dc95dd69ebbc242c77 , build time : Tue, 14 Apr 2020 09:17:20 UTC
  
gnutls-devel-3.6.13-1.ph3.x86_64.rpm | size : 1.2M , sha256 : 
7e576a98c2b8862e2a4debb728ba04ddbb59ec72007812e529faf77893adf3bc , build time : Tue, 14 Apr 2020 09:17:20 UTC
  
gnupg-2.2.18-1.ph3.x86_64.rpm | size : 4.1M , sha256 : 13facbc1dbfb6f3092e9aa0b16ac696704143317f3b6ca40b51d044ec70ed474 
, build time : Tue, 14 Apr 2020 09:09:26 UTC
  
gnupg-debuginfo-2.2.18-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
93de2efc230dde2c7ecf18cf09fb3d6048695500acdedb2e6964e6828aedbed9 , build time : Tue, 14 Apr 2020 09:09:26 UTC
  
postgresql-10.10-4.ph3.x86_64.rpm | size : 5.5M , sha256 : 
0058c0731ad1053f072645ff4a38912216e7cd949320d74a6e66e652981feaa6 , build time : Tue, 14 Apr 2020 09:13:55 UTC
  
postgresql-debuginfo-10.10-4.ph3.x86_64.rpm | size : 29M , sha256 : 
73f9962f3b87c3b4aa5713022808d0a38a70c94b1327c39ceac0e9b044295747 , build time : Tue, 14 Apr 2020 09:13:55 UTC
  
postgresql-devel-10.10-4.ph3.x86_64.rpm | size : 1.5M , sha256 : 
268d2198e7738fd23b16afca016a44edeb03a004a95eecb59ddf3e8d2fec1d2f , build time : Tue, 14 Apr 2020 09:13:55 UTC
  
postgresql-libs-10.10-4.ph3.x86_64.rpm | size : 1.2M , sha256 : 
eb4cf73b1424c0ad43677c35b0404ac5cc06368c9de1b88b0d610c854dd296d8 , build time : Tue, 14 Apr 2020 09:13:55 UTC
  
file-5.38-1.ph3.x86_64.rpm | size : 36K , sha256 : 8875dbd6813e21b6935aa234ad4af3835240fdc89c3da4ab33038caacbe26ee6 , 
build time : Tue, 14 Apr 2020 09:02:14 UTC
  
file-debuginfo-5.38-1.ph3.x86_64.rpm | size : 308K , sha256 : 
9b1607bca5e37b5662ab7f781017d89b266bedce32b36f32ff2db77d3791bfa5 , build time : Tue, 14 Apr 2020 09:02:14 UTC
  
file-devel-5.38-1.ph3.x86_64.rpm | size : 16K , sha256 : 
c81d1ef4313eea13844b01e6a3010ba669488cd33724b98df771848d930c6a74 , build time : Tue, 14 Apr 2020 09:02:14 UTC
  
file-libs-5.38-1.ph3.x86_64.rpm | size : 368K , sha256 : 
8d5cc52016813b89921795e7460ae2ea1c295a13401acea8a5788b55ebb43756 , build time : Tue, 14 Apr 2020 09:02:14 UTC
  
file-5.38-1.ph3.x86_64.rpm | size : 36K , sha256 : 8875dbd6813e21b6935aa234ad4af3835240fdc89c3da4ab33038caacbe26ee6 , 
build time : Tue, 14 Apr 2020 09:02:14 UTC
  
file-debuginfo-5.38-1.ph3.x86_64.rpm | size : 308K , sha256 : 
9b1607bca5e37b5662ab7f781017d89b266bedce32b36f32ff2db77d3791bfa5 , build time : Tue, 14 Apr 2020 09:02:14 UTC
  
file-devel-5.38-1.ph3.x86_64.rpm | size : 16K , sha256 : 
c81d1ef4313eea13844b01e6a3010ba669488cd33724b98df771848d930c6a74 , build time : Tue, 14 Apr 2020 09:02:14 UTC
  
file-libs-5.38-1.ph3.x86_64.rpm | size : 368K , sha256 : 
8d5cc52016813b89921795e7460ae2ea1c295a13401acea8a5788b55ebb43756 , build time : Tue, 14 Apr 2020 09:02:14 UTC
  
file-5.38-1.ph3.x86_64.rpm | size : 36K , sha256 : 8875dbd6813e21b6935aa234ad4af3835240fdc89c3da4ab33038caacbe26ee6 , 
build time : Tue, 14 Apr 2020 09:02:14 UTC
  
file-debuginfo-5.38-1.ph3.x86_64.rpm | size : 308K , sha256 : 
9b1607bca5e37b5662ab7f781017d89b266bedce32b36f32ff2db77d3791bfa5 , build time : Tue, 14 Apr 2020 09:02:14 UTC
  
file-devel-5.38-1.ph3.x86_64.rpm | size : 16K , sha256 : 
c81d1ef4313eea13844b01e6a3010ba669488cd33724b98df771848d930c6a74 , build time : Tue, 14 Apr 2020 09:02:14 UTC
  
file-libs-5.38-1.ph3.x86_64.rpm | size : 368K , sha256 : 
8d5cc52016813b89921795e7460ae2ea1c295a13401acea8a5788b55ebb43756 , build time : Tue, 14 Apr 2020 09:02:14 UTC
  
file-5.38-1.ph3.x86_64.rpm | size : 36K , sha256 : 8875dbd6813e21b6935aa234ad4af3835240fdc89c3da4ab33038caacbe26ee6 , 
build time : Tue, 14 Apr 2020 09:02:14 UTC
  
file-debuginfo-5.38-1.ph3.x86_64.rpm | size : 308K , sha256 : 
9b1607bca5e37b5662ab7f781017d89b266bedce32b36f32ff2db77d3791bfa5 , build time : Tue, 14 Apr 2020 09:02:14 UTC
  
file-devel-5.38-1.ph3.x86_64.rpm | size : 16K , sha256 : 
c81d1ef4313eea13844b01e6a3010ba669488cd33724b98df771848d930c6a74 , build time : Tue, 14 Apr 2020 09:02:14 UTC
  
file-libs-5.38-1.ph3.x86_64.rpm | size : 368K , sha256 : 
8d5cc52016813b89921795e7460ae2ea1c295a13401acea8a5788b55ebb43756 , build time : Tue, 14 Apr 2020 09:02:14 UTC
  
file-5.38-1.ph3.x86_64.rpm | size : 36K , sha256 : 8875dbd6813e21b6935aa234ad4af3835240fdc89c3da4ab33038caacbe26ee6 , 
build time : Tue, 14 Apr 2020 09:02:14 UTC
  
file-debuginfo-5.38-1.ph3.x86_64.rpm | size : 308K , sha256 : 
9b1607bca5e37b5662ab7f781017d89b266bedce32b36f32ff2db77d3791bfa5 , build time : Tue, 14 Apr 2020 09:02:14 UTC
  
file-devel-5.38-1.ph3.x86_64.rpm | size : 16K , sha256 : 
c81d1ef4313eea13844b01e6a3010ba669488cd33724b98df771848d930c6a74 , build time : Tue, 14 Apr 2020 09:02:14 UTC
  
file-libs-5.38-1.ph3.x86_64.rpm | size : 368K , sha256 : 
8d5cc52016813b89921795e7460ae2ea1c295a13401acea8a5788b55ebb43756 , build time : Tue, 14 Apr 2020 09:02:14 UTC
  
file-5.38-1.ph3.x86_64.rpm | size : 36K , sha256 : 8875dbd6813e21b6935aa234ad4af3835240fdc89c3da4ab33038caacbe26ee6 , 
build time : Tue, 14 Apr 2020 09:02:14 UTC
  
file-debuginfo-5.38-1.ph3.x86_64.rpm | size : 308K , sha256 : 
9b1607bca5e37b5662ab7f781017d89b266bedce32b36f32ff2db77d3791bfa5 , build time : Tue, 14 Apr 2020 09:02:14 UTC
  
file-devel-5.38-1.ph3.x86_64.rpm | size : 16K , sha256 : 
c81d1ef4313eea13844b01e6a3010ba669488cd33724b98df771848d930c6a74 , build time : Tue, 14 Apr 2020 09:02:14 UTC
  
file-libs-5.38-1.ph3.x86_64.rpm | size : 368K , sha256 : 
8d5cc52016813b89921795e7460ae2ea1c295a13401acea8a5788b55ebb43756 , build time : Tue, 14 Apr 2020 09:02:14 UTC
  
file-5.38-1.ph3.x86_64.rpm | size : 36K , sha256 : 8875dbd6813e21b6935aa234ad4af3835240fdc89c3da4ab33038caacbe26ee6 , 
build time : Tue, 14 Apr 2020 09:02:14 UTC
  
file-debuginfo-5.38-1.ph3.x86_64.rpm | size : 308K , sha256 : 
9b1607bca5e37b5662ab7f781017d89b266bedce32b36f32ff2db77d3791bfa5 , build time : Tue, 14 Apr 2020 09:02:14 UTC
  
file-devel-5.38-1.ph3.x86_64.rpm | size : 16K , sha256 : 
c81d1ef4313eea13844b01e6a3010ba669488cd33724b98df771848d930c6a74 , build time : Tue, 14 Apr 2020 09:02:14 UTC
  
file-libs-5.38-1.ph3.x86_64.rpm | size : 368K , sha256 : 
8d5cc52016813b89921795e7460ae2ea1c295a13401acea8a5788b55ebb43756 , build time : Tue, 14 Apr 2020 09:02:14 UTC
  
file-5.38-1.ph3.x86_64.rpm | size : 36K , sha256 : 8875dbd6813e21b6935aa234ad4af3835240fdc89c3da4ab33038caacbe26ee6 , 
build time : Tue, 14 Apr 2020 09:02:14 UTC
  
file-debuginfo-5.38-1.ph3.x86_64.rpm | size : 308K , sha256 : 
9b1607bca5e37b5662ab7f781017d89b266bedce32b36f32ff2db77d3791bfa5 , build time : Tue, 14 Apr 2020 09:02:14 UTC
  
file-devel-5.38-1.ph3.x86_64.rpm | size : 16K , sha256 : 
c81d1ef4313eea13844b01e6a3010ba669488cd33724b98df771848d930c6a74 , build time : Tue, 14 Apr 2020 09:02:14 UTC
  
file-libs-5.38-1.ph3.x86_64.rpm | size : 368K , sha256 : 
8d5cc52016813b89921795e7460ae2ea1c295a13401acea8a5788b55ebb43756 , build time : Tue, 14 Apr 2020 09:02:14 UTC
  
PyYAML-3.13-5.ph3.x86_64.rpm | size : 208K , sha256 : 7f0e7d9bdb1636b7d1336ac47193e7056337a3ec350d305332d36f6ad6e7d828 ,
 build time : Tue, 14 Apr 2020 09:04:35 UTC
  
PyYAML-debuginfo-3.13-5.ph3.x86_64.rpm | size : 540K , sha256 : 
2c5ee1b4172432bfdb2548a45bacda3ead1f50f58a279ff3d1a5fa7b06c9a9d0 , build time : Tue, 14 Apr 2020 09:04:35 UTC
