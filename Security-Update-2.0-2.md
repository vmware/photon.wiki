



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2017-0002
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2017-11-17
  
Affected Release: 2.0

## Details
  
Updates of ['systemd', 'curl', 'go', 'libtiff', 'bash'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
go - ['[CVE-2017-15041](https://nvd.nist.gov/vuln/detail/CVE-2017-15041)']

### Important
  
systemd - ['[CVE-2017-15908](https://nvd.nist.gov/vuln/detail/CVE-2017-15908)']
  
curl - ['[CVE-2017-1000254](https://nvd.nist.gov/vuln/detail/CVE-2017-1000254)']

### Moderate
  
curl - ['[CVE-2017-1000099](https://nvd.nist.gov/vuln/detail/CVE-2017-1000099)', 
'[CVE-2017-1000100](https://nvd.nist.gov/vuln/detail/CVE-2017-1000100)', 
'[CVE-2017-1000101](https://nvd.nist.gov/vuln/detail/CVE-2017-1000101)']
  
go - ['[CVE-2017-8932](https://nvd.nist.gov/vuln/detail/CVE-2017-8932)']
  
libtiff - ['[CVE-2017-12944](https://nvd.nist.gov/vuln/detail/CVE-2017-12944)']
  
bash - ['[CVE-2016-9401](https://nvd.nist.gov/vuln/detail/CVE-2016-9401)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['systemd'] after updating, a reboot is required for taking effect.
## Updated Packages Information
