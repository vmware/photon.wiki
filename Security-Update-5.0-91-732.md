



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2026-5.0-91-0732
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate', 'Low']
  
Issue date      : 2026-01-08
  
Affected Release: 5.0-91

## Details
  
Updates of ['curl', 'aws-sdk-cpp', 'capstone', 'glib'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
capstone - ['[CVE-2025-68114](https://nvd.nist.gov/vuln/detail/CVE-2025-68114)']
  
glib - ['[CVE-2025-14087](https://nvd.nist.gov/vuln/detail/CVE-2025-14087)']

### Important
  
capstone - ['[CVE-2025-67873](https://nvd.nist.gov/vuln/detail/CVE-2025-67873)']

### Moderate
  
curl - ['[CVE-2025-14524](https://nvd.nist.gov/vuln/detail/CVE-2025-14524)', '[CVE-2025-10966](https://nvd.nist.gov/vuln/detail/CVE-2025-10966)', '[CVE-2025-15079](https://nvd.nist.gov/vuln/detail/CVE-2025-15079)', '[CVE-2025-14819](https://nvd.nist.gov/vuln/detail/CVE-2025-14819)', '[CVE-2025-13034](https://nvd.nist.gov/vuln/detail/CVE-2025-13034)', '[CVE-2025-14017](https://nvd.nist.gov/vuln/detail/CVE-2025-14017)']
  
aws-sdk-cpp - ['[CVE-2025-14760](https://nvd.nist.gov/vuln/detail/CVE-2025-14760)']
  
glib - ['[CVE-2025-14512](https://nvd.nist.gov/vuln/detail/CVE-2025-14512)']

### Low
  
curl - ['[CVE-2025-15224](https://nvd.nist.gov/vuln/detail/CVE-2025-15224)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
curl-8.18.0-1.ph5.x86_64.rpm | size : 276K , sha256 : 86ec4580f56b5fd6cf0b5b6e1212eee49bd598bdb5417b2a89cf7d62a5848ef7 , build time : Thu, 08 Jan 2026 18:17:19 UTC
  
curl-debuginfo-8.18.0-1.ph5.x86_64.rpm | size : 2.6M , sha256 : 173a1c0e90fa2a779ed1926b6bc70574a81c2be2d254e823e189d635bcc53afa , build time : Thu, 08 Jan 2026 18:17:19 UTC
  
curl-devel-8.18.0-1.ph5.x86_64.rpm | size : 748K , sha256 : 9556a376b14e326c1ed0f71dec93ff8ff01506f47b2db5d4c45f77732e87e4ef , build time : Thu, 08 Jan 2026 18:17:19 UTC
  
curl-libs-8.18.0-1.ph5.x86_64.rpm | size : 380K , sha256 : 8323746d03a1171ca0b2c0671e64e94dc92d286221218d692cd8935e972d089f , build time : Thu, 08 Jan 2026 18:17:19 UTC
  
aws-sdk-cpp-1.11.712-1.ph5.x86_64.rpm | size : 12K , sha256 : 0792f29a16531b93c22756a44394274e4384dfb81840c13c912e69dcca341b61 , build time : Thu, 08 Jan 2026 18:18:55 UTC
  
capstone-4.0.2-3.ph5.x86_64.rpm | size : 784K , sha256 : 5eafda24424b5a374750efd8319c2add6854c7a9e1a9a1454cc97661f5e095f4 , build time : Thu, 08 Jan 2026 18:17:09 UTC
  
capstone-debuginfo-4.0.2-3.ph5.x86_64.rpm | size : 40K , sha256 : 550e9ff1ac4e5bac5a8bf84108d2a2c91eada91574b126bf5221f9937f4b7f6d , build time : Thu, 08 Jan 2026 18:17:09 UTC
  
capstone-devel-4.0.2-3.ph5.x86_64.rpm | size : 52K , sha256 : 0f1492b6d71692f94ca88463cfae3af6b659af1ab04a9f3e8b278ae26a217339 , build time : Thu, 08 Jan 2026 18:17:09 UTC
  
glib-2.75.2-13.ph5.x86_64.rpm | size : 1.3M , sha256 : ff18651c9d970f9758f0c468815de03ffa7a467c9562469c64ab683da988ef22 , build time : Thu, 08 Jan 2026 18:18:56 UTC
  
glib-devel-2.75.2-13.ph5.x86_64.rpm | size : 3.2M , sha256 : a59fbf911b04ab815a1b76f2bde2dba4493497c60d165a57e9efbc1d166ee3f9 , build time : Thu, 08 Jan 2026 18:18:56 UTC
  
glib-schemas-2.75.2-13.ph5.x86_64.rpm | size : 44K , sha256 : 675997df7283d4769543bc8560c9cdd85e924233ef8815bc1d3797968a868927 , build time : Thu, 08 Jan 2026 18:18:56 UTC
