



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2020-0239
  
Type            : Security
  
Severity        : ['Important', 'Moderate', 'Low']
  
Issue date      : 2020-05-07
  
Affected Release: 2.0

## Details
  
Updates of ['linux', 'linux-secure', 'linux-esx', 'ntp', 'mysql', 'linux-aws'] packages of Photon OS have been released.
## Affected Packages

### Important
  
ntp - ['[CVE-2020-11868](https://nvd.nist.gov/vuln/detail/CVE-2020-11868)']

### Moderate
  
linux - ['[CVE-2020-12114](https://nvd.nist.gov/vuln/detail/CVE-2020-12114)', 
'[CVE-2019-19319](https://nvd.nist.gov/vuln/detail/CVE-2019-19319)', 
'[CVE-2020-12464](https://nvd.nist.gov/vuln/detail/CVE-2020-12464)']
  
linux-secure - ['[CVE-2020-12114](https://nvd.nist.gov/vuln/detail/CVE-2020-12114)', 
'[CVE-2019-19319](https://nvd.nist.gov/vuln/detail/CVE-2019-19319)', 
'[CVE-2020-12464](https://nvd.nist.gov/vuln/detail/CVE-2020-12464)']
  
linux-esx - ['[CVE-2020-12114](https://nvd.nist.gov/vuln/detail/CVE-2020-12114)', 
'[CVE-2019-19319](https://nvd.nist.gov/vuln/detail/CVE-2019-19319)', 
'[CVE-2020-12464](https://nvd.nist.gov/vuln/detail/CVE-2020-12464)']
  
mysql - ['[CVE-2020-2763](https://nvd.nist.gov/vuln/detail/CVE-2020-2763)', 
'[CVE-2020-2752](https://nvd.nist.gov/vuln/detail/CVE-2020-2752)', 
'[CVE-2020-2812](https://nvd.nist.gov/vuln/detail/CVE-2020-2812)', 
'[CVE-2020-2780](https://nvd.nist.gov/vuln/detail/CVE-2020-2780)', 
'[CVE-2020-2814](https://nvd.nist.gov/vuln/detail/CVE-2020-2814)', 
'[CVE-2020-2804](https://nvd.nist.gov/vuln/detail/CVE-2020-2804)', 
'[CVE-2020-2765](https://nvd.nist.gov/vuln/detail/CVE-2020-2765)', 
'[CVE-2020-2760](https://nvd.nist.gov/vuln/detail/CVE-2020-2760)']
  
linux-aws - ['[CVE-2020-12114](https://nvd.nist.gov/vuln/detail/CVE-2020-12114)', 
'[CVE-2019-19319](https://nvd.nist.gov/vuln/detail/CVE-2019-19319)', 
'[CVE-2020-12464](https://nvd.nist.gov/vuln/detail/CVE-2020-12464)']

### Low
  
