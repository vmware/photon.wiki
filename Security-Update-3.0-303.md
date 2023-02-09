



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-3.0-0303
  
Type            : Security
  
Severity        : ['Important', 'Moderate', 'Low']
  
Issue date      : 2021-09-22
  
Affected Release: 3.0

## Details
  
Updates of ['libsepol', 'haproxy', 'kubernetes', 'libtiff', 'consul'] packages of Photon OS have been released.
## Affected Packages

### Important
  
haproxy - ['[CVE-2021-40346](https://nvd.nist.gov/vuln/detail/CVE-2021-40346)']
  
kubernetes - ['[CVE-2021-25741](https://nvd.nist.gov/vuln/detail/CVE-2021-25741)']
  
consul - ['[CVE-2021-37219](https://nvd.nist.gov/vuln/detail/CVE-2021-37219)', 
'[CVE-2021-3121](https://nvd.nist.gov/vuln/detail/CVE-2021-3121)']

### Moderate
  
libtiff - ['[CVE-2020-35522](https://nvd.nist.gov/vuln/detail/CVE-2020-35522)', 
'[CVE-2020-35521](https://nvd.nist.gov/vuln/detail/CVE-2020-35521)']
  
consul - ['[CVE-2021-38698](https://nvd.nist.gov/vuln/detail/CVE-2021-38698)']

### Low
  
