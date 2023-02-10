



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-4.0-0038
  
Type            : Security
  
Severity        : ['Critical', 'Important']
  
Issue date      : 2021-06-04
  
Affected Release: 4.0

## Details
  
Updates of ['ansible', 'glibc'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
glibc - ['[CVE-2021-33574](https://nvd.nist.gov/vuln/detail/CVE-2021-33574)']

### Important
  
ansible - ['[CVE-2020-20178](https://nvd.nist.gov/vuln/detail/CVE-2020-20178)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['glibc'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
ansible-2.9.22-1.ph4.noarch.rpm | size : 15M , sha256 : f417bc36be5f833b3669c0cc7e8513927529d81988f350760ca656b26597f6c4
 , build time : Fri, 04 Jun 2021 02:57:25 UTC
  
glibc-2.32-6.ph4.x86_64.rpm | size : 2.7M , sha256 : f8f17971d7d010c86c9c3b3b91e9df4fe53f87128ca8cffe8f37c31c22f75a34 , 
build time : Fri, 04 Jun 2021 02:56:10 UTC
  
glibc-devel-2.32-6.ph4.x86_64.rpm | size : 1.9M , sha256 : 
0fdde06030c294198c2c73f70cc59a6df57621823ca4341341658548c47838f6 , build time : Fri, 04 Jun 2021 02:56:10 UTC
  
glibc-i18n-2.32-6.ph4.x86_64.rpm | size : 3.7M , sha256 : 
880891f75c7a9b9f57dcaf943ea7d64e9db6521824f0910f99383a7327e7f6fa , build time : Fri, 04 Jun 2021 02:56:10 UTC
  
glibc-iconv-2.32-6.ph4.x86_64.rpm | size : 1.6M , sha256 : 
97b64779ae2e20799e61f2288096e6c706af2d9f98e7f4abc99e6c1789d7f25d , build time : Fri, 04 Jun 2021 02:56:10 UTC
  
glibc-lang-2.32-6.ph4.x86_64.rpm | size : 720K , sha256 : 
9d472a4c82f2db3edec99b199a99e1b9948047e50a4fd49e894abf0849a9d6f3 , build time : Fri, 04 Jun 2021 02:56:10 UTC
  
glibc-nscd-2.32-6.ph4.x86_64.rpm | size : 76K , sha256 : 
585c300ccca1d3c0848e1a5f3efa650109b0b9d6040121bf79d3fbcc06bcd7dd , build time : Fri, 04 Jun 2021 02:56:10 UTC
  
glibc-tools-2.32-6.ph4.x86_64.rpm | size : 328K , sha256 : 
a9975a85f675d8719f8c1789d859ceef8d5e42d5837989a7313ed246f846d8de , build time : Fri, 04 Jun 2021 02:56:10 UTC
