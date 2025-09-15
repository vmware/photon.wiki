



# Moderate Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-4.0-0692
  
Type            : Security
  
Severity        : ['Moderate', 'Low']
  
Issue date      : 2024-09-13
  
Affected Release: 4.0

## Details
  
Updates of ['linux-secure', 'linux', 'linux-aws', 'runc'] packages of Photon OS have been released.
## Affected Packages

### Moderate
  
linux-secure - ['[CVE-2024-24855](https://nvd.nist.gov/vuln/detail/CVE-2024-24855)']
  
linux - ['[CVE-2024-24855](https://nvd.nist.gov/vuln/detail/CVE-2024-24855)', '[CVE-2024-42246](https://nvd.nist.gov/vuln/detail/CVE-2024-42246)']
  
linux-aws - ['[CVE-2024-24855](https://nvd.nist.gov/vuln/detail/CVE-2024-24855)', '[CVE-2024-42246](https://nvd.nist.gov/vuln/detail/CVE-2024-42246)']

### Low
  
runc - ['[CVE-2024-45310](https://nvd.nist.gov/vuln/detail/CVE-2024-45310)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-secure', 'linux', 'linux-aws'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-secure-5.10.224-5.ph4.x86_64.rpm | size : 26M , sha256 : d2ae5947b9554e9b9888fa7c3ba406735e342a0c20b7e08b7075a0889c1809ac , build time : Fri, 13 Sep 2024 06:07:33 UTC
  
linux-secure-devel-5.10.224-5.ph4.x86_64.rpm | size : 12M , sha256 : 7cffd9549bdf26f71f1443f00bbe3ee6e2fa8d4606054143e45240e216c40a1d , build time : Fri, 13 Sep 2024 04:48:27 UTC
  
linux-secure-docs-5.10.224-5.ph4.x86_64.rpm | size : 7.8M , sha256 : 93cf699ef37547ffdb6ab9f61a4efb7a9ae34778021408ae3c65c0b923c6bb84 , build time : Fri, 13 Sep 2024 04:48:27 UTC
  
linux-5.10.224-7.ph4.x86_64.rpm | size : 32M , sha256 : 6e629e13799533d5f71c7d7b173e20567b339ee088b230cd39ce0479d5079c8d , build time : Fri, 13 Sep 2024 06:06:41 UTC
  
linux-aws-5.10.224-5.ph4.x86_64.rpm | size : 25M , sha256 : 232ab2034ff57beace6bd12753efc7b5ed5c17a6bc1543f173d80518738feb48 , build time : Fri, 13 Sep 2024 04:48:31 UTC
  
linux-aws-devel-5.10.224-5.ph4.x86_64.rpm | size : 12M , sha256 : fec9a612faa58113d917b4de425c7c4affe2216637b14d721102f7d9046d9544 , build time : Fri, 13 Sep 2024 04:48:31 UTC
  
linux-aws-docs-5.10.224-5.ph4.x86_64.rpm | size : 7.8M , sha256 : c14a674e967ed32b28f4dd0431c56b613e67405969d4a03f4f39d7f999b96392 , build time : Fri, 13 Sep 2024 04:48:31 UTC
  
linux-aws-drivers-gpu-5.10.224-5.ph4.x86_64.rpm | size : 2.3M , sha256 : dc72db58ed382cc4347e34fd09e722203de68a2e1580ae3e24196bfded781276 , build time : Fri, 13 Sep 2024 04:48:31 UTC
  
linux-aws-oprofile-5.10.224-5.ph4.x86_64.rpm | size : 52K , sha256 : 2f3982eae4a0213097ee56d0b6c96c07accc32ee3c84aa698ab4c57cfc815fc3 , build time : Fri, 13 Sep 2024 04:48:31 UTC
  
linux-aws-sound-5.10.224-5.ph4.x86_64.rpm | size : 276K , sha256 : 5f233030483ea939b0497bd47f4bac167dfb69745a58bfc9f8f581911dad5f94 , build time : Fri, 13 Sep 2024 04:48:31 UTC
  
linux-devel-5.10.224-7.ph4.x86_64.rpm | size : 12M , sha256 : 9483feefae08551853789382cf1d6402290fa382f845bcbdcafd3e6c06420c44 , build time : Fri, 13 Sep 2024 04:48:32 UTC
  
linux-docs-5.10.224-7.ph4.x86_64.rpm | size : 7.9M , sha256 : b89bed8587ab8f6788ee94f2b585cff6a270971c6822840563197b2e5fa04aa9 , build time : Fri, 13 Sep 2024 04:48:32 UTC
  
linux-drivers-gpu-5.10.224-7.ph4.x86_64.rpm | size : 3.8M , sha256 : 93c96b2c51cb427fea37b0ad261cbf5ebe41ea985e47bedf14d59bfd1a43724f , build time : Fri, 13 Sep 2024 04:48:32 UTC
  
linux-drivers-intel-sgx-5.10.224-7.ph4.x86_64.rpm | size : 68K , sha256 : ed3e1ff24ea984f5ba87160933c3cab237e9960e8e5233a43ab81659a56f7fba , build time : Fri, 13 Sep 2024 04:48:32 UTC
  
linux-drivers-sound-5.10.224-7.ph4.x86_64.rpm | size : 668K , sha256 : b3d840156c4f1a67199d8e593aca24eb1c9db123cf9070424092cda2eda26ece , build time : Fri, 13 Sep 2024 04:48:32 UTC
  
linux-esx-5.10.224-5.ph4.x86_64.rpm | size : 14M , sha256 : f05373dc352a86786b3f77241e99e70e120f835ba872894aebcdd77bb254cd8f , build time : Fri, 13 Sep 2024 06:06:40 UTC
  
linux-esx-devel-5.10.224-5.ph4.x86_64.rpm | size : 11M , sha256 : 84d5b8bc73bd7370d77cfd522faaf6b360ee783ee9be13b160560b3328499028 , build time : Fri, 13 Sep 2024 04:48:29 UTC
  
linux-esx-docs-5.10.224-5.ph4.x86_64.rpm | size : 7.9M , sha256 : 30f0842e3e05d31c4dfc385a79a04ce1d54d204d629583dddd10e7c50fdc32b3 , build time : Fri, 13 Sep 2024 04:48:29 UTC
  
linux-oprofile-5.10.224-7.ph4.x86_64.rpm | size : 76K , sha256 : 73b0b52872e2895286b828dda4aeb287d294b9a0426a261eaec55197e0ad474a , build time : Fri, 13 Sep 2024 04:48:32 UTC
  
linux-python3-perf-5.10.224-7.ph4.x86_64.rpm | size : 180K , sha256 : 854e788954568ec6849ac72d6a9adfa67b5e0d7eee7916e7f0e9671a73b2f0e0 , build time : Fri, 13 Sep 2024 04:48:32 UTC
  
linux-secure-5.10.224-5.ph4.x86_64.rpm | size : 26M , sha256 : d2ae5947b9554e9b9888fa7c3ba406735e342a0c20b7e08b7075a0889c1809ac , build time : Fri, 13 Sep 2024 06:07:33 UTC
  
linux-secure-devel-5.10.224-5.ph4.x86_64.rpm | size : 12M , sha256 : 7cffd9549bdf26f71f1443f00bbe3ee6e2fa8d4606054143e45240e216c40a1d , build time : Fri, 13 Sep 2024 04:48:27 UTC
  
linux-secure-docs-5.10.224-5.ph4.x86_64.rpm | size : 7.8M , sha256 : 93cf699ef37547ffdb6ab9f61a4efb7a9ae34778021408ae3c65c0b923c6bb84 , build time : Fri, 13 Sep 2024 04:48:27 UTC
  
linux-tools-5.10.224-7.ph4.x86_64.rpm | size : 1.7M , sha256 : 104d0dfc96afdea587ee40f7fbdbb874cebb0f9baafb1765ba2a3dbc8ce01d8e , build time : Fri, 13 Sep 2024 04:48:32 UTC
  
linux-aws-5.10.224-5.ph4.x86_64.rpm | size : 25M , sha256 : 232ab2034ff57beace6bd12753efc7b5ed5c17a6bc1543f173d80518738feb48 , build time : Fri, 13 Sep 2024 04:48:31 UTC
  
linux-aws-devel-5.10.224-5.ph4.x86_64.rpm | size : 12M , sha256 : fec9a612faa58113d917b4de425c7c4affe2216637b14d721102f7d9046d9544 , build time : Fri, 13 Sep 2024 04:48:31 UTC
  
linux-aws-docs-5.10.224-5.ph4.x86_64.rpm | size : 7.8M , sha256 : c14a674e967ed32b28f4dd0431c56b613e67405969d4a03f4f39d7f999b96392 , build time : Fri, 13 Sep 2024 04:48:31 UTC
  
linux-aws-drivers-gpu-5.10.224-5.ph4.x86_64.rpm | size : 2.3M , sha256 : dc72db58ed382cc4347e34fd09e722203de68a2e1580ae3e24196bfded781276 , build time : Fri, 13 Sep 2024 04:48:31 UTC
  
linux-aws-oprofile-5.10.224-5.ph4.x86_64.rpm | size : 52K , sha256 : 2f3982eae4a0213097ee56d0b6c96c07accc32ee3c84aa698ab4c57cfc815fc3 , build time : Fri, 13 Sep 2024 04:48:31 UTC
  
linux-aws-sound-5.10.224-5.ph4.x86_64.rpm | size : 276K , sha256 : 5f233030483ea939b0497bd47f4bac167dfb69745a58bfc9f8f581911dad5f94 , build time : Fri, 13 Sep 2024 04:48:31 UTC
  
runc-1.1.14-1.ph4.x86_64.rpm | size : 3.2M , sha256 : ad6402d55757e542fedf4984ee3e511bc2978180cd921cc8b80437db17fd37fb , build time : Fri, 13 Sep 2024 04:48:22 UTC
  
runc-doc-1.1.14-1.ph4.x86_64.rpm | size : 20K , sha256 : 2f4933a6a8f5bb087dcbe5204d4731a62cadb024204123cbad7b9f21377b4773 , build time : Fri, 13 Sep 2024 04:48:22 UTC
