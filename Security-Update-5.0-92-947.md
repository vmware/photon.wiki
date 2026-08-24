



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2026-5.0-92-0947
  
Type            : Security
  
Severity        : ['Important', 'Moderate', 'Low']
  
Issue date      : 2026-08-06
  
Affected Release: 5.0-92

## Details
  
Updates of ['python3-mistune', 'tpm2-tools', 'glib-networking', 'libgcrypt', 'gnuplot'] packages of Photon OS have been released.
## Affected Packages

### Important
  
python3-mistune - ['[CVE-2026-59925](https://nvd.nist.gov/vuln/detail/CVE-2026-59925)', '[CVE-2026-59928](https://nvd.nist.gov/vuln/detail/CVE-2026-59928)', '[CVE-2026-59922](https://nvd.nist.gov/vuln/detail/CVE-2026-59922)']

### Moderate
  
python3-mistune - ['[CVE-2026-44897](https://nvd.nist.gov/vuln/detail/CVE-2026-44897)', '[CVE-2026-44898](https://nvd.nist.gov/vuln/detail/CVE-2026-44898)', '[CVE-2026-59924](https://nvd.nist.gov/vuln/detail/CVE-2026-59924)', '[CVE-2026-44896](https://nvd.nist.gov/vuln/detail/CVE-2026-44896)', '[CVE-2026-44708](https://nvd.nist.gov/vuln/detail/CVE-2026-44708)', '[CVE-2026-59923](https://nvd.nist.gov/vuln/detail/CVE-2026-59923)', '[CVE-2026-59929](https://nvd.nist.gov/vuln/detail/CVE-2026-59929)', '[CVE-2026-59926](https://nvd.nist.gov/vuln/detail/CVE-2026-59926)', '[CVE-2026-59930](https://nvd.nist.gov/vuln/detail/CVE-2026-59930)', '[CVE-2026-59927](https://nvd.nist.gov/vuln/detail/CVE-2026-59927)']
  
glib-networking - ['[CVE-2025-60018](https://nvd.nist.gov/vuln/detail/CVE-2025-60018)']
  
libgcrypt - ['[CVE-2026-41989](https://nvd.nist.gov/vuln/detail/CVE-2026-41989)']
  
gnuplot - ['[CVE-2025-3359](https://nvd.nist.gov/vuln/detail/CVE-2025-3359)']

### Low
  
tpm2-tools - ['[CVE-2024-29038](https://nvd.nist.gov/vuln/detail/CVE-2024-29038)']
  
glib-networking - ['[CVE-2025-60019](https://nvd.nist.gov/vuln/detail/CVE-2025-60019)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
python3-mistune-3.3.4-1.ph5.noarch.rpm | size : 176K , sha256 : 592e5db84fc045e3243cca0de8396e5c67a442e5ae7309b127647d1fda4fc688 , build time : Thu, 06 Aug 2026 20:48:24 UTC
  
tpm2-tools-5.7-1.ph5.x86_64.rpm | size : 708K , sha256 : 17023689c86ec28644f64bf3dc2d4fda4e9329b95481caf0844c2a344608679a , build time : Thu, 06 Aug 2026 20:48:24 UTC
  
glib-networking-2.74.0-10.ph5.x86_64.rpm | size : 96K , sha256 : 7bd8626e61cd0357550bf72e98d74dd5f00db2ea920f3c6e9deb3941e804188e , build time : Thu, 06 Aug 2026 20:48:22 UTC
  
glib-networking-lang-2.74.0-10.ph5.x86_64.rpm | size : 104K , sha256 : 0ad00d3eeda7f007d304e982519e6a0960b5135b7b44b9a74ed794889b8cd4eb , build time : Thu, 06 Aug 2026 20:48:22 UTC
  
libgcrypt-1.10.4-1.ph5.x86_64.rpm | size : 512K , sha256 : e1a23d7e79ba92f847658100c22846294016ac6df0c0b887420cdb325fd60f96 , build time : Thu, 06 Aug 2026 20:48:24 UTC
  
libgcrypt-devel-1.10.4-1.ph5.x86_64.rpm | size : 32K , sha256 : 817796c3853ba9a311eee0e3fb5855057308a313a4e157894e04bbb4eb31db43 , build time : Thu, 06 Aug 2026 20:48:24 UTC
  
gnuplot-5.4.5-7.ph5.x86_64.rpm | size : 896K , sha256 : d4d693a48caf96722d165ef605bd4bc9c7f84d7bd185efc730337d3db9aee9be , build time : Thu, 06 Aug 2026 20:48:24 UTC
