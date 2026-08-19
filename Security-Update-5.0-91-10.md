



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-5.0-91-0010
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2023-05-23
  
Affected Release: 5.0-91

## Details
  
Updates of ['emacs', 'libtar', 'strongswan', 'libksba', 'containerd', 'apr'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
emacs - ['[CVE-2022-48337](https://nvd.nist.gov/vuln/detail/CVE-2022-48337)']
  
libtar - ['[CVE-2021-33643](https://nvd.nist.gov/vuln/detail/CVE-2021-33643)']
  
strongswan - ['[CVE-2023-26463](https://nvd.nist.gov/vuln/detail/CVE-2023-26463)']
  
libksba - ['[CVE-2022-47629](https://nvd.nist.gov/vuln/detail/CVE-2022-47629)']
  
apr - ['[CVE-2022-24963](https://nvd.nist.gov/vuln/detail/CVE-2022-24963)']

### Important
  
emacs - ['[CVE-2022-45939](https://nvd.nist.gov/vuln/detail/CVE-2022-45939)', '[CVE-2022-48339](https://nvd.nist.gov/vuln/detail/CVE-2022-48339)', '[CVE-2022-48338](https://nvd.nist.gov/vuln/detail/CVE-2022-48338)']
  
libtar - ['[CVE-2021-33645](https://nvd.nist.gov/vuln/detail/CVE-2021-33645)', '[CVE-2021-33646](https://nvd.nist.gov/vuln/detail/CVE-2021-33646)', '[CVE-2021-33644](https://nvd.nist.gov/vuln/detail/CVE-2021-33644)']
  
containerd - ['[CVE-2023-25173](https://nvd.nist.gov/vuln/detail/CVE-2023-25173)']

### Moderate
  
containerd - ['[CVE-2023-25153](https://nvd.nist.gov/vuln/detail/CVE-2023-25153)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
emacs-28.2-2.ph5.x86_64.rpm | size : 37M , sha256 : 1269fd7d97b8f3fed8a587390ba898c4d41846fe180cf6cd93fc1bc99d06a1bb , build time : Tue, 23 May 2023 19:33:12 UTC
  
libtar-1.2.20-7.ph5.x86_64.rpm | size : 32K , sha256 : 548d211ab40c8a94895458cc992c00e7769dcdb814fb1a358014749c9cf0239e , build time : Tue, 23 May 2023 19:33:01 UTC
  
libtar-devel-1.2.20-7.ph5.x86_64.rpm | size : 32K , sha256 : 438a4a4f6c1fe256841e09d7658aa079ec29add313daee17c985048468515571 , build time : Tue, 23 May 2023 19:33:01 UTC
  
strongswan-5.9.8-3.ph5.x86_64.rpm | size : 1.2M , sha256 : d849d8a1ea5d9c60a2b7f692aa92f699fd65d1270ed7cb161a4ff410048f6826 , build time : Tue, 23 May 2023 19:33:12 UTC
  
libksba-1.6.3-1.ph5.x86_64.rpm | size : 120K , sha256 : efbf616f01d4b1ee574d1dafd75fba0abf964db4d2f9c9bd4abb6df7645c4e10 , build time : Tue, 23 May 2023 19:33:01 UTC
  
libksba-devel-1.6.3-1.ph5.x86_64.rpm | size : 44K , sha256 : 200babc00de540e85586cc8b139cc02939a9abadd75218103442bd6907ac50bc , build time : Tue, 23 May 2023 19:33:01 UTC
  
containerd-1.6.21-1.ph5.x86_64.rpm | size : 24M , sha256 : 2d328c2fed75f3bea3c57c5baf6dde151123450a53335bafb396c8bfea3c9c4c , build time : Tue, 23 May 2023 19:33:17 UTC
  
containerd-doc-1.6.21-1.ph5.x86_64.rpm | size : 20K , sha256 : d90deedf5925bdb81bec059411af6ebd10f25c2d72e2d737a5c97cc61c5b7c9d , build time : Tue, 23 May 2023 19:33:17 UTC
  
containerd-extras-1.6.21-1.ph5.x86_64.rpm | size : 12M , sha256 : b934dd1e677c354c483634711265fed783b1c69110ecd8979a08f322596f49a3 , build time : Tue, 23 May 2023 19:33:17 UTC
  
apr-1.7.4-1.ph5.x86_64.rpm | size : 200K , sha256 : e78b887a04675310625eb9dd13d6acd965f5b89054109a984768b8fe9942f754 , build time : Tue, 23 May 2023 19:33:01 UTC
  
apr-devel-1.7.4-1.ph5.x86_64.rpm | size : 208K , sha256 : 46e982da47da9429d6cb4ff38045e45f8c914b0122422ab7e405678f465f7f0d , build time : Tue, 23 May 2023 19:33:01 UTC
  
apr-util-1.6.1-11.ph5.x86_64.rpm | size : 108K , sha256 : 524f094e36a851bffb56dd3703734684e49ba538b72a93f75fe1512cf126f702 , build time : Tue, 23 May 2023 19:35:23 UTC
  
apr-util-devel-1.6.1-11.ph5.x86_64.rpm | size : 152K , sha256 : bc16a8e5990c56e75a9a3d14b96948e363c30e4f58c45a5712a058143f05f3e9 , build time : Tue, 23 May 2023 19:35:23 UTC
  
apr-util-ldap-1.6.1-11.ph5.x86_64.rpm | size : 16K , sha256 : dc61bcbe1968bcea1f76d2630db30cd7135b2d716e47b088c1fd459831b15617 , build time : Tue, 23 May 2023 19:35:23 UTC
  
apr-util-pgsql-1.6.1-11.ph5.x86_64.rpm | size : 24K , sha256 : 3816c7f7a86533f83b730f7088018808aaa392743d734120047090bcc352f038 , build time : Tue, 23 May 2023 19:35:23 UTC
  
apr-util-sqlite-1.6.1-11.ph5.x86_64.rpm | size : 20K , sha256 : 2e3b78996fd7644c774dfcd06cfed39f14a41a04d130aace1b026dd496d278e6 , build time : Tue, 23 May 2023 19:35:23 UTC
