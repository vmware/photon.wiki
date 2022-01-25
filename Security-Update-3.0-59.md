



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2020-0059
  
Type            : Security
  
Severity        : ['Important', 'Low']
  
Issue date      : 2020-02-20
  
Affected Release: 3.0

## Details
  
Updates of ['ipmitool', 'systemd'] packages of Photon OS have been released.
## Affected Packages

### Important
  
ipmitool - ['[CVE-2020-5208](https://nvd.nist.gov/vuln/detail/CVE-2020-5208)']

### Low
  
systemd - ['[CVE-2019-20386](https://nvd.nist.gov/vuln/detail/CVE-2019-20386)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['systemd'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
ipmitool-1.8.18-2.ph3.x86_64.rpm | size : 612K , sha256 : 
dd029fb4ca3163624143650fcbce75a33612aff2288a5dddb22a3ed00c4bc37e , build time : Wed, 19 Feb 2020 03:16:29 UTC
  
systemd-239-18.ph3.x86_64.rpm | size : 6.4M , sha256 : 0805103ec5912ce4c0c8197a14c4c2a81bc1dbd97bb048ba3ca06de9f7064d64 
, build time : Wed, 19 Feb 2020 03:16:43 UTC
  
systemd-debuginfo-239-18.ph3.x86_64.rpm | size : 616K , sha256 : 
f181f91b3a62f0ad91323d886d56519d689e2b87d648be846700b1b3d96e9d1f , build time : Wed, 19 Feb 2020 03:16:43 UTC
  
systemd-lang-239-18.ph3.x86_64.rpm | size : 96K , sha256 : 
e4089d9bf8403ff41167fe281188147efa98768cd03416ac10f2eb27d4fb0910 , build time : Wed, 19 Feb 2020 03:16:43 UTC
  
systemd-devel-239-18.ph3.x86_64.rpm | size : 296K , sha256 : 
28c8f180619b70d2269b6c8074d030ee6dcf7eb11a3fd4c7610395d5b51bb9d1 , build time : Wed, 19 Feb 2020 03:16:43 UTC
