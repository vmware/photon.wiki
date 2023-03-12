



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2022-3.0-0487
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2022-11-15
  
Affected Release: 3.0

## Details
  
Updates of ['go', 'systemd'] packages of Photon OS have been released.
## Affected Packages

### Important
  
go - ['[CVE-2022-41716](https://nvd.nist.gov/vuln/detail/CVE-2022-41716)']

### Moderate
  
systemd - ['[CVE-2022-3821](https://nvd.nist.gov/vuln/detail/CVE-2022-3821)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['systemd'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
go-1.18.8-1.ph3.x86_64.rpm | size : 142M , sha256 : 441e7f89828948eba5d0fa6893b606af69be79597556bb83f6922354f88f5cdc , 
build time : Mon, 14 Nov 2022 18:33:28 UTC
  
go-md2man-2.0.0-17.ph3.x86_64.rpm | size : 780K , sha256 : 
476395b7cbc48936300c88bc18ebc49fa564587a4c27774f41095ccbeb88c50e , build time : Mon, 14 Nov 2022 18:35:49 UTC
  
systemd-239-45.ph3.x86_64.rpm | size : 6.6M , sha256 : c9b3f849a98e8b318dddb4391c074ab99b34d8069650473ba432fe3f1a02846b 
, build time : Mon, 14 Nov 2022 18:31:11 UTC
  
systemd-devel-239-45.ph3.x86_64.rpm | size : 296K , sha256 : 
63d131fddcb66e0c48a65bea8fb2858245d4e6b4d54a37c9ed82d0072b233a47 , build time : Mon, 14 Nov 2022 18:31:11 UTC
  
systemd-lang-239-45.ph3.x86_64.rpm | size : 100K , sha256 : 
c17f0b0468f7cd9a176023a809e053e86f15634be79c4b80ab3a30cf88a5b33c , build time : Mon, 14 Nov 2022 18:31:11 UTC
