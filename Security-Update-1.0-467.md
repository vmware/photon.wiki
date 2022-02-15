



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2022-0467
  
Type            : Security
  
Severity        : ['Critical', 'Moderate']
  
Issue date      : 2022-02-04
  
Affected Release: 1.0

## Details
  
Updates of ['mysql', 'expat'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
expat - ['[CVE-2022-23990](https://nvd.nist.gov/vuln/detail/CVE-2022-23990)']

### Moderate
  
mysql - ['[CVE-2022-21367](https://nvd.nist.gov/vuln/detail/CVE-2022-21367)', 
'[CVE-2022-21270](https://nvd.nist.gov/vuln/detail/CVE-2022-21270)', 
'[CVE-2022-21344](https://nvd.nist.gov/vuln/detail/CVE-2022-21344)', 
'[CVE-2022-21303](https://nvd.nist.gov/vuln/detail/CVE-2022-21303)', 
'[CVE-2022-21304](https://nvd.nist.gov/vuln/detail/CVE-2022-21304)', 
'[CVE-2022-21245](https://nvd.nist.gov/vuln/detail/CVE-2022-21245)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
mysql-devel-5.7.37-1.ph1.x86_64.rpm | size : 1.7M , sha256 : 
3fb5b64a062c68b82aa26626e64c0c54bf9d17d2988a20a1f91c7fb8e370c34f , build time : Fri, 04 Feb 2022 03:10:31 UTC
  
mysql-5.7.37-1.ph1.x86_64.rpm | size : 47M , sha256 : d9b58104118f633805bec3b6013af3b95a9d93b01e184d74a6331bca285c0afa ,
 build time : Fri, 04 Feb 2022 03:10:31 UTC
  
expat-2.2.9-5.ph1.x86_64.rpm | size : 116K , sha256 : 94354bd07edf220f61d6638f319de0a67d8c78ab5f17cba98cac4c0df8fab184 ,
 build time : Fri, 04 Feb 2022 02:56:19 UTC
