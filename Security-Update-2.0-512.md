



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2022-0512
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate', 'Low']
  
Issue date      : 2022-09-06
  
Affected Release: 2.0

## Details
  
Updates of ['curl', 'sqlite', 'go', 'rpm', 'python3'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
sqlite - ['[CVE-2021-20223](https://nvd.nist.gov/vuln/detail/CVE-2021-20223)']
  
python3 - ['[CVE-2015-20107](https://nvd.nist.gov/vuln/detail/CVE-2015-20107)']

### Important
  
go - ['[CVE-2022-30629](https://nvd.nist.gov/vuln/detail/CVE-2022-30629)', 
'[CVE-2022-30633](https://nvd.nist.gov/vuln/detail/CVE-2022-30633)', 
'[CVE-2022-29804](https://nvd.nist.gov/vuln/detail/CVE-2022-29804)', 
'[CVE-2022-28131](https://nvd.nist.gov/vuln/detail/CVE-2022-28131)', 
'[CVE-2022-30635](https://nvd.nist.gov/vuln/detail/CVE-2022-30635)', 
'[CVE-2022-30630](https://nvd.nist.gov/vuln/detail/CVE-2022-30630)', 
'[CVE-2022-32189](https://nvd.nist.gov/vuln/detail/CVE-2022-32189)', 
'[CVE-2022-30631](https://nvd.nist.gov/vuln/detail/CVE-2022-30631)', 
'[CVE-2022-30632](https://nvd.nist.gov/vuln/detail/CVE-2022-30632)', 
'[CVE-2022-30580](https://nvd.nist.gov/vuln/detail/CVE-2022-30580)']

### Moderate
  
go - ['[CVE-2022-1705](https://nvd.nist.gov/vuln/detail/CVE-2022-1705)', 
'[CVE-2022-1962](https://nvd.nist.gov/vuln/detail/CVE-2022-1962)', 
'[CVE-2022-32148](https://nvd.nist.gov/vuln/detail/CVE-2022-32148)']
  
rpm - ['[CVE-2021-3521](https://nvd.nist.gov/vuln/detail/CVE-2021-3521)']

### Low
  
curl - ['[CVE-2022-35252](https://nvd.nist.gov/vuln/detail/CVE-2022-35252)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
curl-devel-7.83.1-3.ph2.x86_64.rpm | size : 804K , sha256 : 
9438af2752d5fc4adfa8e7f1d41df2b73f967469a8a9fbab945c5cf078a181dd , build time : Tue, 06 Sep 2022 03:10:50 UTC
  
curl-libs-7.83.1-3.ph2.x86_64.rpm | size : 304K , sha256 : 
49cbafe552e2e445be588bcbcc4ee94b3a0505e6b9f6062ec64987f8143b18da , build time : Tue, 06 Sep 2022 03:10:50 UTC
  
curl-7.83.1-3.ph2.x86_64.rpm | size : 216K , sha256 : 031f499749845b122cd6177c7ed52ff4ad0712ccab57b66fbe47b03180b49c8b ,
 build time : Tue, 06 Sep 2022 03:10:50 UTC
  
sqlite-devel-3.32.1-3.ph2.x86_64.rpm | size : 164K , sha256 : 
ca21db90f2e92098db1e69972d3fcb97eb577343bfc870d699c63990c586197a , build time : Tue, 06 Sep 2022 02:56:12 UTC
  
sqlite-libs-3.32.1-3.ph2.x86_64.rpm | size : 636K , sha256 : 
39ca2ea48aa91e3e5af1fbee395c3cfb62450a410c4bc9ae28c3086ff021a973 , build time : Tue, 06 Sep 2022 02:56:12 UTC
  
sqlite-3.32.1-3.ph2.x86_64.rpm | size : 752K , sha256 : 625d8b2b6f17b642d71ba12548ce719d2c4d493d0ffcdedde90713d25ddf79ae
 , build time : Tue, 06 Sep 2022 02:56:12 UTC
  
go-1.18.5-1.ph2.x86_64.rpm | size : 142M , sha256 : 715bcde8b902753743ab81bc719eec78e6967e3979750dea82c76925133a2cee , 
build time : Tue, 06 Sep 2022 03:21:06 UTC
  
go-1.18.5-1.ph2.x86_64.rpm | size : 142M , sha256 : 715bcde8b902753743ab81bc719eec78e6967e3979750dea82c76925133a2cee , 
build time : Tue, 06 Sep 2022 03:21:06 UTC
  
rpm-lang-4.14.2-3.ph2.x86_64.rpm | size : 520K , sha256 : 
62773cbb516030401a9124e93d23d739339023e119faa2884799f8b85deeb2a5 , build time : Tue, 06 Sep 2022 03:02:51 UTC
  
rpm-4.14.2-3.ph2.x86_64.rpm | size : 84K , sha256 : 11437167ef69debccc8607d4881d8beb58455936baf25ef9fe47ffb8a76a1a61 , 
build time : Tue, 06 Sep 2022 03:02:51 UTC
  
rpm-devel-4.14.2-3.ph2.x86_64.rpm | size : 88K , sha256 : 
d9276729d697e492d73873d66fd2f364cd0a9f2888f63b57c0ce361a3d05644c , build time : Tue, 06 Sep 2022 03:02:51 UTC
  
rpm-build-4.14.2-3.ph2.x86_64.rpm | size : 220K , sha256 : 
7681302630aa8dccb1fdce0086fb117e0d9d5f8cecd56d9819afa2420b544b40 , build time : Tue, 06 Sep 2022 03:02:51 UTC
  
rpm-libs-4.14.2-3.ph2.x86_64.rpm | size : 352K , sha256 : 
be6320204e130339cfc9137c47b820cc2a2dbc915a3771fcaed2e927612a2e30 , build time : Tue, 06 Sep 2022 03:02:51 UTC
  
python3-curses-3.6.9-13.ph2.x86_64.rpm | size : 60K , sha256 : 
527c3193e30ac5d846ab2db9ade82b86aa3aa0293316935a0e510ec2fae80e05 , build time : Tue, 06 Sep 2022 03:00:44 UTC
  
python3-libs-3.6.9-13.ph2.x86_64.rpm | size : 7.9M , sha256 : 
f3d6fb243e6cbb52c38ad7397618c8abc47821e1027935a045ede29580d2c79d , build time : Tue, 06 Sep 2022 03:00:44 UTC
  
python3-devel-3.6.9-13.ph2.x86_64.rpm | size : 176K , sha256 : 
e9e5bb0eb4748d56ca70017a128fc9e448b31477a0eed53f4ce83b0530d59330 , build time : Tue, 06 Sep 2022 03:00:44 UTC
  
python3-setuptools-3.6.9-13.ph2.noarch.rpm | size : 540K , sha256 : 
8f320a5f0e120a91e60f8afd8c3880f99592c6e4a59e4ceadff603acb3733346 , build time : Tue, 06 Sep 2022 03:00:44 UTC
  
python3-test-3.6.9-13.ph2.x86_64.rpm | size : 3.5M , sha256 : 
435fb22cd211ebbaba7ecfad10838d58667afe9c5f8f35c3e5a3715e18835a66 , build time : Tue, 06 Sep 2022 03:00:44 UTC
  
python3-3.6.9-13.ph2.x86_64.rpm | size : 1.1M , sha256 : 
efcfeb12f21d7937da0d9898946295270ba6db9550e05f848e27ba1f0e5ef896 , build time : Tue, 06 Sep 2022 03:00:44 UTC
  
python3-tools-3.6.9-13.ph2.x86_64.rpm | size : 12K , sha256 : 
fd6ee15551fb8564b6e89336758cf9ec2588a5e7a8d4574ed9b82bb1d1625d39 , build time : Tue, 06 Sep 2022 03:00:44 UTC
  
python3-xml-3.6.9-13.ph2.x86_64.rpm | size : 100K , sha256 : 
d4198f871c7167936d5c09d2ad5614bb033185250df62699f7cb706d4df94017 , build time : Tue, 06 Sep 2022 03:00:44 UTC
