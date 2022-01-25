



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2019-0175
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2019-09-03
  
Affected Release: 2.0

## Details
  
Updates of ['linux-aws', 'linux-secure', 'linux-esx', 'go', 'envoy', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
linux-aws - ['[CVE-2019-15926](https://nvd.nist.gov/vuln/detail/CVE-2019-15926)']
  
linux-secure - ['[CVE-2019-15926](https://nvd.nist.gov/vuln/detail/CVE-2019-15926)']
  
linux-esx - ['[CVE-2019-15926](https://nvd.nist.gov/vuln/detail/CVE-2019-15926)']
  
go - ['[CVE-2019-14809](https://nvd.nist.gov/vuln/detail/CVE-2019-14809)']
  
envoy - ['[CVE-2019-9901](https://nvd.nist.gov/vuln/detail/CVE-2019-9901)']
  
linux - ['[CVE-2018-20961](https://nvd.nist.gov/vuln/detail/CVE-2018-20961)', 
'[CVE-2019-15926](https://nvd.nist.gov/vuln/detail/CVE-2019-15926)']

### Important
  
linux-aws - ['[CVE-2019-15239](https://nvd.nist.gov/vuln/detail/CVE-2019-15239)', 
'[CVE-2017-18509](https://nvd.nist.gov/vuln/detail/CVE-2017-18509)', 
'[CVE-2019-13272](https://nvd.nist.gov/vuln/detail/CVE-2019-13272)', 
'[CVE-2019-16413](https://nvd.nist.gov/vuln/detail/CVE-2019-16413)', 
'[CVE-2018-20856](https://nvd.nist.gov/vuln/detail/CVE-2018-20856)']
  
linux-secure - ['[CVE-2019-15239](https://nvd.nist.gov/vuln/detail/CVE-2019-15239)', 
'[CVE-2017-18509](https://nvd.nist.gov/vuln/detail/CVE-2017-18509)', 
'[CVE-2019-13272](https://nvd.nist.gov/vuln/detail/CVE-2019-13272)', 
'[CVE-2019-16413](https://nvd.nist.gov/vuln/detail/CVE-2019-16413)', 
'[CVE-2018-20856](https://nvd.nist.gov/vuln/detail/CVE-2018-20856)']
  
linux-esx - ['[CVE-2019-15239](https://nvd.nist.gov/vuln/detail/CVE-2019-15239)', 
'[CVE-2017-18509](https://nvd.nist.gov/vuln/detail/CVE-2017-18509)', 
'[CVE-2019-13272](https://nvd.nist.gov/vuln/detail/CVE-2019-13272)', 
'[CVE-2019-16413](https://nvd.nist.gov/vuln/detail/CVE-2019-16413)', 
'[CVE-2018-20856](https://nvd.nist.gov/vuln/detail/CVE-2018-20856)']
  
envoy - ['[CVE-2019-9900](https://nvd.nist.gov/vuln/detail/CVE-2019-9900)']
  
linux - ['[CVE-2019-15239](https://nvd.nist.gov/vuln/detail/CVE-2019-15239)', 
'[CVE-2017-18509](https://nvd.nist.gov/vuln/detail/CVE-2017-18509)', 
'[CVE-2019-13272](https://nvd.nist.gov/vuln/detail/CVE-2019-13272)', 
'[CVE-2019-16413](https://nvd.nist.gov/vuln/detail/CVE-2019-16413)', 
'[CVE-2018-20856](https://nvd.nist.gov/vuln/detail/CVE-2018-20856)']

### Moderate
  
linux-aws - ['[CVE-2019-14283](https://nvd.nist.gov/vuln/detail/CVE-2019-14283)', 
'[CVE-2019-20934](https://nvd.nist.gov/vuln/detail/CVE-2019-20934)', 
'[CVE-2019-15807](https://nvd.nist.gov/vuln/detail/CVE-2019-15807)', 
'[CVE-2019-1125](https://nvd.nist.gov/vuln/detail/CVE-2019-1125)', 
'[CVE-2019-14284](https://nvd.nist.gov/vuln/detail/CVE-2019-14284)']
  
linux-secure - ['[CVE-2019-14283](https://nvd.nist.gov/vuln/detail/CVE-2019-14283)', 
'[CVE-2019-20934](https://nvd.nist.gov/vuln/detail/CVE-2019-20934)', 
'[CVE-2019-15807](https://nvd.nist.gov/vuln/detail/CVE-2019-15807)', 
'[CVE-2019-1125](https://nvd.nist.gov/vuln/detail/CVE-2019-1125)', 
'[CVE-2019-14284](https://nvd.nist.gov/vuln/detail/CVE-2019-14284)']
  
linux-esx - ['[CVE-2019-14283](https://nvd.nist.gov/vuln/detail/CVE-2019-14283)', 
'[CVE-2019-20934](https://nvd.nist.gov/vuln/detail/CVE-2019-20934)', 
'[CVE-2019-15807](https://nvd.nist.gov/vuln/detail/CVE-2019-15807)', 
'[CVE-2019-1125](https://nvd.nist.gov/vuln/detail/CVE-2019-1125)', 
'[CVE-2019-14284](https://nvd.nist.gov/vuln/detail/CVE-2019-14284)']
  
linux - ['[CVE-2019-14283](https://nvd.nist.gov/vuln/detail/CVE-2019-14283)', 
'[CVE-2019-20934](https://nvd.nist.gov/vuln/detail/CVE-2019-20934)', 
'[CVE-2019-15807](https://nvd.nist.gov/vuln/detail/CVE-2019-15807)', 
'[CVE-2019-1125](https://nvd.nist.gov/vuln/detail/CVE-2019-1125)', 
'[CVE-2019-14284](https://nvd.nist.gov/vuln/detail/CVE-2019-14284)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-aws', 'linux-secure', 'linux-esx', 'linux'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
linux-aws-devel-4.9.189-1.ph2.x86_64.rpm | size : 11M , sha256 : 
c6b51d4cc503a62705be40ec7535b60009e27a1df865232c9cd9af82642a5cbb , build time : Sat, 07 Sep 2019 06:38:57 UTC
  
linux-aws-drivers-gpu-4.9.189-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
836b2e72f370b7e5676d5ec6928f2082df73c69e038fbc1159c01689e72bb89d , build time : Sat, 07 Sep 2019 06:38:57 UTC
  
linux-aws-docs-4.9.189-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
67ec38bb631e943ba3343bf06aadfc226756dae20fa0eea834161265fefbb06a , build time : Sat, 07 Sep 2019 06:38:57 UTC
  
linux-aws-debuginfo-4.9.189-1.ph2.x86_64.rpm | size : 461M , sha256 : 
ecb4af33a8568ba4e04023a33aba384850241d1bd10c2ab54ca67cb3c1be2a11 , build time : Sat, 07 Sep 2019 06:38:57 UTC
  
linux-aws-oprofile-4.9.189-1.ph2.x86_64.rpm | size : 36K , sha256 : 
f57c9672b5c5d1dfb567f66ff68031147add8f27b82bdf1a25214a75d65cf30d , build time : Sat, 07 Sep 2019 06:38:57 UTC
  
linux-aws-4.9.189-1.ph2.x86_64.rpm | size : 17M , sha256 : 
94848b1c148b254488decf3641eb9e8951a2779b251ff19f76f0302832244d2b , build time : Sat, 07 Sep 2019 06:38:57 UTC
  
linux-aws-sound-4.9.189-1.ph2.x86_64.rpm | size : 264K , sha256 : 
6e88a3f5a1cc106e918ba8e66a436bada1aef34a2e94bda04da1398fd0d3ad81 , build time : Sat, 07 Sep 2019 06:38:57 UTC
  
linux-aws-devel-4.9.189-1.ph2.x86_64.rpm | size : 11M , sha256 : 
c6b51d4cc503a62705be40ec7535b60009e27a1df865232c9cd9af82642a5cbb , build time : Sat, 07 Sep 2019 06:38:57 UTC
  
linux-aws-drivers-gpu-4.9.189-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
836b2e72f370b7e5676d5ec6928f2082df73c69e038fbc1159c01689e72bb89d , build time : Sat, 07 Sep 2019 06:38:57 UTC
  
linux-aws-docs-4.9.189-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
67ec38bb631e943ba3343bf06aadfc226756dae20fa0eea834161265fefbb06a , build time : Sat, 07 Sep 2019 06:38:57 UTC
  
linux-aws-debuginfo-4.9.189-1.ph2.x86_64.rpm | size : 461M , sha256 : 
ecb4af33a8568ba4e04023a33aba384850241d1bd10c2ab54ca67cb3c1be2a11 , build time : Sat, 07 Sep 2019 06:38:57 UTC
  
linux-aws-oprofile-4.9.189-1.ph2.x86_64.rpm | size : 36K , sha256 : 
f57c9672b5c5d1dfb567f66ff68031147add8f27b82bdf1a25214a75d65cf30d , build time : Sat, 07 Sep 2019 06:38:57 UTC
  
linux-aws-4.9.189-1.ph2.x86_64.rpm | size : 17M , sha256 : 
94848b1c148b254488decf3641eb9e8951a2779b251ff19f76f0302832244d2b , build time : Sat, 07 Sep 2019 06:38:57 UTC
  
linux-aws-sound-4.9.189-1.ph2.x86_64.rpm | size : 264K , sha256 : 
6e88a3f5a1cc106e918ba8e66a436bada1aef34a2e94bda04da1398fd0d3ad81 , build time : Sat, 07 Sep 2019 06:38:57 UTC
  
linux-aws-devel-4.9.189-1.ph2.x86_64.rpm | size : 11M , sha256 : 
c6b51d4cc503a62705be40ec7535b60009e27a1df865232c9cd9af82642a5cbb , build time : Sat, 07 Sep 2019 06:38:57 UTC
  
linux-aws-drivers-gpu-4.9.189-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
836b2e72f370b7e5676d5ec6928f2082df73c69e038fbc1159c01689e72bb89d , build time : Sat, 07 Sep 2019 06:38:57 UTC
  
linux-aws-docs-4.9.189-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
67ec38bb631e943ba3343bf06aadfc226756dae20fa0eea834161265fefbb06a , build time : Sat, 07 Sep 2019 06:38:57 UTC
  
linux-aws-debuginfo-4.9.189-1.ph2.x86_64.rpm | size : 461M , sha256 : 
ecb4af33a8568ba4e04023a33aba384850241d1bd10c2ab54ca67cb3c1be2a11 , build time : Sat, 07 Sep 2019 06:38:57 UTC
  
linux-aws-oprofile-4.9.189-1.ph2.x86_64.rpm | size : 36K , sha256 : 
f57c9672b5c5d1dfb567f66ff68031147add8f27b82bdf1a25214a75d65cf30d , build time : Sat, 07 Sep 2019 06:38:57 UTC
  
linux-aws-4.9.189-1.ph2.x86_64.rpm | size : 17M , sha256 : 
94848b1c148b254488decf3641eb9e8951a2779b251ff19f76f0302832244d2b , build time : Sat, 07 Sep 2019 06:38:57 UTC
  
linux-aws-sound-4.9.189-1.ph2.x86_64.rpm | size : 264K , sha256 : 
6e88a3f5a1cc106e918ba8e66a436bada1aef34a2e94bda04da1398fd0d3ad81 , build time : Sat, 07 Sep 2019 06:38:57 UTC
  
linux-secure-4.9.189-1.ph2.x86_64.rpm | size : 21M , sha256 : 
adc138628821097ab36b74a8c98bb166824bdcad05583d59d4ee56efa84a6b7e , build time : Tue, 10 Sep 2019 18:14:54 UTC
  
linux-secure-docs-4.9.189-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
f9198d9b1ac66709f669a7497ab9c16d74e4c50a4682dc355420b9b30f2010ac , build time : Sat, 07 Sep 2019 05:53:05 UTC
  
linux-secure-debuginfo-4.9.189-1.ph2.x86_64.rpm | size : 179M , sha256 : 
3a5447bec02112d879c20588ef9a1b0b8c9aa6957ed0060869fa016fc82d558a , build time : Sat, 07 Sep 2019 05:53:05 UTC
  
linux-secure-devel-4.9.189-1.ph2.x86_64.rpm | size : 11M , sha256 : 
4e87e02d2a1861ec9fe0b8bf6d3789b08b7fde4075d15113788565d2ec6fda69 , build time : Sat, 07 Sep 2019 05:53:05 UTC
  
linux-secure-lkcm-4.9.189-1.ph2.x86_64.rpm | size : 28K , sha256 : 
24d29dc32f2046304e496d928bcda70d9283192b259a971c34735c7121f469d1 , build time : Sat, 07 Sep 2019 05:53:05 UTC
  
linux-secure-4.9.189-1.ph2.x86_64.rpm | size : 21M , sha256 : 
adc138628821097ab36b74a8c98bb166824bdcad05583d59d4ee56efa84a6b7e , build time : Tue, 10 Sep 2019 18:14:54 UTC
  
linux-secure-docs-4.9.189-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
f9198d9b1ac66709f669a7497ab9c16d74e4c50a4682dc355420b9b30f2010ac , build time : Sat, 07 Sep 2019 05:53:05 UTC
  
linux-secure-debuginfo-4.9.189-1.ph2.x86_64.rpm | size : 179M , sha256 : 
3a5447bec02112d879c20588ef9a1b0b8c9aa6957ed0060869fa016fc82d558a , build time : Sat, 07 Sep 2019 05:53:05 UTC
  
linux-secure-devel-4.9.189-1.ph2.x86_64.rpm | size : 11M , sha256 : 
4e87e02d2a1861ec9fe0b8bf6d3789b08b7fde4075d15113788565d2ec6fda69 , build time : Sat, 07 Sep 2019 05:53:05 UTC
  
linux-secure-lkcm-4.9.189-1.ph2.x86_64.rpm | size : 28K , sha256 : 
24d29dc32f2046304e496d928bcda70d9283192b259a971c34735c7121f469d1 , build time : Sat, 07 Sep 2019 05:53:05 UTC
  
linux-secure-4.9.189-1.ph2.x86_64.rpm | size : 21M , sha256 : 
adc138628821097ab36b74a8c98bb166824bdcad05583d59d4ee56efa84a6b7e , build time : Tue, 10 Sep 2019 18:14:54 UTC
  
linux-secure-docs-4.9.189-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
f9198d9b1ac66709f669a7497ab9c16d74e4c50a4682dc355420b9b30f2010ac , build time : Sat, 07 Sep 2019 05:53:05 UTC
  
linux-secure-debuginfo-4.9.189-1.ph2.x86_64.rpm | size : 179M , sha256 : 
3a5447bec02112d879c20588ef9a1b0b8c9aa6957ed0060869fa016fc82d558a , build time : Sat, 07 Sep 2019 05:53:05 UTC
  
linux-secure-devel-4.9.189-1.ph2.x86_64.rpm | size : 11M , sha256 : 
4e87e02d2a1861ec9fe0b8bf6d3789b08b7fde4075d15113788565d2ec6fda69 , build time : Sat, 07 Sep 2019 05:53:05 UTC
  
linux-secure-lkcm-4.9.189-1.ph2.x86_64.rpm | size : 28K , sha256 : 
24d29dc32f2046304e496d928bcda70d9283192b259a971c34735c7121f469d1 , build time : Sat, 07 Sep 2019 05:53:05 UTC
  
linux-esx-debuginfo-4.9.189-1.ph2.x86_64.rpm | size : 205M , sha256 : 
6f7a2482398834ed6c21a698dccdfd9c54bc308d0572066f4caa2b665354ed78 , build time : Sat, 07 Sep 2019 05:49:23 UTC
  
linux-esx-docs-4.9.189-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
3a4a2e8259fa15b6e08154afbdb68160e86f212623ec20ad8823382737b7156a , build time : Sat, 07 Sep 2019 05:49:23 UTC
  
linux-esx-devel-4.9.189-1.ph2.x86_64.rpm | size : 11M , sha256 : 
86de1d7b46d1db8885d2075c74f3a4ba55289209fe56fa146fd2219dc7567aed , build time : Sat, 07 Sep 2019 05:49:23 UTC
  
linux-esx-4.9.189-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
36660a6d0649f7d63e439d6da7ecc75abf623eb5b032dd740023910766151ce6 , build time : Tue, 10 Sep 2019 18:14:46 UTC
  
linux-esx-debuginfo-4.9.189-1.ph2.x86_64.rpm | size : 205M , sha256 : 
6f7a2482398834ed6c21a698dccdfd9c54bc308d0572066f4caa2b665354ed78 , build time : Sat, 07 Sep 2019 05:49:23 UTC
  
linux-esx-docs-4.9.189-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
3a4a2e8259fa15b6e08154afbdb68160e86f212623ec20ad8823382737b7156a , build time : Sat, 07 Sep 2019 05:49:23 UTC
  
linux-esx-devel-4.9.189-1.ph2.x86_64.rpm | size : 11M , sha256 : 
86de1d7b46d1db8885d2075c74f3a4ba55289209fe56fa146fd2219dc7567aed , build time : Sat, 07 Sep 2019 05:49:23 UTC
  
linux-esx-4.9.189-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
36660a6d0649f7d63e439d6da7ecc75abf623eb5b032dd740023910766151ce6 , build time : Tue, 10 Sep 2019 18:14:46 UTC
  
linux-esx-debuginfo-4.9.189-1.ph2.x86_64.rpm | size : 205M , sha256 : 
6f7a2482398834ed6c21a698dccdfd9c54bc308d0572066f4caa2b665354ed78 , build time : Sat, 07 Sep 2019 05:49:23 UTC
  
linux-esx-docs-4.9.189-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
3a4a2e8259fa15b6e08154afbdb68160e86f212623ec20ad8823382737b7156a , build time : Sat, 07 Sep 2019 05:49:23 UTC
  
linux-esx-devel-4.9.189-1.ph2.x86_64.rpm | size : 11M , sha256 : 
86de1d7b46d1db8885d2075c74f3a4ba55289209fe56fa146fd2219dc7567aed , build time : Sat, 07 Sep 2019 05:49:23 UTC
  
linux-esx-4.9.189-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
36660a6d0649f7d63e439d6da7ecc75abf623eb5b032dd740023910766151ce6 , build time : Tue, 10 Sep 2019 18:14:46 UTC
  
go-1.11.13-1.ph2.x86_64.rpm | size : 149M , sha256 : 7ec4791d956dbccc77f38ab6c47096084fae9d391cd7238ca286214cd53436e3 , 
build time : Sat, 07 Sep 2019 05:34:03 UTC
  
envoy-1.10.0-2.ph2.x86_64.rpm | size : 13M , sha256 : dfc46b4a5478ca2ec9f030dd7ad1e1548ad703b1e5ae59368c2394a49ba3101a ,
 build time : Sat, 07 Sep 2019 06:30:39 UTC
  
envoy-debuginfo-1.10.0-2.ph2.x86_64.rpm | size : 4.3M , sha256 : 
2d4bd51234ae4cfdca9619330c1421729170c883753c9e44211956699cf50ece , build time : Sat, 07 Sep 2019 06:30:39 UTC
  
envoy-1.10.0-2.ph2.x86_64.rpm | size : 13M , sha256 : dfc46b4a5478ca2ec9f030dd7ad1e1548ad703b1e5ae59368c2394a49ba3101a ,
 build time : Sat, 07 Sep 2019 06:30:39 UTC
  
envoy-debuginfo-1.10.0-2.ph2.x86_64.rpm | size : 4.3M , sha256 : 
2d4bd51234ae4cfdca9619330c1421729170c883753c9e44211956699cf50ece , build time : Sat, 07 Sep 2019 06:30:39 UTC
  
linux-sound-4.9.189-1.ph2.x86_64.rpm | size : 272K , sha256 : 
7623af751961902e6b61a83da04ce682889fd2c39267b61795d052835bbb0a99 , build time : Sat, 07 Sep 2019 06:39:44 UTC
  
linux-api-headers-4.9.189-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
d57a42abb10ec136e8f620ede3d82a95dc8e070a0f249a7f94a502736ebb4169 , build time : Sat, 07 Sep 2019 05:10:33 UTC
  
linux-aws-drivers-gpu-4.9.189-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
836b2e72f370b7e5676d5ec6928f2082df73c69e038fbc1159c01689e72bb89d , build time : Sat, 07 Sep 2019 06:38:57 UTC
  
linux-devel-4.9.189-1.ph2.x86_64.rpm | size : 11M , sha256 : 
8c574780b594a167457dc146c37a6c71b1046a5703cc8827d48befe5d3a42e9d , build time : Sat, 07 Sep 2019 06:39:44 UTC
  
linux-aws-oprofile-4.9.189-1.ph2.x86_64.rpm | size : 36K , sha256 : 
f57c9672b5c5d1dfb567f66ff68031147add8f27b82bdf1a25214a75d65cf30d , build time : Sat, 07 Sep 2019 06:38:57 UTC
  
linux-secure-devel-4.9.189-1.ph2.x86_64.rpm | size : 11M , sha256 : 
4e87e02d2a1861ec9fe0b8bf6d3789b08b7fde4075d15113788565d2ec6fda69 , build time : Sat, 07 Sep 2019 05:53:05 UTC
  
linux-esx-devel-4.9.189-1.ph2.x86_64.rpm | size : 11M , sha256 : 
86de1d7b46d1db8885d2075c74f3a4ba55289209fe56fa146fd2219dc7567aed , build time : Sat, 07 Sep 2019 05:49:23 UTC
  
linux-tools-4.9.189-1.ph2.x86_64.rpm | size : 8.3M , sha256 : 
5524dec95a458ffdac7855adc970195e3604ed54806de0c23f3da8692e93bae9 , build time : Sat, 07 Sep 2019 06:39:44 UTC
  
linux-aws-devel-4.9.189-1.ph2.x86_64.rpm | size : 11M , sha256 : 
c6b51d4cc503a62705be40ec7535b60009e27a1df865232c9cd9af82642a5cbb , build time : Sat, 07 Sep 2019 06:38:57 UTC
  
linux-debuginfo-4.9.189-1.ph2.x86_64.rpm | size : 475M , sha256 : 
01ec6bd0113d86f58b4707b7fdf324db00f6082fb5f83e9011b727481b72a1b1 , build time : Sat, 07 Sep 2019 06:39:44 UTC
  
linux-aws-4.9.189-1.ph2.x86_64.rpm | size : 17M , sha256 : 
94848b1c148b254488decf3641eb9e8951a2779b251ff19f76f0302832244d2b , build time : Sat, 07 Sep 2019 06:38:57 UTC
  
linux-4.9.189-1.ph2.x86_64.rpm | size : 20M , sha256 : f2f8117230066919072e5339cd8f38c4196f2b84d6bca0482a9ae1820d3503fd 
, build time : Tue, 10 Sep 2019 18:14:37 UTC
  
linux-aws-sound-4.9.189-1.ph2.x86_64.rpm | size : 264K , sha256 : 
6e88a3f5a1cc106e918ba8e66a436bada1aef34a2e94bda04da1398fd0d3ad81 , build time : Sat, 07 Sep 2019 06:38:57 UTC
  
linux-esx-docs-4.9.189-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
3a4a2e8259fa15b6e08154afbdb68160e86f212623ec20ad8823382737b7156a , build time : Sat, 07 Sep 2019 05:49:23 UTC
  
linux-secure-4.9.189-1.ph2.x86_64.rpm | size : 21M , sha256 : 
adc138628821097ab36b74a8c98bb166824bdcad05583d59d4ee56efa84a6b7e , build time : Tue, 10 Sep 2019 18:14:54 UTC
  
linux-oprofile-4.9.189-1.ph2.x86_64.rpm | size : 48K , sha256 : 
af794237033890270409c0e94b2985baf6f01ce8d7e3e3d0fb8ac172583b58fe , build time : Sat, 07 Sep 2019 06:39:44 UTC
  
linux-docs-4.9.189-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
b4424f8616025094505021d8e1447e42019e0e27d48f113843203eec0b450528 , build time : Sat, 07 Sep 2019 06:39:44 UTC
  
linux-drivers-gpu-4.9.189-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
ade804878f69c74fb5fcb17f2ab13c106aa63dd04c43c2263a1e030c19778200 , build time : Sat, 07 Sep 2019 06:39:44 UTC
  
linux-esx-debuginfo-4.9.189-1.ph2.x86_64.rpm | size : 205M , sha256 : 
6f7a2482398834ed6c21a698dccdfd9c54bc308d0572066f4caa2b665354ed78 , build time : Sat, 07 Sep 2019 05:49:23 UTC
  
linux-secure-docs-4.9.189-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
f9198d9b1ac66709f669a7497ab9c16d74e4c50a4682dc355420b9b30f2010ac , build time : Sat, 07 Sep 2019 05:53:05 UTC
  
linux-aws-docs-4.9.189-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
67ec38bb631e943ba3343bf06aadfc226756dae20fa0eea834161265fefbb06a , build time : Sat, 07 Sep 2019 06:38:57 UTC
  
linux-aws-debuginfo-4.9.189-1.ph2.x86_64.rpm | size : 461M , sha256 : 
ecb4af33a8568ba4e04023a33aba384850241d1bd10c2ab54ca67cb3c1be2a11 , build time : Sat, 07 Sep 2019 06:38:57 UTC
  
linux-secure-debuginfo-4.9.189-1.ph2.x86_64.rpm | size : 179M , sha256 : 
3a5447bec02112d879c20588ef9a1b0b8c9aa6957ed0060869fa016fc82d558a , build time : Sat, 07 Sep 2019 05:53:05 UTC
  
linux-esx-4.9.189-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
36660a6d0649f7d63e439d6da7ecc75abf623eb5b032dd740023910766151ce6 , build time : Tue, 10 Sep 2019 18:14:46 UTC
  
linux-secure-lkcm-4.9.189-1.ph2.x86_64.rpm | size : 28K , sha256 : 
24d29dc32f2046304e496d928bcda70d9283192b259a971c34735c7121f469d1 , build time : Sat, 07 Sep 2019 05:53:05 UTC
  
linux-sound-4.9.189-1.ph2.x86_64.rpm | size : 272K , sha256 : 
7623af751961902e6b61a83da04ce682889fd2c39267b61795d052835bbb0a99 , build time : Sat, 07 Sep 2019 06:39:44 UTC
  
linux-api-headers-4.9.189-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
d57a42abb10ec136e8f620ede3d82a95dc8e070a0f249a7f94a502736ebb4169 , build time : Sat, 07 Sep 2019 05:10:33 UTC
  
linux-aws-drivers-gpu-4.9.189-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
836b2e72f370b7e5676d5ec6928f2082df73c69e038fbc1159c01689e72bb89d , build time : Sat, 07 Sep 2019 06:38:57 UTC
  
linux-devel-4.9.189-1.ph2.x86_64.rpm | size : 11M , sha256 : 
8c574780b594a167457dc146c37a6c71b1046a5703cc8827d48befe5d3a42e9d , build time : Sat, 07 Sep 2019 06:39:44 UTC
  
linux-aws-oprofile-4.9.189-1.ph2.x86_64.rpm | size : 36K , sha256 : 
f57c9672b5c5d1dfb567f66ff68031147add8f27b82bdf1a25214a75d65cf30d , build time : Sat, 07 Sep 2019 06:38:57 UTC
  
linux-secure-devel-4.9.189-1.ph2.x86_64.rpm | size : 11M , sha256 : 
4e87e02d2a1861ec9fe0b8bf6d3789b08b7fde4075d15113788565d2ec6fda69 , build time : Sat, 07 Sep 2019 05:53:05 UTC
  
linux-esx-devel-4.9.189-1.ph2.x86_64.rpm | size : 11M , sha256 : 
86de1d7b46d1db8885d2075c74f3a4ba55289209fe56fa146fd2219dc7567aed , build time : Sat, 07 Sep 2019 05:49:23 UTC
  
linux-tools-4.9.189-1.ph2.x86_64.rpm | size : 8.3M , sha256 : 
5524dec95a458ffdac7855adc970195e3604ed54806de0c23f3da8692e93bae9 , build time : Sat, 07 Sep 2019 06:39:44 UTC
  
linux-aws-devel-4.9.189-1.ph2.x86_64.rpm | size : 11M , sha256 : 
c6b51d4cc503a62705be40ec7535b60009e27a1df865232c9cd9af82642a5cbb , build time : Sat, 07 Sep 2019 06:38:57 UTC
  
linux-debuginfo-4.9.189-1.ph2.x86_64.rpm | size : 475M , sha256 : 
01ec6bd0113d86f58b4707b7fdf324db00f6082fb5f83e9011b727481b72a1b1 , build time : Sat, 07 Sep 2019 06:39:44 UTC
  
linux-aws-4.9.189-1.ph2.x86_64.rpm | size : 17M , sha256 : 
94848b1c148b254488decf3641eb9e8951a2779b251ff19f76f0302832244d2b , build time : Sat, 07 Sep 2019 06:38:57 UTC
  
linux-4.9.189-1.ph2.x86_64.rpm | size : 20M , sha256 : f2f8117230066919072e5339cd8f38c4196f2b84d6bca0482a9ae1820d3503fd 
, build time : Tue, 10 Sep 2019 18:14:37 UTC
  
linux-aws-sound-4.9.189-1.ph2.x86_64.rpm | size : 264K , sha256 : 
6e88a3f5a1cc106e918ba8e66a436bada1aef34a2e94bda04da1398fd0d3ad81 , build time : Sat, 07 Sep 2019 06:38:57 UTC
  
linux-esx-docs-4.9.189-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
3a4a2e8259fa15b6e08154afbdb68160e86f212623ec20ad8823382737b7156a , build time : Sat, 07 Sep 2019 05:49:23 UTC
  
linux-secure-4.9.189-1.ph2.x86_64.rpm | size : 21M , sha256 : 
adc138628821097ab36b74a8c98bb166824bdcad05583d59d4ee56efa84a6b7e , build time : Tue, 10 Sep 2019 18:14:54 UTC
  
linux-oprofile-4.9.189-1.ph2.x86_64.rpm | size : 48K , sha256 : 
af794237033890270409c0e94b2985baf6f01ce8d7e3e3d0fb8ac172583b58fe , build time : Sat, 07 Sep 2019 06:39:44 UTC
  
linux-docs-4.9.189-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
b4424f8616025094505021d8e1447e42019e0e27d48f113843203eec0b450528 , build time : Sat, 07 Sep 2019 06:39:44 UTC
  
linux-drivers-gpu-4.9.189-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
ade804878f69c74fb5fcb17f2ab13c106aa63dd04c43c2263a1e030c19778200 , build time : Sat, 07 Sep 2019 06:39:44 UTC
  
linux-esx-debuginfo-4.9.189-1.ph2.x86_64.rpm | size : 205M , sha256 : 
6f7a2482398834ed6c21a698dccdfd9c54bc308d0572066f4caa2b665354ed78 , build time : Sat, 07 Sep 2019 05:49:23 UTC
  
linux-secure-docs-4.9.189-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
f9198d9b1ac66709f669a7497ab9c16d74e4c50a4682dc355420b9b30f2010ac , build time : Sat, 07 Sep 2019 05:53:05 UTC
  
linux-aws-docs-4.9.189-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
67ec38bb631e943ba3343bf06aadfc226756dae20fa0eea834161265fefbb06a , build time : Sat, 07 Sep 2019 06:38:57 UTC
  
linux-aws-debuginfo-4.9.189-1.ph2.x86_64.rpm | size : 461M , sha256 : 
ecb4af33a8568ba4e04023a33aba384850241d1bd10c2ab54ca67cb3c1be2a11 , build time : Sat, 07 Sep 2019 06:38:57 UTC
  
linux-secure-debuginfo-4.9.189-1.ph2.x86_64.rpm | size : 179M , sha256 : 
3a5447bec02112d879c20588ef9a1b0b8c9aa6957ed0060869fa016fc82d558a , build time : Sat, 07 Sep 2019 05:53:05 UTC
  
linux-esx-4.9.189-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
36660a6d0649f7d63e439d6da7ecc75abf623eb5b032dd740023910766151ce6 , build time : Tue, 10 Sep 2019 18:14:46 UTC
  
linux-secure-lkcm-4.9.189-1.ph2.x86_64.rpm | size : 28K , sha256 : 
24d29dc32f2046304e496d928bcda70d9283192b259a971c34735c7121f469d1 , build time : Sat, 07 Sep 2019 05:53:05 UTC
  
linux-sound-4.9.189-1.ph2.x86_64.rpm | size : 272K , sha256 : 
7623af751961902e6b61a83da04ce682889fd2c39267b61795d052835bbb0a99 , build time : Sat, 07 Sep 2019 06:39:44 UTC
  
linux-api-headers-4.9.189-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
d57a42abb10ec136e8f620ede3d82a95dc8e070a0f249a7f94a502736ebb4169 , build time : Sat, 07 Sep 2019 05:10:33 UTC
  
linux-aws-drivers-gpu-4.9.189-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
836b2e72f370b7e5676d5ec6928f2082df73c69e038fbc1159c01689e72bb89d , build time : Sat, 07 Sep 2019 06:38:57 UTC
  
linux-devel-4.9.189-1.ph2.x86_64.rpm | size : 11M , sha256 : 
8c574780b594a167457dc146c37a6c71b1046a5703cc8827d48befe5d3a42e9d , build time : Sat, 07 Sep 2019 06:39:44 UTC
  
linux-aws-oprofile-4.9.189-1.ph2.x86_64.rpm | size : 36K , sha256 : 
f57c9672b5c5d1dfb567f66ff68031147add8f27b82bdf1a25214a75d65cf30d , build time : Sat, 07 Sep 2019 06:38:57 UTC
  
linux-secure-devel-4.9.189-1.ph2.x86_64.rpm | size : 11M , sha256 : 
4e87e02d2a1861ec9fe0b8bf6d3789b08b7fde4075d15113788565d2ec6fda69 , build time : Sat, 07 Sep 2019 05:53:05 UTC
  
linux-esx-devel-4.9.189-1.ph2.x86_64.rpm | size : 11M , sha256 : 
86de1d7b46d1db8885d2075c74f3a4ba55289209fe56fa146fd2219dc7567aed , build time : Sat, 07 Sep 2019 05:49:23 UTC
  
linux-tools-4.9.189-1.ph2.x86_64.rpm | size : 8.3M , sha256 : 
5524dec95a458ffdac7855adc970195e3604ed54806de0c23f3da8692e93bae9 , build time : Sat, 07 Sep 2019 06:39:44 UTC
  
linux-aws-devel-4.9.189-1.ph2.x86_64.rpm | size : 11M , sha256 : 
c6b51d4cc503a62705be40ec7535b60009e27a1df865232c9cd9af82642a5cbb , build time : Sat, 07 Sep 2019 06:38:57 UTC
  
linux-debuginfo-4.9.189-1.ph2.x86_64.rpm | size : 475M , sha256 : 
01ec6bd0113d86f58b4707b7fdf324db00f6082fb5f83e9011b727481b72a1b1 , build time : Sat, 07 Sep 2019 06:39:44 UTC
  
linux-aws-4.9.189-1.ph2.x86_64.rpm | size : 17M , sha256 : 
94848b1c148b254488decf3641eb9e8951a2779b251ff19f76f0302832244d2b , build time : Sat, 07 Sep 2019 06:38:57 UTC
  
linux-4.9.189-1.ph2.x86_64.rpm | size : 20M , sha256 : f2f8117230066919072e5339cd8f38c4196f2b84d6bca0482a9ae1820d3503fd 
, build time : Tue, 10 Sep 2019 18:14:37 UTC
  
linux-aws-sound-4.9.189-1.ph2.x86_64.rpm | size : 264K , sha256 : 
6e88a3f5a1cc106e918ba8e66a436bada1aef34a2e94bda04da1398fd0d3ad81 , build time : Sat, 07 Sep 2019 06:38:57 UTC
  
linux-esx-docs-4.9.189-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
3a4a2e8259fa15b6e08154afbdb68160e86f212623ec20ad8823382737b7156a , build time : Sat, 07 Sep 2019 05:49:23 UTC
  
linux-secure-4.9.189-1.ph2.x86_64.rpm | size : 21M , sha256 : 
adc138628821097ab36b74a8c98bb166824bdcad05583d59d4ee56efa84a6b7e , build time : Tue, 10 Sep 2019 18:14:54 UTC
  
linux-oprofile-4.9.189-1.ph2.x86_64.rpm | size : 48K , sha256 : 
af794237033890270409c0e94b2985baf6f01ce8d7e3e3d0fb8ac172583b58fe , build time : Sat, 07 Sep 2019 06:39:44 UTC
  
linux-docs-4.9.189-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
b4424f8616025094505021d8e1447e42019e0e27d48f113843203eec0b450528 , build time : Sat, 07 Sep 2019 06:39:44 UTC
  
linux-drivers-gpu-4.9.189-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
ade804878f69c74fb5fcb17f2ab13c106aa63dd04c43c2263a1e030c19778200 , build time : Sat, 07 Sep 2019 06:39:44 UTC
  
linux-esx-debuginfo-4.9.189-1.ph2.x86_64.rpm | size : 205M , sha256 : 
6f7a2482398834ed6c21a698dccdfd9c54bc308d0572066f4caa2b665354ed78 , build time : Sat, 07 Sep 2019 05:49:23 UTC
  
linux-secure-docs-4.9.189-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
f9198d9b1ac66709f669a7497ab9c16d74e4c50a4682dc355420b9b30f2010ac , build time : Sat, 07 Sep 2019 05:53:05 UTC
  
linux-aws-docs-4.9.189-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
67ec38bb631e943ba3343bf06aadfc226756dae20fa0eea834161265fefbb06a , build time : Sat, 07 Sep 2019 06:38:57 UTC
  
linux-aws-debuginfo-4.9.189-1.ph2.x86_64.rpm | size : 461M , sha256 : 
ecb4af33a8568ba4e04023a33aba384850241d1bd10c2ab54ca67cb3c1be2a11 , build time : Sat, 07 Sep 2019 06:38:57 UTC
  
linux-secure-debuginfo-4.9.189-1.ph2.x86_64.rpm | size : 179M , sha256 : 
3a5447bec02112d879c20588ef9a1b0b8c9aa6957ed0060869fa016fc82d558a , build time : Sat, 07 Sep 2019 05:53:05 UTC
  
linux-esx-4.9.189-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
36660a6d0649f7d63e439d6da7ecc75abf623eb5b032dd740023910766151ce6 , build time : Tue, 10 Sep 2019 18:14:46 UTC
  
linux-secure-lkcm-4.9.189-1.ph2.x86_64.rpm | size : 28K , sha256 : 
24d29dc32f2046304e496d928bcda70d9283192b259a971c34735c7121f469d1 , build time : Sat, 07 Sep 2019 05:53:05 UTC
