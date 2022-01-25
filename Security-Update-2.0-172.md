



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2019-0172
  
Type            : Security
  
Severity        : ['Important', 'Moderate', 'Low']
  
Issue date      : 2019-08-14
  
Affected Release: 2.0

## Details
  
Updates of ['mysql', 'patch', 'ansible', 'redis', 'nss', 'systemd'] packages of Photon OS have been released.
## Affected Packages

### Important
  
patch - ['[CVE-2018-20969](https://nvd.nist.gov/vuln/detail/CVE-2018-20969)', 
'[CVE-2019-13638](https://nvd.nist.gov/vuln/detail/CVE-2019-13638)']
  
redis - ['[CVE-2019-10192](https://nvd.nist.gov/vuln/detail/CVE-2019-10192)']
  
systemd - ['[CVE-2019-3843](https://nvd.nist.gov/vuln/detail/CVE-2019-3843)', 
'[CVE-2019-3844](https://nvd.nist.gov/vuln/detail/CVE-2019-3844)']

### Moderate
  
mysql - ['[CVE-2019-2805](https://nvd.nist.gov/vuln/detail/CVE-2019-2805)', 
'[CVE-2019-2739](https://nvd.nist.gov/vuln/detail/CVE-2019-2739)', 
'[CVE-2019-2741](https://nvd.nist.gov/vuln/detail/CVE-2019-2741)', 
'[CVE-2019-2797](https://nvd.nist.gov/vuln/detail/CVE-2019-2797)', 
'[CVE-2019-2796](https://nvd.nist.gov/vuln/detail/CVE-2019-2796)', 
'[CVE-2019-2737](https://nvd.nist.gov/vuln/detail/CVE-2019-2737)', 
'[CVE-2019-2740](https://nvd.nist.gov/vuln/detail/CVE-2019-2740)', 
'[CVE-2019-2795](https://nvd.nist.gov/vuln/detail/CVE-2019-2795)', 
'[CVE-2019-2819](https://nvd.nist.gov/vuln/detail/CVE-2019-2819)']
  
patch - ['[CVE-2016-10713](https://nvd.nist.gov/vuln/detail/CVE-2016-10713)', 
'[CVE-2019-13636](https://nvd.nist.gov/vuln/detail/CVE-2019-13636)']
  
ansible - ['[CVE-2019-10156](https://nvd.nist.gov/vuln/detail/CVE-2019-10156)']
  
nss - ['[CVE-2018-12384](https://nvd.nist.gov/vuln/detail/CVE-2018-12384)', 
'[CVE-2018-12404](https://nvd.nist.gov/vuln/detail/CVE-2018-12404)']

### Low
  
