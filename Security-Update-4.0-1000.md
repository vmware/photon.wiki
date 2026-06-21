



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2026-4.0-1000
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2026-04-17
  
Affected Release: 4.0

## Details
  
Updates of ['python3-ujson', 'python3-pyasn1', 'jq', 'python3-pyOpenSSL'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
python3-pyOpenSSL - ['[CVE-2026-27459](https://nvd.nist.gov/vuln/detail/CVE-2026-27459)']

### Important
  
python3-ujson - ['[CVE-2026-32875](https://nvd.nist.gov/vuln/detail/CVE-2026-32875)', '[CVE-2026-32874](https://nvd.nist.gov/vuln/detail/CVE-2026-32874)']
  
python3-pyasn1 - ['[CVE-2026-23490](https://nvd.nist.gov/vuln/detail/CVE-2026-23490)']
  
jq - ['[CVE-2026-40164](https://nvd.nist.gov/vuln/detail/CVE-2026-40164)', '[CVE-2026-32316](https://nvd.nist.gov/vuln/detail/CVE-2026-32316)']

### Moderate
  
jq - ['[CVE-2026-39956](https://nvd.nist.gov/vuln/detail/CVE-2026-39956)', '[CVE-2026-33948](https://nvd.nist.gov/vuln/detail/CVE-2026-33948)', '[CVE-2026-33947](https://nvd.nist.gov/vuln/detail/CVE-2026-33947)', '[CVE-2026-39979](https://nvd.nist.gov/vuln/detail/CVE-2026-39979)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
python3-ujson-5.4.0-2.ph4.x86_64.rpm | size : 52K , sha256 : 43f28aa35485e93448a3cd34249199fee76a8d9bc4e7d352fb3c1712af25a3fc , build time : Fri, 17 Apr 2026 09:51:22 UTC
  
python3-pyasn1-0.4.8-4.ph4.noarch.rpm | size : 132K , sha256 : b214eaae244670a34b9bc5dd5d577de3d1c4952828d3237e2cf1a6ea1a515b78 , build time : Fri, 17 Apr 2026 09:51:20 UTC
  
jq-1.8.1-2.ph4.x86_64.rpm | size : 232K , sha256 : 4cf5d44cba5c6bfcba8db06e46934b55a9549876c5634c2ceffd0ccf11efbb0c , build time : Fri, 17 Apr 2026 09:51:20 UTC
  
jq-devel-1.8.1-2.ph4.x86_64.rpm | size : 12K , sha256 : 14b09e1da1d7ad9f90730d323545ae46e04f0e8198cec64b820afe0ed15047f0 , build time : Fri, 17 Apr 2026 09:51:20 UTC
  
python3-pyOpenSSL-23.2.0-3.ph4.noarch.rpm | size : 96K , sha256 : 3c7e90b81155d1f950da836fd95b48c6c0e8156203f3c0dfbb80daf3a61618b6 , build time : Fri, 17 Apr 2026 09:51:28 UTC
