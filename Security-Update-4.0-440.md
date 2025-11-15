



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-4.0-0440
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2023-07-29
  
Affected Release: 4.0

## Details
  
Updates of ['openssh', 'gdb'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
openssh - ['[CVE-2023-38408](https://nvd.nist.gov/vuln/detail/CVE-2023-38408)']

### Important
  
gdb - ['[CVE-2021-45078](https://nvd.nist.gov/vuln/detail/CVE-2021-45078)', '[CVE-2023-25584](https://nvd.nist.gov/vuln/detail/CVE-2023-25584)', '[CVE-2023-1579](https://nvd.nist.gov/vuln/detail/CVE-2023-1579)', '[CVE-2021-3549](https://nvd.nist.gov/vuln/detail/CVE-2021-3549)']

### Moderate
  
gdb - ['[CVE-2023-25588](https://nvd.nist.gov/vuln/detail/CVE-2023-25588)', '[CVE-2020-16599](https://nvd.nist.gov/vuln/detail/CVE-2020-16599)', '[CVE-2022-38533](https://nvd.nist.gov/vuln/detail/CVE-2022-38533)', '[CVE-2019-9076](https://nvd.nist.gov/vuln/detail/CVE-2019-9076)', '[CVE-2021-46195](https://nvd.nist.gov/vuln/detail/CVE-2021-46195)', '[CVE-2022-4285](https://nvd.nist.gov/vuln/detail/CVE-2022-4285)', '[CVE-2023-25585](https://nvd.nist.gov/vuln/detail/CVE-2023-25585)', '[CVE-2018-9996](https://nvd.nist.gov/vuln/detail/CVE-2018-9996)', '[CVE-2023-25586](https://nvd.nist.gov/vuln/detail/CVE-2023-25586)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
openssh-8.9p1-1.ph4.x86_64.rpm | size : 12K , sha256 : e7ef0fcd0e09c44298251f81ae47a418cd1ae52a43e7d536a88378eece010ad8 , build time : Sat, 29 Jul 2023 04:07:13 UTC
  
openssh-clients-8.9p1-1.ph4.x86_64.rpm | size : 888K , sha256 : a710200344452fb5527f7d0349dd3cba2805d07c11dfcd33a1a671090bbd424e , build time : Sat, 29 Jul 2023 04:07:13 UTC
  
openssh-server-8.9p1-1.ph4.x86_64.rpm | size : 476K , sha256 : 1f2877a2e32290631907d808080366ba36860b7cfcfea5c06052b9a6b1c9a3a1 , build time : Sat, 29 Jul 2023 04:07:13 UTC
  
gdb-13.2-1.ph4.x86_64.rpm | size : 4.9M , sha256 : 873f89ca8c4a2017502a6b2d65606020afa03fbf91e7b22e64d5d1d629d73634 , build time : Sat, 29 Jul 2023 04:07:07 UTC
