



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2018-0011
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2018-01-11
  
Affected Release: 2.0

## Details
  
Updates of ['linux-aws', 'glibc', 'linux-secure', 'ruby', 'linux-esx', 'linux'] packages of Photon OS have been 
released.
## Affected Packages

### Important
  
glibc - ['[CVE-2017-16997](https://nvd.nist.gov/vuln/detail/CVE-2017-16997)']
  
ruby - ['[CVE-2017-17405](https://nvd.nist.gov/vuln/detail/CVE-2017-17405)']

### Moderate
  
linux-aws - ['[CVE-2017-5753](https://nvd.nist.gov/vuln/detail/CVE-2017-5753)', 
'[CVE-2017-5715](https://nvd.nist.gov/vuln/detail/CVE-2017-5715)']
  
linux-secure - ['[CVE-2017-5753](https://nvd.nist.gov/vuln/detail/CVE-2017-5753)', 
'[CVE-2017-5715](https://nvd.nist.gov/vuln/detail/CVE-2017-5715)']
  
linux-esx - ['[CVE-2017-5753](https://nvd.nist.gov/vuln/detail/CVE-2017-5753)', 
'[CVE-2017-5715](https://nvd.nist.gov/vuln/detail/CVE-2017-5715)']
  
linux - ['[CVE-2017-5753](https://nvd.nist.gov/vuln/detail/CVE-2017-5753)', 
'[CVE-2017-5715](https://nvd.nist.gov/vuln/detail/CVE-2017-5715)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-aws', 'glibc', 'linux-secure', 'linux-esx', 'linux'] after updating, a reboot is required for
 taking effect.
## Updated Packages Information
  
glibc-debuginfo-2.26-8.ph2.x86_64.rpm | size : 17M , sha256 : 
5c87c660b7d01076b733a1e9f4ca53a82477c4813c4d3646c5b714c6c04ccf93 , build time : Wed, 10 Jan 2018 19:22:56 UTC
  
glibc-i18n-2.26-8.ph2.x86_64.rpm | size : 3.4M , sha256 : 
ba783e1bcc429d27df9cacd45d9cf3f45135f12aaaf3d257ad13906981eb43ca , build time : Wed, 10 Jan 2018 19:22:56 UTC
  
glibc-tools-2.26-8.ph2.x86_64.rpm | size : 392K , sha256 : 
f30a24201694b183e0f01e50e0a4f4a31795d88a8e5af05f4b7eb5da04c2dca2 , build time : Wed, 10 Jan 2018 19:22:56 UTC
  
glibc-2.26-8.ph2.x86_64.rpm | size : 3.5M , sha256 : 84342b3aa7de81aaafa8639bb19a0c2485c40af0514ec6464a982e8aee4b8f90 , 
build time : Wed, 10 Jan 2018 19:22:56 UTC
  
glibc-nscd-2.26-8.ph2.x86_64.rpm | size : 80K , sha256 : 
6f04e7f69c2d091efe6a7ff6b58d22fe21883e4ecdb5fea1537dd726fe379940 , build time : Wed, 10 Jan 2018 19:22:56 UTC
  
glibc-devel-2.26-8.ph2.x86_64.rpm | size : 3.0M , sha256 : 
2ac0c563711e7bf0ad1b5318caaa06a6f0b58191753858de41e1f5c31f5a56d8 , build time : Wed, 10 Jan 2018 19:22:56 UTC
  
glibc-lang-2.26-8.ph2.x86_64.rpm | size : 1.4M , sha256 : 
31e4a7c5b6ec7b565a75b15945a841c43cce882b4792965aba36dd67938e2fa8 , build time : Wed, 10 Jan 2018 19:22:56 UTC
  
glibc-iconv-2.26-8.ph2.x86_64.rpm | size : 2.6M , sha256 : 
98ac9f06657cdc8e6a9c871ca39a253f94e27bb81dd59bb2fdd51c1ec10ce212 , build time : Wed, 10 Jan 2018 19:22:56 UTC
  
