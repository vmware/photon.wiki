



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-5.0-91-0078
  
Type            : Security
  
Severity        : ['Critical', 'Important']
  
Issue date      : 2023-08-24
  
Affected Release: 5.0-91

## Details
  
Updates of ['grpc', 'libarchive', 'nginx'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
libarchive - ['[CVE-2022-36227](https://nvd.nist.gov/vuln/detail/CVE-2022-36227)']

### Important
  
grpc - ['[CVE-2023-33953](https://nvd.nist.gov/vuln/detail/CVE-2023-33953)']
  
nginx - ['[CVE-2022-41742](https://nvd.nist.gov/vuln/detail/CVE-2022-41742)', '[CVE-2022-41741](https://nvd.nist.gov/vuln/detail/CVE-2022-41741)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
grpc-1.54.3-1.ph5.x86_64.rpm | size : 5.3M , sha256 : bf5fc93738e736df432112198c34193a414a7c655de3c397b5a11af205d70737 , build time : Thu, 24 Aug 2023 12:18:26 UTC
  
grpc-devel-1.54.3-1.ph5.x86_64.rpm | size : 844K , sha256 : fd9b41463985bacdb4ec54fbf1c8440d5e9d336b9c8dc94f629b08e9f594051e , build time : Thu, 24 Aug 2023 12:18:26 UTC
  
libarchive-3.7.1-1.ph5.x86_64.rpm | size : 384K , sha256 : 410917e011ad4e429639ae6e9604c6e4839015c1f41359f802b948ea21cbbdad , build time : Thu, 24 Aug 2023 12:16:05 UTC
  
libarchive-devel-3.7.1-1.ph5.x86_64.rpm | size : 168K , sha256 : ff10b5e7888d17ab1d3a98183a5aaee0055e897e3fb8cbdaa81f1e058480b49d , build time : Thu, 24 Aug 2023 12:16:05 UTC
  
nginx-1.25.2-1.ph5.x86_64.rpm | size : 728K , sha256 : 4ff75e6fbadfd24d1cca1a1e1c386d2d6e174ce305e1983424ddacc32fe9dd5d , build time : Thu, 24 Aug 2023 12:18:32 UTC
