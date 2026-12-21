



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2025-5.0-91-0522

Type            : Security

Severity        : ['Critical', 'Important', 'Moderate']

Issue date      : 2025-05-14

Affected Release: 5.0-91

## Details

Updates of ['gnuplot', 'libsoup', 'redis'] packages of Photon OS have been released.
## Affected Packages

### Critical

libsoup - ['[CVE-2025-32911](https://nvd.nist.gov/vuln/detail/CVE-2025-32911)']

redis - ['[CVE-2024-46981](https://nvd.nist.gov/vuln/detail/CVE-2024-46981)']

### Important

libsoup - ['[CVE-2025-32049](https://nvd.nist.gov/vuln/detail/CVE-2025-32049)', '[CVE-2025-32906](https://nvd.nist.gov/vuln/detail/CVE-2025-32906)', '[CVE-2025-32908](https://nvd.nist.gov/vuln/detail/CVE-2025-32908)', '[CVE-2025-32913](https://nvd.nist.gov/vuln/detail/CVE-2025-32913)', '[CVE-2025-32914](https://nvd.nist.gov/vuln/detail/CVE-2025-32914)']

### Moderate

gnuplot - ['[CVE-2025-31177](https://nvd.nist.gov/vuln/detail/CVE-2025-31177)']

libsoup - ['[CVE-2025-2784](https://nvd.nist.gov/vuln/detail/CVE-2025-2784)', '[CVE-2025-32050](https://nvd.nist.gov/vuln/detail/CVE-2025-32050)', '[CVE-2025-32051](https://nvd.nist.gov/vuln/detail/CVE-2025-32051)', '[CVE-2025-32052](https://nvd.nist.gov/vuln/detail/CVE-2025-32052)', '[CVE-2025-32053](https://nvd.nist.gov/vuln/detail/CVE-2025-32053)', '[CVE-2025-32907](https://nvd.nist.gov/vuln/detail/CVE-2025-32907)', '[CVE-2025-32909](https://nvd.nist.gov/vuln/detail/CVE-2025-32909)', '[CVE-2025-32910](https://nvd.nist.gov/vuln/detail/CVE-2025-32910)', '[CVE-2025-32912](https://nvd.nist.gov/vuln/detail/CVE-2025-32912)', '[CVE-2025-4035](https://nvd.nist.gov/vuln/detail/CVE-2025-4035)', '[CVE-2025-46420](https://nvd.nist.gov/vuln/detail/CVE-2025-46420)', '[CVE-2025-46421](https://nvd.nist.gov/vuln/detail/CVE-2025-46421)']

## Solution

Update the affected packages (tdnf update package)

## Updated Packages Information

gnuplot-5.4.5-6.ph5.x86_64.rpm | size : 896K , sha256 : c6af7cff034d6e3f6b0ccdfd7963eb1dff2fa34abcc0e6c56cc3d1aa351ce6b8 , build time : Wed, 14 May 2025 12:39:41 UTC

libsoup-3.6.5-1.ph5.x86_64.rpm | size : 236K , sha256 : 7f68bc995ffdb68325e607360692622f85376d27396e6b9a95089756eb8457bf , build time : Wed, 14 May 2025 12:39:50 UTC

libsoup-devel-3.6.5-1.ph5.x86_64.rpm | size : 36K , sha256 : c3b7084cd918d2468195256d09e9e54ce533bf21ef100ce8e6a67de825b54e42 , build time : Wed, 14 May 2025 12:39:50 UTC

libsoup-lang-3.6.5-1.ph5.x86_64.rpm | size : 92K , sha256 : ade6d78019c90fbd01df320a97af17367d49e510f555dedd48cfda91ac963b9d , build time : Wed, 14 May 2025 12:39:50 UTC

redis-7.2.6-3.ph5.x86_64.rpm | size : 1.8M , sha256 : 4d944790c365fc70b76638c51342d01800119110cf88e5934dfe06ceff00108d , build time : Wed, 14 May 2025 12:39:46 UTC
