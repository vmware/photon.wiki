



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-0321
  
Type            : Security
  
Severity        : ['Critical', 'Moderate']
  
Issue date      : 2021-02-19
  
Affected Release: 2.0

## Details
  
Updates of ['binutils', 'PyYAML'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
PyYAML - ['[CVE-2020-14343](https://nvd.nist.gov/vuln/detail/CVE-2020-14343)']

### Moderate
  
binutils - ['[CVE-2020-35493](https://nvd.nist.gov/vuln/detail/CVE-2020-35493)', 
'[CVE-2020-35495](https://nvd.nist.gov/vuln/detail/CVE-2020-35495)', 
'[CVE-2020-35496](https://nvd.nist.gov/vuln/detail/CVE-2020-35496)', 
'[CVE-2020-35494](https://nvd.nist.gov/vuln/detail/CVE-2020-35494)', 
'[CVE-2020-35507](https://nvd.nist.gov/vuln/detail/CVE-2020-35507)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
binutils-2.32-3.ph2.x86_64.rpm | size : 8.5M , sha256 : 63fe8765302acb1073e3349db216f06a0362e78a50d22797beab935d2415ad8a
 , build time : Fri, 26 Feb 2021 02:50:07 UTC
  
binutils-devel-2.32-3.ph2.x86_64.rpm | size : 936K , sha256 : 
7d59ec38f7a8d50997e14c64eb9d3da536b5df43db69d84fdf61bcd1e5aeaece , build time : Fri, 26 Feb 2021 02:50:07 UTC
  
PyYAML-3.12-7.ph2.x86_64.rpm | size : 200K , sha256 : bef482d694bb4bd81b8f7511cd5b8414f555345ae80d08bb2a3ebf5ef23f627c ,
 build time : Fri, 26 Feb 2021 02:59:30 UTC
  
python3-PyYAML-3.12-7.ph2.x86_64.rpm | size : 192K , sha256 : 
4911f8ad6e523836d145c49e83a1fbc450c3aa3817ae5745089a8741adbd13e4 , build time : Fri, 26 Feb 2021 02:59:30 UTC
