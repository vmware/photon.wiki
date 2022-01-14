



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2018-0016
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2018-02-14
  
Affected Release: 2.0

## Details
  
Updates of ['linux', 'linux-secure', 'linux-esx', 'libtiff', 'postgresql', 'curl', 'binutils', 'linux-aws'] packages of 
Photon OS have been released.
## Affected Packages

### Critical
  
curl - ['[CVE-2017-8817](https://nvd.nist.gov/vuln/detail/CVE-2017-8817)', 
'[CVE-2017-8816](https://nvd.nist.gov/vuln/detail/CVE-2017-8816)', 
'[CVE-2018-1000007](https://nvd.nist.gov/vuln/detail/CVE-2018-1000007)']

### Important
  
linux - ['[CVE-2018-5344](https://nvd.nist.gov/vuln/detail/CVE-2018-5344)', 
'[CVE-2018-1000028](https://nvd.nist.gov/vuln/detail/CVE-2018-1000028)']
  
linux-secure - ['[CVE-2018-5344](https://nvd.nist.gov/vuln/detail/CVE-2018-5344)', 
'[CVE-2018-1000028](https://nvd.nist.gov/vuln/detail/CVE-2018-1000028)']
  
linux-esx - ['[CVE-2018-5344](https://nvd.nist.gov/vuln/detail/CVE-2018-5344)', 
'[CVE-2018-1000028](https://nvd.nist.gov/vuln/detail/CVE-2018-1000028)']
  
postgresql - ['[CVE-2018-1053](https://nvd.nist.gov/vuln/detail/CVE-2018-1053)']

### Moderate
  
linux - ['[CVE-2017-16911](https://nvd.nist.gov/vuln/detail/CVE-2017-16911)']
  
linux-secure - ['[CVE-2017-16911](https://nvd.nist.gov/vuln/detail/CVE-2017-16911)']
  
linux-esx - ['[CVE-2017-16911](https://nvd.nist.gov/vuln/detail/CVE-2017-16911)']
  
libtiff - ['[CVE-2017-9935](https://nvd.nist.gov/vuln/detail/CVE-2017-9935)']
  
postgresql - ['[CVE-2018-1052](https://nvd.nist.gov/vuln/detail/CVE-2018-1052)']
  
binutils - ['[CVE-2017-14933](https://nvd.nist.gov/vuln/detail/CVE-2017-14933)', 
'[CVE-2017-14974](https://nvd.nist.gov/vuln/detail/CVE-2017-14974)', 
'[CVE-2017-14934](https://nvd.nist.gov/vuln/detail/CVE-2017-14934)', 
'[CVE-2017-14932](https://nvd.nist.gov/vuln/detail/CVE-2017-14932)', 
'[CVE-2017-17123](https://nvd.nist.gov/vuln/detail/CVE-2017-17123)', 
'[CVE-2017-14930](https://nvd.nist.gov/vuln/detail/CVE-2017-14930)', 
'[CVE-2017-17080](https://nvd.nist.gov/vuln/detail/CVE-2017-17080)', 
'[CVE-2017-14940](https://nvd.nist.gov/vuln/detail/CVE-2017-14940)', 
'[CVE-2017-14939](https://nvd.nist.gov/vuln/detail/CVE-2017-14939)', 
'[CVE-2017-14938](https://nvd.nist.gov/vuln/detail/CVE-2017-14938)']
  
linux-aws - ['[CVE-2017-16911](https://nvd.nist.gov/vuln/detail/CVE-2017-16911)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-secure', 'linux-esx', 'linux-aws'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
