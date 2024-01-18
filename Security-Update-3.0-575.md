



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-3.0-0575
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2023-05-05
  
Affected Release: 3.0

## Details
  
Updates of ['go', 'dmidecode', 'freetype2'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
go - ['[CVE-2023-24540](https://nvd.nist.gov/vuln/detail/CVE-2023-24540)']

### Important
  
go - ['[CVE-2023-29013](https://nvd.nist.gov/vuln/detail/CVE-2023-29013)', '[CVE-2023-29400](https://nvd.nist.gov/vuln/detail/CVE-2023-29400)', '[CVE-2023-24539](https://nvd.nist.gov/vuln/detail/CVE-2023-24539)']
  
dmidecode - ['[CVE-2023-30630](https://nvd.nist.gov/vuln/detail/CVE-2023-30630)']

### Moderate
  
freetype2 - ['[CVE-2023-2004](https://nvd.nist.gov/vuln/detail/CVE-2023-2004)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
go-1.20.4-1.ph3.x86_64.rpm | size : 96M , sha256 : fa83696502ec1bda29b06fb42d9dad866fa32cd5ce736f1d8825effc2055f091 , build time : Thu, 04 May 2023 16:15:53 UTC
  
go-md2man-2.0.0-20.ph3.x86_64.rpm | size : 808K , sha256 : 44e66acb992a274b3f74f03225bdd65461461108ea5842728802f4cd7eebc67a , build time : Thu, 04 May 2023 16:17:01 UTC
  
dmidecode-3.5-1.ph3.x86_64.rpm | size : 100K , sha256 : 193e0cc6bf8013a17cd448c345ea9287988643ead5ed9d7fd49855f3ecb0dbdb , build time : Thu, 04 May 2023 16:13:08 UTC
  
freetype2-2.9.1-5.ph3.x86_64.rpm | size : 360K , sha256 : 53ce61746d27050c321457ebdee7f2ede14d4f1a668591dff874d3fdd4c2b32b , build time : Thu, 04 May 2023 16:13:28 UTC
  
freetype2-devel-2.9.1-5.ph3.x86_64.rpm | size : 196K , sha256 : 0dd3f3d5b658c7ad94978a6c3ea413a9a410a3a730358c5007cc5afdc0fc0c74 , build time : Thu, 04 May 2023 16:13:28 UTC
