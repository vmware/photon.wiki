



# Moderate Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-92-1060

Type            : Security

Severity        : ['Moderate', 'Low']

Issue date      : 2026-10-30

Affected Release: 5.0-92

## Details

Updates of ['openssh', 'python3-cryptography', 'python3-paramiko'] packages of Photon OS have been released.
## Affected Packages

### Moderate

openssh - ['[CVE-2026-106552](https://nvd.nist.gov/vuln/detail/CVE-2026-106552)', '[CVE-2026-106585](https://nvd.nist.gov/vuln/detail/CVE-2026-106585)', '[CVE-2026-106586](https://nvd.nist.gov/vuln/detail/CVE-2026-106586)']

python3-cryptography - ['[CVE-2024-0727](https://nvd.nist.gov/vuln/detail/CVE-2024-0727)', '[CVE-2026-69247](https://nvd.nist.gov/vuln/detail/CVE-2026-69247)']

### Low

openssh - ['[CVE-2026-106584](https://nvd.nist.gov/vuln/detail/CVE-2026-106584)', '[CVE-2026-106582](https://nvd.nist.gov/vuln/detail/CVE-2026-106582)']

python3-paramiko - ['[CVE-2026-44405](https://nvd.nist.gov/vuln/detail/CVE-2026-44405)']

## Solution

Update the affected packages (tdnf update package)

## Updated Packages Information

openssh-10.6p1-2.ph5.x86_64.rpm | size : 16K , sha256 : 40fb7c44dfbeb181347b9fb814267050cc56981d479485ed9ab9aa503a97f6dc , build time : Fri, 30 Oct 2026 00:03:36 UTC

openssh-clients-10.6p1-2.ph5.x86_64.rpm | size : 1.1M , sha256 : 286020a23997465a0a192f325c13809ef208c0f78ecdf99bf8974e640dbeb839 , build time : Fri, 30 Oct 2026 00:03:36 UTC

openssh-server-10.6p1-2.ph5.x86_64.rpm | size : 780K , sha256 : 8701947e3a0ca692ad4dc19b51432e2030e04b54d1a3f124276c43ccbd016dc3 , build time : Fri, 30 Oct 2026 00:03:36 UTC

openssh-socket-10.6p1-2.ph5.x86_64.rpm | size : 16K , sha256 : eab26cafde22d03f62755b1ca520fbd9fbcdddaa640fbfd7a2eaa072f484b05e , build time : Fri, 30 Oct 2026 00:03:36 UTC

python3-cryptography-50.0.1-2.ph5.x86_64.rpm | size : 1.5M , sha256 : 9817c2aad25f3c1a897b77bee68f8bea5223e75c4e278bfb6cae295e0c919f51 , build time : Fri, 30 Oct 2026 00:01:23 UTC

python3-paramiko-5.0.0-2.ph5.noarch.rpm | size : 168K , sha256 : 9eaf0910756ebd9634d3d3742fd34ed60c3c8b6e0f60e311771633e1ced7688b , build time : Fri, 30 Oct 2026 00:03:11 UTC
