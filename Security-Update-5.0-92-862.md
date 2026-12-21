



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-92-0862

Type            : Security

Severity        : ['Critical', 'Important', 'Moderate', 'Low']

Issue date      : 2026-06-03

Affected Release: 5.0-92

## Details

Updates of ['expat', 'python3', 'python3-pip', 'unbound', 'wireshark'] packages of Photon OS have been released.
## Affected Packages

### Critical

unbound - ['[CVE-2026-33278](https://nvd.nist.gov/vuln/detail/CVE-2026-33278)', '[CVE-2026-42960](https://nvd.nist.gov/vuln/detail/CVE-2026-42960)']

### Important

expat - ['[CVE-2026-45186](https://nvd.nist.gov/vuln/detail/CVE-2026-45186)']

python3 - ['[CVE-2026-3087](https://nvd.nist.gov/vuln/detail/CVE-2026-3087)', '[CVE-2026-6100](https://nvd.nist.gov/vuln/detail/CVE-2026-6100)']

wireshark - ['[CVE-2026-5654](https://nvd.nist.gov/vuln/detail/CVE-2026-5654)', '[CVE-2026-5657](https://nvd.nist.gov/vuln/detail/CVE-2026-5657)', '[CVE-2026-6519](https://nvd.nist.gov/vuln/detail/CVE-2026-6519)', '[CVE-2026-6868](https://nvd.nist.gov/vuln/detail/CVE-2026-6868)', '[CVE-2026-7375](https://nvd.nist.gov/vuln/detail/CVE-2026-7375)']

### Moderate

python3 - ['[CVE-2026-2297](https://nvd.nist.gov/vuln/detail/CVE-2026-2297)', '[CVE-2026-6019](https://nvd.nist.gov/vuln/detail/CVE-2026-6019)', '[CVE-2026-6357](https://nvd.nist.gov/vuln/detail/CVE-2026-6357)']

python3-pip - ['[CVE-2026-6357](https://nvd.nist.gov/vuln/detail/CVE-2026-6357)']

wireshark - ['[CVE-2026-5401](https://nvd.nist.gov/vuln/detail/CVE-2026-5401)', '[CVE-2026-6521](https://nvd.nist.gov/vuln/detail/CVE-2026-6521)', '[CVE-2026-6522](https://nvd.nist.gov/vuln/detail/CVE-2026-6522)', '[CVE-2026-6523](https://nvd.nist.gov/vuln/detail/CVE-2026-6523)', '[CVE-2026-6524](https://nvd.nist.gov/vuln/detail/CVE-2026-6524)', '[CVE-2026-6526](https://nvd.nist.gov/vuln/detail/CVE-2026-6526)', '[CVE-2026-6530](https://nvd.nist.gov/vuln/detail/CVE-2026-6530)', '[CVE-2026-6533](https://nvd.nist.gov/vuln/detail/CVE-2026-6533)', '[CVE-2026-6867](https://nvd.nist.gov/vuln/detail/CVE-2026-6867)', '[CVE-2026-6870](https://nvd.nist.gov/vuln/detail/CVE-2026-6870)']

### Low

python3 - ['[CVE-2025-13462](https://nvd.nist.gov/vuln/detail/CVE-2025-13462)']

python3-pip - ['[CVE-2026-3219](https://nvd.nist.gov/vuln/detail/CVE-2026-3219)']

## Solution

Update the affected packages (tdnf update package)

## Updated Packages Information

expat-2.8.1-1.ph5.x86_64.rpm | size : 28K , sha256 : df89d7196d359dcb82eb341e98a756348db7d3937a7f0219923ba739d7bf9602 , build time : Wed, 03 Jun 2026 08:30:46 UTC

expat-devel-2.8.1-1.ph5.x86_64.rpm | size : 32K , sha256 : 1af8cb2d19b5058a1fdbd3ad3f927857d3e1d48368d6d8eb7a48685e77c6de85 , build time : Wed, 03 Jun 2026 08:30:46 UTC

expat-docs-2.8.1-1.ph5.x86_64.rpm | size : 40K , sha256 : e6a9e93400546ed68a0a4b13a37d63209f2c9658fdf6a1feda228917f0ae95fe , build time : Wed, 03 Jun 2026 08:30:46 UTC

