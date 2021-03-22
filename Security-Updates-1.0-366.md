# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2021-1.0-0366    
Type : Security   
Severity : ['Important', 'Moderate']    
Issued on : 2021-03-03   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'openssl', 'linux-esx', 'openldap', 'openvswitch', 'linux'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
openssl - ['[CVE-2021-23840](https://nvd.nist.gov/vuln/detail/CVE-2021-23840)', '[CVE-2021-23839](https://nvd.nist.gov/vuln/detail/CVE-2021-23839)']    
linux-esx - ['[CVE-2021-26930](https://nvd.nist.gov/vuln/detail/CVE-2021-26930)']    
openldap - ['[CVE-2020-36223](https://nvd.nist.gov/vuln/detail/CVE-2020-36223)', '[CVE-2020-36222](https://nvd.nist.gov/vuln/detail/CVE-2020-36222)', '[CVE-2020-36230](https://nvd.nist.gov/vuln/detail/CVE-2020-36230)', '[CVE-2020-36228](https://nvd.nist.gov/vuln/detail/CVE-2020-36228)', '[CVE-2020-36229](https://nvd.nist.gov/vuln/detail/CVE-2020-36229)', '[CVE-2020-36221](https://nvd.nist.gov/vuln/detail/CVE-2020-36221)', '[CVE-2020-36226](https://nvd.nist.gov/vuln/detail/CVE-2020-36226)', '[CVE-2020-36224](https://nvd.nist.gov/vuln/detail/CVE-2020-36224)', '[CVE-2020-36225](https://nvd.nist.gov/vuln/detail/CVE-2020-36225)', '[CVE-2020-36227](https://nvd.nist.gov/vuln/detail/CVE-2020-36227)']    
openvswitch - ['[CVE-2020-35498](https://nvd.nist.gov/vuln/detail/CVE-2020-35498)']    
linux - ['[CVE-2021-26930](https://nvd.nist.gov/vuln/detail/CVE-2021-26930)']    
### Moderate    
openssl - ['[CVE-2021-23841](https://nvd.nist.gov/vuln/detail/CVE-2021-23841)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux-esx', 'linux'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-api-headers-4.4.258-1.ph1.noarch.rpm , sha256 : 40af917c2bb52da398cc2c9ef8b71938bcaa63aae7ec308d23a5386d815bd96d , size : 1.1M , build_date : Wed, 03 Mar 2021 02:54:22 UTC    
linux-4.4.258-1.ph1.x86_64.rpm , sha256 : ed3c599d13e0df900ba85efe7e1fb030cc0b6029c1e4b19173be09efaa46a77d , size : 19M , build_date : Wed, 03 Mar 2021 04:03:57 UTC    
linux-dev-4.4.258-1.ph1.x86_64.rpm , sha256 : c5b4f58401d55834767425db2c842d3ca2e71c5ecaa667e98bba6cc10a1a7a5f , size : 10M , build_date : Wed, 03 Mar 2021 03:25:06 UTC    
linux-docs-4.4.258-1.ph1.x86_64.rpm , sha256 : 6481f6a47a4769774069e8db1ee26aed00942da6c861ea7526c3308089d35cff , size : 6.7M , build_date : Wed, 03 Mar 2021 03:25:06 UTC    
linux-drivers-gpu-4.4.258-1.ph1.x86_64.rpm , sha256 : 9fc34d68b7d842a8fe76d593132ced5ac7850059007a5c1c69bdd9f64bf811f1 , size : 1.5M , build_date : Wed, 03 Mar 2021 03:25:06 UTC    
linux-esx-4.4.258-1.ph1.x86_64.rpm , sha256 : b0f2d1dc2c4c66d03563eac31486282bfc4637e2ba7d624a1ccf9b6b8f349854 , size : 7.7M , build_date : Wed, 03 Mar 2021 04:03:41 UTC    
linux-esx-devel-4.4.258-1.ph1.x86_64.rpm , sha256 : 7e5c4716b5381319eeac3ce033f5649c347203f1986039ab1426b0de0169871a , size : 9.8M , build_date : Wed, 03 Mar 2021 03:16:26 UTC    
linux-esx-docs-4.4.258-1.ph1.x86_64.rpm , sha256 : 9ec948e8c647f8c59b0928658ed700841adcc749544ccb7aff35b61e3bfc1e99 , size : 6.7M , build_date : Wed, 03 Mar 2021 03:16:26 UTC    
linux-oprofile-4.4.258-1.ph1.x86_64.rpm , sha256 : 5fef98f64605a20f6b558f7a6c01898e08524a0176ca2afb38e4d36a4b902805 , size : 51K , build_date : Wed, 03 Mar 2021 03:25:06 UTC    
linux-sound-4.4.258-1.ph1.x86_64.rpm , sha256 : 3baea82013d2e5d60da6434435d5029d1ca8c526973d7f50904659706f3699fb , size : 266K , build_date : Wed, 03 Mar 2021 03:25:06 UTC    
linux-tools-4.4.258-1.ph1.x86_64.rpm , sha256 : 39068f05171899c328cb42daf988130f8e82ce9d90d45ac2976ab1bb1ae4b581 , size : 834K , build_date : Wed, 03 Mar 2021 03:25:06 UTC    
openldap-2.4.57-1.ph1.x86_64.rpm , sha256 : b4b38d2c9fa075d6c0a90a6c3b94dc728fe0893ee027479b64bff690fa953dbc , size : 870K , build_date : Wed, 03 Mar 2021 03:05:09 UTC    
openssl-1.0.2y-1.ph1.x86_64.rpm , sha256 : 149e70d128056829ddc083bb0e5b994e328bb1b03125dbe33e641696a6e77ebd , size : 3.2M , build_date : Wed, 03 Mar 2021 02:59:24 UTC    
openssl-c_rehash-1.0.2y-1.ph1.x86_64.rpm , sha256 : a5ebd9b4fb32789a6adc5fe97963fce7e002578d0ef4cd4cb51a846ff08c63d7 , size : 12K , build_date : Wed, 03 Mar 2021 02:59:24 UTC    
openssl-devel-1.0.2y-1.ph1.x86_64.rpm , sha256 : 0f76edac5920821fd0e94f05910e01ec4a91eeb287d96d1bf5763009e3d1edcc , size : 3.2M , build_date : Wed, 03 Mar 2021 02:59:24 UTC    
openssl-perl-1.0.2y-1.ph1.x86_64.rpm , sha256 : 023ec966f4d0be9b8aedb69ae9ad53f342998de2f47c436010aacfaf42fd02cc , size : 15K , build_date : Wed, 03 Mar 2021 02:59:24 UTC    
openvswitch-2.6.1-7.ph1.x86_64.rpm , sha256 : bdb461daa2d892a1082dbf2004d298830626ced5a807983cb9f21cd55ff268c7 , size : 539K , build_date : Wed, 03 Mar 2021 03:03:07 UTC    
openvswitch-devel-2.6.1-7.ph1.x86_64.rpm , sha256 : 02e83ca2bfe7511371342716abcdce9eda608636bb67ed1b70ff55f5397cfe4b , size : 3.1M , build_date : Wed, 03 Mar 2021 03:03:07 UTC    
openvswitch-doc-2.6.1-7.ph1.x86_64.rpm , sha256 : 41699627d1f1c4954015198fda8bcd512a5cbc5390bd90ca5356a7b1ea092e7e , size : 301K , build_date : Wed, 03 Mar 2021 03:03:07 UTC    
