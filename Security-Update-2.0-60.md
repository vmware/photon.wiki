



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2018-0060
  
Type            : Security
  
Severity        : ['Critical', 'Moderate']
  
Issue date      : 2018-06-21
  
Affected Release: 2.0

## Details
  
Updates of ['libtiff', 'libsoup', 'glibc'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
libsoup - ['[CVE-2017-2885](https://nvd.nist.gov/vuln/detail/CVE-2017-2885)']

### Moderate
  
libtiff - ['[CVE-2018-10963](https://nvd.nist.gov/vuln/detail/CVE-2018-10963)']
  
glibc - ['[CVE-2017-15671](https://nvd.nist.gov/vuln/detail/CVE-2017-15671)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['glibc'] after updating, a reboot is required for taking effect.
## Updated Packages Information
