



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2026-5.0-91-0785
  
Type            : Security
  
Severity        : ['Important', 'Moderate', 'Low']
  
Issue date      : 2026-03-14
  
Affected Release: 5.0-91

## Details
  
Updates of ['docker-buildx', 'curl', 'vim'] packages of Photon OS have been released.
## Affected Packages

### Important
  
curl - ['[CVE-2026-3805](https://nvd.nist.gov/vuln/detail/CVE-2026-3805)']
  
vim - ['[CVE-2026-28421](https://nvd.nist.gov/vuln/detail/CVE-2026-28421)', '[CVE-2026-28417](https://nvd.nist.gov/vuln/detail/CVE-2026-28417)']

### Moderate
  
docker-buildx - ['[CVE-2025-0495](https://nvd.nist.gov/vuln/detail/CVE-2025-0495)']
  
curl - ['[CVE-2026-1965](https://nvd.nist.gov/vuln/detail/CVE-2026-1965)', '[CVE-2026-3784](https://nvd.nist.gov/vuln/detail/CVE-2026-3784)', '[CVE-2026-3783](https://nvd.nist.gov/vuln/detail/CVE-2026-3783)']
  
vim - ['[CVE-2026-28418](https://nvd.nist.gov/vuln/detail/CVE-2026-28418)', '[CVE-2026-28419](https://nvd.nist.gov/vuln/detail/CVE-2026-28419)', '[CVE-2026-28420](https://nvd.nist.gov/vuln/detail/CVE-2026-28420)', '[CVE-2026-25749](https://nvd.nist.gov/vuln/detail/CVE-2026-25749)']

### Low
  
vim - ['[CVE-2026-28422](https://nvd.nist.gov/vuln/detail/CVE-2026-28422)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
curl-8.19.0-1.ph5.x86_64.rpm | size : 276K , sha256 : a2a5d085c79f005397ae1f45731694f5bdcb4db17812a6f143efab7b9de49c56 , build time : Fri, 13 Mar 2026 21:47:03 UTC
  
curl-devel-8.19.0-1.ph5.x86_64.rpm | size : 752K , sha256 : 9706883180be8851cb6b0b5b3886ee95e5c986439f8834cae4c2211afa7241d3 , build time : Fri, 13 Mar 2026 21:47:03 UTC
  
curl-libs-8.19.0-1.ph5.x86_64.rpm | size : 384K , sha256 : fd2bfc032e3a97b12c789bdffe8d1dfa09fddc076447cb71d466ed5204eae2d9 , build time : Fri, 13 Mar 2026 21:47:03 UTC
  
vim-9.2.0136-1.ph5.x86_64.rpm | size : 1.8M , sha256 : 106b518995873d8119b081d3b59a44823e282fb3b6b1080d4d946128e888f8e2 , build time : Fri, 13 Mar 2026 21:47:01 UTC
  
vim-extra-9.2.0136-1.ph5.x86_64.rpm | size : 8.2M , sha256 : 711a5c14de2864e08a40c101588c35a4e68b5386f75c56a828d5c8029a88a3cc , build time : Fri, 13 Mar 2026 21:47:01 UTC
