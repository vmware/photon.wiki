



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2019-0173
  
Type            : Security
  
Severity        : ['Important', 'Moderate', 'Low']
  
Issue date      : 2019-09-03
  
Affected Release: 2.0

## Details
  
Updates of ['tcpdump', 'redis', 'go', 'openjdk8', 'binutils'] packages of Photon OS have been released.
## Affected Packages

### Important
  
redis - ['[CVE-2019-10193](https://nvd.nist.gov/vuln/detail/CVE-2019-10193)']
  
go - ['[CVE-2019-6486](https://nvd.nist.gov/vuln/detail/CVE-2019-6486)']
  
binutils - ['[CVE-2019-9075](https://nvd.nist.gov/vuln/detail/CVE-2019-9075)', 
'[CVE-2019-9077](https://nvd.nist.gov/vuln/detail/CVE-2019-9077)']

### Moderate
  
openjdk8 - ['[CVE-2019-2821](https://nvd.nist.gov/vuln/detail/CVE-2019-2821)', 
'[CVE-2019-2745](https://nvd.nist.gov/vuln/detail/CVE-2019-2745)', 
'[CVE-2019-2769](https://nvd.nist.gov/vuln/detail/CVE-2019-2769)', 
'[CVE-2019-2762](https://nvd.nist.gov/vuln/detail/CVE-2019-2762)', 
'[CVE-2019-2816](https://nvd.nist.gov/vuln/detail/CVE-2019-2816)']
  
binutils - ['[CVE-2018-18309](https://nvd.nist.gov/vuln/detail/CVE-2018-18309)', 
'[CVE-2019-14444](https://nvd.nist.gov/vuln/detail/CVE-2019-14444)', 
'[CVE-2019-14250](https://nvd.nist.gov/vuln/detail/CVE-2019-14250)', 
'[CVE-2019-1010204](https://nvd.nist.gov/vuln/detail/CVE-2019-1010204)', 
'[CVE-2019-12972](https://nvd.nist.gov/vuln/detail/CVE-2019-12972)']

### Low
  
tcpdump - ['[CVE-2019-1010220](https://nvd.nist.gov/vuln/detail/CVE-2019-1010220)']
  
openjdk8 - ['[CVE-2019-2818](https://nvd.nist.gov/vuln/detail/CVE-2019-2818)', 
'[CVE-2019-2786](https://nvd.nist.gov/vuln/detail/CVE-2019-2786)', 
'[CVE-2019-2842](https://nvd.nist.gov/vuln/detail/CVE-2019-2842)', 
'[CVE-2019-2766](https://nvd.nist.gov/vuln/detail/CVE-2019-2766)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
tcpdump-4.9.2-3.ph2.x86_64.rpm | size : 892K , sha256 : b07e4566d4bcb6cae5026d934fc29dcf609a462a34478f292532d53ff503452d
 , build time : Sat, 31 Aug 2019 05:27:01 UTC
  
redis-4.0.14-1.ph2.x86_64.rpm | size : 2.5M , sha256 : 966492e8debb24177c07d41038b78b25e1f65ce33a9d9c47475282c8f17e435a 
, build time : Sat, 31 Aug 2019 05:29:36 UTC
  
go-1.9.4-6.ph2.x86_64.rpm | size : 66M , sha256 : 60c218b47785453e6741fbfd3ec18e32cc665b7b605a103f0df9ab70369f64b7 , 
build time : Sat, 31 Aug 2019 05:32:36 UTC
  
openjdk8-1.8.0.222-1.ph2.x86_64.rpm | size : 12M , sha256 : 
a59b6100f954d99a006d48be5ea6de062554da3046537cbf614fd2eb38bf853f , build time : Sat, 31 Aug 2019 05:52:56 UTC
  
openjre8-1.8.0.222-1.ph2.x86_64.rpm | size : 41M , sha256 : 
ed63021ac5ca7d251338be2461628bf67959efebc5bb21c86b364d23ff0e8cec , build time : Sat, 31 Aug 2019 05:52:56 UTC
  
openjdk8-sample-1.8.0.222-1.ph2.x86_64.rpm | size : 460K , sha256 : 
58c936cc9f0d81191958bc64dff1b04379a101d1fe85cb537599b982ef70ca8a , build time : Sat, 31 Aug 2019 05:52:56 UTC
  
openjdk8-doc-1.8.0.222-1.ph2.x86_64.rpm | size : 2.4M , sha256 : 
e0cf990e4003965676d470952ec1661ddb3c8ed029aa7840bbf77085e8c05d8a , build time : Sat, 31 Aug 2019 05:52:56 UTC
  
openjdk8-1.8.0.222-1.ph2.x86_64.rpm | size : 12M , sha256 : 
a59b6100f954d99a006d48be5ea6de062554da3046537cbf614fd2eb38bf853f , build time : Sat, 31 Aug 2019 05:52:56 UTC
  
openjre8-1.8.0.222-1.ph2.x86_64.rpm | size : 41M , sha256 : 
ed63021ac5ca7d251338be2461628bf67959efebc5bb21c86b364d23ff0e8cec , build time : Sat, 31 Aug 2019 05:52:56 UTC
  
openjdk8-sample-1.8.0.222-1.ph2.x86_64.rpm | size : 460K , sha256 : 
58c936cc9f0d81191958bc64dff1b04379a101d1fe85cb537599b982ef70ca8a , build time : Sat, 31 Aug 2019 05:52:56 UTC
  
openjdk8-doc-1.8.0.222-1.ph2.x86_64.rpm | size : 2.4M , sha256 : 
e0cf990e4003965676d470952ec1661ddb3c8ed029aa7840bbf77085e8c05d8a , build time : Sat, 31 Aug 2019 05:52:56 UTC
  
binutils-2.32-1.ph2.x86_64.rpm | size : 8.5M , sha256 : 2b552106839aad05982c0ad7140fecfb6492175e117d6657a979d81981233057
 , build time : Sat, 31 Aug 2019 05:13:34 UTC
  
binutils-devel-2.32-1.ph2.x86_64.rpm | size : 936K , sha256 : 
55419fb8ca6889d023502742e5c43fdcb1a0e39900321dafc623a805ea1ae259 , build time : Sat, 31 Aug 2019 05:13:34 UTC
  
binutils-2.32-1.ph2.x86_64.rpm | size : 8.5M , sha256 : 2b552106839aad05982c0ad7140fecfb6492175e117d6657a979d81981233057
 , build time : Sat, 31 Aug 2019 05:13:34 UTC
  
binutils-devel-2.32-1.ph2.x86_64.rpm | size : 936K , sha256 : 
55419fb8ca6889d023502742e5c43fdcb1a0e39900321dafc623a805ea1ae259 , build time : Sat, 31 Aug 2019 05:13:34 UTC
