



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-5.0-0001
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2023-05-02
  
Affected Release: 5.0

## Details
  
Updates of ['grub2', 'cloud-init', 'libxml2', 'redis'] packages of Photon OS have been released.
## Affected Packages

### Important
  
grub2 - ['[CVE-2021-3697](https://nvd.nist.gov/vuln/detail/CVE-2021-3697)']

### Moderate
  
cloud-init - ['[CVE-2023-1786](https://nvd.nist.gov/vuln/detail/CVE-2023-1786)']
  
libxml2 - ['[CVE-2023-28484](https://nvd.nist.gov/vuln/detail/CVE-2023-28484)', '[CVE-2023-29469](https://nvd.nist.gov/vuln/detail/CVE-2023-29469)']
  
redis - ['[CVE-2023-28856](https://nvd.nist.gov/vuln/detail/CVE-2023-28856)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
cloud-init-23.1.1-3.ph5.noarch.rpm | size : 1.4M , sha256 : 473294be01b64219916831cfa1b3eb35017bed66fdfb35b045ee409f1e6208e6 , build time : Tue, 02 May 2023 07:02:15 UTC
  
libxml2-2.9.14-7.ph5.x86_64.rpm | size : 644K , sha256 : e66ce84ec3b2d1fd161c5f2e2f42e9903601a6b47a2fbf577f0efb472aeec8d1 , build time : Tue, 02 May 2023 07:02:02 UTC
  
libxml2-devel-2.9.14-7.ph5.x86_64.rpm | size : 608K , sha256 : 11af44976d9363f48498572f10003fb1ae730dc185459d4d3e3204299653fc87 , build time : Tue, 02 May 2023 07:02:02 UTC
  
redis-7.0.9-3.ph5.x86_64.rpm | size : 1.4M , sha256 : d10bdeee93edc31e418fd1ac457196a3015e82a044fbe5d2b7ea7a9d42b1ed35 , build time : Tue, 02 May 2023 07:02:15 UTC
