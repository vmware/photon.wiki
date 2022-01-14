



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2019-0147
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2019-04-01
  
Affected Release: 2.0

## Details
  
Updates of ['linux', 'linux-secure', 'linux-esx', 'PyYAML', 'python-requests', 'linux-aws'] packages of Photon OS have 
been released.
## Affected Packages

### Critical
  
PyYAML - ['[CVE-2017-18342](https://nvd.nist.gov/vuln/detail/CVE-2017-18342)']
  
python-requests - ['[CVE-2018-18074](https://nvd.nist.gov/vuln/detail/CVE-2018-18074)']

### Important
  
linux - ['[CVE-2019-10124](https://nvd.nist.gov/vuln/detail/CVE-2019-10124)']
  
linux-secure - ['[CVE-2019-10124](https://nvd.nist.gov/vuln/detail/CVE-2019-10124)']
  
linux-esx - ['[CVE-2019-10124](https://nvd.nist.gov/vuln/detail/CVE-2019-10124)']
  
linux-aws - ['[CVE-2019-10124](https://nvd.nist.gov/vuln/detail/CVE-2019-10124)']

### Moderate
  
linux - ['[CVE-2019-12819](https://nvd.nist.gov/vuln/detail/CVE-2019-12819)', 
'[CVE-2021-20261](https://nvd.nist.gov/vuln/detail/CVE-2021-20261)']
  
linux-secure - ['[CVE-2019-12819](https://nvd.nist.gov/vuln/detail/CVE-2019-12819)']
  
linux-esx - ['[CVE-2019-12819](https://nvd.nist.gov/vuln/detail/CVE-2019-12819)']
  