libsepol - ['[CVE-2021-36086](https://nvd.nist.gov/vuln/detail/CVE-2021-36086)', 
'[CVE-2021-36084](https://nvd.nist.gov/vuln/detail/CVE-2021-36084)', 
'[CVE-2021-36085](https://nvd.nist.gov/vuln/detail/CVE-2021-36085)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
libsepol-2.8-2.ph3.x86_64.rpm | size : 320K , sha256 : d819f720305005d85b092095f3e8585bdaff3d20e40a6508421374b3577330ba 
, build time : Wed, 22 Sep 2021 02:18:28 UTC
  
libsepol-devel-2.8-2.ph3.x86_64.rpm | size : 472K , sha256 : 
92de756f836487e00071122169679f3ff8c035a606a669e3345d78ac86cd2fb4 , build time : Wed, 22 Sep 2021 02:18:28 UTC
  
libsepol-2.8-2.ph3.x86_64.rpm | size : 320K , sha256 : d819f720305005d85b092095f3e8585bdaff3d20e40a6508421374b3577330ba 
, build time : Wed, 22 Sep 2021 02:18:28 UTC
  
libsepol-devel-2.8-2.ph3.x86_64.rpm | size : 472K , sha256 : 
92de756f836487e00071122169679f3ff8c035a606a669e3345d78ac86cd2fb4 , build time : Wed, 22 Sep 2021 02:18:28 UTC
  
libsepol-2.8-2.ph3.x86_64.rpm | size : 320K , sha256 : d819f720305005d85b092095f3e8585bdaff3d20e40a6508421374b3577330ba 
, build time : Wed, 22 Sep 2021 02:18:28 UTC
  
libsepol-devel-2.8-2.ph3.x86_64.rpm | size : 472K , sha256 : 
92de756f836487e00071122169679f3ff8c035a606a669e3345d78ac86cd2fb4 , build time : Wed, 22 Sep 2021 02:18:28 UTC
  
haproxy-2.2.6-3.ph3.x86_64.rpm | size : 1.1M , sha256 : d1ce25408354c7e48fa58e37975bd0306539f97d07c3a9ba3381be651a7784d9
 , build time : Wed, 22 Sep 2021 02:18:43 UTC
  
haproxy-doc-2.2.6-3.ph3.x86_64.rpm | size : 436K , sha256 : 
8545e74f580dc81b27e544656ab108a75d2da169f9d30a378d45ffd103b62a49 , build time : Wed, 22 Sep 2021 02:18:43 UTC
  
kubernetes-1.18.19-7.ph3.x86_64.rpm | size : 128M , sha256 : 
ec432c6de9621ddf628f27417f7575acddff0210d8bc3c97190e84db8c33e916 , build time : Wed, 22 Sep 2021 02:23:34 UTC
  
kubernetes-kubeadm-1.18.19-7.ph3.x86_64.rpm | size : 11M , sha256 : 
d903589c37d427b727ea8f535cb5956ddb61f223ff12eb6471b7ba49a7bcf586 , build time : Wed, 22 Sep 2021 02:23:34 UTC
  
kubernetes-kubectl-extras-1.18.19-7.ph3.x86_64.rpm | size : 35M , sha256 : 
2b2a4125952ab2f03950dcf794bf5c5b9a9604109f3a82b13d03a654dff61c03 , build time : Wed, 22 Sep 2021 02:23:34 UTC
  
kubernetes-pause-1.18.19-7.ph3.x86_64.rpm | size : 284K , sha256 : 
18b00437d281f45969324631934fcb8f9e8658e2c1f445e0759d5057b9f73c12 , build time : Wed, 22 Sep 2021 02:23:34 UTC
  
libtiff-4.1.0-3.ph3.x86_64.rpm | size : 464K , sha256 : b4334509c4b90e7947ad760e9744196204729858e0e7a474045a3ea392b8f6e4
 , build time : Wed, 22 Sep 2021 02:19:25 UTC
  
libtiff-devel-4.1.0-3.ph3.x86_64.rpm | size : 576K , sha256 : 
08c91f4d793582d94d29cb8bfdd57a7cdfe98688320c9c813871eb0565a53c58 , build time : Wed, 22 Sep 2021 02:19:25 UTC
  
libtiff-4.1.0-3.ph3.x86_64.rpm | size : 464K , sha256 : b4334509c4b90e7947ad760e9744196204729858e0e7a474045a3ea392b8f6e4
 , build time : Wed, 22 Sep 2021 02:19:25 UTC
  
libtiff-devel-4.1.0-3.ph3.x86_64.rpm | size : 576K , sha256 : 
08c91f4d793582d94d29cb8bfdd57a7cdfe98688320c9c813871eb0565a53c58 , build time : Wed, 22 Sep 2021 02:19:25 UTC
  
consul-1.8.14-3.ph3.x86_64.rpm | size : 20M , sha256 : b684b1de7d2db83450f27dd52d1e440a8b21c2319dbbdd7996932cb48a98b750 
, build time : Wed, 22 Sep 2021 02:19:41 UTC
  
consul-1.8.14-3.ph3.x86_64.rpm | size : 20M , sha256 : b684b1de7d2db83450f27dd52d1e440a8b21c2319dbbdd7996932cb48a98b750 
, build time : Wed, 22 Sep 2021 02:19:41 UTC
  
consul-1.8.14-3.ph3.x86_64.rpm | size : 20M , sha256 : b684b1de7d2db83450f27dd52d1e440a8b21c2319dbbdd7996932cb48a98b750 
, build time : Wed, 22 Sep 2021 02:19:41 UTC
  
consul-1.8.14-3.ph3.x86_64.rpm | size : 20M , sha256 : b684b1de7d2db83450f27dd52d1e440a8b21c2319dbbdd7996932cb48a98b750 
, build time : Wed, 22 Sep 2021 02:19:41 UTC
  
consul-1.8.14-3.ph3.x86_64.rpm | size : 20M , sha256 : b684b1de7d2db83450f27dd52d1e440a8b21c2319dbbdd7996932cb48a98b750 
, build time : Wed, 22 Sep 2021 02:19:41 UTC
  
consul-1.8.14-3.ph3.x86_64.rpm | size : 20M , sha256 : b684b1de7d2db83450f27dd52d1e440a8b21c2319dbbdd7996932cb48a98b750 
, build time : Wed, 22 Sep 2021 02:19:41 UTC
