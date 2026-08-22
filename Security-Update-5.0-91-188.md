



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-5.0-91-0188
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2024-01-10
  
Affected Release: 5.0-91

## Details
  
Updates of ['libssh2', 'erlang', 'openssh', 'sqlite'] packages of Photon OS have been released.
## Affected Packages

### Important
  
sqlite - ['[CVE-2023-7104](https://nvd.nist.gov/vuln/detail/CVE-2023-7104)']

### Moderate
  
libssh2 - ['[CVE-2023-48795](https://nvd.nist.gov/vuln/detail/CVE-2023-48795)']
  
erlang - ['[CVE-2023-48795](https://nvd.nist.gov/vuln/detail/CVE-2023-48795)']
  
openssh - ['[CVE-2023-48795](https://nvd.nist.gov/vuln/detail/CVE-2023-48795)', '[CVE-2023-51384](https://nvd.nist.gov/vuln/detail/CVE-2023-51384)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
libssh2-1.11.0-2.ph5.x86_64.rpm | size : 124K , sha256 : b2da7a1a9d62229a6360187cd4874c0b3a2cad4ba12714a8eb8bea8f7f950d8d , build time : Wed, 10 Jan 2024 19:50:12 UTC
  
libssh2-devel-1.11.0-2.ph5.x86_64.rpm | size : 148K , sha256 : a4e1be4d64b8ce21988729c505073395bdea777ae44464d133153ec88ad8bd21 , build time : Wed, 10 Jan 2024 19:50:12 UTC
  
erlang-25.1.2-3.ph5.x86_64.rpm | size : 40M , sha256 : c41516139c5afb87283654b59ebc6198fbd2de83deaf7d6d2381fac3f56e6c57 , build time : Wed, 10 Jan 2024 19:50:13 UTC
  
openssh-9.3p2-7.ph5.x86_64.rpm | size : 16K , sha256 : f6839b618fe553ee1399b3100886a8a836693291df6bcc22565109dfb70b7de7 , build time : Wed, 10 Jan 2024 19:50:49 UTC
  
openssh-clients-9.3p2-7.ph5.x86_64.rpm | size : 928K , sha256 : e77e0131130baf111435a376d69714f29f8a985bd0f128278b9c82e318ef2a30 , build time : Wed, 10 Jan 2024 19:50:49 UTC
  
openssh-server-9.3p2-7.ph5.x86_64.rpm | size : 496K , sha256 : 63e22e899adc7dd05d0bb64941bc9e28590dc926b6f7f4306b5e3430954d181c , build time : Wed, 10 Jan 2024 19:50:49 UTC
  
sqlite-3.40.1-3.ph5.x86_64.rpm | size : 808K , sha256 : dbd6aacd45a90aa7206ad7d26be18d9c8b59ee855d699ce7e48553619eb58b18 , build time : Wed, 10 Jan 2024 19:48:46 UTC
  
sqlite-devel-3.40.1-3.ph5.x86_64.rpm | size : 144K , sha256 : 8ed96cd74d90e2374e3d8334b2c7d44424677f842d41995e5f7a24d339c23300 , build time : Wed, 10 Jan 2024 19:48:46 UTC
  
sqlite-libs-3.40.1-3.ph5.x86_64.rpm | size : 656K , sha256 : 53563e3fceb751a7bcef1bb8cd4aa3292e129990aa358a91f41f07ef3132335c , build time : Wed, 10 Jan 2024 19:48:46 UTC
