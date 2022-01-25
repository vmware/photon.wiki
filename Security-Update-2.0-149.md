



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2019-0149
  
Type            : Security
  
Severity        : ['Critical', 'Important']
  
Issue date      : 2019-04-05
  
Affected Release: 2.0

## Details
  
Updates of ['gnupg', 'libseccomp', 'kibana', 'libssh2'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
libseccomp - ['[CVE-2019-9893](https://nvd.nist.gov/vuln/detail/CVE-2019-9893)']
  
kibana - ['[CVE-2019-7609](https://nvd.nist.gov/vuln/detail/CVE-2019-7609)']
  
libssh2 - ['[CVE-2019-3860](https://nvd.nist.gov/vuln/detail/CVE-2019-3860)', 
'[CVE-2019-3859](https://nvd.nist.gov/vuln/detail/CVE-2019-3859)', 
'[CVE-2019-3861](https://nvd.nist.gov/vuln/detail/CVE-2019-3861)', 
'[CVE-2019-3858](https://nvd.nist.gov/vuln/detail/CVE-2019-3858)', 
'[CVE-2019-3862](https://nvd.nist.gov/vuln/detail/CVE-2019-3862)']

### Important
  
gnupg - ['[CVE-2018-1000858](https://nvd.nist.gov/vuln/detail/CVE-2018-1000858)']
  
libssh2 - ['[CVE-2019-3856](https://nvd.nist.gov/vuln/detail/CVE-2019-3856)', 
'[CVE-2019-3863](https://nvd.nist.gov/vuln/detail/CVE-2019-3863)', 
'[CVE-2019-3857](https://nvd.nist.gov/vuln/detail/CVE-2019-3857)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
gnupg-debuginfo-2.2.15-1.ph2.x86_64.rpm | size : 8.1M , sha256 : 
b25d0331767373f793368929253d4dca91603dcf7a1ad1920d8e6ca2139c4463 , build time : Fri, 05 Apr 2019 03:27:01 UTC
  
gnupg-2.2.15-1.ph2.x86_64.rpm | size : 4.1M , sha256 : d8e7f7d62750b55d23bf912f4b9e3ad40d0b009ef8ebec6a2a8e53ce1cbd49ff 
, build time : Fri, 05 Apr 2019 03:27:01 UTC
  
libseccomp-2.4.0-1.ph2.x86_64.rpm | size : 144K , sha256 : 
276efd3dfb06b8fc040dcec0c9abc1c2beeada13ae49c72364be54b63e0f5828 , build time : Fri, 05 Apr 2019 03:24:34 UTC
  
libseccomp-debuginfo-2.4.0-1.ph2.x86_64.rpm | size : 212K , sha256 : 
9d3c2c87a3f45a2b061d3aa0df6c4b60c6f7bac3761422f7f63cc38a00cb60a1 , build time : Fri, 05 Apr 2019 03:24:34 UTC
  
libseccomp-devel-2.4.0-1.ph2.x86_64.rpm | size : 108K , sha256 : 
f7314256a17494e2683062297b74d8b6d8a143be3b1664c8a2d3b4b43f393b68 , build time : Fri, 05 Apr 2019 03:24:34 UTC
  
kibana-6.4.3-2.ph2.x86_64.rpm | size : 59M , sha256 : e40658ce16a03ecdb4be25bd0737b3a749d2aee772edddaa841487f59d705a5c ,
 build time : Fri, 05 Apr 2019 04:20:11 UTC
  
libssh2-debuginfo-1.8.2-1.ph2.x86_64.rpm | size : 428K , sha256 : 
0e3994ad4c27855e5854727b94fe2a5516a1e2eb62de6c4ba777e77462f1e521 , build time : Fri, 05 Apr 2019 03:25:03 UTC
  
libssh2-1.8.2-1.ph2.x86_64.rpm | size : 92K , sha256 : 62b84b2d1af6e0d93bc116053cef209d8ebf7c6ca5b4365bf149349e405e6608 
, build time : Fri, 05 Apr 2019 03:25:03 UTC
  
libssh2-devel-1.8.2-1.ph2.x86_64.rpm | size : 132K , sha256 : 
3cb97b79ae1f69981a503ff98e2ea5b4e95c0b683e095e5094127056a7e4c1ee , build time : Fri, 05 Apr 2019 03:25:03 UTC
  
libssh2-debuginfo-1.8.2-1.ph2.x86_64.rpm | size : 428K , sha256 : 
0e3994ad4c27855e5854727b94fe2a5516a1e2eb62de6c4ba777e77462f1e521 , build time : Fri, 05 Apr 2019 03:25:03 UTC
  
libssh2-1.8.2-1.ph2.x86_64.rpm | size : 92K , sha256 : 62b84b2d1af6e0d93bc116053cef209d8ebf7c6ca5b4365bf149349e405e6608 
, build time : Fri, 05 Apr 2019 03:25:03 UTC
  
libssh2-devel-1.8.2-1.ph2.x86_64.rpm | size : 132K , sha256 : 
3cb97b79ae1f69981a503ff98e2ea5b4e95c0b683e095e5094127056a7e4c1ee , build time : Fri, 05 Apr 2019 03:25:03 UTC
