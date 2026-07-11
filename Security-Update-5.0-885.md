



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2026-5.0-0885
  
Type            : Security
  
Severity        : ['Important', 'Moderate', 'Low']
  
Issue date      : 2026-06-18
  
Affected Release: 5.0

## Details
  
Updates of ['rsync', 'util-linux', 'jq'] packages of Photon OS have been released.
## Affected Packages

### Important
  
rsync - ['[CVE-2026-29518](https://nvd.nist.gov/vuln/detail/CVE-2026-29518)', '[CVE-2026-43618](https://nvd.nist.gov/vuln/detail/CVE-2026-43618)']
  
jq - ['[CVE-2026-41257](https://nvd.nist.gov/vuln/detail/CVE-2026-41257)']

### Moderate
  
rsync - ['[CVE-2026-43619](https://nvd.nist.gov/vuln/detail/CVE-2026-43619)', '[CVE-2026-43617](https://nvd.nist.gov/vuln/detail/CVE-2026-43617)', '[CVE-2025-10158](https://nvd.nist.gov/vuln/detail/CVE-2025-10158)', '[CVE-2026-43620](https://nvd.nist.gov/vuln/detail/CVE-2026-43620)']
  
util-linux - ['[CVE-2026-3184](https://nvd.nist.gov/vuln/detail/CVE-2026-3184)']
  
jq - ['[CVE-2026-44777](https://nvd.nist.gov/vuln/detail/CVE-2026-44777)', '[BDSA-2026-8472](https://nvd.nist.gov/vuln/detail/BDSA-2026-8472)', '[CVE-2026-43895](https://nvd.nist.gov/vuln/detail/CVE-2026-43895)', '[CVE-2026-40612](https://nvd.nist.gov/vuln/detail/CVE-2026-40612)', '[CVE-2026-41256](https://nvd.nist.gov/vuln/detail/CVE-2026-41256)', '[CVE-2026-43894](https://nvd.nist.gov/vuln/detail/CVE-2026-43894)', '[CVE-2026-43896](https://nvd.nist.gov/vuln/detail/CVE-2026-43896)']

### Low
  
rsync - ['[CVE-2026-45232](https://nvd.nist.gov/vuln/detail/CVE-2026-45232)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
rsync-3.4.4-1.ph5.x86_64.rpm | size : 348K , sha256 : 4e491af980c2912499e6bba0a8cb46aaea0732f89f67d914a09e8f546d2285da , build time : Thu, 18 Jun 2026 07:50:13 UTC
  
util-linux-2.41.4-3.ph5.x86_64.rpm | size : 2.1M , sha256 : 1cea626b6b0fc9b8df4b77337bbc5001ea30a0f7e2d6ce7a25e473732d0200f1 , build time : Thu, 18 Jun 2026 07:59:12 UTC
  
util-linux-devel-2.41.4-3.ph5.x86_64.rpm | size : 52K , sha256 : d8f66fcaef11489a8cdcdfeb6fa4a016708e2e51ff9e6a00f2d6d5f35f9767c3 , build time : Thu, 18 Jun 2026 07:59:12 UTC
  
util-linux-lang-2.41.4-3.ph5.x86_64.rpm | size : 1.8M , sha256 : 390631910d0743b6f2abe324467ae64243831f1e4b125c748133ef40d40bed22 , build time : Thu, 18 Jun 2026 07:59:12 UTC
  
util-linux-libs-2.41.4-3.ph5.x86_64.rpm | size : 328K , sha256 : ad35d666ab1415fa198ba834719edfab4c5a7d4e4e9a57e8b7d58a03de1f6486 , build time : Thu, 18 Jun 2026 07:59:12 UTC
  
jq-1.8.1-4.ph5.x86_64.rpm | size : 400K , sha256 : 2d15b57b45d4031e7a2added6704269295fa34001a3aa0ac56e1c5cfde0be607 , build time : Thu, 18 Jun 2026 08:01:14 UTC
  
jq-devel-1.8.1-4.ph5.x86_64.rpm | size : 24K , sha256 : 42ec598454ee05e1d39b851999b321e30614c8b69394b65cad280de443bc8553 , build time : Thu, 18 Jun 2026 08:01:14 UTC
