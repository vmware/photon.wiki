



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2019-0167
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2019-06-28
  
Affected Release: 2.0

## Details
  
Updates of ['sysdig', 'go', 'zsh', 'postgresql', 'binutils'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
zsh - ['[CVE-2017-18206](https://nvd.nist.gov/vuln/detail/CVE-2017-18206)']

### Important
  
go - ['[CVE-2018-16874](https://nvd.nist.gov/vuln/detail/CVE-2018-16874)', 
'[CVE-2018-17846](https://nvd.nist.gov/vuln/detail/CVE-2018-17846)', 
'[CVE-2018-16875](https://nvd.nist.gov/vuln/detail/CVE-2018-16875)', 
'[CVE-2018-16873](https://nvd.nist.gov/vuln/detail/CVE-2018-16873)', 
'[CVE-2018-17143](https://nvd.nist.gov/vuln/detail/CVE-2018-17143)']
  
postgresql - ['[CVE-2019-10164](https://nvd.nist.gov/vuln/detail/CVE-2019-10164)']

### Moderate
  
sysdig - ['[CVE-2019-8339](https://nvd.nist.gov/vuln/detail/CVE-2019-8339)']
  
binutils - ['[CVE-2018-20651](https://nvd.nist.gov/vuln/detail/CVE-2018-20651)', 
'[CVE-2018-20623](https://nvd.nist.gov/vuln/detail/CVE-2018-20623)', 
'[CVE-2018-17358](https://nvd.nist.gov/vuln/detail/CVE-2018-17358)', 
'[CVE-2018-17359](https://nvd.nist.gov/vuln/detail/CVE-2018-17359)', 
'[CVE-2018-17360](https://nvd.nist.gov/vuln/detail/CVE-2018-17360)', 
'[CVE-2019-9074](https://nvd.nist.gov/vuln/detail/CVE-2019-9074)', 
'[CVE-2018-20671](https://nvd.nist.gov/vuln/detail/CVE-2018-20671)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
sysdig-0.26.0-1.0409182001.ph2.x86_64.rpm | size : 3.8M , sha256 : 
557562a99f7835321f6da66f012c2bbea3f03cec388c703d6f034b2f7077afb7 , build time : Thu, 27 Jun 2019 19:24:49 UTC
  
go-1.9.4-4.ph2.x86_64.rpm | size : 66M , sha256 : 2bc4d9298bf1ecc9fcbbe29c6d40f6133bc4578b2ad894a066d8c0da254eaa1e , 
build time : Thu, 27 Jun 2019 19:17:45 UTC
  
zsh-5.3.1-10.ph2.x86_64.rpm | size : 3.0M , sha256 : 32435c2dd0de914bdce10341cd203916e80ab5c7281b5fbc091a10a914daff2c , 
build time : Thu, 27 Jun 2019 19:17:42 UTC
  
zsh-html-5.3.1-10.ph2.x86_64.rpm | size : 580K , sha256 : 
30f8cd001c619374a63a81c7b6810314413b613532ed146183e6e1bc44cb01d0 , build time : Thu, 27 Jun 2019 19:17:42 UTC
  
postgresql-9.6.14-1.ph2.x86_64.rpm | size : 5.8M , sha256 : 
67b1deace03df020d4df8b82e216f77e6d8547af608915ea971a6c8ecae38e01 , build time : Thu, 27 Jun 2019 19:16:39 UTC
  
postgresql-libs-9.6.14-1.ph2.x86_64.rpm | size : 1.2M , sha256 : 
26f33492281c756ef26ac64b2415b9c2abd5f4a71f925503b2a8812907346579 , build time : Thu, 27 Jun 2019 19:16:39 UTC
  
postgresql-devel-9.6.14-1.ph2.x86_64.rpm | size : 1.2M , sha256 : 
4e25daaccf76c6bf70dffd1df3c06d83ba932ab900223aca32ca253208783c99 , build time : Thu, 27 Jun 2019 19:16:39 UTC
  
binutils-2.31-6.ph2.x86_64.rpm | size : 8.5M , sha256 : 37586a32eb2bbfc0a352ad0cc017fc01d66d405632f9fdac686b01cb0def29c4
 , build time : Thu, 27 Jun 2019 19:01:16 UTC
  
binutils-devel-2.31-6.ph2.x86_64.rpm | size : 960K , sha256 : 
25b67d0b7d54db35c373f4fa7440acedeb78b7084c5850009acd6872f900fd3f , build time : Thu, 27 Jun 2019 19:01:16 UTC
