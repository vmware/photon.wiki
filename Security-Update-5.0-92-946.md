



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2026-5.0-92-0946
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate', 'Low']
  
Issue date      : 2026-08-06
  
Affected Release: 5.0-92

## Details
  
Updates of ['libvirt', 'perl', 'runc', 'acl', 'libxml2'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
perl - ['[CVE-2026-13221](https://nvd.nist.gov/vuln/detail/CVE-2026-13221)']

### Important
  
perl - ['[CVE-2026-57432](https://nvd.nist.gov/vuln/detail/CVE-2026-57432)']
  
acl - ['[CVE-2026-54369](https://nvd.nist.gov/vuln/detail/CVE-2026-54369)']
  
libxml2 - ['[CVE-2026-11979](https://nvd.nist.gov/vuln/detail/CVE-2026-11979)']

### Moderate
  
libvirt - ['[CVE-2025-13193](https://nvd.nist.gov/vuln/detail/CVE-2025-13193)']

### Low
  
runc - ['[CVE-2026-41579](https://nvd.nist.gov/vuln/detail/CVE-2026-41579)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
libvirt-9.3.0-18.ph5.x86_64.rpm | size : 2.8M , sha256 : ad954164b803974635fdf6f510d8e47d81dcbc89fc415bf6bcd0cd71c8b9fce6 , build time : Thu, 06 Aug 2026 13:02:36 UTC
  
libvirt-devel-9.3.0-18.ph5.x86_64.rpm | size : 76K , sha256 : e7fad1222d602305ab64b0ef9f65caf12b9574d5d8b02c2df958f7ab0a686b71 , build time : Thu, 06 Aug 2026 13:02:36 UTC
  
libvirt-docs-9.3.0-18.ph5.x86_64.rpm | size : 3.3M , sha256 : 61c331adb7ad6434943bf62dfd24af8d01e3c02b051cc5eb15d83b6d8d8d050d , build time : Thu, 06 Aug 2026 13:02:36 UTC
  
perl-5.42.2-3.ph5.x86_64.rpm | size : 17M , sha256 : 8cbe39eeadce8383dc9cfb31b564d6217d053a2fa11a1f00239bf39f831cdfc4 , build time : Thu, 06 Aug 2026 12:57:43 UTC
  
runc-1.4.3-1.ph5.x86_64.rpm | size : 3.7M , sha256 : 89f2858679943dc690751ed0c5d5630ff6721b3d9f4dff04ca175106954272f4 , build time : Thu, 06 Aug 2026 13:01:29 UTC
  
runc-doc-1.4.3-1.ph5.x86_64.rpm | size : 20K , sha256 : 892288e38ae33aa1fcee044162c69cecab9ee2aed336c2fa34ce05858aea938d , build time : Thu, 06 Aug 2026 13:01:29 UTC
  
acl-2.4.0-1.ph5.x86_64.rpm | size : 68K , sha256 : e1edaeb66b51f777c06eaf1ba138550dab9a362930ecd502021fb01be9c62e52 , build time : Thu, 06 Aug 2026 12:57:42 UTC
  
libxml2-2.15.3-2.ph5.x86_64.rpm | size : 568K , sha256 : 1833d2baac323c8b8443a221e1e36e87ab7ac751400d1981049f2fbdb1612645 , build time : Thu, 06 Aug 2026 13:01:26 UTC
  
libxml2-devel-2.15.3-2.ph5.x86_64.rpm | size : 84K , sha256 : 90476cbd0094daf5435d5ad7f1457ff92795ce33998b562bbe623ece4dcaacf2 , build time : Thu, 06 Aug 2026 13:01:26 UTC
