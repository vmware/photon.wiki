



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2026-5.0-91-0726
  
Type            : Security
  
Severity        : ['Critical', 'Important']
  
Issue date      : 2026-01-05
  
Affected Release: 5.0-91

## Details
  
Updates of ['python3-urllib3', 'sssd', 'net-snmp'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
net-snmp - ['[CVE-2025-68615](https://nvd.nist.gov/vuln/detail/CVE-2025-68615)']

### Important
  
python3-urllib3 - ['[CVE-2025-66418](https://nvd.nist.gov/vuln/detail/CVE-2025-66418)']
  
sssd - ['[CVE-2025-11561](https://nvd.nist.gov/vuln/detail/CVE-2025-11561)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
python3-urllib3-1.26.19-4.ph5.noarch.rpm | size : 264K , sha256 : 58da8b909639b0fd25012be81afd592ed4930ba6f0b8c525a1404993160d8d65 , build time : Mon, 05 Jan 2026 07:52:40 UTC
  
sssd-2.8.2-16.ph5.x86_64.rpm | size : 24K , sha256 : 54bc8a6cd23628359a22abb464cc5b3945da701c1e216b41f0f0e006fb8298e6 , build time : Mon, 05 Jan 2026 07:52:50 UTC
  
sssd-ad-2.8.2-16.ph5.x86_64.rpm | size : 220K , sha256 : df6362328528c20120cafc721796838c4bac8548501153b7370336013e2c932d , build time : Mon, 05 Jan 2026 07:52:50 UTC
  
sssd-client-2.8.2-16.ph5.x86_64.rpm | size : 144K , sha256 : 563b7115a486693e60beb5d9aeb7c4e042a18fb4cb972825ca6a995e7a1971d5 , build time : Mon, 05 Jan 2026 07:52:50 UTC
  
sssd-common-2.8.2-16.ph5.x86_64.rpm | size : 1.6M , sha256 : f1389a15fd39f4ae9a68604ba97a52dfeaeced87ddf78b036f5c036faeb515ed , build time : Mon, 05 Jan 2026 07:52:50 UTC
  
sssd-common-pac-2.8.2-16.ph5.x86_64.rpm | size : 104K , sha256 : b01c295cfc2dee97862f3a4bc3efd8e16517ceef548818e5b071f8a914b443dc , build time : Mon, 05 Jan 2026 07:52:50 UTC
  
sssd-dbus-2.8.2-16.ph5.x86_64.rpm | size : 140K , sha256 : 875cd14b0d09c7452b1cc644ef5d8769bd5cbe1bc257646fc9dcdd44ed03d262 , build time : Mon, 05 Jan 2026 07:52:50 UTC
  
sssd-debuginfo-2.8.2-16.ph5.x86_64.rpm | size : 5.8M , sha256 : 156b2b168b3382d61a59a10a5a4373910c747dc25c7623ac8e2d80ff6e422ca8 , build time : Mon, 05 Jan 2026 07:52:50 UTC
  
sssd-idp-2.8.2-16.ph5.x86_64.rpm | size : 20K , sha256 : b5b46d8cdafd22f1f6e6a39c40b82aa502478b735247ae4532e8d0f371d97710 , build time : Mon, 05 Jan 2026 07:52:50 UTC
  
sssd-ipa-2.8.2-16.ph5.x86_64.rpm | size : 284K , sha256 : 68aaa845d99dd8185d922f8256a019bd35e8fbfa2fc5621277d7df95053d125e , build time : Mon, 05 Jan 2026 07:52:50 UTC
  
sssd-kcm-2.8.2-16.ph5.x86_64.rpm | size : 172K , sha256 : ced644b4a9365f2f679f05631ee3d17dd87c8dc9cffc1e76cf1a446358e418e5 , build time : Mon, 05 Jan 2026 07:52:50 UTC
  
sssd-krb5-2.8.2-16.ph5.x86_64.rpm | size : 68K , sha256 : 2aa35b816df9203eecd9577a02585d944d9b69f4f5bbe0651450277f42f79dc1 , build time : Mon, 05 Jan 2026 07:52:50 UTC
  
sssd-krb5-common-2.8.2-16.ph5.x86_64.rpm | size : 108K , sha256 : d64636a8522ce99058426a96d874b5b3b8f5a0446eb8efdc11deee313880ed18 , build time : Mon, 05 Jan 2026 07:52:50 UTC
  
sssd-ldap-2.8.2-16.ph5.x86_64.rpm | size : 156K , sha256 : 69c07b594a066f1041ce5a18f4f74c94b340415573e3b5cd254fa819ae038524 , build time : Mon, 05 Jan 2026 07:52:50 UTC
  
sssd-nfs_idmap-2.8.2-16.ph5.x86_64.rpm | size : 36K , sha256 : 9276e8ce8ec02d2f3f2792680a8ef2fd50f59f83636927b11919acbbc43c33d9 , build time : Mon, 05 Jan 2026 07:52:50 UTC
  
sssd-polkit-rules-2.8.2-16.ph5.x86_64.rpm | size : 12K , sha256 : 643454ed38e06d0caefd1d6789006fa41304fe5136b613f88334ac570505a6f3 , build time : Mon, 05 Jan 2026 07:52:50 UTC
  
sssd-proxy-2.8.2-16.ph5.x86_64.rpm | size : 64K , sha256 : 3e56b8f172d9fb9513a97187286028cc556d773c386c16264dcde21e218c85c3 , build time : Mon, 05 Jan 2026 07:52:50 UTC
  
sssd-tools-2.8.2-16.ph5.x86_64.rpm | size : 156K , sha256 : 5b4f801859728a6e6c84ab5ff4730d284775dbf8366f1ac1dfb6a63e0e8901b8 , build time : Mon, 05 Jan 2026 07:52:50 UTC
  
sssd-winbind_idmap-2.8.2-16.ph5.x86_64.rpm | size : 24K , sha256 : a7c46ad089205b8f0f3e570de7be95de928845599736e679d5be41b5c0edd16f , build time : Mon, 05 Jan 2026 07:52:50 UTC
  
net-snmp-5.9.5.2-1.ph5.x86_64.rpm | size : 2.2M , sha256 : dcee770a946da42c312e1ec6d4c5a4c58439048f1b29491f172ffa7edd2b72ab , build time : Mon, 05 Jan 2026 07:52:39 UTC
  
net-snmp-debuginfo-5.9.5.2-1.ph5.x86_64.rpm | size : 3.7M , sha256 : 1f45f91e91c82e5fac9b7ff3efd4982ee74dfc6f1a24ff413e505f9c1f8c384b , build time : Mon, 05 Jan 2026 07:52:39 UTC
  
net-snmp-devel-5.9.5.2-1.ph5.x86_64.rpm | size : 656K , sha256 : e0e18d4ac898eebf2be32e0574e2c7b0b5ec8b024c7c3fb6fae33af06d3c13db , build time : Mon, 05 Jan 2026 07:52:39 UTC
  
net-snmp-perl-5.9.5.2-1.ph5.x86_64.rpm | size : 128K , sha256 : 3c83b7d95c1bb462e34f61bd5cdda1e53ae179d6a311a368171b97a251fec166 , build time : Mon, 05 Jan 2026 07:52:39 UTC
