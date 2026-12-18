



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-91-0864

Type            : Security

Severity        : ['Critical', 'Important', 'Moderate']

Issue date      : 2026-06-04

Affected Release: 5.0-91

## Details

Updates of ['linux', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Critical

linux - ['[CVE-2026-43414](https://nvd.nist.gov/vuln/detail/CVE-2026-43414)', '[CVE-2025-68359](https://nvd.nist.gov/vuln/detail/CVE-2025-68359)']

linux-esx - ['[CVE-2026-43414](https://nvd.nist.gov/vuln/detail/CVE-2026-43414)', '[CVE-2025-68359](https://nvd.nist.gov/vuln/detail/CVE-2025-68359)']

### Important

linux - ['[CVE-2026-43500](https://nvd.nist.gov/vuln/detail/CVE-2026-43500)', '[CVE-2026-43494](https://nvd.nist.gov/vuln/detail/CVE-2026-43494)', '[CVE-2026-23171](https://nvd.nist.gov/vuln/detail/CVE-2026-23171)', '[CVE-2026-31486](https://nvd.nist.gov/vuln/detail/CVE-2026-31486)', '[BDSA-2026-9774](https://nvd.nist.gov/vuln/detail/BDSA-2026-9774)', '[CVE-2026-31613](https://nvd.nist.gov/vuln/detail/CVE-2026-31613)']

linux-esx - ['[CVE-2026-43500](https://nvd.nist.gov/vuln/detail/CVE-2026-43500)', '[CVE-2026-23272](https://nvd.nist.gov/vuln/detail/CVE-2026-23272)', '[CVE-2026-43494](https://nvd.nist.gov/vuln/detail/CVE-2026-43494)', '[CVE-2026-23171](https://nvd.nist.gov/vuln/detail/CVE-2026-23171)', '[CVE-2026-31486](https://nvd.nist.gov/vuln/detail/CVE-2026-31486)', '[BDSA-2026-9774](https://nvd.nist.gov/vuln/detail/BDSA-2026-9774)']

### Moderate

linux - ['[CVE-2026-31420](https://nvd.nist.gov/vuln/detail/CVE-2026-31420)', '[CVE-2026-46158](https://nvd.nist.gov/vuln/detail/CVE-2026-46158)', '[CVE-2026-23394](https://nvd.nist.gov/vuln/detail/CVE-2026-23394)', '[CVE-2026-31560](https://nvd.nist.gov/vuln/detail/CVE-2026-31560)', '[CVE-2025-68251](https://nvd.nist.gov/vuln/detail/CVE-2025-68251)', '[CVE-2026-46170](https://nvd.nist.gov/vuln/detail/CVE-2026-46170)']

linux-esx - ['[CVE-2026-46158](https://nvd.nist.gov/vuln/detail/CVE-2026-46158)', '[CVE-2026-31420](https://nvd.nist.gov/vuln/detail/CVE-2026-31420)', '[CVE-2026-23394](https://nvd.nist.gov/vuln/detail/CVE-2026-23394)', '[CVE-2026-31560](https://nvd.nist.gov/vuln/detail/CVE-2026-31560)', '[CVE-2025-68251](https://nvd.nist.gov/vuln/detail/CVE-2025-68251)', '[CVE-2026-46170](https://nvd.nist.gov/vuln/detail/CVE-2026-46170)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information

linux-6.12.92-1.ph5.x86_64.rpm | size : 52M , sha256 : 66710e79f0f9dd44fa7a1c9582e831961ab5411618a1fb97036e5c7ec675abd8 , build time : Thu, 04 Jun 2026 09:48:09 UTC

linux-devel-6.12.92-1.ph5.x86_64.rpm | size : 14M , sha256 : 667b95c1a95ea7310cf64dcf55c1beb2cc596a13526b0ee7c52a69ff1da4fa3e , build time : Thu, 04 Jun 2026 09:48:09 UTC

linux-docs-6.12.92-1.ph5.x86_64.rpm | size : 11M , sha256 : 27ec28c87cdc9a55ac89a81bdefc19c0dfcf3df61fd493499738ba5e45a3cdd5 , build time : Thu, 04 Jun 2026 09:48:09 UTC

linux-drivers-gpu-6.12.92-1.ph5.x86_64.rpm | size : 7.9M , sha256 : fd5a838464193d63d8acb415cb85c0cbc1f381540ab3ae6687d6abf1b41567e5 , build time : Thu, 04 Jun 2026 09:48:09 UTC

linux-drivers-sound-6.12.92-1.ph5.x86_64.rpm | size : 972K , sha256 : 9c922070a8003730da7387ad6f3669c063a5917484b5caa9af20726326b87ca6 , build time : Thu, 04 Jun 2026 09:48:09 UTC

linux-esx-6.12.92-1.ph5.x86_64.rpm | size : 19M , sha256 : 30cc0b9eaacfb3c0ae529bee9a380536efeda4eec7d008befba05cadf4880227 , build time : Thu, 04 Jun 2026 11:33:41 UTC

linux-esx-devel-6.12.92-1.ph5.x86_64.rpm | size : 13M , sha256 : a00a887467161bbf85ade4926cb15a32b18da986991b79a600eb2d1fd847b2a1 , build time : Thu, 04 Jun 2026 11:33:41 UTC

linux-esx-docs-6.12.92-1.ph5.x86_64.rpm | size : 11M , sha256 : 961613b36fe0ead45aee484c6b0cdca661710e8ad09d2c71f25d761fb2caa527 , build time : Thu, 04 Jun 2026 11:33:41 UTC

linux-python3-perf-6.12.92-1.ph5.x86_64.rpm | size : 1.7M , sha256 : b38d88fc08b4d035871c86e6e198b50c35be9e442ec97065e5f8016decedef00 , build time : Thu, 04 Jun 2026 09:48:09 UTC

linux-tools-6.12.92-1.ph5.x86_64.rpm | size : 2.4M , sha256 : b9f9dd4b0a993c1bcb2040fef3535e3beedc8b837e93ef145efdb19a588d6c01 , build time : Thu, 04 Jun 2026 09:48:09 UTC

linux-6.1.175-2.ph5.x86_64.rpm | size : 46M , sha256 : 2b62cd948a6d66efaac7fe629c7249b242ebd38ef4ff99a822fc9ec7803ae687 , build time : Thu, 04 Jun 2026 07:50:18 UTC

linux-devel-6.1.175-2.ph5.x86_64.rpm | size : 13M , sha256 : c6d6439e07dae2de4bd4fd207959fa9720af91c9a9743301451a2ca459937f93 , build time : Thu, 04 Jun 2026 07:50:18 UTC

linux-docs-6.1.175-2.ph5.x86_64.rpm | size : 9.3M , sha256 : 2920f7615b3909050fd36686dd4512558ac9e48d97516aee4305d9b3880239c5 , build time : Thu, 04 Jun 2026 07:50:18 UTC

linux-drivers-gpu-6.1.175-2.ph5.x86_64.rpm | size : 5.2M , sha256 : 0782cf914015f3b763c555018647df84bc90ef546c8b5671d8aed7e268028742 , build time : Thu, 04 Jun 2026 07:50:18 UTC

linux-drivers-sound-6.1.175-2.ph5.x86_64.rpm | size : 1016K , sha256 : 06005f19fcf27fcd46626fe83b66a5c81422782393cbc4b37997c8a27922de4f , build time : Thu, 04 Jun 2026 07:50:18 UTC

linux-esx-6.1.175-2.ph5.x86_64.rpm | size : 17M , sha256 : cfb2a27ff02fc5bc87f77e707f29885182bde4f59bdc96c7af235775f6310dbb , build time : Thu, 04 Jun 2026 07:50:17 UTC

linux-esx-devel-6.1.175-2.ph5.x86_64.rpm | size : 12M , sha256 : 37f0fc43e5c8cead79bc6abf7b8632a1aa1afe3f9acb808d451bde559ced84c6 , build time : Thu, 04 Jun 2026 07:50:17 UTC

linux-esx-docs-6.1.175-2.ph5.x86_64.rpm | size : 9.3M , sha256 : 7030a93aa040235728c669004c607ebed5df7dff650c41a82e7692fb9e698010 , build time : Thu, 04 Jun 2026 07:50:17 UTC

linux-rt-6.1.175-2.ph5.x86_64.rpm | size : 33M , sha256 : c44417420220f3266702d88e1e5410fa1f390fa72309956f427251f6da006b08 , build time : Thu, 04 Jun 2026 07:50:25 UTC

linux-rt-devel-6.1.175-2.ph5.x86_64.rpm | size : 12M , sha256 : 4f8408f42b734bbb897d6538e4be95bc20aa8418240af53e58121e99fd415119 , build time : Thu, 04 Jun 2026 07:50:25 UTC

linux-rt-docs-6.1.175-2.ph5.x86_64.rpm | size : 9.3M , sha256 : 2c0f53c1e8701e992b3c67f8824f86c25b15bef60a0dbc0e4d723ff687463e1a , build time : Thu, 04 Jun 2026 07:50:25 UTC

linux-rt-stalld-ebpf-plugin-6.1.175-2.ph5.x86_64.rpm | size : 84K , sha256 : b85c53837896327e4f37c7918833b4ea31324e383d8439ad0af2deadd09d434b , build time : Thu, 04 Jun 2026 07:50:25 UTC

linux-esx-6.1.175-2.ph5.x86_64.rpm | size : 17M , sha256 : cfb2a27ff02fc5bc87f77e707f29885182bde4f59bdc96c7af235775f6310dbb , build time : Thu, 04 Jun 2026 07:50:17 UTC

linux-esx-devel-6.1.175-2.ph5.x86_64.rpm | size : 12M , sha256 : 37f0fc43e5c8cead79bc6abf7b8632a1aa1afe3f9acb808d451bde559ced84c6 , build time : Thu, 04 Jun 2026 07:50:17 UTC

linux-esx-docs-6.1.175-2.ph5.x86_64.rpm | size : 9.3M , sha256 : 7030a93aa040235728c669004c607ebed5df7dff650c41a82e7692fb9e698010 , build time : Thu, 04 Jun 2026 07:50:17 UTC
