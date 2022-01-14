



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2018-0033
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2018-04-02
  
Affected Release: 2.0

## Details
  
Updates of ['linux-secure', 'linux-esx', 'linux', 'linux-aws'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-aws - ['[CVE-2017-18222](https://nvd.nist.gov/vuln/detail/CVE-2017-18222)']

### Moderate
  
linux-secure - ['[CVE-2018-5803](https://nvd.nist.gov/vuln/detail/CVE-2018-5803)']
  
linux-esx - ['[CVE-2018-5803](https://nvd.nist.gov/vuln/detail/CVE-2018-5803)']
  
linux - ['[CVE-2018-5803](https://nvd.nist.gov/vuln/detail/CVE-2018-5803)']
  
linux-aws - ['[CVE-2018-1066](https://nvd.nist.gov/vuln/detail/CVE-2018-1066)', 
'[CVE-2018-5803](https://nvd.nist.gov/vuln/detail/CVE-2018-5803)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-secure', 'linux-esx', 'linux', 'linux-aws'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
