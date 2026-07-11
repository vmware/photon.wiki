



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-4.0-0102
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2021-09-17
  
Affected Release: 4.0

## Details
  
Updates of ['curl', 'krb5'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
curl - ['[CVE-2021-22945](https://nvd.nist.gov/vuln/detail/CVE-2021-22945)']

### Important
  
curl - ['[CVE-2021-22946](https://nvd.nist.gov/vuln/detail/CVE-2021-22946)']
  
krb5 - ['[CVE-2023-36054](https://nvd.nist.gov/vuln/detail/CVE-2023-36054)']

### Moderate
  
curl - ['[CVE-2021-22947](https://nvd.nist.gov/vuln/detail/CVE-2021-22947)']
  
krb5 - ['[CVE-2018-5729](https://nvd.nist.gov/vuln/detail/CVE-2018-5729)', '[CVE-2018-5730](https://nvd.nist.gov/vuln/detail/CVE-2018-5730)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
curl-7.78.0-2.ph4.x86_64.rpm | size : 144K , sha256 : b2f4e94efe781e8db5ea502e7c5a14f35fc63d315c6be37706ca32e16a2fea08 , build time : Fri, 17 Sep 2021 12:59:47 UTC
  
curl-devel-7.78.0-2.ph4.x86_64.rpm | size : 760K , sha256 : 86305862d647e04fd5c44f0cb1d20f125456bd1868ec46cacc57c2a2f1353dce , build time : Fri, 17 Sep 2021 12:59:47 UTC
  
curl-libs-7.78.0-2.ph4.x86_64.rpm | size : 280K , sha256 : a08305bfd802d488f31146f633fa41e9dbd4de749a61caa132a8ebcddee09781 , build time : Fri, 17 Sep 2021 12:59:47 UTC
  
krb5-1.17-5.ph4.x86_64.rpm | size : 1.2M , sha256 : e2cc3819d47f914d1f7f43d0c3c4b1c8b00bc120f550c21a7d9ce69ca629da8e , build time : Fri, 17 Sep 2021 12:57:46 UTC
  
krb5-devel-1.17-5.ph4.x86_64.rpm | size : 132K , sha256 : de5d0e7b58f8e8130b7742fc171a240b6f310665612f2818308a35edaf1a5454 , build time : Fri, 17 Sep 2021 12:57:46 UTC
  
krb5-lang-1.17-5.ph4.x86_64.rpm | size : 68K , sha256 : b70d0c4da0d9afd3a4819ae40a091fe7ac997955f8adb6049296fe963c9c5d78 , build time : Fri, 17 Sep 2021 12:57:46 UTC
