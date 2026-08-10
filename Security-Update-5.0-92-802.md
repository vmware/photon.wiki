



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2026-5.0-92-0802
  
Type            : Security
  
Severity        : ['Critical', 'Important']
  
Issue date      : 2026-04-04
  
Affected Release: 5.0-92

## Details
  
Updates of ['sqlite', 'nghttp2', 'python3-pyOpenSSL'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
python3-pyOpenSSL - ['[CVE-2026-27459](https://nvd.nist.gov/vuln/detail/CVE-2026-27459)']

### Important
  
sqlite - ['[CVE-2025-70873](https://nvd.nist.gov/vuln/detail/CVE-2025-70873)']
  
nghttp2 - ['[CVE-2026-27135](https://nvd.nist.gov/vuln/detail/CVE-2026-27135)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
sqlite-3.43.2-6.ph5.x86_64.rpm | size : 740K , sha256 : d8f777fb356796eb020a3def733fc7df0eb1135b9dd4c5fd9f38c263f74e3a05 , build time : Sat, 04 Apr 2026 00:54:48 UTC
  
sqlite-devel-3.43.2-6.ph5.x86_64.rpm | size : 148K , sha256 : 0d4c54eb312410e3924dbeabbf3f294d8cf9b0eea694ad20ae891f7124f1b7e8 , build time : Sat, 04 Apr 2026 00:54:48 UTC
  
sqlite-libs-3.43.2-6.ph5.x86_64.rpm | size : 568K , sha256 : c10f581f1fa20ce6a5b5e636ca2d5bc01e9ca672247891775d2728275954857c , build time : Sat, 04 Apr 2026 00:54:48 UTC
  
nghttp2-1.57.0-5.ph5.x86_64.rpm | size : 136K , sha256 : 8c5e2532b0233c7175be143d9e2949a22956bebe30117e830e8af92d65feb675 , build time : Sat, 04 Apr 2026 01:25:47 UTC
  
nghttp2-devel-1.57.0-5.ph5.x86_64.rpm | size : 44K , sha256 : 1b17cac1ecac9f646aa37cfc4648bdf9f64775602a77490ed4b0f70414f93c52 , build time : Sat, 04 Apr 2026 01:25:47 UTC
  
python3-pyOpenSSL-23.3.0-2.2.ph5.noarch.rpm | size : 120K , sha256 : ad2da1306445d3d28b6d9c05b30ab388ec2cda644e7bdc738b488d2f1fdc7016 , build time : Sat, 04 Apr 2026 01:21:36 UTC
  
python3-pyOpenSSL-23.3.0-4.ph5.noarch.rpm | size : 128K , sha256 : dd8d0152e416e3639c3e1dee69580023ad0a301e78ed10029c083e8f877ebf62 , build time : Sat, 04 Apr 2026 03:17:48 UTC