linux-secure-4.9.75-3.ph2.x86_64.rpm | size : 21M , sha256 : 
1c00d7cc19297dc237093e09fa4f8a59228e1912a1605f584ccbe93b5acfff24 , build time : Thu, 11 Jan 2018 19:43:00 UTC
  
linux-secure-debuginfo-4.9.75-3.ph2.x86_64.rpm | size : 179M , sha256 : 
81a33b660dfca97d38d0d9cc01c94d04d2eed7baaa3d05ee6d14f22106864445 , build time : Wed, 10 Jan 2018 20:31:15 UTC
  
linux-secure-docs-4.9.75-3.ph2.x86_64.rpm | size : 7.3M , sha256 : 
d64c37b6fbaf5db84e739ed73195917052a9c260bc826dd41d6728a42e301935 , build time : Wed, 10 Jan 2018 20:31:15 UTC
  
linux-secure-devel-4.9.75-3.ph2.x86_64.rpm | size : 11M , sha256 : 
61a3eb471861b6ef0b9e98a9ace92cf62b11c13a96b40a3ffca53d608f114344 , build time : Wed, 10 Jan 2018 20:31:15 UTC
  
linux-secure-lkcm-4.9.75-3.ph2.x86_64.rpm | size : 20K , sha256 : 
f52fd87c24ba46db6baa211aaf6e96b3042701877990a983e47c73f039f61f4c , build time : Wed, 10 Jan 2018 20:31:15 UTC
  
ruby-2.4.3-1.ph2.x86_64.rpm | size : 12M , sha256 : 0bde24a9a6b074da73a4484dcf28b042d05844840736b9bccd5b70789ba686ec , 
build time : Wed, 10 Jan 2018 19:51:02 UTC
  
ruby-debuginfo-2.4.3-1.ph2.x86_64.rpm | size : 12M , sha256 : 
30a054d9314562a50329bdd0a2aacdb62585dbb38a2e764c4ca6ecd41ecd0210 , build time : Wed, 10 Jan 2018 19:51:02 UTC
  
linux-esx-debuginfo-4.9.75-3.ph2.x86_64.rpm | size : 202M , sha256 : 
bd845c011e0bef717fe85812e72363259d43c637ad1652eecb4af09136831c64 , build time : Wed, 10 Jan 2018 20:02:35 UTC
  
linux-esx-devel-4.9.75-3.ph2.x86_64.rpm | size : 11M , sha256 : 
84d323273a595791da87823f6a6b433f4a2282aaf2e6f8bc0b1d2fd712a7d73e , build time : Wed, 10 Jan 2018 20:02:35 UTC
  
linux-esx-docs-4.9.75-3.ph2.x86_64.rpm | size : 7.3M , sha256 : 
834b12d001e5ef6edc18ef10d4126f322fbb25ead3690301c4fbcc75197bc916 , build time : Wed, 10 Jan 2018 20:02:35 UTC
  
linux-esx-4.9.75-3.ph2.x86_64.rpm | size : 7.8M , sha256 : 
76c4dd7b5873fc9c8163f8784cd7befd8bffe5bc1e893fcf0c463baf2d75f74b , build time : Thu, 11 Jan 2018 19:42:34 UTC
  
linux-secure-4.9.75-3.ph2.x86_64.rpm | size : 21M , sha256 : 
1c00d7cc19297dc237093e09fa4f8a59228e1912a1605f584ccbe93b5acfff24 , build time : Thu, 11 Jan 2018 19:43:00 UTC
  
linux-esx-debuginfo-4.9.75-3.ph2.x86_64.rpm | size : 202M , sha256 : 
bd845c011e0bef717fe85812e72363259d43c637ad1652eecb4af09136831c64 , build time : Wed, 10 Jan 2018 20:02:35 UTC
  
linux-sound-4.9.75-3.ph2.x86_64.rpm | size : 264K , sha256 : 
3fb03bbe5bae609e9056fda13b9f2b373c574a8d4c08102b4a5b0c640b278519 , build time : Wed, 10 Jan 2018 20:22:25 UTC
  
