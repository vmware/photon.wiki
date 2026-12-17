



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-90-1056

Type            : Security

Severity        : ['Critical', 'Important']

Issue date      : 2026-10-28

Affected Release: 5.0-90

## Details

Updates of ['httpd', 'mysql'] packages of Photon OS have been released.
## Affected Packages

### Critical

httpd - ['[CVE-2026-56154](https://nvd.nist.gov/vuln/detail/CVE-2026-56154)']

### Important

httpd - ['[CVE-2026-48005](https://nvd.nist.gov/vuln/detail/CVE-2026-48005)', '[CVE-2026-47360](https://nvd.nist.gov/vuln/detail/CVE-2026-47360)', '[CVE-2026-63718](https://nvd.nist.gov/vuln/detail/CVE-2026-63718)', '[CVE-2026-56153](https://nvd.nist.gov/vuln/detail/CVE-2026-56153)', '[CVE-2026-46729](https://nvd.nist.gov/vuln/detail/CVE-2026-46729)', '[CVE-2026-63045](https://nvd.nist.gov/vuln/detail/CVE-2026-63045)', '[CVE-2026-63686](https://nvd.nist.gov/vuln/detail/CVE-2026-63686)']

mysql - ['[CVE-2026-60314](https://nvd.nist.gov/vuln/detail/CVE-2026-60314)', '[CVE-2026-60163](https://nvd.nist.gov/vuln/detail/CVE-2026-60163)', '[CVE-2026-60315](https://nvd.nist.gov/vuln/detail/CVE-2026-60315)', '[CVE-2026-61094](https://nvd.nist.gov/vuln/detail/CVE-2026-61094)', '[CVE-2026-70724](https://nvd.nist.gov/vuln/detail/CVE-2026-70724)', '[CVE-2026-60592](https://nvd.nist.gov/vuln/detail/CVE-2026-60592)', '[CVE-2026-60316](https://nvd.nist.gov/vuln/detail/CVE-2026-60316)', '[CVE-2026-60725](https://nvd.nist.gov/vuln/detail/CVE-2026-60725)']

## Solution

Update the affected packages (tdnf update package)

## Updated Packages Information

httpd-2.4.69-0.0.1.ph5.x86_64.rpm | size : 1.7M , sha256 : 25c3392de165646e1ab05ae58d4bc2d1e2b2d001adcc6daf4c84f86672fc99e0 , build time : Tue, 27 Oct 2026 22:41:00 UTC

httpd-devel-2.4.69-0.0.1.ph5.x86_64.rpm | size : 180K , sha256 : fa5044ac535fda4a9b24447d86e34cf0d28919c3d3e22db60139187e228c4754 , build time : Tue, 27 Oct 2026 22:41:00 UTC

httpd-docs-2.4.69-0.0.1.ph5.x86_64.rpm | size : 4.2M , sha256 : 04ff7062a445c115ab64be5f6e8f80f5cd582483dbf1b2adf37adb9c8b0d91d2 , build time : Tue, 27 Oct 2026 22:41:00 UTC

httpd-tools-2.4.69-0.0.1.ph5.x86_64.rpm | size : 24K , sha256 : fa058f18b0a213221d8d3b374f998a41d59aa2b373fe699fe9f5e7826bdd8a96 , build time : Tue, 27 Oct 2026 22:41:00 UTC

mysql-8.4.13-0.0.1.ph5.x86_64.rpm | size : 30M , sha256 : 88fd23111dbd20d50f2f27aa91fcb6035ab81b59433d2ce92acec216b9c4fa85 , build time : Tue, 27 Oct 2026 22:41:00 UTC

mysql-devel-8.4.13-0.0.1.ph5.x86_64.rpm | size : 96K , sha256 : bf5fc3f072f3dbdd080bf94f185f0666e1a84fde59e81d79cb1ada95d5442eb9 , build time : Tue, 27 Oct 2026 22:41:00 UTC

mysql-icu-data-files-8.4.13-0.0.1.ph5.x86_64.rpm | size : 12K , sha256 : 89d7dfaf6fe4dc7aca27b05167ee3189a84e6aaed3ded89c89ed2e2a5e7bc8ca , build time : Tue, 27 Oct 2026 22:41:00 UTC
