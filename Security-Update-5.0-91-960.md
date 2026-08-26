



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2026-5.0-91-0960
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2026-08-17
  
Affected Release: 5.0-91

## Details
  
Updates of ['coreutils', 'glib', 'rubygem-fluentd', 'alsa-lib', 'go'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
glib - ['[CVE-2026-58016](https://nvd.nist.gov/vuln/detail/CVE-2026-58016)']
  
rubygem-fluentd - ['[CVE-2026-44024](https://nvd.nist.gov/vuln/detail/CVE-2026-44024)']

### Important
  
coreutils - ['[CVE-2026-56392](https://nvd.nist.gov/vuln/detail/CVE-2026-56392)']
  
rubygem-fluentd - ['[CVE-2026-44160](https://nvd.nist.gov/vuln/detail/CVE-2026-44160)', '[CVE-2026-44161](https://nvd.nist.gov/vuln/detail/CVE-2026-44161)', '[CVE-2026-44025](https://nvd.nist.gov/vuln/detail/CVE-2026-44025)']
  
go - ['[CVE-2026-27145](https://nvd.nist.gov/vuln/detail/CVE-2026-27145)', '[CVE-2026-42504](https://nvd.nist.gov/vuln/detail/CVE-2026-42504)', '[CVE-2026-39822](https://nvd.nist.gov/vuln/detail/CVE-2026-39822)']

### Moderate
  
alsa-lib - ['[CVE-2026-56109](https://nvd.nist.gov/vuln/detail/CVE-2026-56109)']
  
go - ['[CVE-2026-42505](https://nvd.nist.gov/vuln/detail/CVE-2026-42505)', '[CVE-2026-42507](https://nvd.nist.gov/vuln/detail/CVE-2026-42507)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
coreutils-9.1-11.ph5.x86_64.rpm | size : 1.3M , sha256 : 134e4f931a174c321c950159b437fff1f8b316c09798544af2d995357f074dc0 , build time : Mon, 17 Aug 2026 06:12:40 UTC
  
coreutils-lang-9.1-11.ph5.x86_64.rpm | size : 1.6M , sha256 : 62a03d09c0ed968717e5446d4559247855980e1c1910f9c8c132c31692678a9a , build time : Mon, 17 Aug 2026 06:12:40 UTC
  
coreutils-minimal-9.1-11.ph5.x86_64.rpm | size : 32K , sha256 : bb5855dc642f7923817d9b8ddf764dfaa9f65db469b9ebc5c42c6490f1f8a74d , build time : Mon, 17 Aug 2026 06:12:40 UTC
  
coreutils-selinux-9.1-15.ph5.x86_64.rpm | size : 1.3M , sha256 : 763064e92396359b152fa401df10772d477e319d300cc89d4750d4208f66ea29 , build time : Mon, 17 Aug 2026 06:12:42 UTC
  
coreutils-selinux-lang-9.1-15.ph5.x86_64.rpm | size : 1.6M , sha256 : 11fc783399e8113a79cb6aa9a917dab3e43591cd8f23689297e93c809eeaa691 , build time : Mon, 17 Aug 2026 06:12:42 UTC
  
coreutils-selinux-minimal-9.1-15.ph5.x86_64.rpm | size : 32K , sha256 : 5b1646a207e89aaa0dbb74df2d48d9a28e3778403a3d1103eacdb36ceb6a3da7 , build time : Mon, 17 Aug 2026 06:12:42 UTC
  
glib-2.89.2-2.ph5.x86_64.rpm | size : 1.6M , sha256 : bad1bcde9b2ff9a86cb81f00f98506be57f6ce8880b3dbfb8aad33ced8506734 , build time : Mon, 17 Aug 2026 06:25:46 UTC
  
glib-devel-2.89.2-2.ph5.x86_64.rpm | size : 4.4M , sha256 : 96cf26a31e29412fcbd36aadb672af2534925557178aefbc5a0ccdabd2acd711 , build time : Mon, 17 Aug 2026 06:25:46 UTC
  
glib-networking-2.74.0-11.ph5.x86_64.rpm | size : 96K , sha256 : 2da5ae7933a990242c404ba55e5819b44e9326b41234e05f2c1d5eaae08f24b6 , build time : Mon, 17 Aug 2026 06:40:42 UTC
  
glib-networking-lang-2.74.0-11.ph5.x86_64.rpm | size : 104K , sha256 : 3aba22643d0c54731bf4a8c6cccd1211ce4d262e321f2b76e0a1ae7679904b38 , build time : Mon, 17 Aug 2026 06:40:42 UTC
  
glib-schemas-2.89.2-2.ph5.x86_64.rpm | size : 48K , sha256 : 2565177d677170abbbb2e822de673d7e5884c8e70ae00be63c832766cb3d1a79 , build time : Mon, 17 Aug 2026 06:25:46 UTC
  
rubygem-fluentd-1.19.3-2.ph5.noarch.rpm | size : 1.7M , sha256 : a958a18146a7ee8f43d1b5047359a8daa1347a2a4bcaac42317dfe14991f87a0 , build time : Mon, 17 Aug 2026 06:43:25 UTC
  
alsa-lib-1.2.8-7.ph5.x86_64.rpm | size : 512K , sha256 : 9cba1821565a07825ec0f262fde9064d7ba3c4ae31ad525372d893246f1e2db4 , build time : Mon, 17 Aug 2026 06:19:34 UTC
  
alsa-lib-devel-1.2.8-7.ph5.x86_64.rpm | size : 88K , sha256 : 07abe796f2143d08b8905d7a965bfb029491ef2f7473a147570fdbd9d61f5490 , build time : Mon, 17 Aug 2026 06:19:34 UTC
  
go-1.26.5-2.ph5.x86_64.rpm | size : 40M , sha256 : fd02e256931ee3b787d7a71768e43b136fc40475491f2317817d1f974eb5e860 , build time : Mon, 17 Aug 2026 06:19:35 UTC
