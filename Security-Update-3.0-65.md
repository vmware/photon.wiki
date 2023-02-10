



# Moderate Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2020-3.0-0065
  
Type            : Security
  
Severity        : ['Moderate']
  
Issue date      : 2020-03-03
  
Affected Release: 3.0

## Details
  
Updates of ['linux', 'linux-esx', 'cloud-init', 'linux-secure', 'linux-aws'] packages of Photon OS have been released.
## Affected Packages

### Moderate
  
linux - ['[CVE-2019-16234](https://nvd.nist.gov/vuln/detail/CVE-2019-16234)']
  
linux-esx - ['[CVE-2019-16234](https://nvd.nist.gov/vuln/detail/CVE-2019-16234)']
  
cloud-init - ['[CVE-2020-8631](https://nvd.nist.gov/vuln/detail/CVE-2020-8631)']
  
linux-secure - ['[CVE-2019-16234](https://nvd.nist.gov/vuln/detail/CVE-2019-16234)']
  
linux-aws - ['[CVE-2019-16234](https://nvd.nist.gov/vuln/detail/CVE-2019-16234)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx', 'linux-secure', 'linux-aws'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
cloud-init-19.1-6.ph3.noarch.rpm | size : 1.2M , sha256 : 
4f3c09b5b318d43f38552135fbcd56df15242f40652492195e51c81ec303d5d6 , build time : Tue, 03 Mar 2020 03:15:55 UTC
