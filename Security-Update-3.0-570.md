



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-3.0-0570
  
Type            : Security
  
Severity        : ['Critical', 'Moderate']
  
Issue date      : 2023-04-25
  
Affected Release: 3.0

## Details
  
Updates of ['redis', 'bluez'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
bluez - ['[CVE-2021-43400](https://nvd.nist.gov/vuln/detail/CVE-2021-43400)']

### Moderate
  
redis - ['[CVE-2023-28856](https://nvd.nist.gov/vuln/detail/CVE-2023-28856)']
  
bluez - ['[CVE-2022-3637](https://nvd.nist.gov/vuln/detail/CVE-2022-3637)', '[CVE-2022-3563](https://nvd.nist.gov/vuln/detail/CVE-2022-3563)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
redis-6.2.7-5.ph3.x86_64.rpm | size : 1.8M , sha256 : 00f08e082cba49f5b6c6502d94a9f07a526e5b644860ccdca2bb6896fb1cd77e , build time : Mon, 24 Apr 2023 19:44:46 UTC
  
bluez-5.65-1.ph3.x86_64.rpm | size : 2.5M , sha256 : 78ea95fbdba66abbb9c096928988cb783a0fdf43a6ce17f02e14f46193cb0b07 , build time : Mon, 24 Apr 2023 19:44:30 UTC
  
bluez-devel-5.65-1.ph3.x86_64.rpm | size : 40K , sha256 : ed254889008e9bceec3d8757b3e9dfac84554e37e9486909272c2c1fd945bbe1 , build time : Mon, 24 Apr 2023 19:44:30 UTC
  
bluez-tools-0.2.0.20140808-2.ph3.x86_64.rpm | size : 348K , sha256 : 992a1900a33d049e0cc3beed0b1c35221062e9c9a02c7c1d3e2b0e49c63d9aa2 , build time : Mon, 24 Apr 2023 19:45:05 UTC
