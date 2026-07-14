



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2025-4.0-0887
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate', 'Low']
  
Issue date      : 2025-10-10
  
Affected Release: 4.0

## Details
  
Updates of ['linux', 'expat', 'libxslt'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
libxslt - ['[CVE-2025-7425](https://nvd.nist.gov/vuln/detail/CVE-2025-7425)']

### Important
  
linux - ['[CVE-2025-39967](https://nvd.nist.gov/vuln/detail/CVE-2025-39967)', '[CVE-2025-39986](https://nvd.nist.gov/vuln/detail/CVE-2025-39986)', '[CVE-2025-39955](https://nvd.nist.gov/vuln/detail/CVE-2025-39955)', '[CVE-2025-39987](https://nvd.nist.gov/vuln/detail/CVE-2025-39987)', '[CVE-2025-39985](https://nvd.nist.gov/vuln/detail/CVE-2025-39985)', '[CVE-2025-39869](https://nvd.nist.gov/vuln/detail/CVE-2025-39869)', '[CVE-2025-39913](https://nvd.nist.gov/vuln/detail/CVE-2025-39913)', '[CVE-2025-39883](https://nvd.nist.gov/vuln/detail/CVE-2025-39883)', '[CVE-2025-39945](https://nvd.nist.gov/vuln/detail/CVE-2025-39945)', '[CVE-2025-39951](https://nvd.nist.gov/vuln/detail/CVE-2025-39951)', '[CVE-2025-39969](https://nvd.nist.gov/vuln/detail/CVE-2025-39969)', '[CVE-2025-39911](https://nvd.nist.gov/vuln/detail/CVE-2025-39911)', '[CVE-2025-40011](https://nvd.nist.gov/vuln/detail/CVE-2025-40011)']
  
expat - ['[CVE-2025-59375](https://nvd.nist.gov/vuln/detail/CVE-2025-59375)']
  
libxslt - ['[CVE-2025-7424](https://nvd.nist.gov/vuln/detail/CVE-2025-7424)']

### Moderate
  
linux - ['[CVE-2025-40020](https://nvd.nist.gov/vuln/detail/CVE-2025-40020)', '[CVE-2025-39972](https://nvd.nist.gov/vuln/detail/CVE-2025-39972)', '[CVE-2024-38548](https://nvd.nist.gov/vuln/detail/CVE-2024-38548)', '[CVE-2025-39949](https://nvd.nist.gov/vuln/detail/CVE-2025-39949)', '[CVE-2025-39923](https://nvd.nist.gov/vuln/detail/CVE-2025-39923)', '[CVE-2025-23143](https://nvd.nist.gov/vuln/detail/CVE-2025-23143)', '[CVE-2025-39973](https://nvd.nist.gov/vuln/detail/CVE-2025-39973)', '[CVE-2025-39937](https://nvd.nist.gov/vuln/detail/CVE-2025-39937)', '[CVE-2025-39970](https://nvd.nist.gov/vuln/detail/CVE-2025-39970)', '[CVE-2025-40006](https://nvd.nist.gov/vuln/detail/CVE-2025-40006)', '[CVE-2025-39885](https://nvd.nist.gov/vuln/detail/CVE-2025-39885)', '[CVE-2025-39980](https://nvd.nist.gov/vuln/detail/CVE-2025-39980)', '[CVE-2025-39953](https://nvd.nist.gov/vuln/detail/CVE-2025-39953)', '[CVE-2025-39968](https://nvd.nist.gov/vuln/detail/CVE-2025-39968)', '[CVE-2025-39907](https://nvd.nist.gov/vuln/detail/CVE-2025-39907)', '[CVE-2025-21861](https://nvd.nist.gov/vuln/detail/CVE-2025-21861)', '[CVE-2025-39876](https://nvd.nist.gov/vuln/detail/CVE-2025-39876)', '[CVE-2025-39971](https://nvd.nist.gov/vuln/detail/CVE-2025-39971)']

### Low
  
linux - ['[CVE-2025-39964](https://nvd.nist.gov/vuln/detail/CVE-2025-39964)', '[CVE-2025-40021](https://nvd.nist.gov/vuln/detail/CVE-2025-40021)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-5.10.245-1.ph4.x86_64.rpm | size : 32M , sha256 : 5ecfe15f8880fda9bff4363d52d0e2448dc9bc7dbd8c168fb417a63a35098a4c , build time : Fri, 10 Oct 2025 11:00:26 UTC
  
linux-aws-5.10.245-1.ph4.x86_64.rpm | size : 25M , sha256 : d52eeb782e4aca54df2d2e13dd3dfcecd870378cf9fdf4914cc24213741e113b , build time : Fri, 10 Oct 2025 09:52:49 UTC
  
linux-aws-devel-5.10.245-1.ph4.x86_64.rpm | size : 12M , sha256 : 0fa748f80b8f85e692959c89786027ac44ff9adc0944d00b9220602904bdfb33 , build time : Fri, 10 Oct 2025 09:52:49 UTC
  
linux-aws-docs-5.10.245-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 4f1ebe88763360bad4e73f2620244556a4f825ed684d6ad63ea8dc7f12601338 , build time : Fri, 10 Oct 2025 09:52:49 UTC
  
linux-aws-drivers-gpu-5.10.245-1.ph4.x86_64.rpm | size : 2.4M , sha256 : 69098df0512444db2eefeed64d40dacc5fd08ccd4d54d3d51402e548fca704e1 , build time : Fri, 10 Oct 2025 09:52:49 UTC
  
linux-aws-oprofile-5.10.245-1.ph4.x86_64.rpm | size : 56K , sha256 : 32aa3990b806be13a7f78efec521a8ee8171a997386887f518dbba4be59de320 , build time : Fri, 10 Oct 2025 09:52:49 UTC
  
linux-aws-sound-5.10.245-1.ph4.x86_64.rpm | size : 284K , sha256 : 9a49b629cf064b25b7fb1f6d3579591c6ce76befad150bc5cd71e37adca6f1a0 , build time : Fri, 10 Oct 2025 09:52:49 UTC
  
linux-devel-5.10.245-1.ph4.x86_64.rpm | size : 12M , sha256 : 672beb18060c7ca50494613c09ee5f2223fccc4e2f4f8f5ce321c94d6a703d81 , build time : Fri, 10 Oct 2025 09:52:49 UTC
  
linux-docs-5.10.245-1.ph4.x86_64.rpm | size : 7.9M , sha256 : a43548c1fd910075d3f39c760610fee52db8b3c0ad2e9804be11ca53b3e2ca89 , build time : Fri, 10 Oct 2025 09:52:49 UTC
  
linux-drivers-gpu-5.10.245-1.ph4.x86_64.rpm | size : 3.8M , sha256 : adb39bc7ee5e1630e1bb845c66336f783960e5c929a2dca5dbe2c0c5460f9418 , build time : Fri, 10 Oct 2025 09:52:49 UTC
  
linux-drivers-intel-sgx-5.10.245-1.ph4.x86_64.rpm | size : 72K , sha256 : adf7f3b278f0354e57dc62b18ba65c73147d93c3712c5b160edb6baa9780c83a , build time : Fri, 10 Oct 2025 09:52:49 UTC
  
linux-drivers-sound-5.10.245-1.ph4.x86_64.rpm | size : 676K , sha256 : 088d8723bb5ec008792d34b6c481093c665ebce7d85b47008e2053a8ebd5c8b8 , build time : Fri, 10 Oct 2025 09:52:49 UTC
  
linux-esx-5.10.245-1.ph4.x86_64.rpm | size : 14M , sha256 : a56f1e72b7a0fba3af4480dd62c189690f17da8d45831cb1174f5a6118f31410 , build time : Fri, 10 Oct 2025 10:58:22 UTC
  
linux-esx-devel-5.10.245-1.ph4.x86_64.rpm | size : 11M , sha256 : e5fa4e59485466efcd167308d8437d1699345f78cebe9c17443f253107a4da48 , build time : Fri, 10 Oct 2025 09:52:48 UTC
  
linux-esx-docs-5.10.245-1.ph4.x86_64.rpm | size : 7.9M , sha256 : 988ed58a8d1058b43e57cf1d252d2941936507a7ca02f9c46a7c560b43459c1e , build time : Fri, 10 Oct 2025 09:52:48 UTC
  
linux-oprofile-5.10.245-1.ph4.x86_64.rpm | size : 80K , sha256 : 2bb2b23177a4868b0a333d4d8b425d99c386e5c53c37e45822129c4e54418534 , build time : Fri, 10 Oct 2025 09:52:49 UTC
  
linux-python3-perf-5.10.245-1.ph4.x86_64.rpm | size : 188K , sha256 : 4f2f23d72acd5fdf85c2e8e020c142443192c010f62addb8d791eff528f3d293 , build time : Fri, 10 Oct 2025 09:52:49 UTC
  
linux-secure-5.10.245-1.ph4.x86_64.rpm | size : 26M , sha256 : 3dba247b5e089aaeaa8300abd484ba892ccd600e7b7e6d56fae314aac46d169d , build time : Fri, 10 Oct 2025 10:58:05 UTC
  
linux-secure-devel-5.10.245-1.ph4.x86_64.rpm | size : 12M , sha256 : 32221cc1097e774a9ee99d53511844010c1e6924c3b675dc1d635374ea1f5b70 , build time : Fri, 10 Oct 2025 09:52:46 UTC
  
linux-secure-docs-5.10.245-1.ph4.x86_64.rpm | size : 7.9M , sha256 : 6ca17ed931241657c406d7a80cf98a47d3f7c7bf44d74121d77624d5292b6151 , build time : Fri, 10 Oct 2025 09:52:46 UTC
  
linux-tools-5.10.245-1.ph4.x86_64.rpm | size : 1.7M , sha256 : 17c52184114d94d6435b7df355a889e6e7d108f4cb87ae3dffae1141ff605543 , build time : Fri, 10 Oct 2025 09:52:49 UTC
  
expat-2.7.3-1.ph4.x86_64.rpm | size : 24K , sha256 : 72ad31d8de02ab05ea458aaf678cadd853a6289939f85e60f2dbea8179ad8872 , build time : Fri, 10 Oct 2025 09:48:51 UTC
  
expat-devel-2.7.3-1.ph4.x86_64.rpm | size : 28K , sha256 : 38d82627549f9baf8aedfa114e7d69b924b9e2ecbdc3a5847dfc2d17e648487e , build time : Fri, 10 Oct 2025 09:48:51 UTC
  
expat-docs-2.7.3-1.ph4.x86_64.rpm | size : 36K , sha256 : e1dc2b1ddb271687c35fa25f77391dd51f7868424613b176e569266cb222698b , build time : Fri, 10 Oct 2025 09:48:51 UTC
  
expat-libs-2.7.3-1.ph4.x86_64.rpm | size : 84K , sha256 : 504e176d1c4f1c60c9e31ffe076c0c8608ca9f5043400b6b3bb6434d144bc38b , build time : Fri, 10 Oct 2025 09:48:51 UTC
  
libxslt-1.1.39-2.ph4.x86_64.rpm | size : 168K , sha256 : d8235e59a8161ad4255b6051bdd85061d79c291fdf0300d266aa86ec4241fbdd , build time : Fri, 10 Oct 2025 09:53:14 UTC
  
libxslt-devel-1.1.39-2.ph4.x86_64.rpm | size : 108K , sha256 : 22886c5f376f0e64ced3883401f604391473ad713d75be3357457e3a630660b9 , build time : Fri, 10 Oct 2025 09:53:14 UTC
