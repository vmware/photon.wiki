



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-91-0973

Type            : Security

Severity        : ['Critical', 'Moderate']

Issue date      : 2026-08-25

Affected Release: 5.0-91

## Details

Updates of ['python3-pyOpenSSL', 'linux', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Critical

linux - ['[CVE-2026-64066](https://nvd.nist.gov/vuln/detail/CVE-2026-64066)', '[CVE-2026-64067](https://nvd.nist.gov/vuln/detail/CVE-2026-64067)', '[CVE-2026-64068](https://nvd.nist.gov/vuln/detail/CVE-2026-64068)', '[CVE-2026-64024](https://nvd.nist.gov/vuln/detail/CVE-2026-64024)', '[CVE-2026-63979](https://nvd.nist.gov/vuln/detail/CVE-2026-63979)']

linux-esx - ['[CVE-2026-64066](https://nvd.nist.gov/vuln/detail/CVE-2026-64066)', '[CVE-2026-64067](https://nvd.nist.gov/vuln/detail/CVE-2026-64067)', '[CVE-2026-64068](https://nvd.nist.gov/vuln/detail/CVE-2026-64068)', '[CVE-2026-64024](https://nvd.nist.gov/vuln/detail/CVE-2026-64024)', '[CVE-2026-63979](https://nvd.nist.gov/vuln/detail/CVE-2026-63979)']

### Moderate

python3-pyOpenSSL - ['[CVE-2026-27448](https://nvd.nist.gov/vuln/detail/CVE-2026-27448)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information

python3-pyOpenSSL-26.3.0-1.ph5.noarch.rpm | size : 60K , sha256 : 5f31e96b6cf6ba512307345fdb3fbeb16fc29560b24f385a885516694148a35a , build time : Tue, 25 Aug 2026 19:24:33 UTC

linux-6.12.103-8.ph5.x86_64.rpm | size : 52M , sha256 : 5dd075bdbc362433c2a6c2d1d5fd95886a3f6d2b7096fcd72197cfd9eeb0b9c9 , build time : Tue, 25 Aug 2026 18:13:46 UTC

linux-devel-6.12.103-8.ph5.x86_64.rpm | size : 14M , sha256 : ec9e8e9760834ba979bc3eee5c27291aa5fbbb3e7177e68e7f31148bea8a8318 , build time : Tue, 25 Aug 2026 18:13:46 UTC

linux-docs-6.12.103-8.ph5.x86_64.rpm | size : 11M , sha256 : a8495d1c55e74a5849b1dd90ef390f82b13ec26bf611193cc43aa93c1bcb5c54 , build time : Tue, 25 Aug 2026 18:13:46 UTC

linux-drivers-gpu-6.12.103-8.ph5.x86_64.rpm | size : 7.8M , sha256 : 07f08f31515de752d2e4bb9daa077b7e0f2cb71c8a705036b3e229f7a49d837b , build time : Tue, 25 Aug 2026 18:13:46 UTC

linux-drivers-sound-6.12.103-8.ph5.x86_64.rpm | size : 972K , sha256 : 329dab0c314f781ff4f2a7e5ff55389bc808516b82c2b4cce106445d934dfb54 , build time : Tue, 25 Aug 2026 18:13:46 UTC

linux-esx-6.12.103-8.ph5.x86_64.rpm | size : 19M , sha256 : be5744d1bc88f14005e9457eab4e5112961f67e4fcc795fe74aaf040fbdec80a , build time : Tue, 25 Aug 2026 18:13:48 UTC

linux-esx-devel-6.12.103-8.ph5.x86_64.rpm | size : 13M , sha256 : ed52bddff79d5acc38a117e8e4fe3ab12685730a9603f07547afc0772eab23c1 , build time : Tue, 25 Aug 2026 18:13:48 UTC

linux-esx-docs-6.12.103-8.ph5.x86_64.rpm | size : 11M , sha256 : de41cc201d57f0cc368b844f9bae00ece986d8beba9504f79e3bc453249fcdff , build time : Tue, 25 Aug 2026 18:13:48 UTC

linux-python3-perf-6.12.103-8.ph5.x86_64.rpm | size : 1.7M , sha256 : 37faadd1120280c66f108908a65cb0e908f0ca59e2d85f2e535791c9450eb7fe , build time : Tue, 25 Aug 2026 18:13:46 UTC

linux-tools-6.12.103-8.ph5.x86_64.rpm | size : 2.4M , sha256 : 1a78c42e27c44596168ac19665a03a65d4c7cb96b509e80f4a204eb53c93beab , build time : Tue, 25 Aug 2026 18:13:46 UTC

linux-esx-6.12.103-8.ph5.x86_64.rpm | size : 19M , sha256 : be5744d1bc88f14005e9457eab4e5112961f67e4fcc795fe74aaf040fbdec80a , build time : Tue, 25 Aug 2026 18:13:48 UTC

linux-esx-devel-6.12.103-8.ph5.x86_64.rpm | size : 13M , sha256 : ed52bddff79d5acc38a117e8e4fe3ab12685730a9603f07547afc0772eab23c1 , build time : Tue, 25 Aug 2026 18:13:48 UTC

linux-esx-docs-6.12.103-8.ph5.x86_64.rpm | size : 11M , sha256 : de41cc201d57f0cc368b844f9bae00ece986d8beba9504f79e3bc453249fcdff , build time : Tue, 25 Aug 2026 18:13:48 UTC
