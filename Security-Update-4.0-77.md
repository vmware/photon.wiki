



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-0077
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2021-08-09
  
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
'[CVE-2021-2352](https://nvd.nist.gov/vuln/detail/CVE-2021-2352)', 
'[CVE-2021-2356](https://nvd.nist.gov/vuln/detail/CVE-2021-2356)', 
'[CVE-2021-2357](https://nvd.nist.gov/vuln/detail/CVE-2021-2357)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['glibc'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
falco-0.25.0-5.0510046002.ph4.x86_64.rpm | size : 2.0M , sha256 : 
73d2857e555f9258251ff0c98750b0a75a144f60f2bc744bb936ec485f6e9647 , build time : Mon, 09 Aug 2021 17:14:56 UTC
  
mysql-devel-8.0.26-2.ph4.aarch64.rpm | size : 1.9M , sha256 : 
24dcd427f9fad22598f5bd783be1a90adf0f6b62d8668b6b1da27d825853f562 , build time : Mon, 09 Aug 2021 17:17:15 UTC
  
mysql-devel-8.0.26-2.ph4.aarch64.rpm | size : 1.9M , sha256 : 
24dcd427f9fad22598f5bd783be1a90adf0f6b62d8668b6b1da27d825853f562 , build time : Mon, 09 Aug 2021 17:17:15 UTC
  
glibc-2.32-8.ph4.x86_64.rpm | size : 2.7M , sha256 : 0355d6b935a310c0a25ea8856e3f67be50d581117aeff97aba25f5060f55f52f , 
build time : Mon, 09 Aug 2021 17:07:20 UTC
  
glibc-devel-2.32-8.ph4.aarch64.rpm | size : 1.6M , sha256 : 
85998be7bded9a3cda6a3f8f05fe4d40b100aa349c77e379311ccf590d3141b0 , build time : Mon, 09 Aug 2021 17:07:05 UTC
  
glibc-lang-2.32-8.ph4.x86_64.rpm | size : 724K , sha256 : 
6d73a3acf8003d6986067cdd256895f1cfed966c7ec31f15063c991b5f330da1 , build time : Mon, 09 Aug 2021 17:07:20 UTC
  
glibc-i18n-2.32-8.ph4.x86_64.rpm | size : 3.7M , sha256 : 
adc5ab099ab2fb7d8039dc48e7862372592ef6d29903de5e94295702f065f281 , build time : Mon, 09 Aug 2021 17:07:20 UTC
  
glibc-iconv-2.32-8.ph4.aarch64.rpm | size : 1.6M , sha256 : 
2185d5563e2e9318067137e6ccf46e42b7886e234b0ad64612e52013d91b6b66 , build time : Mon, 09 Aug 2021 17:07:05 UTC
  
glibc-tools-2.32-8.ph4.aarch64.rpm | size : 296K , sha256 : 
b78bb0f3d939e4c65b0970a4d114f041e0f41a23f6d1a5dc1d56051ac0d59082 , build time : Mon, 09 Aug 2021 17:07:05 UTC
  
glibc-nscd-2.32-8.ph4.x86_64.rpm | size : 80K , sha256 : 
143632b28f19be80d2333bce0ee806154e3eeaaea91dc0a832a00de50d52f0aa , build time : Mon, 09 Aug 2021 17:07:20 UTC