mysql - ['[CVE-2020-2922](https://nvd.nist.gov/vuln/detail/CVE-2020-2922)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-secure', 'linux-esx', 'linux-aws'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
linux-4.9.221-1.ph2.x86_64.rpm | size : 20M , sha256 : 1f3ea865119bbb28c64679100b6751c9aa1207ee5fc134c107f6d1a7c8acdf4e 
, build time : Wed, 06 May 2020 21:54:16 UTC
  
linux-docs-4.9.221-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
878a8083e7d718dfdfcdd9dbe312aab14cbc87e5a333f4a3f407475764a3878b , build time : Wed, 06 May 2020 20:50:52 UTC
  
linux-devel-4.9.221-1.ph2.x86_64.rpm | size : 11M , sha256 : 
0ab6e7eeb7b9ccc2f84b9a0e2d10df378d524dec03a07da9b4b93e2ac4c0ed69 , build time : Wed, 06 May 2020 20:50:52 UTC
  
linux-drivers-gpu-4.9.221-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
a9a14c288f6939ca8bf2595d7f005d21430f42ab27e8c355ed0e01c77155b461 , build time : Wed, 06 May 2020 20:50:52 UTC
  
linux-sound-4.9.221-1.ph2.x86_64.rpm | size : 272K , sha256 : 
fd6a78f06cc8e0ca720f22048bce7d3e442d051291ad6c50817f45137c2dcedd , build time : Wed, 06 May 2020 20:50:52 UTC
  
linux-oprofile-4.9.221-1.ph2.x86_64.rpm | size : 52K , sha256 : 
acf8f2857ee6c569be85fd7bf8eb4a7db760cba9438edc4cc095d2bdf0500dff , build time : Wed, 06 May 2020 20:50:52 UTC
  
linux-tools-4.9.221-1.ph2.x86_64.rpm | size : 8.3M , sha256 : 
ebd2f6fa5c6fe4b10399680e31cf77dca51fb177880786eb298daa12032f933f , build time : Wed, 06 May 2020 20:50:52 UTC
  
linux-secure-4.9.221-1.ph2.x86_64.rpm | size : 22M , sha256 : 
a6aac10a677afa004147417b6625a2f5b0d2a49417422d52f9b31d3d8c680d40 , build time : Wed, 06 May 2020 21:54:16 UTC
  
linux-secure-lkcm-4.9.221-1.ph2.x86_64.rpm | size : 28K , sha256 : 
4bddf84b8e7b5017bbd0110fc7f4d079eec177c74bdc16fa0211ea1a7e6d0a08 , build time : Wed, 06 May 2020 20:44:54 UTC
  
linux-secure-docs-4.9.221-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
eb412bf8468c292692eec42f71fc0fb0ba5a9d5be1f955897faee5b77425e3fb , build time : Wed, 06 May 2020 20:44:54 UTC
  
linux-secure-devel-4.9.221-1.ph2.x86_64.rpm | size : 11M , sha256 : 
1e85eb4a838107dea1aedf05b19342c7a3298288c07b395cdb54c35aa0f89bb6 , build time : Wed, 06 May 2020 20:44:54 UTC
  
linux-esx-4.9.221-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
6759c44e08d0f18e3abcc615d534ed861bd5db2b417802c2067906f0b481a6fd , build time : Wed, 06 May 2020 21:54:30 UTC
  
linux-esx-docs-4.9.221-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
8a51ba67cc68265b96145a9127b76a2391eb3b6d744295ff8e77ead528121987 , build time : Wed, 06 May 2020 20:45:58 UTC
  
linux-esx-devel-4.9.221-1.ph2.x86_64.rpm | size : 11M , sha256 : 
b56736a05c0602f35cb1e77c9a731dd40fc36e2951e10d4cd80f51671cb0d90f , build time : Wed, 06 May 2020 20:45:58 UTC
  
ntp-4.2.8p14-1.ph2.x86_64.rpm | size : 3.6M , sha256 : 979e4869d00f59b52d0caafb83013b7254db68262136c0446b0126568edf260a 
, build time : Wed, 06 May 2020 20:20:53 UTC
  
ntp-perl-4.2.8p14-1.ph2.x86_64.rpm | size : 28K , sha256 : 
c72f46453b49110ed95cc3945b11913d1dc80d026bf2c292f04938742ff83e94 , build time : Wed, 06 May 2020 20:20:53 UTC
  
ntpstat-4.2.8p14-1.ph2.x86_64.rpm | size : 16K , sha256 : 
2680a44b62748ce9f7044e39cce48a62ad91dc96a5e210b2f874a9d3e72eebc6 , build time : Wed, 06 May 2020 20:20:53 UTC
  
mysql-5.7.30-1.ph2.x86_64.rpm | size : 47M , sha256 : f6f9fb5b19c6642348530948943bf22b28b7a9a8aaf62a0f36c711b21bcbcc20 ,
 build time : Wed, 06 May 2020 20:44:21 UTC
  
mysql-devel-5.7.30-1.ph2.x86_64.rpm | size : 1.7M , sha256 : 
9b014e09bff2ade4caaa70555e2b4401b1f31ea57fac9998340504f238b17c36 , build time : Wed, 06 May 2020 20:44:21 UTC
  
mysql-5.7.30-1.ph2.x86_64.rpm | size : 47M , sha256 : f6f9fb5b19c6642348530948943bf22b28b7a9a8aaf62a0f36c711b21bcbcc20 ,
 build time : Wed, 06 May 2020 20:44:21 UTC
  
mysql-devel-5.7.30-1.ph2.x86_64.rpm | size : 1.7M , sha256 : 
9b014e09bff2ade4caaa70555e2b4401b1f31ea57fac9998340504f238b17c36 , build time : Wed, 06 May 2020 20:44:21 UTC
  
linux-aws-4.9.221-1.ph2.x86_64.rpm | size : 17M , sha256 : 
9389d6ba456e3667d3fff4bf27f7a1e84e230c7189e3af9a9fd475e3f2345bf6 , build time : Wed, 06 May 2020 20:49:54 UTC
  
linux-aws-docs-4.9.221-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
4d52981da962de10ba16446f7c1718a4b327a10d47021b02a5c70865592d45b2 , build time : Wed, 06 May 2020 20:49:54 UTC
  
linux-aws-devel-4.9.221-1.ph2.x86_64.rpm | size : 11M , sha256 : 
bd767a88b5327c2b5236b09d731178fbcc7816373c73008554866ccf2854dab6 , build time : Wed, 06 May 2020 20:49:54 UTC
  
linux-aws-drivers-gpu-4.9.221-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
73e27b7153ca7c59392e7e28663357eaa77c755bb0111aff09a87f858a0604ad , build time : Wed, 06 May 2020 20:49:54 UTC
  
linux-aws-sound-4.9.221-1.ph2.x86_64.rpm | size : 268K , sha256 : 
51f1a706a7468d7c21b1004fad7b598df4a965973ce1a2513636a8b718e8ee76 , build time : Wed, 06 May 2020 20:49:54 UTC
  
linux-aws-oprofile-4.9.221-1.ph2.x86_64.rpm | size : 40K , sha256 : 
16ebc301c38582ae9041eb7969bcd7d49969b1ca1f602ad553998554d1c4136a , build time : Wed, 06 May 2020 20:49:54 UTC
