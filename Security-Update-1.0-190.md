



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2018-0190
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2018-09-25
  
Affected Release: 1.0

## Details
  
Updates of ['linux', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2018-6555](https://nvd.nist.gov/vuln/detail/CVE-2018-6555)', 
'[CVE-2018-14633](https://nvd.nist.gov/vuln/detail/CVE-2018-14633)', 
'[CVE-2018-17182](https://nvd.nist.gov/vuln/detail/CVE-2018-17182)', 
'[CVE-2018-10879](https://nvd.nist.gov/vuln/detail/CVE-2018-10879)']
  
linux-esx - ['[CVE-2018-6555](https://nvd.nist.gov/vuln/detail/CVE-2018-6555)', 
'[CVE-2018-14633](https://nvd.nist.gov/vuln/detail/CVE-2018-14633)', 
'[CVE-2018-17182](https://nvd.nist.gov/vuln/detail/CVE-2018-17182)', 
'[CVE-2018-10879](https://nvd.nist.gov/vuln/detail/CVE-2018-10879)']

### Moderate
  
linux - ['[CVE-2018-6554](https://nvd.nist.gov/vuln/detail/CVE-2018-6554)', 
'[CVE-2018-10880](https://nvd.nist.gov/vuln/detail/CVE-2018-10880)', 
'[CVE-2018-17972](https://nvd.nist.gov/vuln/detail/CVE-2018-17972)', 
'[CVE-2018-16658](https://nvd.nist.gov/vuln/detail/CVE-2018-16658)', 
'[CVE-2018-20511](https://nvd.nist.gov/vuln/detail/CVE-2018-20511)']
  
