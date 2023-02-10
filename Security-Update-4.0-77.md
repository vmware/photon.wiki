



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-4.0-0077
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2021-08-10
  
Affected Release: 4.0

## Details
  
Updates of ['falco', 'mysql', 'glibc'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
glibc - ['[CVE-2021-35942](https://nvd.nist.gov/vuln/detail/CVE-2021-35942)']

### Important
  
falco - ['[CVE-2021-33505](https://nvd.nist.gov/vuln/detail/CVE-2021-33505)']

### Moderate
  
mysql - ['[CVE-2021-2354](https://nvd.nist.gov/vuln/detail/CVE-2021-2354)', 
'[CVE-2021-2339](https://nvd.nist.gov/vuln/detail/CVE-2021-2339)', 
'[CVE-2021-2356](https://nvd.nist.gov/vuln/detail/CVE-2021-2356)', 
'[CVE-2021-2357](https://nvd.nist.gov/vuln/detail/CVE-2021-2357)', 
'[CVE-2021-2352](https://nvd.nist.gov/vuln/detail/CVE-2021-2352)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['glibc'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
falco-0.25.0-5.0510046002.ph4.x86_64.rpm | size : 2.0M , sha256 : 
73d2857e555f9258251ff0c98750b0a75a144f60f2bc744bb936ec485f6e9647 , build time : Mon, 09 Aug 2021 17:14:56 UTC
  
mysql-8.0.26-2.ph4.x86_64.rpm | size : 30M , sha256 : 9c02260784fadffa17643e9865e2f31e94fc87c8390db1eda34c20b0b7c6dba5 ,
 build time : Mon, 09 Aug 2021 17:14:37 UTC
  
mysql-devel-8.0.26-2.ph4.x86_64.rpm | size : 1.9M , sha256 : 
e4a30f6af1f8d1327f7eaa5c9be1b5ef62b52071b09fed15c3e8c46a8f03823a , build time : Mon, 09 Aug 2021 17:14:37 UTC
  
mysql-8.0.26-2.ph4.x86_64.rpm | size : 30M , sha256 : 9c02260784fadffa17643e9865e2f31e94fc87c8390db1eda34c20b0b7c6dba5 ,
 build time : Mon, 09 Aug 2021 17:14:37 UTC
  
mysql-devel-8.0.26-2.ph4.x86_64.rpm | size : 1.9M , sha256 : 
e4a30f6af1f8d1327f7eaa5c9be1b5ef62b52071b09fed15c3e8c46a8f03823a , build time : Mon, 09 Aug 2021 17:14:37 UTC
  
mysql-8.0.26-2.ph4.x86_64.rpm | size : 30M , sha256 : 9c02260784fadffa17643e9865e2f31e94fc87c8390db1eda34c20b0b7c6dba5 ,
 build time : Mon, 09 Aug 2021 17:14:37 UTC
  
mysql-devel-8.0.26-2.ph4.x86_64.rpm | size : 1.9M , sha256 : 
e4a30f6af1f8d1327f7eaa5c9be1b5ef62b52071b09fed15c3e8c46a8f03823a , build time : Mon, 09 Aug 2021 17:14:37 UTC
  
mysql-8.0.26-2.ph4.x86_64.rpm | size : 30M , sha256 : 9c02260784fadffa17643e9865e2f31e94fc87c8390db1eda34c20b0b7c6dba5 ,
 build time : Mon, 09 Aug 2021 17:14:37 UTC
  
mysql-devel-8.0.26-2.ph4.x86_64.rpm | size : 1.9M , sha256 : 
e4a30f6af1f8d1327f7eaa5c9be1b5ef62b52071b09fed15c3e8c46a8f03823a , build time : Mon, 09 Aug 2021 17:14:37 UTC
  
mysql-8.0.26-2.ph4.x86_64.rpm | size : 30M , sha256 : 9c02260784fadffa17643e9865e2f31e94fc87c8390db1eda34c20b0b7c6dba5 ,
 build time : Mon, 09 Aug 2021 17:14:37 UTC
  
mysql-devel-8.0.26-2.ph4.x86_64.rpm | size : 1.9M , sha256 : 
e4a30f6af1f8d1327f7eaa5c9be1b5ef62b52071b09fed15c3e8c46a8f03823a , build time : Mon, 09 Aug 2021 17:14:37 UTC
  
glibc-2.32-8.ph4.x86_64.rpm | size : 2.7M , sha256 : 0355d6b935a310c0a25ea8856e3f67be50d581117aeff97aba25f5060f55f52f , 
build time : Mon, 09 Aug 2021 17:07:20 UTC
  
glibc-devel-2.32-8.ph4.x86_64.rpm | size : 1.9M , sha256 : 
567902d8d77082f7421d986857c5fb33061e74c32290d668bd124267dae56dec , build time : Mon, 09 Aug 2021 17:07:20 UTC
  
glibc-i18n-2.32-8.ph4.x86_64.rpm | size : 3.7M , sha256 : 
adc5ab099ab2fb7d8039dc48e7862372592ef6d29903de5e94295702f065f281 , build time : Mon, 09 Aug 2021 17:07:20 UTC
  
glibc-iconv-2.32-8.ph4.x86_64.rpm | size : 1.6M , sha256 : 
6b588411c171adb0779ab3763a85573140d1a4b54b7c29abb28922c183d731f4 , build time : Mon, 09 Aug 2021 17:07:20 UTC
  
glibc-lang-2.32-8.ph4.x86_64.rpm | size : 724K , sha256 : 
6d73a3acf8003d6986067cdd256895f1cfed966c7ec31f15063c991b5f330da1 , build time : Mon, 09 Aug 2021 17:07:20 UTC
  
glibc-nscd-2.32-8.ph4.x86_64.rpm | size : 80K , sha256 : 
143632b28f19be80d2333bce0ee806154e3eeaaea91dc0a832a00de50d52f0aa , build time : Mon, 09 Aug 2021 17:07:20 UTC
  
glibc-tools-2.32-8.ph4.x86_64.rpm | size : 332K , sha256 : 
5eaf3b35521153ae8869cc01685222a1953e14e0261b4d68cf43445049140f35 , build time : Mon, 09 Aug 2021 17:07:20 UTC
