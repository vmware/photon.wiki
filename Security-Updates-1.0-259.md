# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-1.0-0259    
Type : Security   
Severity : {'Moderate', 'Important'}    
Issued on : 2019-12-03   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'linux', 'linux-esx', 'dhcp'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
dhcp - ['[CVE-2018-5732](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-5732)']    
### Moderate    
linux - ['[CVE-2019-11135](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-11135)']   
linux-esx - ['[CVE-2019-11135](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-11135)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-api-headers-4.4.202-1.ph1.noarch.rpm , sha256 : bf2b82cf0c83933f38e93d4c8164317beeeed4cf96e8390b46a75e2e91928222 , size : 1.1M , build_date : Wed, 27 Nov 2019 04:39:34 UTC    
linux-docs-4.4.202-1.ph1.x86_64.rpm , sha256 : f3a4d3b8dbdcf83cdba6bd31ce824fe4b1c3dde687750a307a77b6f747750f02 , size : 6.6M , build_date : Wed, 27 Nov 2019 04:59:58 UTC    
linux-4.4.202-1.ph1.x86_64.rpm , sha256 : 8711e212d556573d0f03487a914da5e0fe81daf3e1063341cb24ed1cb7ae2c5b , size : 19M , build_date : Wed, 27 Nov 2019 04:59:58 UTC    
linux-tools-4.4.202-1.ph1.x86_64.rpm , sha256 : 63c932b061de4173334584df09b9a236f80e997723334a53565b1222a8e6eff5 , size : 829K , build_date : Wed, 27 Nov 2019 04:59:58 UTC    
linux-dev-4.4.202-1.ph1.x86_64.rpm , sha256 : 4aabf653b0416a0b09c4ad484eccfb5df879357a5a04527482d8b973406db61d , size : 10M , build_date : Wed, 27 Nov 2019 04:59:58 UTC    
linux-esx-docs-4.4.202-1.ph1.x86_64.rpm , sha256 : 89bb69d6226de7992fc3e83804577c9bdcdcc00f2cfe9522ef7be796ccd835cf , size : 6.6M , build_date : Wed, 27 Nov 2019 04:56:04 UTC    
linux-esx-debuginfo-4.4.202-1.ph1.x86_64.rpm , sha256 : e1d39f186b16b8a2f7cf57e2c7bdf817d35fac5db8cd885bae955def70f9483a , size : 192M , build_date : Wed, 27 Nov 2019 04:56:04 UTC    
linux-oprofile-4.4.202-1.ph1.x86_64.rpm , sha256 : 9082e72ab72231a9a384540448ffebda5896bc0139828262a9f71479f37604ef , size : 47K , build_date : Wed, 27 Nov 2019 04:59:58 UTC    
linux-esx-devel-4.4.202-1.ph1.x86_64.rpm , sha256 : 728469ff0d1965f3d53a804ce9658ee67c1471366486fb5a13766bb3e8e98e4b , size : 9.8M , build_date : Wed, 27 Nov 2019 04:56:04 UTC    
linux-debuginfo-4.4.202-1.ph1.x86_64.rpm , sha256 : af559cf988fdfde0176b8e798c4813522b53c0c2e314fa5f6e8316b0a5ba0f3d , size : 427M , build_date : Wed, 27 Nov 2019 04:59:58 UTC    
linux-sound-4.4.202-1.ph1.x86_64.rpm , sha256 : ab43f16a97259a7450767a47d0ab57f92e9b15ef68f34e181559c800d2e9ac15 , size : 261K , build_date : Wed, 27 Nov 2019 04:59:58 UTC    
linux-drivers-gpu-4.4.202-1.ph1.x86_64.rpm , sha256 : abcd6f77dc9d5e7e48bc5fee594c064cd3f9a26b7625f5f2b724a86cd2ee15f0 , size : 1.5M , build_date : Wed, 27 Nov 2019 04:59:58 UTC    
linux-esx-4.4.202-1.ph1.x86_64.rpm , sha256 : 34ea2cea8826025e3e2e2e9d1c4f5ade69631fe39651679a9b9ed5605891afd1 , size : 7.7M , build_date : Wed, 27 Nov 2019 04:56:04 UTC    
linux-esx-docs-4.4.202-1.ph1.x86_64.rpm , sha256 : 89bb69d6226de7992fc3e83804577c9bdcdcc00f2cfe9522ef7be796ccd835cf , size : 6.6M , build_date : Wed, 27 Nov 2019 04:56:04 UTC    
linux-esx-debuginfo-4.4.202-1.ph1.x86_64.rpm , sha256 : e1d39f186b16b8a2f7cf57e2c7bdf817d35fac5db8cd885bae955def70f9483a , size : 192M , build_date : Wed, 27 Nov 2019 04:56:04 UTC    
linux-esx-devel-4.4.202-1.ph1.x86_64.rpm , sha256 : 728469ff0d1965f3d53a804ce9658ee67c1471366486fb5a13766bb3e8e98e4b , size : 9.8M , build_date : Wed, 27 Nov 2019 04:56:04 UTC    
linux-esx-4.4.202-1.ph1.x86_64.rpm , sha256 : 34ea2cea8826025e3e2e2e9d1c4f5ade69631fe39651679a9b9ed5605891afd1 , size : 7.7M , build_date : Wed, 27 Nov 2019 04:56:04 UTC    
dhcp-devel-4.3.5-5.ph1.x86_64.rpm , sha256 : 34299971f4cfca82eba3166adf7f6d7ffbe87553d735c01f2cb106be174d9a9c , size : 22K , build_date : Wed, 27 Nov 2019 04:44:51 UTC    
dhcp-client-4.3.5-5.ph1.x86_64.rpm , sha256 : 4bcbdcb939732d9e9d7417393195e3e751b546bf020e15bb04fda92cf23f4747 , size : 904K , build_date : Wed, 27 Nov 2019 04:44:51 UTC    
dhcp-server-4.3.5-5.ph1.x86_64.rpm , sha256 : 915d1ae9954f815a775a5116c2c3638de4d66b136adf9c3454f5bd0896394e5f , size : 2.7M , build_date : Wed, 27 Nov 2019 04:44:51 UTC    
dhcp-libs-4.3.5-5.ph1.x86_64.rpm , sha256 : 238bf162aef9324f6ff772122ee4d5a2f38320c2ece767c62ae6874dae79194e , size : 67K , build_date : Wed, 27 Nov 2019 04:44:51 UTC    
dhcp-debuginfo-4.3.5-5.ph1.x86_64.rpm , sha256 : ca0eddcf6c9544265019cc62e51e1dee7c1128ee4d8b0868982d5d9829d36482 , size : 7.3M , build_date : Wed, 27 Nov 2019 04:44:51 UTC    
