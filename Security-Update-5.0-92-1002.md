



# Important Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-92-1002

Type            : Security

Severity        : ['Important', 'Moderate', 'Low']

Issue date      : 2026-09-17

Affected Release: 5.0-92

## Details

Updates of ['linux-esx', 'linux', 'libxml2'] packages of Photon OS have been released.
## Affected Packages

### Important

linux-esx - ['[CVE-2026-52956](https://nvd.nist.gov/vuln/detail/CVE-2026-52956)', '[CVE-2026-43464](https://nvd.nist.gov/vuln/detail/CVE-2026-43464)', '[CVE-2026-45932](https://nvd.nist.gov/vuln/detail/CVE-2026-45932)']

linux - ['[CVE-2026-52956](https://nvd.nist.gov/vuln/detail/CVE-2026-52956)', '[CVE-2026-43464](https://nvd.nist.gov/vuln/detail/CVE-2026-43464)', '[CVE-2026-45932](https://nvd.nist.gov/vuln/detail/CVE-2026-45932)']

libxml2 - ['[CVE-2026-86139](https://nvd.nist.gov/vuln/detail/CVE-2026-86139)', '[CVE-2026-86138](https://nvd.nist.gov/vuln/detail/CVE-2026-86138)', '[CVE-2026-86144](https://nvd.nist.gov/vuln/detail/CVE-2026-86144)', '[CVE-2026-86143](https://nvd.nist.gov/vuln/detail/CVE-2026-86143)', '[CVE-2026-86140](https://nvd.nist.gov/vuln/detail/CVE-2026-86140)', '[CVE-2026-86142](https://nvd.nist.gov/vuln/detail/CVE-2026-86142)']

### Moderate

libxml2 - ['[CVE-2026-86137](https://nvd.nist.gov/vuln/detail/CVE-2026-86137)']

### Low

libxml2 - ['[CVE-2026-86141](https://nvd.nist.gov/vuln/detail/CVE-2026-86141)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux-esx', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information

linux-esx-6.12.109-5.ph5.x86_64.rpm | size : 19M , sha256 : 6cb58822ec8cbfbf6b15419f158fdd5fe91e55c0390b99d1e1d9820c0e944e53 , build time : Thu, 17 Sep 2026 12:47:13 UTC

linux-esx-devel-6.12.109-5.ph5.x86_64.rpm | size : 13M , sha256 : f408777a07cd6b069e606bb0461cfb1c6fdabead11b204ab2f6502a869a6a25a , build time : Thu, 17 Sep 2026 12:47:13 UTC

linux-esx-docs-6.12.109-5.ph5.x86_64.rpm | size : 11M , sha256 : c0d9853c930e65cdd49cb94101b2d8ac80db425f3537ea3f69e78f2c2ab6cc93 , build time : Thu, 17 Sep 2026 12:47:13 UTC

linux-6.12.109-5.ph5.x86_64.rpm | size : 52M , sha256 : efca858e46b89a4f1c84b98f7ad68337c79972b0e207a65f932e2fec2f05e8eb , build time : Thu, 17 Sep 2026 12:47:17 UTC

linux-devel-6.12.109-5.ph5.x86_64.rpm | size : 14M , sha256 : 843ab9286589f26cfb2662869f704dc62825de0a96f345d68c3b96db3fe8f195 , build time : Thu, 17 Sep 2026 12:47:17 UTC

linux-docs-6.12.109-5.ph5.x86_64.rpm | size : 11M , sha256 : 11313121fe58268acae14296bff6339601c5270b8625c3640863b3a35ef92e64 , build time : Thu, 17 Sep 2026 12:47:17 UTC

linux-drivers-gpu-6.12.109-5.ph5.x86_64.rpm | size : 7.7M , sha256 : 91e9c7e890f0aa6923295372a38d1577300914389bfa0741629395044b4f8d15 , build time : Thu, 17 Sep 2026 12:47:17 UTC

linux-drivers-sound-6.12.109-5.ph5.x86_64.rpm | size : 972K , sha256 : ac48f0e4303faa885e4514c2169aa536ff8efa99bfddcfafb3047ed58deccd94 , build time : Thu, 17 Sep 2026 12:47:17 UTC

linux-esx-6.12.109-5.ph5.x86_64.rpm | size : 19M , sha256 : 6cb58822ec8cbfbf6b15419f158fdd5fe91e55c0390b99d1e1d9820c0e944e53 , build time : Thu, 17 Sep 2026 12:47:13 UTC

linux-esx-devel-6.12.109-5.ph5.x86_64.rpm | size : 13M , sha256 : f408777a07cd6b069e606bb0461cfb1c6fdabead11b204ab2f6502a869a6a25a , build time : Thu, 17 Sep 2026 12:47:13 UTC

linux-esx-docs-6.12.109-5.ph5.x86_64.rpm | size : 11M , sha256 : c0d9853c930e65cdd49cb94101b2d8ac80db425f3537ea3f69e78f2c2ab6cc93 , build time : Thu, 17 Sep 2026 12:47:13 UTC

linux-python3-perf-6.12.109-5.ph5.x86_64.rpm | size : 1.7M , sha256 : d6ecfee4624927c3c5e2564cd193fc2a6a882e277a22af08ce817a7e4fc1dae2 , build time : Thu, 17 Sep 2026 12:47:17 UTC

linux-tools-6.12.109-5.ph5.x86_64.rpm | size : 2.4M , sha256 : 062a932ca45de8e2d1f213f826a79957935cd9ce10bc08ac5f0e1315c7622cdb , build time : Thu, 17 Sep 2026 12:47:17 UTC

libxml2-2.15.4-1.ph5.x86_64.rpm | size : 568K , sha256 : 90728608881595ceac6a7d6db22cbc59ad33733154e9ce90fd8c6cda46ad183c , build time : Thu, 17 Sep 2026 12:45:16 UTC

libxml2-devel-2.15.4-1.ph5.x86_64.rpm | size : 84K , sha256 : 4a85dc314c8cc773ee1b0263505173444f2bedddf98a2b10085fe9b44d5adc45 , build time : Thu, 17 Sep 2026 12:45:16 UTC