linux-secure-debuginfo-4.9.75-3.ph2.x86_64.rpm | size : 179M , sha256 : 
81a33b660dfca97d38d0d9cc01c94d04d2eed7baaa3d05ee6d14f22106864445 , build time : Wed, 10 Jan 2018 20:31:15 UTC
  
linux-esx-docs-4.9.75-3.ph2.x86_64.rpm | size : 7.3M , sha256 : 
834b12d001e5ef6edc18ef10d4126f322fbb25ead3690301c4fbcc75197bc916 , build time : Wed, 10 Jan 2018 20:02:35 UTC
  
linux-drivers-gpu-4.9.75-3.ph2.x86_64.rpm | size : 1.5M , sha256 : 
691f0903853d5783ef8f35dd72a480b3579f792c63f8153028c1c0a6f7465ff4 , build time : Wed, 10 Jan 2018 20:22:25 UTC
  
linux-4.9.75-3.ph2.x86_64.rpm | size : 19M , sha256 : b5546f8c3eb07a6ffe6cad120d293f9658830888e857b83488e2740b1daad101 ,
 build time : Thu, 11 Jan 2018 19:42:03 UTC
  
linux-devel-4.9.75-3.ph2.x86_64.rpm | size : 11M , sha256 : 
216ebe9ec6a57ee1d193a216010ce18adeca0cf6d1c8841998aeba9703d08993 , build time : Wed, 10 Jan 2018 20:22:25 UTC
  
linux-secure-docs-4.9.75-3.ph2.x86_64.rpm | size : 7.3M , sha256 : 
d64c37b6fbaf5db84e739ed73195917052a9c260bc826dd41d6728a42e301935 , build time : Wed, 10 Jan 2018 20:31:15 UTC
  
linux-tools-4.9.75-3.ph2.x86_64.rpm | size : 8.2M , sha256 : 
bda6494e73cd9cf5f8dd3b2aae2bdb65c08d7572a6822e7697c665025dda8bb4 , build time : Wed, 10 Jan 2018 20:22:25 UTC
  
linux-oprofile-4.9.75-3.ph2.x86_64.rpm | size : 44K , sha256 : 
ad2a91a74d7de000b76d0f0ca1819a1c81badca3bbd5987eaf1c4a42777072c6 , build time : Wed, 10 Jan 2018 20:22:25 UTC
  
linux-secure-devel-4.9.75-3.ph2.x86_64.rpm | size : 11M , sha256 : 
61a3eb471861b6ef0b9e98a9ace92cf62b11c13a96b40a3ffca53d608f114344 , build time : Wed, 10 Jan 2018 20:31:15 UTC
  
linux-secure-lkcm-4.9.75-3.ph2.x86_64.rpm | size : 20K , sha256 : 
f52fd87c24ba46db6baa211aaf6e96b3042701877990a983e47c73f039f61f4c , build time : Wed, 10 Jan 2018 20:31:15 UTC
  
linux-debuginfo-4.9.75-3.ph2.x86_64.rpm | size : 453M , sha256 : 
e7d06f900476fc21f18ebf7c1ef8d36680b91fc6706307de6a0ab25f7c8ec4cf , build time : Wed, 10 Jan 2018 20:22:25 UTC
  
linux-esx-devel-4.9.75-3.ph2.x86_64.rpm | size : 11M , sha256 : 
84d323273a595791da87823f6a6b433f4a2282aaf2e6f8bc0b1d2fd712a7d73e , build time : Wed, 10 Jan 2018 20:02:35 UTC
  
linux-esx-4.9.75-3.ph2.x86_64.rpm | size : 7.8M , sha256 : 
76c4dd7b5873fc9c8163f8784cd7befd8bffe5bc1e893fcf0c463baf2d75f74b , build time : Thu, 11 Jan 2018 19:42:34 UTC
  
linux-docs-4.9.75-3.ph2.x86_64.rpm | size : 7.3M , sha256 : 
8020e3df0109e9700c83c0fd098eced82c603568f48fb92b6f3755e2a79cc417 , build time : Wed, 10 Jan 2018 20:22:25 UTC
