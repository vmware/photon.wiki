



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-3.0-0611
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate', 'Low']
  
Issue date      : 2023-07-12
  
Affected Release: 3.0

## Details
  
Updates of ['ImageMagick', 'bzr', 'tcpdump', 'falco'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
falco - ['[CVE-2023-24538](https://nvd.nist.gov/vuln/detail/CVE-2023-24538)', '[CVE-2023-24540](https://nvd.nist.gov/vuln/detail/CVE-2023-24540)']

### Important
  
ImageMagick - ['[CVE-2023-3428](https://nvd.nist.gov/vuln/detail/CVE-2023-3428)']
  
bzr - ['[CVE-2017-14176](https://nvd.nist.gov/vuln/detail/CVE-2017-14176)']
  
tcpdump - ['[CVE-2020-8036](https://nvd.nist.gov/vuln/detail/CVE-2020-8036)']
  
falco - ['[CVE-2022-24921](https://nvd.nist.gov/vuln/detail/CVE-2022-24921)', '[CVE-2022-2879](https://nvd.nist.gov/vuln/detail/CVE-2022-2879)', '[CVE-2022-2880](https://nvd.nist.gov/vuln/detail/CVE-2022-2880)', '[CVE-2022-30630](https://nvd.nist.gov/vuln/detail/CVE-2022-30630)', '[CVE-2022-41720](https://nvd.nist.gov/vuln/detail/CVE-2022-41720)', '[CVE-2022-30635](https://nvd.nist.gov/vuln/detail/CVE-2022-30635)', '[CVE-2022-28131](https://nvd.nist.gov/vuln/detail/CVE-2022-28131)', '[CVE-2023-24536](https://nvd.nist.gov/vuln/detail/CVE-2023-24536)', '[CVE-2022-29804](https://nvd.nist.gov/vuln/detail/CVE-2022-29804)', '[CVE-2023-29400](https://nvd.nist.gov/vuln/detail/CVE-2023-29400)', '[CVE-2022-27664](https://nvd.nist.gov/vuln/detail/CVE-2022-27664)', '[CVE-2022-41724](https://nvd.nist.gov/vuln/detail/CVE-2022-41724)', '[CVE-2022-23773](https://nvd.nist.gov/vuln/detail/CVE-2022-23773)', '[CVE-2022-41716](https://nvd.nist.gov/vuln/detail/CVE-2022-41716)', '[CVE-2022-30631](https://nvd.nist.gov/vuln/detail/CVE-2022-30631)', '[CVE-2022-23772](https://nvd.nist.gov/vuln/detail/CVE-2022-23772)', '[CVE-2022-28327](https://nvd.nist.gov/vuln/detail/CVE-2022-28327)', '[CVE-2022-30632](https://nvd.nist.gov/vuln/detail/CVE-2022-30632)', '[CVE-2022-30580](https://nvd.nist.gov/vuln/detail/CVE-2022-30580)', '[CVE-2023-24537](https://nvd.nist.gov/vuln/detail/CVE-2023-24537)', '[CVE-2022-30633](https://nvd.nist.gov/vuln/detail/CVE-2022-30633)', '[CVE-2023-24539](https://nvd.nist.gov/vuln/detail/CVE-2023-24539)', '[CVE-2023-24534](https://nvd.nist.gov/vuln/detail/CVE-2023-24534)', '[CVE-2022-24675](https://nvd.nist.gov/vuln/detail/CVE-2022-24675)', '[CVE-2022-30634](https://nvd.nist.gov/vuln/detail/CVE-2022-30634)', '[CVE-2022-32189](https://nvd.nist.gov/vuln/detail/CVE-2022-32189)', '[CVE-2022-41722](https://nvd.nist.gov/vuln/detail/CVE-2022-41722)', '[CVE-2022-41725](https://nvd.nist.gov/vuln/detail/CVE-2022-41725)', '[CVE-2022-41715](https://nvd.nist.gov/vuln/detail/CVE-2022-41715)']

### Moderate
  
falco - ['[CVE-2022-1705](https://nvd.nist.gov/vuln/detail/CVE-2022-1705)', '[CVE-2023-24532](https://nvd.nist.gov/vuln/detail/CVE-2023-24532)', '[CVE-2022-32148](https://nvd.nist.gov/vuln/detail/CVE-2022-32148)', '[CVE-2022-1962](https://nvd.nist.gov/vuln/detail/CVE-2022-1962)']

### Low
  
falco - ['[CVE-2022-30629](https://nvd.nist.gov/vuln/detail/CVE-2022-30629)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
ImageMagick-7.1.1.11-2.ph3.x86_64.rpm | size : 60K , sha256 : 3c3d338f6760fd77b807441a41c6f39b10acb44e30a559827a8a289ed00fcdf6 , build time : Wed, 12 Jul 2023 02:23:51 UTC
  
ImageMagick-c++-7.1.1.11-2.ph3.x86_64.rpm | size : 200K , sha256 : 242c2ebc33d3bebb1b6352aeb24d593c82d22f8304804ef914a062a94c426cfa , build time : Wed, 12 Jul 2023 02:23:51 UTC
  
ImageMagick-c++-devel-7.1.1.11-2.ph3.x86_64.rpm | size : 72K , sha256 : a1e14ad53e9f6a5b3f62d35a07aa6519e9231310cde4240ec761f5bede8a78a0 , build time : Wed, 12 Jul 2023 02:23:51 UTC
  
ImageMagick-devel-7.1.1.11-2.ph3.x86_64.rpm | size : 104K , sha256 : 10c035394f1e3d301b5cf4308b3534562a3ea0ded98b9baaef863089b2c31434 , build time : Wed, 12 Jul 2023 02:23:51 UTC
  
ImageMagick-doc-7.1.1.11-2.ph3.x86_64.rpm | size : 5.8M , sha256 : a520cd36e07dc705ce5144d8f827078b509c23864a21a8f9fcbe5b86cbfc636a , build time : Wed, 12 Jul 2023 02:23:51 UTC
  
ImageMagick-libs-7.1.1.11-2.ph3.x86_64.rpm | size : 2.1M , sha256 : 74b7f3ba4f630366d254bbb3e3eb1cdf57759316f54dbb5ace203b5c45ba9738 , build time : Wed, 12 Jul 2023 02:23:51 UTC
  
bzr-2.7.0-3.ph3.x86_64.rpm | size : 7.5M , sha256 : dc841e8b920c2eadb923520aeb727594816396fb48fbd20d37766349e8304bfd , build time : Wed, 12 Jul 2023 02:23:30 UTC
  
tcpdump-4.99.4-1.ph3.x86_64.rpm | size : 1000K , sha256 : 97b8ca2c38d8a31a55e7ae769dfbf00ad9a371296e901a46d0d0477a17ff2371 , build time : Wed, 12 Jul 2023 02:21:40 UTC
  
falco-0.31.1-3.0419285001.ph3.x86_64.rpm | size : 8.2M , sha256 : d38e0e6380b879bd5dd0244a5503fab03fd58472877a6ab9ecb9c5f543fa7eb5 , build time : Wed, 12 Jul 2023 02:24:28 UTC
