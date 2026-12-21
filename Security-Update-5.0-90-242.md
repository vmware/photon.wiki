



# Important Photon OS Security Update

## Summary

Advisory Id     : PHSA-2024-5.0-90-0242

Type            : Security

Severity        : ['Important', 'Moderate', 'Low']

Issue date      : 2024-04-10

Affected Release: 5.0-90

## Details

Updates of ['httpd', 'linux-rt', 'linux-secure', 'nghttp2', 'util-linux'] packages of Photon OS have been released.
## Affected Packages

### Important

httpd - ['[CVE-2024-27316](https://nvd.nist.gov/vuln/detail/CVE-2024-27316)']

linux-rt - ['[CVE-2023-52452](https://nvd.nist.gov/vuln/detail/CVE-2023-52452)']

linux-secure - ['[CVE-2023-52452](https://nvd.nist.gov/vuln/detail/CVE-2023-52452)']

### Moderate

nghttp2 - ['[CVE-2024-28182](https://nvd.nist.gov/vuln/detail/CVE-2024-28182)']

util-linux - ['[CVE-2021-37600](https://nvd.nist.gov/vuln/detail/CVE-2021-37600)', '[CVE-2021-3995](https://nvd.nist.gov/vuln/detail/CVE-2021-3995)', '[CVE-2021-3996](https://nvd.nist.gov/vuln/detail/CVE-2021-3996)']

### Low

util-linux - ['[CVE-2024-28085](https://nvd.nist.gov/vuln/detail/CVE-2024-28085)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux-rt', 'linux-secure'] after updating, a reboot is required for taking effect.
## Updated Packages Information

httpd-2.4.59-1.ph5.x86_64.rpm | size : 1.7M , sha256 : 5bd17f579ce9a4dc32a2fcca24a4963a72ece8efd8efbc03c745db6e2375d9aa , build time : Tue, 09 Apr 2024 13:47:45 UTC

httpd-devel-2.4.59-1.ph5.x86_64.rpm | size : 180K , sha256 : c30e27698b9e284a9b508262f812983dbed92ea4701bd64455994affab2567a7 , build time : Tue, 09 Apr 2024 13:47:45 UTC

httpd-docs-2.4.59-1.ph5.x86_64.rpm | size : 3.8M , sha256 : 2f3e72e5b5ae16fac373c141e262f4e3bdc211610498e9b7892f5d72124e04a4 , build time : Tue, 09 Apr 2024 13:47:45 UTC

httpd-tools-2.4.59-1.ph5.x86_64.rpm | size : 24K , sha256 : 715be6d0186b2cd510eb13d47aaf0553676bda6967a6786e28b93982309e1f68 , build time : Tue, 09 Apr 2024 13:47:45 UTC

linux-rt-6.1.81-5.ph5.x86_64.rpm | size : 33M , sha256 : 7c2f4bb388c03fa0fb9f237cd79e27913bce81ed74369825d6d9510f153894d5 , build time : Tue, 09 Apr 2024 17:20:49 UTC

linux-rt-devel-6.1.81-5.ph5.x86_64.rpm | size : 12M , sha256 : a92f09556e7166f1885bf5dc8ef003572af6bb28ca66fd40729475489700c48a , build time : Tue, 09 Apr 2024 13:48:21 UTC

linux-rt-docs-6.1.81-5.ph5.x86_64.rpm | size : 9.3M , sha256 : 0f0a66fbba57ad1fa5ef7a46141f9c62fbd22403000280ccbb42e951b7602b96 , build time : Tue, 09 Apr 2024 13:48:21 UTC

linux-rt-stalld-ebpf-plugin-6.1.81-5.ph5.x86_64.rpm | size : 96K , sha256 : 18453c98024068d9308d341ea79c90a744f62d11d23272b63344775c0f365e8f , build time : Tue, 09 Apr 2024 13:48:21 UTC

linux-secure-6.1.81-4.ph5.x86_64.rpm | size : 30M , sha256 : de134292bc79d2c9b5235d51dca6bbe6349c2ddab95a6b92f2e6c568202dfc39 , build time : Tue, 09 Apr 2024 17:20:49 UTC

linux-secure-devel-6.1.81-4.ph5.x86_64.rpm | size : 12M , sha256 : a77bdd46a77dffb9e6dde02723d131b231f116752f9b8e4f5ee4d894de43676d , build time : Tue, 09 Apr 2024 13:47:31 UTC

linux-secure-docs-6.1.81-4.ph5.x86_64.rpm | size : 9.3M , sha256 : 2562339992e45c52a1b6a78c5723c1c33d15e1c1a34c548e8559943ba65261d7 , build time : Tue, 09 Apr 2024 13:47:31 UTC

nghttp2-1.57.0-2.ph5.x86_64.rpm | size : 136K , sha256 : ce32b8a60e512386c5887867b3a1b682ca72d0f8151506ad1c31d837cc072972 , build time : Tue, 09 Apr 2024 13:46:45 UTC

nghttp2-devel-1.57.0-2.ph5.x86_64.rpm | size : 44K , sha256 : 0f468033f24b0e8f9fccdcefc43e85a86ed9d51de1877b84420a899d5d3b1ea7 , build time : Tue, 09 Apr 2024 13:46:45 UTC

util-linux-2.38-4.ph5.x86_64.rpm | size : 1.8M , sha256 : d321f6df87035917a8019c2253c13372ceebd303a9c1ab152e6831ad589a9d2c , build time : Tue, 09 Apr 2024 13:44:30 UTC

util-linux-devel-2.38-4.ph5.x86_64.rpm | size : 48K , sha256 : 3d1f1b9d658f86c039f060837cbbc4b3faab7e0b34c8c4c107feb46ea8029a92 , build time : Tue, 09 Apr 2024 13:44:30 UTC

util-linux-lang-2.38-4.ph5.x86_64.rpm | size : 1.3M , sha256 : adfd03e1c8b7567618bc24e4ea97b5fb795c2a6641c5c1aa94cc5fff6fb85b85 , build time : Tue, 09 Apr 2024 13:44:30 UTC

util-linux-libs-2.38-4.ph5.x86_64.rpm | size : 280K , sha256 : 35bbe90e156b226179d01414660b2d5adfff8087c1659c9c7bba250e17329037 , build time : Tue, 09 Apr 2024 13:44:30 UTC
