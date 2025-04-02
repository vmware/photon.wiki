



# Moderate Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-3.0-0716
  
Type            : Security
  
Severity        : ['Moderate', 'Low']
  
Issue date      : 2024-01-21
  
Affected Release: 3.0

## Details
  
Updates of ['mysql', 'nss'] packages of Photon OS have been released.
## Affected Packages

### Moderate
  
mysql - ['[CVE-2024-20961](https://nvd.nist.gov/vuln/detail/CVE-2024-20961)', '[CVE-2024-20982](https://nvd.nist.gov/vuln/detail/CVE-2024-20982)', '[CVE-2024-20985](https://nvd.nist.gov/vuln/detail/CVE-2024-20985)', '[CVE-2024-20978](https://nvd.nist.gov/vuln/detail/CVE-2024-20978)', '[CVE-2024-20964](https://nvd.nist.gov/vuln/detail/CVE-2024-20964)', '[CVE-2024-20974](https://nvd.nist.gov/vuln/detail/CVE-2024-20974)', '[CVE-2024-20960](https://nvd.nist.gov/vuln/detail/CVE-2024-20960)', '[CVE-2024-20981](https://nvd.nist.gov/vuln/detail/CVE-2024-20981)', '[CVE-2024-20965](https://nvd.nist.gov/vuln/detail/CVE-2024-20965)', '[CVE-2024-20967](https://nvd.nist.gov/vuln/detail/CVE-2024-20967)', '[CVE-2024-20962](https://nvd.nist.gov/vuln/detail/CVE-2024-20962)', '[CVE-2024-20971](https://nvd.nist.gov/vuln/detail/CVE-2024-20971)', '[CVE-2024-20963](https://nvd.nist.gov/vuln/detail/CVE-2024-20963)', '[CVE-2024-20969](https://nvd.nist.gov/vuln/detail/CVE-2024-20969)', '[CVE-2024-20970](https://nvd.nist.gov/vuln/detail/CVE-2024-20970)', '[CVE-2024-20973](https://nvd.nist.gov/vuln/detail/CVE-2024-20973)', '[CVE-2024-20972](https://nvd.nist.gov/vuln/detail/CVE-2024-20972)', '[CVE-2024-20977](https://nvd.nist.gov/vuln/detail/CVE-2024-20977)', '[CVE-2024-20976](https://nvd.nist.gov/vuln/detail/CVE-2024-20976)', '[CVE-2024-20966](https://nvd.nist.gov/vuln/detail/CVE-2024-20966)']
  
nss - ['[CVE-2023-4421](https://nvd.nist.gov/vuln/detail/CVE-2023-4421)']

### Low
  
mysql - ['[CVE-2024-20984](https://nvd.nist.gov/vuln/detail/CVE-2024-20984)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
mysql-8.0.36-1.ph3.x86_64.rpm | size : 80M , sha256 : cbc7b73134461bdad1c134a0ef21e44b0553a1d358b684641bce83a5000d3fb3 , build time : Sun, 21 Jan 2024 02:39:25 UTC
  
mysql-devel-8.0.36-1.ph3.x86_64.rpm | size : 2.3M , sha256 : ca82d9637f7cd7f873a9fa3380f0b44db60d612ea6e840e7303c63fabe8e1680 , build time : Sun, 21 Jan 2024 02:39:25 UTC
  
mysql-icu-data-files-8.0.36-1.ph3.x86_64.rpm | size : 12K , sha256 : 8a9f412699bdc40aa035cc31221d452865dcdf0ea11141cc704b2074305137df , build time : Sun, 21 Jan 2024 02:39:25 UTC
  
nss-3.44-13.ph3.x86_64.rpm | size : 920K , sha256 : 868b34c550ebc5bf24fa7e89ce710ed1a02c16ee64db2118ddfac66909635706 , build time : Sun, 21 Jan 2024 02:22:06 UTC
  
nss-devel-3.44-13.ph3.x86_64.rpm | size : 504K , sha256 : 48aad7d99ad709123b3047f08f74ab701421638194404e609ab7c96bf57d0da9 , build time : Sun, 21 Jan 2024 02:22:06 UTC
  
nss-libs-3.44-13.ph3.x86_64.rpm | size : 912K , sha256 : 6efba3b5b524f5018839d836d0cf946eb3c3b6eca73d45186337a35f79376d24 , build time : Sun, 21 Jan 2024 02:22:06 UTC
