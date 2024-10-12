



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-3.0-0649
  
Type            : Security
  
Severity        : ['Important', 'Moderate', 'Low']
  
Issue date      : 2023-09-14
  
Affected Release: 3.0

## Details
  
Updates of ['mozjs60', 'c-ares'] packages of Photon OS have been released.
## Affected Packages

### Important
  
mozjs60 - ['[CVE-2020-15656](https://nvd.nist.gov/vuln/detail/CVE-2020-15656)', '[CVE-2021-29984](https://nvd.nist.gov/vuln/detail/CVE-2021-29984)', '[CVE-2019-17026](https://nvd.nist.gov/vuln/detail/CVE-2019-17026)']
  
c-ares - ['[CVE-2023-32067](https://nvd.nist.gov/vuln/detail/CVE-2023-32067)']

### Moderate
  
c-ares - ['[CVE-2023-31147](https://nvd.nist.gov/vuln/detail/CVE-2023-31147)', '[CVE-2023-31130](https://nvd.nist.gov/vuln/detail/CVE-2023-31130)']

### Low
  
c-ares - ['[CVE-2023-31124](https://nvd.nist.gov/vuln/detail/CVE-2023-31124)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
mozjs60-60.9.0-3.ph3.x86_64.rpm | size : 19M , sha256 : fa22662b7fd000036da5e0b01eb8c760db8b6707088e339f792080ed78dd753a , build time : Thu, 14 Sep 2023 02:22:13 UTC
  
mozjs60-devel-60.9.0-3.ph3.x86_64.rpm | size : 1.4M , sha256 : d5056f9499e353b72fc7d1613e7d2df96e1d178cd28233de844ef1ca05d03045 , build time : Thu, 14 Sep 2023 02:22:13 UTC
  
c-ares-1.19.1-1.ph3.x86_64.rpm | size : 56K , sha256 : 68b63bbefea1414abecf239891d4a5acbec26fd8968b35394c3a8ff696987fcb , build time : Thu, 14 Sep 2023 02:22:02 UTC
  
c-ares-devel-1.19.1-1.ph3.x86_64.rpm | size : 164K , sha256 : 92a191332dc709b3e1f5b8276f7c6f3f9107955c1c01c202d50269948ca28491 , build time : Thu, 14 Sep 2023 02:22:02 UTC
