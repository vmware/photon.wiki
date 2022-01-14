



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2018-0011
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2018-01-11
  
Affected Release: 2.0

## Details
  
Updates of ['linux', 'ruby', 'linux-secure', 'linux-esx', 'glibc', 'linux-aws'] packages of Photon OS have been 
released.
## Affected Packages

### Important
  
ruby - ['[CVE-2017-17405](https://nvd.nist.gov/vuln/detail/CVE-2017-17405)']
  
glibc - ['[CVE-2017-16997](https://nvd.nist.gov/vuln/detail/CVE-2017-16997)']

### Moderate
  
linux - ['[CVE-2017-5753](https://nvd.nist.gov/vuln/detail/CVE-2017-5753)', 
'[CVE-2017-5715](https://nvd.nist.gov/vuln/detail/CVE-2017-5715)']
  
linux-secure - ['[CVE-2017-5753](https://nvd.nist.gov/vuln/detail/CVE-2017-5753)', 
'[CVE-2017-5715](https://nvd.nist.gov/vuln/detail/CVE-2017-5715)']
  
linux-esx - ['[CVE-2017-5753](https://nvd.nist.gov/vuln/detail/CVE-2017-5753)', 
'[CVE-2017-5715](https://nvd.nist.gov/vuln/detail/CVE-2017-5715)']
  
linux-aws - ['[CVE-2017-5753](https://nvd.nist.gov/vuln/detail/CVE-2017-5753)', 
'[CVE-2017-5715](https://nvd.nist.gov/vuln/detail/CVE-2017-5715)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-secure', 'linux-esx', 'glibc', 'linux-aws'] after updating, a reboot is required for
 taking effect.
## Updated Packages Information
