



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-3.0-0578
  
Type            : Security
  
Severity        : ['Important', 'Moderate', 'Low']
  
Issue date      : 2023-05-12
  
Affected Release: 3.0

## Details
  
Updates of ['cloud-init', 'runc', 'etcd', 'gnuplot'] packages of Photon OS have been released.
## Affected Packages

### Important
  
etcd - ['[CVE-2021-28235](https://nvd.nist.gov/vuln/detail/CVE-2021-28235)']

### Moderate
  
cloud-init - ['[CVE-2023-1786](https://nvd.nist.gov/vuln/detail/CVE-2023-1786)']
  
runc - ['[CVE-2023-27561](https://nvd.nist.gov/vuln/detail/CVE-2023-27561)']
  
gnuplot - ['[CVE-2020-25559](https://nvd.nist.gov/vuln/detail/CVE-2020-25559)']

### Low
  
gnuplot - ['[CVE-2020-25412](https://nvd.nist.gov/vuln/detail/CVE-2020-25412)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
cloud-init-22.4.2-5.ph3.noarch.rpm | size : 1.6M , sha256 : 4312a5fc56755635bbbfb0bd31b550dcc0f017e047507f47a97dff771409c06e , build time : Thu, 11 May 2023 20:38:39 UTC
  
runc-1.1.4-4.ph3.x86_64.rpm | size : 3.7M , sha256 : a01a321b207754c2de94d64c4efcf336ebc010cc9df3a9829cc56160eb2975b7 , build time : Thu, 11 May 2023 20:38:23 UTC
  
runc-doc-1.1.4-4.ph3.x86_64.rpm | size : 20K , sha256 : 5b5f9ae212a277114293e8aac0d0c4a63c71f53d62fb04a4fece8cfa466a3a05 , build time : Thu, 11 May 2023 20:38:23 UTC
  
etcd-3.5.1-10.ph3.x86_64.rpm | size : 14M , sha256 : 549e68fad94f93a98150a56ff46b36f00002db15028ab9d0ed256a0087e279db , build time : Thu, 11 May 2023 20:39:12 UTC
  
gnuplot-5.4.6-1.ph3.x86_64.rpm | size : 1012K , sha256 : 3c849971970e33bb18aca23b172a067fef75c5f41ffb7a793e336ab04d5cf0d9 , build time : Thu, 11 May 2023 20:38:33 UTC
