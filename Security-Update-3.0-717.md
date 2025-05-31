



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-3.0-0717
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2024-01-25
  
Affected Release: 3.0

## Details
  
Updates of ['gnutls', 'ansible', 'powershell'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
powershell - ['[CVE-2024-0057](https://nvd.nist.gov/vuln/detail/CVE-2024-0057)']

### Important
  
gnutls - ['[CVE-2024-0567](https://nvd.nist.gov/vuln/detail/CVE-2024-0567)']

### Moderate
  
gnutls - ['[CVE-2024-0553](https://nvd.nist.gov/vuln/detail/CVE-2024-0553)']
  
ansible - ['[CVE-2023-5115](https://nvd.nist.gov/vuln/detail/CVE-2023-5115)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
gnutls-3.6.16-6.ph3.x86_64.rpm | size : 1.5M , sha256 : facc32b893a88349b4b76a6e1a357fe3f960a1cc5ed7007c0b332b78a1a20bd8 , build time : Thu, 25 Jan 2024 02:19:34 UTC
  
gnutls-devel-3.6.16-6.ph3.x86_64.rpm | size : 1.2M , sha256 : 48e0ae646f4b548ec78e33c3ffac651e1310d32fb191b178a5764fe99fe8777c , build time : Thu, 25 Jan 2024 02:19:34 UTC
  
ansible-2.11.12-2.ph3.noarch.rpm | size : 3.6M , sha256 : 3be86bbbcd552c41e842d0862babc04cb75c1141acf279efe92b3451e4c8be99 , build time : Thu, 25 Jan 2024 02:18:10 UTC
  
ansible-devel-2.11.12-2.ph3.noarch.rpm | size : 12K , sha256 : 26866c9640090804903db1a47039a0ee4beb0234171bd6950fb60c789428fd20 , build time : Thu, 25 Jan 2024 02:18:10 UTC
  
powershell-7.2.18-1.ph3.x86_64.rpm | size : 68M , sha256 : 19bb8725bdf74dbf5996b4ba00c24068269a3fd101c288cd8ca054a978c9e3c9 , build time : Thu, 25 Jan 2024 02:24:04 UTC
