



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2022-3.0-0456
  
Type            : Security
  
Severity        : ['Critical', 'Important']
  
Issue date      : 2022-09-21
  
Affected Release: 3.0

## Details
  
Updates of ['expat', 'systemd'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
systemd - ['[CVE-2022-2526](https://nvd.nist.gov/vuln/detail/CVE-2022-2526)']

### Important
  
expat - ['[CVE-2022-40674](https://nvd.nist.gov/vuln/detail/CVE-2022-40674)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['systemd'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
expat-2.2.9-10.ph3.x86_64.rpm | size : 36K , sha256 : 0cb967e13dc1bef86db90304c7b9327c000d9d16ba325c83ff24913db17e2a11 ,
 build time : Wed, 21 Sep 2022 03:28:53 UTC
  
expat-devel-2.2.9-10.ph3.x86_64.rpm | size : 24K , sha256 : 
e6ed1da655cb95452e014515b8ddc439d049759199f77f6de5a8f24ef67b5a85 , build time : Wed, 21 Sep 2022 03:28:53 UTC
  
expat-libs-2.2.9-10.ph3.x86_64.rpm | size : 84K , sha256 : 
62d5226dd292ff4bc0399c8d21ec85e9b8716bc27fbb331247333954566b7a5f , build time : Wed, 21 Sep 2022 03:28:53 UTC
  
systemd-239-44.ph3.x86_64.rpm | size : 6.6M , sha256 : ffa68e43625d3a66408b86529566b2dec8fb497df75d1df091a174fe6d07df02 
, build time : Wed, 21 Sep 2022 03:30:35 UTC
  
systemd-devel-239-44.ph3.x86_64.rpm | size : 296K , sha256 : 
d94247e692890b156f83759844f5e3b16b1f13ff8f60c10f5943d4f387e589ad , build time : Wed, 21 Sep 2022 03:30:35 UTC
  
systemd-lang-239-44.ph3.x86_64.rpm | size : 100K , sha256 : 
10be5fd32e7f7d60a03ca676fa7abf37b25e4b154d568d29dc822ba9cee90a41 , build time : Wed, 21 Sep 2022 03:30:35 UTC
