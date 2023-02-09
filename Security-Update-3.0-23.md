



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2019-3.0-0023
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2019-07-03
  
Affected Release: 3.0

## Details
  
Updates of ['falco', 'postgresql', 'sysdig', 'bzip2', 'go', 'wpa_supplicant'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
bzip2 - ['[CVE-2019-12900](https://nvd.nist.gov/vuln/detail/CVE-2019-12900)']

### Important
  
postgresql - ['[CVE-2019-10164](https://nvd.nist.gov/vuln/detail/CVE-2019-10164)']
  
go - ['[CVE-2018-16874](https://nvd.nist.gov/vuln/detail/CVE-2018-16874)', 
'[CVE-2018-16873](https://nvd.nist.gov/vuln/detail/CVE-2018-16873)']

### Moderate
  
falco - ['[CVE-2019-8339](https://nvd.nist.gov/vuln/detail/CVE-2019-8339)']
  
sysdig - ['[CVE-2019-8339](https://nvd.nist.gov/vuln/detail/CVE-2019-8339)']
  
go - ['[CVE-2019-9741](https://nvd.nist.gov/vuln/detail/CVE-2019-9741)']
  
wpa_supplicant - ['[CVE-2019-11555](https://nvd.nist.gov/vuln/detail/CVE-2019-11555)', 
'[CVE-2019-9494](https://nvd.nist.gov/vuln/detail/CVE-2019-9494)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
falco-0.15.1-1.0419052002.ph3.x86_64.rpm | size : 2.7M , sha256 : 
604ec56bc4c01b12560c95b7df7aa6c8d51bf34f4b65a952402c26849afc2047 , build time : Wed, 03 Jul 2019 04:34:09 UTC
  
falco-debuginfo-0.15.1-1.0419052002.ph3.x86_64.rpm | size : 20M , sha256 : 
107f440fec5a93d9ed2a25cd095b31c179841707c231290215ec13a970bf9bc0 , build time : Wed, 03 Jul 2019 04:34:09 UTC
  
postgresql-10.9-1.ph3.x86_64.rpm | size : 5.2M , sha256 : 
77fcd34040b885070ebaf414ab9b0f7a6c77e112336efb2e0b67e565f9344bff , build time : Wed, 03 Jul 2019 03:44:28 UTC
  
postgresql-debuginfo-10.9-1.ph3.x86_64.rpm | size : 29M , sha256 : 
f88b5a05ab2efaa84dd6193d3e972b10aa059c94774b258bf7db246b0416d71a , build time : Wed, 03 Jul 2019 03:44:28 UTC
  
postgresql-devel-10.9-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
d087f213aa30fa5f1a1fdbede4f43248c65fdbd8b8e43abc3b36ca105d0db65e , build time : Wed, 03 Jul 2019 03:44:28 UTC
  
postgresql-libs-10.9-1.ph3.x86_64.rpm | size : 1.1M , sha256 : 
46c8514789921861044efde203bd407d0787a599eccb312aaa856eaa50e18c4e , build time : Wed, 03 Jul 2019 03:44:28 UTC
  
sysdig-0.26.0-1.0419052002.ph3.x86_64.rpm | size : 4.0M , sha256 : 
5981057ed8603fb1630e99ccfef1d9e792db484bcff2a0818a76d2a52cad99bf , build time : Wed, 03 Jul 2019 04:20:07 UTC
  
sysdig-debuginfo-0.26.0-1.0419052002.ph3.x86_64.rpm | size : 38M , sha256 : 
90199f5c49a8453daaa68c3acf0f604f70bf7917035931afd435f7ef522d0dd7 , build time : Wed, 03 Jul 2019 04:20:07 UTC
  
bzip2-1.0.6-10.ph3.x86_64.rpm | size : 72K , sha256 : ce465f0ad51f7d467402034344e569cf10d12c64a69cffc9c0cc8d7c5d4e23b5 ,
 build time : Wed, 03 Jul 2019 03:39:50 UTC
  
bzip2-debuginfo-1.0.6-10.ph3.x86_64.rpm | size : 188K , sha256 : 
c12dbcb7ad4ad97dc3b28adec1409268c6c04d8bbfe0a3a2f29eb8a3dd945afc , build time : Wed, 03 Jul 2019 03:39:50 UTC
  
bzip2-devel-1.0.6-10.ph3.x86_64.rpm | size : 432K , sha256 : 
5c53016cbc5b6272e9636152e65e4755e7bb1e1231c378ce3343d7742879193b , build time : Wed, 03 Jul 2019 03:39:50 UTC
  
bzip2-libs-1.0.6-10.ph3.x86_64.rpm | size : 40K , sha256 : 
ef0dd37d6fd9b82d2d8f41ee967b70b57ca54aa6367e9d24d6c1899973f1a260 , build time : Wed, 03 Jul 2019 03:39:50 UTC
  
go-1.10.7-2.ph3.x86_64.rpm | size : 93M , sha256 : 2f9d75bbb3d53ad57afa9c5482be3d90954b3c5592d7cf870046fc69561d9b04 , 
build time : Wed, 03 Jul 2019 03:47:57 UTC
  
go-1.9.7-5.ph3.x86_64.rpm | size : 67M , sha256 : 2c40549db137665e1f49b96c8b407fc58de2b9d57ed7b95746e5a154766ed87f , 
build time : Wed, 03 Jul 2019 03:46:46 UTC
  
go-debuginfo-1.10.7-2.ph3.x86_64.rpm | size : 16M , sha256 : 
d52b7e3c92b37b4304666fe951af5c674d296c35b6d4ac15a72fbb76e2b332fb , build time : Wed, 03 Jul 2019 03:47:57 UTC
  
go-debuginfo-1.9.7-5.ph3.x86_64.rpm | size : 11M , sha256 : 
5a1569cf94e33916ab2bc33a0520ef66ad8f2e1968a1f66b152d112a6c219f4a , build time : Wed, 03 Jul 2019 03:46:46 UTC
  
go-1.10.7-2.ph3.x86_64.rpm | size : 93M , sha256 : 2f9d75bbb3d53ad57afa9c5482be3d90954b3c5592d7cf870046fc69561d9b04 , 
build time : Wed, 03 Jul 2019 03:47:57 UTC
  
go-1.9.7-5.ph3.x86_64.rpm | size : 67M , sha256 : 2c40549db137665e1f49b96c8b407fc58de2b9d57ed7b95746e5a154766ed87f , 
build time : Wed, 03 Jul 2019 03:46:46 UTC
  
go-debuginfo-1.10.7-2.ph3.x86_64.rpm | size : 16M , sha256 : 
d52b7e3c92b37b4304666fe951af5c674d296c35b6d4ac15a72fbb76e2b332fb , build time : Wed, 03 Jul 2019 03:47:57 UTC
  
go-debuginfo-1.9.7-5.ph3.x86_64.rpm | size : 11M , sha256 : 
5a1569cf94e33916ab2bc33a0520ef66ad8f2e1968a1f66b152d112a6c219f4a , build time : Wed, 03 Jul 2019 03:46:46 UTC
  
go-1.10.7-2.ph3.x86_64.rpm | size : 93M , sha256 : 2f9d75bbb3d53ad57afa9c5482be3d90954b3c5592d7cf870046fc69561d9b04 , 
build time : Wed, 03 Jul 2019 03:47:57 UTC
  
go-1.9.7-5.ph3.x86_64.rpm | size : 67M , sha256 : 2c40549db137665e1f49b96c8b407fc58de2b9d57ed7b95746e5a154766ed87f , 
build time : Wed, 03 Jul 2019 03:46:46 UTC
  
go-debuginfo-1.10.7-2.ph3.x86_64.rpm | size : 16M , sha256 : 
d52b7e3c92b37b4304666fe951af5c674d296c35b6d4ac15a72fbb76e2b332fb , build time : Wed, 03 Jul 2019 03:47:57 UTC
  
go-debuginfo-1.9.7-5.ph3.x86_64.rpm | size : 11M , sha256 : 
5a1569cf94e33916ab2bc33a0520ef66ad8f2e1968a1f66b152d112a6c219f4a , build time : Wed, 03 Jul 2019 03:46:46 UTC
  
go-1.10.7-2.ph3.x86_64.rpm | size : 93M , sha256 : 2f9d75bbb3d53ad57afa9c5482be3d90954b3c5592d7cf870046fc69561d9b04 , 
build time : Wed, 03 Jul 2019 03:47:57 UTC
  
go-1.9.7-5.ph3.x86_64.rpm | size : 67M , sha256 : 2c40549db137665e1f49b96c8b407fc58de2b9d57ed7b95746e5a154766ed87f , 
build time : Wed, 03 Jul 2019 03:46:46 UTC
  
go-debuginfo-1.10.7-2.ph3.x86_64.rpm | size : 16M , sha256 : 
d52b7e3c92b37b4304666fe951af5c674d296c35b6d4ac15a72fbb76e2b332fb , build time : Wed, 03 Jul 2019 03:47:57 UTC
  
go-debuginfo-1.9.7-5.ph3.x86_64.rpm | size : 11M , sha256 : 
5a1569cf94e33916ab2bc33a0520ef66ad8f2e1968a1f66b152d112a6c219f4a , build time : Wed, 03 Jul 2019 03:46:46 UTC
  
go-1.10.7-2.ph3.x86_64.rpm | size : 93M , sha256 : 2f9d75bbb3d53ad57afa9c5482be3d90954b3c5592d7cf870046fc69561d9b04 , 
build time : Wed, 03 Jul 2019 03:47:57 UTC
  
go-1.9.7-5.ph3.x86_64.rpm | size : 67M , sha256 : 2c40549db137665e1f49b96c8b407fc58de2b9d57ed7b95746e5a154766ed87f , 
build time : Wed, 03 Jul 2019 03:46:46 UTC
  
go-debuginfo-1.10.7-2.ph3.x86_64.rpm | size : 16M , sha256 : 
d52b7e3c92b37b4304666fe951af5c674d296c35b6d4ac15a72fbb76e2b332fb , build time : Wed, 03 Jul 2019 03:47:57 UTC
  
go-debuginfo-1.9.7-5.ph3.x86_64.rpm | size : 11M , sha256 : 
5a1569cf94e33916ab2bc33a0520ef66ad8f2e1968a1f66b152d112a6c219f4a , build time : Wed, 03 Jul 2019 03:46:46 UTC
  
go-1.10.7-2.ph3.x86_64.rpm | size : 93M , sha256 : 2f9d75bbb3d53ad57afa9c5482be3d90954b3c5592d7cf870046fc69561d9b04 , 
build time : Wed, 03 Jul 2019 03:47:57 UTC
  
go-1.9.7-5.ph3.x86_64.rpm | size : 67M , sha256 : 2c40549db137665e1f49b96c8b407fc58de2b9d57ed7b95746e5a154766ed87f , 
build time : Wed, 03 Jul 2019 03:46:46 UTC
  
go-debuginfo-1.10.7-2.ph3.x86_64.rpm | size : 16M , sha256 : 
d52b7e3c92b37b4304666fe951af5c674d296c35b6d4ac15a72fbb76e2b332fb , build time : Wed, 03 Jul 2019 03:47:57 UTC
  
go-debuginfo-1.9.7-5.ph3.x86_64.rpm | size : 11M , sha256 : 
5a1569cf94e33916ab2bc33a0520ef66ad8f2e1968a1f66b152d112a6c219f4a , build time : Wed, 03 Jul 2019 03:46:46 UTC
  
wpa_supplicant-2.7-4.ph3.x86_64.rpm | size : 456K , sha256 : 
a7442a42f5144eb942798ec6f04a329ef960115ec8ef4e30fe7f95cc9bcabf21 , build time : Wed, 03 Jul 2019 03:41:26 UTC
  
wpa_supplicant-debuginfo-2.7-4.ph3.x86_64.rpm | size : 2.3M , sha256 : 
c888f12f86534607f69cb2668e50118e48a960f3d97c47240084cefe4f07e5e9 , build time : Wed, 03 Jul 2019 03:41:26 UTC
  
wpa_supplicant-2.7-4.ph3.x86_64.rpm | size : 456K , sha256 : 
a7442a42f5144eb942798ec6f04a329ef960115ec8ef4e30fe7f95cc9bcabf21 , build time : Wed, 03 Jul 2019 03:41:26 UTC
  
wpa_supplicant-debuginfo-2.7-4.ph3.x86_64.rpm | size : 2.3M , sha256 : 
c888f12f86534607f69cb2668e50118e48a960f3d97c47240084cefe4f07e5e9 , build time : Wed, 03 Jul 2019 03:41:26 UTC
