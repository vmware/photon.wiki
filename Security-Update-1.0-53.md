



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2017-0053
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2017-07-10
  
Affected Release: 1.0

## Details
  
Updates of ['systemd', 'glibc', 'wget'] packages of Photon OS have been released.
## Affected Packages

### Important
  
glibc - ['[CVE-2017-1000366](https://nvd.nist.gov/vuln/detail/CVE-2017-1000366)']

### Moderate
  
systemd - ['[CVE-2017-9445](https://nvd.nist.gov/vuln/detail/CVE-2017-9445)']
  
wget - ['[CVE-2017-6508](https://nvd.nist.gov/vuln/detail/CVE-2017-6508)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['systemd', 'glibc'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
systemd-debuginfo-228-35.ph1.x86_64.rpm | size : 57M , sha256 : 
5f040f09d34a70a67d0ca684a6ab31b438915e6e954c7f70e2108baff30b26bb , build time : Fri, 07 Jul 2017 23:36:34 UTC
  
systemd-228-35.ph1.x86_64.rpm | size : 12M , sha256 : 4d440eb976dcb208a604a62bb5881375f5f8fe4c4469f57e12126080f4659835 ,
 build time : Fri, 07 Jul 2017 23:36:34 UTC
  
glibc-2.22-13.ph1.x86_64.rpm | size : 19M , sha256 : 455bf4c2f6543b0e65ac689da0d97d3ef2fd2002dd48c18ea3ab0b9c0e6ab236 , 
build time : Fri, 07 Jul 2017 22:42:26 UTC
  
glibc-lang-2.22-13.ph1.x86_64.rpm | size : 1.4M , sha256 : 
2915d3ea1262f57f802c0ce0a801352e94cb85f10c6fae826abab6565c2845e9 , build time : Fri, 07 Jul 2017 22:42:26 UTC
  
glibc-devel-2.22-13.ph1.x86_64.rpm | size : 9.8M , sha256 : 
a40d347f17db8475ecad1e75ade78045a49ee77d9bac8a20ef4cd8850e8ab345 , build time : Fri, 07 Jul 2017 22:42:26 UTC
  
wget-debuginfo-1.18-2.ph1.x86_64.rpm | size : 904K , sha256 : 
671aebcda996f70390ad8810e1607ace4eaff0d0c7c4406f32f4db8b72b8c3cc , build time : Fri, 07 Jul 2017 23:26:24 UTC
  
wget-1.18-2.ph1.x86_64.rpm | size : 876K , sha256 : aebdfa6de0ae86cad0ae3b3dad94a2f3bf364cdd8b99ae35bf2a31a116eef253 , 
build time : Fri, 07 Jul 2017 23:26:24 UTC
