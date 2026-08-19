



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-5.0-91-0057
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate', 'Low']
  
Issue date      : 2023-07-26
  
Affected Release: 5.0-91

## Details
  
Updates of ['libvirt', 'unzip', 'openssl', 'openssh'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
openssh - ['[CVE-2023-38408](https://nvd.nist.gov/vuln/detail/CVE-2023-38408)']

### Important
  
unzip - ['[CVE-2014-8139](https://nvd.nist.gov/vuln/detail/CVE-2014-8139)', '[CVE-2018-1000035](https://nvd.nist.gov/vuln/detail/CVE-2018-1000035)']

### Moderate
  
libvirt - ['[CVE-2023-3750](https://nvd.nist.gov/vuln/detail/CVE-2023-3750)']
  
openssl - ['[CVE-2023-3446](https://nvd.nist.gov/vuln/detail/CVE-2023-3446)']

### Low
  
unzip - ['[CVE-2021-4217](https://nvd.nist.gov/vuln/detail/CVE-2021-4217)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
libvirt-9.3.0-2.ph5.x86_64.rpm | size : 2.8M , sha256 : 450cf883ada5c40a318a86b69d0de443322c05adcb5d4de40be06894433ccdde , build time : Wed, 26 Jul 2023 00:02:32 UTC
  
libvirt-devel-9.3.0-2.ph5.x86_64.rpm | size : 76K , sha256 : 5e26944ba5d0505ffa0b88e0d311399fcb39271a1a89d0983fbbccc8b1c7ce66 , build time : Wed, 26 Jul 2023 00:02:32 UTC
  
libvirt-docs-9.3.0-2.ph5.x86_64.rpm | size : 3.3M , sha256 : 6bad80fcd4fe70876045143b5098cc64b39b7ff6f636f932941b4802996babf5 , build time : Wed, 26 Jul 2023 00:02:32 UTC
  
unzip-6.0-16.ph5.x86_64.rpm | size : 104K , sha256 : f633cc146cf7dd4d01fbe37e529e0a05f33bcbcd49f6e2c54e08b1d8c94f08e7 , build time : Wed, 26 Jul 2023 00:02:19 UTC
  
openssl-3.0.9-3.ph5.x86_64.rpm | size : 344K , sha256 : f7eb6e48c5303ef5cc213fa2c2673efab9912a0bbc322511f2395f3f180faa32 , build time : Tue, 25 Jul 2023 23:58:48 UTC
  
openssl-c_rehash-3.0.9-3.ph5.x86_64.rpm | size : 16K , sha256 : 8ad4560a5cf0ca9b1f277d21860ff80fb706c458dcb8dae18dad752b46a3ed7d , build time : Tue, 25 Jul 2023 23:58:48 UTC
  
openssl-devel-3.0.9-3.ph5.x86_64.rpm | size : 4.8M , sha256 : ffb38e23479bc4908f2cf68ee403673d87191ac2345d6d036ea7b3b56e2867ff , build time : Tue, 25 Jul 2023 23:58:48 UTC
  
openssl-docs-3.0.9-3.ph5.x86_64.rpm | size : 2.0M , sha256 : e0a94f60b6e0a3c0063e5b8ec9ff60a10b20dce4bb7813244aeea444c322f40b , build time : Tue, 25 Jul 2023 23:58:48 UTC
  
openssl-libs-3.0.9-3.ph5.x86_64.rpm | size : 1.9M , sha256 : dbb8d4c6cc8e4655adf98f50a1487b9c293a041b4895aeabc40b323955fa437a , build time : Tue, 25 Jul 2023 23:58:48 UTC
  
openssl-perl-3.0.9-3.ph5.x86_64.rpm | size : 20K , sha256 : 46c8e986617f3f2ba57c656499711d0721b67e54513d80f80acd40101ce8e0b9 , build time : Tue, 25 Jul 2023 23:58:48 UTC
  
openssh-9.3p2-1.ph5.x86_64.rpm | size : 12K , sha256 : 1c04ee7c53e8180de53e87abbf4a3184abdae13c2b15f551737ce9bd18382d83 , build time : Wed, 26 Jul 2023 00:02:28 UTC
  
openssh-clients-9.3p2-1.ph5.x86_64.rpm | size : 928K , sha256 : 3c6f6111f195a76c37a40486f60bc88b039c57af3c367bf17b18ce01a12b2f72 , build time : Wed, 26 Jul 2023 00:02:28 UTC
  
openssh-server-9.3p2-1.ph5.x86_64.rpm | size : 496K , sha256 : 1bd3c2944a5869d0041ec61b11571d96d4052bc5cb486fb3bdacf7de63a16658 , build time : Wed, 26 Jul 2023 00:02:28 UTC
