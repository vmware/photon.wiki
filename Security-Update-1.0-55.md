



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2017-0055
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2017-07-25
  
Affected Release: 1.0

## Details
  
Updates of ['pycrypto', 'linux', 'linux-esx', 'sqlite-autoconf'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
linux - ['[CVE-2017-18017](https://nvd.nist.gov/vuln/detail/CVE-2017-18017)']
  
linux-esx - ['[CVE-2017-18017](https://nvd.nist.gov/vuln/detail/CVE-2017-18017)']

### Important
  
pycrypto - ['[CVE-2013-7459](https://nvd.nist.gov/vuln/detail/CVE-2013-7459)']
  
linux - ['[CVE-2017-11176](https://nvd.nist.gov/vuln/detail/CVE-2017-11176)']
  
linux-esx - ['[CVE-2017-11176](https://nvd.nist.gov/vuln/detail/CVE-2017-11176)', 
'[CVE-2017-7482](https://nvd.nist.gov/vuln/detail/CVE-2017-7482)']
  
sqlite-autoconf - ['[CVE-2017-10989](https://nvd.nist.gov/vuln/detail/CVE-2017-10989)']

### Moderate
  
linux - ['[CVE-2017-12146](https://nvd.nist.gov/vuln/detail/CVE-2017-12146)']
  
linux-esx - ['[CVE-2017-12146](https://nvd.nist.gov/vuln/detail/CVE-2017-12146)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
pycrypto-2.6.1-2.ph1.x86_64.rpm | size : 664K , sha256 : 
4db7d1c1cbe144c30a08e426b1bbde39de02a80f6ab15bb14cf6ef32d349d5b6 , build time : Tue, 18 Jul 2017 20:51:35 UTC
  
pycrypto-debuginfo-2.6.1-2.ph1.x86_64.rpm | size : 36K , sha256 : 
20c3113d9c91264ff76c7eef1025a7ff5757f9e22e28ac1a63045162cf0c069f , build time : Tue, 18 Jul 2017 20:51:35 UTC
  
linux-4.4.77-1.ph1.x86_64.rpm | size : 18M , sha256 : 26819ed44d309236dd238e3a629edf551a0038ed28e2853178b1799ed619ad89 ,
 build time : Tue, 18 Jul 2017 21:20:48 UTC
  
linux-docs-4.4.77-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
e86c9f0b947cfa7bcf2570afd8ca4cc2757b4aec3cba9ecd0a4b112d3f372b20 , build time : Tue, 18 Jul 2017 21:20:48 UTC
  
linux-drivers-gpu-4.4.77-1.ph1.x86_64.rpm | size : 1.4M , sha256 : 
f43a56dfe08cfd7282448cda0e38d0836b18f1a4e3828fe797c46b25ebaf4d64 , build time : Tue, 18 Jul 2017 21:20:48 UTC
  
linux-esx-devel-4.4.77-1.ph1.x86_64.rpm | size : 9.7M , sha256 : 
43ee9fbf8b4544ca259273f0ae0dbfb8338ed87db758602b27bb90fb16914408 , build time : Tue, 18 Jul 2017 21:13:55 UTC
  
linux-oprofile-4.4.77-1.ph1.x86_64.rpm | size : 32K , sha256 : 
10a9213e73037e52f3b05303c96f3a2d35945a559240138186f0b238e04e295a , build time : Tue, 18 Jul 2017 21:20:48 UTC
  
linux-esx-4.4.77-1.ph1.x86_64.rpm | size : 7.1M , sha256 : 
71878c63c1946975677fbe008a6eb49a4e2431ffa17493b577706bec680c25ae , build time : Tue, 18 Jul 2017 21:13:55 UTC
  
linux-esx-debuginfo-4.4.77-1.ph1.x86_64.rpm | size : 155M , sha256 : 
8da183e50afa3ea13224f16104881e9d017917efe3e79d07f184fd54f38c679b , build time : Tue, 18 Jul 2017 21:13:55 UTC
  
linux-tools-4.4.77-1.ph1.x86_64.rpm | size : 728K , sha256 : 
3c54c472f4a671b357d37befc6b51e2007b9fb26a6dbcd0fb974d15b21043d29 , build time : Tue, 18 Jul 2017 21:20:48 UTC
  
linux-debuginfo-4.4.77-1.ph1.x86_64.rpm | size : 345M , sha256 : 
404461bbda7e2bdcdc7f27b29a141210f4b494838cdfaca2c5ac92055190b624 , build time : Tue, 18 Jul 2017 21:20:48 UTC
  
linux-esx-docs-4.4.77-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
bf06f9fd4740ab7a8cab1698c7c2390b1bea6fa6a1ff5afe913d721456df61b1 , build time : Tue, 18 Jul 2017 21:13:55 UTC
  
linux-dev-4.4.77-1.ph1.x86_64.rpm | size : 9.9M , sha256 : 
4ca2afcd0178dc74889f2aea679772c1544b3b7824d064ab441b0c35a01eed86 , build time : Tue, 18 Jul 2017 21:20:48 UTC
  
linux-sound-4.4.77-1.ph1.x86_64.rpm | size : 228K , sha256 : 
6c9afe0b06b9e0b82e7a9133b6aab8703a5df96aef49a65b8c627f019c1968fb , build time : Tue, 18 Jul 2017 21:20:48 UTC
  
linux-4.4.77-1.ph1.x86_64.rpm | size : 18M , sha256 : 26819ed44d309236dd238e3a629edf551a0038ed28e2853178b1799ed619ad89 ,
 build time : Tue, 18 Jul 2017 21:20:48 UTC
  
linux-docs-4.4.77-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
e86c9f0b947cfa7bcf2570afd8ca4cc2757b4aec3cba9ecd0a4b112d3f372b20 , build time : Tue, 18 Jul 2017 21:20:48 UTC
  
linux-drivers-gpu-4.4.77-1.ph1.x86_64.rpm | size : 1.4M , sha256 : 
f43a56dfe08cfd7282448cda0e38d0836b18f1a4e3828fe797c46b25ebaf4d64 , build time : Tue, 18 Jul 2017 21:20:48 UTC
  
linux-esx-devel-4.4.77-1.ph1.x86_64.rpm | size : 9.7M , sha256 : 
43ee9fbf8b4544ca259273f0ae0dbfb8338ed87db758602b27bb90fb16914408 , build time : Tue, 18 Jul 2017 21:13:55 UTC
  
linux-oprofile-4.4.77-1.ph1.x86_64.rpm | size : 32K , sha256 : 
10a9213e73037e52f3b05303c96f3a2d35945a559240138186f0b238e04e295a , build time : Tue, 18 Jul 2017 21:20:48 UTC
  
linux-esx-4.4.77-1.ph1.x86_64.rpm | size : 7.1M , sha256 : 
71878c63c1946975677fbe008a6eb49a4e2431ffa17493b577706bec680c25ae , build time : Tue, 18 Jul 2017 21:13:55 UTC
  
linux-esx-debuginfo-4.4.77-1.ph1.x86_64.rpm | size : 155M , sha256 : 
8da183e50afa3ea13224f16104881e9d017917efe3e79d07f184fd54f38c679b , build time : Tue, 18 Jul 2017 21:13:55 UTC
  
linux-tools-4.4.77-1.ph1.x86_64.rpm | size : 728K , sha256 : 
3c54c472f4a671b357d37befc6b51e2007b9fb26a6dbcd0fb974d15b21043d29 , build time : Tue, 18 Jul 2017 21:20:48 UTC
  
linux-debuginfo-4.4.77-1.ph1.x86_64.rpm | size : 345M , sha256 : 
404461bbda7e2bdcdc7f27b29a141210f4b494838cdfaca2c5ac92055190b624 , build time : Tue, 18 Jul 2017 21:20:48 UTC
  
linux-esx-docs-4.4.77-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
bf06f9fd4740ab7a8cab1698c7c2390b1bea6fa6a1ff5afe913d721456df61b1 , build time : Tue, 18 Jul 2017 21:13:55 UTC
  
linux-dev-4.4.77-1.ph1.x86_64.rpm | size : 9.9M , sha256 : 
4ca2afcd0178dc74889f2aea679772c1544b3b7824d064ab441b0c35a01eed86 , build time : Tue, 18 Jul 2017 21:20:48 UTC
  
linux-sound-4.4.77-1.ph1.x86_64.rpm | size : 228K , sha256 : 
6c9afe0b06b9e0b82e7a9133b6aab8703a5df96aef49a65b8c627f019c1968fb , build time : Tue, 18 Jul 2017 21:20:48 UTC
  
linux-4.4.77-1.ph1.x86_64.rpm | size : 18M , sha256 : 26819ed44d309236dd238e3a629edf551a0038ed28e2853178b1799ed619ad89 ,
 build time : Tue, 18 Jul 2017 21:20:48 UTC
  
linux-docs-4.4.77-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
e86c9f0b947cfa7bcf2570afd8ca4cc2757b4aec3cba9ecd0a4b112d3f372b20 , build time : Tue, 18 Jul 2017 21:20:48 UTC
  
linux-drivers-gpu-4.4.77-1.ph1.x86_64.rpm | size : 1.4M , sha256 : 
f43a56dfe08cfd7282448cda0e38d0836b18f1a4e3828fe797c46b25ebaf4d64 , build time : Tue, 18 Jul 2017 21:20:48 UTC
  
linux-esx-devel-4.4.77-1.ph1.x86_64.rpm | size : 9.7M , sha256 : 
43ee9fbf8b4544ca259273f0ae0dbfb8338ed87db758602b27bb90fb16914408 , build time : Tue, 18 Jul 2017 21:13:55 UTC
  
linux-oprofile-4.4.77-1.ph1.x86_64.rpm | size : 32K , sha256 : 
10a9213e73037e52f3b05303c96f3a2d35945a559240138186f0b238e04e295a , build time : Tue, 18 Jul 2017 21:20:48 UTC
  
linux-esx-4.4.77-1.ph1.x86_64.rpm | size : 7.1M , sha256 : 
71878c63c1946975677fbe008a6eb49a4e2431ffa17493b577706bec680c25ae , build time : Tue, 18 Jul 2017 21:13:55 UTC
  
linux-esx-debuginfo-4.4.77-1.ph1.x86_64.rpm | size : 155M , sha256 : 
8da183e50afa3ea13224f16104881e9d017917efe3e79d07f184fd54f38c679b , build time : Tue, 18 Jul 2017 21:13:55 UTC
  
linux-tools-4.4.77-1.ph1.x86_64.rpm | size : 728K , sha256 : 
3c54c472f4a671b357d37befc6b51e2007b9fb26a6dbcd0fb974d15b21043d29 , build time : Tue, 18 Jul 2017 21:20:48 UTC
  
linux-debuginfo-4.4.77-1.ph1.x86_64.rpm | size : 345M , sha256 : 
404461bbda7e2bdcdc7f27b29a141210f4b494838cdfaca2c5ac92055190b624 , build time : Tue, 18 Jul 2017 21:20:48 UTC
  
linux-esx-docs-4.4.77-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
bf06f9fd4740ab7a8cab1698c7c2390b1bea6fa6a1ff5afe913d721456df61b1 , build time : Tue, 18 Jul 2017 21:13:55 UTC
  
linux-dev-4.4.77-1.ph1.x86_64.rpm | size : 9.9M , sha256 : 
4ca2afcd0178dc74889f2aea679772c1544b3b7824d064ab441b0c35a01eed86 , build time : Tue, 18 Jul 2017 21:20:48 UTC
  
linux-sound-4.4.77-1.ph1.x86_64.rpm | size : 228K , sha256 : 
6c9afe0b06b9e0b82e7a9133b6aab8703a5df96aef49a65b8c627f019c1968fb , build time : Tue, 18 Jul 2017 21:20:48 UTC
  
linux-esx-devel-4.4.77-1.ph1.x86_64.rpm | size : 9.7M , sha256 : 
43ee9fbf8b4544ca259273f0ae0dbfb8338ed87db758602b27bb90fb16914408 , build time : Tue, 18 Jul 2017 21:13:55 UTC
  
linux-esx-debuginfo-4.4.77-1.ph1.x86_64.rpm | size : 155M , sha256 : 
8da183e50afa3ea13224f16104881e9d017917efe3e79d07f184fd54f38c679b , build time : Tue, 18 Jul 2017 21:13:55 UTC
  
linux-esx-docs-4.4.77-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
bf06f9fd4740ab7a8cab1698c7c2390b1bea6fa6a1ff5afe913d721456df61b1 , build time : Tue, 18 Jul 2017 21:13:55 UTC
  
linux-esx-4.4.77-1.ph1.x86_64.rpm | size : 7.1M , sha256 : 
71878c63c1946975677fbe008a6eb49a4e2431ffa17493b577706bec680c25ae , build time : Tue, 18 Jul 2017 21:13:55 UTC
  
linux-esx-devel-4.4.77-1.ph1.x86_64.rpm | size : 9.7M , sha256 : 
43ee9fbf8b4544ca259273f0ae0dbfb8338ed87db758602b27bb90fb16914408 , build time : Tue, 18 Jul 2017 21:13:55 UTC
  
linux-esx-debuginfo-4.4.77-1.ph1.x86_64.rpm | size : 155M , sha256 : 
8da183e50afa3ea13224f16104881e9d017917efe3e79d07f184fd54f38c679b , build time : Tue, 18 Jul 2017 21:13:55 UTC
  
linux-esx-docs-4.4.77-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
bf06f9fd4740ab7a8cab1698c7c2390b1bea6fa6a1ff5afe913d721456df61b1 , build time : Tue, 18 Jul 2017 21:13:55 UTC
  
linux-esx-4.4.77-1.ph1.x86_64.rpm | size : 7.1M , sha256 : 
71878c63c1946975677fbe008a6eb49a4e2431ffa17493b577706bec680c25ae , build time : Tue, 18 Jul 2017 21:13:55 UTC
  
linux-esx-devel-4.4.77-1.ph1.x86_64.rpm | size : 9.7M , sha256 : 
43ee9fbf8b4544ca259273f0ae0dbfb8338ed87db758602b27bb90fb16914408 , build time : Tue, 18 Jul 2017 21:13:55 UTC
  
linux-esx-debuginfo-4.4.77-1.ph1.x86_64.rpm | size : 155M , sha256 : 
8da183e50afa3ea13224f16104881e9d017917efe3e79d07f184fd54f38c679b , build time : Tue, 18 Jul 2017 21:13:55 UTC
  
linux-esx-docs-4.4.77-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
bf06f9fd4740ab7a8cab1698c7c2390b1bea6fa6a1ff5afe913d721456df61b1 , build time : Tue, 18 Jul 2017 21:13:55 UTC
  
linux-esx-4.4.77-1.ph1.x86_64.rpm | size : 7.1M , sha256 : 
71878c63c1946975677fbe008a6eb49a4e2431ffa17493b577706bec680c25ae , build time : Tue, 18 Jul 2017 21:13:55 UTC
  
sqlite-autoconf-debuginfo-3.18.0-2.ph1.x86_64.rpm | size : 4.2M , sha256 : 
3a77920a70f4344863e5573829f8b66ecd005b022ccac2a8b5543fee94834822 , build time : Tue, 18 Jul 2017 20:49:05 UTC
  
sqlite-autoconf-3.18.0-2.ph1.x86_64.rpm | size : 1.1M , sha256 : 
e2611182e6c798c2c876e0eec89a4d76aa258e6a6b1ef2c6f6e2ef3d7c2f204d , build time : Tue, 18 Jul 2017 20:49:05 UTC
