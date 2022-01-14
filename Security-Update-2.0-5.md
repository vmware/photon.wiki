



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2017-0005
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2017-12-07
  
Affected Release: 2.0

## Details
  
Updates of ['libvirt', 'python2', 'linux', 'openssh', 'linux-secure', 'linux-esx', 'procmail', 'rsync', 'linux-aws'] 
packages of Photon OS have been released.
## Affected Packages

### Critical
  
python2 - ['[CVE-2017-1000158](https://nvd.nist.gov/vuln/detail/CVE-2017-1000158)']
  
procmail - ['[CVE-2017-16844](https://nvd.nist.gov/vuln/detail/CVE-2017-16844)']
  
rsync - ['[CVE-2017-16548](https://nvd.nist.gov/vuln/detail/CVE-2017-16548)']

### Important
  
libvirt - ['[CVE-2017-1000256](https://nvd.nist.gov/vuln/detail/CVE-2017-1000256)']
  
linux - ['[CVE-2017-15115](https://nvd.nist.gov/vuln/detail/CVE-2017-15115)']
  
linux-secure - ['[CVE-2017-15115](https://nvd.nist.gov/vuln/detail/CVE-2017-15115)']
  
linux-esx - ['[CVE-2017-15115](https://nvd.nist.gov/vuln/detail/CVE-2017-15115)']

### Moderate
  
linux - ['[CVE-2017-16649](https://nvd.nist.gov/vuln/detail/CVE-2017-16649)', 
'[CVE-2017-16994](https://nvd.nist.gov/vuln/detail/CVE-2017-16994)', 
'[CVE-2017-18203](https://nvd.nist.gov/vuln/detail/CVE-2017-18203)', 
'[CVE-2017-16647](https://nvd.nist.gov/vuln/detail/CVE-2017-16647)', 
'[CVE-2017-16536](https://nvd.nist.gov/vuln/detail/CVE-2017-16536)', 
'[CVE-2017-16650](https://nvd.nist.gov/vuln/detail/CVE-2017-16650)', 
'[CVE-2017-18204](https://nvd.nist.gov/vuln/detail/CVE-2017-18204)']
  
openssh - ['[CVE-2017-15906](https://nvd.nist.gov/vuln/detail/CVE-2017-15906)']
  
linux-secure - ['[CVE-2017-16649](https://nvd.nist.gov/vuln/detail/CVE-2017-16649)', 
'[CVE-2017-16994](https://nvd.nist.gov/vuln/detail/CVE-2017-16994)', 
'[CVE-2017-18203](https://nvd.nist.gov/vuln/detail/CVE-2017-18203)', 
'[CVE-2017-16647](https://nvd.nist.gov/vuln/detail/CVE-2017-16647)', 
'[CVE-2017-16536](https://nvd.nist.gov/vuln/detail/CVE-2017-16536)', 
'[CVE-2017-16650](https://nvd.nist.gov/vuln/detail/CVE-2017-16650)', 
'[CVE-2017-18204](https://nvd.nist.gov/vuln/detail/CVE-2017-18204)']
  
linux-esx - ['[CVE-2017-16649](https://nvd.nist.gov/vuln/detail/CVE-2017-16649)', 
'[CVE-2017-16994](https://nvd.nist.gov/vuln/detail/CVE-2017-16994)', 
'[CVE-2017-18203](https://nvd.nist.gov/vuln/detail/CVE-2017-18203)', 
'[CVE-2017-16647](https://nvd.nist.gov/vuln/detail/CVE-2017-16647)', 
'[CVE-2017-16536](https://nvd.nist.gov/vuln/detail/CVE-2017-16536)', 
'[CVE-2017-16650](https://nvd.nist.gov/vuln/detail/CVE-2017-16650)', 
'[CVE-2017-18204](https://nvd.nist.gov/vuln/detail/CVE-2017-18204)']
  
linux-aws - ['[CVE-2017-16649](https://nvd.nist.gov/vuln/detail/CVE-2017-16649)', 
'[CVE-2017-16994](https://nvd.nist.gov/vuln/detail/CVE-2017-16994)', 
'[CVE-2017-18203](https://nvd.nist.gov/vuln/detail/CVE-2017-18203)', 
'[CVE-2017-16647](https://nvd.nist.gov/vuln/detail/CVE-2017-16647)', 
'[CVE-2017-16536](https://nvd.nist.gov/vuln/detail/CVE-2017-16536)', 
'[CVE-2017-16650](https://nvd.nist.gov/vuln/detail/CVE-2017-16650)', 
'[CVE-2017-18204](https://nvd.nist.gov/vuln/detail/CVE-2017-18204)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-secure', 'linux-esx', 'linux-aws'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
