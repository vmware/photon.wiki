



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-5.0-0041
  
Type            : Security
  
Severity        : ['Important', 'Moderate', 'Low']
  
Issue date      : 2023-06-29
  
Affected Release: 5.0

## Details
  
Updates of ['nodejs', 'telegraf'] packages of Photon OS have been released.
## Affected Packages

### Important
  
nodejs - ['[CVE-2023-30589](https://nvd.nist.gov/vuln/detail/CVE-2023-30589)', '[CVE-2023-30585](https://nvd.nist.gov/vuln/detail/CVE-2023-30585)', '[CVE-2023-30581](https://nvd.nist.gov/vuln/detail/CVE-2023-30581)']
  
telegraf - ['[CVE-2020-36066](https://nvd.nist.gov/vuln/detail/CVE-2020-36066)', '[CVE-2021-41103](https://nvd.nist.gov/vuln/detail/CVE-2021-41103)', '[CVE-2019-15752](https://nvd.nist.gov/vuln/detail/CVE-2019-15752)', '[CVE-2020-13401](https://nvd.nist.gov/vuln/detail/CVE-2020-13401)', '[CVE-2019-5736](https://nvd.nist.gov/vuln/detail/CVE-2019-5736)', '[CVE-2019-3826](https://nvd.nist.gov/vuln/detail/CVE-2019-3826)', '[CVE-2021-37219](https://nvd.nist.gov/vuln/detail/CVE-2021-37219)', '[CVE-2020-35380](https://nvd.nist.gov/vuln/detail/CVE-2020-35380)', '[CVE-2019-13139](https://nvd.nist.gov/vuln/detail/CVE-2019-13139)', '[CVE-2022-29153](https://nvd.nist.gov/vuln/detail/CVE-2022-29153)', '[CVE-2022-46908](https://nvd.nist.gov/vuln/detail/CVE-2022-46908)', '[CVE-2023-25173](https://nvd.nist.gov/vuln/detail/CVE-2023-25173)', '[CVE-2018-15664](https://nvd.nist.gov/vuln/detail/CVE-2018-15664)', '[CVE-2020-36067](https://nvd.nist.gov/vuln/detail/CVE-2020-36067)']

### Moderate
  
nodejs - ['[CVE-2023-0466](https://nvd.nist.gov/vuln/detail/CVE-2023-0466)', '[CVE-2023-0464](https://nvd.nist.gov/vuln/detail/CVE-2023-0464)', '[CVE-2023-30588](https://nvd.nist.gov/vuln/detail/CVE-2023-30588)', '[CVE-2023-30590](https://nvd.nist.gov/vuln/detail/CVE-2023-30590)', '[CVE-2023-2650](https://nvd.nist.gov/vuln/detail/CVE-2023-2650)', '[CVE-2023-0465](https://nvd.nist.gov/vuln/detail/CVE-2023-0465)']
  
telegraf - ['[CVE-2020-25864](https://nvd.nist.gov/vuln/detail/CVE-2020-25864)', '[CVE-2021-32760](https://nvd.nist.gov/vuln/detail/CVE-2021-32760)', '[CVE-2018-10892](https://nvd.nist.gov/vuln/detail/CVE-2018-10892)', '[CVE-2020-15257](https://nvd.nist.gov/vuln/detail/CVE-2020-15257)', '[CVE-2021-38698](https://nvd.nist.gov/vuln/detail/CVE-2021-38698)']

### Low
  
nodejs - ['[CVE-2023-1255](https://nvd.nist.gov/vuln/detail/CVE-2023-1255)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
nodejs-18.16.1-1.ph5.x86_64.rpm | size : 25M , sha256 : 77a98a05befb85ab0889868693eb96b3b8cde1976059389728773f831f1bea96 , build time : Thu, 29 Jun 2023 18:36:06 UTC
  
nodejs-devel-18.16.1-1.ph5.x86_64.rpm | size : 864K , sha256 : f38d7969fdf6111f1e4dd09eeeb26387529cf0acb2f7da19dfb1c5f9ce91b141 , build time : Thu, 29 Jun 2023 18:36:06 UTC
  
telegraf-1.27.1-1.ph5.x86_64.rpm | size : 40M , sha256 : c1e4ab0fa7efeb2fe04e619341b50250ee7a61f745cf0b58afed47a02271b5f9 , build time : Thu, 29 Jun 2023 18:41:10 UTC