expat-libs-2.8.1-1.ph5.x86_64.rpm | size : 80K , sha256 : da2c6a5182ac32d93e7bcfbaa445a0dc3e282e52f423d1aa4d64469b50fc7d48 , build time : Wed, 03 Jun 2026 08:30:46 UTC

python3-3.14.5-1.ph5.x86_64.rpm | size : 1.9M , sha256 : 398d63f236feff0464ab83cc550dc8ab97e9d089ab59fa3381c9b87a3bb598ff , build time : Wed, 03 Jun 2026 10:03:48 UTC

python3-curses-3.14.5-1.ph5.x86_64.rpm | size : 72K , sha256 : 84516090058e0aa9af74c6e0bb4417ec98bab6006be564d522d83eb67dc33e5a , build time : Wed, 03 Jun 2026 10:03:48 UTC

python3-devel-3.14.5-1.ph5.x86_64.rpm | size : 376K , sha256 : a6aab62f63fcad91ffd7dc657f2f421b03b7a21202f40386daffb13c4e7dab97 , build time : Wed, 03 Jun 2026 10:03:48 UTC

python3-libs-3.14.5-1.ph5.x86_64.rpm | size : 38M , sha256 : df249eef3c24cfbddc1028e6b7d4ed4e32dbf0d6ba3eddfc14b5aeb7364f6c42 , build time : Wed, 03 Jun 2026 10:03:48 UTC

python3-macros-3.14.5-1.ph5.noarch.rpm | size : 24K , sha256 : 920164c504c60dea0dafa00e825ee66a3954fcd9e0593a363fd66df5e662ab3d , build time : Wed, 03 Jun 2026 10:03:48 UTC

python3-test-3.14.5-1.ph5.x86_64.rpm | size : 4.5M , sha256 : 83ff25783ddfa53d08fa559bf6cf789bb3794e78f41c5c7e43f8c34ced5032d9 , build time : Wed, 03 Jun 2026 10:03:48 UTC

python3-xml-3.14.5-1.ph5.x86_64.rpm | size : 108K , sha256 : ca65599bad01a0c8b9d2f2f5fdf3cc9ebe6262003db68a90ef6f94cd11ff9aa5 , build time : Wed, 03 Jun 2026 10:03:48 UTC

python3-pip-26.1.1-1.ph5.noarch.rpm | size : 2.6M , sha256 : eef7db5bbd4f9c0c6b19d5c4921ac44126f983a21e06ea2af2e057e424e1b547 , build time : Wed, 03 Jun 2026 10:44:04 UTC

python3-pip-wheel-26.1.1-1.ph5.noarch.rpm | size : 1.7M , sha256 : 6466c872d2068b7d05f611c233ffd8b0f4546d3473a588150cc55810a5cc4ea0 , build time : Wed, 03 Jun 2026 10:44:04 UTC

unbound-1.25.1-1.ph5.x86_64.rpm | size : 932K , sha256 : 1c798335858f53666844f3bfdd9ef5cd056ad422869ad505ee814f15f8cdf38f , build time : Wed, 03 Jun 2026 08:32:39 UTC

unbound-devel-1.25.1-1.ph5.x86_64.rpm | size : 20K , sha256 : 8c090fb56b626897e75d272b45f6d1a2d90fc481032147d11b0946741f3489e6 , build time : Wed, 03 Jun 2026 08:32:39 UTC

unbound-docs-1.25.1-1.ph5.x86_64.rpm | size : 92K , sha256 : c09fce2e021a92269e57e58103c0281b319f00f7f7c28adf6b7609b19b0677b2 , build time : Wed, 03 Jun 2026 08:32:39 UTC

wireshark-4.6.6-1.ph5.x86_64.rpm | size : 30M , sha256 : 8c37d36eb46c89b2f7dbd36ceeea4e96db7164d91cea0a5010f4b81cf55c8cb2 , build time : Wed, 03 Jun 2026 08:32:23 UTC

wireshark-devel-4.6.6-1.ph5.x86_64.rpm | size : 120K , sha256 : 57d3004093b6bebf765fe58ad9ee477eb67dc90ce4e7a2a3f5d52f8c201b6965 , build time : Wed, 03 Jun 2026 08:32:23 UTC
