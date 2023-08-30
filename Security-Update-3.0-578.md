



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-3.0-0578
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate', 'Low']
  
Issue date      : 2023-05-12
  
Affected Release: 3.0

## Details
  
Updates of ['runc', 'cloud-init', 'etcd', 'mysql', 'gnuplot', 'open-iscsi'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
etcd - ['[CVE-2021-28235](https://nvd.nist.gov/vuln/detail/CVE-2021-28235)']

### Important
  
runc - ['[CVE-2023-27561](https://nvd.nist.gov/vuln/detail/CVE-2023-27561)']
  
mysql - ['[CVE-2023-21980](https://nvd.nist.gov/vuln/detail/CVE-2023-21980)']
  
open-iscsi - ['[CVE-2020-13988](https://nvd.nist.gov/vuln/detail/CVE-2020-13988)']

### Moderate
  
cloud-init - ['[CVE-2023-1786](https://nvd.nist.gov/vuln/detail/CVE-2023-1786)']
  
gnuplot - ['[CVE-2020-25559](https://nvd.nist.gov/vuln/detail/CVE-2020-25559)']

### Low
  
gnuplot - ['[CVE-2020-25412](https://nvd.nist.gov/vuln/detail/CVE-2020-25412)', '[CVE-2021-44917](https://nvd.nist.gov/vuln/detail/CVE-2021-44917)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
runc-1.1.4-4.ph3.x86_64.rpm | size : 3.7M , sha256 : a01a321b207754c2de94d64c4efcf336ebc010cc9df3a9829cc56160eb2975b7 , build time : Thu, 11 May 2023 20:38:23 UTC
  
runc-doc-1.1.4-4.ph3.x86_64.rpm | size : 20K , sha256 : 5b5f9ae212a277114293e8aac0d0c4a63c71f53d62fb04a4fece8cfa466a3a05 , build time : Thu, 11 May 2023 20:38:23 UTC
  
cloud-init-22.4.2-5.ph3.noarch.rpm | size : 1.6M , sha256 : 4312a5fc56755635bbbfb0bd31b550dcc0f017e047507f47a97dff771409c06e , build time : Thu, 11 May 2023 20:38:39 UTC
  
etcd-3.5.1-10.ph3.x86_64.rpm | size : 14M , sha256 : 549e68fad94f93a98150a56ff46b36f00002db15028ab9d0ed256a0087e279db , build time : Thu, 11 May 2023 20:39:12 UTC
  
mysql-8.0.33-1.ph3.x86_64.rpm | size : 88M , sha256 : 8494517c8df06c0869486b3a02ba000d3a1899db65453cd069373d52c0021dc6 , build time : Thu, 11 May 2023 20:55:34 UTC
  
mysql-devel-8.0.33-1.ph3.x86_64.rpm | size : 2.8M , sha256 : 02abbd97a8bf35663f6422e3a2f10d6a42d1fae10c01f18e4a86508fe23fefc5 , build time : Thu, 11 May 2023 20:55:34 UTC
  
mysql-icu-data-files-8.0.33-1.ph3.x86_64.rpm | size : 2.3M , sha256 : 995120420885ede7b98f697a7bcd50fd8b3c1ea2677f702ffb29b302c70c08f1 , build time : Thu, 11 May 2023 20:55:34 UTC
  
gnuplot-5.4.6-1.ph3.x86_64.rpm | size : 1012K , sha256 : 3c849971970e33bb18aca23b172a067fef75c5f41ffb7a793e336ab04d5cf0d9 , build time : Thu, 11 May 2023 20:38:33 UTC
  
open-iscsi-2.1.1-3.ph3.x86_64.rpm | size : 812K , sha256 : ed512c1b5d001871a64f27ca481f55e008d3062c91de98d61dd4a5b2317ca6c6 , build time : Thu, 11 May 2023 20:38:50 UTC
  
open-iscsi-devel-2.1.1-3.ph3.x86_64.rpm | size : 16K , sha256 : 32a1f75973c5b0592e41e0a49ad73d1e389131cb4aa5752d66a97d7fa862c5b1 , build time : Thu, 11 May 2023 20:38:50 UTC
