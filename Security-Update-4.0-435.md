



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-4.0-0435
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate', 'Low']
  
Issue date      : 2023-07-24
  
Affected Release: 4.0

## Details
  
Updates of ['openresty', 'mysql'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
mysql - ['[CVE-2021-3520](https://nvd.nist.gov/vuln/detail/CVE-2021-3520)']

### Important
  
openresty - ['[CVE-2022-41742](https://nvd.nist.gov/vuln/detail/CVE-2022-41742)', '[CVE-2022-41741](https://nvd.nist.gov/vuln/detail/CVE-2022-41741)']
  
mysql - ['[CVE-2019-17543](https://nvd.nist.gov/vuln/detail/CVE-2019-17543)', '[CVE-2022-4899](https://nvd.nist.gov/vuln/detail/CVE-2022-4899)']

### Moderate
  
mysql - ['[CVE-2023-22046](https://nvd.nist.gov/vuln/detail/CVE-2023-22046)', '[CVE-2023-22053](https://nvd.nist.gov/vuln/detail/CVE-2023-22053)', '[CVE-2023-22008](https://nvd.nist.gov/vuln/detail/CVE-2023-22008)', '[CVE-2023-22057](https://nvd.nist.gov/vuln/detail/CVE-2023-22057)', '[CVE-2023-22056](https://nvd.nist.gov/vuln/detail/CVE-2023-22056)', '[CVE-2023-22054](https://nvd.nist.gov/vuln/detail/CVE-2023-22054)']

### Low
  
mysql - ['[CVE-2023-22033](https://nvd.nist.gov/vuln/detail/CVE-2023-22033)', '[CVE-2023-22005](https://nvd.nist.gov/vuln/detail/CVE-2023-22005)', '[CVE-2023-22058](https://nvd.nist.gov/vuln/detail/CVE-2023-22058)', '[CVE-2023-22038](https://nvd.nist.gov/vuln/detail/CVE-2023-22038)', '[CVE-2023-22048](https://nvd.nist.gov/vuln/detail/CVE-2023-22048)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
openresty-1.21.4.1-3.ph4.x86_64.rpm | size : 1.3M , sha256 : 87297b5f3baadcb70ca706f1806762fa20b5ab7b4616374e98947389d9245de1 , build time : Mon, 24 Jul 2023 02:57:17 UTC
  
openresty-doc-1.21.4.1-3.ph4.noarch.rpm | size : 544K , sha256 : 13fd37e13d2ebd6eaff36b736482bc28ffd83581f11ee9c6adc44c139dec5bd7 , build time : Mon, 24 Jul 2023 02:57:17 UTC
  
openresty-opm-1.21.4.1-3.ph4.noarch.rpm | size : 24K , sha256 : ab034af3449fafcb797aaf92d88ac8a26d0fddd9cc36a237850707e1ee5cf74a , build time : Mon, 24 Jul 2023 02:57:17 UTC
  
openresty-resty-1.21.4.1-3.ph4.noarch.rpm | size : 16K , sha256 : a81466663c6493519d3119d165aebeb0048b183ea3717a89f816b729afcd563e , build time : Mon, 24 Jul 2023 02:57:17 UTC
  
mysql-8.0.34-1.ph4.x86_64.rpm | size : 35M , sha256 : cf4d78c52dd3ec6c3f5a9019ce041e88d46d5482e7f4c9ff1c348529ad6fa0e0 , build time : Mon, 24 Jul 2023 02:57:27 UTC
  
mysql-devel-8.0.34-1.ph4.x86_64.rpm | size : 1.7M , sha256 : 1bb2d8baa8daa669020a7106e21da5c2d02d40c108c658a5684ca8c714a551d2 , build time : Mon, 24 Jul 2023 02:57:27 UTC
  
mysql-icu-data-files-8.0.34-1.ph4.x86_64.rpm | size : 12K , sha256 : 82d80ea9f46c510c5b6e148953ab33bf4ed5fda680a824a129603fae724c294d , build time : Mon, 24 Jul 2023 02:57:27 UTC
