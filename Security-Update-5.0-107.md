



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-5.0-0107
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2023-10-05
  
Affected Release: 5.0

## Details
  
Updates of ['linux-rt', 'linux-secure', 'glibc', 'linux', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Important
  
glibc - ['[CVE-2023-4806](https://nvd.nist.gov/vuln/detail/CVE-2023-4806)']

### Moderate
  
linux-rt - ['[CVE-2023-42754](https://nvd.nist.gov/vuln/detail/CVE-2023-42754)']
  
linux-secure - ['[CVE-2023-42754](https://nvd.nist.gov/vuln/detail/CVE-2023-42754)']
  
linux - ['[CVE-2023-42754](https://nvd.nist.gov/vuln/detail/CVE-2023-42754)']
  
linux-esx - ['[CVE-2023-42754](https://nvd.nist.gov/vuln/detail/CVE-2023-42754)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-rt', 'linux-secure', 'glibc', 'linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-rt-6.1.53-6.ph5.x86_64.rpm | size : 34M , sha256 : 62534c87771595ee1ba30fff81596cfaaf56c785f75d5fb2304e6fffb971d4ac , build time : Wed, 04 Oct 2023 19:12:42 UTC
  
linux-rt-devel-6.1.53-6.ph5.x86_64.rpm | size : 12M , sha256 : 259bfe1ebc6100ceaf42f4552784e053ebc6dc6fba615b097f31a7cdd1f4f683 , build time : Wed, 04 Oct 2023 17:34:00 UTC
  
linux-rt-docs-6.1.53-6.ph5.x86_64.rpm | size : 9.3M , sha256 : d2bc2ba9fc3f72096389648afa4c32dd12bcb167c9c9c8cdb732096a0e076bef , build time : Wed, 04 Oct 2023 17:34:00 UTC
  
linux-secure-6.1.53-6.ph5.x86_64.rpm | size : 30M , sha256 : 1ffac8fe7c11ce3de72352b72c02666d8971d774a86a575c7672614743f174e8 , build time : Wed, 04 Oct 2023 19:13:00 UTC
  
linux-secure-devel-6.1.53-6.ph5.x86_64.rpm | size : 12M , sha256 : ec416a6c13c74757e1b5b15372b000a3060cb3e17232aa66c1560bc978c2049f , build time : Wed, 04 Oct 2023 17:33:40 UTC
  
linux-secure-docs-6.1.53-6.ph5.x86_64.rpm | size : 9.3M , sha256 : 670e9484a44e0f96d16ee758b5e2f5ec929ce0fbf1bcc6bb22d7a65284ba4815 , build time : Wed, 04 Oct 2023 17:33:40 UTC
  
glibc-2.36-7.ph5.x86_64.rpm | size : 1.9M , sha256 : 80c85c366a990b9356b909ad8635180c208981b55d244b638498742b1eb8804e , build time : Wed, 04 Oct 2023 17:29:39 UTC
  
glibc-devel-2.36-7.ph5.x86_64.rpm | size : 2.0M , sha256 : 4678576f2915fd2721b2e02cd820a577c63ba885b453687f2359bec4e10dc365 , build time : Wed, 04 Oct 2023 17:29:39 UTC
  
glibc-i18n-2.36-7.ph5.x86_64.rpm | size : 3.3M , sha256 : 85053beedd3f19e41517ef2a89aeff298cc28fc64dd0d060095e50d2e71a4df7 , build time : Wed, 04 Oct 2023 17:29:39 UTC
  
glibc-iconv-2.36-7.ph5.x86_64.rpm | size : 1.6M , sha256 : ae8defeb4edf6e158265eef14c0aa18e457104d21f1969748d8c003f6b130166 , build time : Wed, 04 Oct 2023 17:29:39 UTC
  
glibc-lang-2.36-7.ph5.x86_64.rpm | size : 708K , sha256 : f2294ba1289382f0537f4e87061f8d66fb0831e5c4a9953a4af87ff821c31cee , build time : Wed, 04 Oct 2023 17:29:39 UTC
  
glibc-libs-2.36-7.ph5.x86_64.rpm | size : 1.7M , sha256 : 63aabbdba16ffc65f796d58a9e3dee45ceebc987591478002bb3cc1a5c6253ef , build time : Wed, 04 Oct 2023 17:29:39 UTC
  
glibc-nscd-2.36-7.ph5.x86_64.rpm | size : 80K , sha256 : 18f72c3195f6ed3d557e197844be1e8ea5b7911b80f89b2a17cbc9fe797f2716 , build time : Wed, 04 Oct 2023 17:29:39 UTC
  
glibc-tools-2.36-7.ph5.x86_64.rpm | size : 348K , sha256 : 55c8f0bd543ad9aa5ddd30ed682b47202d5b6c582eb4d0bd8a5d904c3b9eb814 , build time : Wed, 04 Oct 2023 17:29:39 UTC
  
linux-6.1.53-6.ph5.x86_64.rpm | size : 35M , sha256 : ede52702c9432037ad058c6325c6aa94f9787742e17b3a6a723ecbe793b2c42a , build time : Wed, 04 Oct 2023 19:12:47 UTC
  
linux-devel-6.1.53-6.ph5.x86_64.rpm | size : 12M , sha256 : 1d6737110a92378d81592badc58f1f9467e0b00405e03b147c56d5bb02b3e4e1 , build time : Wed, 04 Oct 2023 17:33:59 UTC
  
linux-docs-6.1.53-6.ph5.x86_64.rpm | size : 9.3M , sha256 : 4ef750fb47f37f58f0bd4825ef1523a6bae2be09e30530bf84d797130d755347 , build time : Wed, 04 Oct 2023 17:33:59 UTC
  
linux-drivers-gpu-6.1.53-6.ph5.x86_64.rpm | size : 4.8M , sha256 : 2c8e2a255c2e9f3feb18a11f617a91b4582e32b0d70c76f41ea33c409f636c39 , build time : Wed, 04 Oct 2023 17:33:59 UTC
  
linux-drivers-sound-6.1.53-6.ph5.x86_64.rpm | size : 720K , sha256 : 74167972dd89a1b4be7ed858ccde8d668a23f519b22257e2e27fe46618fee58e , build time : Wed, 04 Oct 2023 17:33:59 UTC
  
linux-esx-6.1.53-7.ph5.x86_64.rpm | size : 17M , sha256 : 7d2a40ab767d773da85378a74b10b495d203b990e1243a68940f7df594d1fcb0 , build time : Wed, 04 Oct 2023 19:12:35 UTC
  
linux-esx-devel-6.1.53-7.ph5.x86_64.rpm | size : 12M , sha256 : 8b18c201f70472911a897387771cbf9b0b40f1b5eec13ffdfbc54a1b80a2d543 , build time : Wed, 04 Oct 2023 17:33:41 UTC
  
linux-esx-docs-6.1.53-7.ph5.x86_64.rpm | size : 9.3M , sha256 : 4af837eda439ff60a6037d29a11a7be1a7523f88674c59dbda7bd4ef2ea8b275 , build time : Wed, 04 Oct 2023 17:33:41 UTC
  
linux-python3-perf-6.1.53-6.ph5.x86_64.rpm | size : 196K , sha256 : 48e627650be2cfe5937854773913323cde038e1138d95aa6949d7f0c3f2dbe57 , build time : Wed, 04 Oct 2023 17:33:59 UTC
  
linux-rt-6.1.53-6.ph5.x86_64.rpm | size : 34M , sha256 : 62534c87771595ee1ba30fff81596cfaaf56c785f75d5fb2304e6fffb971d4ac , build time : Wed, 04 Oct 2023 19:12:42 UTC
  
linux-rt-devel-6.1.53-6.ph5.x86_64.rpm | size : 12M , sha256 : 259bfe1ebc6100ceaf42f4552784e053ebc6dc6fba615b097f31a7cdd1f4f683 , build time : Wed, 04 Oct 2023 17:34:00 UTC
  
linux-rt-docs-6.1.53-6.ph5.x86_64.rpm | size : 9.3M , sha256 : d2bc2ba9fc3f72096389648afa4c32dd12bcb167c9c9c8cdb732096a0e076bef , build time : Wed, 04 Oct 2023 17:34:00 UTC
  
linux-secure-6.1.53-6.ph5.x86_64.rpm | size : 30M , sha256 : 1ffac8fe7c11ce3de72352b72c02666d8971d774a86a575c7672614743f174e8 , build time : Wed, 04 Oct 2023 19:13:00 UTC
  
linux-secure-devel-6.1.53-6.ph5.x86_64.rpm | size : 12M , sha256 : ec416a6c13c74757e1b5b15372b000a3060cb3e17232aa66c1560bc978c2049f , build time : Wed, 04 Oct 2023 17:33:40 UTC
  
linux-secure-docs-6.1.53-6.ph5.x86_64.rpm | size : 9.3M , sha256 : 670e9484a44e0f96d16ee758b5e2f5ec929ce0fbf1bcc6bb22d7a65284ba4815 , build time : Wed, 04 Oct 2023 17:33:40 UTC
  
linux-tools-6.1.53-6.ph5.x86_64.rpm | size : 2.2M , sha256 : 837e18617e6f0a0ff1908a12462c6be3936b1250c84c44609f9a02ae306d38dd , build time : Wed, 04 Oct 2023 17:33:59 UTC
  
linux-esx-6.1.53-7.ph5.x86_64.rpm | size : 17M , sha256 : 7d2a40ab767d773da85378a74b10b495d203b990e1243a68940f7df594d1fcb0 , build time : Wed, 04 Oct 2023 19:12:35 UTC
  
linux-esx-devel-6.1.53-7.ph5.x86_64.rpm | size : 12M , sha256 : 8b18c201f70472911a897387771cbf9b0b40f1b5eec13ffdfbc54a1b80a2d543 , build time : Wed, 04 Oct 2023 17:33:41 UTC
  
linux-esx-docs-6.1.53-7.ph5.x86_64.rpm | size : 9.3M , sha256 : 4af837eda439ff60a6037d29a11a7be1a7523f88674c59dbda7bd4ef2ea8b275 , build time : Wed, 04 Oct 2023 17:33:41 UTC
