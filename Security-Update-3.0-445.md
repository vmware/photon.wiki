



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2022-0445
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate', 'Low']
  
Issue date      : 2022-09-05
  
Affected Release: 3.0

## Details
  
Updates of ['gnutls', 'curl', 'go', 'python3'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
python3 - ['[CVE-2015-20107](https://nvd.nist.gov/vuln/detail/CVE-2015-20107)']

### Important
  
gnutls - ['[CVE-2022-2509](https://nvd.nist.gov/vuln/detail/CVE-2022-2509)']
  
go - ['[CVE-2022-30629](https://nvd.nist.gov/vuln/detail/CVE-2022-30629)', 
'[CVE-2022-28131](https://nvd.nist.gov/vuln/detail/CVE-2022-28131)', 
'[CVE-2022-30631](https://nvd.nist.gov/vuln/detail/CVE-2022-30631)', 
'[CVE-2022-30580](https://nvd.nist.gov/vuln/detail/CVE-2022-30580)', 
'[CVE-2022-30630](https://nvd.nist.gov/vuln/detail/CVE-2022-30630)', 
'[CVE-2022-30632](https://nvd.nist.gov/vuln/detail/CVE-2022-30632)', 
'[CVE-2022-30633](https://nvd.nist.gov/vuln/detail/CVE-2022-30633)', 
'[CVE-2022-30635](https://nvd.nist.gov/vuln/detail/CVE-2022-30635)', 
'[CVE-2022-32189](https://nvd.nist.gov/vuln/detail/CVE-2022-32189)']
  
python3 - ['[CVE-2021-28861](https://nvd.nist.gov/vuln/detail/CVE-2021-28861)']

### Moderate
  
go - ['[CVE-2022-1705](https://nvd.nist.gov/vuln/detail/CVE-2022-1705)', 
'[CVE-2022-1962](https://nvd.nist.gov/vuln/detail/CVE-2022-1962)', 
'[CVE-2022-32148](https://nvd.nist.gov/vuln/detail/CVE-2022-32148)', 
'[CVE-2022-29526](https://nvd.nist.gov/vuln/detail/CVE-2022-29526)']

### Low
  
curl - ['[CVE-2022-35252](https://nvd.nist.gov/vuln/detail/CVE-2022-35252)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
gnutls-3.6.16-3.ph3.x86_64.rpm | size : 1.5M , sha256 : 7d65e44d0ec3b46cf433aeed6d18dd1f057d561f495553f8bfa02a074d60a3ee
 , build time : Sun, 04 Sep 2022 18:57:55 UTC
  
gnutls-devel-3.6.16-3.ph3.x86_64.rpm | size : 1.2M , sha256 : 
243387ce37fe221d8058c0e8513c6ede00986e40992f634c75abae7fe7d613e9 , build time : Sun, 04 Sep 2022 18:57:55 UTC
  
curl-libs-7.83.1-3.ph3.x86_64.rpm | size : 304K , sha256 : 
a503b2683fe265b6eacfc231d324604437364a700875ef8cb7dc19fe985178bc , build time : Sun, 04 Sep 2022 18:56:13 UTC
  
curl-7.83.1-3.ph3.x86_64.rpm | size : 156K , sha256 : 36c70fee1f6a646574aae372723223c700fa0af3be5eea0104572d73c5638c54 ,
 build time : Sun, 04 Sep 2022 18:56:13 UTC
  
curl-devel-7.83.1-3.ph3.x86_64.rpm | size : 804K , sha256 : 
775440df88bcb025dc991d0cd70512eb9c473a963a7dfa7cc773b55bb68b7edc , build time : Sun, 04 Sep 2022 18:56:13 UTC
  
go-1.18.5-1.ph3.x86_64.rpm | size : 142M , sha256 : 4a863fc33ea59383147fc404a81937b97ba2f363ec2a4901d556b5eee4ff2c5c , 
build time : Sun, 04 Sep 2022 19:02:22 UTC
  
go-1.18.5-1.ph3.x86_64.rpm | size : 142M , sha256 : 4a863fc33ea59383147fc404a81937b97ba2f363ec2a4901d556b5eee4ff2c5c , 
build time : Sun, 04 Sep 2022 19:02:22 UTC
  
python3-setuptools-3.7.5-21.ph3.noarch.rpm | size : 548K , sha256 : 
10139ccfded6982c74a75c70f745e8e4d3763a6ace9a1c50fc9ae197d4e2abd2 , build time : Sun, 04 Sep 2022 18:53:09 UTC
  
python3-libs-3.7.5-21.ph3.x86_64.rpm | size : 8.1M , sha256 : 
63f60b2a71577cc847413ec8f042954f716d3dcfe6089c43ab6a41347c6483ee , build time : Sun, 04 Sep 2022 18:53:09 UTC
  
python3-tools-3.7.5-21.ph3.x86_64.rpm | size : 16K , sha256 : 
a50801e1cfb6939434844fa73b8541641b163f9fdcd8972171886ec2c6630fb7 , build time : Sun, 04 Sep 2022 18:53:09 UTC
  
python3-3.7.5-21.ph3.x86_64.rpm | size : 1.2M , sha256 : 
399e3f90cabc73690700c8e2be61a83d1540ed6c1d6fd082e102a1612a746ea6 , build time : Sun, 04 Sep 2022 18:53:09 UTC
  
python3-curses-3.7.5-21.ph3.x86_64.rpm | size : 60K , sha256 : 
be410410932a2703e81845ffb5d84df0c1598be0e9eeca59000c05ad3fd231bd , build time : Sun, 04 Sep 2022 18:53:09 UTC
  
python3-xml-3.7.5-21.ph3.x86_64.rpm | size : 100K , sha256 : 
dcfa042d785d5ce0f3d29b0ff46a6acb410127bde1b8a8af07dc82c3170682c9 , build time : Sun, 04 Sep 2022 18:53:09 UTC
  
python3-devel-3.7.5-21.ph3.x86_64.rpm | size : 188K , sha256 : 
7b0332f952a7cade19b60db9928767fc63d2b0eec2b290050feb5c3200853ee8 , build time : Sun, 04 Sep 2022 18:53:09 UTC
  
python3-test-3.7.5-21.ph3.x86_64.rpm | size : 3.7M , sha256 : 
d0f17f0b3dcee3827fe1c7b70361b8ee257f4d7389a45a5b60c624dd7c7a63c6 , build time : Sun, 04 Sep 2022 18:53:09 UTC
  
python3-setuptools-3.7.5-21.ph3.noarch.rpm | size : 548K , sha256 : 
10139ccfded6982c74a75c70f745e8e4d3763a6ace9a1c50fc9ae197d4e2abd2 , build time : Sun, 04 Sep 2022 18:53:09 UTC
  
python3-libs-3.7.5-21.ph3.x86_64.rpm | size : 8.1M , sha256 : 
63f60b2a71577cc847413ec8f042954f716d3dcfe6089c43ab6a41347c6483ee , build time : Sun, 04 Sep 2022 18:53:09 UTC
  
python3-tools-3.7.5-21.ph3.x86_64.rpm | size : 16K , sha256 : 
a50801e1cfb6939434844fa73b8541641b163f9fdcd8972171886ec2c6630fb7 , build time : Sun, 04 Sep 2022 18:53:09 UTC
  
python3-3.7.5-21.ph3.x86_64.rpm | size : 1.2M , sha256 : 
399e3f90cabc73690700c8e2be61a83d1540ed6c1d6fd082e102a1612a746ea6 , build time : Sun, 04 Sep 2022 18:53:09 UTC
  
python3-curses-3.7.5-21.ph3.x86_64.rpm | size : 60K , sha256 : 
be410410932a2703e81845ffb5d84df0c1598be0e9eeca59000c05ad3fd231bd , build time : Sun, 04 Sep 2022 18:53:09 UTC
  
python3-xml-3.7.5-21.ph3.x86_64.rpm | size : 100K , sha256 : 
dcfa042d785d5ce0f3d29b0ff46a6acb410127bde1b8a8af07dc82c3170682c9 , build time : Sun, 04 Sep 2022 18:53:09 UTC
  
python3-devel-3.7.5-21.ph3.x86_64.rpm | size : 188K , sha256 : 
7b0332f952a7cade19b60db9928767fc63d2b0eec2b290050feb5c3200853ee8 , build time : Sun, 04 Sep 2022 18:53:09 UTC
  
python3-test-3.7.5-21.ph3.x86_64.rpm | size : 3.7M , sha256 : 
d0f17f0b3dcee3827fe1c7b70361b8ee257f4d7389a45a5b60c624dd7c7a63c6 , build time : Sun, 04 Sep 2022 18:53:09 UTC
