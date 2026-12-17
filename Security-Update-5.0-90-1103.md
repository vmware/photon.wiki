



# Important Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-90-1103

Type            : Security

Severity        : ['Important', 'Moderate']

Issue date      : 2026-12-02

Affected Release: 5.0-90

## Details

Updates of ['mysql', 'ruby', 'nginx'] packages of Photon OS have been released.
## Affected Packages

### Important

mysql - ['[CVE-2026-114950](https://nvd.nist.gov/vuln/detail/CVE-2026-114950)', '[CVE-2026-114951](https://nvd.nist.gov/vuln/detail/CVE-2026-114951)', '[CVE-2026-127428](https://nvd.nist.gov/vuln/detail/CVE-2026-127428)']

ruby - ['[CVE-2026-132825](https://nvd.nist.gov/vuln/detail/CVE-2026-132825)']

nginx - ['[CVE-2026-123634](https://nvd.nist.gov/vuln/detail/CVE-2026-123634)', '[CVE-2026-42533](https://nvd.nist.gov/vuln/detail/CVE-2026-42533)', '[CVE-2026-60005](https://nvd.nist.gov/vuln/detail/CVE-2026-60005)', '[CVE-2026-118899](https://nvd.nist.gov/vuln/detail/CVE-2026-118899)', '[CVE-2026-121810](https://nvd.nist.gov/vuln/detail/CVE-2026-121810)', '[CVE-2026-123633](https://nvd.nist.gov/vuln/detail/CVE-2026-123633)', '[CVE-2026-123007](https://nvd.nist.gov/vuln/detail/CVE-2026-123007)', '[CVE-2026-113425](https://nvd.nist.gov/vuln/detail/CVE-2026-113425)']

### Moderate

nginx - ['[CVE-2026-48142](https://nvd.nist.gov/vuln/detail/CVE-2026-48142)', '[CVE-2026-40701](https://nvd.nist.gov/vuln/detail/CVE-2026-40701)']

## Solution

Update the affected packages (tdnf update package)

## Updated Packages Information

mysql-8.4.13.1-1.ph5.x86_64.rpm | size : 29M , sha256 : 87aa016ca00239048d88e7e0b9478722d559fea4f02f6b4ccef2145d8029b7c4 , build time : Tue, 01 Dec 2026 21:31:38 UTC

mysql-devel-8.4.13.1-1.ph5.x86_64.rpm | size : 96K , sha256 : 304f499a91c9e988ad6731bee611aa5590fc9b9876e02ea6137d0d1b5f3d36a0 , build time : Tue, 01 Dec 2026 21:31:38 UTC

mysql-icu-data-files-8.4.13.1-1.ph5.x86_64.rpm | size : 12K , sha256 : e9df550c27d94189bb25696939dd9322df6d71b6d3923a0c5eeca21907b73cd6 , build time : Tue, 01 Dec 2026 21:31:38 UTC

mysql-8.4.13.1-0.0.1.ph5.x86_64.rpm | size : 30M , sha256 : 57364d59123a6773ac3f7e8029e6476d78efaf4ea4548508823e35004b429189 , build time : Tue, 01 Dec 2026 20:54:17 UTC

mysql-devel-8.4.13.1-0.0.1.ph5.x86_64.rpm | size : 96K , sha256 : 084ded033240fd75d438d0ca4fe6fe18e6ff32b86c6115e25795b7c3edf786e7 , build time : Tue, 01 Dec 2026 20:54:17 UTC

mysql-icu-data-files-8.4.13.1-0.0.1.ph5.x86_64.rpm | size : 12K , sha256 : 1a81411e46cac0a8354820d49e7245570c189dea8d0d0a9db7d13d38c826ef47 , build time : Tue, 01 Dec 2026 20:54:17 UTC

ruby-3.4.12-0.0.2.ph5.x86_64.rpm | size : 14M , sha256 : 96a91f7a72b0db789697e3c306f6141ea63c3a881ad348e3a836a36ad487acae , build time : Tue, 01 Dec 2026 20:54:13 UTC

ruby-devel-3.4.12-0.0.2.ph5.x86_64.rpm | size : 16K , sha256 : 95c894e13d526bce300363cf5a2db64fabedc3d289ae1d3590de7fded95749fa , build time : Tue, 01 Dec 2026 20:54:13 UTC

nginx-1.30.7-0.0.1.ph5.x86_64.rpm | size : 472K , sha256 : e2ee8cec71b294c628a8a43c305374c861bb5986ef373af74500e2531d7667c6 , build time : Tue, 01 Dec 2026 20:54:17 UTC

nginx-all-modules-1.30.7-0.0.1.ph5.noarch.rpm | size : 12K , sha256 : e9c6982a8bbb3afdcd5eb324e8c0e4d6aa2ea2bf9b73eda64fb44956d88ab742 , build time : Tue, 01 Dec 2026 20:54:17 UTC

nginx-mod-headers-more-1.30.7-0.0.1.ph5.x86_64.rpm | size : 24K , sha256 : 67813b97a830f9ca79cc49f5a0af7028f90e8cee130b3d32af85a1715342aec5 , build time : Tue, 01 Dec 2026 20:54:17 UTC

nginx-mod-http-dav-1.30.7-0.0.1.ph5.x86_64.rpm | size : 24K , sha256 : 2caeccbea8c2505637ac533e157ca5ac7c0f723f8b5793fc1909e56ee01042aa , build time : Tue, 01 Dec 2026 20:54:17 UTC

nginx-mod-njs-1.30.7-0.0.1.ph5.x86_64.rpm | size : 500K , sha256 : 491bd6b854e45ccb1abb0d9e26b72ea3a60747e77dd8421726e3edb2c08e3085 , build time : Tue, 01 Dec 2026 20:54:17 UTC

nginx-mod-stream-1.30.7-0.0.1.ph5.x86_64.rpm | size : 88K , sha256 : f5b3c23b114974e6074579ff848d0ff8c2f1e50d830096ad260f5e9d99489fa8 , build time : Tue, 01 Dec 2026 20:54:17 UTC

nginx-mod-stream-ssl-preread-1.30.7-0.0.1.ph5.x86_64.rpm | size : 20K , sha256 : 70506f50c3bea054498a9ff06137076cea9645a2c832e89715f1030e90fc66ee , build time : Tue, 01 Dec 2026 20:54:17 UTC
