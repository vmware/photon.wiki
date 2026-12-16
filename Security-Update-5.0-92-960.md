



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-92-0960

Type            : Security

Severity        : ['Critical', 'Important', 'Moderate', 'Low']

Issue date      : 2026-08-17

Affected Release: 5.0-92

## Details

Updates of ['linux-esx', 'glib', 'go', 'python3-mako'] packages of Photon OS have been released.
## Affected Packages

### Critical

linux-esx - ['[CVE-2025-68741](https://nvd.nist.gov/vuln/detail/CVE-2025-68741)', '[CVE-2025-68341](https://nvd.nist.gov/vuln/detail/CVE-2025-68341)']

glib - ['[CVE-2026-58016](https://nvd.nist.gov/vuln/detail/CVE-2026-58016)']

### Important

linux-esx - ['[CVE-2025-68748](https://nvd.nist.gov/vuln/detail/CVE-2025-68748)', '[CVE-2025-68352](https://nvd.nist.gov/vuln/detail/CVE-2025-68352)']

glib - ['[CVE-2026-58012](https://nvd.nist.gov/vuln/detail/CVE-2026-58012)', '[CVE-2026-58013](https://nvd.nist.gov/vuln/detail/CVE-2026-58013)', '[CVE-2026-58015](https://nvd.nist.gov/vuln/detail/CVE-2026-58015)', '[CVE-2026-58010](https://nvd.nist.gov/vuln/detail/CVE-2026-58010)', '[CVE-2026-58011](https://nvd.nist.gov/vuln/detail/CVE-2026-58011)', '[CVE-2026-58014](https://nvd.nist.gov/vuln/detail/CVE-2026-58014)']

go - ['[BDSA-2026-9415](https://nvd.nist.gov/vuln/detail/BDSA-2026-9415)', '[BDSA-2026-17216](https://nvd.nist.gov/vuln/detail/BDSA-2026-17216)']

### Moderate

linux-esx - ['[CVE-2026-22989](https://nvd.nist.gov/vuln/detail/CVE-2026-22989)', '[CVE-2025-71151](https://nvd.nist.gov/vuln/detail/CVE-2025-71151)', '[CVE-2025-71153](https://nvd.nist.gov/vuln/detail/CVE-2025-71153)', '[CVE-2025-68744](https://nvd.nist.gov/vuln/detail/CVE-2025-68744)', '[CVE-2026-23000](https://nvd.nist.gov/vuln/detail/CVE-2026-23000)', '[CVE-2025-68356](https://nvd.nist.gov/vuln/detail/CVE-2025-68356)', '[CVE-2026-22996](https://nvd.nist.gov/vuln/detail/CVE-2026-22996)', '[CVE-2025-68338](https://nvd.nist.gov/vuln/detail/CVE-2025-68338)', '[CVE-2025-68361](https://nvd.nist.gov/vuln/detail/CVE-2025-68361)', '[CVE-2025-68348](https://nvd.nist.gov/vuln/detail/CVE-2025-68348)']

glib - ['[CVE-2026-15588](https://nvd.nist.gov/vuln/detail/CVE-2026-15588)']

go - ['[BDSA-2026-9540](https://nvd.nist.gov/vuln/detail/BDSA-2026-9540)']

python3-mako - ['[BDSA-2026-7424](https://nvd.nist.gov/vuln/detail/BDSA-2026-7424)']

### Low