mysql - ['[CVE-2019-2791](https://nvd.nist.gov/vuln/detail/CVE-2019-2791)', 
'[CVE-2019-2738](https://nvd.nist.gov/vuln/detail/CVE-2019-2738)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['systemd'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
mysql-debuginfo-5.7.27-1.ph2.x86_64.rpm | size : 3.0M , sha256 : 
29d3edaed86ee30fd1694f0a8a9969f08d1786a594057989688cf9ef30c5a70f , build time : Tue, 13 Aug 2019 22:01:50 UTC
  
mysql-5.7.27-1.ph2.x86_64.rpm | size : 51M , sha256 : 988625eab9fc7a1c7a3d907cbc085b0c6bbaaf783d9822af444a55a8bf046111 ,
 build time : Tue, 13 Aug 2019 22:01:50 UTC
  
mysql-devel-5.7.27-1.ph2.x86_64.rpm | size : 1.9M , sha256 : 
431d6aaf423930d76390e49b2ed1fceb05f5f2525fcd66a4ddc2290abc3d5365 , build time : Tue, 13 Aug 2019 22:01:50 UTC
  
mysql-debuginfo-5.7.27-1.ph2.x86_64.rpm | size : 3.0M , sha256 : 
29d3edaed86ee30fd1694f0a8a9969f08d1786a594057989688cf9ef30c5a70f , build time : Tue, 13 Aug 2019 22:01:50 UTC
  
mysql-5.7.27-1.ph2.x86_64.rpm | size : 51M , sha256 : 988625eab9fc7a1c7a3d907cbc085b0c6bbaaf783d9822af444a55a8bf046111 ,
 build time : Tue, 13 Aug 2019 22:01:50 UTC
  
mysql-devel-5.7.27-1.ph2.x86_64.rpm | size : 1.9M , sha256 : 
431d6aaf423930d76390e49b2ed1fceb05f5f2525fcd66a4ddc2290abc3d5365 , build time : Tue, 13 Aug 2019 22:01:50 UTC
  
patch-2.7.5-8.ph2.x86_64.rpm | size : 104K , sha256 : 1ee7c1d88c7cd2e718fbe5570b1773a56090cbce51208e0d28b4f767fd49cdc5 ,
 build time : Tue, 13 Aug 2019 21:37:01 UTC
  
patch-debuginfo-2.7.5-8.ph2.x86_64.rpm | size : 424K , sha256 : 
fe285c7cfe5d21471112b1836ffe9276fce4379269a5ff82e686bcdcad8cf877 , build time : Tue, 13 Aug 2019 21:37:01 UTC
  
patch-2.7.5-8.ph2.x86_64.rpm | size : 104K , sha256 : 1ee7c1d88c7cd2e718fbe5570b1773a56090cbce51208e0d28b4f767fd49cdc5 ,
 build time : Tue, 13 Aug 2019 21:37:01 UTC
  
patch-debuginfo-2.7.5-8.ph2.x86_64.rpm | size : 424K , sha256 : 
fe285c7cfe5d21471112b1836ffe9276fce4379269a5ff82e686bcdcad8cf877 , build time : Tue, 13 Aug 2019 21:37:01 UTC
  
ansible-2.7.9-2.ph2.noarch.rpm | size : 15M , sha256 : 1c4ea175b3a4a7c82715c53ad137ff0d4ff699660dcf010b8473d15f1cd3b7ce 
, build time : Tue, 13 Aug 2019 21:55:14 UTC
  
redis-4.0.10-2.ph2.x86_64.rpm | size : 2.5M , sha256 : 23f953055b132822bb8c27ec40945d3e16e49454a804b6d8031bb7c2e4dde1a9 
, build time : Tue, 13 Aug 2019 21:57:52 UTC
  
redis-debuginfo-4.0.10-2.ph2.x86_64.rpm | size : 6.8M , sha256 : 
2662983742dd5eca0e4ed4090fd8095a5f59db1ddd81019fe17202df9fa17134 , build time : Tue, 13 Aug 2019 21:57:52 UTC
  
nss-debuginfo-3.44-2.ph2.x86_64.rpm | size : 212K , sha256 : 
d51deffba37b2452b97a875c659723115e4ade0d8410255755395a9e59698512 , build time : Tue, 13 Aug 2019 21:42:12 UTC
  
nss-3.44-2.ph2.x86_64.rpm | size : 920K , sha256 : ddd0d2feacea0baec393b08775df55b7e9d286a408100f5cad5fb7007be36304 , 
build time : Tue, 13 Aug 2019 21:42:12 UTC
  
nss-devel-3.44-2.ph2.x86_64.rpm | size : 460K , sha256 : 
b435955ee47c525321bc3fca44ea2a449d50a5dc91a40c3c38f0c1c96f9fc237 , build time : Tue, 13 Aug 2019 21:42:12 UTC
  
nss-libs-3.44-2.ph2.x86_64.rpm | size : 908K , sha256 : b4b2eda21129436c7170be77f01d4724b41633ff5a82f2cda27ca24bcc210bb5
 , build time : Tue, 13 Aug 2019 21:42:12 UTC
  
systemd-lang-233-22.ph2.x86_64.rpm | size : 80K , sha256 : 
8f96d8e8eefe043a342ddb2294e45eea0436552a0939094cb2ea1f99cb051b49 , build time : Tue, 13 Aug 2019 21:55:46 UTC
  
systemd-233-22.ph2.x86_64.rpm | size : 6.0M , sha256 : a53f9c0ac9386ae9747553db42ec2454d28e0484501433cf03586aa27a0130c8 
, build time : Tue, 13 Aug 2019 21:55:46 UTC
  
systemd-devel-233-22.ph2.x86_64.rpm | size : 252K , sha256 : 
61134205d599705c0f5a4a777ae21f19d5cfe0b4a0b05119ec7887e25ed5789a , build time : Tue, 13 Aug 2019 21:55:46 UTC
  
systemd-debuginfo-233-22.ph2.x86_64.rpm | size : 23M , sha256 : 
4cf5bd02686864ef462e7c7da948a809e8dfa7fb87a7710693a596e87c63d1f7 , build time : Tue, 13 Aug 2019 21:55:46 UTC
