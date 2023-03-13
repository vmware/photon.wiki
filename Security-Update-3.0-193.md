



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-3.0-0193
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2021-02-12
  
Affected Release: 3.0

## Details
  
Updates of ['glibc', 'linux-rt', 'linux-aws', 'linux-secure', 'linux-esx', 'linux', 'cassandra'] packages of Photon OS 
have been released.
## Affected Packages

### Important
  
glibc - ['[CVE-2021-3326](https://nvd.nist.gov/vuln/detail/CVE-2021-3326)']
  
linux-rt - ['[CVE-2021-3347](https://nvd.nist.gov/vuln/detail/CVE-2021-3347)', 
'[CVE-2021-3348](https://nvd.nist.gov/vuln/detail/CVE-2021-3348)']
  
linux-aws - ['[CVE-2021-3347](https://nvd.nist.gov/vuln/detail/CVE-2021-3347)', 
'[CVE-2021-3348](https://nvd.nist.gov/vuln/detail/CVE-2021-3348)']
  
linux-secure - ['[CVE-2021-3347](https://nvd.nist.gov/vuln/detail/CVE-2021-3347)', 
'[CVE-2021-3348](https://nvd.nist.gov/vuln/detail/CVE-2021-3348)']
  
linux-esx - ['[CVE-2021-3347](https://nvd.nist.gov/vuln/detail/CVE-2021-3347)', 
'[CVE-2021-3348](https://nvd.nist.gov/vuln/detail/CVE-2021-3348)']
  
linux - ['[CVE-2021-3347](https://nvd.nist.gov/vuln/detail/CVE-2021-3347)', 
'[CVE-2021-3348](https://nvd.nist.gov/vuln/detail/CVE-2021-3348)']
  
cassandra - ['[CVE-2020-17516](https://nvd.nist.gov/vuln/detail/CVE-2020-17516)']

### Moderate
  
linux-rt - ['[CVE-2020-36158](https://nvd.nist.gov/vuln/detail/CVE-2020-36158)', 
'[CVE-2020-27825](https://nvd.nist.gov/vuln/detail/CVE-2020-27825)', 
'[CVE-2021-3178](https://nvd.nist.gov/vuln/detail/CVE-2021-3178)']
  
linux-aws - ['[CVE-2020-36158](https://nvd.nist.gov/vuln/detail/CVE-2020-36158)', 
'[CVE-2020-27825](https://nvd.nist.gov/vuln/detail/CVE-2020-27825)', 
'[CVE-2021-3178](https://nvd.nist.gov/vuln/detail/CVE-2021-3178)']
  
linux-secure - ['[CVE-2020-36158](https://nvd.nist.gov/vuln/detail/CVE-2020-36158)', 
'[CVE-2020-27825](https://nvd.nist.gov/vuln/detail/CVE-2020-27825)', 
'[CVE-2021-3178](https://nvd.nist.gov/vuln/detail/CVE-2021-3178)']
  
linux-esx - ['[CVE-2020-36158](https://nvd.nist.gov/vuln/detail/CVE-2020-36158)', 
'[CVE-2020-27825](https://nvd.nist.gov/vuln/detail/CVE-2020-27825)', 
'[CVE-2021-3178](https://nvd.nist.gov/vuln/detail/CVE-2021-3178)']
  
linux - ['[CVE-2020-36158](https://nvd.nist.gov/vuln/detail/CVE-2020-36158)', 
'[CVE-2021-39657](https://nvd.nist.gov/vuln/detail/CVE-2021-39657)', 
'[CVE-2020-27825](https://nvd.nist.gov/vuln/detail/CVE-2020-27825)', 
'[CVE-2021-3178](https://nvd.nist.gov/vuln/detail/CVE-2021-3178)', 
'[CVE-2021-39648](https://nvd.nist.gov/vuln/detail/CVE-2021-39648)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['glibc', 'linux-rt', 'linux-aws', 'linux-secure', 'linux-esx', 'linux'] after updating, a reboot is 
required for taking effect.
## Updated Packages Information
