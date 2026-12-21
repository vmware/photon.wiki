



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2025-5.0-92-0676

Type            : Security

Severity        : ['Critical', 'Important', 'Moderate', 'Low']

Issue date      : 2025-11-12

Affected Release: 5.0-92

## Details

Updates of ['Linux-PAM', 'redis', 'runc'] packages of Photon OS have been released.
## Affected Packages

### Critical

redis - ['[CVE-2025-27151](https://nvd.nist.gov/vuln/detail/CVE-2025-27151)', '[CVE-2025-49844](https://nvd.nist.gov/vuln/detail/CVE-2025-49844)']

### Important

Linux-PAM - ['[CVE-2024-10963](https://nvd.nist.gov/vuln/detail/CVE-2024-10963)']

redis - ['[CVE-2025-21605](https://nvd.nist.gov/vuln/detail/CVE-2025-21605)', '[CVE-2025-32023](https://nvd.nist.gov/vuln/detail/CVE-2025-32023)', '[CVE-2025-46817](https://nvd.nist.gov/vuln/detail/CVE-2025-46817)', '[CVE-2025-46818](https://nvd.nist.gov/vuln/detail/CVE-2025-46818)', '[CVE-2025-46819](https://nvd.nist.gov/vuln/detail/CVE-2025-46819)', '[CVE-2025-48367](https://nvd.nist.gov/vuln/detail/CVE-2025-48367)']

runc - ['[CVE-2019-16884](https://nvd.nist.gov/vuln/detail/CVE-2019-16884)', '[CVE-2025-31133](https://nvd.nist.gov/vuln/detail/CVE-2025-31133)', '[CVE-2025-52565](https://nvd.nist.gov/vuln/detail/CVE-2025-52565)', '[CVE-2025-52881](https://nvd.nist.gov/vuln/detail/CVE-2025-52881)']

### Moderate

redis - ['[CVE-2024-51741](https://nvd.nist.gov/vuln/detail/CVE-2024-51741)']

### Low

redis - ['[CVE-2025-46686](https://nvd.nist.gov/vuln/detail/CVE-2025-46686)']

## Solution

Update the affected packages (tdnf update package)

## Updated Packages Information

Linux-PAM-1.5.3-9.ph5.x86_64.rpm | size : 372K , sha256 : 4f62187c6f48f842c9335a919e3e7cd8782d05de7e3b7f3c18430092d2bbf5cb , build time : Wed, 12 Nov 2025 12:42:19 UTC

Linux-PAM-devel-1.5.3-9.ph5.x86_64.rpm | size : 108K , sha256 : 5a42207bb6c09142dcd4c6d1d15fa1baa598c6488da97d81aeefb6aaba777d47 , build time : Wed, 12 Nov 2025 12:42:19 UTC

Linux-PAM-lang-1.5.3-9.ph5.x86_64.rpm | size : 120K , sha256 : 5e1dbefc1e7d8b533a2745782de7e100f07bb87435c58f788c9043a027284e86 , build time : Wed, 12 Nov 2025 12:42:19 UTC

redis-7.2.11-1.ph5.x86_64.rpm | size : 1.8M , sha256 : 73a6ef9b25c5c11ccf128174005297908b8615d547c066ac1a4ef2341267da61 , build time : Wed, 12 Nov 2025 12:45:12 UTC

runc-1.2.8-1.ph5.x86_64.rpm | size : 3.9M , sha256 : 327d0e44cfc8586734c4d4f37c119b73a69439f64b923d47ad275c24ec8f94b4 , build time : Wed, 12 Nov 2025 12:42:21 UTC

runc-doc-1.2.8-1.ph5.x86_64.rpm | size : 20K , sha256 : 94d6aa8987ab964ba3b37c6f86e91446d58f5ae674e94a4b4cd58dbea454e987 , build time : Wed, 12 Nov 2025 12:42:21 UTC
