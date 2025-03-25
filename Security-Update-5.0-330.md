



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-5.0-0330
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2024-07-24
  
Affected Release: 5.0

## Details
  
Updates of ['bindutils', 'httpd'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
httpd - ['[CVE-2024-39884](https://nvd.nist.gov/vuln/detail/CVE-2024-39884)']

### Important
  
bindutils - ['[CVE-2024-1737](https://nvd.nist.gov/vuln/detail/CVE-2024-1737)', '[CVE-2024-4076](https://nvd.nist.gov/vuln/detail/CVE-2024-4076)', '[CVE-2024-1975](https://nvd.nist.gov/vuln/detail/CVE-2024-1975)', '[CVE-2024-0760](https://nvd.nist.gov/vuln/detail/CVE-2024-0760)']

### Moderate
  
httpd - ['[CVE-2024-24795](https://nvd.nist.gov/vuln/detail/CVE-2024-24795)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
bindutils-9.20.0-1.ph5.x86_64.rpm | size : 564K , sha256 : 60724f64c1845ba7c71b38771440ecf0912e8e0a8e3300035219391b9e01f7c8 , build time : Wed, 24 Jul 2024 12:38:26 UTC
  
bindutils-devel-9.20.0-1.ph5.x86_64.rpm | size : 336K , sha256 : 35a7f0861388ec7941c66404b83a8546310500102e09877fff1743ccf8ec95cd , build time : Wed, 24 Jul 2024 12:38:26 UTC
  
bindutils-libs-9.20.0-1.ph5.x86_64.rpm | size : 1.3M , sha256 : e1c428a6dfe2f854aa898a2c242c794f52a2a59984f029133cf8e15e860d4504 , build time : Wed, 24 Jul 2024 12:38:26 UTC
  
httpd-2.4.62-1.ph5.x86_64.rpm | size : 1.7M , sha256 : b2979c08aa41ac19727578d0c9cb6c2529d914d6c8723b3a4e66dfacc6669501 , build time : Wed, 24 Jul 2024 12:38:26 UTC
  
httpd-devel-2.4.62-1.ph5.x86_64.rpm | size : 180K , sha256 : 07216ec9fa52cb3016c87666aeb5f939a64f0df3a17f9c19641a593bf971c970 , build time : Wed, 24 Jul 2024 12:38:26 UTC
  
httpd-docs-2.4.62-1.ph5.x86_64.rpm | size : 3.8M , sha256 : fe315c9d4c171b89eb22f9ddeae73447b5417fde710b3fdfefc89ef50896fbb3 , build time : Wed, 24 Jul 2024 12:38:26 UTC
  
httpd-mod_jk-1.2.48-13.ph5.x86_64.rpm | size : 188K , sha256 : 2505246e17c4549a28f919c0c74cbf247f7dfe2deffb11e3cc22fa8536e82e1b , build time : Wed, 24 Jul 2024 12:40:25 UTC
  
httpd-tools-2.4.62-1.ph5.x86_64.rpm | size : 24K , sha256 : 66ccf4e65fdb152a55ca675a1366b140c295dcabcd3621329ff16b4984338fc3 , build time : Wed, 24 Jul 2024 12:38:26 UTC
