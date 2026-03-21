



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2026-4.0-0938
  
Type            : Security
  
Severity        : ['Critical', 'Important']
  
Issue date      : 2026-01-06
  
Affected Release: 4.0

## Details
  
Updates of ['gst-plugins-bad', 'python3-urllib3', 'capstone', 'sssd'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
capstone - ['[CVE-2025-68114](https://nvd.nist.gov/vuln/detail/CVE-2025-68114)']

### Important
  
gst-plugins-bad - ['[CVE-2025-3887](https://nvd.nist.gov/vuln/detail/CVE-2025-3887)']
  
python3-urllib3 - ['[CVE-2025-66418](https://nvd.nist.gov/vuln/detail/CVE-2025-66418)']
  
capstone - ['[CVE-2025-67873](https://nvd.nist.gov/vuln/detail/CVE-2025-67873)']
  
sssd - ['[CVE-2025-11561](https://nvd.nist.gov/vuln/detail/CVE-2025-11561)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
gst-plugins-bad-1.25.1-2.ph4.x86_64.rpm | size : 784K , sha256 : 8552849556dcacc7f5c4b2d9f2c61785f20fbefa1f3868a5196cd2a71657fafb , build time : Tue, 06 Jan 2026 21:24:57 UTC
  
gst-plugins-bad-devel-1.25.1-2.ph4.x86_64.rpm | size : 2.5M , sha256 : 2ac5cfeb2120cc3dc692fb046016b611a83c8b7bc561ae51da3fce09924461fd , build time : Tue, 06 Jan 2026 21:24:57 UTC
  
python3-urllib3-1.26.19-3.ph4.noarch.rpm | size : 204K , sha256 : fcf89f8ac266e532ecafa767bfec82f0f74009956eb7a7a6f81eb32dbba56759 , build time : Tue, 06 Jan 2026 21:24:55 UTC
  
capstone-4.0.2-2.ph4.x86_64.rpm | size : 776K , sha256 : 69f5649217c3c407a7a4a5e27f7e38eee3844aefd9727424ba4ec6f1ae141857 , build time : Tue, 06 Jan 2026 21:24:52 UTC
  
capstone-devel-4.0.2-2.ph4.x86_64.rpm | size : 52K , sha256 : baa750a8791321c65fefa3229d1060999d59419a988ba9d063120cd81e6446ad , build time : Tue, 06 Jan 2026 21:24:52 UTC
  
sssd-2.8.2-15.ph4.x86_64.rpm | size : 24K , sha256 : 04724a9de574f0d510eb9615f43744eddf2ba3adaec747e2a388ee4c7a47aed3 , build time : Tue, 06 Jan 2026 21:25:02 UTC
  
sssd-ad-2.8.2-15.ph4.x86_64.rpm | size : 216K , sha256 : f3e5ad23c82300bdad883ca665f85c1fb3b4d910894692e3cb1d49271452b2d0 , build time : Tue, 06 Jan 2026 21:25:02 UTC
  
sssd-client-2.8.2-15.ph4.x86_64.rpm | size : 140K , sha256 : f0b2cf9d1516774a599152e739a4f014aee75d77ced061e5aa671fdc25e0fd7e , build time : Tue, 06 Jan 2026 21:25:02 UTC
  
sssd-common-2.8.2-15.ph4.x86_64.rpm | size : 1.6M , sha256 : f98cb825386d3addd4e1db350e6150e787063b909565eadc885794bd74a3e323 , build time : Tue, 06 Jan 2026 21:25:02 UTC
  
sssd-common-pac-2.8.2-15.ph4.x86_64.rpm | size : 100K , sha256 : 0c7a71edd483e084dbfdbcb632b56373e6b502cb3f043c3811c790a4e3995c0e , build time : Tue, 06 Jan 2026 21:25:02 UTC
  
sssd-dbus-2.8.2-15.ph4.x86_64.rpm | size : 136K , sha256 : 02aecb6b983fbde56e212e1bb4abb3eee49a6b92e82c2bbcc4ed2af5619d1fe7 , build time : Tue, 06 Jan 2026 21:25:02 UTC
  
sssd-idp-2.8.2-15.ph4.x86_64.rpm | size : 20K , sha256 : 61f295284a6fc85d510499650ab1193e1be460134a9f0e35535a8b459b7fe2ea , build time : Tue, 06 Jan 2026 21:25:02 UTC
  
sssd-ipa-2.8.2-15.ph4.x86_64.rpm | size : 280K , sha256 : 3f39caaf70b37f7acf8a091ed01a9909cf8fcfc8205c8e9b548e094ef7acb29c , build time : Tue, 06 Jan 2026 21:25:02 UTC
  
sssd-kcm-2.8.2-15.ph4.x86_64.rpm | size : 156K , sha256 : 55f4599473123ac879974cffe8fd5242119d836fd606628cb3c97438a6c3a5b2 , build time : Tue, 06 Jan 2026 21:25:02 UTC
  
sssd-krb5-2.8.2-15.ph4.x86_64.rpm | size : 68K , sha256 : 5ecc2f1edeb59f0131112672b8bb604288ee5f2a9ed565e7c3c23e1ed83bc7dd , build time : Tue, 06 Jan 2026 21:25:02 UTC
  
sssd-krb5-common-2.8.2-15.ph4.x86_64.rpm | size : 108K , sha256 : d70a4bef743fadce802448e19cd43441b6b8316232b8be4c70c333a57c5cba26 , build time : Tue, 06 Jan 2026 21:25:02 UTC
  
sssd-ldap-2.8.2-15.ph4.x86_64.rpm | size : 156K , sha256 : ec10c9ff88312df8bd4197a34a91bb8dece032e549f8b39b5351a4ffa10f4c20 , build time : Tue, 06 Jan 2026 21:25:02 UTC
  
sssd-nfs_idmap-2.8.2-15.ph4.x86_64.rpm | size : 32K , sha256 : 8fc16be71851f414aae6600dc6fb753cc230302500bb908fea6446f37429b9ad , build time : Tue, 06 Jan 2026 21:25:02 UTC
  
sssd-polkit-rules-2.8.2-15.ph4.x86_64.rpm | size : 12K , sha256 : 04672538255e8b0581a8c79152ee2dce5b7c89603e76648819a61e45fee7fe03 , build time : Tue, 06 Jan 2026 21:25:02 UTC
  
sssd-proxy-2.8.2-15.ph4.x86_64.rpm | size : 64K , sha256 : 0b930def7077b98be81278434f33760ad8b85c52797758ab0ce7978f07334ac6 , build time : Tue, 06 Jan 2026 21:25:02 UTC
  
sssd-tools-2.8.2-15.ph4.x86_64.rpm | size : 156K , sha256 : 783514476f0cc3ee9762b56133a66c481375aeeb8f514f6869d396d15a5ecc66 , build time : Tue, 06 Jan 2026 21:25:02 UTC
  
sssd-winbind_idmap-2.8.2-15.ph4.x86_64.rpm | size : 20K , sha256 : 54fc58eb44ad12396c2a2e46965161c3767c8fbde70ac9d1da76833878c58dfd , build time : Tue, 06 Jan 2026 21:25:02 UTC
