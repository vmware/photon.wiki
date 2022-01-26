



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2019-0224
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2019-04-19
  
Affected Release: 1.0

## Details
  
Updates of ['PyYAML', 'linux', 'gnutls', 'libxslt', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
PyYAML - ['[CVE-2017-18342](https://nvd.nist.gov/vuln/detail/CVE-2017-18342)']
  
libxslt - ['[CVE-2019-11068](https://nvd.nist.gov/vuln/detail/CVE-2019-11068)']

### Important
  
linux - ['[CVE-2019-14898](https://nvd.nist.gov/vuln/detail/CVE-2019-14898)']
  
gnutls - ['[CVE-2019-3829](https://nvd.nist.gov/vuln/detail/CVE-2019-3829)']
  
linux-esx - ['[CVE-2019-14898](https://nvd.nist.gov/vuln/detail/CVE-2019-14898)']

### Moderate
  
linux - ['[CVE-2019-7222](https://nvd.nist.gov/vuln/detail/CVE-2019-7222)', 
'[CVE-2019-3460](https://nvd.nist.gov/vuln/detail/CVE-2019-3460)', 
'[CVE-2019-3459](https://nvd.nist.gov/vuln/detail/CVE-2019-3459)']
  
linux-esx - ['[CVE-2019-7222](https://nvd.nist.gov/vuln/detail/CVE-2019-7222)', 
'[CVE-2019-3460](https://nvd.nist.gov/vuln/detail/CVE-2019-3460)', 
'[CVE-2019-3459](https://nvd.nist.gov/vuln/detail/CVE-2019-3459)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
PyYAML-3.12-3.ph1.x86_64.rpm | size : 200K , sha256 : db65cc6087def539d201927ab7be5ccb6f0a02615a82a8baeb185c7c09c444e9 ,
 build time : Wed, 17 Apr 2019 09:58:56 UTC
  
PyYAML-debuginfo-3.12-3.ph1.x86_64.rpm | size : 572K , sha256 : 
094ea30d0fbab3e65ae707eea9b1130c3a37312b1957fb490bceb6eb33c88c5a , build time : Wed, 17 Apr 2019 09:58:56 UTC
  
linux-debuginfo-4.4.178-1.ph1.x86_64.rpm | size : 426M , sha256 : 
4e25aabaeaab05ff39512f4ad651b4e84b9efd3bc2a821a50076b7defe699c3f , build time : Wed, 17 Apr 2019 10:13:39 UTC
  
linux-4.4.178-1.ph1.x86_64.rpm | size : 19M , sha256 : 1beee3a9ded7a60b83d2763b5bf84bba94c45acda22d54b2a5663a47c596142f 
, build time : Wed, 17 Apr 2019 10:13:39 UTC
  
linux-drivers-gpu-4.4.178-1.ph1.x86_64.rpm | size : 1.5M , sha256 : 
bf75524896cac322a59464f196fb391b4ad1fb27b1cc94a19dfec4af51c155f3 , build time : Wed, 17 Apr 2019 10:13:39 UTC
  
linux-docs-4.4.178-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
9ee0133bb4679b4c888f70ee22467e27cdad0517db541cd3c6dc988e20b11610 , build time : Wed, 17 Apr 2019 10:13:39 UTC
  
linux-esx-docs-4.4.178-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
3d592609876cbdaf96b6ca49616df14fe33696a81b50952de8779acaaee59591 , build time : Wed, 17 Apr 2019 10:10:12 UTC
  
linux-sound-4.4.178-1.ph1.x86_64.rpm | size : 260K , sha256 : 
02781cdbe92a08c536dff374eee2e56fe2b82f1fb1ea987da879c167d87bf01f , build time : Wed, 17 Apr 2019 10:13:39 UTC
  
linux-api-headers-4.4.178-1.ph1.noarch.rpm | size : 1.1M , sha256 : 
b71cd30c70015b7ee9d383212569f7801c8e3e10a86e6bdc0cacd09e6ec132a5 , build time : Wed, 17 Apr 2019 09:57:33 UTC
  
linux-oprofile-4.4.178-1.ph1.x86_64.rpm | size : 48K , sha256 : 
9424e2786aa8a2346efed836fb19a71db9815aa4d4d3a4d3bc87c41654ac7a27 , build time : Wed, 17 Apr 2019 10:13:39 UTC
  
linux-tools-4.4.178-1.ph1.x86_64.rpm | size : 828K , sha256 : 
040a1a09caba0f2f8a0e347533144b8b4b1c6308917d0f57c5e2850857092333 , build time : Wed, 17 Apr 2019 10:13:39 UTC
  
linux-esx-debuginfo-4.4.178-1.ph1.x86_64.rpm | size : 191M , sha256 : 
1b9f1c6cda650f5491b3ab1cf10ee6abb73cf120c10a46b578e75246b175c2c6 , build time : Wed, 17 Apr 2019 10:10:12 UTC
  
linux-esx-devel-4.4.178-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
6daea640f41caf76e2f844fd607df5cb14c57475d40c04a2fd1e4a4d0352742f , build time : Wed, 17 Apr 2019 10:10:12 UTC
  
linux-esx-4.4.178-1.ph1.x86_64.rpm | size : 7.7M , sha256 : 
a0a9dcce0de748b44ac0c845300117bb8cb9ae7465a89865419ba0d235b5c06b , build time : Wed, 17 Apr 2019 10:10:12 UTC
  
linux-dev-4.4.178-1.ph1.x86_64.rpm | size : 10M , sha256 : 
c89b7323d5ba5fa5397fc22caa62668f3a7546ac58a086c2bdb9a31b6ac4f6bf , build time : Wed, 17 Apr 2019 10:13:39 UTC
  
linux-debuginfo-4.4.178-1.ph1.x86_64.rpm | size : 426M , sha256 : 
4e25aabaeaab05ff39512f4ad651b4e84b9efd3bc2a821a50076b7defe699c3f , build time : Wed, 17 Apr 2019 10:13:39 UTC
  
linux-4.4.178-1.ph1.x86_64.rpm | size : 19M , sha256 : 1beee3a9ded7a60b83d2763b5bf84bba94c45acda22d54b2a5663a47c596142f 
, build time : Wed, 17 Apr 2019 10:13:39 UTC
  
linux-drivers-gpu-4.4.178-1.ph1.x86_64.rpm | size : 1.5M , sha256 : 
bf75524896cac322a59464f196fb391b4ad1fb27b1cc94a19dfec4af51c155f3 , build time : Wed, 17 Apr 2019 10:13:39 UTC
  
linux-docs-4.4.178-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
9ee0133bb4679b4c888f70ee22467e27cdad0517db541cd3c6dc988e20b11610 , build time : Wed, 17 Apr 2019 10:13:39 UTC
  
linux-esx-docs-4.4.178-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
3d592609876cbdaf96b6ca49616df14fe33696a81b50952de8779acaaee59591 , build time : Wed, 17 Apr 2019 10:10:12 UTC
  
linux-sound-4.4.178-1.ph1.x86_64.rpm | size : 260K , sha256 : 
02781cdbe92a08c536dff374eee2e56fe2b82f1fb1ea987da879c167d87bf01f , build time : Wed, 17 Apr 2019 10:13:39 UTC
  
linux-api-headers-4.4.178-1.ph1.noarch.rpm | size : 1.1M , sha256 : 
b71cd30c70015b7ee9d383212569f7801c8e3e10a86e6bdc0cacd09e6ec132a5 , build time : Wed, 17 Apr 2019 09:57:33 UTC
  
linux-oprofile-4.4.178-1.ph1.x86_64.rpm | size : 48K , sha256 : 
9424e2786aa8a2346efed836fb19a71db9815aa4d4d3a4d3bc87c41654ac7a27 , build time : Wed, 17 Apr 2019 10:13:39 UTC
  
linux-tools-4.4.178-1.ph1.x86_64.rpm | size : 828K , sha256 : 
040a1a09caba0f2f8a0e347533144b8b4b1c6308917d0f57c5e2850857092333 , build time : Wed, 17 Apr 2019 10:13:39 UTC
  
linux-esx-debuginfo-4.4.178-1.ph1.x86_64.rpm | size : 191M , sha256 : 
1b9f1c6cda650f5491b3ab1cf10ee6abb73cf120c10a46b578e75246b175c2c6 , build time : Wed, 17 Apr 2019 10:10:12 UTC
  
linux-esx-devel-4.4.178-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
6daea640f41caf76e2f844fd607df5cb14c57475d40c04a2fd1e4a4d0352742f , build time : Wed, 17 Apr 2019 10:10:12 UTC
  
linux-esx-4.4.178-1.ph1.x86_64.rpm | size : 7.7M , sha256 : 
a0a9dcce0de748b44ac0c845300117bb8cb9ae7465a89865419ba0d235b5c06b , build time : Wed, 17 Apr 2019 10:10:12 UTC
  
linux-dev-4.4.178-1.ph1.x86_64.rpm | size : 10M , sha256 : 
c89b7323d5ba5fa5397fc22caa62668f3a7546ac58a086c2bdb9a31b6ac4f6bf , build time : Wed, 17 Apr 2019 10:13:39 UTC
  
gnutls-devel-3.5.15-4.ph1.x86_64.rpm | size : 64K , sha256 : 
d83546ac71116e460e0f5d0c25037c80a067fb0884f65f5a50ae12a4cfed8780 , build time : Wed, 17 Apr 2019 10:03:04 UTC
  
gnutls-debuginfo-3.5.15-4.ph1.x86_64.rpm | size : 3.6M , sha256 : 
1ba25ae83d7be9ea1bdc7afdd8bfb158cbcfe0b657c4f901dbd17e3bf186a5b9 , build time : Wed, 17 Apr 2019 10:03:04 UTC
  
gnutls-3.5.15-4.ph1.x86_64.rpm | size : 2.2M , sha256 : 0c70c6d7e9d365f3799d09454c49a57ff8ab28c8008a22c634688d65d7fb0475
 , build time : Wed, 17 Apr 2019 10:03:04 UTC
  
libxslt-devel-1.1.29-5.ph1.x86_64.rpm | size : 336K , sha256 : 
7dbdd607ad5ab89265af8a5c86509b9de726aaeb8cbc214a0897eee337c5227e , build time : Wed, 17 Apr 2019 09:59:01 UTC
  
libxslt-debuginfo-1.1.29-5.ph1.x86_64.rpm | size : 636K , sha256 : 
42fc1757905a1773f20b932ce0a3bf7e1b78e60c2b793e0b994b2522f3d69f89 , build time : Wed, 17 Apr 2019 09:59:01 UTC
  
libxslt-1.1.29-5.ph1.x86_64.rpm | size : 180K , sha256 : 
1aa017c954b359dbee047747ce1ecc0eef07de6240453e91cdc4aad76699c96b , build time : Wed, 17 Apr 2019 09:59:01 UTC
  
linux-esx-devel-4.4.178-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
6daea640f41caf76e2f844fd607df5cb14c57475d40c04a2fd1e4a4d0352742f , build time : Wed, 17 Apr 2019 10:10:12 UTC
  
linux-esx-4.4.178-1.ph1.x86_64.rpm | size : 7.7M , sha256 : 
a0a9dcce0de748b44ac0c845300117bb8cb9ae7465a89865419ba0d235b5c06b , build time : Wed, 17 Apr 2019 10:10:12 UTC
  
linux-esx-docs-4.4.178-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
3d592609876cbdaf96b6ca49616df14fe33696a81b50952de8779acaaee59591 , build time : Wed, 17 Apr 2019 10:10:12 UTC
  
linux-esx-debuginfo-4.4.178-1.ph1.x86_64.rpm | size : 191M , sha256 : 
1b9f1c6cda650f5491b3ab1cf10ee6abb73cf120c10a46b578e75246b175c2c6 , build time : Wed, 17 Apr 2019 10:10:12 UTC
  
linux-esx-devel-4.4.178-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
6daea640f41caf76e2f844fd607df5cb14c57475d40c04a2fd1e4a4d0352742f , build time : Wed, 17 Apr 2019 10:10:12 UTC
  
linux-esx-4.4.178-1.ph1.x86_64.rpm | size : 7.7M , sha256 : 
a0a9dcce0de748b44ac0c845300117bb8cb9ae7465a89865419ba0d235b5c06b , build time : Wed, 17 Apr 2019 10:10:12 UTC
  
linux-esx-docs-4.4.178-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
3d592609876cbdaf96b6ca49616df14fe33696a81b50952de8779acaaee59591 , build time : Wed, 17 Apr 2019 10:10:12 UTC
  
linux-esx-debuginfo-4.4.178-1.ph1.x86_64.rpm | size : 191M , sha256 : 
1b9f1c6cda650f5491b3ab1cf10ee6abb73cf120c10a46b578e75246b175c2c6 , build time : Wed, 17 Apr 2019 10:10:12 UTC
