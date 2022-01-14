



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2019-0134
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2019-02-25
  
Affected Release: 2.0

## Details
  
Updates of ['linux', 'glibc', 'keepalived', 'binutils', 'rsyslog'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2019-8912](https://nvd.nist.gov/vuln/detail/CVE-2019-8912)']
  
glibc - ['[CVE-2018-19591](https://nvd.nist.gov/vuln/detail/CVE-2018-19591)']
  
binutils - ['[CVE-2018-1000876](https://nvd.nist.gov/vuln/detail/CVE-2018-1000876)', 
'[CVE-2018-19931](https://nvd.nist.gov/vuln/detail/CVE-2018-19931)']
  
rsyslog - ['[CVE-2018-16881](https://nvd.nist.gov/vuln/detail/CVE-2018-16881)']

### Moderate
  
keepalived - ['[CVE-2018-19044](https://nvd.nist.gov/vuln/detail/CVE-2018-19044)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'glibc'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-4.9.154-2.ph2.x86_64.rpm | size : 20M , sha256 : 6e46194af8403c5511750b02dad10df0d73f27cf577de46994076e5c377f8c0f 
, build time : Mon, 25 Feb 2019 13:25:51 UTC
  
linux-docs-4.9.154-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
9283308263dcba2774d7c2b074636882b5450ac84341a5b36670808c159f94a7 , build time : Sun, 24 Feb 2019 23:42:46 UTC
  
linux-devel-4.9.154-2.ph2.x86_64.rpm | size : 11M , sha256 : 
7323c4e22e44e8631f62356394d2b75719fbfd072bcec53c134016a1990c1c70 , build time : Sun, 24 Feb 2019 23:42:46 UTC
  
linux-drivers-gpu-4.9.154-2.ph2.x86_64.rpm | size : 1.5M , sha256 : 
786d7bf066ac973f927d3fd1eebb147addaabb8b562ec437833e5cf00b9ce60c , build time : Sun, 24 Feb 2019 23:42:46 UTC
  
linux-sound-4.9.154-2.ph2.x86_64.rpm | size : 268K , sha256 : 
11ae2596ba84249e298647147936bc60eee086892e181ae688c1617b35d80d55 , build time : Sun, 24 Feb 2019 23:42:46 UTC
  
linux-oprofile-4.9.154-2.ph2.x86_64.rpm | size : 48K , sha256 : 
d8d4b3b65b59c5de44899aa80f5f03c4641a39c714a6b95b66eade0f8f7c6c19 , build time : Sun, 24 Feb 2019 23:42:46 UTC
  
linux-tools-4.9.154-2.ph2.x86_64.rpm | size : 8.2M , sha256 : 
066b05f2c5c6f4cc5bbe7d690fbc1137f662a241aa868791c7a254843eb4f9ae , build time : Sun, 24 Feb 2019 23:42:46 UTC
  
glibc-2.26-14.ph2.x86_64.rpm | size : 3.5M , sha256 : 7f731aba9e787e8249ede2eb137d37881daedd9220caa3731d47c75b56d89a6f ,
 build time : Sat, 23 Feb 2019 14:30:17 UTC
  
glibc-devel-2.26-14.ph2.x86_64.rpm | size : 3.0M , sha256 : 
ace8f4b70af16a1437f3d765e4b05f5afdfc07dfc993ff229d1da2f2f8537b6f , build time : Sat, 23 Feb 2019 14:30:17 UTC
  
glibc-lang-2.26-14.ph2.x86_64.rpm | size : 1.4M , sha256 : 
bdd54f60c4a3343b93c1da7077cf73234a623e25720db9c74d67feb9b4488423 , build time : Sat, 23 Feb 2019 14:30:17 UTC
  
glibc-i18n-2.26-14.ph2.x86_64.rpm | size : 3.4M , sha256 : 
9d53d6afd871a6e99c4618d9fe73f3fdf4f192224ce4584b28396518e3465ba9 , build time : Sat, 23 Feb 2019 14:30:17 UTC
  
glibc-iconv-2.26-14.ph2.x86_64.rpm | size : 2.6M , sha256 : 
84be1c8b0cd7c4c9e5f563989fae6e8885ee7c3a0fea5a151480cf3883ea9cc2 , build time : Sat, 23 Feb 2019 14:30:17 UTC
  
glibc-tools-2.26-14.ph2.x86_64.rpm | size : 392K , sha256 : 
4f91c89bce240464f45632fe62b9bdbed58d923ff2c17b030429e53240c31162 , build time : Sat, 23 Feb 2019 14:30:17 UTC
  
glibc-nscd-2.26-14.ph2.x86_64.rpm | size : 80K , sha256 : 
07f6091ac5e90a138bf5e06d531479e0a978d25254bf2f846352e9e0879e0b63 , build time : Sat, 23 Feb 2019 14:30:17 UTC
  
keepalived-1.3.5-3.ph2.x86_64.rpm | size : 276K , sha256 : 
03c63dacabed3180da3b7fd325254242de3aacb4e14182e5fce84a34f7989373 , build time : Sun, 24 Feb 2019 22:56:46 UTC
  
binutils-2.31-3.ph2.x86_64.rpm | size : 8.5M , sha256 : 413b97dada55f00ccce1d04a531763cb790724ec95e8e6ef9cf583ce434c1df1
 , build time : Sat, 23 Feb 2019 15:35:07 UTC
  
binutils-devel-2.31-3.ph2.x86_64.rpm | size : 956K , sha256 : 
5554ac12182f5fdae16194b9bea8673ef6e7eb83a4e9634be914207ad7320b4c , build time : Sat, 23 Feb 2019 15:35:07 UTC
  
rsyslog-8.26.0-7.ph2.x86_64.rpm | size : 732K , sha256 : 
aeff9f9ac2d8a4523a5322bd60308c1bc5ecbb7980e8cfb477ce6889a04976ac , build time : Sun, 24 Feb 2019 22:57:49 UTC
