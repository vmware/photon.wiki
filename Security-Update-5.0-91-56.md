



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-5.0-91-0056
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate', 'Low']
  
Issue date      : 2023-07-24
  
Affected Release: 5.0-91

## Details
  
Updates of ['mysql', 'openresty'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
mysql - ['[CVE-2021-3520](https://nvd.nist.gov/vuln/detail/CVE-2021-3520)']

### Important
  
mysql - ['[CVE-2019-17543](https://nvd.nist.gov/vuln/detail/CVE-2019-17543)']
  
openresty - ['[CVE-2022-41742](https://nvd.nist.gov/vuln/detail/CVE-2022-41742)', '[CVE-2022-41741](https://nvd.nist.gov/vuln/detail/CVE-2022-41741)']

### Moderate
  
mysql - ['[CVE-2023-22053](https://nvd.nist.gov/vuln/detail/CVE-2023-22053)', '[CVE-2023-22008](https://nvd.nist.gov/vuln/detail/CVE-2023-22008)', '[CVE-2023-22058](https://nvd.nist.gov/vuln/detail/CVE-2023-22058)', '[CVE-2023-22005](https://nvd.nist.gov/vuln/detail/CVE-2023-22005)', '[CVE-2023-22046](https://nvd.nist.gov/vuln/detail/CVE-2023-22046)', '[CVE-2023-22054](https://nvd.nist.gov/vuln/detail/CVE-2023-22054)', '[CVE-2023-22057](https://nvd.nist.gov/vuln/detail/CVE-2023-22057)', '[CVE-2023-22033](https://nvd.nist.gov/vuln/detail/CVE-2023-22033)', '[CVE-2023-22056](https://nvd.nist.gov/vuln/detail/CVE-2023-22056)']

### Low
  
mysql - ['[CVE-2023-22038](https://nvd.nist.gov/vuln/detail/CVE-2023-22038)', '[CVE-2023-22048](https://nvd.nist.gov/vuln/detail/CVE-2023-22048)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
mysql-8.0.34-1.ph5.x86_64.rpm | size : 35M , sha256 : c0b0f8d728aaf25494301ebbc23ad852480ac348b9cbafb69aab350dd7da1642 , build time : Mon, 24 Jul 2023 02:53:59 UTC
  
mysql-devel-8.0.34-1.ph5.x86_64.rpm | size : 1.7M , sha256 : 681ae952074aee0746f4c4032e14715aaf2292d423bf171458961fd19e45c691 , build time : Mon, 24 Jul 2023 02:53:59 UTC
  
mysql-icu-data-files-8.0.34-1.ph5.x86_64.rpm | size : 12K , sha256 : bf5393b33d4aa45f493199a2f51ebb604c08d2cd84b4c34ebbb9e6391ad0b77a , build time : Mon, 24 Jul 2023 02:53:59 UTC
  
openresty-1.21.4.1-8.ph5.x86_64.rpm | size : 1.3M , sha256 : ff226845c783b550a1a0925fbc64026bb142dbe694d34af5b83224bac3dabed5 , build time : Mon, 24 Jul 2023 02:53:53 UTC
  
openresty-doc-1.21.4.1-8.ph5.noarch.rpm | size : 544K , sha256 : a2264b7a6a457915619ca4b6a503f512f2c08b8beae8b6b75f766ae0a8819b0f , build time : Mon, 24 Jul 2023 02:53:53 UTC
  
openresty-opm-1.21.4.1-8.ph5.noarch.rpm | size : 24K , sha256 : 54b96aec060605fb5a27f61382494b3ad1d17981c4d68de1adf59a398bff1336 , build time : Mon, 24 Jul 2023 02:53:53 UTC
  
openresty-resty-1.21.4.1-8.ph5.noarch.rpm | size : 16K , sha256 : 4c869bb7965e643cf82aeb5d28a12f875eb55bf85194695227fc9ae402486665 , build time : Mon, 24 Jul 2023 02:53:53 UTC
