



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2019-0184
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2019-10-23
  
Affected Release: 2.0

## Details
  
Updates of ['e2fsprogs', 'sysstat', 'rsyslog', 'kubernetes', 'sqlite'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
rsyslog - ['[CVE-2019-17042](https://nvd.nist.gov/vuln/detail/CVE-2019-17042)', 
'[CVE-2019-17041](https://nvd.nist.gov/vuln/detail/CVE-2019-17041)']

### Important
  
kubernetes - ['[CVE-2019-11253](https://nvd.nist.gov/vuln/detail/CVE-2019-11253)']

### Moderate
  
e2fsprogs - ['[CVE-2019-5094](https://nvd.nist.gov/vuln/detail/CVE-2019-5094)']
  
sysstat - ['[CVE-2019-16167](https://nvd.nist.gov/vuln/detail/CVE-2019-16167)']
  
sqlite - ['[CVE-2019-16168](https://nvd.nist.gov/vuln/detail/CVE-2019-16168)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
e2fsprogs-devel-1.43.4-3.ph2.x86_64.rpm | size : 260K , sha256 : 
b4556b529e3e62d0f9794da83f258de915f20b596e1939e2843216758ff45786 , build time : Wed, 23 Oct 2019 05:17:06 UTC
  
e2fsprogs-debuginfo-1.43.4-3.ph2.x86_64.rpm | size : 112K , sha256 : 
6c3533cd327ad41e61fb578516b402169c80cb6d59ecec344987ac5b42d811f9 , build time : Wed, 23 Oct 2019 05:17:06 UTC
  
e2fsprogs-1.43.4-3.ph2.x86_64.rpm | size : 764K , sha256 : 
b13274bdcc372787590585a8bfd0d25dddbc338bd1f588cbb7b1d509c7ce9551 , build time : Wed, 23 Oct 2019 05:17:06 UTC
  
e2fsprogs-lang-1.43.4-3.ph2.x86_64.rpm | size : 908K , sha256 : 
ac7e0286ed7454ebe2bae4ca2bb7eeed4a93258604b514ca8c796c99c19a0027 , build time : Wed, 23 Oct 2019 05:17:06 UTC
  
e2fsprogs-libs-1.43.4-3.ph2.x86_64.rpm | size : 28K , sha256 : 
11a1803c43ebb8fe1e0d8c702598bd2095bd89b9f7a41d668fc35587435a6391 , build time : Wed, 23 Oct 2019 05:17:06 UTC
  
sysstat-debuginfo-12.1.6-1.ph2.x86_64.rpm | size : 928K , sha256 : 
d7bbf04f505ebb0b6115663020d1dff509631583ac0f4c28eb67ac4c3a44b4b1 , build time : Wed, 23 Oct 2019 05:22:36 UTC
  
sysstat-12.1.6-1.ph2.x86_64.rpm | size : 552K , sha256 : 
e5eeb8676e2e343d81230d43e5a2a5cb6c97ac83fe199dcbef1d0a88bb6d3e0f , build time : Wed, 23 Oct 2019 05:22:36 UTC
  
rsyslog-debuginfo-8.1910.0-1.ph2.x86_64.rpm | size : 2.6M , sha256 : 
eb602dafbde63e354ac402dce290e2562e7e4683128e504ea748a528cbf0631c , build time : Wed, 23 Oct 2019 05:24:02 UTC
  
rsyslog-8.1910.0-1.ph2.x86_64.rpm | size : 580K , sha256 : 
9c8cd5586676e895c5de4c60a0ea6e3221ed71a93d3d68aa52de331abc78d909 , build time : Wed, 23 Oct 2019 05:24:02 UTC
  
kubernetes-1.14.6-2.ph2.x86_64.rpm | size : 184M , sha256 : 
e735d9e3ef435f9295c76d7311b7703754d8031c8637e2bedb1f6893cf3f6210 , build time : Wed, 23 Oct 2019 05:26:15 UTC
  
kubernetes-dns-debuginfo-1.14.6-2.ph2.x86_64.rpm | size : 7.9M , sha256 : 
830ba6f3d35c54912ebdbb8f30ebbd0be5abe62ef6366f48033ff0bc717bd3f0 , build time : Fri, 17 Nov 2017 01:19:17 UTC
  
kubernetes-kubeadm-1.14.6-2.ph2.x86_64.rpm | size : 11M , sha256 : 
5b1be7225be9bd0f02c19738c7d5ff66d0c6c6212f790b025c4fab7e6c68996c , build time : Wed, 23 Oct 2019 05:26:15 UTC
  
kubernetes-kubectl-extras-1.14.6-2.ph2.x86_64.rpm | size : 36M , sha256 : 
fcf3dcb013ab063a15eaabead9e342c1edb857b524a9a152cd156e2aeeff9714 , build time : Wed, 23 Oct 2019 05:26:15 UTC
  
kubernetes-pause-1.14.6-2.ph2.x86_64.rpm | size : 284K , sha256 : 
da35f7374e37976c6b272d26487cc300e3b2c3b834dc1e2fcd4b2d0fbaa385a3 , build time : Wed, 23 Oct 2019 05:26:15 UTC
  
kubernetes-dns-1.14.6-2.ph2.x86_64.rpm | size : 25M , sha256 : 
546e64306ef3a4f8b3b487d1d4c89120baac0f37f0efb052d769e27f705d463f , build time : Fri, 17 Nov 2017 01:19:17 UTC
  
sqlite-libs-3.27.2-5.ph2.x86_64.rpm | size : 604K , sha256 : 
61b1e753a87d964502f3d9469293111ba92704877ddc739a584c77f7cb047a39 , build time : Wed, 23 Oct 2019 05:11:42 UTC
  
sqlite-devel-3.27.2-5.ph2.x86_64.rpm | size : 156K , sha256 : 
bb58b2e25981cce9e9583e73f1a4bb47221df9b2d6053bf8dae4d33f4a65299a , build time : Wed, 23 Oct 2019 05:11:42 UTC
  
sqlite-debuginfo-3.27.2-5.ph2.x86_64.rpm | size : 5.1M , sha256 : 
caf379e3baefd344aec1bd2d2988e63461e1366e01e948e8ad2a038eca35bc2f , build time : Wed, 23 Oct 2019 05:11:42 UTC
  
sqlite-3.27.2-5.ph2.x86_64.rpm | size : 712K , sha256 : 081f8d5b039866e942d8f99aaa4288014402b8eff0482083f60f6e2cf6eae35f
 , build time : Wed, 23 Oct 2019 05:11:42 UTC
