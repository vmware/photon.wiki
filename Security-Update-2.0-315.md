



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-0315
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2021-01-29
  
Affected Release: 2.0

## Details
  
Updates of ['glibc', 'sudo'] packages of Photon OS have been released.
## Affected Packages

### Important
  
sudo - ['[CVE-2021-3156](https://nvd.nist.gov/vuln/detail/CVE-2021-3156)']

### Moderate
  
glibc - ['[CVE-2019-25013](https://nvd.nist.gov/vuln/detail/CVE-2019-25013)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['glibc'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
glibc-iconv-2.26-20.ph2.x86_64.rpm | size : 2.6M , sha256 : 
47caf83caafb86086ae6d1284eac604c56cd84b1db35506d69e4e51b107a9225 , build time : Thu, 28 Jan 2021 21:21:59 UTC
  
glibc-2.26-20.ph2.x86_64.rpm | size : 3.5M , sha256 : acb53d3c4a292135dfff06bf7b62f9f9a2b09355bb7bc13cbe3a96a8aa69e503 ,
 build time : Thu, 28 Jan 2021 21:21:59 UTC
  
glibc-lang-2.26-20.ph2.x86_64.rpm | size : 1.4M , sha256 : 
56c741d82353a5ad4cdb490deb6b2406458ff7b00a20b9b5c2eb4a7a45e6bdf6 , build time : Thu, 28 Jan 2021 21:21:59 UTC
  
glibc-i18n-2.26-20.ph2.x86_64.rpm | size : 3.4M , sha256 : 
a3846b7d299fbe7e9afe872efa0a87c8d45368248fc3b8295e2bed6a1c1cd172 , build time : Thu, 28 Jan 2021 21:21:59 UTC
  
glibc-devel-2.26-20.ph2.x86_64.rpm | size : 3.0M , sha256 : 
d48b04b7fbe4a9f904f80a243ddb5a871e58c74dfcd305d9b7fe7e14e6849e2b , build time : Thu, 28 Jan 2021 21:21:59 UTC
  
glibc-tools-2.26-20.ph2.x86_64.rpm | size : 396K , sha256 : 
6e363445739314dc0c076e564a6e3b5e7330048da21bd7681770ee824c8fc33d , build time : Thu, 28 Jan 2021 21:21:59 UTC
  
glibc-nscd-2.26-20.ph2.x86_64.rpm | size : 80K , sha256 : 
a84ca428f04ed288d760f9cf853cace8b084e5bd63644119b52c0bade7132252 , build time : Thu, 28 Jan 2021 21:21:59 UTC
  
sudo-1.9.5-2.ph2.x86_64.rpm | size : 1.8M , sha256 : 51e886777301a63fe385e3363c4f40db61f1d25e9dcb33ab28a31c5af82e53a4 , 
build time : Thu, 28 Jan 2021 21:31:16 UTC
