



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-3.0-0281
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2021-08-10
  
Affected Release: 3.0

## Details
  
Updates of ['glibc', 'redis', 'mysql'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
glibc - ['[CVE-2021-35942](https://nvd.nist.gov/vuln/detail/CVE-2021-35942)']

### Important
  
redis - ['[CVE-2021-32761](https://nvd.nist.gov/vuln/detail/CVE-2021-32761)']

### Moderate
  
mysql - ['[CVE-2021-2356](https://nvd.nist.gov/vuln/detail/CVE-2021-2356)', 
'[CVE-2021-2352](https://nvd.nist.gov/vuln/detail/CVE-2021-2352)', 
'[CVE-2021-2357](https://nvd.nist.gov/vuln/detail/CVE-2021-2357)', 
'[CVE-2021-2339](https://nvd.nist.gov/vuln/detail/CVE-2021-2339)', 
'[CVE-2021-2354](https://nvd.nist.gov/vuln/detail/CVE-2021-2354)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['glibc'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
glibc-2.28-15.ph3.x86_64.rpm | size : 3.9M , sha256 : a95cd7e39bdff967f220c183afbf77d2b2da0d580fa557800f31b4d0c8b13e5f ,
 build time : Mon, 09 Aug 2021 15:43:37 UTC
  
glibc-devel-2.28-15.ph3.x86_64.rpm | size : 3.0M , sha256 : 
3e84948a10abee613cfad3488d8653a624268f7bb728bd6a9318c3e476e77a72 , build time : Mon, 09 Aug 2021 15:43:37 UTC
  
glibc-i18n-2.28-15.ph3.x86_64.rpm | size : 4.5M , sha256 : 
4c8418f41e009b060e068dc9ae5ef855a08ef58e61481bf0b83e259e04e9bd70 , build time : Mon, 09 Aug 2021 15:43:37 UTC
  
glibc-iconv-2.28-15.ph3.x86_64.rpm | size : 2.8M , sha256 : 
88164c5b059d83458cbe8d999d5941742372aad2322b68f12a8277d4ddf77de9 , build time : Mon, 09 Aug 2021 15:43:37 UTC
  
glibc-lang-2.28-15.ph3.x86_64.rpm | size : 1.4M , sha256 : 
7b193530bdbcc8b6e7f09e8d4e06f220ee6026cfdb0db7560a15be1f5a8f8f57 , build time : Mon, 09 Aug 2021 15:43:37 UTC
  
glibc-nscd-2.28-15.ph3.x86_64.rpm | size : 80K , sha256 : 
cc4408b8115889a7caefc06961e6ae834befe9a677983e143739211e0d3ed72d , build time : Mon, 09 Aug 2021 15:43:37 UTC
  
glibc-tools-2.28-15.ph3.x86_64.rpm | size : 356K , sha256 : 
43e031a2ce89bbbe01da6537c181e9cb8bb5244fb4f9f0373ad1febb564396d4 , build time : Mon, 09 Aug 2021 15:43:37 UTC
  
redis-5.0.13-1.ph3.x86_64.rpm | size : 3.1M , sha256 : ce0d3bd738f3ee73e6d35a0b9dc0d0245eee95167d97cd38532e74f228547d19 
, build time : Mon, 09 Aug 2021 15:46:31 UTC
  
mysql-8.0.26-1.ph3.x86_64.rpm | size : 69M , sha256 : 426032939a1da186c5e21c96d171c1cbd6eb095d079159d33db342eb988b126d ,
 build time : Mon, 09 Aug 2021 16:16:52 UTC
  
mysql-devel-8.0.26-1.ph3.x86_64.rpm | size : 2.6M , sha256 : 
b8ac4c7869fe7c610f14a53eb843712a14af10f49967e18e42ce5425258543ee , build time : Mon, 09 Aug 2021 16:16:52 UTC
  
mysql-8.0.26-1.ph3.x86_64.rpm | size : 69M , sha256 : 426032939a1da186c5e21c96d171c1cbd6eb095d079159d33db342eb988b126d ,
 build time : Mon, 09 Aug 2021 16:16:52 UTC
  
mysql-devel-8.0.26-1.ph3.x86_64.rpm | size : 2.6M , sha256 : 
b8ac4c7869fe7c610f14a53eb843712a14af10f49967e18e42ce5425258543ee , build time : Mon, 09 Aug 2021 16:16:52 UTC
  
mysql-8.0.26-1.ph3.x86_64.rpm | size : 69M , sha256 : 426032939a1da186c5e21c96d171c1cbd6eb095d079159d33db342eb988b126d ,
 build time : Mon, 09 Aug 2021 16:16:52 UTC
  
mysql-devel-8.0.26-1.ph3.x86_64.rpm | size : 2.6M , sha256 : 
b8ac4c7869fe7c610f14a53eb843712a14af10f49967e18e42ce5425258543ee , build time : Mon, 09 Aug 2021 16:16:52 UTC
  
mysql-8.0.26-1.ph3.x86_64.rpm | size : 69M , sha256 : 426032939a1da186c5e21c96d171c1cbd6eb095d079159d33db342eb988b126d ,
 build time : Mon, 09 Aug 2021 16:16:52 UTC
  
mysql-devel-8.0.26-1.ph3.x86_64.rpm | size : 2.6M , sha256 : 
b8ac4c7869fe7c610f14a53eb843712a14af10f49967e18e42ce5425258543ee , build time : Mon, 09 Aug 2021 16:16:52 UTC
  
mysql-8.0.26-1.ph3.x86_64.rpm | size : 69M , sha256 : 426032939a1da186c5e21c96d171c1cbd6eb095d079159d33db342eb988b126d ,
 build time : Mon, 09 Aug 2021 16:16:52 UTC
  
mysql-devel-8.0.26-1.ph3.x86_64.rpm | size : 2.6M , sha256 : 
b8ac4c7869fe7c610f14a53eb843712a14af10f49967e18e42ce5425258543ee , build time : Mon, 09 Aug 2021 16:16:52 UTC
