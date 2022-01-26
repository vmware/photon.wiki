



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2018-0180
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2018-08-28
  
Affected Release: 1.0

## Details
  
Updates of ['linux', 'ntp', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
ntp - ['[CVE-2018-12327](https://nvd.nist.gov/vuln/detail/CVE-2018-12327)']

### Important
  
linux - ['[CVE-2018-5390](https://nvd.nist.gov/vuln/detail/CVE-2018-5390)']
  
linux-esx - ['[CVE-2018-5390](https://nvd.nist.gov/vuln/detail/CVE-2018-5390)']

### Moderate
  
linux - ['[CVE-2018-15572](https://nvd.nist.gov/vuln/detail/CVE-2018-15572)', 
'[CVE-2018-3620](https://nvd.nist.gov/vuln/detail/CVE-2018-3620)', 
'[CVE-2018-15594](https://nvd.nist.gov/vuln/detail/CVE-2018-15594)']
  
linux-esx - ['[CVE-2018-15572](https://nvd.nist.gov/vuln/detail/CVE-2018-15572)', 
'[CVE-2018-3620](https://nvd.nist.gov/vuln/detail/CVE-2018-3620)', 
'[CVE-2018-15594](https://nvd.nist.gov/vuln/detail/CVE-2018-15594)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-oprofile-4.4.152-1.ph1.x86_64.rpm | size : 44K , sha256 : 
2b5fb5fa7c0df6d0d2100850a9ad40884510d90f2f10d3a67cc0d2ac01370b12 , build time : Mon, 27 Aug 2018 20:36:36 UTC
  
linux-esx-docs-4.4.152-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
a3ffef37f2d490dac5fe76d341bde16dea8d813486950b38893ce231be07e621 , build time : Mon, 27 Aug 2018 20:30:12 UTC
  
linux-esx-4.4.152-1.ph1.x86_64.rpm | size : 7.6M , sha256 : 
1e71e42adc86fa35c9e3c948e794fb150a246746438f5821a854554e3b63d1a9 , build time : Mon, 27 Aug 2018 20:30:12 UTC
  
linux-tools-4.4.152-1.ph1.x86_64.rpm | size : 828K , sha256 : 
abda3fd881d4922fe0821d917b0a8551d9d0491af608ae4e077b3e8c3aa88e7c , build time : Mon, 27 Aug 2018 20:36:36 UTC
  
linux-docs-4.4.152-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
5bf7d3c6e1bbbf8e85a1fc4c18391f11d36baee05d5737384fe62a826440bf3e , build time : Mon, 27 Aug 2018 20:36:36 UTC
  
linux-sound-4.4.152-1.ph1.x86_64.rpm | size : 260K , sha256 : 
0440ef9b78d5173bc30ea1115cbbe793738661e09d91a2c48cd83da7914be82a , build time : Mon, 27 Aug 2018 20:36:36 UTC
  
linux-dev-4.4.152-1.ph1.x86_64.rpm | size : 10M , sha256 : 
897b3ef943d00489872ff7f4b6c0b5f14196a563e0df5f1ad84ae21e3f71645a , build time : Mon, 27 Aug 2018 20:36:36 UTC
  
linux-esx-devel-4.4.152-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
cc32a84e98c5eb6507b6d4d779b3d627c0522433365128a75fe77fac1b2c7ab4 , build time : Mon, 27 Aug 2018 20:30:12 UTC
  
linux-4.4.152-1.ph1.x86_64.rpm | size : 19M , sha256 : 1bd0ee0a4df725783808e236c63c1002d91da08b13124195c5312bffffab0dee 
, build time : Mon, 27 Aug 2018 20:36:36 UTC
  
linux-debuginfo-4.4.152-1.ph1.x86_64.rpm | size : 424M , sha256 : 
54b9a29754de7c7b646017caacd873291ee2449a7940edbfb8008915209f382c , build time : Mon, 27 Aug 2018 20:36:36 UTC
  
linux-api-headers-4.4.152-1.ph1.noarch.rpm | size : 1.1M , sha256 : 
7aee579b51b910531da3a5b864b2c99b0edd7303c19c11480874df9c2bb27257 , build time : Mon, 03 Sep 2018 12:07:51 UTC
  
linux-drivers-gpu-4.4.152-1.ph1.x86_64.rpm | size : 1.5M , sha256 : 
3239ac75c7724a9ee21e25c541c26003343672eccfdb3c798e433b837a594bd1 , build time : Mon, 27 Aug 2018 20:36:36 UTC
  
linux-esx-debuginfo-4.4.152-1.ph1.x86_64.rpm | size : 190M , sha256 : 
bb6fb4eac5402a248888bb6ffc337654b1cd0bd93220d5d1ddfa0a1f21aae8cc , build time : Mon, 27 Aug 2018 20:30:12 UTC
  
linux-oprofile-4.4.152-1.ph1.x86_64.rpm | size : 44K , sha256 : 
2b5fb5fa7c0df6d0d2100850a9ad40884510d90f2f10d3a67cc0d2ac01370b12 , build time : Mon, 27 Aug 2018 20:36:36 UTC
  
linux-esx-docs-4.4.152-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
a3ffef37f2d490dac5fe76d341bde16dea8d813486950b38893ce231be07e621 , build time : Mon, 27 Aug 2018 20:30:12 UTC
  
linux-esx-4.4.152-1.ph1.x86_64.rpm | size : 7.6M , sha256 : 
1e71e42adc86fa35c9e3c948e794fb150a246746438f5821a854554e3b63d1a9 , build time : Mon, 27 Aug 2018 20:30:12 UTC
  
linux-tools-4.4.152-1.ph1.x86_64.rpm | size : 828K , sha256 : 
abda3fd881d4922fe0821d917b0a8551d9d0491af608ae4e077b3e8c3aa88e7c , build time : Mon, 27 Aug 2018 20:36:36 UTC
  
linux-docs-4.4.152-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
5bf7d3c6e1bbbf8e85a1fc4c18391f11d36baee05d5737384fe62a826440bf3e , build time : Mon, 27 Aug 2018 20:36:36 UTC
  
linux-sound-4.4.152-1.ph1.x86_64.rpm | size : 260K , sha256 : 
0440ef9b78d5173bc30ea1115cbbe793738661e09d91a2c48cd83da7914be82a , build time : Mon, 27 Aug 2018 20:36:36 UTC
  
linux-dev-4.4.152-1.ph1.x86_64.rpm | size : 10M , sha256 : 
897b3ef943d00489872ff7f4b6c0b5f14196a563e0df5f1ad84ae21e3f71645a , build time : Mon, 27 Aug 2018 20:36:36 UTC
  
linux-esx-devel-4.4.152-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
cc32a84e98c5eb6507b6d4d779b3d627c0522433365128a75fe77fac1b2c7ab4 , build time : Mon, 27 Aug 2018 20:30:12 UTC
  
linux-4.4.152-1.ph1.x86_64.rpm | size : 19M , sha256 : 1bd0ee0a4df725783808e236c63c1002d91da08b13124195c5312bffffab0dee 
, build time : Mon, 27 Aug 2018 20:36:36 UTC
  
linux-debuginfo-4.4.152-1.ph1.x86_64.rpm | size : 424M , sha256 : 
54b9a29754de7c7b646017caacd873291ee2449a7940edbfb8008915209f382c , build time : Mon, 27 Aug 2018 20:36:36 UTC
  
linux-api-headers-4.4.152-1.ph1.noarch.rpm | size : 1.1M , sha256 : 
7aee579b51b910531da3a5b864b2c99b0edd7303c19c11480874df9c2bb27257 , build time : Mon, 03 Sep 2018 12:07:51 UTC
  
linux-drivers-gpu-4.4.152-1.ph1.x86_64.rpm | size : 1.5M , sha256 : 
3239ac75c7724a9ee21e25c541c26003343672eccfdb3c798e433b837a594bd1 , build time : Mon, 27 Aug 2018 20:36:36 UTC
  
linux-esx-debuginfo-4.4.152-1.ph1.x86_64.rpm | size : 190M , sha256 : 
bb6fb4eac5402a248888bb6ffc337654b1cd0bd93220d5d1ddfa0a1f21aae8cc , build time : Mon, 27 Aug 2018 20:30:12 UTC
  
ntpstat-4.2.8p12-1.ph1.x86_64.rpm | size : 16K , sha256 : 
5889c98c78ce740e2c052b3e9a41b7f01a48d0ee5074a0ac7a4054d373ed9c90 , build time : Mon, 27 Aug 2018 20:11:01 UTC
  
ntp-4.2.8p12-1.ph1.x86_64.rpm | size : 3.6M , sha256 : bbf57f54ea31eaa6f05a482df31cef919a8e7907051f5484101e5f2224b20787 
, build time : Mon, 27 Aug 2018 20:11:01 UTC
  
ntp-debuginfo-4.2.8p12-1.ph1.x86_64.rpm | size : 3.7M , sha256 : 
1d8b30ea250456ba775a49ae5a2a1847a9c50acf3a49a1ff2c020a4eab9a635f , build time : Mon, 27 Aug 2018 20:11:01 UTC
  
linux-esx-devel-4.4.152-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
cc32a84e98c5eb6507b6d4d779b3d627c0522433365128a75fe77fac1b2c7ab4 , build time : Mon, 27 Aug 2018 20:30:12 UTC
  
linux-esx-docs-4.4.152-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
a3ffef37f2d490dac5fe76d341bde16dea8d813486950b38893ce231be07e621 , build time : Mon, 27 Aug 2018 20:30:12 UTC
  
linux-esx-4.4.152-1.ph1.x86_64.rpm | size : 7.6M , sha256 : 
1e71e42adc86fa35c9e3c948e794fb150a246746438f5821a854554e3b63d1a9 , build time : Mon, 27 Aug 2018 20:30:12 UTC
  
linux-esx-debuginfo-4.4.152-1.ph1.x86_64.rpm | size : 190M , sha256 : 
bb6fb4eac5402a248888bb6ffc337654b1cd0bd93220d5d1ddfa0a1f21aae8cc , build time : Mon, 27 Aug 2018 20:30:12 UTC
  
linux-esx-devel-4.4.152-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
cc32a84e98c5eb6507b6d4d779b3d627c0522433365128a75fe77fac1b2c7ab4 , build time : Mon, 27 Aug 2018 20:30:12 UTC
  
linux-esx-docs-4.4.152-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
a3ffef37f2d490dac5fe76d341bde16dea8d813486950b38893ce231be07e621 , build time : Mon, 27 Aug 2018 20:30:12 UTC
  
linux-esx-4.4.152-1.ph1.x86_64.rpm | size : 7.6M , sha256 : 
1e71e42adc86fa35c9e3c948e794fb150a246746438f5821a854554e3b63d1a9 , build time : Mon, 27 Aug 2018 20:30:12 UTC
  
linux-esx-debuginfo-4.4.152-1.ph1.x86_64.rpm | size : 190M , sha256 : 
bb6fb4eac5402a248888bb6ffc337654b1cd0bd93220d5d1ddfa0a1f21aae8cc , build time : Mon, 27 Aug 2018 20:30:12 UTC
