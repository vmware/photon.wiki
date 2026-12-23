



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-90-0763

Type            : Security

Severity        : ['Critical', 'Important', 'Moderate']

Issue date      : 2026-02-16

Affected Release: 5.0-90

## Details

Updates of ['glib', 'go', 'linux', 'linux-esx', 'openjdk11', 'openjdk21', 'python-wheel', 'python3-wheel'] packages of Photon OS have been released.
## Affected Packages

### Critical

go - ['[CVE-2025-68121](https://nvd.nist.gov/vuln/detail/CVE-2025-68121)']

### Important

go - ['[CVE-2025-47907](https://nvd.nist.gov/vuln/detail/CVE-2025-47907)', '[CVE-2025-58187](https://nvd.nist.gov/vuln/detail/CVE-2025-58187)', '[CVE-2025-58188](https://nvd.nist.gov/vuln/detail/CVE-2025-58188)', '[CVE-2025-61723](https://nvd.nist.gov/vuln/detail/CVE-2025-61723)', '[CVE-2025-61725](https://nvd.nist.gov/vuln/detail/CVE-2025-61725)', '[CVE-2025-61726](https://nvd.nist.gov/vuln/detail/CVE-2025-61726)', '[CVE-2025-61729](https://nvd.nist.gov/vuln/detail/CVE-2025-61729)', '[CVE-2025-61731](https://nvd.nist.gov/vuln/detail/CVE-2025-61731)', '[CVE-2025-61732](https://nvd.nist.gov/vuln/detail/CVE-2025-61732)', '[CVE-2025-68119](https://nvd.nist.gov/vuln/detail/CVE-2025-68119)']

linux - ['[CVE-2024-25743](https://nvd.nist.gov/vuln/detail/CVE-2024-25743)', '[CVE-2025-68190](https://nvd.nist.gov/vuln/detail/CVE-2025-68190)']

linux-esx - ['[CVE-2024-25743](https://nvd.nist.gov/vuln/detail/CVE-2024-25743)', '[CVE-2025-68190](https://nvd.nist.gov/vuln/detail/CVE-2025-68190)']

openjdk11 - ['[CVE-2026-21932](https://nvd.nist.gov/vuln/detail/CVE-2026-21932)', '[CVE-2026-21945](https://nvd.nist.gov/vuln/detail/CVE-2026-21945)']

openjdk21 - ['[CVE-2026-21932](https://nvd.nist.gov/vuln/detail/CVE-2026-21932)', '[CVE-2026-21945](https://nvd.nist.gov/vuln/detail/CVE-2026-21945)']

python-wheel - ['[CVE-2022-40898](https://nvd.nist.gov/vuln/detail/CVE-2022-40898)']

python3-wheel - ['[CVE-2022-40898](https://nvd.nist.gov/vuln/detail/CVE-2022-40898)']

### Moderate

glib - ['[CVE-2026-1484](https://nvd.nist.gov/vuln/detail/CVE-2026-1484)']

go - ['[CVE-2025-47906](https://nvd.nist.gov/vuln/detail/CVE-2025-47906)', '[CVE-2025-47912](https://nvd.nist.gov/vuln/detail/CVE-2025-47912)', '[CVE-2025-58183](https://nvd.nist.gov/vuln/detail/CVE-2025-58183)', '[CVE-2025-58185](https://nvd.nist.gov/vuln/detail/CVE-2025-58185)', '[CVE-2025-58186](https://nvd.nist.gov/vuln/detail/CVE-2025-58186)', '[CVE-2025-58189](https://nvd.nist.gov/vuln/detail/CVE-2025-58189)', '[CVE-2025-61724](https://nvd.nist.gov/vuln/detail/CVE-2025-61724)', '[CVE-2025-61727](https://nvd.nist.gov/vuln/detail/CVE-2025-61727)', '[CVE-2025-61728](https://nvd.nist.gov/vuln/detail/CVE-2025-61728)', '[CVE-2025-61730](https://nvd.nist.gov/vuln/detail/CVE-2025-61730)']

linux - ['[CVE-2024-25742](https://nvd.nist.gov/vuln/detail/CVE-2024-25742)']

linux-esx - ['[CVE-2024-25742](https://nvd.nist.gov/vuln/detail/CVE-2024-25742)']

