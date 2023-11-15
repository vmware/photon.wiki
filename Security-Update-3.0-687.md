



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-3.0-0687
  
Type            : Security
  
Severity        : ['Critical']
  
Issue date      : 2023-11-15
  
Affected Release: 3.0

## Details
  
Updates of ['sssd'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
sssd - ['[CVE-2023-34060](https://nvd.nist.gov/vuln/detail/CVE-2023-34060)']

## Solution
  
Update the affected packages (tdnf update package)    

Note for ssd: Though this version of sssd is vulnerability free, updating to this version on an affected system will not mitigate this vulnerability. In order to mitigate the vulnerability on an affected system, please follow [security-advisory-CVE-2023-34060](https://github.com/vmware/photon/wiki/security-advisory-CVE-2023-34060)

## Updated Packages Information
  
sssd-2.8.1-11.ph3.x86_64.rpm | size : 24K , sha256 : 57b8fe86d40dfcf582b15b08f3abea72ff5543355a1ad315bf3f4898a3f070cc , build time : Tue, 14 Nov 2023 17:31:19 UTC
  
sssd-ad-2.8.1-11.ph3.x86_64.rpm | size : 232K , sha256 : cee079ef4afed41627f914acb84c9d8d5fe59d9fb2710cfb702b6ae9a37d4297 , build time : Tue, 14 Nov 2023 17:31:19 UTC
  
sssd-client-2.8.1-11.ph3.x86_64.rpm | size : 164K , sha256 : d921dd457174b2e2b53e713b68549348884e31526a5af77d4ca46c89d1ed4a49 , build time : Tue, 14 Nov 2023 17:31:19 UTC
  
sssd-common-2.8.1-11.ph3.x86_64.rpm | size : 2.3M , sha256 : fae414681bd5151253d4abe55c28988b8a04d3a7998269045a43397843cdb024 , build time : Tue, 14 Nov 2023 17:31:19 UTC
  
sssd-common-pac-2.8.1-11.ph3.x86_64.rpm | size : 108K , sha256 : 4743b6ae006df54d4fb74abdbb05076284e1b127e1b5cf0580803484e1ebfeb4 , build time : Tue, 14 Nov 2023 17:31:19 UTC
  
sssd-dbus-2.8.1-11.ph3.x86_64.rpm | size : 148K , sha256 : 36b95cd3485b073be7899840dd7f498096654d1b9b0b882d085ea8fbd16173ef , build time : Tue, 14 Nov 2023 17:31:19 UTC
  
sssd-idp-2.8.1-11.ph3.x86_64.rpm | size : 20K , sha256 : bc0f48c5775f624d2edde94f48f5ef352e65f577fa53093e8d60a746f6fcecbe , build time : Tue, 14 Nov 2023 17:31:19 UTC
  
sssd-ipa-2.8.1-11.ph3.x86_64.rpm | size : 280K , sha256 : 8beab378cc2ed8dd33865819517c0367bc72ae13e38d149e2f1a676b1d1db845 , build time : Tue, 14 Nov 2023 17:31:19 UTC
  
sssd-kcm-2.8.1-11.ph3.x86_64.rpm | size : 168K , sha256 : 9d6397a4af5b28e8cddd69db7fa98add8fbfe9a25b474cb6c2f752040db6790b , build time : Tue, 14 Nov 2023 17:31:19 UTC
  
sssd-krb5-2.8.1-11.ph3.x86_64.rpm | size : 68K , sha256 : 993a543d1feb91a38a0fe713ddd89e250917f1f2ae2a80a2d2e6d87163ccc9ec , build time : Tue, 14 Nov 2023 17:31:19 UTC
  
sssd-krb5-common-2.8.1-11.ph3.x86_64.rpm | size : 140K , sha256 : 57051e275c3d2243694344721145b5afeb30c0b6e5b4c916e0413d38c6e2d67c , build time : Tue, 14 Nov 2023 17:31:19 UTC
  
sssd-ldap-2.8.1-11.ph3.x86_64.rpm | size : 156K , sha256 : 1324b72fbba326215a38065857cb0cea54230c3a2caeaf1212cd1b7704a9089c , build time : Tue, 14 Nov 2023 17:31:19 UTC
  
sssd-nfs_idmap-2.8.1-11.ph3.x86_64.rpm | size : 32K , sha256 : e3a13eaae010960d9fd62f4b1b693c1702fc905dbead1661d52aba3fe93ef4d8 , build time : Tue, 14 Nov 2023 17:31:19 UTC
  
sssd-polkit-rules-2.8.1-11.ph3.x86_64.rpm | size : 12K , sha256 : 73475e00b30b2f5ba94d2701d8bc1d6f6efb80d6b0e15dd0ffa839f42cc3fc9d , build time : Tue, 14 Nov 2023 17:31:19 UTC
  
sssd-proxy-2.8.1-11.ph3.x86_64.rpm | size : 68K , sha256 : 6016e658365d9539cc26ffd065014a415476e50c082b5e33891e96ed66dae950 , build time : Tue, 14 Nov 2023 17:31:19 UTC
  
sssd-tools-2.8.1-11.ph3.x86_64.rpm | size : 180K , sha256 : 4de66a0ba73f20d41c63282cdb80a8c5afc5cba5bf3d8049e40febd3fbd30b91 , build time : Tue, 14 Nov 2023 17:31:19 UTC
  
sssd-winbind_idmap-2.8.1-11.ph3.x86_64.rpm | size : 20K , sha256 : 60824b89582ec2924ea6e0acc2cd3ed7d54ce6d34c8d24bbe7454d9dc986ddd4 , build time : Tue, 14 Nov 2023 17:31:19 UTC
