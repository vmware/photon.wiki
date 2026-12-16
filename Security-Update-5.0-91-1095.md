



# Important Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-91-1095

Type            : Security

Severity        : ['Important', 'Moderate', 'Low']

Issue date      : 2026-11-23

Affected Release: 5.0-91

## Details

Updates of ['python3-tornado', 'harfbuzz', 'cups'] packages of Photon OS have been released.
## Affected Packages

### Important

harfbuzz - ['[CVE-2026-113679](https://nvd.nist.gov/vuln/detail/CVE-2026-113679)']

### Moderate

python3-tornado - ['[CVE-2026-116577](https://nvd.nist.gov/vuln/detail/CVE-2026-116577)', '[CVE-2026-115927](https://nvd.nist.gov/vuln/detail/CVE-2026-115927)']

harfbuzz - ['[CVE-2026-113680](https://nvd.nist.gov/vuln/detail/CVE-2026-113680)']

cups - ['[CVE-2026-107886](https://nvd.nist.gov/vuln/detail/CVE-2026-107886)', '[CVE-2026-107885](https://nvd.nist.gov/vuln/detail/CVE-2026-107885)', '[CVE-2026-107655](https://nvd.nist.gov/vuln/detail/CVE-2026-107655)', '[CVE-2026-61702](https://nvd.nist.gov/vuln/detail/CVE-2026-61702)', '[CVE-2026-55480](https://nvd.nist.gov/vuln/detail/CVE-2026-55480)', '[CVE-2026-107890](https://nvd.nist.gov/vuln/detail/CVE-2026-107890)', '[CVE-2026-107888](https://nvd.nist.gov/vuln/detail/CVE-2026-107888)', '[CVE-2026-87875](https://nvd.nist.gov/vuln/detail/CVE-2026-87875)']

### Low

python3-tornado - ['[CVE-2026-116578](https://nvd.nist.gov/vuln/detail/CVE-2026-116578)', '[CVE-2026-126347](https://nvd.nist.gov/vuln/detail/CVE-2026-126347)']

cups - ['[CVE-2026-55453](https://nvd.nist.gov/vuln/detail/CVE-2026-55453)', '[CVE-2026-87876](https://nvd.nist.gov/vuln/detail/CVE-2026-87876)', '[CVE-2026-105326](https://nvd.nist.gov/vuln/detail/CVE-2026-105326)', '[CVE-2026-55467](https://nvd.nist.gov/vuln/detail/CVE-2026-55467)']

## Solution

Update the affected packages (tdnf update package)

## Updated Packages Information

python3-tornado-6.6.1-1.ph5.x86_64.rpm | size : 408K , sha256 : 1919db9890d6876ecd53ecee63f82e49c06e00336f3499c703d6da7bd2773237 , build time : Mon, 23 Nov 2026 12:56:38 UTC

harfbuzz-15.2.0-1.ph5.x86_64.rpm | size : 1.7M , sha256 : ea0ce911fd6185d2dcf1551ba5bbc635e89c553ce578e2f3d8fcec5ebbf48f8f , build time : Mon, 23 Nov 2026 12:56:36 UTC

harfbuzz-devel-15.2.0-1.ph5.x86_64.rpm | size : 168K , sha256 : d63c7ce546fd8abcdf1d0a7a7dcf9688a3f4caef2e94c600f10dfae8e249fe0c , build time : Mon, 23 Nov 2026 12:56:36 UTC

cups-2.4.20-1.ph5.x86_64.rpm | size : 5.4M , sha256 : 936d0892a50a363d4d13f8e889f970e3136c243bd5e43a003b0463c1e8309483 , build time : Mon, 23 Nov 2026 12:42:21 UTC

cups-devel-2.4.20-1.ph5.x86_64.rpm | size : 48K , sha256 : 248b851eede23a23722bde5256c54c7b7d59cc861156871b370e52be5b393610 , build time : Mon, 23 Nov 2026 12:42:21 UTC
