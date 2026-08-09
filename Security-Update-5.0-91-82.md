



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-5.0-91-0082
  
Type            : Security
  
Severity        : ['Critical', 'Important']
  
Issue date      : 2023-08-29
  
Affected Release: 5.0-91

## Details
  
Updates of ['nodejs', 'binutils'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
nodejs - ['[CVE-2023-32002](https://nvd.nist.gov/vuln/detail/CVE-2023-32002)']

### Important
  
nodejs - ['[CVE-2023-32559](https://nvd.nist.gov/vuln/detail/CVE-2023-32559)', '[CVE-2023-32006](https://nvd.nist.gov/vuln/detail/CVE-2023-32006)']
  
binutils - ['[CVE-2023-1579](https://nvd.nist.gov/vuln/detail/CVE-2023-1579)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
nodejs-18.17.1-1.ph5.x86_64.rpm | size : 26M , sha256 : 7816a732b13c8e6cbf54f6ce3ffd5c7006fc0f751652d53c696d6cd01d330e99 , build time : Tue, 29 Aug 2023 02:51:16 UTC
  
nodejs-devel-18.17.1-1.ph5.x86_64.rpm | size : 860K , sha256 : e9f28b943d3b4b42b7a32edad15523058b4b293f1a1635a2ec4a95973669e3a5 , build time : Tue, 29 Aug 2023 02:51:16 UTC
  
binutils-2.39-5.ph5.x86_64.rpm | size : 4.6M , sha256 : 37319927505d975572feb91f86e6d2107d0c807e359d7fccb614397b1a3b8827 , build time : Tue, 29 Aug 2023 02:47:50 UTC
  
binutils-devel-2.39-5.ph5.x86_64.rpm | size : 1.2M , sha256 : beef8b9df70a4cd20a61bd4e80d078391fda6e0c75fd15c858b0714801f3c40c , build time : Tue, 29 Aug 2023 02:47:50 UTC
  
binutils-libs-2.39-5.ph5.x86_64.rpm | size : 952K , sha256 : e066373fc5457147192e1e14606c4bdbaa9ed0f57baa997b14ed87e963bb9868 , build time : Tue, 29 Aug 2023 02:47:50 UTC
