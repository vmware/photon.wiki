



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-4.0-1111

Type            : Security

Severity        : ['Critical', 'Important', 'Moderate', 'Low']

Issue date      : 2026-11-20

Affected Release: 4.0

## Details

Updates of ['curl', 'nodejs', 'rubygem-activesupport'] packages of Photon OS have been released.
## Affected Packages

### Critical

curl - ['[BDSA-2026-37247](https://nvd.nist.gov/vuln/detail/BDSA-2026-37247)', '[BDSA-2026-37245](https://nvd.nist.gov/vuln/detail/BDSA-2026-37245)', '[BDSA-2026-37211](https://nvd.nist.gov/vuln/detail/BDSA-2026-37211)', '[BDSA-2026-37215](https://nvd.nist.gov/vuln/detail/BDSA-2026-37215)']

### Important

curl - ['[BDSA-2026-37222](https://nvd.nist.gov/vuln/detail/BDSA-2026-37222)', '[BDSA-2026-37183](https://nvd.nist.gov/vuln/detail/BDSA-2026-37183)', '[BDSA-2026-37251](https://nvd.nist.gov/vuln/detail/BDSA-2026-37251)', '[BDSA-2026-37255](https://nvd.nist.gov/vuln/detail/BDSA-2026-37255)']

nodejs - ['[CVE-2026-123874](https://nvd.nist.gov/vuln/detail/CVE-2026-123874)', '[CVE-2026-126051](https://nvd.nist.gov/vuln/detail/CVE-2026-126051)', '[BDSA-2026-38072](https://nvd.nist.gov/vuln/detail/BDSA-2026-38072)', '[CVE-2026-123863](https://nvd.nist.gov/vuln/detail/CVE-2026-123863)', '[CVE-2026-123864](https://nvd.nist.gov/vuln/detail/CVE-2026-123864)', '[CVE-2026-58043](https://nvd.nist.gov/vuln/detail/CVE-2026-58043)', '[CVE-2026-56846](https://nvd.nist.gov/vuln/detail/CVE-2026-56846)', '[CVE-2026-56848](https://nvd.nist.gov/vuln/detail/CVE-2026-56848)', '[CVE-2026-123866](https://nvd.nist.gov/vuln/detail/CVE-2026-123866)', '[CVE-2026-123872](https://nvd.nist.gov/vuln/detail/CVE-2026-123872)']

rubygem-activesupport - ['[CVE-2026-126080](https://nvd.nist.gov/vuln/detail/CVE-2026-126080)']

### Moderate

nodejs - ['[CVE-2026-123828](https://nvd.nist.gov/vuln/detail/CVE-2026-123828)', '[BDSA-2026-38069](https://nvd.nist.gov/vuln/detail/BDSA-2026-38069)', '[CVE-2026-123868](https://nvd.nist.gov/vuln/detail/CVE-2026-123868)', '[CVE-2026-58042](https://nvd.nist.gov/vuln/detail/CVE-2026-58042)']

### Low

nodejs - ['[BDSA-2026-38063](https://nvd.nist.gov/vuln/detail/BDSA-2026-38063)']

## Solution

Update the affected packages (tdnf update package)

## Updated Packages Information

curl-8.23.0-1.ph4.x86_64.rpm | size : 288K , sha256 : ea617be87b3c5819a96addcd852e91bf88e63c55af3416399d57a9795aaf297a , build time : Fri, 20 Nov 2026 09:49:14 UTC

curl-devel-8.23.0-1.ph4.x86_64.rpm | size : 772K , sha256 : dbb001a5739ab22722758a4df6cd9a20e8e9e222d8cb9ed26ecf0d69e1989b1b , build time : Fri, 20 Nov 2026 09:49:14 UTC

curl-libs-8.23.0-1.ph4.x86_64.rpm | size : 416K , sha256 : 35965f20097f38419c8aecb5a536a72892659e4e05707263b59a7b3aa7f74e55 , build time : Fri, 20 Nov 2026 09:49:14 UTC

nodejs-22.23.5-1.ph4.x86_64.rpm | size : 21M , sha256 : 05033013e33a18becb2de92576342b168ab7017702b717fbe4d1160f34532ab7 , build time : Fri, 20 Nov 2026 09:49:14 UTC

nodejs-devel-22.23.5-1.ph4.x86_64.rpm | size : 252K , sha256 : 3f0d8c46a6e635e0034fac4db2a3ac921cba24b53902d449a3e321b90669fd87 , build time : Fri, 20 Nov 2026 09:49:14 UTC

rubygem-activesupport-7.1.3.4-3.ph4.x86_64.rpm | size : 940K , sha256 : b7207361a8925acdf206d303ace6d755c660df5d938805a42a09ed113972c575 , build time : Fri, 20 Nov 2026 09:49:15 UTC
