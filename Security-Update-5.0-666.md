



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2025-5.0-0666
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate', 'Low']
  
Issue date      : 2025-11-03
  
Affected Release: 5.0

## Details
  
Updates of ['libsoup', 'netkit-telnet'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
netkit-telnet - ['[CVE-2020-10188](https://nvd.nist.gov/vuln/detail/CVE-2020-10188)']

### Important
  
libsoup - ['[CVE-2025-11021](https://nvd.nist.gov/vuln/detail/CVE-2025-11021)', '[CVE-2025-12105](https://nvd.nist.gov/vuln/detail/CVE-2025-12105)']

### Moderate
  
libsoup - ['[CVE-2025-4476](https://nvd.nist.gov/vuln/detail/CVE-2025-4476)', '[CVE-2025-4969](https://nvd.nist.gov/vuln/detail/CVE-2025-4969)']

### Low
  
libsoup - ['[CVE-2025-4945](https://nvd.nist.gov/vuln/detail/CVE-2025-4945)']
  
netkit-telnet - ['[CVE-2004-0911](https://nvd.nist.gov/vuln/detail/CVE-2004-0911)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
libsoup-3.6.5-3.ph5.x86_64.rpm | size : 236K , sha256 : 50510d16d398b01f40d972ffa3cb128afdfe7da3088e336f35aaecab759d98f7 , build time : Mon, 03 Nov 2025 19:49:37 UTC
  
libsoup-devel-3.6.5-3.ph5.x86_64.rpm | size : 36K , sha256 : 3a7031b4221ae8ff9b1f9c90658ee083f1589d28901c4be16895539411075f40 , build time : Mon, 03 Nov 2025 19:49:37 UTC
  
libsoup-lang-3.6.5-3.ph5.x86_64.rpm | size : 92K , sha256 : 4bfe43fb90ac3bf034fc308f94540b67c1efb61a4ebbe3383ea8382b78c208dd , build time : Mon, 03 Nov 2025 19:49:37 UTC
  
netkit-telnet-0.17-8.ph5.x86_64.rpm | size : 64K , sha256 : 93bac9baf09c0cb8ae57fac294c6c04fe913476ce83269d33b19b78bfc08fba4 , build time : Mon, 03 Nov 2025 19:49:32 UTC
  
netkit-telnet-server-0.17-8.ph5.x86_64.rpm | size : 36K , sha256 : bf0013661f2771479de8de67ce904797d7e1c61b57701265f781e5a0cd2801c6 , build time : Mon, 03 Nov 2025 19:49:32 UTC
