



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2018-0076
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2018-07-27
  
Affected Release: 2.0

## Details
  
Updates of ['linux', 'systemd', 'linux-secure', 'linux-esx', 'vim', 'blktrace', 'linux-aws'] packages of Photon OS have 
been released.
## Affected Packages

### Important
  
linux - ['[CVE-2018-16276](https://nvd.nist.gov/vuln/detail/CVE-2018-16276)', 
'[CVE-2018-13405](https://nvd.nist.gov/vuln/detail/CVE-2018-13405)', 
'[CVE-2018-13406](https://nvd.nist.gov/vuln/detail/CVE-2018-13406)', 
'[CVE-2018-10878](https://nvd.nist.gov/vuln/detail/CVE-2018-10878)']
  
linux-secure - ['[CVE-2018-18559](https://nvd.nist.gov/vuln/detail/CVE-2018-18559)', 
'[CVE-2018-16276](https://nvd.nist.gov/vuln/detail/CVE-2018-16276)', 
'[CVE-2018-13405](https://nvd.nist.gov/vuln/detail/CVE-2018-13405)', 
'[CVE-2018-13406](https://nvd.nist.gov/vuln/detail/CVE-2018-13406)', 
'[CVE-2018-10878](https://nvd.nist.gov/vuln/detail/CVE-2018-10878)']
  
linux-esx - ['[CVE-2018-18559](https://nvd.nist.gov/vuln/detail/CVE-2018-18559)', 
'[CVE-2018-16276](https://nvd.nist.gov/vuln/detail/CVE-2018-16276)', 
'[CVE-2018-13405](https://nvd.nist.gov/vuln/detail/CVE-2018-13405)', 
'[CVE-2018-13406](https://nvd.nist.gov/vuln/detail/CVE-2018-13406)', 
'[CVE-2018-10878](https://nvd.nist.gov/vuln/detail/CVE-2018-10878)']
  
linux-aws - ['[CVE-2018-18559](https://nvd.nist.gov/vuln/detail/CVE-2018-18559)', 
'[CVE-2018-16276](https://nvd.nist.gov/vuln/detail/CVE-2018-16276)', 
'[CVE-2018-13405](https://nvd.nist.gov/vuln/detail/CVE-2018-13405)', 
'[CVE-2018-13406](https://nvd.nist.gov/vuln/detail/CVE-2018-13406)', 
'[CVE-2018-10878](https://nvd.nist.gov/vuln/detail/CVE-2018-10878)']

### Moderate
  
linux - ['[CVE-2018-10877](https://nvd.nist.gov/vuln/detail/CVE-2018-10877)', 
'[CVE-2018-10881](https://nvd.nist.gov/vuln/detail/CVE-2018-10881)']
  
systemd - ['[CVE-2018-1049](https://nvd.nist.gov/vuln/detail/CVE-2018-1049)']
  
linux-secure - ['[CVE-2018-10877](https://nvd.nist.gov/vuln/detail/CVE-2018-10877)', 
'[CVE-2018-10881](https://nvd.nist.gov/vuln/detail/CVE-2018-10881)']
  
linux-esx - ['[CVE-2018-10877](https://nvd.nist.gov/vuln/detail/CVE-2018-10877)', 
'[CVE-2018-10881](https://nvd.nist.gov/vuln/detail/CVE-2018-10881)']
  
vim - ['[CVE-2017-1000382](https://nvd.nist.gov/vuln/detail/CVE-2017-1000382)']
  
blktrace - ['[CVE-2018-10689](https://nvd.nist.gov/vuln/detail/CVE-2018-10689)']
  
linux-aws - ['[CVE-2018-10877](https://nvd.nist.gov/vuln/detail/CVE-2018-10877)', 
'[CVE-2018-10881](https://nvd.nist.gov/vuln/detail/CVE-2018-10881)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'systemd', 'linux-secure', 'linux-esx', 'linux-aws'] after updating, a reboot is required 
for taking effect.
## Updated Packages Information
