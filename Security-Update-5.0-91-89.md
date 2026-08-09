



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-5.0-91-0089
  
Type            : Security
  
Severity        : ['Critical', 'Moderate']
  
Issue date      : 2023-09-07
  
Affected Release: 5.0-91

## Details
  
Updates of ['sqlite', 'libssh', 'openvswitch'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
openvswitch - ['[CVE-2022-4337](https://nvd.nist.gov/vuln/detail/CVE-2022-4337)', '[CVE-2022-4338](https://nvd.nist.gov/vuln/detail/CVE-2022-4338)']

### Moderate
  
sqlite - ['[CVE-2023-36191](https://nvd.nist.gov/vuln/detail/CVE-2023-36191)']
  
libssh - ['[CVE-2023-2283](https://nvd.nist.gov/vuln/detail/CVE-2023-2283)', '[CVE-2023-1667](https://nvd.nist.gov/vuln/detail/CVE-2023-1667)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
sqlite-3.40.1-2.ph5.x86_64.rpm | size : 808K , sha256 : 612f9c001301bf62dab8f0058d19db2d9bc161968c20cd520f0d55f2f082919a , build time : Wed, 06 Sep 2023 23:09:58 UTC
  
sqlite-devel-3.40.1-2.ph5.x86_64.rpm | size : 144K , sha256 : 88d93ace6af7b1e7edde8e2b832e3f83ea0494ecce4da368dfc161fc02eea6b4 , build time : Wed, 06 Sep 2023 23:09:58 UTC
  
sqlite-libs-3.40.1-2.ph5.x86_64.rpm | size : 656K , sha256 : 13ef359a68c41a01dbf70845c6f6fda60dc8526341c21269f9bc39677df8484d , build time : Wed, 06 Sep 2023 23:09:58 UTC
  
libssh-0.10.5-1.ph5.x86_64.rpm | size : 212K , sha256 : 96a58b25e6af6e16a793a708726ba76cfc47d1842aed492a721f4b4b9c4a28f8 , build time : Wed, 06 Sep 2023 23:11:28 UTC
  
libssh-config-0.10.5-1.ph5.noarch.rpm | size : 8.0K , sha256 : 02e775a525bcad7a3e834c9065cab602d642dba35888cdaa46c2872a1e087317 , build time : Wed, 06 Sep 2023 23:11:28 UTC
  
libssh-devel-0.10.5-1.ph5.x86_64.rpm | size : 40K , sha256 : 3de89e221d56388f116e4914a8d2a21bf3297eeb4393c80901c70c874abeac41 , build time : Wed, 06 Sep 2023 23:11:28 UTC
  
openvswitch-3.0.2-2.ph5.x86_64.rpm | size : 2.7M , sha256 : 38369095cb7e956135ccf183695fd3294f79cc12af591f775a28e4d2975760e0 , build time : Wed, 06 Sep 2023 23:11:32 UTC
  
openvswitch-devel-3.0.2-2.ph5.x86_64.rpm | size : 132K , sha256 : b3deb25d7534f7b1cd9fb9827943d284f13b60861395f22e3160f01b9b520af9 , build time : Wed, 06 Sep 2023 23:11:32 UTC
  
openvswitch-devel-static-3.0.2-2.ph5.x86_64.rpm | size : 1.6M , sha256 : 709b562e644d703c5efe13613e5826eeb17490948419ae90e8aae71c40b3f9ac , build time : Wed, 06 Sep 2023 23:11:32 UTC
  
openvswitch-doc-3.0.2-2.ph5.x86_64.rpm | size : 276K , sha256 : a2e8ffd3486faeb66fe8413dcdf74f2fd3cedc334e1e25e43b85ffbf3ba5d882 , build time : Wed, 06 Sep 2023 23:11:32 UTC
