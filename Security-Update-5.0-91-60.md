



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-5.0-91-0060
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2023-07-29
  
Affected Release: 5.0-91

## Details
  
Updates of ['gdb', 'xinetd'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
gdb - ['[CVE-2022-37434](https://nvd.nist.gov/vuln/detail/CVE-2022-37434)']

### Important
  
gdb - ['[CVE-2023-25584](https://nvd.nist.gov/vuln/detail/CVE-2023-25584)', '[CVE-2023-1579](https://nvd.nist.gov/vuln/detail/CVE-2023-1579)', '[CVE-2021-3530](https://nvd.nist.gov/vuln/detail/CVE-2021-3530)']
  
xinetd - ['[CVE-2013-4342](https://nvd.nist.gov/vuln/detail/CVE-2013-4342)']

### Moderate
  
gdb - ['[CVE-2022-4285](https://nvd.nist.gov/vuln/detail/CVE-2022-4285)', '[CVE-2020-16599](https://nvd.nist.gov/vuln/detail/CVE-2020-16599)', '[CVE-2022-38533](https://nvd.nist.gov/vuln/detail/CVE-2022-38533)', '[CVE-2023-25585](https://nvd.nist.gov/vuln/detail/CVE-2023-25585)', '[CVE-2023-25586](https://nvd.nist.gov/vuln/detail/CVE-2023-25586)', '[CVE-2023-1972](https://nvd.nist.gov/vuln/detail/CVE-2023-1972)', '[CVE-2023-25588](https://nvd.nist.gov/vuln/detail/CVE-2023-25588)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
gdb-13.2-1.ph5.x86_64.rpm | size : 4.9M , sha256 : 279463d7f72ce89a322410cadb33e86009f7f19fbd5ad2d1d97758d08c502b40 , build time : Sat, 29 Jul 2023 02:59:33 UTC
  
gdb-minimal-13.2-1.ph5.x86_64.rpm | size : 3.5M , sha256 : 6f9a128f6f092f405e519aa5fdbcfdf42a04421fafe6c21cc73a0107122884fc , build time : Sat, 29 Jul 2023 02:59:33 UTC
  
xinetd-2.3.15-11.ph5.x86_64.rpm | size : 112K , sha256 : 69cba240fcd68be97a6db8f16ec1db5f41618a2a722a946e70fadaeb00f3bcfc , build time : Sat, 29 Jul 2023 02:59:40 UTC
