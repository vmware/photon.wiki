



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2025-4.0-0891
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate', 'Low']
  
Issue date      : 2025-10-21
  
Affected Release: 4.0

## Details
  
Updates of ['krb5', 'redis'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
redis - ['[CVE-2025-49844](https://nvd.nist.gov/vuln/detail/CVE-2025-49844)', '[CVE-2025-27151](https://nvd.nist.gov/vuln/detail/CVE-2025-27151)']

### Important
  
krb5 - ['[BDSA-2025-0719](https://nvd.nist.gov/vuln/detail/BDSA-2025-0719)', '[CVE-2025-24528](https://nvd.nist.gov/vuln/detail/CVE-2025-24528)']
  
redis - ['[CVE-2025-32023](https://nvd.nist.gov/vuln/detail/CVE-2025-32023)', '[CVE-2025-46819](https://nvd.nist.gov/vuln/detail/CVE-2025-46819)', '[CVE-2025-48367](https://nvd.nist.gov/vuln/detail/CVE-2025-48367)', '[CVE-2025-46817](https://nvd.nist.gov/vuln/detail/CVE-2025-46817)', '[CVE-2025-46818](https://nvd.nist.gov/vuln/detail/CVE-2025-46818)', '[CVE-2025-21605](https://nvd.nist.gov/vuln/detail/CVE-2025-21605)']

### Moderate
  
redis - ['[CVE-2024-51741](https://nvd.nist.gov/vuln/detail/CVE-2024-51741)']

### Low
  
redis - ['[CVE-2025-46686](https://nvd.nist.gov/vuln/detail/CVE-2025-46686)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
krb5-1.17-15.ph4.x86_64.rpm | size : 1.2M , sha256 : 8922372ca32e006f1371325072558a22c1b9c61bbf8e864d713a2c9ad3fc842a , build time : Tue, 21 Oct 2025 14:48:18 UTC
  
krb5-devel-1.17-15.ph4.x86_64.rpm | size : 136K , sha256 : dbe1d94a281ca4d21f2fae2fc32f44ca16007b3ae72b5294b2454af625afaf76 , build time : Tue, 21 Oct 2025 14:48:18 UTC
  
krb5-lang-1.17-15.ph4.x86_64.rpm | size : 64K , sha256 : 5f20313d7fab06ebc41dfc54142976c30fad572bb37de432d8ebca3bb18d9899 , build time : Tue, 21 Oct 2025 14:48:18 UTC
  
redis-7.2.11-1.ph4.x86_64.rpm | size : 1.7M , sha256 : df146894ab4f7f2ba13f8bbd20ca03b43e65ffa5379cca8b234ad65e5ae93fad , build time : Tue, 21 Oct 2025 14:49:20 UTC
