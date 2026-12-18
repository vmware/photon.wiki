



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-4.0-1084

Type            : Security

Severity        : ['Critical', 'Important']

Issue date      : 2026-10-15

Affected Release: 4.0

## Details

Updates of ['httpd', 'pcre2'] packages of Photon OS have been released.
## Affected Packages

### Critical

httpd - ['[CVE-2026-56154](https://nvd.nist.gov/vuln/detail/CVE-2026-56154)', '[CVE-2026-59797](https://nvd.nist.gov/vuln/detail/CVE-2026-59797)', '[CVE-2026-57941](https://nvd.nist.gov/vuln/detail/CVE-2026-57941)']

### Important

httpd - ['[CVE-2026-63292](https://nvd.nist.gov/vuln/detail/CVE-2026-63292)', '[CVE-2026-47360](https://nvd.nist.gov/vuln/detail/CVE-2026-47360)', '[CVE-2026-48005](https://nvd.nist.gov/vuln/detail/CVE-2026-48005)', '[CVE-2026-46729](https://nvd.nist.gov/vuln/detail/CVE-2026-46729)', '[CVE-2026-63686](https://nvd.nist.gov/vuln/detail/CVE-2026-63686)', '[CVE-2026-73637](https://nvd.nist.gov/vuln/detail/CVE-2026-73637)', '[CVE-2026-56153](https://nvd.nist.gov/vuln/detail/CVE-2026-56153)', '[CVE-2026-63718](https://nvd.nist.gov/vuln/detail/CVE-2026-63718)', '[CVE-2026-63045](https://nvd.nist.gov/vuln/detail/CVE-2026-63045)', '[CVE-2026-59685](https://nvd.nist.gov/vuln/detail/CVE-2026-59685)']

pcre2 - ['[CVE-2026-89161](https://nvd.nist.gov/vuln/detail/CVE-2026-89161)', '[CVE-2026-89157](https://nvd.nist.gov/vuln/detail/CVE-2026-89157)']

## Solution

Update the affected packages (tdnf update package)

## Updated Packages Information

httpd-2.4.69-1.ph4.x86_64.rpm | size : 1.7M , sha256 : 0c42fcd97c3a7dd201cdc9dffc125fec99fab62808fb9cb3bda5ee712335fd65 , build time : Thu, 15 Oct 2026 09:47:59 UTC

httpd-devel-2.4.69-1.ph4.x86_64.rpm | size : 180K , sha256 : bda9952b1939d5bd990b14c4b2f349549f92f82782dbec94c79a3fb8fd3466a3 , build time : Thu, 15 Oct 2026 09:47:59 UTC

httpd-docs-2.4.69-1.ph4.x86_64.rpm | size : 4.2M , sha256 : 3d39056dde094fa394dfaf3b115f0c84ef6df994139d693dc0a4b853cbb0a412 , build time : Thu, 15 Oct 2026 09:47:59 UTC

httpd-tools-2.4.69-1.ph4.x86_64.rpm | size : 24K , sha256 : f34c7b423b93fb3a9773570761fc5d072ba043fbd9ceb751081e88e834cbfa15 , build time : Thu, 15 Oct 2026 09:47:59 UTC

pcre2-10.40-5.ph4.x86_64.rpm | size : 36K , sha256 : 55b85f324b96793d6c2de6ff0d066b74a6962b8bc81c58c9f208217eaf223c8d , build time : Thu, 15 Oct 2026 09:47:56 UTC

pcre2-devel-10.40-5.ph4.x86_64.rpm | size : 692K , sha256 : f222e3605459d9ea9ed6e2e39215d13febe270e66df9de61c145c00d26743cab , build time : Thu, 15 Oct 2026 09:47:56 UTC

pcre2-libs-10.40-5.ph4.x86_64.rpm | size : 472K , sha256 : f8ec3c3896eb7883f3218ea98ab3ccde52898a61ecb1c8401c7652b943f97756 , build time : Thu, 15 Oct 2026 09:47:56 UTC
