



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-0436
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2021-09-17
  
Affected Release: 1.0

## Details
  
Updates of ['linux', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2021-3653](https://nvd.nist.gov/vuln/detail/CVE-2021-3653)', 
'[CVE-2021-40490](https://nvd.nist.gov/vuln/detail/CVE-2021-40490)', 
'[CVE-2021-42008](https://nvd.nist.gov/vuln/detail/CVE-2021-42008)']
  
linux-esx - ['[CVE-2021-3653](https://nvd.nist.gov/vuln/detail/CVE-2021-3653)', 
'[CVE-2021-40490](https://nvd.nist.gov/vuln/detail/CVE-2021-40490)']

### Moderate
  
linux - ['[CVE-2020-35513](https://nvd.nist.gov/vuln/detail/CVE-2020-35513)', 
'[CVE-2020-36311](https://nvd.nist.gov/vuln/detail/CVE-2020-36311)', 
'[CVE-2021-38204](https://nvd.nist.gov/vuln/detail/CVE-2021-38204)', 
'[CVE-2020-14385](https://nvd.nist.gov/vuln/detail/CVE-2020-14385)', 
'[CVE-2020-26541](https://nvd.nist.gov/vuln/detail/CVE-2020-26541)', 
'[CVE-2020-27835](https://nvd.nist.gov/vuln/detail/CVE-2020-27835)', 
'[CVE-2020-36310](https://nvd.nist.gov/vuln/detail/CVE-2020-36310)', 
'[CVE-2021-3679](https://nvd.nist.gov/vuln/detail/CVE-2021-3679)', 
'[CVE-2020-10781](https://nvd.nist.gov/vuln/detail/CVE-2020-10781)']
  
