



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2020-0236
  
Type            : Security
  
Severity        : ['Important', 'Moderate', 'Low']
  
Issue date      : 2020-04-29
  
Affected Release: 2.0

## Details
  
Updates of ['libtasn1', 'git', 'systemd'] packages of Photon OS have been released.
## Affected Packages

### Important
  
git - ['[CVE-2020-5260](https://nvd.nist.gov/vuln/detail/CVE-2020-5260)']

### Moderate
  
libtasn1 - ['[CVE-2018-1000654](https://nvd.nist.gov/vuln/detail/CVE-2018-1000654)']

### Low
  
systemd - ['[CVE-2019-20386](https://nvd.nist.gov/vuln/detail/CVE-2019-20386)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['systemd'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
libtasn1-devel-4.14-1.ph2.x86_64.rpm | size : 100K , sha256 : 
a45c2c22643c8e0a714733bf6601f8e81aa11475d0ae844441a39a49061da9dd , build time : Wed, 29 Apr 2020 02:50:58 UTC
  
libtasn1-4.14-1.ph2.x86_64.rpm | size : 64K , sha256 : 0241aaf1deaf8a460df3c5ba33a9dccf61fca8bbcb9dd4d18b08a8b87bf5e50a 
, build time : Wed, 29 Apr 2020 02:50:58 UTC
  
libtasn1-debuginfo-4.14-1.ph2.x86_64.rpm | size : 188K , sha256 : 
cdeafc82a68a083547f08b3ebe9c8a87bb16dcffa27a9671a13df971f21843b2 , build time : Wed, 29 Apr 2020 02:50:58 UTC
  
git-2.23.1-2.ph2.x86_64.rpm | size : 12M , sha256 : 2eb59ac3da9544bc2952565f2097f3348c9957b17e636096c9af7b8008f23362 , 
build time : Wed, 29 Apr 2020 02:52:06 UTC
  
git-debuginfo-2.23.1-2.ph2.x86_64.rpm | size : 42M , sha256 : 
0618723c85a767b4efb83a29875a5cb741faf5e4d9640ffd7dc12880ad0f184d , build time : Wed, 29 Apr 2020 02:52:06 UTC
  
git-lang-2.23.1-2.ph2.x86_64.rpm | size : 2.0M , sha256 : 
cdaba1f4a3be1c745171af77e1038e456d81b2c7f8b68e06c29b1d8483441e8f , build time : Wed, 29 Apr 2020 02:52:06 UTC
  
systemd-debuginfo-233-26.ph2.x86_64.rpm | size : 23M , sha256 : 
878bc7d8fecdc940e16158312452139477b7af1d0db2b08b97be81d83333835a , build time : Wed, 29 Apr 2020 02:55:03 UTC
  
systemd-233-26.ph2.x86_64.rpm | size : 6.0M , sha256 : a493acbe07b23ae0e023e32fbf5462fe0cef2cc527509d27c72d2e4edd2a5396 
, build time : Wed, 29 Apr 2020 02:55:03 UTC
  
systemd-lang-233-26.ph2.x86_64.rpm | size : 80K , sha256 : 
e48b9316a46409f38033b819cbc323ecbe621c4eff8e8322dc4154c6d1805351 , build time : Wed, 29 Apr 2020 02:55:03 UTC
  
systemd-devel-233-26.ph2.x86_64.rpm | size : 252K , sha256 : 
e0dcf01439c29e5ecb19098302770c69c601b93919fcffe5649c05b2d75e1f94 , build time : Wed, 29 Apr 2020 02:55:03 UTC
