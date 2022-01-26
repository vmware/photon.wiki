



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2019-0245
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2019-07-24
  
Affected Release: 1.0

## Details
  
Updates of ['glib', 'linux', 'linux-esx', 'zeromq'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
zeromq - ['[CVE-2019-13132](https://nvd.nist.gov/vuln/detail/CVE-2019-13132)']

### Important
  
glib - ['[CVE-2019-13012](https://nvd.nist.gov/vuln/detail/CVE-2019-13012)']
  
linux - ['[CVE-2019-13272](https://nvd.nist.gov/vuln/detail/CVE-2019-13272)']
  
linux-esx - ['[CVE-2019-13272](https://nvd.nist.gov/vuln/detail/CVE-2019-13272)']

### Moderate
  
linux - ['[CVE-2019-15807](https://nvd.nist.gov/vuln/detail/CVE-2019-15807)']
  
linux-esx - ['[CVE-2019-15807](https://nvd.nist.gov/vuln/detail/CVE-2019-15807)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
glib-schemas-2.58.3-1.ph1.x86_64.rpm | size : 40K , sha256 : 
a4e0cff6fa5acc3ff81ea92cad5011b820b1aa0c2af8a5a626aa31c8c3ea7d2b , build time : Tue, 23 Jul 2019 19:53:06 UTC
  
glib-2.58.3-1.ph1.x86_64.rpm | size : 1.3M , sha256 : 9d60d2939a9f89b29687d515ea48ef7d2906bf6325c41a3e5515fb84f52e6f52 ,
 build time : Tue, 23 Jul 2019 19:53:06 UTC
  
glib-devel-2.58.3-1.ph1.x86_64.rpm | size : 3.1M , sha256 : 
df534792ecb2ac9e23fdecaa92aefb4739f813b9eed45ef575551f924cf52aa9 , build time : Tue, 23 Jul 2019 19:53:06 UTC
  
glib-debuginfo-2.58.3-1.ph1.x86_64.rpm | size : 6.0M , sha256 : 
fa71a9f36e9158864728b5a26eb99b6532799de61c97ab5b83e4cc00c7bdb647 , build time : Tue, 23 Jul 2019 19:53:06 UTC
  
linux-drivers-gpu-4.4.185-1.ph1.x86_64.rpm | size : 1.5M , sha256 : 
e13dc6f383498df105b5ce23329959d8da94c41e82107866e96a06a86be08a59 , build time : Tue, 23 Jul 2019 20:09:32 UTC
  
linux-debuginfo-4.4.185-1.ph1.x86_64.rpm | size : 427M , sha256 : 
9a2d11793ba9d1eb793fd2283f5b0b2660455f1f5b84ffcc4496325cc7f4e630 , build time : Tue, 23 Jul 2019 20:09:32 UTC
  
linux-4.4.185-1.ph1.x86_64.rpm | size : 19M , sha256 : 728c10e455933c5a5eeee316700c65081b4a482e023d42df4438270ee577f040 
, build time : Tue, 23 Jul 2019 20:09:32 UTC
  
linux-docs-4.4.185-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
f07c1bfdb5d6676efdb87fe4b9dd5d9cd14ee1437cfaf609bb46d5f2f43585c7 , build time : Tue, 23 Jul 2019 20:09:32 UTC
  
linux-dev-4.4.185-1.ph1.x86_64.rpm | size : 10M , sha256 : 
ed0966f231c44adc6f048d2ffc2a98ee124004a5630a0f7f244c5f97fb74dc75 , build time : Tue, 23 Jul 2019 20:09:32 UTC
  
linux-sound-4.4.185-1.ph1.x86_64.rpm | size : 260K , sha256 : 
716354194f1c98668cf9466a3610ac6125d35f57921fa1655377619e9b74e2a5 , build time : Tue, 23 Jul 2019 20:09:32 UTC
  
linux-oprofile-4.4.185-1.ph1.x86_64.rpm | size : 48K , sha256 : 
9c9a87b970b18965b66774b117bd5c43863eeb8e91a190f8e1f460e0af157c8e , build time : Tue, 23 Jul 2019 20:09:32 UTC
  
linux-esx-debuginfo-4.4.185-1.ph1.x86_64.rpm | size : 192M , sha256 : 
2a02e0e3a0b9c5a94ee88e4ba585bbaf28d452b0c0f2d41f5ef5608ee6955d30 , build time : Tue, 23 Jul 2019 20:06:17 UTC
  
linux-tools-4.4.185-1.ph1.x86_64.rpm | size : 828K , sha256 : 
9d409539b08c52c8b58f7c24fb88a0f958d347c946f6f5204d625add798fecae , build time : Tue, 23 Jul 2019 20:09:32 UTC
  
linux-esx-devel-4.4.185-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
1d1073873f45dd7a5368cb47df703da15a45d2a813396ca2c08b6ccfcbd69ed2 , build time : Tue, 23 Jul 2019 20:06:17 UTC
  
linux-api-headers-4.4.185-1.ph1.noarch.rpm | size : 1.1M , sha256 : 
a438eb1db086a81b55ed579a8603e6a2ba08469e20571e759a658b38ea46a3f2 , build time : Tue, 23 Jul 2019 19:49:57 UTC
  
linux-esx-docs-4.4.185-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
e4b6032f7b8208266a49c071a4924891d9761976f8f2e074f5cba95813a8179a , build time : Tue, 23 Jul 2019 20:06:17 UTC
  
linux-esx-4.4.185-1.ph1.x86_64.rpm | size : 7.7M , sha256 : 
d5f83f123023703e4d43ecf73fd413050d4997078ee7cae3b689306bdb8378a0 , build time : Tue, 23 Jul 2019 20:06:17 UTC
  
linux-drivers-gpu-4.4.185-1.ph1.x86_64.rpm | size : 1.5M , sha256 : 
e13dc6f383498df105b5ce23329959d8da94c41e82107866e96a06a86be08a59 , build time : Tue, 23 Jul 2019 20:09:32 UTC
  
linux-debuginfo-4.4.185-1.ph1.x86_64.rpm | size : 427M , sha256 : 
9a2d11793ba9d1eb793fd2283f5b0b2660455f1f5b84ffcc4496325cc7f4e630 , build time : Tue, 23 Jul 2019 20:09:32 UTC
  
linux-4.4.185-1.ph1.x86_64.rpm | size : 19M , sha256 : 728c10e455933c5a5eeee316700c65081b4a482e023d42df4438270ee577f040 
, build time : Tue, 23 Jul 2019 20:09:32 UTC
  
linux-docs-4.4.185-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
f07c1bfdb5d6676efdb87fe4b9dd5d9cd14ee1437cfaf609bb46d5f2f43585c7 , build time : Tue, 23 Jul 2019 20:09:32 UTC
  
linux-dev-4.4.185-1.ph1.x86_64.rpm | size : 10M , sha256 : 
ed0966f231c44adc6f048d2ffc2a98ee124004a5630a0f7f244c5f97fb74dc75 , build time : Tue, 23 Jul 2019 20:09:32 UTC
  
linux-sound-4.4.185-1.ph1.x86_64.rpm | size : 260K , sha256 : 
716354194f1c98668cf9466a3610ac6125d35f57921fa1655377619e9b74e2a5 , build time : Tue, 23 Jul 2019 20:09:32 UTC
  
linux-oprofile-4.4.185-1.ph1.x86_64.rpm | size : 48K , sha256 : 
9c9a87b970b18965b66774b117bd5c43863eeb8e91a190f8e1f460e0af157c8e , build time : Tue, 23 Jul 2019 20:09:32 UTC
  
linux-esx-debuginfo-4.4.185-1.ph1.x86_64.rpm | size : 192M , sha256 : 
2a02e0e3a0b9c5a94ee88e4ba585bbaf28d452b0c0f2d41f5ef5608ee6955d30 , build time : Tue, 23 Jul 2019 20:06:17 UTC
  
linux-tools-4.4.185-1.ph1.x86_64.rpm | size : 828K , sha256 : 
9d409539b08c52c8b58f7c24fb88a0f958d347c946f6f5204d625add798fecae , build time : Tue, 23 Jul 2019 20:09:32 UTC
  
linux-esx-devel-4.4.185-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
1d1073873f45dd7a5368cb47df703da15a45d2a813396ca2c08b6ccfcbd69ed2 , build time : Tue, 23 Jul 2019 20:06:17 UTC
  
linux-api-headers-4.4.185-1.ph1.noarch.rpm | size : 1.1M , sha256 : 
a438eb1db086a81b55ed579a8603e6a2ba08469e20571e759a658b38ea46a3f2 , build time : Tue, 23 Jul 2019 19:49:57 UTC
  
linux-esx-docs-4.4.185-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
e4b6032f7b8208266a49c071a4924891d9761976f8f2e074f5cba95813a8179a , build time : Tue, 23 Jul 2019 20:06:17 UTC
  
linux-esx-4.4.185-1.ph1.x86_64.rpm | size : 7.7M , sha256 : 
d5f83f123023703e4d43ecf73fd413050d4997078ee7cae3b689306bdb8378a0 , build time : Tue, 23 Jul 2019 20:06:17 UTC
  
linux-esx-docs-4.4.185-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
e4b6032f7b8208266a49c071a4924891d9761976f8f2e074f5cba95813a8179a , build time : Tue, 23 Jul 2019 20:06:17 UTC
  
linux-esx-devel-4.4.185-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
1d1073873f45dd7a5368cb47df703da15a45d2a813396ca2c08b6ccfcbd69ed2 , build time : Tue, 23 Jul 2019 20:06:17 UTC
  
linux-esx-4.4.185-1.ph1.x86_64.rpm | size : 7.7M , sha256 : 
d5f83f123023703e4d43ecf73fd413050d4997078ee7cae3b689306bdb8378a0 , build time : Tue, 23 Jul 2019 20:06:17 UTC
  
linux-esx-debuginfo-4.4.185-1.ph1.x86_64.rpm | size : 192M , sha256 : 
2a02e0e3a0b9c5a94ee88e4ba585bbaf28d452b0c0f2d41f5ef5608ee6955d30 , build time : Tue, 23 Jul 2019 20:06:17 UTC
  
linux-esx-docs-4.4.185-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
e4b6032f7b8208266a49c071a4924891d9761976f8f2e074f5cba95813a8179a , build time : Tue, 23 Jul 2019 20:06:17 UTC
  
linux-esx-devel-4.4.185-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
1d1073873f45dd7a5368cb47df703da15a45d2a813396ca2c08b6ccfcbd69ed2 , build time : Tue, 23 Jul 2019 20:06:17 UTC
  
linux-esx-4.4.185-1.ph1.x86_64.rpm | size : 7.7M , sha256 : 
d5f83f123023703e4d43ecf73fd413050d4997078ee7cae3b689306bdb8378a0 , build time : Tue, 23 Jul 2019 20:06:17 UTC
  
linux-esx-debuginfo-4.4.185-1.ph1.x86_64.rpm | size : 192M , sha256 : 
2a02e0e3a0b9c5a94ee88e4ba585bbaf28d452b0c0f2d41f5ef5608ee6955d30 , build time : Tue, 23 Jul 2019 20:06:17 UTC
  
zeromq-devel-4.1.4-2.ph1.x86_64.rpm | size : 116K , sha256 : 
2138298dae80de58173f995e67217e0137813041302918e5e416374994e9f4e9 , build time : Tue, 23 Jul 2019 19:51:25 UTC
  
zeromq-debuginfo-4.1.4-2.ph1.x86_64.rpm | size : 1.9M , sha256 : 
af7c4ff83471b3299267b00b0fed566d585e9dc5bb555e3ac34d6e4c5f3c5de6 , build time : Tue, 23 Jul 2019 19:51:25 UTC
  
zeromq-4.1.4-2.ph1.x86_64.rpm | size : 588K , sha256 : a925977f455dfae4f83b0ec8b55e432f13b29a050f01ff28778d313eba480ff7 
, build time : Tue, 23 Jul 2019 19:51:25 UTC
