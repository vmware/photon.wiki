



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2018-0009
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate', 'Low']
  
Issue date      : 2018-01-04
  
Affected Release: 2.0

## Details
  
Updates of ['linux', 'linux-secure', 'linux-esx', 'glibc', 'rpm', 'rsync', 'curl', 'linux-aws'] packages of Photon OS 
have been released.
## Affected Packages

### Critical
  
rsync - ['[CVE-2017-17434](https://nvd.nist.gov/vuln/detail/CVE-2017-17434)']
  
curl - ['[CVE-2017-8818](https://nvd.nist.gov/vuln/detail/CVE-2017-8818)']

### Important
  
linux - ['[CVE-2017-8824](https://nvd.nist.gov/vuln/detail/CVE-2017-8824)', 
'[CVE-2017-17448](https://nvd.nist.gov/vuln/detail/CVE-2017-17448)', 
'[CVE-2017-17450](https://nvd.nist.gov/vuln/detail/CVE-2017-17450)', 
'[CVE-2017-16995](https://nvd.nist.gov/vuln/detail/CVE-2017-16995)', 
'[CVE-2017-17712](https://nvd.nist.gov/vuln/detail/CVE-2017-17712)']
  
linux-secure - ['[CVE-2017-8824](https://nvd.nist.gov/vuln/detail/CVE-2017-8824)', 
'[CVE-2017-17448](https://nvd.nist.gov/vuln/detail/CVE-2017-17448)', 
'[CVE-2017-17450](https://nvd.nist.gov/vuln/detail/CVE-2017-17450)', 
'[CVE-2017-16995](https://nvd.nist.gov/vuln/detail/CVE-2017-16995)', 
'[CVE-2017-17712](https://nvd.nist.gov/vuln/detail/CVE-2017-17712)']
  
linux-esx - ['[CVE-2017-8824](https://nvd.nist.gov/vuln/detail/CVE-2017-8824)', 
'[CVE-2017-17448](https://nvd.nist.gov/vuln/detail/CVE-2017-17448)', 
'[CVE-2017-17450](https://nvd.nist.gov/vuln/detail/CVE-2017-17450)', 
'[CVE-2017-16995](https://nvd.nist.gov/vuln/detail/CVE-2017-16995)', 
'[CVE-2017-17712](https://nvd.nist.gov/vuln/detail/CVE-2017-17712)']
  
glibc - ['[CVE-2017-17426](https://nvd.nist.gov/vuln/detail/CVE-2017-17426)']
  
rpm - ['[CVE-2017-7501](https://nvd.nist.gov/vuln/detail/CVE-2017-7501)']

### Moderate
  
linux - ['[CVE-2017-15129](https://nvd.nist.gov/vuln/detail/CVE-2017-15129)', 
'[CVE-2017-17449](https://nvd.nist.gov/vuln/detail/CVE-2017-17449)', 
'[CVE-2017-17862](https://nvd.nist.gov/vuln/detail/CVE-2017-17862)']
  
linux-secure - ['[CVE-2017-15129](https://nvd.nist.gov/vuln/detail/CVE-2017-15129)', 
'[CVE-2017-17449](https://nvd.nist.gov/vuln/detail/CVE-2017-17449)', 
'[CVE-2017-17862](https://nvd.nist.gov/vuln/detail/CVE-2017-17862)']
  
linux-esx - ['[CVE-2017-15129](https://nvd.nist.gov/vuln/detail/CVE-2017-15129)', 
'[CVE-2017-17449](https://nvd.nist.gov/vuln/detail/CVE-2017-17449)', 
'[CVE-2017-17862](https://nvd.nist.gov/vuln/detail/CVE-2017-17862)']
  
linux-aws - ['[CVE-2017-17449](https://nvd.nist.gov/vuln/detail/CVE-2017-17449)', 
'[CVE-2017-17862](https://nvd.nist.gov/vuln/detail/CVE-2017-17862)', 
'[CVE-2017-15129](https://nvd.nist.gov/vuln/detail/CVE-2017-15129)']

### Low
  
rsync - ['[CVE-2017-17433](https://nvd.nist.gov/vuln/detail/CVE-2017-17433)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-secure', 'linux-esx', 'glibc', 'linux-aws'] after updating, a reboot is required for
 taking effect.
## Updated Packages Information
