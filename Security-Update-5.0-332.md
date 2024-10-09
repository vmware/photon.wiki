



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-5.0-0332
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2024-07-25
  
Affected Release: 5.0

## Details
  
Updates of ['python3-setuptools', 'shim-signed'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
shim-signed - ['[CVE-2023-40547](https://nvd.nist.gov/vuln/detail/CVE-2023-40547)']

### Important
  
python3-setuptools - ['[CVE-2024-6345](https://nvd.nist.gov/vuln/detail/CVE-2024-6345)']
  
shim-signed - ['[CVE-2023-40551](https://nvd.nist.gov/vuln/detail/CVE-2023-40551)', '[CVE-2023-40548](https://nvd.nist.gov/vuln/detail/CVE-2023-40548)', '[CVE-2022-28737](https://nvd.nist.gov/vuln/detail/CVE-2022-28737)']

### Moderate
  
shim-signed - ['[CVE-2023-40546](https://nvd.nist.gov/vuln/detail/CVE-2023-40546)', '[CVE-2023-40549](https://nvd.nist.gov/vuln/detail/CVE-2023-40549)', '[CVE-2023-40550](https://nvd.nist.gov/vuln/detail/CVE-2023-40550)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
python3-setuptools-69.0.3-4.ph5.noarch.rpm | size : 1.3M , sha256 : 8cf1706d71fe653328b5e073881dfee0916d47764a729cc390778f6527ff233d , build time : Thu, 25 Jul 2024 14:59:59 UTC
  
python3-setuptools-wheel-69.0.3-4.ph5.noarch.rpm | size : 716K , sha256 : 02763e9a0a340796a1884bf300c82d1f587e3b97a7e740412ca9ea77877f45c4 , build time : Thu, 25 Jul 2024 14:59:59 UTC
  
shim-signed-15.8-2.ph5.x86_64.rpm | size : 360K , sha256 : 801596fc8161f21461831677bd8b80e27a20f79a8410baf1cc0da32c2fba7236 , build time : Thu, 25 Jul 2024 15:03:30 UTC
