



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2025-5.0-91-0676
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate', 'Low']
  
Issue date      : 2025-11-12
  
Affected Release: 5.0-91

## Details
  
Updates of ['redis', 'openjdk11', 'Linux-PAM', 'runc', 'openjdk21'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
redis - ['[CVE-2025-27151](https://nvd.nist.gov/vuln/detail/CVE-2025-27151)', '[CVE-2025-49844](https://nvd.nist.gov/vuln/detail/CVE-2025-49844)']

### Important
  
redis - ['[CVE-2025-32023](https://nvd.nist.gov/vuln/detail/CVE-2025-32023)', '[CVE-2025-46819](https://nvd.nist.gov/vuln/detail/CVE-2025-46819)', '[CVE-2025-46818](https://nvd.nist.gov/vuln/detail/CVE-2025-46818)', '[CVE-2025-48367](https://nvd.nist.gov/vuln/detail/CVE-2025-48367)', '[CVE-2025-46817](https://nvd.nist.gov/vuln/detail/CVE-2025-46817)', '[CVE-2025-21605](https://nvd.nist.gov/vuln/detail/CVE-2025-21605)']
  
openjdk11 - ['[CVE-2025-53066](https://nvd.nist.gov/vuln/detail/CVE-2025-53066)']
  
Linux-PAM - ['[CVE-2024-10963](https://nvd.nist.gov/vuln/detail/CVE-2024-10963)']
  
runc - ['[CVE-2019-16884](https://nvd.nist.gov/vuln/detail/CVE-2019-16884)', '[CVE-2025-52881](https://nvd.nist.gov/vuln/detail/CVE-2025-52881)', '[CVE-2025-31133](https://nvd.nist.gov/vuln/detail/CVE-2025-31133)', '[CVE-2025-52565](https://nvd.nist.gov/vuln/detail/CVE-2025-52565)']
  
openjdk21 - ['[CVE-2025-53066](https://nvd.nist.gov/vuln/detail/CVE-2025-53066)']

### Moderate
  
redis - ['[CVE-2024-51741](https://nvd.nist.gov/vuln/detail/CVE-2024-51741)']
  
openjdk11 - ['[CVE-2025-53057](https://nvd.nist.gov/vuln/detail/CVE-2025-53057)']
  
openjdk21 - ['[CVE-2025-53057](https://nvd.nist.gov/vuln/detail/CVE-2025-53057)']

### Low
  
redis - ['[CVE-2025-46686](https://nvd.nist.gov/vuln/detail/CVE-2025-46686)']
  
openjdk21 - ['[CVE-2025-61748](https://nvd.nist.gov/vuln/detail/CVE-2025-61748)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
redis-7.2.11-1.ph5.x86_64.rpm | size : 1.8M , sha256 : 73a6ef9b25c5c11ccf128174005297908b8615d547c066ac1a4ef2341267da61 , build time : Wed, 12 Nov 2025 12:45:12 UTC
  
openjdk11-11.0.29-1.ph5.x86_64.rpm | size : 3.2M , sha256 : 8737396ba72c2a0da21e02a993593986f7f9c6fd7b898df3856681eec0f1d726 , build time : Wed, 12 Nov 2025 12:45:18 UTC
  
openjdk11-doc-11.0.29-1.ph5.x86_64.rpm | size : 4.3M , sha256 : 15cce1952bafef6334bc831cf99e1a6cc714b67eaba8bbac541dc5b3ff5a625c , build time : Wed, 12 Nov 2025 12:45:18 UTC
  
openjdk11-jre-11.0.29-1.ph5.x86_64.rpm | size : 159M , sha256 : bea6598f72fde2440aadfbf194ad99931a1dbaece9e3290506d670520e208660 , build time : Wed, 12 Nov 2025 12:45:18 UTC
  
openjdk11-src-11.0.29-1.ph5.x86_64.rpm | size : 50M , sha256 : f85e15dca5ae89359ecdb43f5a71fe84a0621a854af936be48ef05a7c45f705c , build time : Wed, 12 Nov 2025 12:45:18 UTC
  
Linux-PAM-1.5.3-9.ph5.x86_64.rpm | size : 372K , sha256 : 4f62187c6f48f842c9335a919e3e7cd8782d05de7e3b7f3c18430092d2bbf5cb , build time : Wed, 12 Nov 2025 12:42:19 UTC
  
Linux-PAM-devel-1.5.3-9.ph5.x86_64.rpm | size : 108K , sha256 : 5a42207bb6c09142dcd4c6d1d15fa1baa598c6488da97d81aeefb6aaba777d47 , build time : Wed, 12 Nov 2025 12:42:19 UTC
  
Linux-PAM-lang-1.5.3-9.ph5.x86_64.rpm | size : 120K , sha256 : 5e1dbefc1e7d8b533a2745782de7e100f07bb87435c58f788c9043a027284e86 , build time : Wed, 12 Nov 2025 12:42:19 UTC
  
runc-1.2.8-1.ph5.x86_64.rpm | size : 3.9M , sha256 : 327d0e44cfc8586734c4d4f37c119b73a69439f64b923d47ad275c24ec8f94b4 , build time : Wed, 12 Nov 2025 12:42:21 UTC
  
runc-doc-1.2.8-1.ph5.x86_64.rpm | size : 20K , sha256 : 94d6aa8987ab964ba3b37c6f86e91446d58f5ae674e94a4b4cd58dbea454e987 , build time : Wed, 12 Nov 2025 12:42:21 UTC
  
openjdk21-21.0.9-1.ph5.x86_64.rpm | size : 4.9M , sha256 : b8912ae25cc4c3f82e850946962e0ddc089e76b7fe1eb9632c02d46bced71dce , build time : Wed, 12 Nov 2025 12:47:12 UTC
  
openjdk21-doc-21.0.9-1.ph5.x86_64.rpm | size : 3.3M , sha256 : a308ffa3a6d5afccc3933570383a22c085e13a10a2d943882c051c4c4ef4ef66 , build time : Wed, 12 Nov 2025 12:47:12 UTC
  
openjdk21-jre-21.0.9-1.ph5.x86_64.rpm | size : 168M , sha256 : ecb826889e55346a8ef2984db6684356208bc1731c4c01414f662b877cc2866b , build time : Wed, 12 Nov 2025 12:47:12 UTC
  
openjdk21-src-21.0.9-1.ph5.x86_64.rpm | size : 47M , sha256 : 89702ab5343e9be168e8d7133ababddca8492bc947eb2293539c8c6fa7dfb8d2 , build time : Wed, 12 Nov 2025 12:47:12 UTC
