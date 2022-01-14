



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2018-0072
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2018-07-18
  
Affected Release: 2.0

## Details
  
Updates of ['linux-secure', 'linux-esx', 'linux', 'linux-aws'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-secure - ['[CVE-2017-18249](https://nvd.nist.gov/vuln/detail/CVE-2017-18249)']
  
linux-esx - ['[CVE-2017-18249](https://nvd.nist.gov/vuln/detail/CVE-2017-18249)']
  
linux - ['[CVE-2017-18249](https://nvd.nist.gov/vuln/detail/CVE-2017-18249)']

### Moderate
  
linux-secure - ['[CVE-2018-10323](https://nvd.nist.gov/vuln/detail/CVE-2018-10323)', 
'[CVE-2017-18232](https://nvd.nist.gov/vuln/detail/CVE-2017-18232)']
  
linux-esx - ['[CVE-2018-10323](https://nvd.nist.gov/vuln/detail/CVE-2018-10323)', 
'[CVE-2017-18232](https://nvd.nist.gov/vuln/detail/CVE-2017-18232)']
  
linux - ['[CVE-2018-10323](https://nvd.nist.gov/vuln/detail/CVE-2018-10323)', 
'[CVE-2017-18232](https://nvd.nist.gov/vuln/detail/CVE-2017-18232)']
  
linux-aws - ['[CVE-2017-18232](https://nvd.nist.gov/vuln/detail/CVE-2017-18232)', 
'[CVE-2018-10323](https://nvd.nist.gov/vuln/detail/CVE-2018-10323)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-secure', 'linux-esx', 'linux', 'linux-aws'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
