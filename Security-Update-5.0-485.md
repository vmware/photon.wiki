



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2025-5.0-0485
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Low']
  
Issue date      : 2025-03-06
  
Affected Release: 5.0

## Details
  
Updates of ['gettext', 'libxml2', 'rubygem-activesupport'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
rubygem-activesupport - ['[CVE-2024-28103](https://nvd.nist.gov/vuln/detail/CVE-2024-28103)']

### Important
  
gettext - ['[CVE-2024-56171](https://nvd.nist.gov/vuln/detail/CVE-2024-56171)', '[CVE-2025-24928](https://nvd.nist.gov/vuln/detail/CVE-2025-24928)']
  
libxml2 - ['[CVE-2024-56171](https://nvd.nist.gov/vuln/detail/CVE-2024-56171)', '[CVE-2025-24928](https://nvd.nist.gov/vuln/detail/CVE-2025-24928)']

### Low
  
gettext - ['[CVE-2025-27113](https://nvd.nist.gov/vuln/detail/CVE-2025-27113)']
  
libxml2 - ['[CVE-2025-27113](https://nvd.nist.gov/vuln/detail/CVE-2025-27113)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
gettext-0.21.1-5.ph5.x86_64.rpm | size : 2.8M , sha256 : 143a5793cfe6fc07981726b339132c4340dbedbff42d3fc93d1b6a3df3344b28 , build time : Thu, 06 Mar 2025 12:39:35 UTC
  
libxml2-2.12.10-1.ph5.x86_64.rpm | size : 608K , sha256 : 1c00fb34683075e8aa2e54e80f4de972306dac75a2629755b1ea7ffddfd8919c , build time : Thu, 06 Mar 2025 12:44:30 UTC
  
libxml2-devel-2.12.10-1.ph5.x86_64.rpm | size : 372K , sha256 : a16929ca63ac13c3784716674a08d73b2856a11f79c40cbf1335d262a6f77f64 , build time : Thu, 06 Mar 2025 12:44:30 UTC
  
rubygem-activesupport-7.0.8.5-1.ph5.x86_64.rpm | size : 840K , sha256 : d204f3d78eca66d3de422e4ae3b3d083dc6ed796e61f6ae301fecf5e13da001d , build time : Thu, 06 Mar 2025 12:44:33 UTC
