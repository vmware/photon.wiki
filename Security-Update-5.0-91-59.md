



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-5.0-91-0059
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2023-07-28
  
Affected Release: 5.0-91

## Details
  
Updates of ['pcre2', 'linux-secure', 'linux', 'linux-rt', 'wireshark', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Important
  
pcre2 - ['[CVE-2022-41409](https://nvd.nist.gov/vuln/detail/CVE-2022-41409)']
  
linux-secure - ['[CVE-2022-48502](https://nvd.nist.gov/vuln/detail/CVE-2022-48502)', '[CVE-2023-35001](https://nvd.nist.gov/vuln/detail/CVE-2023-35001)', '[CVE-2023-3776](https://nvd.nist.gov/vuln/detail/CVE-2023-3776)', '[CVE-2023-31248](https://nvd.nist.gov/vuln/detail/CVE-2023-31248)', '[CVE-2023-3611](https://nvd.nist.gov/vuln/detail/CVE-2023-3611)']
  
linux - ['[CVE-2022-48502](https://nvd.nist.gov/vuln/detail/CVE-2022-48502)', '[CVE-2023-35001](https://nvd.nist.gov/vuln/detail/CVE-2023-35001)', '[CVE-2023-3776](https://nvd.nist.gov/vuln/detail/CVE-2023-3776)', '[CVE-2023-31248](https://nvd.nist.gov/vuln/detail/CVE-2023-31248)', '[CVE-2023-3611](https://nvd.nist.gov/vuln/detail/CVE-2023-3611)']
  
linux-rt - ['[CVE-2022-48502](https://nvd.nist.gov/vuln/detail/CVE-2022-48502)', '[CVE-2023-35001](https://nvd.nist.gov/vuln/detail/CVE-2023-35001)', '[CVE-2023-3776](https://nvd.nist.gov/vuln/detail/CVE-2023-3776)', '[CVE-2023-31248](https://nvd.nist.gov/vuln/detail/CVE-2023-31248)', '[CVE-2023-3611](https://nvd.nist.gov/vuln/detail/CVE-2023-3611)']

### Moderate
  
linux-secure - ['[CVE-2023-3863](https://nvd.nist.gov/vuln/detail/CVE-2023-3863)']
  
linux - ['[CVE-2023-3863](https://nvd.nist.gov/vuln/detail/CVE-2023-3863)', '[CVE-2023-4132](https://nvd.nist.gov/vuln/detail/CVE-2023-4132)', '[CVE-2024-0639](https://nvd.nist.gov/vuln/detail/CVE-2024-0639)']
  
linux-rt - ['[CVE-2023-3863](https://nvd.nist.gov/vuln/detail/CVE-2023-3863)']
  
wireshark - ['[CVE-2023-3648](https://nvd.nist.gov/vuln/detail/CVE-2023-3648)', '[CVE-2023-2952](https://nvd.nist.gov/vuln/detail/CVE-2023-2952)', '[CVE-2023-3649](https://nvd.nist.gov/vuln/detail/CVE-2023-3649)']
  
linux-esx - ['[CVE-2023-3863](https://nvd.nist.gov/vuln/detail/CVE-2023-3863)', '[CVE-2023-4132](https://nvd.nist.gov/vuln/detail/CVE-2023-4132)', '[CVE-2024-0639](https://nvd.nist.gov/vuln/detail/CVE-2024-0639)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-secure', 'linux', 'linux-rt', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
pcre2-10.40-4.ph5.x86_64.rpm | size : 32K , sha256 : 77d095ae76a81fa1f59377ffc948e8b95a8648346f08c0c54b2a156206fdf43d , build time : Thu, 27 Jul 2023 21:34:39 UTC
  
pcre2-devel-10.40-4.ph5.x86_64.rpm | size : 696K , sha256 : 66d9f5a68a719f6b59071de8604d44ea777250e1be0a396a556b2d23ea4e2f17 , build time : Thu, 27 Jul 2023 21:34:39 UTC
  
pcre2-libs-10.40-4.ph5.x86_64.rpm | size : 288K , sha256 : acf272cee02db845963205b8ea28888555806c6c4e86894111d95877b432588f , build time : Thu, 27 Jul 2023 21:34:39 UTC
  
linux-secure-6.1.41-1.ph5.x86_64.rpm | size : 29M , sha256 : 537f2a85748ca9917b13f483568d344ffc70c107cdcff20f8363c791721cd88f , build time : Thu, 27 Jul 2023 23:12:09 UTC
  
linux-secure-devel-6.1.41-1.ph5.x86_64.rpm | size : 12M , sha256 : 5ac42668c3e4b90facd78b9c83ca9a3077fa0092da3e7dc0420157a12cf6b1c6 , build time : Thu, 27 Jul 2023 21:43:39 UTC
  
linux-secure-docs-6.1.41-1.ph5.x86_64.rpm | size : 9.3M , sha256 : f033a737a21f388745cd251faa5dce74313b167e77e2c11fbb9713594237c636 , build time : Thu, 27 Jul 2023 21:43:39 UTC
  
linux-6.1.41-1.ph5.x86_64.rpm | size : 34M , sha256 : 3d9a093ec53aafb46f487e425a9b24828f1329d781129a11af46400a0aa4cbbb , build time : Thu, 27 Jul 2023 23:12:43 UTC
  
linux-api-headers-6.1.39-1.ph5.noarch.rpm | size : 1.4M , sha256 : 7a1bffd9aa35967b2af45ba729db929a7123bd6f308d0496f313cc832e9d828c , build time : Thu, 27 Jul 2023 21:33:21 UTC
  
linux-devel-6.1.41-1.ph5.x86_64.rpm | size : 12M , sha256 : 8637126a611082dbd0f8ac25f01fc8d8361f278ba90ca3b3e82a79087f3fc5da , build time : Thu, 27 Jul 2023 21:43:58 UTC
  
linux-docs-6.1.41-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 12655c02db118c5920ec7320d99d4f194f2c7a1acd60299a35677acac80ae8f4 , build time : Thu, 27 Jul 2023 21:43:58 UTC
  
linux-drivers-gpu-6.1.41-1.ph5.x86_64.rpm | size : 4.8M , sha256 : f57d7117e74b2b111d485377c0e896cc1a25dc8049d32b23702f5c052d73da0a , build time : Thu, 27 Jul 2023 21:43:58 UTC
  
linux-drivers-sound-6.1.41-1.ph5.x86_64.rpm | size : 720K , sha256 : c27e8c79515e6af73ab57d3d50a935c60ef4ef1ac4468da29c7932433d918d67 , build time : Thu, 27 Jul 2023 21:43:58 UTC
  
linux-esx-6.1.41-1.ph5.x86_64.rpm | size : 17M , sha256 : 7bc9bb7f85ab1c88ef755fd09e0edb58803d1115d58117c57e6c5873bfc5e750 , build time : Thu, 27 Jul 2023 23:12:17 UTC
  
linux-esx-devel-6.1.41-1.ph5.x86_64.rpm | size : 12M , sha256 : 798f7cdfbc3b1eca3226e7ef3c56685d340ebd4407db986c7ecf1353454496c8 , build time : Thu, 27 Jul 2023 21:43:40 UTC
  
linux-esx-docs-6.1.41-1.ph5.x86_64.rpm | size : 9.3M , sha256 : a3728dd03bc71eebbf0041383c72684e284c5613654c111fe9a212f5a7699507 , build time : Thu, 27 Jul 2023 21:43:40 UTC
  
linux-python3-perf-6.1.41-1.ph5.x86_64.rpm | size : 196K , sha256 : ddfb1af0d1c16e33beaa4446ae1c1b10f51f1f0b01d9f2b5d75248e7f46ff3c5 , build time : Thu, 27 Jul 2023 21:43:58 UTC
  
linux-rt-6.1.41-1.ph5.x86_64.rpm | size : 32M , sha256 : ff39f50cb0ad82895cf633daa0257fe4eac5fec022804292e2cd70f064e9b14a , build time : Thu, 27 Jul 2023 23:13:22 UTC
  
linux-rt-devel-6.1.41-1.ph5.x86_64.rpm | size : 12M , sha256 : a775a781c08abcd08281ef03c003f3407d25d5a4fc7bb6658191d0369a289fd8 , build time : Thu, 27 Jul 2023 21:43:58 UTC
  
linux-rt-docs-6.1.41-1.ph5.x86_64.rpm | size : 9.2M , sha256 : 636bb5f3e6830c4cbe437529fb03b17124a1738f0e5b08c0c9a60d28d625e735 , build time : Thu, 27 Jul 2023 21:43:58 UTC
  
linux-secure-6.1.41-1.ph5.x86_64.rpm | size : 29M , sha256 : 537f2a85748ca9917b13f483568d344ffc70c107cdcff20f8363c791721cd88f , build time : Thu, 27 Jul 2023 23:12:09 UTC
  
linux-secure-devel-6.1.41-1.ph5.x86_64.rpm | size : 12M , sha256 : 5ac42668c3e4b90facd78b9c83ca9a3077fa0092da3e7dc0420157a12cf6b1c6 , build time : Thu, 27 Jul 2023 21:43:39 UTC
  
linux-secure-docs-6.1.41-1.ph5.x86_64.rpm | size : 9.3M , sha256 : f033a737a21f388745cd251faa5dce74313b167e77e2c11fbb9713594237c636 , build time : Thu, 27 Jul 2023 21:43:39 UTC
  
linux-tools-6.1.41-1.ph5.x86_64.rpm | size : 2.2M , sha256 : d7365ccd25ef495e3c9d0189508031e6b9a8e8fb091e28fc7971055dbe7b0915 , build time : Thu, 27 Jul 2023 21:43:58 UTC
  
linux-rt-6.1.41-1.ph5.x86_64.rpm | size : 32M , sha256 : ff39f50cb0ad82895cf633daa0257fe4eac5fec022804292e2cd70f064e9b14a , build time : Thu, 27 Jul 2023 23:13:22 UTC
  
linux-rt-devel-6.1.41-1.ph5.x86_64.rpm | size : 12M , sha256 : a775a781c08abcd08281ef03c003f3407d25d5a4fc7bb6658191d0369a289fd8 , build time : Thu, 27 Jul 2023 21:43:58 UTC
  
linux-rt-docs-6.1.41-1.ph5.x86_64.rpm | size : 9.2M , sha256 : 636bb5f3e6830c4cbe437529fb03b17124a1738f0e5b08c0c9a60d28d625e735 , build time : Thu, 27 Jul 2023 21:43:58 UTC
  
wireshark-4.0.7-1.ph5.x86_64.rpm | size : 26M , sha256 : 7046d1bf635dafd93ca23291a9bdcf198b018fe2f831dfb89814f3e5e45538b9 , build time : Thu, 27 Jul 2023 21:35:27 UTC
  
wireshark-devel-4.0.7-1.ph5.x86_64.rpm | size : 928K , sha256 : 405887c4df77670c02bf763826efd123556e92b26226d3c11a299d57384d89e4 , build time : Thu, 27 Jul 2023 21:35:27 UTC
  
linux-esx-6.1.41-1.ph5.x86_64.rpm | size : 17M , sha256 : 7bc9bb7f85ab1c88ef755fd09e0edb58803d1115d58117c57e6c5873bfc5e750 , build time : Thu, 27 Jul 2023 23:12:17 UTC
  
linux-esx-devel-6.1.41-1.ph5.x86_64.rpm | size : 12M , sha256 : 798f7cdfbc3b1eca3226e7ef3c56685d340ebd4407db986c7ecf1353454496c8 , build time : Thu, 27 Jul 2023 21:43:40 UTC
  
linux-esx-docs-6.1.41-1.ph5.x86_64.rpm | size : 9.3M , sha256 : a3728dd03bc71eebbf0041383c72684e284c5613654c111fe9a212f5a7699507 , build time : Thu, 27 Jul 2023 21:43:40 UTC
