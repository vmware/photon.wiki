



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2022-0469
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2022-02-09
  
Affected Release: 1.0

## Details
  
Updates of ['linux', 'apache-tomcat', 'linux-esx', 'mariadb'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2022-0492](https://nvd.nist.gov/vuln/detail/CVE-2022-0492)']
  
apache-tomcat - ['[CVE-2022-23181](https://nvd.nist.gov/vuln/detail/CVE-2022-23181)']
  
linux-esx - ['[CVE-2022-0492](https://nvd.nist.gov/vuln/detail/CVE-2022-0492)']
  
mariadb - ['[CVE-2021-46667](https://nvd.nist.gov/vuln/detail/CVE-2021-46667)', 
'[CVE-2021-46666](https://nvd.nist.gov/vuln/detail/CVE-2021-46666)']

### Moderate
  
mariadb - ['[CVE-2021-46659](https://nvd.nist.gov/vuln/detail/CVE-2021-46659)', 
'[CVE-2021-46658](https://nvd.nist.gov/vuln/detail/CVE-2021-46658)', 
'[CVE-2021-46657](https://nvd.nist.gov/vuln/detail/CVE-2021-46657)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-esx-devel-4.4.299-3.ph1.x86_64.rpm | size : 11M , sha256 : 
e07439c21055412f762aa65f6bdd0f9a72cdf7b58e07feba62c475c41a619471 , build time : Tue, 15 Feb 2022 03:15:58 UTC
  
linux-4.4.299-3.ph1.x86_64.rpm | size : 18M , sha256 : 7db6200f155477153c0b66a0ccee3b6b7a3c89b2dc23ad0d652a7932fa800d1a 
, build time : Tue, 15 Feb 2022 04:07:47 UTC
  
linux-drivers-gpu-4.4.299-3.ph1.x86_64.rpm | size : 1.4M , sha256 : 
c45e8aec3300d9ea1bdf95f1efdc0f0a16184f8b49829f762609b2b23bb83c2e , build time : Tue, 15 Feb 2022 03:19:27 UTC
  
linux-docs-4.4.299-3.ph1.x86_64.rpm | size : 6.7M , sha256 : 
655f32f1b776b81493f01cafb95fce8868a2b414a37982d191cef2d8ffafaf26 , build time : Tue, 15 Feb 2022 03:19:27 UTC
  
linux-dev-4.4.299-3.ph1.x86_64.rpm | size : 11M , sha256 : 
e44aea58fe4c4aa6274ec6a420867b540cd0c9ea511d287d41fd86530f998dc2 , build time : Tue, 15 Feb 2022 03:19:27 UTC
  
linux-tools-4.4.299-3.ph1.x86_64.rpm | size : 840K , sha256 : 
c8ea6e3583be9c03689a1ccbfeafcecfc4f224c8b16067307d65542bc033aa47 , build time : Tue, 15 Feb 2022 03:19:27 UTC
  
linux-oprofile-4.4.299-3.ph1.x86_64.rpm | size : 52K , sha256 : 
6ae25cd3314fc699fcd5195854b1a1e03b18b8f062ecc0648d06d28a33ba534c , build time : Tue, 15 Feb 2022 03:19:27 UTC
  
linux-esx-docs-4.4.299-3.ph1.x86_64.rpm | size : 6.7M , sha256 : 
b72998871b6dad071bb2747fa716a41baee0083e6e429e354846a1bfaf6ffa1e , build time : Tue, 15 Feb 2022 03:15:58 UTC
  
linux-sound-4.4.299-3.ph1.x86_64.rpm | size : 248K , sha256 : 
1ce2e34815db9da8e6921a702545ce20ed08bbdf2f196a4e06b72fd920d64e3b , build time : Tue, 15 Feb 2022 03:19:27 UTC
  
linux-esx-4.4.299-3.ph1.x86_64.rpm | size : 7.3M , sha256 : 
08e0ff75a121c1458b44f4859ad1b145fcc9925f732aedf5d451919a2c72fe1a , build time : Tue, 15 Feb 2022 04:07:39 UTC
  
apache-tomcat-8.5.72-2.ph1.noarch.rpm | size : 8.3M , sha256 : 
95336e381ed854e93735d81620ed0b68936c9177dd0e59f27026d631942b3cdb , build time : Tue, 15 Feb 2022 02:57:46 UTC
  
linux-esx-docs-4.4.299-3.ph1.x86_64.rpm | size : 6.7M , sha256 : 
b72998871b6dad071bb2747fa716a41baee0083e6e429e354846a1bfaf6ffa1e , build time : Tue, 15 Feb 2022 03:15:58 UTC
  
linux-esx-devel-4.4.299-3.ph1.x86_64.rpm | size : 11M , sha256 : 
e07439c21055412f762aa65f6bdd0f9a72cdf7b58e07feba62c475c41a619471 , build time : Tue, 15 Feb 2022 03:15:58 UTC
  
linux-esx-4.4.299-3.ph1.x86_64.rpm | size : 7.3M , sha256 : 
08e0ff75a121c1458b44f4859ad1b145fcc9925f732aedf5d451919a2c72fe1a , build time : Tue, 15 Feb 2022 04:07:39 UTC
  
mariadb-10.2.42-1.ph1.x86_64.rpm | size : 37M , sha256 : 
6ced30b4753750f92b71f8e67d90b33c514f221d9357af57865f89b3c534d734 , build time : Tue, 15 Feb 2022 03:18:07 UTC
  
mariadb-devel-10.2.42-1.ph1.x86_64.rpm | size : 1.2M , sha256 : 
7a1f932a076a04ace81ecca18155ef6a0d71854e5ff41b4e55a32b9226469d2d , build time : Tue, 15 Feb 2022 03:18:07 UTC
  
mariadb-errmsg-10.2.42-1.ph1.x86_64.rpm | size : 724K , sha256 : 
7244b8eb970d3d2580eb30c355392254d1791d74aac33b06ffbc760cefda2066 , build time : Tue, 15 Feb 2022 03:18:07 UTC
  
mariadb-server-galera-10.2.42-1.ph1.x86_64.rpm | size : 12K , sha256 : 
dc6404504a05ce4d9b64ee97e177f903a2434cb860e37e9093b0aaf84a1671e3 , build time : Tue, 15 Feb 2022 03:18:07 UTC
  
mariadb-server-10.2.42-1.ph1.x86_64.rpm | size : 42M , sha256 : 
e670f97f6eb737ef3d5bd66d8aad146e03df6887f1e6ad59f22235d695f3b960 , build time : Tue, 15 Feb 2022 03:18:07 UTC
  
mariadb-10.2.42-1.ph1.x86_64.rpm | size : 37M , sha256 : 
6ced30b4753750f92b71f8e67d90b33c514f221d9357af57865f89b3c534d734 , build time : Tue, 15 Feb 2022 03:18:07 UTC
  
mariadb-devel-10.2.42-1.ph1.x86_64.rpm | size : 1.2M , sha256 : 
7a1f932a076a04ace81ecca18155ef6a0d71854e5ff41b4e55a32b9226469d2d , build time : Tue, 15 Feb 2022 03:18:07 UTC
  
mariadb-errmsg-10.2.42-1.ph1.x86_64.rpm | size : 724K , sha256 : 
7244b8eb970d3d2580eb30c355392254d1791d74aac33b06ffbc760cefda2066 , build time : Tue, 15 Feb 2022 03:18:07 UTC
  
mariadb-server-galera-10.2.42-1.ph1.x86_64.rpm | size : 12K , sha256 : 
dc6404504a05ce4d9b64ee97e177f903a2434cb860e37e9093b0aaf84a1671e3 , build time : Tue, 15 Feb 2022 03:18:07 UTC
  
mariadb-server-10.2.42-1.ph1.x86_64.rpm | size : 42M , sha256 : 
e670f97f6eb737ef3d5bd66d8aad146e03df6887f1e6ad59f22235d695f3b960 , build time : Tue, 15 Feb 2022 03:18:07 UTC
