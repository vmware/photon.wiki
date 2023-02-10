



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-3.0-0302
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2021-09-19
  
Affected Release: 3.0

## Details
  
Updates of ['linux', 'linux-esx', 'linux-rt', 'linux-secure', 'linux-aws'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2021-42008](https://nvd.nist.gov/vuln/detail/CVE-2021-42008)', 
'[CVE-2021-3653](https://nvd.nist.gov/vuln/detail/CVE-2021-3653)', 
'[CVE-2021-22543](https://nvd.nist.gov/vuln/detail/CVE-2021-22543)', 
'[CVE-2021-3656](https://nvd.nist.gov/vuln/detail/CVE-2021-3656)']
  
linux-esx - ['[CVE-2021-3653](https://nvd.nist.gov/vuln/detail/CVE-2021-3653)', 
'[CVE-2021-22543](https://nvd.nist.gov/vuln/detail/CVE-2021-22543)', 
'[CVE-2021-3656](https://nvd.nist.gov/vuln/detail/CVE-2021-3656)']
  
linux-rt - ['[CVE-2021-3653](https://nvd.nist.gov/vuln/detail/CVE-2021-3653)', 
'[CVE-2021-22543](https://nvd.nist.gov/vuln/detail/CVE-2021-22543)', 
'[CVE-2021-3656](https://nvd.nist.gov/vuln/detail/CVE-2021-3656)']
  
linux-secure - ['[CVE-2021-3653](https://nvd.nist.gov/vuln/detail/CVE-2021-3653)', 
'[CVE-2021-22543](https://nvd.nist.gov/vuln/detail/CVE-2021-22543)', 
'[CVE-2021-3656](https://nvd.nist.gov/vuln/detail/CVE-2021-3656)']
  
linux-aws - ['[CVE-2021-3653](https://nvd.nist.gov/vuln/detail/CVE-2021-3653)', 
'[CVE-2021-22543](https://nvd.nist.gov/vuln/detail/CVE-2021-22543)', 
'[CVE-2021-3656](https://nvd.nist.gov/vuln/detail/CVE-2021-3656)']

### Moderate
  
linux - ['[CVE-2020-36310](https://nvd.nist.gov/vuln/detail/CVE-2020-36310)', 
'[CVE-2021-38198](https://nvd.nist.gov/vuln/detail/CVE-2021-38198)', 
'[CVE-2021-38204](https://nvd.nist.gov/vuln/detail/CVE-2021-38204)', 
'[CVE-2021-3679](https://nvd.nist.gov/vuln/detail/CVE-2021-3679)', 
'[CVE-2021-3732](https://nvd.nist.gov/vuln/detail/CVE-2021-3732)', 
'[CVE-2021-33624](https://nvd.nist.gov/vuln/detail/CVE-2021-33624)', 
'[CVE-2021-0920](https://nvd.nist.gov/vuln/detail/CVE-2021-0920)', 
'[CVE-2020-3702](https://nvd.nist.gov/vuln/detail/CVE-2020-3702)']
  
linux-esx - ['[CVE-2020-36310](https://nvd.nist.gov/vuln/detail/CVE-2020-36310)', 
'[CVE-2021-38198](https://nvd.nist.gov/vuln/detail/CVE-2021-38198)', 
'[CVE-2021-38204](https://nvd.nist.gov/vuln/detail/CVE-2021-38204)', 
'[CVE-2021-3679](https://nvd.nist.gov/vuln/detail/CVE-2021-3679)', 
'[CVE-2021-33624](https://nvd.nist.gov/vuln/detail/CVE-2021-33624)', 
'[CVE-2020-3702](https://nvd.nist.gov/vuln/detail/CVE-2020-3702)']
  
linux-rt - ['[CVE-2020-36310](https://nvd.nist.gov/vuln/detail/CVE-2020-36310)', 
'[CVE-2021-38198](https://nvd.nist.gov/vuln/detail/CVE-2021-38198)', 
'[CVE-2021-38204](https://nvd.nist.gov/vuln/detail/CVE-2021-38204)', 
'[CVE-2021-3679](https://nvd.nist.gov/vuln/detail/CVE-2021-3679)', 
'[CVE-2021-33624](https://nvd.nist.gov/vuln/detail/CVE-2021-33624)', 
'[CVE-2020-3702](https://nvd.nist.gov/vuln/detail/CVE-2020-3702)']
  
linux-secure - ['[CVE-2020-36310](https://nvd.nist.gov/vuln/detail/CVE-2020-36310)', 
'[CVE-2021-38198](https://nvd.nist.gov/vuln/detail/CVE-2021-38198)', 
'[CVE-2021-38204](https://nvd.nist.gov/vuln/detail/CVE-2021-38204)', 
'[CVE-2021-3679](https://nvd.nist.gov/vuln/detail/CVE-2021-3679)', 
'[CVE-2021-33624](https://nvd.nist.gov/vuln/detail/CVE-2021-33624)', 
'[CVE-2020-3702](https://nvd.nist.gov/vuln/detail/CVE-2020-3702)']
  
linux-aws - ['[CVE-2020-36310](https://nvd.nist.gov/vuln/detail/CVE-2020-36310)', 
'[CVE-2021-38198](https://nvd.nist.gov/vuln/detail/CVE-2021-38198)', 
'[CVE-2021-38204](https://nvd.nist.gov/vuln/detail/CVE-2021-38204)', 
'[CVE-2021-3679](https://nvd.nist.gov/vuln/detail/CVE-2021-3679)', 
'[CVE-2021-33624](https://nvd.nist.gov/vuln/detail/CVE-2021-33624)', 
'[CVE-2020-3702](https://nvd.nist.gov/vuln/detail/CVE-2020-3702)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx', 'linux-rt', 'linux-secure', 'linux-aws'] after updating, a reboot is required 
for taking effect.
## Updated Packages Information
