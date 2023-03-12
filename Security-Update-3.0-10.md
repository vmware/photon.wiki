



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2019-3.0-0010
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2019-04-19
  
Affected Release: 3.0

## Details
  
Updates of ['libxslt', 'haproxy', 'PyYAML', 'ansible', 'postgresql'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
libxslt - ['[CVE-2019-11068](https://nvd.nist.gov/vuln/detail/CVE-2019-11068)']
  
PyYAML - ['[CVE-2017-18342](https://nvd.nist.gov/vuln/detail/CVE-2017-18342)']
  
postgresql - ['[CVE-2018-16850](https://nvd.nist.gov/vuln/detail/CVE-2018-16850)']

### Important
  
haproxy - ['[CVE-2018-20615](https://nvd.nist.gov/vuln/detail/CVE-2018-20615)']

### Moderate
  
ansible - ['[CVE-2019-3828](https://nvd.nist.gov/vuln/detail/CVE-2019-3828)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
libxslt-1.1.32-2.ph3.x86_64.rpm | size : 172K , sha256 : 
9341429d060a0d6ce87e30b78b09320f30212be39360eada9baaf2c94c48545f , build time : Thu, 18 Apr 2019 06:40:41 UTC
  
libxslt-debuginfo-1.1.32-2.ph3.x86_64.rpm | size : 696K , sha256 : 
6f81eaefcfcb9a40fac0b6538ba849e6189fe62a3bbc1a2b1f2327d08622cf18 , build time : Thu, 18 Apr 2019 06:40:41 UTC
  
libxslt-devel-1.1.32-2.ph3.x86_64.rpm | size : 348K , sha256 : 
16420947ca5db84df284fef8a89c2c1be24d12d7324d300f44db00e52d7beef2 , build time : Thu, 18 Apr 2019 06:40:41 UTC
  
haproxy-1.8.14-3.ph3.x86_64.rpm | size : 640K , sha256 : 
f4d33256516267134e4ba57f57e08243f3f7797b2cbe5ac20dccd70711513fe6 , build time : Thu, 18 Apr 2019 06:40:39 UTC
  
haproxy-debuginfo-1.8.14-3.ph3.x86_64.rpm | size : 4.2M , sha256 : 
0549cf97aebb9a8ae8dc9e0485fe02b9e8a31bf9add84d4314340361bb3234a2 , build time : Thu, 18 Apr 2019 06:40:39 UTC
  
haproxy-doc-1.8.14-3.ph3.x86_64.rpm | size : 364K , sha256 : 
911bfc9a2154d41ae6e13366efc49335a92929b84edf0ac58c254b1534e9154d , build time : Thu, 18 Apr 2019 06:40:39 UTC
  
PyYAML-3.13-3.ph3.x86_64.rpm | size : 204K , sha256 : b2d31bfbd00abf0f6d2a943047399beeb434889c8e15a1e010b1bee71a3e1d84 ,
 build time : Thu, 18 Apr 2019 06:40:44 UTC
  
PyYAML-debuginfo-3.13-3.ph3.x86_64.rpm | size : 540K , sha256 : 
fa11489edc92150187ab1ef329c4f7f836818628df5ffa38c40d6ac25f254198 , build time : Thu, 18 Apr 2019 06:40:44 UTC
  
ansible-2.7.6-2.ph3.noarch.rpm | size : 15M , sha256 : 5b12810808cfe7e696d63ce137b0a7c13f9ed40e763190b3424b14ba3dded9b7 
, build time : Thu, 18 Apr 2019 06:42:31 UTC
  
postgresql-10.5-2.ph3.x86_64.rpm | size : 5.2M , sha256 : 
44e2932cfa60093d84ad9564d6c1692e1386bc4d2c228181740f571b20d88baa , build time : Thu, 18 Apr 2019 06:42:46 UTC
  
postgresql-debuginfo-10.5-2.ph3.x86_64.rpm | size : 29M , sha256 : 
d85717b750200758080ffb3d21d6d59742fd88939ef4c396c84539216b8b14b9 , build time : Thu, 18 Apr 2019 06:42:46 UTC
  
postgresql-devel-10.5-2.ph3.x86_64.rpm | size : 1.5M , sha256 : 
36e3011cd1757a2c50ee1cfadb2e403c6d67292b57403fdaf4e09e1cf762df0f , build time : Thu, 18 Apr 2019 06:42:46 UTC
  
postgresql-libs-10.5-2.ph3.x86_64.rpm | size : 1.1M , sha256 : 
6b7d66a200e1e4af36521b13e6d309baea6cdef01c72c77f1a618265a2f368b9 , build time : Thu, 18 Apr 2019 06:42:46 UTC