linux-esx - ['[CVE-2018-6554](https://nvd.nist.gov/vuln/detail/CVE-2018-6554)', 
'[CVE-2018-10880](https://nvd.nist.gov/vuln/detail/CVE-2018-10880)', 
'[CVE-2018-17972](https://nvd.nist.gov/vuln/detail/CVE-2018-17972)', 
'[CVE-2018-16658](https://nvd.nist.gov/vuln/detail/CVE-2018-16658)', 
'[CVE-2018-20511](https://nvd.nist.gov/vuln/detail/CVE-2018-20511)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-sound-4.4.161-1.ph1.x86_64.rpm | size : 260K , sha256 : 
b34a656fea5f77981c8734a2cfa9632593c814f0eb282efeb29c0695abcc1d84 , build time : Wed, 17 Oct 2018 12:48:50 UTC
  
linux-dev-4.4.161-1.ph1.x86_64.rpm | size : 10M , sha256 : 
b760cce5beb3e4881739409e29435fb7d13013402bba8803f7303ae6a9a454bb , build time : Wed, 17 Oct 2018 12:48:50 UTC
  
linux-debuginfo-4.4.161-1.ph1.x86_64.rpm | size : 424M , sha256 : 
96d14fcd33337c76a0aa758b1d3d1571b24ac96e38299447e5a279efcb3576dd , build time : Wed, 17 Oct 2018 12:48:50 UTC
  
linux-api-headers-4.4.161-1.ph1.noarch.rpm | size : 1.1M , sha256 : 
17ac393a1ad0896aa7aa61c4965aa0be4f71f790eae9f71ba901d08b7f0f6ba3 , build time : Wed, 17 Oct 2018 12:10:59 UTC
  
linux-docs-4.4.161-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
e71b6a9a93f261d0be0868f62898fa997a78803fd37e541231be81ee3ddbddfa , build time : Wed, 17 Oct 2018 12:48:50 UTC
  
linux-4.4.161-1.ph1.x86_64.rpm | size : 19M , sha256 : c1f72042ec52f609d07c4cdf736f71008970747c545343f8a26baa1372e946ec 
, build time : Wed, 17 Oct 2018 12:48:50 UTC
  
linux-esx-docs-4.4.161-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
17cb8e00084d6534347c38a27bf8d088e7ca33800eebab532fcf647f68edd57b , build time : Wed, 17 Oct 2018 12:41:22 UTC
  
linux-drivers-gpu-4.4.161-1.ph1.x86_64.rpm | size : 1.5M , sha256 : 
4418928cd2dce31ce0e1496f4333fde6340ab36223ea1d8ed9108970575c4d11 , build time : Wed, 17 Oct 2018 12:48:50 UTC
  
linux-tools-4.4.161-1.ph1.x86_64.rpm | size : 828K , sha256 : 
56de253a6fd5cd75b6748563089f19506a256aa16d73d6145324e02f23baad8c , build time : Wed, 17 Oct 2018 12:48:50 UTC
  
linux-esx-debuginfo-4.4.161-1.ph1.x86_64.rpm | size : 190M , sha256 : 
9faadb78e969b16aa0ef2606c770c62ad346dfc8fecaa66706a8361d956c6756 , build time : Wed, 17 Oct 2018 12:41:22 UTC
  
linux-esx-devel-4.4.161-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
3dac7dbca8dc2b1618ca275ea88d7abcbb0fef635eefd76e9663072be06ce0db , build time : Wed, 17 Oct 2018 12:41:22 UTC
  
linux-esx-4.4.161-1.ph1.x86_64.rpm | size : 7.6M , sha256 : 
869ed3b81d0e691cbe396576b3eaa676133330cf564f9805f23cdab96c8ee38c , build time : Wed, 17 Oct 2018 12:41:22 UTC
  
linux-oprofile-4.4.161-1.ph1.x86_64.rpm | size : 44K , sha256 : 
0224740b99ee023118c1286dc8257dd0365307814bec4bf30060097f41409a6a , build time : Wed, 17 Oct 2018 12:48:50 UTC
  
linux-sound-4.4.161-1.ph1.x86_64.rpm | size : 260K , sha256 : 
b34a656fea5f77981c8734a2cfa9632593c814f0eb282efeb29c0695abcc1d84 , build time : Wed, 17 Oct 2018 12:48:50 UTC
  
linux-dev-4.4.161-1.ph1.x86_64.rpm | size : 10M , sha256 : 
b760cce5beb3e4881739409e29435fb7d13013402bba8803f7303ae6a9a454bb , build time : Wed, 17 Oct 2018 12:48:50 UTC
  
linux-debuginfo-4.4.161-1.ph1.x86_64.rpm | size : 424M , sha256 : 
96d14fcd33337c76a0aa758b1d3d1571b24ac96e38299447e5a279efcb3576dd , build time : Wed, 17 Oct 2018 12:48:50 UTC
  
linux-api-headers-4.4.161-1.ph1.noarch.rpm | size : 1.1M , sha256 : 
17ac393a1ad0896aa7aa61c4965aa0be4f71f790eae9f71ba901d08b7f0f6ba3 , build time : Wed, 17 Oct 2018 12:10:59 UTC
  
linux-docs-4.4.161-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
e71b6a9a93f261d0be0868f62898fa997a78803fd37e541231be81ee3ddbddfa , build time : Wed, 17 Oct 2018 12:48:50 UTC
  
linux-4.4.161-1.ph1.x86_64.rpm | size : 19M , sha256 : c1f72042ec52f609d07c4cdf736f71008970747c545343f8a26baa1372e946ec 
, build time : Wed, 17 Oct 2018 12:48:50 UTC
  
linux-esx-docs-4.4.161-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
17cb8e00084d6534347c38a27bf8d088e7ca33800eebab532fcf647f68edd57b , build time : Wed, 17 Oct 2018 12:41:22 UTC
  
linux-drivers-gpu-4.4.161-1.ph1.x86_64.rpm | size : 1.5M , sha256 : 
4418928cd2dce31ce0e1496f4333fde6340ab36223ea1d8ed9108970575c4d11 , build time : Wed, 17 Oct 2018 12:48:50 UTC
  
linux-tools-4.4.161-1.ph1.x86_64.rpm | size : 828K , sha256 : 
56de253a6fd5cd75b6748563089f19506a256aa16d73d6145324e02f23baad8c , build time : Wed, 17 Oct 2018 12:48:50 UTC
  
linux-esx-debuginfo-4.4.161-1.ph1.x86_64.rpm | size : 190M , sha256 : 
9faadb78e969b16aa0ef2606c770c62ad346dfc8fecaa66706a8361d956c6756 , build time : Wed, 17 Oct 2018 12:41:22 UTC
  
linux-esx-devel-4.4.161-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
3dac7dbca8dc2b1618ca275ea88d7abcbb0fef635eefd76e9663072be06ce0db , build time : Wed, 17 Oct 2018 12:41:22 UTC
  
linux-esx-4.4.161-1.ph1.x86_64.rpm | size : 7.6M , sha256 : 
869ed3b81d0e691cbe396576b3eaa676133330cf564f9805f23cdab96c8ee38c , build time : Wed, 17 Oct 2018 12:41:22 UTC
  
linux-oprofile-4.4.161-1.ph1.x86_64.rpm | size : 44K , sha256 : 
0224740b99ee023118c1286dc8257dd0365307814bec4bf30060097f41409a6a , build time : Wed, 17 Oct 2018 12:48:50 UTC
  
linux-esx-debuginfo-4.4.161-1.ph1.x86_64.rpm | size : 190M , sha256 : 
9faadb78e969b16aa0ef2606c770c62ad346dfc8fecaa66706a8361d956c6756 , build time : Wed, 17 Oct 2018 12:41:22 UTC
  
linux-esx-devel-4.4.161-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
3dac7dbca8dc2b1618ca275ea88d7abcbb0fef635eefd76e9663072be06ce0db , build time : Wed, 17 Oct 2018 12:41:22 UTC
  
linux-esx-docs-4.4.161-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
17cb8e00084d6534347c38a27bf8d088e7ca33800eebab532fcf647f68edd57b , build time : Wed, 17 Oct 2018 12:41:22 UTC
  
linux-esx-4.4.161-1.ph1.x86_64.rpm | size : 7.6M , sha256 : 
869ed3b81d0e691cbe396576b3eaa676133330cf564f9805f23cdab96c8ee38c , build time : Wed, 17 Oct 2018 12:41:22 UTC
  
linux-esx-debuginfo-4.4.161-1.ph1.x86_64.rpm | size : 190M , sha256 : 
9faadb78e969b16aa0ef2606c770c62ad346dfc8fecaa66706a8361d956c6756 , build time : Wed, 17 Oct 2018 12:41:22 UTC
  
linux-esx-devel-4.4.161-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
3dac7dbca8dc2b1618ca275ea88d7abcbb0fef635eefd76e9663072be06ce0db , build time : Wed, 17 Oct 2018 12:41:22 UTC
  
linux-esx-docs-4.4.161-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
17cb8e00084d6534347c38a27bf8d088e7ca33800eebab532fcf647f68edd57b , build time : Wed, 17 Oct 2018 12:41:22 UTC
  
linux-esx-4.4.161-1.ph1.x86_64.rpm | size : 7.6M , sha256 : 
869ed3b81d0e691cbe396576b3eaa676133330cf564f9805f23cdab96c8ee38c , build time : Wed, 17 Oct 2018 12:41:22 UTC