linux-aws - ['[CVE-2019-12819](https://nvd.nist.gov/vuln/detail/CVE-2019-12819)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-secure', 'linux-esx', 'linux-aws'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
linux-4.9.166-1.ph2.x86_64.rpm | size : 20M , sha256 : 1110c72c590c682ef48a359ac86cbcc2ed53944259a62cd2a6ce6f6d85a60676 
, build time : Sat, 30 Mar 2019 07:30:23 UTC
  
linux-docs-4.9.166-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
e8f624445d4eefeb5e3452364051e3502e4152eed104076bbf76b20f2f085653 , build time : Sat, 30 Mar 2019 04:00:08 UTC
  
linux-devel-4.9.166-1.ph2.x86_64.rpm | size : 11M , sha256 : 
e64043a860d8faa00b217e8b479f9cfb27afa96449cf031b152478afe5467f16 , build time : Sat, 30 Mar 2019 04:00:08 UTC
  
linux-drivers-gpu-4.9.166-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
64cc8f9d296088684b5ec162681dcf7d0a62cabecee12cd4458e8c389ba7e6a9 , build time : Sat, 30 Mar 2019 04:00:08 UTC
  
linux-sound-4.9.166-1.ph2.x86_64.rpm | size : 268K , sha256 : 
e0f392fd468a08561b2e22ed246e3717c4ce340bd6e7d85c2e69beb28c04d7d1 , build time : Sat, 30 Mar 2019 04:00:08 UTC
  
linux-oprofile-4.9.166-1.ph2.x86_64.rpm | size : 48K , sha256 : 
a4b2e4215f53ccbdb4389874ca1e39b464293af3bacd58bbe9c5b0fce8e089d5 , build time : Sat, 30 Mar 2019 04:00:08 UTC
  
linux-tools-4.9.166-1.ph2.x86_64.rpm | size : 8.2M , sha256 : 
ff301639a059fca17cf4c7bc9d146610e9e2e8d888622f1c2ba914077f97385b , build time : Sat, 30 Mar 2019 04:00:08 UTC
  
linux-4.9.166-1.ph2.x86_64.rpm | size : 20M , sha256 : 1110c72c590c682ef48a359ac86cbcc2ed53944259a62cd2a6ce6f6d85a60676 
, build time : Sat, 30 Mar 2019 07:30:23 UTC
  
linux-docs-4.9.166-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
e8f624445d4eefeb5e3452364051e3502e4152eed104076bbf76b20f2f085653 , build time : Sat, 30 Mar 2019 04:00:08 UTC
  
linux-devel-4.9.166-1.ph2.x86_64.rpm | size : 11M , sha256 : 
e64043a860d8faa00b217e8b479f9cfb27afa96449cf031b152478afe5467f16 , build time : Sat, 30 Mar 2019 04:00:08 UTC
  
linux-drivers-gpu-4.9.166-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
64cc8f9d296088684b5ec162681dcf7d0a62cabecee12cd4458e8c389ba7e6a9 , build time : Sat, 30 Mar 2019 04:00:08 UTC
  
linux-sound-4.9.166-1.ph2.x86_64.rpm | size : 268K , sha256 : 
e0f392fd468a08561b2e22ed246e3717c4ce340bd6e7d85c2e69beb28c04d7d1 , build time : Sat, 30 Mar 2019 04:00:08 UTC
  
linux-oprofile-4.9.166-1.ph2.x86_64.rpm | size : 48K , sha256 : 
a4b2e4215f53ccbdb4389874ca1e39b464293af3bacd58bbe9c5b0fce8e089d5 , build time : Sat, 30 Mar 2019 04:00:08 UTC
  
linux-tools-4.9.166-1.ph2.x86_64.rpm | size : 8.2M , sha256 : 
ff301639a059fca17cf4c7bc9d146610e9e2e8d888622f1c2ba914077f97385b , build time : Sat, 30 Mar 2019 04:00:08 UTC
  
linux-secure-4.9.166-1.ph2.x86_64.rpm | size : 21M , sha256 : 
b68c3e48c86ae4be140a7f6e8c8a852ed871fcd14cfccf4ff8eb6a9ae560e11a , build time : Sat, 30 Mar 2019 07:30:40 UTC
  
linux-secure-lkcm-4.9.166-1.ph2.x86_64.rpm | size : 24K , sha256 : 
e3a03f3cb77bc8499bc51492a5b991b5dd5cddaa23eac2ffab45dce3743752e0 , build time : Sat, 30 Mar 2019 03:57:36 UTC
  
linux-secure-docs-4.9.166-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
a341047740bb02e34eefadee1e0a4a2a4056a3dbf5df95884b3b05e6d762bc09 , build time : Sat, 30 Mar 2019 03:57:36 UTC
  
linux-secure-devel-4.9.166-1.ph2.x86_64.rpm | size : 11M , sha256 : 
022a69da1e2250e0994f46daa938ef9e9a13118f3c68def9d7d7c1e604fadbfb , build time : Sat, 30 Mar 2019 03:57:36 UTC
  
linux-secure-4.9.166-1.ph2.x86_64.rpm | size : 21M , sha256 : 
b68c3e48c86ae4be140a7f6e8c8a852ed871fcd14cfccf4ff8eb6a9ae560e11a , build time : Sat, 30 Mar 2019 07:30:40 UTC
  
linux-secure-lkcm-4.9.166-1.ph2.x86_64.rpm | size : 24K , sha256 : 
e3a03f3cb77bc8499bc51492a5b991b5dd5cddaa23eac2ffab45dce3743752e0 , build time : Sat, 30 Mar 2019 03:57:36 UTC
  
linux-secure-docs-4.9.166-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
a341047740bb02e34eefadee1e0a4a2a4056a3dbf5df95884b3b05e6d762bc09 , build time : Sat, 30 Mar 2019 03:57:36 UTC
  
linux-secure-devel-4.9.166-1.ph2.x86_64.rpm | size : 11M , sha256 : 
022a69da1e2250e0994f46daa938ef9e9a13118f3c68def9d7d7c1e604fadbfb , build time : Sat, 30 Mar 2019 03:57:36 UTC
  
linux-esx-4.9.166-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
dcdff474e0ae7e194b8e5b6bf911e7830f02b799db6917a0ec82a5b3a26e5d61 , build time : Sat, 30 Mar 2019 07:30:32 UTC
  
linux-esx-docs-4.9.166-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
574af7430b7c511240f3755d39e85e398949f9773be86e7e20ff352fedd690c5 , build time : Sat, 30 Mar 2019 03:55:17 UTC
  
linux-esx-devel-4.9.166-1.ph2.x86_64.rpm | size : 11M , sha256 : 
7d84f3a8f2a5307d65e414198b799d1ab40f9b51289cecc0a577a1ebe3954206 , build time : Sat, 30 Mar 2019 03:55:17 UTC
  
linux-esx-4.9.166-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
dcdff474e0ae7e194b8e5b6bf911e7830f02b799db6917a0ec82a5b3a26e5d61 , build time : Sat, 30 Mar 2019 07:30:32 UTC
  
linux-esx-docs-4.9.166-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
574af7430b7c511240f3755d39e85e398949f9773be86e7e20ff352fedd690c5 , build time : Sat, 30 Mar 2019 03:55:17 UTC
  
linux-esx-devel-4.9.166-1.ph2.x86_64.rpm | size : 11M , sha256 : 
7d84f3a8f2a5307d65e414198b799d1ab40f9b51289cecc0a577a1ebe3954206 , build time : Sat, 30 Mar 2019 03:55:17 UTC
  
PyYAML-3.12-3.ph2.x86_64.rpm | size : 196K , sha256 : 497901a6ef37004f0118ff674cf5ff30ce1a705c764cb79fe104edfd9dd6ff38 ,
 build time : Sat, 30 Mar 2019 03:28:29 UTC
  
python3-PyYAML-3.12-3.ph2.x86_64.rpm | size : 192K , sha256 : 
b5d7520b0744cfe724666934facd8015a19eb4cb77e87f2cddda875c602da384 , build time : Sat, 30 Mar 2019 03:28:29 UTC
  
python-requests-2.13.0-4.ph2.noarch.rpm | size : 972K , sha256 : 
1c028c1b415506e50d1b00e24d15465d93255cf188b982d95e3707d9ad8f1592 , build time : Sat, 30 Mar 2019 03:28:56 UTC
  
python3-requests-2.13.0-4.ph2.noarch.rpm | size : 984K , sha256 : 
487b0c280a2d683fbbc8d7f5e7349dd0efed12f9271bc86014ec6af43d92898d , build time : Sat, 30 Mar 2019 03:28:56 UTC
  
linux-aws-4.9.166-1.ph2.x86_64.rpm | size : 17M , sha256 : 
8d285d3ffe5cc7e77ec17a21b649fb717791c983054aacac4616f3affc940dc6 , build time : Sat, 30 Mar 2019 04:00:00 UTC
  
linux-aws-docs-4.9.166-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
0323d641e9a6346e54a7c902102fb53200393d152472c2cd81c931b6b1227f26 , build time : Sat, 30 Mar 2019 04:00:00 UTC
  
linux-aws-devel-4.9.166-1.ph2.x86_64.rpm | size : 11M , sha256 : 
2f01f27b807574d619b5f95d0a19bb1dafed23c83f24a29b52a4b563f34407f5 , build time : Sat, 30 Mar 2019 04:00:00 UTC
  
linux-aws-drivers-gpu-4.9.166-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
9deea155b01028c5f0a447e82b1148a3b7f601dd3f6f9c5bd7b61837843c004f , build time : Sat, 30 Mar 2019 04:00:00 UTC
  
linux-aws-sound-4.9.166-1.ph2.x86_64.rpm | size : 264K , sha256 : 
378f5c862da1357e4be315f5c908c7322541697999bc9b96102d00ea9dcd1639 , build time : Sat, 30 Mar 2019 04:00:00 UTC
  
linux-aws-oprofile-4.9.166-1.ph2.x86_64.rpm | size : 36K , sha256 : 
60e50867a50ba8abb6e59a0fea669a785b2dbc1cf6acf6115c444f7b62cb4bd8 , build time : Sat, 30 Mar 2019 04:00:00 UTC
  
linux-aws-4.9.166-1.ph2.x86_64.rpm | size : 17M , sha256 : 
8d285d3ffe5cc7e77ec17a21b649fb717791c983054aacac4616f3affc940dc6 , build time : Sat, 30 Mar 2019 04:00:00 UTC
  
linux-aws-docs-4.9.166-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
0323d641e9a6346e54a7c902102fb53200393d152472c2cd81c931b6b1227f26 , build time : Sat, 30 Mar 2019 04:00:00 UTC
  
linux-aws-devel-4.9.166-1.ph2.x86_64.rpm | size : 11M , sha256 : 
2f01f27b807574d619b5f95d0a19bb1dafed23c83f24a29b52a4b563f34407f5 , build time : Sat, 30 Mar 2019 04:00:00 UTC
  
linux-aws-drivers-gpu-4.9.166-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
9deea155b01028c5f0a447e82b1148a3b7f601dd3f6f9c5bd7b61837843c004f , build time : Sat, 30 Mar 2019 04:00:00 UTC
  
linux-aws-sound-4.9.166-1.ph2.x86_64.rpm | size : 264K , sha256 : 
378f5c862da1357e4be315f5c908c7322541697999bc9b96102d00ea9dcd1639 , build time : Sat, 30 Mar 2019 04:00:00 UTC
  
linux-aws-oprofile-4.9.166-1.ph2.x86_64.rpm | size : 36K , sha256 : 
60e50867a50ba8abb6e59a0fea669a785b2dbc1cf6acf6115c444f7b62cb4bd8 , build time : Sat, 30 Mar 2019 04:00:00 UTC