linux-esx - ['[CVE-2020-35513](https://nvd.nist.gov/vuln/detail/CVE-2020-35513)', 
'[CVE-2020-36311](https://nvd.nist.gov/vuln/detail/CVE-2020-36311)', 
'[CVE-2021-38204](https://nvd.nist.gov/vuln/detail/CVE-2021-38204)', 
'[CVE-2020-14385](https://nvd.nist.gov/vuln/detail/CVE-2020-14385)', 
'[CVE-2020-26541](https://nvd.nist.gov/vuln/detail/CVE-2020-26541)', 
'[CVE-2020-27835](https://nvd.nist.gov/vuln/detail/CVE-2020-27835)', 
'[CVE-2020-36310](https://nvd.nist.gov/vuln/detail/CVE-2020-36310)', 
'[CVE-2021-3679](https://nvd.nist.gov/vuln/detail/CVE-2021-3679)', 
'[CVE-2020-10781](https://nvd.nist.gov/vuln/detail/CVE-2020-10781)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-esx-4.4.284-1.ph1.x86_64.rpm | size : 7.3M , sha256 : 
1a5aa07ae88a632c580a9e278e273587a666d8c77aae7089679119b138f02ede , build time : Wed, 29 Sep 2021 04:01:22 UTC
  
linux-esx-docs-4.4.284-1.ph1.x86_64.rpm | size : 6.7M , sha256 : 
e935a543c9b8413eefd45335227293f0ff640e300ffb68937827c5c81d68e1b9 , build time : Wed, 29 Sep 2021 03:11:57 UTC
  
linux-drivers-gpu-4.4.284-1.ph1.x86_64.rpm | size : 1.4M , sha256 : 
db08c6e1088dcf3fbb748895b471af9e43d70432181891af07911a4f06b61a73 , build time : Wed, 29 Sep 2021 03:16:29 UTC
  
linux-sound-4.4.284-1.ph1.x86_64.rpm | size : 248K , sha256 : 
c8b3fca00b6a3d0204e56659808d1f4dad7619f15760639fc3ba1db545d12a58 , build time : Wed, 29 Sep 2021 03:16:29 UTC
  
linux-docs-4.4.284-1.ph1.x86_64.rpm | size : 6.7M , sha256 : 
626069e7e023005047693697049d0e04c6cee11b1577a779eb77ac4265deae9d , build time : Wed, 29 Sep 2021 03:16:29 UTC
  
linux-4.4.284-1.ph1.x86_64.rpm | size : 18M , sha256 : 4c7c02e7c7fbf7345f3a0cf6cffb41f14a03c4588408325e8eb48d1929b703c7 
, build time : Wed, 29 Sep 2021 04:01:36 UTC
  
linux-oprofile-4.4.284-1.ph1.x86_64.rpm | size : 52K , sha256 : 
21a627d08a3d0349d3a284b4001a9c4e10c8e6464e8722acee052e741df58099 , build time : Wed, 29 Sep 2021 03:16:29 UTC
  
linux-tools-4.4.284-1.ph1.x86_64.rpm | size : 840K , sha256 : 
d005ae6b04b76ce8149db0863e78ca6e2448af0bbe08c5175a64e5bea3ea3e2e , build time : Wed, 29 Sep 2021 03:16:29 UTC
  
linux-dev-4.4.284-1.ph1.x86_64.rpm | size : 11M , sha256 : 
4c8d48279607bd3c0f45b25cda52e1a0d385a526852e4f710ced2a4b6f247ea0 , build time : Wed, 29 Sep 2021 03:16:29 UTC
  
linux-api-headers-4.4.284-1.ph1.noarch.rpm | size : 1.1M , sha256 : 
ca46e1e57e9152cf9ff1ff157173e8f7d6260935de636dd3c40b2a2b335318f6 , build time : Wed, 29 Sep 2021 02:56:29 UTC
  
linux-esx-devel-4.4.284-1.ph1.x86_64.rpm | size : 11M , sha256 : 
6f285a67410e1876791bfda3a83dd6843b8a3d9a65d7ec0caa60d31bb506bdbd , build time : Wed, 29 Sep 2021 03:11:57 UTC
  
linux-esx-4.4.284-1.ph1.x86_64.rpm | size : 7.3M , sha256 : 
1a5aa07ae88a632c580a9e278e273587a666d8c77aae7089679119b138f02ede , build time : Wed, 29 Sep 2021 04:01:22 UTC
  
linux-esx-docs-4.4.284-1.ph1.x86_64.rpm | size : 6.7M , sha256 : 
e935a543c9b8413eefd45335227293f0ff640e300ffb68937827c5c81d68e1b9 , build time : Wed, 29 Sep 2021 03:11:57 UTC
  
linux-drivers-gpu-4.4.284-1.ph1.x86_64.rpm | size : 1.4M , sha256 : 
db08c6e1088dcf3fbb748895b471af9e43d70432181891af07911a4f06b61a73 , build time : Wed, 29 Sep 2021 03:16:29 UTC
  
linux-sound-4.4.284-1.ph1.x86_64.rpm | size : 248K , sha256 : 
c8b3fca00b6a3d0204e56659808d1f4dad7619f15760639fc3ba1db545d12a58 , build time : Wed, 29 Sep 2021 03:16:29 UTC
  
linux-docs-4.4.284-1.ph1.x86_64.rpm | size : 6.7M , sha256 : 
626069e7e023005047693697049d0e04c6cee11b1577a779eb77ac4265deae9d , build time : Wed, 29 Sep 2021 03:16:29 UTC
  
linux-4.4.284-1.ph1.x86_64.rpm | size : 18M , sha256 : 4c7c02e7c7fbf7345f3a0cf6cffb41f14a03c4588408325e8eb48d1929b703c7 
, build time : Wed, 29 Sep 2021 04:01:36 UTC
  
linux-oprofile-4.4.284-1.ph1.x86_64.rpm | size : 52K , sha256 : 
21a627d08a3d0349d3a284b4001a9c4e10c8e6464e8722acee052e741df58099 , build time : Wed, 29 Sep 2021 03:16:29 UTC
  
linux-tools-4.4.284-1.ph1.x86_64.rpm | size : 840K , sha256 : 
d005ae6b04b76ce8149db0863e78ca6e2448af0bbe08c5175a64e5bea3ea3e2e , build time : Wed, 29 Sep 2021 03:16:29 UTC
  
linux-dev-4.4.284-1.ph1.x86_64.rpm | size : 11M , sha256 : 
4c8d48279607bd3c0f45b25cda52e1a0d385a526852e4f710ced2a4b6f247ea0 , build time : Wed, 29 Sep 2021 03:16:29 UTC
  
linux-api-headers-4.4.284-1.ph1.noarch.rpm | size : 1.1M , sha256 : 
ca46e1e57e9152cf9ff1ff157173e8f7d6260935de636dd3c40b2a2b335318f6 , build time : Wed, 29 Sep 2021 02:56:29 UTC
  
linux-esx-devel-4.4.284-1.ph1.x86_64.rpm | size : 11M , sha256 : 
6f285a67410e1876791bfda3a83dd6843b8a3d9a65d7ec0caa60d31bb506bdbd , build time : Wed, 29 Sep 2021 03:11:57 UTC
  
linux-esx-4.4.284-1.ph1.x86_64.rpm | size : 7.3M , sha256 : 
1a5aa07ae88a632c580a9e278e273587a666d8c77aae7089679119b138f02ede , build time : Wed, 29 Sep 2021 04:01:22 UTC
  
linux-esx-docs-4.4.284-1.ph1.x86_64.rpm | size : 6.7M , sha256 : 
e935a543c9b8413eefd45335227293f0ff640e300ffb68937827c5c81d68e1b9 , build time : Wed, 29 Sep 2021 03:11:57 UTC
  
linux-esx-devel-4.4.284-1.ph1.x86_64.rpm | size : 11M , sha256 : 
6f285a67410e1876791bfda3a83dd6843b8a3d9a65d7ec0caa60d31bb506bdbd , build time : Wed, 29 Sep 2021 03:11:57 UTC
  
linux-esx-4.4.284-1.ph1.x86_64.rpm | size : 7.3M , sha256 : 
1a5aa07ae88a632c580a9e278e273587a666d8c77aae7089679119b138f02ede , build time : Wed, 29 Sep 2021 04:01:22 UTC
  
linux-esx-docs-4.4.284-1.ph1.x86_64.rpm | size : 6.7M , sha256 : 
e935a543c9b8413eefd45335227293f0ff640e300ffb68937827c5c81d68e1b9 , build time : Wed, 29 Sep 2021 03:11:57 UTC
  
linux-esx-devel-4.4.284-1.ph1.x86_64.rpm | size : 11M , sha256 : 
6f285a67410e1876791bfda3a83dd6843b8a3d9a65d7ec0caa60d31bb506bdbd , build time : Wed, 29 Sep 2021 03:11:57 UTC
