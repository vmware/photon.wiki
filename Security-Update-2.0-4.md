



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2017-0004
  
Type            : Security
  
Severity        : ['Critical', 'Moderate']
  
Issue date      : 2017-12-06
  
Affected Release: 2.0

## Details
  
Updates of ['linux', 'linux-secure', 'linux-esx', 'libtiff', 'curl', 'linux-aws'] packages of Photon OS have been 
released.
## Affected Packages

### Critical
  
curl - ['[CVE-2017-1000257](https://nvd.nist.gov/vuln/detail/CVE-2017-1000257)']

### Moderate
  
linux - ['[CVE-2017-16537](https://nvd.nist.gov/vuln/detail/CVE-2017-16537)', 
'[CVE-2017-16528](https://nvd.nist.gov/vuln/detail/CVE-2017-16528)', 
'[CVE-2017-16646](https://nvd.nist.gov/vuln/detail/CVE-2017-16646)', 
'[CVE-2017-16532](https://nvd.nist.gov/vuln/detail/CVE-2017-16532)']
  
linux-secure - ['[CVE-2017-16537](https://nvd.nist.gov/vuln/detail/CVE-2017-16537)', 
'[CVE-2017-16528](https://nvd.nist.gov/vuln/detail/CVE-2017-16528)', 
'[CVE-2017-16646](https://nvd.nist.gov/vuln/detail/CVE-2017-16646)', 
'[CVE-2017-16532](https://nvd.nist.gov/vuln/detail/CVE-2017-16532)']
  
linux-esx - ['[CVE-2017-16537](https://nvd.nist.gov/vuln/detail/CVE-2017-16537)', 
'[CVE-2017-16528](https://nvd.nist.gov/vuln/detail/CVE-2017-16528)', 
'[CVE-2017-16646](https://nvd.nist.gov/vuln/detail/CVE-2017-16646)', 
'[CVE-2017-16532](https://nvd.nist.gov/vuln/detail/CVE-2017-16532)']
  
libtiff - ['[CVE-2017-13727](https://nvd.nist.gov/vuln/detail/CVE-2017-13727)', 
'[CVE-2017-13726](https://nvd.nist.gov/vuln/detail/CVE-2017-13726)']
  
linux-aws - ['[CVE-2017-16537](https://nvd.nist.gov/vuln/detail/CVE-2017-16537)', 
'[CVE-2017-16528](https://nvd.nist.gov/vuln/detail/CVE-2017-16528)', 
'[CVE-2017-16646](https://nvd.nist.gov/vuln/detail/CVE-2017-16646)', 
'[CVE-2017-16532](https://nvd.nist.gov/vuln/detail/CVE-2017-16532)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-secure', 'linux-esx', 'linux-aws'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
