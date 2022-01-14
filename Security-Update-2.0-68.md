



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2018-0068
  
Type            : Security
  
Severity        : ['Critical', 'Moderate']
  
Issue date      : 2018-07-09
  
Affected Release: 2.0

## Details
  
Updates of ['linux', 'linux-secure', 'linux-esx', 'curl', 'linux-aws'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
curl - ['[CVE-2018-1000300](https://nvd.nist.gov/vuln/detail/CVE-2018-1000300)', 
'[CVE-2018-1000301](https://nvd.nist.gov/vuln/detail/CVE-2018-1000301)']

### Moderate
  
linux - ['[CVE-2018-1118](https://nvd.nist.gov/vuln/detail/CVE-2018-1118)']
  
linux-secure - ['[CVE-2018-1118](https://nvd.nist.gov/vuln/detail/CVE-2018-1118)']
  
linux-esx - ['[CVE-2018-1118](https://nvd.nist.gov/vuln/detail/CVE-2018-1118)']
  
linux-aws - ['[CVE-2018-1118](https://nvd.nist.gov/vuln/detail/CVE-2018-1118)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-secure', 'linux-esx', 'linux-aws'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
