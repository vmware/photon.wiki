



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-4.0-0667
  
Type            : Security
  
Severity        : ['Critical', 'Important']
  
Issue date      : 2024-08-15
  
Affected Release: 4.0

## Details
  
Updates of ['postgresql13', 'keepalived', 'postgresql14'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
keepalived - ['[CVE-2024-41184](https://nvd.nist.gov/vuln/detail/CVE-2024-41184)']

### Important
  
postgresql13 - ['[CVE-2024-7348](https://nvd.nist.gov/vuln/detail/CVE-2024-7348)']
  
postgresql14 - ['[CVE-2024-7348](https://nvd.nist.gov/vuln/detail/CVE-2024-7348)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
postgresql13-13.16-1.ph4.x86_64.rpm | size : 5.1M , sha256 : 57c3050f1339ca77c0f78c04a2342a5c3dc77ac19b6ffba3be9791b1a07e3ff3 , build time : Thu, 15 Aug 2024 01:08:04 UTC
  
postgresql13-devel-13.16-1.ph4.x86_64.rpm | size : 1.2M , sha256 : de5b822774af35ee51d7b7eb4bbf3d53509a8ec728f169a9064642076c6c6394 , build time : Thu, 15 Aug 2024 01:08:04 UTC
  
postgresql13-libs-13.16-1.ph4.x86_64.rpm | size : 852K , sha256 : 179774bd4e2339a6ed98d8e72c79ef78a90ecccb5d8976939d66303c03ce6f13 , build time : Thu, 15 Aug 2024 01:08:04 UTC
  
keepalived-2.2.7-2.ph4.x86_64.rpm | size : 396K , sha256 : fd37fc7327da1f33e5ef5d73b185799222444fe25204b46fa59745111a6170bd , build time : Thu, 15 Aug 2024 01:08:03 UTC
  
postgresql14-14.13-1.ph4.x86_64.rpm | size : 5.4M , sha256 : 8cce90b6f540ea0a1428b253162012ea12ccddf40ca633e5119a06f1fd6c066f , build time : Thu, 15 Aug 2024 01:08:04 UTC
  
postgresql14-devel-14.13-1.ph4.x86_64.rpm | size : 1.3M , sha256 : 99fbbdced064a071535fb6ff99b87f8287bacf1cb578f60005ae93a234554490 , build time : Thu, 15 Aug 2024 01:08:04 UTC
  
postgresql14-libs-14.13-1.ph4.x86_64.rpm | size : 876K , sha256 : 57b0336c3cfdac23cef5b570ef932a5639758bbd5108befdfa1837e69530819f , build time : Thu, 15 Aug 2024 01:08:04 UTC
