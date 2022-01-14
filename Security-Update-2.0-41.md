



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2018-0041
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2018-05-03
  
Affected Release: 2.0

## Details
  
Updates of ['linux', 'linux-secure', 'linux-esx', 'rsync', 'ceph', 'linux-aws'] packages of Photon OS have been 
released.
## Affected Packages

### Important
  
rsync - ['[CVE-2018-5764](https://nvd.nist.gov/vuln/detail/CVE-2018-5764)']
  
ceph - ['[CVE-2018-7262](https://nvd.nist.gov/vuln/detail/CVE-2018-7262)']
  
linux-aws - ['[CVE-2018-8822](https://nvd.nist.gov/vuln/detail/CVE-2018-8822)', 
'[CVE-2017-18218](https://nvd.nist.gov/vuln/detail/CVE-2017-18218)']

### Moderate
  
linux - ['[CVE-2018-1094](https://nvd.nist.gov/vuln/detail/CVE-2018-1094)', 
'[CVE-2018-1092](https://nvd.nist.gov/vuln/detail/CVE-2018-1092)', 
'[CVE-2018-10940](https://nvd.nist.gov/vuln/detail/CVE-2018-10940)', 
'[CVE-2018-1108](https://nvd.nist.gov/vuln/detail/CVE-2018-1108)']
  
linux-secure - ['[CVE-2018-1094](https://nvd.nist.gov/vuln/detail/CVE-2018-1094)', 
'[CVE-2018-1092](https://nvd.nist.gov/vuln/detail/CVE-2018-1092)', 
'[CVE-2018-10940](https://nvd.nist.gov/vuln/detail/CVE-2018-10940)', 
'[CVE-2018-1108](https://nvd.nist.gov/vuln/detail/CVE-2018-1108)']
  
linux-esx - ['[CVE-2018-1094](https://nvd.nist.gov/vuln/detail/CVE-2018-1094)', 
'[CVE-2018-1092](https://nvd.nist.gov/vuln/detail/CVE-2018-1092)', 
'[CVE-2018-10940](https://nvd.nist.gov/vuln/detail/CVE-2018-10940)', 
'[CVE-2018-1108](https://nvd.nist.gov/vuln/detail/CVE-2018-1108)']
  
linux-aws - ['[CVE-2018-1092](https://nvd.nist.gov/vuln/detail/CVE-2018-1092)', 
'[CVE-2018-1108](https://nvd.nist.gov/vuln/detail/CVE-2018-1108)', 
'[CVE-2018-1094](https://nvd.nist.gov/vuln/detail/CVE-2018-1094)', 
'[CVE-2018-10940](https://nvd.nist.gov/vuln/detail/CVE-2018-10940)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-secure', 'linux-esx', 'linux-aws'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
