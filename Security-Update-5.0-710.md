



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2025-5.0-0710
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2025-12-11
  
Affected Release: 5.0

## Details
  
Updates of ['httpd', 'Linux-PAM'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
httpd - ['[CVE-2025-58098](https://nvd.nist.gov/vuln/detail/CVE-2025-58098)']

### Important
  
httpd - ['[CVE-2025-59775](https://nvd.nist.gov/vuln/detail/CVE-2025-59775)', '[CVE-2025-55753](https://nvd.nist.gov/vuln/detail/CVE-2025-55753)']
  
Linux-PAM - ['[CVE-2025-6020](https://nvd.nist.gov/vuln/detail/CVE-2025-6020)']

### Moderate
  
httpd - ['[CVE-2025-65082](https://nvd.nist.gov/vuln/detail/CVE-2025-65082)', '[CVE-2025-66200](https://nvd.nist.gov/vuln/detail/CVE-2025-66200)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
httpd-2.4.66-1.ph5.x86_64.rpm | size : 1.7M , sha256 : 3ca74379ada5a459a7af26fa99cd61816cc0546d087fb5a8e96392bc588007cd , build time : Thu, 11 Dec 2025 14:43:44 UTC
  
httpd-devel-2.4.66-1.ph5.x86_64.rpm | size : 180K , sha256 : ef0c42427efa6e1341e1f9ad3504f18b61d60ebba6ded7be0780001a60d58cf1 , build time : Thu, 11 Dec 2025 14:43:44 UTC
  
httpd-docs-2.4.66-1.ph5.x86_64.rpm | size : 3.9M , sha256 : 68f842439387f1e78ee0575cade7ec3d5ede8bd0fd2e10c7c6d96d1113b9140f , build time : Thu, 11 Dec 2025 14:43:44 UTC
  
httpd-tools-2.4.66-1.ph5.x86_64.rpm | size : 24K , sha256 : f1e5474e12c1f9c0e2620c67ae46b404cd44f2bbe0758b8128c5fbf7981f7f27 , build time : Thu, 11 Dec 2025 14:43:44 UTC
  
Linux-PAM-1.5.3-11.ph5.x86_64.rpm | size : 372K , sha256 : 71a51e2011c90b97a0dd7363cb6e2eb7ebffd4b4d6b627e44db348591f0ed0bc , build time : Thu, 11 Dec 2025 14:41:37 UTC
  
Linux-PAM-devel-1.5.3-11.ph5.x86_64.rpm | size : 108K , sha256 : ad87682f3cfc1cdaf1bc374dfb6984049be33a81ad010a417ba9f4264733e12d , build time : Thu, 11 Dec 2025 14:41:37 UTC
  
Linux-PAM-lang-1.5.3-11.ph5.x86_64.rpm | size : 120K , sha256 : 51505d7fff4a8b25c77485b9943b14028bd483ec7a96f06473adc909295e8e21 , build time : Thu, 11 Dec 2025 14:41:37 UTC
