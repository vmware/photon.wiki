



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2018-0064
  
Type            : Security
  
Severity        : ['Critical', 'Moderate']
  
Issue date      : 2018-06-29
  
Affected Release: 2.0

## Details
  
Updates of ['binutils', 'glibc'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
glibc - ['[CVE-2017-18269](https://nvd.nist.gov/vuln/detail/CVE-2017-18269)']

### Moderate
  
binutils - ['[CVE-2018-6872](https://nvd.nist.gov/vuln/detail/CVE-2018-6872)', 
'[CVE-2018-7569](https://nvd.nist.gov/vuln/detail/CVE-2018-7569)', 
'[CVE-2018-7568](https://nvd.nist.gov/vuln/detail/CVE-2018-7568)', 
'[CVE-2018-7642](https://nvd.nist.gov/vuln/detail/CVE-2018-7642)', 
'[CVE-2018-10535](https://nvd.nist.gov/vuln/detail/CVE-2018-10535)', 
'[CVE-2018-8945](https://nvd.nist.gov/vuln/detail/CVE-2018-8945)', 
'[CVE-2018-6759](https://nvd.nist.gov/vuln/detail/CVE-2018-6759)', 
'[CVE-2018-10372](https://nvd.nist.gov/vuln/detail/CVE-2018-10372)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['glibc'] after updating, a reboot is required for taking effect.
## Updated Packages Information
