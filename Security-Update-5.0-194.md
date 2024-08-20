



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-5.0-0194
  
Type            : Security
  
Severity        : ['Critical', 'Moderate', 'Low']
  
Issue date      : 2024-01-22
  
Affected Release: 5.0

## Details
  
Updates of ['redis', 'mysql'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
redis - ['[CVE-2023-41056](https://nvd.nist.gov/vuln/detail/CVE-2023-41056)']

### Moderate
  
mysql - ['[CVE-2024-20963](https://nvd.nist.gov/vuln/detail/CVE-2024-20963)', '[CVE-2024-20977](https://nvd.nist.gov/vuln/detail/CVE-2024-20977)', '[CVE-2024-20967](https://nvd.nist.gov/vuln/detail/CVE-2024-20967)', '[CVE-2024-20965](https://nvd.nist.gov/vuln/detail/CVE-2024-20965)', '[CVE-2024-20971](https://nvd.nist.gov/vuln/detail/CVE-2024-20971)', '[CVE-2024-20981](https://nvd.nist.gov/vuln/detail/CVE-2024-20981)', '[CVE-2024-20973](https://nvd.nist.gov/vuln/detail/CVE-2024-20973)', '[CVE-2024-20976](https://nvd.nist.gov/vuln/detail/CVE-2024-20976)', '[CVE-2024-20972](https://nvd.nist.gov/vuln/detail/CVE-2024-20972)', '[CVE-2024-20978](https://nvd.nist.gov/vuln/detail/CVE-2024-20978)', '[CVE-2024-20982](https://nvd.nist.gov/vuln/detail/CVE-2024-20982)', '[CVE-2024-20985](https://nvd.nist.gov/vuln/detail/CVE-2024-20985)', '[CVE-2024-20962](https://nvd.nist.gov/vuln/detail/CVE-2024-20962)', '[CVE-2024-20964](https://nvd.nist.gov/vuln/detail/CVE-2024-20964)', '[CVE-2024-20970](https://nvd.nist.gov/vuln/detail/CVE-2024-20970)', '[CVE-2024-20961](https://nvd.nist.gov/vuln/detail/CVE-2024-20961)', '[CVE-2024-20966](https://nvd.nist.gov/vuln/detail/CVE-2024-20966)', '[CVE-2024-20969](https://nvd.nist.gov/vuln/detail/CVE-2024-20969)', '[CVE-2024-20974](https://nvd.nist.gov/vuln/detail/CVE-2024-20974)', '[CVE-2024-20960](https://nvd.nist.gov/vuln/detail/CVE-2024-20960)']

### Low
  
mysql - ['[CVE-2024-20984](https://nvd.nist.gov/vuln/detail/CVE-2024-20984)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
redis-7.2.4-1.ph5.x86_64.rpm | size : 1.8M , sha256 : 6eba41345e49234ea0964a8a62e89625d1bdaf80a4f5b3f25ada0206579d18c7 , build time : Mon, 22 Jan 2024 16:26:38 UTC
  
mysql-8.3.0-1.ph5.x86_64.rpm | size : 29M , sha256 : 6020f5649e75cd557a9de856c3cec5fc7e2673a4424b5ed2c8a215c83398562f , build time : Mon, 22 Jan 2024 16:26:44 UTC
  
mysql-devel-8.3.0-1.ph5.x86_64.rpm | size : 92K , sha256 : 2b9efec6de3285cc352a5ada29ac4a29047843d177a1bc2deac7ec54b38ff100 , build time : Mon, 22 Jan 2024 16:26:44 UTC
  
mysql-icu-data-files-8.3.0-1.ph5.x86_64.rpm | size : 12K , sha256 : 9d518ab256bf667b445d7cbcd4c65b1ac153c88bc07e0e6ca6f9f6a0d7065c4b , build time : Mon, 22 Jan 2024 16:26:44 UTC
