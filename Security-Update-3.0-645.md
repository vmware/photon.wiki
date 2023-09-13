



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-3.0-0645
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2023-09-07
  
Affected Release: 3.0

## Details
  
Updates of ['vim', 'libssh', 'xerces-c'] packages of Photon OS have been released.
## Affected Packages

### Important
  
vim - ['[CVE-2023-4736](https://nvd.nist.gov/vuln/detail/CVE-2023-4736)', '[CVE-2023-4751](https://nvd.nist.gov/vuln/detail/CVE-2023-4751)', '[CVE-2023-4734](https://nvd.nist.gov/vuln/detail/CVE-2023-4734)', '[CVE-2023-4738](https://nvd.nist.gov/vuln/detail/CVE-2023-4738)']
  
xerces-c - ['[CVE-2012-0880](https://nvd.nist.gov/vuln/detail/CVE-2012-0880)']

### Moderate
  
vim - ['[CVE-2023-4735](https://nvd.nist.gov/vuln/detail/CVE-2023-4735)']
  
libssh - ['[CVE-2023-2283](https://nvd.nist.gov/vuln/detail/CVE-2023-2283)', '[CVE-2023-1667](https://nvd.nist.gov/vuln/detail/CVE-2023-1667)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
vim-8.2.5169-10.ph3.x86_64.rpm | size : 1.7M , sha256 : e5bbaaa8b9fa8f79edf84f5eb5c0746fd03c9308d867606796bb710bec81a5cc , build time : Wed, 06 Sep 2023 16:44:47 UTC
  
vim-extra-8.2.5169-10.ph3.x86_64.rpm | size : 12M , sha256 : e180019c3e7ce17cd40bffe67348feb6b97830f845e8165acc70acec0947fc24 , build time : Wed, 06 Sep 2023 16:44:47 UTC
  
libssh-0.9.7-1.ph3.x86_64.rpm | size : 312K , sha256 : f5ffff1e24904a0f9d4011307100fedd14fe6e02b90db4eb8921d8afafdb9f41 , build time : Wed, 06 Sep 2023 16:44:03 UTC
  
libssh-config-0.9.7-1.ph3.noarch.rpm | size : 8.0K , sha256 : 319c52fd81d68e194d6f59e640ff0705d8c3685dc37261a4891877f710ce1bd4 , build time : Wed, 06 Sep 2023 16:44:03 UTC
  
libssh-devel-0.9.7-1.ph3.x86_64.rpm | size : 40K , sha256 : 3ec91e4b5410e60ff598c1b921e8b5e8ac053dbbf37f023d82d822c9470b7488 , build time : Wed, 06 Sep 2023 16:44:03 UTC
  
xerces-c-3.2.4-1.ph3.x86_64.rpm | size : 1.4M , sha256 : 28907191d1b285beef3050e7ddbdd4d9be322dff9673eac0b8ef4d3da80d071c , build time : Wed, 06 Sep 2023 16:44:33 UTC
  
xerces-c-devel-3.2.4-1.ph3.x86_64.rpm | size : 2.8M , sha256 : dd446148483de370172082b1cec768a8a9898345ab62cf2c406c7ce1560f355e , build time : Wed, 06 Sep 2023 16:44:33 UTC
