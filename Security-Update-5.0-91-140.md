



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-5.0-91-0140
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2023-11-09
  
Affected Release: 5.0-91

## Details
  
Updates of ['memcached', 'pgbouncer'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
memcached - ['[CVE-2023-46853](https://nvd.nist.gov/vuln/detail/CVE-2023-46853)']

### Important
  
memcached - ['[CVE-2023-46852](https://nvd.nist.gov/vuln/detail/CVE-2023-46852)']

### Moderate
  
pgbouncer - ['[CVE-2021-3672](https://nvd.nist.gov/vuln/detail/CVE-2021-3672)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
memcached-1.6.22-1.ph5.x86_64.rpm | size : 180K , sha256 : ccf1c6a40168ed2e837b7b3cfde6e7637bebbbc1b88c7eabe46924c84c268da2 , build time : Thu, 09 Nov 2023 16:11:14 UTC
  
memcached-devel-1.6.22-1.ph5.x86_64.rpm | size : 52K , sha256 : 8c3ea1dfcd4bfd56b67a2cf30990d4d8acb8db4b1baa284fdb609f6345118749 , build time : Thu, 09 Nov 2023 16:11:14 UTC
  
pgbouncer-1.17.0-4.ph5.x86_64.rpm | size : 228K , sha256 : 0de0a47f9823392fc4ca591ff41978cbb0f338640c425324a4d69f3bb90020b0 , build time : Thu, 09 Nov 2023 16:11:15 UTC
