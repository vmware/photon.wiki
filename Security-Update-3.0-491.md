



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2022-3.0-0491
  
Type            : Security
  
Severity        : ['Critical', 'Important']
  
Issue date      : 2022-11-22
  
Affected Release: 3.0

## Details
  
Updates of ['wireshark', 'sysstat', 'libtiff'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
sysstat - ['[CVE-2022-39377](https://nvd.nist.gov/vuln/detail/CVE-2022-39377)']
  
libtiff - ['[CVE-2022-3970](https://nvd.nist.gov/vuln/detail/CVE-2022-3970)']

### Important
  
wireshark - ['[CVE-2022-3725](https://nvd.nist.gov/vuln/detail/CVE-2022-3725)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
wireshark-3.6.9-1.ph3.x86_64.rpm | size : 31M , sha256 : 
53cc2b13557818ded59b4f209128d74ccbd2b62e89d5370bba3d202fd73f7433 , build time : Mon, 21 Nov 2022 20:07:17 UTC
  
wireshark-devel-3.6.9-1.ph3.x86_64.rpm | size : 1.1M , sha256 : 
303ec5f75002a1642663e5bab0914f6f127b84b288710971b8c735eb8338411f , build time : Mon, 21 Nov 2022 20:07:17 UTC
  
sysstat-12.7.1-1.ph3.x86_64.rpm | size : 608K , sha256 : 
cc59bf9a716436e448e2721a258466bb617c43058df09cd2da268adb3b4c78b9 , build time : Mon, 21 Nov 2022 20:05:01 UTC
  
libtiff-4.4.0-7.ph3.x86_64.rpm | size : 472K , sha256 : 9ae3cc5c27554a2e45aa34002aa4d6e331e345dd0d71b46b18027211b23cf0a0
 , build time : Mon, 21 Nov 2022 20:05:27 UTC
  
libtiff-devel-4.4.0-7.ph3.x86_64.rpm | size : 604K , sha256 : 
acbf24ffeb719cfe6393a1ccc35aea8eba5052272652c49e14e5b0b3c3dbac56 , build time : Mon, 21 Nov 2022 20:05:27 UTC
