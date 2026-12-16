



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-4.0-1116

Type            : Security

Severity        : ['Critical', 'Important', 'Moderate']

Issue date      : 2026-12-02

Affected Release: 4.0

## Details

Updates of ['krb5', 'nginx', 'linux', 'ruby'] packages of Photon OS have been released.
## Affected Packages

### Critical

linux - ['[CVE-2026-99362](https://nvd.nist.gov/vuln/detail/CVE-2026-99362)', '[CVE-2026-99544](https://nvd.nist.gov/vuln/detail/CVE-2026-99544)', '[CVE-2026-99590](https://nvd.nist.gov/vuln/detail/CVE-2026-99590)']

### Important

krb5 - ['[CVE-2026-119079](https://nvd.nist.gov/vuln/detail/CVE-2026-119079)', '[CVE-2026-112323](https://nvd.nist.gov/vuln/detail/CVE-2026-112323)', '[CVE-2026-112321](https://nvd.nist.gov/vuln/detail/CVE-2026-112321)', '[CVE-2026-112314](https://nvd.nist.gov/vuln/detail/CVE-2026-112314)', '[CVE-2026-112320](https://nvd.nist.gov/vuln/detail/CVE-2026-112320)', '[CVE-2026-112322](https://nvd.nist.gov/vuln/detail/CVE-2026-112322)']

nginx - ['[CVE-2026-123007](https://nvd.nist.gov/vuln/detail/CVE-2026-123007)']

linux - ['[CVE-2026-23231](https://nvd.nist.gov/vuln/detail/CVE-2026-23231)', '[CVE-2026-23340](https://nvd.nist.gov/vuln/detail/CVE-2026-23340)', '[CVE-2026-53036](https://nvd.nist.gov/vuln/detail/CVE-2026-53036)', '[CVE-2026-63847](https://nvd.nist.gov/vuln/detail/CVE-2026-63847)', '[CVE-2026-98707](https://nvd.nist.gov/vuln/detail/CVE-2026-98707)', '[CVE-2024-26669](https://nvd.nist.gov/vuln/detail/CVE-2024-26669)', '[CVE-2026-63846](https://nvd.nist.gov/vuln/detail/CVE-2026-63846)', '[CVE-2026-31675](https://nvd.nist.gov/vuln/detail/CVE-2026-31675)', '[CVE-2026-53330](https://nvd.nist.gov/vuln/detail/CVE-2026-53330)', '[CVE-2026-31678](https://nvd.nist.gov/vuln/detail/CVE-2026-31678)', '[CVE-2026-63848](https://nvd.nist.gov/vuln/detail/CVE-2026-63848)', '[CVE-2026-53375](https://nvd.nist.gov/vuln/detail/CVE-2026-53375)']

ruby - ['[CVE-2026-132825](https://nvd.nist.gov/vuln/detail/CVE-2026-132825)']

### Moderate

krb5 - ['[CVE-2026-112315](https://nvd.nist.gov/vuln/detail/CVE-2026-112315)', '[BDSA-2026-39991](https://nvd.nist.gov/vuln/detail/BDSA-2026-39991)', '[CVE-2026-112317](https://nvd.nist.gov/vuln/detail/CVE-2026-112317)']

