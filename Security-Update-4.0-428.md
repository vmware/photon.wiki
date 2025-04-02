



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-4.0-0428
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2023-07-15
  
Affected Release: 4.0

## Details
  
Updates of ['telegraf', 'gnuplot'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
gnuplot - ['[CVE-2020-25969](https://nvd.nist.gov/vuln/detail/CVE-2020-25969)']

### Important
  
telegraf - ['[CVE-2022-46908](https://nvd.nist.gov/vuln/detail/CVE-2022-46908)', '[CVE-2019-3826](https://nvd.nist.gov/vuln/detail/CVE-2019-3826)']
  
gnuplot - ['[CVE-2020-25559](https://nvd.nist.gov/vuln/detail/CVE-2020-25559)']

### Moderate
  
telegraf - ['[CVE-2023-36191](https://nvd.nist.gov/vuln/detail/CVE-2023-36191)']
  
gnuplot - ['[CVE-2021-44917](https://nvd.nist.gov/vuln/detail/CVE-2021-44917)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
telegraf-1.27.1-1.ph4.x86_64.rpm | size : 40M , sha256 : 3aa4051bea896776d4c6c8f80ff2c58473a1ab3a319099f99a331242d0f2fbef , build time : Sat, 15 Jul 2023 02:57:29 UTC
  
gnuplot-5.4.6-1.ph4.x86_64.rpm | size : 896K , sha256 : 090d3ad336d0435855f0e94735f185b09157ff83bddf99010643ce3943dd22eb , build time : Sat, 15 Jul 2023 02:57:14 UTC
