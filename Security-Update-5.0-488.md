



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2025-5.0-0488
  
Type            : Security
  
Severity        : ['Important', 'Moderate', 'Low']
  
Issue date      : 2025-03-24
  
Affected Release: 5.0

## Details
  
Updates of ['binutils', 'ruby', 'elfutils'] packages of Photon OS have been released.
## Affected Packages

### Important
  
binutils - ['[CVE-2025-0840](https://nvd.nist.gov/vuln/detail/CVE-2025-0840)']
  
ruby - ['[CVE-2025-27219](https://nvd.nist.gov/vuln/detail/CVE-2025-27219)', '[CVE-2025-27220](https://nvd.nist.gov/vuln/detail/CVE-2025-27220)']

### Moderate
  
binutils - ['[CVE-2020-16599](https://nvd.nist.gov/vuln/detail/CVE-2020-16599)', '[CVE-2022-38533](https://nvd.nist.gov/vuln/detail/CVE-2022-38533)']
  
ruby - ['[CVE-2025-27221](https://nvd.nist.gov/vuln/detail/CVE-2025-27221)']
  
elfutils - ['[CVE-2025-1365](https://nvd.nist.gov/vuln/detail/CVE-2025-1365)', '[CVE-2025-1352](https://nvd.nist.gov/vuln/detail/CVE-2025-1352)', '[CVE-2025-1372](https://nvd.nist.gov/vuln/detail/CVE-2025-1372)']

### Low
  
elfutils - ['[CVE-2025-1377](https://nvd.nist.gov/vuln/detail/CVE-2025-1377)', '[CVE-2025-1376](https://nvd.nist.gov/vuln/detail/CVE-2025-1376)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
binutils-2.39-10.ph5.x86_64.rpm | size : 4.6M , sha256 : 13bf2cc7375cb8a59d0f814765bcb951f24ceeb285990ef733367511cd243cc8 , build time : Mon, 24 Mar 2025 02:39:30 UTC
  
binutils-devel-2.39-10.ph5.x86_64.rpm | size : 1.2M , sha256 : fc407bc4a95f2961f494628593a6880ea30dc2cfca0208c906a47d5afaccc780 , build time : Mon, 24 Mar 2025 02:39:30 UTC
  
binutils-libs-2.39-10.ph5.x86_64.rpm | size : 952K , sha256 : 081988d1c0facd5cf564c1c80e65af827218215a50755b130b7fce3f3aee0455 , build time : Mon, 24 Mar 2025 02:39:30 UTC
  
ruby-3.1.4-10.ph5.x86_64.rpm | size : 11M , sha256 : e7f32da4dbbf12c8bff1c1570e44105ec67d4241867d51495324957d29c51a81 , build time : Mon, 24 Mar 2025 02:48:08 UTC
  
ruby-devel-3.1.4-10.ph5.x86_64.rpm | size : 16K , sha256 : 3f979bc5d15842fc9243f2e46e491a763e18e01bda6793d2823031a8adda2529 , build time : Mon, 24 Mar 2025 02:48:08 UTC
  
elfutils-0.189-6.ph5.x86_64.rpm | size : 824K , sha256 : cb798eb8b499d8d63f3d1f1c7d16bc9589fb6d6773745b82efdc00e296d44aba , build time : Mon, 24 Mar 2025 02:46:30 UTC
  
elfutils-devel-0.189-6.ph5.x86_64.rpm | size : 92K , sha256 : 2a557149ffd58d20d3654835f189663253aff066f382188c40de3035b1493146 , build time : Mon, 24 Mar 2025 02:46:30 UTC
  
elfutils-devel-static-0.189-6.ph5.x86_64.rpm | size : 308K , sha256 : 9f7974b203950fc0505c600ee7c96d53f46cea8d94930441a0c8c89ae8efc500 , build time : Mon, 24 Mar 2025 02:46:30 UTC
  
elfutils-libelf-0.189-6.ph5.x86_64.rpm | size : 84K , sha256 : e3f63da1a1631a8784627011013807e5ac58efbcb151b08b7e893fd92fd0a617 , build time : Mon, 24 Mar 2025 02:46:30 UTC
  
elfutils-libelf-devel-0.189-6.ph5.x86_64.rpm | size : 44K , sha256 : c92d666c6889803e19a7d153d1308de79268b4d0abb36e5e75362f9436a6cfcd , build time : Mon, 24 Mar 2025 02:46:30 UTC
  
elfutils-libelf-devel-static-0.189-6.ph5.x86_64.rpm | size : 84K , sha256 : 54873049abd4d10f82e9bf0e13e50d956475b12efb9bc649a4cc770dfd53cbd8 , build time : Mon, 24 Mar 2025 02:46:30 UTC
  
elfutils-libelf-lang-0.189-6.ph5.x86_64.rpm | size : 160K , sha256 : 31f202c7799128a8edc0f6f550b07f9698f1c65686983e4dd674d0adbda216ed , build time : Mon, 24 Mar 2025 02:46:30 UTC
