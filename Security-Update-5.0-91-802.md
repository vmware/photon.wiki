



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2026-5.0-91-0802
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate', 'Low']
  
Issue date      : 2026-04-04
  
Affected Release: 5.0-91

## Details
  
Updates of ['rubygem-activesupport', 'python3-requests', 'nghttp2', 'sqlite', 'libpng', 'glibc', 'python3-pyOpenSSL', 'python3', 'python3-Pygments', 'etcd', 'strongswan'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
python3-pyOpenSSL - ['[CVE-2026-27459](https://nvd.nist.gov/vuln/detail/CVE-2026-27459)']

### Important
  
rubygem-activesupport - ['[CVE-2026-33176](https://nvd.nist.gov/vuln/detail/CVE-2026-33176)']
  
nghttp2 - ['[CVE-2026-27135](https://nvd.nist.gov/vuln/detail/CVE-2026-27135)']
  
sqlite - ['[CVE-2025-70873](https://nvd.nist.gov/vuln/detail/CVE-2025-70873)']
  
libpng - ['[CVE-2026-33636](https://nvd.nist.gov/vuln/detail/CVE-2026-33636)', '[CVE-2026-33416](https://nvd.nist.gov/vuln/detail/CVE-2026-33416)']
  
glibc - ['[CVE-2026-4437](https://nvd.nist.gov/vuln/detail/CVE-2026-4437)']
  
python3 - ['[CVE-2026-3479](https://nvd.nist.gov/vuln/detail/CVE-2026-3479)']
  
etcd - ['[BDSA-2026-5111](https://nvd.nist.gov/vuln/detail/BDSA-2026-5111)', '[CVE-2026-33413](https://nvd.nist.gov/vuln/detail/CVE-2026-33413)']
  
strongswan - ['[CVE-2026-25075](https://nvd.nist.gov/vuln/detail/CVE-2026-25075)']

### Moderate
  
rubygem-activesupport - ['[CVE-2026-33169](https://nvd.nist.gov/vuln/detail/CVE-2026-33169)', '[CVE-2026-33170](https://nvd.nist.gov/vuln/detail/CVE-2026-33170)']
  
python3-requests - ['[CVE-2026-25645](https://nvd.nist.gov/vuln/detail/CVE-2026-25645)']
  
libpng - ['[CVE-2021-4214](https://nvd.nist.gov/vuln/detail/CVE-2021-4214)', '[CVE-2026-3713](https://nvd.nist.gov/vuln/detail/CVE-2026-3713)']
  
glibc - ['[CVE-2026-4438](https://nvd.nist.gov/vuln/detail/CVE-2026-4438)']
  
etcd - ['[CVE-2026-33343](https://nvd.nist.gov/vuln/detail/CVE-2026-33343)', '[BDSA-2026-5109](https://nvd.nist.gov/vuln/detail/BDSA-2026-5109)']

### Low
  
python3 - ['[CVE-2026-4519](https://nvd.nist.gov/vuln/detail/CVE-2026-4519)']
  
python3-Pygments - ['[CVE-2026-4539](https://nvd.nist.gov/vuln/detail/CVE-2026-4539)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['glibc'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
rubygem-activesupport-7.0.8.7-2.ph5.x86_64.rpm | size : 444K , sha256 : 1dd523870c77ae91717652f5819901d49f84a182607036b73a55dc4412580d9c , build time : Sat, 04 Apr 2026 01:03:32 UTC
  
python3-requests-2.28.1-8.2.ph5.noarch.rpm | size : 132K , sha256 : 6a36e34ab9b100131cda8aa7cdcb04bee5a5736a02f23c371de6e5cf628e92eb , build time : Sat, 04 Apr 2026 01:21:56 UTC
  
nghttp2-1.57.0-5.ph5.x86_64.rpm | size : 136K , sha256 : 8c5e2532b0233c7175be143d9e2949a22956bebe30117e830e8af92d65feb675 , build time : Sat, 04 Apr 2026 01:25:47 UTC
  
nghttp2-devel-1.57.0-5.ph5.x86_64.rpm | size : 44K , sha256 : 1b17cac1ecac9f646aa37cfc4648bdf9f64775602a77490ed4b0f70414f93c52 , build time : Sat, 04 Apr 2026 01:25:47 UTC
  
sqlite-3.43.2-6.ph5.x86_64.rpm | size : 740K , sha256 : d8f777fb356796eb020a3def733fc7df0eb1135b9dd4c5fd9f38c263f74e3a05 , build time : Sat, 04 Apr 2026 00:54:48 UTC
  
sqlite-devel-3.43.2-6.ph5.x86_64.rpm | size : 148K , sha256 : 0d4c54eb312410e3924dbeabbf3f294d8cf9b0eea694ad20ae891f7124f1b7e8 , build time : Sat, 04 Apr 2026 00:54:48 UTC
  
sqlite-libs-3.43.2-6.ph5.x86_64.rpm | size : 568K , sha256 : c10f581f1fa20ce6a5b5e636ca2d5bc01e9ca672247891775d2728275954857c , build time : Sat, 04 Apr 2026 00:54:48 UTC
  
libpng-1.6.56-1.ph5.x86_64.rpm | size : 140K , sha256 : 9fedaea5c058ef15c1d14e814ccb00dcb103bdb4d901f527c91cb7ebd415e321 , build time : Sat, 04 Apr 2026 01:01:48 UTC
  
libpng-devel-1.6.56-1.ph5.x86_64.rpm | size : 240K , sha256 : 08ece89bbf05396d800de1f3b9ad4f40451b8cd2574f1ff72ae14cecb9f89805 , build time : Sat, 04 Apr 2026 01:01:48 UTC
  
glibc-2.36-23.ph5.x86_64.rpm | size : 1.9M , sha256 : bb6ffdcdbab7515ca8c22bfa2ce4f982ecde74722b491eeaf604f2a2a105451e , build time : Sat, 04 Apr 2026 00:50:05 UTC
  
glibc-devel-2.36-23.ph5.x86_64.rpm | size : 2.0M , sha256 : ba791ac6d70902bb834276eb2013597500d3fd27e269040d2df1ceb8bc00d909 , build time : Sat, 04 Apr 2026 00:50:05 UTC
  
glibc-i18n-2.36-23.ph5.x86_64.rpm | size : 3.3M , sha256 : 87f43817d739e180903dbb5f139335657afd351949ef667fdff48263cd3f3047 , build time : Sat, 04 Apr 2026 00:50:05 UTC
  
glibc-iconv-2.36-23.ph5.x86_64.rpm | size : 1.6M , sha256 : 3106f635af6e466446e6825e148e95d28a7d3459cb92d59f6a40635a59f1d124 , build time : Sat, 04 Apr 2026 00:50:05 UTC
  
glibc-lang-2.36-23.ph5.x86_64.rpm | size : 708K , sha256 : f824d8d408d2a348482920f8befee08afe8d7b0645b75ae8888c0be39db78d35 , build time : Sat, 04 Apr 2026 00:50:05 UTC
  
glibc-libs-2.36-23.ph5.x86_64.rpm | size : 1.6M , sha256 : f5546d221d1c7beda6a92c5f27cf86a15132dc8387f8de0f9f49207c8d144f60 , build time : Sat, 04 Apr 2026 00:50:05 UTC
  
glibc-nscd-2.36-23.ph5.x86_64.rpm | size : 84K , sha256 : 82e67ed4a38b8d71e4d991682f4370eae30a7ce9d6bbc7d7a4dc7468b0ff7dc2 , build time : Sat, 04 Apr 2026 00:50:05 UTC
  
glibc-tools-2.36-23.ph5.x86_64.rpm | size : 344K , sha256 : 3b1f89f311734de609ee31def3921aa7dda277e31a36bd4ea1b3252355c78017 , build time : Sat, 04 Apr 2026 00:50:05 UTC
  
python3-pyOpenSSL-23.3.0-2.2.ph5.noarch.rpm | size : 120K , sha256 : ad2da1306445d3d28b6d9c05b30ab388ec2cda644e7bdc738b488d2f1fdc7016 , build time : Sat, 04 Apr 2026 01:21:36 UTC
  
python3-pyOpenSSL-23.3.0-4.ph5.noarch.rpm | size : 128K , sha256 : dd8d0152e416e3639c3e1dee69580023ad0a301e78ed10029c083e8f877ebf62 , build time : Sat, 04 Apr 2026 03:17:48 UTC
  
python3-3.11.13-6.3.ph5.x86_64.rpm | size : 1.6M , sha256 : 483362acc2d4a54add2094576ec9d6c86671d510c0cd8090cc609cfd72ff1385 , build time : Sat, 04 Apr 2026 01:02:10 UTC
  
python3-Pygments-2.13.0-5.2.ph5.noarch.rpm | size : 1.9M , sha256 : 9daf001b71b754f97d22cdc37b947185a494939e07c5bab2796bb27b62c97e34 , build time : Sat, 04 Apr 2026 01:21:33 UTC
  
python3-curses-3.11.13-6.3.ph5.x86_64.rpm | size : 64K , sha256 : 4214a49bc6ffad0b231251151e45b90d09572d373eebfaec59ba0bbdc9da81c1 , build time : Sat, 04 Apr 2026 01:02:10 UTC
  
python3-devel-3.11.13-6.3.ph5.x86_64.rpm | size : 220K , sha256 : 3ee1f14a74ed8ab2b9ddd3a9c2e32fadf96705f32b1a674c25f44bacea94c639 , build time : Sat, 04 Apr 2026 01:02:10 UTC
  
python3-libs-3.11.13-6.3.ph5.x86_64.rpm | size : 29M , sha256 : 89f5f5f3f3855886bcd8f710fcb57841233903a40dff700c0473fba07652d794 , build time : Sat, 04 Apr 2026 01:02:10 UTC
  
python3-macros-3.11.13-6.3.ph5.noarch.rpm | size : 20K , sha256 : 7ea5b91fa85aafcce71fd0cdb8d13d27c476dec0a165ede717d1154461c53066 , build time : Sat, 04 Apr 2026 01:02:10 UTC
  
python3-pip-24.3.1-5.2.ph5.noarch.rpm | size : 2.6M , sha256 : 56812d03af1f26475bb1c4047caec7b9cd20e1bb37127a83b431dd018953f606 , build time : Sat, 04 Apr 2026 01:21:35 UTC
  
python3-pip-wheel-24.3.1-5.2.ph5.noarch.rpm | size : 1.7M , sha256 : 1fdd07164fab3daf9db66a4b3b64962167731b367bc25641b3c473f239ed0f48 , build time : Sat, 04 Apr 2026 01:21:35 UTC
  
python3-pyOpenSSL-23.3.0-2.2.ph5.noarch.rpm | size : 120K , sha256 : ad2da1306445d3d28b6d9c05b30ab388ec2cda644e7bdc738b488d2f1fdc7016 , build time : Sat, 04 Apr 2026 01:21:36 UTC
  
python3-requests-2.28.1-8.2.ph5.noarch.rpm | size : 132K , sha256 : 6a36e34ab9b100131cda8aa7cdcb04bee5a5736a02f23c371de6e5cf628e92eb , build time : Sat, 04 Apr 2026 01:21:56 UTC
  
python3-test-3.11.13-6.3.ph5.x86_64.rpm | size : 3.5M , sha256 : 7a32d98a18b30b9ff3a7f903d211b1c3647cd4190ee2c8dee4cfc309a6fffcef , build time : Sat, 04 Apr 2026 01:02:10 UTC
  
python3-tools-3.11.13-6.3.ph5.x86_64.rpm | size : 152K , sha256 : 98af80859bf6a677d2ad0cde384d1bd6ce7180df0dcba9ab36a58b7e6c38ffc4 , build time : Sat, 04 Apr 2026 01:02:10 UTC
  
python3-xml-3.11.13-6.3.ph5.x86_64.rpm | size : 100K , sha256 : 7cd850d6b526facf44e94dcd573ca21cff25bb5c4104649a1842a1f828723727 , build time : Sat, 04 Apr 2026 01:02:10 UTC
  
python3-Pygments-2.13.0-5.2.ph5.noarch.rpm | size : 1.9M , sha256 : 9daf001b71b754f97d22cdc37b947185a494939e07c5bab2796bb27b62c97e34 , build time : Sat, 04 Apr 2026 01:21:33 UTC
  
etcd-3.6.9-1.ph5.x86_64.rpm | size : 13M , sha256 : 7b49a2bb206172b2a829693a7dfb27da0c52228418e059bae9a0c8407668c70a , build time : Sat, 04 Apr 2026 01:25:45 UTC
  
strongswan-5.9.8-7.ph5.x86_64.rpm | size : 1.2M , sha256 : 6d82ea0bcb3b5d23e626e8bc9ec4f77dd889566fb04fcefa5aacfc6c169dac7c , build time : Sat, 04 Apr 2026 01:25:49 UTC
