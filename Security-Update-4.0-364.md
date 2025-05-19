



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-4.0-0364
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2023-03-24
  
Affected Release: 4.0

## Details
  
Updates of ['cups', 'kubernetes'] packages of Photon OS have been released.
## Affected Packages

### Important
  
kubernetes - ['[CVE-2022-3294](https://nvd.nist.gov/vuln/detail/CVE-2022-3294)']

### Moderate
  
cups - ['[CVE-2020-10001](https://nvd.nist.gov/vuln/detail/CVE-2020-10001)', '[CVE-2019-2228](https://nvd.nist.gov/vuln/detail/CVE-2019-2228)']
  
kubernetes - ['[CVE-2022-3162](https://nvd.nist.gov/vuln/detail/CVE-2022-3162)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
cups-2.2.7-3.ph4.x86_64.rpm | size : 7.3M , sha256 : 1a931be2ca88ef12ea35766281da196f73eff20ded7da0572193f026ca95c931 , build time : Fri, 24 Mar 2023 18:41:27 UTC
  
cups-devel-2.2.7-3.ph4.x86_64.rpm | size : 44K , sha256 : a0f3c145b41ecda2112a542fc9f43318ba5d2cf145d7eaf5f9b74d2985d428c0 , build time : Fri, 24 Mar 2023 18:41:27 UTC
  
kubernetes-1.23.9-10.ph4.x86_64.rpm | size : 112M , sha256 : 1a460e5b01f26fd79bebacd8f314af0366aa4617974f0c0c6487aa410315c22d , build time : Fri, 24 Mar 2023 18:41:29 UTC
  
kubernetes-kubeadm-1.23.9-10.ph4.x86_64.rpm | size : 9.5M , sha256 : 1cc484d1d8999407818b6a42ae716f69db669bc8502edb06398fd542ab195a9f , build time : Fri, 24 Mar 2023 18:41:29 UTC
  
kubernetes-pause-1.23.9-10.ph4.x86_64.rpm | size : 264K , sha256 : 5f9e8a9f0a76a4c1c01e4e79b86d035e13ad88977a7430884ab0b0f7f010eba4 , build time : Fri, 24 Mar 2023 18:41:29 UTC
