



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-4.0-0512
  
Type            : Security
  
Severity        : ['Critical']
  
Issue date      : 2023-11-15
  
Affected Release: 4.0

## Details
  
Updates of ['sssd'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
sssd - ['[CVE-2023-34060](https://nvd.nist.gov/vuln/detail/CVE-2023-34060)']

## Solution
  
Update the affected packages (tdnf update package)   
 
Note for sssd: Though this version of sssd is vulnerability free, updating to this version on an affected system will not mitigate this vulnerability. In order to mitigate the vulnerability on an affected system, please follow [security-advisory-CVE-2023-34060](https://github.com/vmware/photon/wiki/security-advisory-CVE-2023-34060)

## Updated Packages Information
  
sssd-2.8.2-9.ph4.x86_64.rpm | size : 20K , sha256 : 8b4e1d8389b0088b4fed1b6a5a8b2c2a5bd15a7fab99e2953d334f6d031652eb , build time : Tue, 14 Nov 2023 21:36:11 UTC
  
sssd-ad-2.8.2-9.ph4.x86_64.rpm | size : 216K , sha256 : 3051412ecd6e04f4f8f375375782ea4926b311f60e989b32fb39b5a302f7f891 , build time : Tue, 14 Nov 2023 21:36:11 UTC
  
sssd-client-2.8.2-9.ph4.x86_64.rpm | size : 136K , sha256 : 9163dae26d80f242653dfdb8e5c0e1681beceec47f191a687005f3c131df9324 , build time : Tue, 14 Nov 2023 21:36:11 UTC
  
sssd-common-2.8.2-9.ph4.x86_64.rpm | size : 1.6M , sha256 : 82867a4e141896bfdff109a466e93b88f19a1671b7e9f43b2322ee186d7ceaa5 , build time : Tue, 14 Nov 2023 21:36:11 UTC
  
sssd-common-pac-2.8.2-9.ph4.x86_64.rpm | size : 100K , sha256 : a6e95394a6922c896a00a43af4384bbe763c6b0cc7559f526340cd5e83faa2f9 , build time : Tue, 14 Nov 2023 21:36:11 UTC
  
sssd-dbus-2.8.2-9.ph4.x86_64.rpm | size : 136K , sha256 : 2aef4307969fd084ec7a7e0871c8fb88b9c128e78d5c832bc6ee20efdde24338 , build time : Tue, 14 Nov 2023 21:36:11 UTC
  
sssd-idp-2.8.2-9.ph4.x86_64.rpm | size : 20K , sha256 : cd7be25acbcd4f316095a965b1c608c60bca7b205db022967713c485f6e72d7c , build time : Tue, 14 Nov 2023 21:36:11 UTC
  
sssd-ipa-2.8.2-9.ph4.x86_64.rpm | size : 280K , sha256 : 9acc480201b77b394a65f60949b07a0bf332bce0136bd3d72fd1f77ea132be54 , build time : Tue, 14 Nov 2023 21:36:11 UTC
  
sssd-kcm-2.8.2-9.ph4.x86_64.rpm | size : 152K , sha256 : 628aa420f794e758d2d70c93d2d7cdce57163eab53bf32908201a8f2154ef546 , build time : Tue, 14 Nov 2023 21:36:11 UTC
  
sssd-krb5-2.8.2-9.ph4.x86_64.rpm | size : 68K , sha256 : 524513fb67629dacdb957215cac72e67d4d4d7e4bf337f3e6c519e41e0f59aa5 , build time : Tue, 14 Nov 2023 21:36:11 UTC
  
sssd-krb5-common-2.8.2-9.ph4.x86_64.rpm | size : 108K , sha256 : 19006e95addb0f38c9172877ae2e609018620fc6b85365865463eb8a4a492dea , build time : Tue, 14 Nov 2023 21:36:11 UTC
  
sssd-ldap-2.8.2-9.ph4.x86_64.rpm | size : 152K , sha256 : 8defbe74ccdd15ab36bc80d3337310071a68aae89d246d26a2668777d4f438ef , build time : Tue, 14 Nov 2023 21:36:11 UTC
  
sssd-nfs_idmap-2.8.2-9.ph4.x86_64.rpm | size : 32K , sha256 : 22d6baf8cb2c5057075cdc31c007c961075d32b53558833b54d9847a057ea550 , build time : Tue, 14 Nov 2023 21:36:11 UTC
  
sssd-polkit-rules-2.8.2-9.ph4.x86_64.rpm | size : 8.0K , sha256 : 4dc2bc2943bd7eefcd324b43b2d33efeb57ad8bd5b7b68aca930e606df1eafe3 , build time : Tue, 14 Nov 2023 21:36:11 UTC
  
sssd-proxy-2.8.2-9.ph4.x86_64.rpm | size : 64K , sha256 : af47de8adc70c5d618d1328eef0abe9750122e4f6fb459f32dc3a3d215ee691c , build time : Tue, 14 Nov 2023 21:36:11 UTC
  
sssd-tools-2.8.2-9.ph4.x86_64.rpm | size : 152K , sha256 : d86b3469164f597ffcbbdb74d653fc18d6542bdbe334dc100e92d9b921049269 , build time : Tue, 14 Nov 2023 21:36:11 UTC
  
sssd-winbind_idmap-2.8.2-9.ph4.x86_64.rpm | size : 20K , sha256 : 857f832476f41301c512a4b46aafe8f521d240a63265c1671347a8de8249ccae , build time : Tue, 14 Nov 2023 21:36:11 UTC
