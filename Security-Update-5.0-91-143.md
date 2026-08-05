



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-5.0-91-0143
  
Type            : Security
  
Severity        : ['Critical']
  
Issue date      : 2023-11-15
  
Affected Release: 5.0-91

## Details
  
Updates of ['sssd'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
sssd - ['[CVE-2023-34060](https://nvd.nist.gov/vuln/detail/CVE-2023-34060)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note for sssd: Though this version of sssd is vulnerability free, updating to this version on an affected system will not mitigate this vulnerability. In order to mitigate the vulnerability on an affected system, please follow [security-advisory-CVE-2023-34060](https://github.com/vmware/photon/wiki/security-advisory-CVE-2023-34060)
## Updated Packages Information
  
sssd-2.8.2-9.ph5.x86_64.rpm | size : 20K , sha256 : 2145c9c2f609bafd6ad3559ca258f4c2c070e9163463c18e0a42fd921c98bb7a , build time : Tue, 14 Nov 2023 22:00:01 UTC
  
sssd-ad-2.8.2-9.ph5.x86_64.rpm | size : 216K , sha256 : 525896ea27e7285a1d61b039190b01dddcc1e79a4fd138bcfaf9cb412c9b17d0 , build time : Tue, 14 Nov 2023 22:00:01 UTC
  
sssd-client-2.8.2-9.ph5.x86_64.rpm | size : 140K , sha256 : 46ed5110c277930a72865240bd4d56fda584356e341834c351e78f7f64be308b , build time : Tue, 14 Nov 2023 22:00:01 UTC
  
sssd-common-2.8.2-9.ph5.x86_64.rpm | size : 1.6M , sha256 : 1ca96ce2b18dba270715a1d1c1d6f85a23c82734603eb0d5f6daf453ba92beb6 , build time : Tue, 14 Nov 2023 22:00:01 UTC
  
sssd-common-pac-2.8.2-9.ph5.x86_64.rpm | size : 100K , sha256 : ac62e854888e006f213a784903d48e928a8c11b8c29af8ebab1be609edfb7ca2 , build time : Tue, 14 Nov 2023 22:00:01 UTC
  
sssd-dbus-2.8.2-9.ph5.x86_64.rpm | size : 136K , sha256 : 1b9685f2da53b0ed8a469ee7da68cc292c3732e2f23c544207cb89d430ae0857 , build time : Tue, 14 Nov 2023 22:00:01 UTC
  
sssd-idp-2.8.2-9.ph5.x86_64.rpm | size : 20K , sha256 : fc0b17c2f04f3f9ccb552092c0d46fc8f928584fb04e0f193314c81153725f69 , build time : Tue, 14 Nov 2023 22:00:01 UTC
  
sssd-ipa-2.8.2-9.ph5.x86_64.rpm | size : 280K , sha256 : 5be435b49d25267cc0c730c0c02a28d46d7e2843d277337dc97ddc2f79834c92 , build time : Tue, 14 Nov 2023 22:00:01 UTC
  
sssd-kcm-2.8.2-9.ph5.x86_64.rpm | size : 172K , sha256 : 9dfb80b0a2317746d8448a698f3221f6fe34e9de05f1c34fb28508d25fbb3672 , build time : Tue, 14 Nov 2023 22:00:01 UTC
  
sssd-krb5-2.8.2-9.ph5.x86_64.rpm | size : 68K , sha256 : 2621ec0fb724c26eb32b43638bbd11a2fcad91fe550679cfb4603beae2940694 , build time : Tue, 14 Nov 2023 22:00:01 UTC
  
sssd-krb5-common-2.8.2-9.ph5.x86_64.rpm | size : 108K , sha256 : f7bf1ee8dc999539278bbde88ee1ca1a551565c022c564763d9b322f213d257e , build time : Tue, 14 Nov 2023 22:00:01 UTC
  
sssd-ldap-2.8.2-9.ph5.x86_64.rpm | size : 152K , sha256 : 8a2781a4d778cd457c4117bc40be44bbec5c6da480e3e1a66f19afc5dd31378b , build time : Tue, 14 Nov 2023 22:00:01 UTC
  
sssd-nfs_idmap-2.8.2-9.ph5.x86_64.rpm | size : 32K , sha256 : 4c8a49fbcc0ff51be8353167e7ca61c0f6c985615f77aef2073a15e44c74f168 , build time : Tue, 14 Nov 2023 22:00:01 UTC
  
sssd-polkit-rules-2.8.2-9.ph5.x86_64.rpm | size : 8.0K , sha256 : f3a700ba6c1525805f315af51081d01841e6b5bea7f8ca6e5be642342481bed7 , build time : Tue, 14 Nov 2023 22:00:01 UTC
  
sssd-proxy-2.8.2-9.ph5.x86_64.rpm | size : 64K , sha256 : f9c5f3ec4a21bb70425b833401d79b5539516187ad28d2f92ea6d69db20307aa , build time : Tue, 14 Nov 2023 22:00:01 UTC
  
sssd-tools-2.8.2-9.ph5.x86_64.rpm | size : 156K , sha256 : ec1abf3b27ef59f8de29482734b2b60da525de600a0a2c7a14b58f995f8478d5 , build time : Tue, 14 Nov 2023 22:00:01 UTC
  
sssd-winbind_idmap-2.8.2-9.ph5.x86_64.rpm | size : 20K , sha256 : 41e031b3d0be40d3cfef55d076e641e3a3dc8841dbe2aeb394e171bc25662c37 , build time : Tue, 14 Nov 2023 22:00:01 UTC
