



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2026-5.0-91-0881
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2026-06-15
  
Affected Release: 5.0-91

## Details
  
Updates of ['ansible', 'httpd'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
httpd - ['[CVE-2026-44631](https://nvd.nist.gov/vuln/detail/CVE-2026-44631)']

### Important
  
ansible - ['[CVE-2026-11332](https://nvd.nist.gov/vuln/detail/CVE-2026-11332)']
  
httpd - ['[CVE-2026-48913](https://nvd.nist.gov/vuln/detail/CVE-2026-48913)', '[CVE-2026-49975](https://nvd.nist.gov/vuln/detail/CVE-2026-49975)', '[CVE-2026-44185](https://nvd.nist.gov/vuln/detail/CVE-2026-44185)', '[CVE-2026-44186](https://nvd.nist.gov/vuln/detail/CVE-2026-44186)']

### Moderate
  
httpd - ['[CVE-2026-44119](https://nvd.nist.gov/vuln/detail/CVE-2026-44119)', '[CVE-2026-43951](https://nvd.nist.gov/vuln/detail/CVE-2026-43951)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
ansible-2.20.4-3.ph5.noarch.rpm | size : 1.8M , sha256 : 2f4bbf7decff563a2523d91f2f6faa5b0a773cb10d0179ccfa314222d0efa3df , build time : Mon, 15 Jun 2026 16:59:05 UTC
  
ansible-devel-2.20.4-3.ph5.noarch.rpm | size : 16K , sha256 : 116d10b3a77ebe9b870642bbf61426d094bc90711defcad2c16ab5d6cd4aa251 , build time : Mon, 15 Jun 2026 16:59:05 UTC
  
httpd-2.4.68-1.ph5.x86_64.rpm | size : 1.7M , sha256 : 6eeed4b4f9e2430d9f466a6449990014c3004386aebf6ebc6ad67d6efcf65f74 , build time : Mon, 15 Jun 2026 16:47:57 UTC
  
httpd-devel-2.4.68-1.ph5.x86_64.rpm | size : 180K , sha256 : 4c8951dff6378f89c99399e1fd97a8c479648d54649be2863bb2b353d552e1d3 , build time : Mon, 15 Jun 2026 16:47:57 UTC
  
httpd-docs-2.4.68-1.ph5.x86_64.rpm | size : 4.0M , sha256 : f6d6da9d017da519c28b0328332bb80b7eef0d52114635cd3fa37f86b2753835 , build time : Mon, 15 Jun 2026 16:47:57 UTC
  
httpd-tools-2.4.68-1.ph5.x86_64.rpm | size : 24K , sha256 : c9f309c18b68a4fd60eb2c492a5a363a43a263f51ea3691608bb2bc17fbc8778 , build time : Mon, 15 Jun 2026 16:47:57 UTC
