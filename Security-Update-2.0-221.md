



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2020-0221
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2020-03-17
  
Affected Release: 2.0

## Details
  
Updates of ['linux', 'linux-esx', 'linux-aws', 'linux-secure'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2020-8648](https://nvd.nist.gov/vuln/detail/CVE-2020-8648)']
  
linux-esx - ['[CVE-2020-8648](https://nvd.nist.gov/vuln/detail/CVE-2020-8648)']
  
linux-aws - ['[CVE-2020-8648](https://nvd.nist.gov/vuln/detail/CVE-2020-8648)']
  
linux-secure - ['[CVE-2020-8648](https://nvd.nist.gov/vuln/detail/CVE-2020-8648)']

### Moderate
  
linux - ['[CVE-2020-8649](https://nvd.nist.gov/vuln/detail/CVE-2020-8649)', 
'[CVE-2020-10942](https://nvd.nist.gov/vuln/detail/CVE-2020-10942)', 
'[CVE-2020-8647](https://nvd.nist.gov/vuln/detail/CVE-2020-8647)']
  
linux-esx - ['[CVE-2020-8649](https://nvd.nist.gov/vuln/detail/CVE-2020-8649)', 
'[CVE-2020-10942](https://nvd.nist.gov/vuln/detail/CVE-2020-10942)', 
'[CVE-2020-8647](https://nvd.nist.gov/vuln/detail/CVE-2020-8647)']
  
linux-aws - ['[CVE-2020-8649](https://nvd.nist.gov/vuln/detail/CVE-2020-8649)', 
'[CVE-2020-10942](https://nvd.nist.gov/vuln/detail/CVE-2020-10942)', 
'[CVE-2020-8647](https://nvd.nist.gov/vuln/detail/CVE-2020-8647)']
  
linux-secure - ['[CVE-2020-8649](https://nvd.nist.gov/vuln/detail/CVE-2020-8649)', 
'[CVE-2020-10942](https://nvd.nist.gov/vuln/detail/CVE-2020-10942)', 
'[CVE-2020-8647](https://nvd.nist.gov/vuln/detail/CVE-2020-8647)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx', 'linux-aws', 'linux-secure'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
linux-tools-4.9.216-1.ph2.x86_64.rpm | size : 8.3M , sha256 : 
7f9a853750309e14e806af4fb3a99f31a56659c84ff992de45e137cad1264b39 , build time : Fri, 20 Mar 2020 08:37:05 UTC
  
linux-esx-devel-4.9.216-1.ph2.x86_64.rpm | size : 11M , sha256 : 
2689f13971425953899cd50d790dbe3cb219b7ee4ecf16390098bf07f63d15ff , build time : Fri, 20 Mar 2020 08:33:14 UTC
  
linux-aws-docs-4.9.216-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
b287ba8b71c63b997cf75ce415c1fb2df1f04408aabb5c8c962fb10e62ec8cf6 , build time : Fri, 20 Mar 2020 08:35:51 UTC
  
linux-aws-4.9.216-1.ph2.x86_64.rpm | size : 17M , sha256 : 
d3824adc94eeb91f00d22b1a564c18177d7fabaef045d8915099cf66690248af , build time : Fri, 20 Mar 2020 08:35:51 UTC
  
linux-secure-devel-4.9.216-1.ph2.x86_64.rpm | size : 11M , sha256 : 
bf2deb1fab3811a1e93b490024c4d063c76f7df15e054a520b15886fd785cc86 , build time : Fri, 20 Mar 2020 08:32:47 UTC
  
linux-devel-4.9.216-1.ph2.x86_64.rpm | size : 11M , sha256 : 
b4ec7eb9ad0e12d6709970b67aa3078d2cef9f17d2b7d43911042b652af719e2 , build time : Fri, 20 Mar 2020 08:37:05 UTC
  
linux-secure-docs-4.9.216-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
c1a18be8552fb3ac3c46a692991a55cb87091692efca47f83e58a3b10fe4d909 , build time : Fri, 20 Mar 2020 08:32:47 UTC
  
linux-aws-drivers-gpu-4.9.216-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
b5524f8b8ad8f20a7e6986e02dba66888f54253157fa6fb4eead32ec6315b4b2 , build time : Fri, 20 Mar 2020 08:35:51 UTC
  
linux-esx-4.9.216-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
684212f1c7f77c52de6231272ddedd3fc27f7010878a552c2ff1d5047e13008d , build time : Fri, 20 Mar 2020 09:30:17 UTC
  
linux-aws-sound-4.9.216-1.ph2.x86_64.rpm | size : 264K , sha256 : 
eb8123250483d6bc1f515452128af67b704f50822f851ccd3819c0636e55dbbe , build time : Fri, 20 Mar 2020 08:35:51 UTC
  
linux-esx-docs-4.9.216-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
44587ff62190eb0c5311501c906e08471d6c4b557b8566a0450f39ac92750cbc , build time : Fri, 20 Mar 2020 08:33:14 UTC
  
linux-api-headers-4.9.216-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
d9c264b3c585f3e8a000512619eb81e69adb560861e4ff73fcd2b3f4389daed0 , build time : Fri, 20 Mar 2020 08:00:08 UTC
  
linux-aws-debuginfo-4.9.216-1.ph2.x86_64.rpm | size : 461M , sha256 : 
007eb9ce7daf8098099e91c2cd5e9a8974a49a64982f77f775b3c87d82c22f12 , build time : Fri, 20 Mar 2020 08:35:51 UTC
  
linux-secure-lkcm-4.9.216-1.ph2.x86_64.rpm | size : 28K , sha256 : 
155833256ae30b879d4910d31b6fdf7325fe055287e7520e95e9a13b761fa8f8 , build time : Fri, 20 Mar 2020 08:32:47 UTC
  
linux-4.9.216-1.ph2.x86_64.rpm | size : 20M , sha256 : 144c9d8696f5020b1cfbb1783f59f23b46ffae2b2141a87725dd64d4fe071ccc 
, build time : Fri, 20 Mar 2020 09:30:00 UTC
  
linux-secure-4.9.216-1.ph2.x86_64.rpm | size : 22M , sha256 : 
3e8ccbf13ce018700cb38b1e9c4fac643b230f859f9b7e57664669ddc8dc0cfd , build time : Fri, 20 Mar 2020 09:30:09 UTC
  
linux-sound-4.9.216-1.ph2.x86_64.rpm | size : 272K , sha256 : 
3ac1fc12e98453c7dcb590f8c83f645ade5b63aa635ad5a19f52d392578f4504 , build time : Fri, 20 Mar 2020 08:37:05 UTC
  
linux-docs-4.9.216-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
76ac0abbebf2d7674fa0015be43f9997692ef5a868870e4c1044c609ede51c83 , build time : Fri, 20 Mar 2020 08:37:05 UTC
  
linux-drivers-gpu-4.9.216-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
8985cf6e15d1c421340131c5180463f8a9ed865052d5ce996f76518c490058d5 , build time : Fri, 20 Mar 2020 08:37:05 UTC
  
linux-esx-debuginfo-4.9.216-1.ph2.x86_64.rpm | size : 205M , sha256 : 
b7d903f40ea86f4849bc94b3b10a42f3bda69c6e52f5b34e6c1f66abf897fec0 , build time : Fri, 20 Mar 2020 08:33:14 UTC
  
linux-debuginfo-4.9.216-1.ph2.x86_64.rpm | size : 476M , sha256 : 
4ea3ccb31bdc939d0c3e870f5f1af44ad8e702e0d92fec9561ee4f78e702761a , build time : Fri, 20 Mar 2020 08:37:05 UTC
  
linux-oprofile-4.9.216-1.ph2.x86_64.rpm | size : 52K , sha256 : 
9c34373be9cb218dac519e55fe72f297d0026ad8ced3355f2e5c5757fb5b1aa9 , build time : Fri, 20 Mar 2020 08:37:05 UTC
  
linux-aws-devel-4.9.216-1.ph2.x86_64.rpm | size : 11M , sha256 : 
353c132c676dd96c5208ffda79dfb8284a49ea97985215f9bb42f25314fdad11 , build time : Fri, 20 Mar 2020 08:35:51 UTC
  
linux-secure-debuginfo-4.9.216-1.ph2.x86_64.rpm | size : 179M , sha256 : 
0c4c88acfaf225d6ccbe3edfeb97e7d55db1f72e74e629ce6959c5f776a9b6e7 , build time : Fri, 20 Mar 2020 08:32:47 UTC
  
linux-aws-oprofile-4.9.216-1.ph2.x86_64.rpm | size : 36K , sha256 : 
35e7860472f599bc30c3dba1f6822b9a525b46cf2dc692493bc425a1df111bf1 , build time : Fri, 20 Mar 2020 08:35:51 UTC
  
linux-tools-4.9.216-1.ph2.x86_64.rpm | size : 8.3M , sha256 : 
7f9a853750309e14e806af4fb3a99f31a56659c84ff992de45e137cad1264b39 , build time : Fri, 20 Mar 2020 08:37:05 UTC
  
linux-esx-devel-4.9.216-1.ph2.x86_64.rpm | size : 11M , sha256 : 
2689f13971425953899cd50d790dbe3cb219b7ee4ecf16390098bf07f63d15ff , build time : Fri, 20 Mar 2020 08:33:14 UTC
  
linux-aws-docs-4.9.216-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
b287ba8b71c63b997cf75ce415c1fb2df1f04408aabb5c8c962fb10e62ec8cf6 , build time : Fri, 20 Mar 2020 08:35:51 UTC
  
linux-aws-4.9.216-1.ph2.x86_64.rpm | size : 17M , sha256 : 
d3824adc94eeb91f00d22b1a564c18177d7fabaef045d8915099cf66690248af , build time : Fri, 20 Mar 2020 08:35:51 UTC
  
linux-secure-devel-4.9.216-1.ph2.x86_64.rpm | size : 11M , sha256 : 
bf2deb1fab3811a1e93b490024c4d063c76f7df15e054a520b15886fd785cc86 , build time : Fri, 20 Mar 2020 08:32:47 UTC
  
linux-devel-4.9.216-1.ph2.x86_64.rpm | size : 11M , sha256 : 
b4ec7eb9ad0e12d6709970b67aa3078d2cef9f17d2b7d43911042b652af719e2 , build time : Fri, 20 Mar 2020 08:37:05 UTC
  
linux-secure-docs-4.9.216-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
c1a18be8552fb3ac3c46a692991a55cb87091692efca47f83e58a3b10fe4d909 , build time : Fri, 20 Mar 2020 08:32:47 UTC
  
linux-aws-drivers-gpu-4.9.216-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
b5524f8b8ad8f20a7e6986e02dba66888f54253157fa6fb4eead32ec6315b4b2 , build time : Fri, 20 Mar 2020 08:35:51 UTC
  
linux-esx-4.9.216-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
684212f1c7f77c52de6231272ddedd3fc27f7010878a552c2ff1d5047e13008d , build time : Fri, 20 Mar 2020 09:30:17 UTC
  
linux-aws-sound-4.9.216-1.ph2.x86_64.rpm | size : 264K , sha256 : 
eb8123250483d6bc1f515452128af67b704f50822f851ccd3819c0636e55dbbe , build time : Fri, 20 Mar 2020 08:35:51 UTC
  
linux-esx-docs-4.9.216-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
44587ff62190eb0c5311501c906e08471d6c4b557b8566a0450f39ac92750cbc , build time : Fri, 20 Mar 2020 08:33:14 UTC
  
linux-api-headers-4.9.216-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
d9c264b3c585f3e8a000512619eb81e69adb560861e4ff73fcd2b3f4389daed0 , build time : Fri, 20 Mar 2020 08:00:08 UTC
  
linux-aws-debuginfo-4.9.216-1.ph2.x86_64.rpm | size : 461M , sha256 : 
007eb9ce7daf8098099e91c2cd5e9a8974a49a64982f77f775b3c87d82c22f12 , build time : Fri, 20 Mar 2020 08:35:51 UTC
  
linux-secure-lkcm-4.9.216-1.ph2.x86_64.rpm | size : 28K , sha256 : 
155833256ae30b879d4910d31b6fdf7325fe055287e7520e95e9a13b761fa8f8 , build time : Fri, 20 Mar 2020 08:32:47 UTC
  
linux-4.9.216-1.ph2.x86_64.rpm | size : 20M , sha256 : 144c9d8696f5020b1cfbb1783f59f23b46ffae2b2141a87725dd64d4fe071ccc 
, build time : Fri, 20 Mar 2020 09:30:00 UTC
  
linux-secure-4.9.216-1.ph2.x86_64.rpm | size : 22M , sha256 : 
3e8ccbf13ce018700cb38b1e9c4fac643b230f859f9b7e57664669ddc8dc0cfd , build time : Fri, 20 Mar 2020 09:30:09 UTC
  
linux-sound-4.9.216-1.ph2.x86_64.rpm | size : 272K , sha256 : 
3ac1fc12e98453c7dcb590f8c83f645ade5b63aa635ad5a19f52d392578f4504 , build time : Fri, 20 Mar 2020 08:37:05 UTC
  
linux-docs-4.9.216-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
76ac0abbebf2d7674fa0015be43f9997692ef5a868870e4c1044c609ede51c83 , build time : Fri, 20 Mar 2020 08:37:05 UTC
  
linux-drivers-gpu-4.9.216-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
8985cf6e15d1c421340131c5180463f8a9ed865052d5ce996f76518c490058d5 , build time : Fri, 20 Mar 2020 08:37:05 UTC
  
linux-esx-debuginfo-4.9.216-1.ph2.x86_64.rpm | size : 205M , sha256 : 
b7d903f40ea86f4849bc94b3b10a42f3bda69c6e52f5b34e6c1f66abf897fec0 , build time : Fri, 20 Mar 2020 08:33:14 UTC
  
linux-debuginfo-4.9.216-1.ph2.x86_64.rpm | size : 476M , sha256 : 
4ea3ccb31bdc939d0c3e870f5f1af44ad8e702e0d92fec9561ee4f78e702761a , build time : Fri, 20 Mar 2020 08:37:05 UTC
  
linux-oprofile-4.9.216-1.ph2.x86_64.rpm | size : 52K , sha256 : 
9c34373be9cb218dac519e55fe72f297d0026ad8ced3355f2e5c5757fb5b1aa9 , build time : Fri, 20 Mar 2020 08:37:05 UTC
  
linux-aws-devel-4.9.216-1.ph2.x86_64.rpm | size : 11M , sha256 : 
353c132c676dd96c5208ffda79dfb8284a49ea97985215f9bb42f25314fdad11 , build time : Fri, 20 Mar 2020 08:35:51 UTC
  
linux-secure-debuginfo-4.9.216-1.ph2.x86_64.rpm | size : 179M , sha256 : 
0c4c88acfaf225d6ccbe3edfeb97e7d55db1f72e74e629ce6959c5f776a9b6e7 , build time : Fri, 20 Mar 2020 08:32:47 UTC
  
linux-aws-oprofile-4.9.216-1.ph2.x86_64.rpm | size : 36K , sha256 : 
35e7860472f599bc30c3dba1f6822b9a525b46cf2dc692493bc425a1df111bf1 , build time : Fri, 20 Mar 2020 08:35:51 UTC
  
linux-esx-4.9.216-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
684212f1c7f77c52de6231272ddedd3fc27f7010878a552c2ff1d5047e13008d , build time : Fri, 20 Mar 2020 09:30:17 UTC
  
linux-esx-docs-4.9.216-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
44587ff62190eb0c5311501c906e08471d6c4b557b8566a0450f39ac92750cbc , build time : Fri, 20 Mar 2020 08:33:14 UTC
  
linux-esx-devel-4.9.216-1.ph2.x86_64.rpm | size : 11M , sha256 : 
2689f13971425953899cd50d790dbe3cb219b7ee4ecf16390098bf07f63d15ff , build time : Fri, 20 Mar 2020 08:33:14 UTC
  
linux-esx-debuginfo-4.9.216-1.ph2.x86_64.rpm | size : 205M , sha256 : 
b7d903f40ea86f4849bc94b3b10a42f3bda69c6e52f5b34e6c1f66abf897fec0 , build time : Fri, 20 Mar 2020 08:33:14 UTC
  
linux-esx-4.9.216-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
684212f1c7f77c52de6231272ddedd3fc27f7010878a552c2ff1d5047e13008d , build time : Fri, 20 Mar 2020 09:30:17 UTC
  
linux-esx-docs-4.9.216-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
44587ff62190eb0c5311501c906e08471d6c4b557b8566a0450f39ac92750cbc , build time : Fri, 20 Mar 2020 08:33:14 UTC
  
linux-esx-devel-4.9.216-1.ph2.x86_64.rpm | size : 11M , sha256 : 
2689f13971425953899cd50d790dbe3cb219b7ee4ecf16390098bf07f63d15ff , build time : Fri, 20 Mar 2020 08:33:14 UTC
  
linux-esx-debuginfo-4.9.216-1.ph2.x86_64.rpm | size : 205M , sha256 : 
b7d903f40ea86f4849bc94b3b10a42f3bda69c6e52f5b34e6c1f66abf897fec0 , build time : Fri, 20 Mar 2020 08:33:14 UTC
  
linux-aws-drivers-gpu-4.9.216-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
b5524f8b8ad8f20a7e6986e02dba66888f54253157fa6fb4eead32ec6315b4b2 , build time : Fri, 20 Mar 2020 08:35:51 UTC
  
linux-aws-docs-4.9.216-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
b287ba8b71c63b997cf75ce415c1fb2df1f04408aabb5c8c962fb10e62ec8cf6 , build time : Fri, 20 Mar 2020 08:35:51 UTC
  
linux-aws-sound-4.9.216-1.ph2.x86_64.rpm | size : 264K , sha256 : 
eb8123250483d6bc1f515452128af67b704f50822f851ccd3819c0636e55dbbe , build time : Fri, 20 Mar 2020 08:35:51 UTC
  
linux-aws-devel-4.9.216-1.ph2.x86_64.rpm | size : 11M , sha256 : 
353c132c676dd96c5208ffda79dfb8284a49ea97985215f9bb42f25314fdad11 , build time : Fri, 20 Mar 2020 08:35:51 UTC
  
linux-aws-4.9.216-1.ph2.x86_64.rpm | size : 17M , sha256 : 
d3824adc94eeb91f00d22b1a564c18177d7fabaef045d8915099cf66690248af , build time : Fri, 20 Mar 2020 08:35:51 UTC
  
linux-aws-oprofile-4.9.216-1.ph2.x86_64.rpm | size : 36K , sha256 : 
35e7860472f599bc30c3dba1f6822b9a525b46cf2dc692493bc425a1df111bf1 , build time : Fri, 20 Mar 2020 08:35:51 UTC
  
linux-aws-debuginfo-4.9.216-1.ph2.x86_64.rpm | size : 461M , sha256 : 
007eb9ce7daf8098099e91c2cd5e9a8974a49a64982f77f775b3c87d82c22f12 , build time : Fri, 20 Mar 2020 08:35:51 UTC
  
linux-aws-drivers-gpu-4.9.216-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
b5524f8b8ad8f20a7e6986e02dba66888f54253157fa6fb4eead32ec6315b4b2 , build time : Fri, 20 Mar 2020 08:35:51 UTC
  
linux-aws-docs-4.9.216-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
b287ba8b71c63b997cf75ce415c1fb2df1f04408aabb5c8c962fb10e62ec8cf6 , build time : Fri, 20 Mar 2020 08:35:51 UTC
  
linux-aws-sound-4.9.216-1.ph2.x86_64.rpm | size : 264K , sha256 : 
eb8123250483d6bc1f515452128af67b704f50822f851ccd3819c0636e55dbbe , build time : Fri, 20 Mar 2020 08:35:51 UTC
  
linux-aws-devel-4.9.216-1.ph2.x86_64.rpm | size : 11M , sha256 : 
353c132c676dd96c5208ffda79dfb8284a49ea97985215f9bb42f25314fdad11 , build time : Fri, 20 Mar 2020 08:35:51 UTC
  
linux-aws-4.9.216-1.ph2.x86_64.rpm | size : 17M , sha256 : 
d3824adc94eeb91f00d22b1a564c18177d7fabaef045d8915099cf66690248af , build time : Fri, 20 Mar 2020 08:35:51 UTC
  
linux-aws-oprofile-4.9.216-1.ph2.x86_64.rpm | size : 36K , sha256 : 
35e7860472f599bc30c3dba1f6822b9a525b46cf2dc692493bc425a1df111bf1 , build time : Fri, 20 Mar 2020 08:35:51 UTC
  
linux-aws-debuginfo-4.9.216-1.ph2.x86_64.rpm | size : 461M , sha256 : 
007eb9ce7daf8098099e91c2cd5e9a8974a49a64982f77f775b3c87d82c22f12 , build time : Fri, 20 Mar 2020 08:35:51 UTC
  
linux-secure-4.9.216-1.ph2.x86_64.rpm | size : 22M , sha256 : 
3e8ccbf13ce018700cb38b1e9c4fac643b230f859f9b7e57664669ddc8dc0cfd , build time : Fri, 20 Mar 2020 09:30:09 UTC
  
linux-secure-devel-4.9.216-1.ph2.x86_64.rpm | size : 11M , sha256 : 
bf2deb1fab3811a1e93b490024c4d063c76f7df15e054a520b15886fd785cc86 , build time : Fri, 20 Mar 2020 08:32:47 UTC
  
linux-secure-debuginfo-4.9.216-1.ph2.x86_64.rpm | size : 179M , sha256 : 
0c4c88acfaf225d6ccbe3edfeb97e7d55db1f72e74e629ce6959c5f776a9b6e7 , build time : Fri, 20 Mar 2020 08:32:47 UTC
  
linux-secure-docs-4.9.216-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
c1a18be8552fb3ac3c46a692991a55cb87091692efca47f83e58a3b10fe4d909 , build time : Fri, 20 Mar 2020 08:32:47 UTC
  
linux-secure-lkcm-4.9.216-1.ph2.x86_64.rpm | size : 28K , sha256 : 
155833256ae30b879d4910d31b6fdf7325fe055287e7520e95e9a13b761fa8f8 , build time : Fri, 20 Mar 2020 08:32:47 UTC
  
linux-secure-4.9.216-1.ph2.x86_64.rpm | size : 22M , sha256 : 
3e8ccbf13ce018700cb38b1e9c4fac643b230f859f9b7e57664669ddc8dc0cfd , build time : Fri, 20 Mar 2020 09:30:09 UTC
  
linux-secure-devel-4.9.216-1.ph2.x86_64.rpm | size : 11M , sha256 : 
bf2deb1fab3811a1e93b490024c4d063c76f7df15e054a520b15886fd785cc86 , build time : Fri, 20 Mar 2020 08:32:47 UTC
  
linux-secure-debuginfo-4.9.216-1.ph2.x86_64.rpm | size : 179M , sha256 : 
0c4c88acfaf225d6ccbe3edfeb97e7d55db1f72e74e629ce6959c5f776a9b6e7 , build time : Fri, 20 Mar 2020 08:32:47 UTC
  
linux-secure-docs-4.9.216-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
c1a18be8552fb3ac3c46a692991a55cb87091692efca47f83e58a3b10fe4d909 , build time : Fri, 20 Mar 2020 08:32:47 UTC
  
linux-secure-lkcm-4.9.216-1.ph2.x86_64.rpm | size : 28K , sha256 : 
155833256ae30b879d4910d31b6fdf7325fe055287e7520e95e9a13b761fa8f8 , build time : Fri, 20 Mar 2020 08:32:47 UTC