linux-esx - ['[CVE-2025-71148](https://nvd.nist.gov/vuln/detail/CVE-2025-71148)', '[CVE-2025-68329](https://nvd.nist.gov/vuln/detail/CVE-2025-68329)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information

linux-esx-6.12.103-3.ph5.x86_64.rpm | size : 19M , sha256 : 1ebd025e0fea1d0cd53953fe437f17b475a49c2881b01392c17ae2b8a9cf460a , build time : Mon, 17 Aug 2026 06:31:02 UTC

linux-esx-devel-6.12.103-3.ph5.x86_64.rpm | size : 13M , sha256 : 0d6d5292316fff03928835d95c07f23834df768834539e869cf08e3e9c000302 , build time : Mon, 17 Aug 2026 06:31:02 UTC

linux-esx-docs-6.12.103-3.ph5.x86_64.rpm | size : 11M , sha256 : 862e0d2fe5dadc735bea4ab5d4c3e3c369aff4ba54bafbde05b5f22d34c2ef1e , build time : Mon, 17 Aug 2026 06:31:02 UTC

linux-esx-drivers-intel-i40e-2.30.18-1.0612103003.ph5.x86_64.rpm | size : 228K , sha256 : 4aa91836bed1835feb5cde3640a0b032660db21c36d6ddd1dc4348780c0db620 , build time : Mon, 17 Aug 2026 09:04:32 UTC

linux-esx-drivers-intel-i40e-docs-2.30.18-1.0612103003.ph5.x86_64.rpm | size : 40K , sha256 : d864bce945373b3175a7a048f1763d31af01a1099c4f63ad5244d664afcc8a3c , build time : Mon, 17 Aug 2026 09:04:32 UTC

linux-esx-drivers-intel-iavf-4.13.16-1.0612103003.ph5.x86_64.rpm | size : 100K , sha256 : 633a7934ca8318a178ed8ca707c04fa42f882b66ab63a4d419b1fca36792056e , build time : Mon, 17 Aug 2026 09:04:35 UTC

linux-esx-drivers-intel-iavf-docs-4.13.16-1.0612103003.ph5.x86_64.rpm | size : 20K , sha256 : 2c697ec2c4babe67cd405ddd26ca45b635a76387430ac825a2e1e436415eba0a , build time : Mon, 17 Aug 2026 09:04:35 UTC

linux-esx-drivers-intel-ice-2.3.10-1.0612103003.ph5.x86_64.rpm | size : 476K , sha256 : a069dd2239b9b1d1c8a8ab52813539d7cd4b9b7b1dc3c46cefeedfd7968939d8 , build time : Mon, 17 Aug 2026 09:04:50 UTC

linux-esx-drivers-intel-ice-docs-2.3.10-1.0612103003.ph5.x86_64.rpm | size : 52K , sha256 : 88b9c0c25c2520e16b203ff033003a2779dbc7a0151ceff3ece8dfef9fae1797 , build time : Mon, 17 Aug 2026 09:04:50 UTC

glib-2.89.2-2.ph5.x86_64.rpm | size : 1.6M , sha256 : bad1bcde9b2ff9a86cb81f00f98506be57f6ce8880b3dbfb8aad33ced8506734 , build time : Mon, 17 Aug 2026 06:25:46 UTC

glib-devel-2.89.2-2.ph5.x86_64.rpm | size : 4.4M , sha256 : 96cf26a31e29412fcbd36aadb672af2534925557178aefbc5a0ccdabd2acd711 , build time : Mon, 17 Aug 2026 06:25:46 UTC

glib-networking-2.74.0-11.ph5.x86_64.rpm | size : 96K , sha256 : 2da5ae7933a990242c404ba55e5819b44e9326b41234e05f2c1d5eaae08f24b6 , build time : Mon, 17 Aug 2026 06:40:42 UTC

glib-networking-lang-2.74.0-11.ph5.x86_64.rpm | size : 104K , sha256 : 3aba22643d0c54731bf4a8c6cccd1211ce4d262e321f2b76e0a1ae7679904b38 , build time : Mon, 17 Aug 2026 06:40:42 UTC

glib-schemas-2.89.2-2.ph5.x86_64.rpm | size : 48K , sha256 : 2565177d677170abbbb2e822de673d7e5884c8e70ae00be63c832766cb3d1a79 , build time : Mon, 17 Aug 2026 06:25:46 UTC

go-1.26.5-2.ph5.x86_64.rpm | size : 40M , sha256 : fd02e256931ee3b787d7a71768e43b136fc40475491f2317817d1f974eb5e860 , build time : Mon, 17 Aug 2026 06:19:35 UTC

python3-mako-1.3.12-2.ph5.noarch.rpm | size : 192K , sha256 : 8970661dfda6456d5952942b328d83a5e58eb5ff64d0209ebc5bc89dcbaff034 , build time : Mon, 17 Aug 2026 06:23:38 UTC
