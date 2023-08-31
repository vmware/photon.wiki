



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-4.0-0391
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate', 'Low']
  
Issue date      : 2023-05-12
  
Affected Release: 4.0

## Details
  
Updates of ['nss', 'mysql', 'etcd', 'openvswitch', 'protobuf-c', 'runc'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
etcd - ['[CVE-2021-28235](https://nvd.nist.gov/vuln/detail/CVE-2021-28235)']

### Important
  
nss - ['[CVE-2022-36320](https://nvd.nist.gov/vuln/detail/CVE-2022-36320)']
  
mysql - ['[CVE-2023-21980](https://nvd.nist.gov/vuln/detail/CVE-2023-21980)']
  
runc - ['[CVE-2023-27561](https://nvd.nist.gov/vuln/detail/CVE-2023-27561)', '[CVE-2023-28642](https://nvd.nist.gov/vuln/detail/CVE-2023-28642)']

### Moderate
  
openvswitch - ['[CVE-2023-1668](https://nvd.nist.gov/vuln/detail/CVE-2023-1668)']
  
protobuf-c - ['[CVE-2022-33070](https://nvd.nist.gov/vuln/detail/CVE-2022-33070)']

### Low
  
protobuf-c - ['[CVE-2022-48468](https://nvd.nist.gov/vuln/detail/CVE-2022-48468)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
nss-3.72-3.ph4.x86_64.rpm | size : 620K , sha256 : 1981c0804e9de3bf5facca5736e20ae3c01ca5cb678f2215ce0c434bc78b6c25 , build time : Thu, 11 May 2023 18:02:45 UTC
  
nss-devel-3.72-3.ph4.x86_64.rpm | size : 424K , sha256 : 5775d941c48b70538eb8a8c04425e22b1d9e71f83da485a94c95cba6a2a25fcf , build time : Thu, 11 May 2023 18:02:45 UTC
  
nss-libs-3.72-3.ph4.x86_64.rpm | size : 948K , sha256 : d1ce99b598523edd1cf544a1a44cf2bbbc97b9a726db16bdd5a06915ddbff144 , build time : Thu, 11 May 2023 18:02:45 UTC
  
mysql-8.0.33-1.ph4.x86_64.rpm | size : 51M , sha256 : 26af7767a0f46b14f8aca14207e93e477ab9aeeffe22a358acb9cc037b1c7ba4 , build time : Thu, 11 May 2023 18:08:47 UTC
  
mysql-devel-8.0.33-1.ph4.x86_64.rpm | size : 2.0M , sha256 : c5feb595916ed45fadfd73c5ccdf00b45905e2f1fa22f802fbd3d6601972ab0c , build time : Thu, 11 May 2023 18:08:47 UTC
  
mysql-icu-data-files-8.0.33-1.ph4.x86_64.rpm | size : 2.2M , sha256 : 8e36aed675af10735a7647d9731e690258c250536ae2300154d0735786a8a87f , build time : Thu, 11 May 2023 18:08:47 UTC
  
etcd-3.5.1-13.ph4.x86_64.rpm | size : 12M , sha256 : 61c624ff182aadcb231db97ec4f95b770fc95e9eb75d2ed9d74671aa2817014c , build time : Thu, 11 May 2023 18:08:41 UTC
  
openvswitch-2.14.0-13.ph4.x86_64.rpm | size : 1.7M , sha256 : fc0b3462a56335b09d28dbe2a903fa8c7ba5ab135008cd583425c4ffd69020d9 , build time : Thu, 11 May 2023 18:08:41 UTC
  
openvswitch-devel-2.14.0-13.ph4.x86_64.rpm | size : 128K , sha256 : 9da62128c2282c86e23d9e31d4969655e404f8647338712196597c627b141766 , build time : Thu, 11 May 2023 18:08:41 UTC
  
openvswitch-devel-static-2.14.0-13.ph4.x86_64.rpm | size : 1.4M , sha256 : ecd6dacfd6519377d144aba8a0c726b5edc16f1383c2cda84b0d0e8cbfdcab97 , build time : Thu, 11 May 2023 18:08:41 UTC
  
openvswitch-doc-2.14.0-13.ph4.x86_64.rpm | size : 292K , sha256 : 745f3627b09394a9b0e8eb3efda8b53e9a9561f5d809dafc30435cd261e04663 , build time : Thu, 11 May 2023 18:08:41 UTC
  
protobuf-c-1.3.3-5.ph4.x86_64.rpm | size : 104K , sha256 : ee7f96157dfc5cbc3aca56c6dec8fb9f634d2320e45c5b332ca8459a52e58f8b , build time : Thu, 11 May 2023 18:08:35 UTC
  
protobuf-c-devel-1.3.3-5.ph4.x86_64.rpm | size : 20K , sha256 : ab8d61c45603a75741d7417ead169c3e0eee0f539cbf754d3db1f2fa8ee8b817 , build time : Thu, 11 May 2023 18:08:35 UTC
  
protobuf-c-static-1.3.3-5.ph4.x86_64.rpm | size : 24K , sha256 : b24d8a54dd7f421d89926746ca43bea9a8453bb6fb6e52275f38c472d75ed4b2 , build time : Thu, 11 May 2023 18:08:35 UTC
  
runc-1.1.4-7.ph4.x86_64.rpm | size : 3.1M , sha256 : 604f7c38a3c03a360d9e099113ac66caf51e6fedca3827c5d2a623f343317948 , build time : Thu, 11 May 2023 18:08:37 UTC
  
runc-doc-1.1.4-7.ph4.x86_64.rpm | size : 20K , sha256 : 07a402acfb579dfda10ed541aa022aa9a1adc0876274db29b4a3cf9c0e37e326 , build time : Thu, 11 May 2023 18:08:37 UTC
