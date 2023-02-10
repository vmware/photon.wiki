



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2022-3.0-0470
  
Type            : Security
  
Severity        : ['Critical', 'Moderate']
  
Issue date      : 2022-10-16
  
Affected Release: 3.0

## Details
  
Updates of ['dbus', 'paramiko', 'influxdb', 'wireshark'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
influxdb - ['[CVE-2022-36640](https://nvd.nist.gov/vuln/detail/CVE-2022-36640)']

### Moderate
  
dbus - ['[CVE-2022-42011](https://nvd.nist.gov/vuln/detail/CVE-2022-42011)', 
'[CVE-2022-42010](https://nvd.nist.gov/vuln/detail/CVE-2022-42010)', 
'[CVE-2022-42012](https://nvd.nist.gov/vuln/detail/CVE-2022-42012)']
  
paramiko - ['[CVE-2022-24302](https://nvd.nist.gov/vuln/detail/CVE-2022-24302)']
  
wireshark - ['[CVE-2022-3190](https://nvd.nist.gov/vuln/detail/CVE-2022-3190)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
dbus-1.13.8-3.ph3.x86_64.rpm | size : 440K , sha256 : 86b85983137cff68912bf056315f4617e7af3035d0e9573147e9e864a5053848 ,
 build time : Sun, 16 Oct 2022 02:19:08 UTC
  
dbus-devel-1.13.8-3.ph3.x86_64.rpm | size : 232K , sha256 : 
fd5df4f19595335e68108b501c753c44ae4fad4fb31bb8a276372cd74864e75e , build time : Sun, 16 Oct 2022 02:19:08 UTC
  
dbus-1.13.8-3.ph3.x86_64.rpm | size : 440K , sha256 : 86b85983137cff68912bf056315f4617e7af3035d0e9573147e9e864a5053848 ,
 build time : Sun, 16 Oct 2022 02:19:08 UTC
  
dbus-devel-1.13.8-3.ph3.x86_64.rpm | size : 232K , sha256 : 
fd5df4f19595335e68108b501c753c44ae4fad4fb31bb8a276372cd74864e75e , build time : Sun, 16 Oct 2022 02:19:08 UTC
  
dbus-1.13.8-3.ph3.x86_64.rpm | size : 440K , sha256 : 86b85983137cff68912bf056315f4617e7af3035d0e9573147e9e864a5053848 ,
 build time : Sun, 16 Oct 2022 02:19:08 UTC
  
dbus-devel-1.13.8-3.ph3.x86_64.rpm | size : 232K , sha256 : 
fd5df4f19595335e68108b501c753c44ae4fad4fb31bb8a276372cd74864e75e , build time : Sun, 16 Oct 2022 02:19:08 UTC
  
paramiko-2.7.2-2.ph3.noarch.rpm | size : 420K , sha256 : 
b55f2f610f97c7caecf8b4051b22ed257617296dc83c06827e3b44a8606b6b3c , build time : Sun, 16 Oct 2022 02:18:31 UTC
  
influxdb-1.8.2-1.ph3.x86_64.rpm | size : 40M , sha256 : eb7ada4aa17fcf53db259fc0ebc8f81d09e65d8f0ca453195871327baf0ca6a6
 , build time : Sun, 16 Oct 2022 02:19:21 UTC
  
wireshark-3.6.8-1.ph3.x86_64.rpm | size : 31M , sha256 : 
04643fdfa206d55c242e0f298209b73b957b8935dab6fc47191102c5f0c62514 , build time : Sun, 16 Oct 2022 02:21:58 UTC
  
wireshark-devel-3.6.8-1.ph3.x86_64.rpm | size : 1.1M , sha256 : 
b66f7fefa8f3662297a676445105e6e1e7dbe6160618700a9f0fcbfa044fe751 , build time : Sun, 16 Oct 2022 02:21:58 UTC
