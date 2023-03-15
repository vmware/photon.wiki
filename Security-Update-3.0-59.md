



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2020-3.0-0059
  
Type            : Security
  
Severity        : ['Important', 'Low']
  
Issue date      : 2020-02-20
  
Affected Release: 3.0

## Details
  
Updates of ['ipmitool', 'systemd'] packages of Photon OS have been released.
## Affected Packages

### Important
  
ipmitool - ['[CVE-2020-5208](https://nvd.nist.gov/vuln/detail/CVE-2020-5208)']

### Low
  
systemd - ['[CVE-2019-20386](https://nvd.nist.gov/vuln/detail/CVE-2019-20386)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['systemd'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
ipmitool-1.8.18-2.ph3.x86_64.rpm | size : 612K , sha256 : 
dd029fb4ca3163624143650fcbce75a33612aff2288a5dddb22a3ed00c4bc37e , build time : Wed, 19 Feb 2020 03:16:29 UTC
