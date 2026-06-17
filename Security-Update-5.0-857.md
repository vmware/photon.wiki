



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2026-5.0-0857
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate', 'Low']
  
Issue date      : 2026-05-27
  
Affected Release: 5.0

## Details
  
Updates of ['nginx', 'glibc', 'strongswan', 'rubygem-nokogiri', 'libssh2'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
glibc - ['[CVE-2026-5450](https://nvd.nist.gov/vuln/detail/CVE-2026-5450)']

### Important
  
glibc - ['[CVE-2026-5928](https://nvd.nist.gov/vuln/detail/CVE-2026-5928)']
  
strongswan - ['[BDSA-2026-8107](https://nvd.nist.gov/vuln/detail/BDSA-2026-8107)', '[BDSA-2026-8106](https://nvd.nist.gov/vuln/detail/BDSA-2026-8106)', '[BDSA-2026-8102](https://nvd.nist.gov/vuln/detail/BDSA-2026-8102)', '[BDSA-2026-8105](https://nvd.nist.gov/vuln/detail/BDSA-2026-8105)', '[BDSA-2026-8099](https://nvd.nist.gov/vuln/detail/BDSA-2026-8099)', '[BDSA-2026-8109](https://nvd.nist.gov/vuln/detail/BDSA-2026-8109)', '[BDSA-2026-8108](https://nvd.nist.gov/vuln/detail/BDSA-2026-8108)']
  
rubygem-nokogiri - ['[BDSA-2026-9422](https://nvd.nist.gov/vuln/detail/BDSA-2026-9422)']
  
libssh2 - ['[BDSA-2026-9020](https://nvd.nist.gov/vuln/detail/BDSA-2026-9020)', '[CVE-2026-7598](https://nvd.nist.gov/vuln/detail/CVE-2026-7598)']

### Moderate
  
nginx - ['[CVE-2026-40460](https://nvd.nist.gov/vuln/detail/CVE-2026-40460)', '[CVE-2026-28755](https://nvd.nist.gov/vuln/detail/CVE-2026-28755)']

### Low
  
nginx - ['[CVE-2026-28753](https://nvd.nist.gov/vuln/detail/CVE-2026-28753)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['glibc'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
nginx-1.30.2-1.ph5.x86_64.rpm | size : 472K , sha256 : 747823ca45992f5723668db3429baa7b8a260d67e219aa84fd45b2e933af3e6e , build time : Wed, 27 May 2026 10:30:26 UTC
  
nginx-all-modules-1.30.2-1.ph5.noarch.rpm | size : 16K , sha256 : 3aea99dbb143924074bc247a5ff857bd2ec33781a9385043c8fdab749f2f6fd4 , build time : Wed, 27 May 2026 10:30:26 UTC
  
nginx-mod-headers-more-1.30.2-1.ph5.x86_64.rpm | size : 24K , sha256 : f9607cf10c7de8cf88891acb64625a1f9ef0209b1b3a44b19b59ca4d45abf3e7 , build time : Wed, 27 May 2026 10:30:26 UTC
  
nginx-mod-http-dav-1.30.2-1.ph5.x86_64.rpm | size : 24K , sha256 : eecf88cf5309d68a8a259cdc8bf9ad2283f4fc884d53b89387d7fea2e8dc4cc6 , build time : Wed, 27 May 2026 10:30:26 UTC
  
nginx-mod-njs-1.30.2-1.ph5.x86_64.rpm | size : 500K , sha256 : dca1fcd18d617a9e0e7e2f2613ada929c927252577fe71c973782b22d45f9543 , build time : Wed, 27 May 2026 10:30:26 UTC
  
nginx-mod-stream-1.30.2-1.ph5.x86_64.rpm | size : 88K , sha256 : ff8593d333c4daf6d99da0f4f902c47f000fc71192b8a707399d4d305aaacefe , build time : Wed, 27 May 2026 10:30:26 UTC
  
nginx-mod-stream-ssl-preread-1.30.2-1.ph5.x86_64.rpm | size : 20K , sha256 : c996ee690233cd0adc3ec8e33005ce55bb9fc3439ddc056f3628f3ebb768b249 , build time : Wed, 27 May 2026 10:30:26 UTC
  
glibc-2.43-3.ph5.x86_64.rpm | size : 1.9M , sha256 : a9e3271317796e668dce5df0236280c42df7ccff5e287d3f94b3f6993a777fa8 , build time : Wed, 27 May 2026 10:04:38 UTC
  
glibc-devel-2.43-3.ph5.x86_64.rpm | size : 2.2M , sha256 : 42caf414936773b30c374ee9bddcba61c510178f1fcaff21b76633afebc34b00 , build time : Wed, 27 May 2026 10:04:38 UTC
  
glibc-i18n-2.43-3.ph5.x86_64.rpm | size : 3.3M , sha256 : f518b668c25acf27668b90a3e30a9add20820455181dbf8a2ecf85171b9dae64 , build time : Wed, 27 May 2026 10:04:38 UTC
  
glibc-iconv-2.43-3.ph5.x86_64.rpm | size : 1.6M , sha256 : 27598f3c89c8fb2ef95086c556ef0357a33a5dd037780d12390cd16d904bbd1a , build time : Wed, 27 May 2026 10:04:38 UTC
  
glibc-lang-2.43-3.ph5.x86_64.rpm | size : 788K , sha256 : ac4f7d76aa2b8ad76e9e6057f4808226b2659ee37809767342cde7939c6f4015 , build time : Wed, 27 May 2026 10:04:38 UTC
  
glibc-libs-2.43-3.ph5.x86_64.rpm | size : 1.8M , sha256 : b45e295af39b06e1f81132f959a3e73cc909829f73b5b2f9085eedf398b6f4c6 , build time : Wed, 27 May 2026 10:04:38 UTC
  
glibc-nscd-2.43-3.ph5.x86_64.rpm | size : 72K , sha256 : b752e776cda946f94e88bc13ed373c9437f34bda2a148b9af361c55ca8818bfb , build time : Wed, 27 May 2026 10:04:38 UTC
  
glibc-tools-2.43-3.ph5.x86_64.rpm | size : 332K , sha256 : eaa574ad5fe95597868ca5585b449065536f751001a0ecb234a5c0d856a101d9 , build time : Wed, 27 May 2026 10:04:38 UTC
  
strongswan-6.0.6-1.ph5.x86_64.rpm | size : 980K , sha256 : 4ef3a0cf10311538e460981790559739c9e1675f93e00b2e5e21c8e10d42b101 , build time : Wed, 27 May 2026 10:30:29 UTC
  
rubygem-nokogiri-1.19.3-1.ph5.x86_64.rpm | size : 5.7M , sha256 : 87c5550e34192e23ce3f938cf78e4dcca4bdb3c5b0966aa79bc53f9458538f15 , build time : Wed, 27 May 2026 10:26:42 UTC
  
libssh2-1.11.1-3.ph5.x86_64.rpm | size : 132K , sha256 : 352eb0299261afe6d759cb6aee34c073ee512c52cfbe9994806e340b86ab3e5b , build time : Wed, 27 May 2026 10:26:42 UTC
  
libssh2-devel-1.11.1-3.ph5.x86_64.rpm | size : 164K , sha256 : e2c0dc1a2fecbf557df3add8b289890debf8568464542a63b3f3cdaaa30a0fcd , build time : Wed, 27 May 2026 10:26:42 UTC
