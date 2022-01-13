



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-0060
  
Type            : Security
  
Severity        : ['Critical', 'Important']
  
Issue date      : 2021-07-13
  
Affected Release: 4.0

## Details
  
Updates of ['rubygem-bundler', 'zeromq', 'python3-urllib3'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
zeromq - ['[CVE-2020-36400](https://nvd.nist.gov/vuln/detail/CVE-2020-36400)']

### Important
  
rubygem-bundler - ['[CVE-2019-3881](https://nvd.nist.gov/vuln/detail/CVE-2019-3881)', 
'[CVE-2020-36327](https://nvd.nist.gov/vuln/detail/CVE-2020-36327)']
  
python3-urllib3 - ['[CVE-2021-33503](https://nvd.nist.gov/vuln/detail/CVE-2021-33503)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
rubygem-bundler-2.2.21-1.ph4.x86_64.rpm | size : 1.4M , sha256 : 
3a0ea34ccbc4841538ffda98cb86a613bc51b3d7cfd9338a8f1d35b6fdc36c4d , build time : Mon, 12 Jul 2021 02:51:09 UTC
  
zeromq-4.3.4-1.ph4.x86_64.rpm | size : 960K , sha256 : e887f75b581b58d1d68f0f76b8aa9ad7633b29a7745f537f6511ce06affffda1 
, build time : Mon, 12 Jul 2021 02:50:53 UTC
  
zeromq-devel-4.3.4-1.ph4.aarch64.rpm | size : 168K , sha256 : 
f3e4b5a71bd15cf781e6548f6e36a3029caa0fe422a0c0e6b64ea705df67c6ab , build time : Mon, 12 Jul 2021 02:53:00 UTC
  
python3-urllib3-1.25.11-2.ph4.noarch.rpm | size : 184K , sha256 : 
dcef4cbe3820e37a638a44aac4ea7b56ed3560e2da0c189950ae9802034c1b99 , build time : Mon, 12 Jul 2021 02:51:09 UTC