openjdk21 - ['[CVE-2026-21925](https://nvd.nist.gov/vuln/detail/CVE-2026-21925)', '[CVE-2026-21933](https://nvd.nist.gov/vuln/detail/CVE-2026-21933)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information

glib-2.75.2-14.ph5.x86_64.rpm | size : 1.3M , sha256 : 0f9246c67877063d3e018782fb69fffbed9a28894b337cbb5d527ee0f5803a9c , build time : Mon, 16 Feb 2026 11:23:51 UTC

glib-devel-2.75.2-14.ph5.x86_64.rpm | size : 3.2M , sha256 : 295568024e408a12dcab2c7ecc45b4c9350a28c0a9f56dbc4607a284aac4462d , build time : Mon, 16 Feb 2026 11:23:51 UTC

glib-schemas-2.75.2-14.ph5.x86_64.rpm | size : 44K , sha256 : ec2e5d068633615acbf428b54c5ac0284564a0abea5d7ca274260502f9b3ea78 , build time : Mon, 16 Feb 2026 11:23:51 UTC

go-1.24.13-1.ph5.x86_64.rpm | size : 46M , sha256 : b45bd5239fcb937a9b24e065244f28dbb1da42dc730a26c706287074d7162a20 , build time : Mon, 16 Feb 2026 11:23:36 UTC

linux-6.1.161-8.ph5.x86_64.rpm | size : 46M , sha256 : 9eff5608559498da8e7d4966f401ce6877cb15a28f5ee66b412414233ccc9f8d , build time : Mon, 16 Feb 2026 11:26:15 UTC

linux-devel-6.1.161-8.ph5.x86_64.rpm | size : 13M , sha256 : 7fd5f6359a4e4c65c15e2be2d065f77d75368a2edf8f2e9b6cec8ff82b0d3d64 , build time : Mon, 16 Feb 2026 11:26:15 UTC

linux-docs-6.1.161-8.ph5.x86_64.rpm | size : 9.3M , sha256 : 46ab25fcd978be2e70760bd19849c752d5b051a23a82208ed2ddb2d32a0a6c51 , build time : Mon, 16 Feb 2026 11:26:15 UTC

linux-drivers-gpu-6.1.161-8.ph5.x86_64.rpm | size : 5.2M , sha256 : 287ec985102d2f68ade8eebd586eec57405037e6eb9758ec3b606ae435394084 , build time : Mon, 16 Feb 2026 11:26:15 UTC

linux-drivers-sound-6.1.161-8.ph5.x86_64.rpm | size : 1016K , sha256 : 45203d1c8cf8d343489e0baddd0bf98a1a936b00058942a79f7e63e082ad7cb9 , build time : Mon, 16 Feb 2026 11:26:15 UTC

linux-python3-perf-6.1.161-8.ph5.x86_64.rpm | size : 220K , sha256 : 13ebf928d9ddf646b156d68c568d9dc1c43449f16d51c103d2a08d86663499c0 , build time : Mon, 16 Feb 2026 11:26:15 UTC

linux-tools-6.1.161-8.ph5.x86_64.rpm | size : 2.1M , sha256 : e1fa563cb548959a49fe562297eb6faacd8fd66b278c7532339cc26ac81d3d6a , build time : Mon, 16 Feb 2026 11:26:15 UTC

linux-esx-6.1.161-7.ph5.x86_64.rpm | size : 17M , sha256 : 99a909dbbba5657daa28fe7fb1656a6ea0387a54c59d7bb4bf2a3d7f1d018c5f , build time : Mon, 16 Feb 2026 11:26:15 UTC

linux-esx-devel-6.1.161-7.ph5.x86_64.rpm | size : 12M , sha256 : 932d5fcdd170d144fd4c25600bf24dbc91ca6f9ecf874b99b40bfc3fb0cc31e3 , build time : Mon, 16 Feb 2026 11:26:15 UTC

linux-esx-docs-6.1.161-7.ph5.x86_64.rpm | size : 9.3M , sha256 : d97527a1eafcc41a3c13f39c563065dd384ae263a823079684a5c6eff900b5d2 , build time : Mon, 16 Feb 2026 11:26:15 UTC

openjdk11-11.0.30-1.ph5.x86_64.rpm | size : 3.2M , sha256 : 9c09165a03fee0d40794bbbdc213b80c7c1e7a41f1f2332bd4ed3dfcf9072f77 , build time : Mon, 16 Feb 2026 11:31:14 UTC

openjdk11-doc-11.0.30-1.ph5.x86_64.rpm | size : 4.3M , sha256 : 6bea6c758d73d83a4e967b27f92a8826d09ee6111ef771f08c6c56511aa31d62 , build time : Mon, 16 Feb 2026 11:31:14 UTC

openjdk11-jre-11.0.30-1.ph5.x86_64.rpm | size : 159M , sha256 : 4f4e0f82daed7fb37022f2599d11dd07be8009e8020576716f3dace53e40019d , build time : Mon, 16 Feb 2026 11:31:14 UTC

openjdk11-src-11.0.30-1.ph5.x86_64.rpm | size : 50M , sha256 : 6c41bb20cb4066228e6ae27d0dcb199cfba31f815e0a53940d0aefcdb82f43a8 , build time : Mon, 16 Feb 2026 11:31:14 UTC

openjdk21-21.0.10-1.ph5.x86_64.rpm | size : 4.9M , sha256 : 2bbb69d175b708ed4a398bee411b031c9f377b4f019182cb3a9070e0d8509f2d , build time : Mon, 16 Feb 2026 12:07:42 UTC

openjdk21-doc-21.0.10-1.ph5.x86_64.rpm | size : 3.3M , sha256 : fe01e370f687b2443be0acd883965ecff689411c253595647415d5215d440558 , build time : Mon, 16 Feb 2026 12:07:42 UTC

openjdk21-jre-21.0.10-1.ph5.x86_64.rpm | size : 168M , sha256 : 5db963fe928360f42c4ef4eb038ca7074f6b3d9ca78c7cf081306c01103900fa , build time : Mon, 16 Feb 2026 12:07:42 UTC

openjdk21-src-21.0.10-1.ph5.x86_64.rpm | size : 47M , sha256 : bad785d79eaa4961d9f25d33f79584fbdf483c681da67d4c13871674989e9b58 , build time : Mon, 16 Feb 2026 12:07:42 UTC

python3-wheel-0.37.1-4.ph5.noarch.rpm | size : 92K , sha256 : fd52b6633091a33ff4cecf374b3f3fbb4a521a7b897026756155f511b521ff9c , build time : Mon, 16 Feb 2026 11:23:49 UTC
