



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2026-5.0-92-0763
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2026-02-16
  
Affected Release: 5.0-92

## Details
  
Updates of ['python3-wheel', 'glib', 'go', 'python-wheel', 'openjdk21'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
go - ['[CVE-2025-68121](https://nvd.nist.gov/vuln/detail/CVE-2025-68121)']

### Important
  
python3-wheel - ['[CVE-2022-40898](https://nvd.nist.gov/vuln/detail/CVE-2022-40898)']
  
go - ['[CVE-2025-58187](https://nvd.nist.gov/vuln/detail/CVE-2025-58187)', '[CVE-2025-61732](https://nvd.nist.gov/vuln/detail/CVE-2025-61732)', '[CVE-2025-61726](https://nvd.nist.gov/vuln/detail/CVE-2025-61726)', '[CVE-2025-61731](https://nvd.nist.gov/vuln/detail/CVE-2025-61731)', '[CVE-2025-47907](https://nvd.nist.gov/vuln/detail/CVE-2025-47907)', '[CVE-2025-61725](https://nvd.nist.gov/vuln/detail/CVE-2025-61725)', '[CVE-2025-58188](https://nvd.nist.gov/vuln/detail/CVE-2025-58188)', '[CVE-2025-61729](https://nvd.nist.gov/vuln/detail/CVE-2025-61729)', '[CVE-2025-61723](https://nvd.nist.gov/vuln/detail/CVE-2025-61723)', '[CVE-2025-68119](https://nvd.nist.gov/vuln/detail/CVE-2025-68119)']
  
python-wheel - ['[CVE-2022-40898](https://nvd.nist.gov/vuln/detail/CVE-2022-40898)']
  
openjdk21 - ['[CVE-2026-21932](https://nvd.nist.gov/vuln/detail/CVE-2026-21932)', '[CVE-2026-21945](https://nvd.nist.gov/vuln/detail/CVE-2026-21945)']

### Moderate
  
glib - ['[CVE-2026-1484](https://nvd.nist.gov/vuln/detail/CVE-2026-1484)']
  
go - ['[CVE-2025-58186](https://nvd.nist.gov/vuln/detail/CVE-2025-58186)', '[CVE-2025-58183](https://nvd.nist.gov/vuln/detail/CVE-2025-58183)', '[CVE-2025-58189](https://nvd.nist.gov/vuln/detail/CVE-2025-58189)', '[CVE-2025-47912](https://nvd.nist.gov/vuln/detail/CVE-2025-47912)', '[CVE-2025-58185](https://nvd.nist.gov/vuln/detail/CVE-2025-58185)', '[CVE-2025-61728](https://nvd.nist.gov/vuln/detail/CVE-2025-61728)', '[CVE-2025-61730](https://nvd.nist.gov/vuln/detail/CVE-2025-61730)', '[CVE-2025-61727](https://nvd.nist.gov/vuln/detail/CVE-2025-61727)', '[CVE-2025-47906](https://nvd.nist.gov/vuln/detail/CVE-2025-47906)', '[CVE-2025-61724](https://nvd.nist.gov/vuln/detail/CVE-2025-61724)']
  
openjdk21 - ['[CVE-2026-21925](https://nvd.nist.gov/vuln/detail/CVE-2026-21925)', '[CVE-2026-21933](https://nvd.nist.gov/vuln/detail/CVE-2026-21933)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
python3-wheel-0.37.1-4.ph5.noarch.rpm | size : 92K , sha256 : fd52b6633091a33ff4cecf374b3f3fbb4a521a7b897026756155f511b521ff9c , build time : Mon, 16 Feb 2026 11:23:49 UTC
  
glib-2.75.2-14.ph5.x86_64.rpm | size : 1.3M , sha256 : 0f9246c67877063d3e018782fb69fffbed9a28894b337cbb5d527ee0f5803a9c , build time : Mon, 16 Feb 2026 11:23:51 UTC
  
glib-devel-2.75.2-14.ph5.x86_64.rpm | size : 3.2M , sha256 : 295568024e408a12dcab2c7ecc45b4c9350a28c0a9f56dbc4607a284aac4462d , build time : Mon, 16 Feb 2026 11:23:51 UTC
  
glib-schemas-2.75.2-14.ph5.x86_64.rpm | size : 44K , sha256 : ec2e5d068633615acbf428b54c5ac0284564a0abea5d7ca274260502f9b3ea78 , build time : Mon, 16 Feb 2026 11:23:51 UTC
  
go-1.24.13-1.ph5.x86_64.rpm | size : 46M , sha256 : b45bd5239fcb937a9b24e065244f28dbb1da42dc730a26c706287074d7162a20 , build time : Mon, 16 Feb 2026 11:23:36 UTC
  
openjdk21-21.0.10-1.ph5.x86_64.rpm | size : 4.9M , sha256 : 2bbb69d175b708ed4a398bee411b031c9f377b4f019182cb3a9070e0d8509f2d , build time : Mon, 16 Feb 2026 12:07:42 UTC
  
openjdk21-doc-21.0.10-1.ph5.x86_64.rpm | size : 3.3M , sha256 : fe01e370f687b2443be0acd883965ecff689411c253595647415d5215d440558 , build time : Mon, 16 Feb 2026 12:07:42 UTC
  
openjdk21-jre-21.0.10-1.ph5.x86_64.rpm | size : 168M , sha256 : 5db963fe928360f42c4ef4eb038ca7074f6b3d9ca78c7cf081306c01103900fa , build time : Mon, 16 Feb 2026 12:07:42 UTC
  
openjdk21-src-21.0.10-1.ph5.x86_64.rpm | size : 47M , sha256 : bad785d79eaa4961d9f25d33f79584fbdf483c681da67d4c13871674989e9b58 , build time : Mon, 16 Feb 2026 12:07:42 UTC
