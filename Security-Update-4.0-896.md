



# Important Photon OS Security Update

## Summary

Advisory Id     : PHSA-2025-4.0-0896

Type            : Security

Severity        : ['Important', 'Moderate', 'Low']

Issue date      : 2025-10-31

Affected Release: 4.0

## Details

Updates of ['openjdk11', 'linux', 'openjdk21'] packages of Photon OS have been released.
## Affected Packages

### Important

openjdk11 - ['[CVE-2025-53066](https://nvd.nist.gov/vuln/detail/CVE-2025-53066)']

linux - ['[CVE-2024-56551](https://nvd.nist.gov/vuln/detail/CVE-2024-56551)', '[CVE-2024-53168](https://nvd.nist.gov/vuln/detail/CVE-2024-53168)', '[CVE-2024-57876](https://nvd.nist.gov/vuln/detail/CVE-2024-57876)']

openjdk21 - ['[CVE-2025-53066](https://nvd.nist.gov/vuln/detail/CVE-2025-53066)']

### Moderate

openjdk11 - ['[CVE-2025-53057](https://nvd.nist.gov/vuln/detail/CVE-2025-53057)']

openjdk21 - ['[CVE-2025-53057](https://nvd.nist.gov/vuln/detail/CVE-2025-53057)']

### Low

openjdk21 - ['[CVE-2025-61748](https://nvd.nist.gov/vuln/detail/CVE-2025-61748)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information

openjdk11-11.0.29-1.ph4.x86_64.rpm | size : 3.2M , sha256 : e6a5530eb1c9d77d8491ffb795e66efc61e889b0559ce0da9119def40924d833 , build time : Thu, 30 Oct 2025 20:13:15 UTC

openjdk11-doc-11.0.29-1.ph4.x86_64.rpm | size : 4.3M , sha256 : 109473a6e83a4958d7d71b4c9afd98008aceace383404d3fc43f792fcbd6d099 , build time : Thu, 30 Oct 2025 20:13:15 UTC

openjdk11-jre-11.0.29-1.ph4.x86_64.rpm | size : 159M , sha256 : ee4c12950f96445c622b22f03470db827627637b90935fceff790d76713412ed , build time : Thu, 30 Oct 2025 20:13:15 UTC

openjdk11-src-11.0.29-1.ph4.x86_64.rpm | size : 50M , sha256 : 71d4311842f845ec01e59d54b041a327f5ae4ba68ccebe428bd255d478937a29 , build time : Thu, 30 Oct 2025 20:13:15 UTC

linux-5.10.245-3.ph4.x86_64.rpm | size : 32M , sha256 : bdd525d169123e92d5e97927677957e0817093de337489735536784bfd23bae1 , build time : Thu, 30 Oct 2025 21:25:34 UTC

linux-devel-5.10.245-3.ph4.x86_64.rpm | size : 12M , sha256 : 747763af42544317b95fdb7cde0bb206ca04c6fffbef3bf834b45ba2e3075104 , build time : Thu, 30 Oct 2025 20:11:00 UTC

linux-docs-5.10.245-3.ph4.x86_64.rpm | size : 7.9M , sha256 : 5afb506f50d0e1bf68e21461332de421e1f0c10cf99fe0c16333ed80522d1027 , build time : Thu, 30 Oct 2025 20:11:00 UTC

linux-drivers-gpu-5.10.245-3.ph4.x86_64.rpm | size : 3.8M , sha256 : b68e063cc19942e822c10c41e8381f3183cf2e9a54de223f16e9c577ab78a38f , build time : Thu, 30 Oct 2025 20:11:00 UTC

linux-drivers-intel-sgx-5.10.245-3.ph4.x86_64.rpm | size : 72K , sha256 : 4e47631547b54aac0a7aa921144d0e3302e1f34a6e7b2bb59287e30809c656b3 , build time : Thu, 30 Oct 2025 20:11:00 UTC

linux-drivers-sound-5.10.245-3.ph4.x86_64.rpm | size : 676K , sha256 : afbde93e5c038c4f65dff7d3c09f9ce274dbd4613974c30d0e12ccf65b84f461 , build time : Thu, 30 Oct 2025 20:11:00 UTC

linux-oprofile-5.10.245-3.ph4.x86_64.rpm | size : 80K , sha256 : f1f6c8e5a1e5fda541e847c1b17b6b606d13c16c00787e76ba67fca79e1443b4 , build time : Thu, 30 Oct 2025 20:11:00 UTC

linux-python3-perf-5.10.245-3.ph4.x86_64.rpm | size : 188K , sha256 : d4a84f757f5d2da65543c0638af26f82a84f3fcf40cfb644a257c3ca19eaea50 , build time : Thu, 30 Oct 2025 20:11:00 UTC

linux-tools-5.10.245-3.ph4.x86_64.rpm | size : 1.7M , sha256 : cbe6d78bd85a12bc1e0fe1f57be0b6360a96e5dfa8ce2bc8ad09abbc02a8ee7d , build time : Thu, 30 Oct 2025 20:11:00 UTC

openjdk21-21.0.9-1.ph4.x86_64.rpm | size : 4.9M , sha256 : aca76db2754dc207f35b169e02456894583063733be4484f20f742c803d0ff98 , build time : Thu, 30 Oct 2025 20:13:14 UTC

openjdk21-doc-21.0.9-1.ph4.x86_64.rpm | size : 3.3M , sha256 : 663e1864331c7c07aefefa7621ad8753a78e9f5870eb7bf2d5da6f8d8f372f08 , build time : Thu, 30 Oct 2025 20:13:14 UTC

openjdk21-jre-21.0.9-1.ph4.x86_64.rpm | size : 168M , sha256 : b27ae2ccfc187ed6d208b619a418c657347801bbba55bc4d9f0f053b1b168072 , build time : Thu, 30 Oct 2025 20:13:14 UTC

openjdk21-src-21.0.9-1.ph4.x86_64.rpm | size : 47M , sha256 : f76503b6c84dd89d65ec70a6c6d20bda887787fc9801a0eb9d500a371a0e46b7 , build time : Thu, 30 Oct 2025 20:13:14 UTC