linux - ['[CVE-2026-63962](https://nvd.nist.gov/vuln/detail/CVE-2026-63962)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information

krb5-1.17-16.ph4.x86_64.rpm | size : 1.2M , sha256 : 001cb4f628a65e9983305aa7d939c4b81085130d4dabbae101e296db6c9e1012 , build time : Wed, 02 Dec 2026 04:48:46 UTC

krb5-devel-1.17-16.ph4.x86_64.rpm | size : 132K , sha256 : e8c3072600f875133a6988abfca23cbf5802d83e8fc5b6a647c8f784a05a95ac , build time : Wed, 02 Dec 2026 04:48:46 UTC

krb5-lang-1.17-16.ph4.x86_64.rpm | size : 64K , sha256 : 2e500f973fba8441867543ffcad5f0dd142b9088301cc164b7bc91ef5fb1621e , build time : Wed, 02 Dec 2026 04:48:46 UTC

nginx-1.26.3-5.ph4.x86_64.rpm | size : 744K , sha256 : 8c1375bfccce0cf7db08594ab90ecf40a932c25f2092aa6e7bdb0d9b09d58b1f , build time : Wed, 02 Dec 2026 04:51:38 UTC

linux-5.10.275-1.ph4.x86_64.rpm | size : 32M , sha256 : 165f8a22fca3d03c0c99876705bf5ad3fa3ef7fda2c33da28e02f9e33cccd0c2 , build time : Wed, 02 Dec 2026 05:40:00 UTC

linux-devel-5.10.275-1.ph4.x86_64.rpm | size : 12M , sha256 : 360b16bb1314964335bf40d204052a19ec8b462ede6d199063c430a7f14125ea , build time : Wed, 02 Dec 2026 04:51:51 UTC

linux-docs-5.10.275-1.ph4.x86_64.rpm | size : 7.9M , sha256 : 92710e9517618b4dd40df0810f99b9bbe5efc405b09eb9f679673e0b18bbf7af , build time : Wed, 02 Dec 2026 04:51:51 UTC

linux-drivers-gpu-5.10.275-1.ph4.x86_64.rpm | size : 3.8M , sha256 : f6937c7f933a2ccc08bee0db23f10e779c223ec1c20cddba0b44c76596bdc05f , build time : Wed, 02 Dec 2026 04:51:51 UTC

linux-drivers-intel-sgx-5.10.275-1.ph4.x86_64.rpm | size : 80K , sha256 : d3ae48ba06c9643ca917ff82781ec4e218cae9abdcc79966c1ab32f8317bf176 , build time : Wed, 02 Dec 2026 04:51:51 UTC

linux-drivers-sound-5.10.275-1.ph4.x86_64.rpm | size : 684K , sha256 : 222387c22d8f14d9813fdc96f55f3f35f4ca9566ac72ed38d96f312855cc9811 , build time : Wed, 02 Dec 2026 04:51:51 UTC

linux-esx-5.10.275-1.ph4.x86_64.rpm | size : 14M , sha256 : c4a4fdb8ab4b5e0fad2aeda87c44c6b29f574456287b4f5bf40ae11cd4c4a759 , build time : Wed, 02 Dec 2026 05:40:01 UTC

linux-esx-devel-5.10.275-1.ph4.x86_64.rpm | size : 11M , sha256 : 8f4854b6d8626a3bc5af926a4e07bd561a1b45880ebb0ef9831c90b00fbef5e5 , build time : Wed, 02 Dec 2026 04:48:51 UTC

linux-esx-docs-5.10.275-1.ph4.x86_64.rpm | size : 7.9M , sha256 : c1e5b6495eb9294038b2513b2d8764a9a728b7ab6f52595de84cff469657ab2c , build time : Wed, 02 Dec 2026 04:48:51 UTC

linux-oprofile-5.10.275-1.ph4.x86_64.rpm | size : 84K , sha256 : cf7641161b7dd715515d135a70e83f8b3037146f1ea3d8c026b7bac8f4d88dcc , build time : Wed, 02 Dec 2026 04:51:51 UTC

linux-python3-perf-5.10.275-1.ph4.x86_64.rpm | size : 192K , sha256 : 7ba8767bed9ef74bc1f8ace2d7f25a62ec3ba4b98243af8434efee49f53fb482 , build time : Wed, 02 Dec 2026 04:51:51 UTC

linux-secure-5.10.275-1.ph4.x86_64.rpm | size : 26M , sha256 : 52c8f7dc77f35e1409593da98c031af1aaf88c0f8974d03aa30753c7dd7f3f22 , build time : Wed, 02 Dec 2026 05:39:44 UTC

linux-secure-devel-5.10.275-1.ph4.x86_64.rpm | size : 12M , sha256 : e5ac835bd8bf5a74821d66d3b289c7744c48d4aaa23083e8f44312795015393e , build time : Wed, 02 Dec 2026 04:48:51 UTC

linux-secure-docs-5.10.275-1.ph4.x86_64.rpm | size : 7.9M , sha256 : 8166c5a9c791933681a5558c77566e0d37d36f1ad382803d9edcd6199e169228 , build time : Wed, 02 Dec 2026 04:48:51 UTC

linux-tools-5.10.275-1.ph4.x86_64.rpm | size : 1.7M , sha256 : c2a812185358265d556907be4dd1b62e7ac91a0e4cdbf460a9783bff708884a7 , build time : Wed, 02 Dec 2026 04:51:51 UTC

ruby-2.7.4-21.ph4.x86_64.rpm | size : 9.2M , sha256 : cadd05d64b86b1f8c1c47692701250c71b866e4646caadb02f3033b7a3185fa6 , build time : Wed, 02 Dec 2026 04:48:47 UTC

ruby-devel-2.7.4-21.ph4.x86_64.rpm | size : 12K , sha256 : 7616be18939d54483be400f39cb3b801ba77f6764e35a6ebf8f57835bc82df68 , build time : Wed, 02 Dec 2026 04:48:47 UTC
