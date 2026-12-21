



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2023-4.0-0370

Type            : Security

Severity        : ['Critical', 'Important', 'Moderate']

Issue date      : 2023-04-05

Affected Release: 4.0

## Details

Updates of ['dnsmasq', 'httpd', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Critical

httpd - ['[CVE-2023-25690](https://nvd.nist.gov/vuln/detail/CVE-2023-25690)']

### Important

dnsmasq - ['[CVE-2023-28450](https://nvd.nist.gov/vuln/detail/CVE-2023-28450)']

httpd - ['[CVE-2023-27522](https://nvd.nist.gov/vuln/detail/CVE-2023-27522)']

linux - ['[CVE-2023-1078](https://nvd.nist.gov/vuln/detail/CVE-2023-1078)', '[CVE-2023-23559](https://nvd.nist.gov/vuln/detail/CVE-2023-23559)']

### Moderate

linux - ['[CVE-2023-1073](https://nvd.nist.gov/vuln/detail/CVE-2023-1073)', '[CVE-2023-1074](https://nvd.nist.gov/vuln/detail/CVE-2023-1074)', '[CVE-2023-2162](https://nvd.nist.gov/vuln/detail/CVE-2023-2162)', '[CVE-2023-3161](https://nvd.nist.gov/vuln/detail/CVE-2023-3161)', '[CVE-2023-32269](https://nvd.nist.gov/vuln/detail/CVE-2023-32269)', '[CVE-2023-3358](https://nvd.nist.gov/vuln/detail/CVE-2023-3358)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information

dnsmasq-2.85-4.ph4.x86_64.rpm | size : 256K , sha256 : 335d7ad977b1925463b362cdac473f86a5bbe665f6f1a8197f2fa5a05de9c083 , build time : Wed, 05 Apr 2023 02:56:57 UTC

dnsmasq-utils-2.85-4.ph4.x86_64.rpm | size : 24K , sha256 : a736c2414d316f66f8abed2cc6c518d83a4649ad2798702132a958f4b61003a8 , build time : Wed, 05 Apr 2023 02:56:57 UTC

httpd-2.4.56-1.ph4.x86_64.rpm | size : 1.7M , sha256 : c7c7c6a12d035fee2a4713f12cfd374e00133ea570fed7f74a9192b17164c443 , build time : Wed, 05 Apr 2023 02:57:09 UTC

httpd-devel-2.4.56-1.ph4.x86_64.rpm | size : 176K , sha256 : 7431b6612e287eec51ea7a04541340922da810d19f0183ad4085e29f9224aad1 , build time : Wed, 05 Apr 2023 02:57:09 UTC

httpd-docs-2.4.56-1.ph4.x86_64.rpm | size : 3.8M , sha256 : 0797121c6b2575302964c0ba14d51c300f1a21333d50c7e0af094710f5ff9c76 , build time : Wed, 05 Apr 2023 02:57:09 UTC

httpd-tools-2.4.56-1.ph4.x86_64.rpm | size : 24K , sha256 : 301788b663f361404804b8355d50ac849649a43e4f84366aaa82d7677543a3d9 , build time : Wed, 05 Apr 2023 02:57:09 UTC

linux-5.10.168-6.ph4.x86_64.rpm | size : 31M , sha256 : b5f1a8a6191b235f94377168c85fb41981c7d8816e44c97c0534abc4a6e02ac0 , build time : Wed, 05 Apr 2023 04:24:53 UTC

linux-devel-5.10.168-6.ph4.x86_64.rpm | size : 12M , sha256 : bcf529cdf01fa8f5906cc2c60dd433e2b31a9a8ca2ef365e3e640b2b4d33f40f , build time : Wed, 05 Apr 2023 02:57:29 UTC

linux-docs-5.10.168-6.ph4.x86_64.rpm | size : 7.9M , sha256 : 0968f5a7b2427a9ac133a36b9518cb1e9e7dc92240ab27aaf1f9b01da234a1de , build time : Wed, 05 Apr 2023 02:57:29 UTC

linux-drivers-gpu-5.10.168-6.ph4.x86_64.rpm | size : 3.8M , sha256 : e5e0a4dbacd277e30478dcb30a1fbfd9b561081c2524ff921f76134814bf023e , build time : Wed, 05 Apr 2023 02:57:29 UTC

linux-drivers-intel-sgx-5.10.168-6.ph4.x86_64.rpm | size : 60K , sha256 : 2b4eaef5ed7bfa98fe18725d65fcabdada562ac9b0eccaee070d69981110fa5d , build time : Wed, 05 Apr 2023 02:57:29 UTC

linux-drivers-sound-5.10.168-6.ph4.x86_64.rpm | size : 660K , sha256 : 2b744223720f00ea3bab3b22019e6b889aa38a2aa2d8930fd13e204a8951192b , build time : Wed, 05 Apr 2023 02:57:29 UTC

linux-oprofile-5.10.168-6.ph4.x86_64.rpm | size : 68K , sha256 : eb3cd2062afd07d4a5d1bd99d4f715e06165c78e38fe00db3508ea0d8857bb0a , build time : Wed, 05 Apr 2023 02:57:29 UTC

linux-python3-perf-5.10.168-6.ph4.x86_64.rpm | size : 172K , sha256 : a28fa5e2108a7be318e92013f2e4a9feb624f8eb86a3b8f73175ba08875a5de3 , build time : Wed, 05 Apr 2023 02:57:29 UTC

linux-tools-5.10.168-6.ph4.x86_64.rpm | size : 1.7M , sha256 : 98233ae1581a871b5ceca8af39d181158128e36b4baf53698340787dcf138d94 , build time : Wed, 05 Apr 2023 02:57:29 UTC
