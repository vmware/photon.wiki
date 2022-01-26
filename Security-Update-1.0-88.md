



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2017-0088
  
Type            : Security
  
Severity        : ['Critical', 'Moderate']
  
Issue date      : 2017-11-30
  
Affected Release: 1.0

## Details
  
Updates of ['curl', 'glibc'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
curl - ['[CVE-2017-1000257](https://nvd.nist.gov/vuln/detail/CVE-2017-1000257)']

### Moderate
  
glibc - ['[CVE-2015-5180](https://nvd.nist.gov/vuln/detail/CVE-2015-5180)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['glibc'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
curl-7.54.0-5.ph1.x86_64.rpm | size : 964K , sha256 : 31030421b5f65b57fc84ace6114596e72b1aefc52c20a3c5fc415fa1456b50ed ,
 build time : Thu, 30 Nov 2017 00:50:37 UTC
  
curl-debuginfo-7.54.0-5.ph1.x86_64.rpm | size : 36K , sha256 : 
a58f83eaefdf1a60665e25aa7407e7d14f0dfcc3441e56eb0abf018d62e15519 , build time : Thu, 30 Nov 2017 00:50:37 UTC
  
glibc-2.22-16.ph1.x86_64.rpm | size : 19M , sha256 : 5b2ab45ddbce22243a3b69150699cc3d4f0bef94158e0383b4694c6c4abce258 , 
build time : Thu, 30 Nov 2017 00:47:47 UTC
  
glibc-devel-2.22-16.ph1.x86_64.rpm | size : 12M , sha256 : 
de99568fd89054f8307b89a410e8788197bfec8bba49d615d41ffe69a0029081 , build time : Thu, 30 Nov 2017 00:47:47 UTC
  
glibc-lang-2.22-16.ph1.x86_64.rpm | size : 1.4M , sha256 : 
5116a01d51a11dbf4e5255989d26fdbc333f7efc7056a88aff5977721be0ab69 , build time : Thu, 30 Nov 2017 00:47:47 UTC
