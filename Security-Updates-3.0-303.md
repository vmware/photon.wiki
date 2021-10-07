# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2021-3.0-0303    
Type : Security   
Severity : ['Important', 'Moderate']    
Issued on : 2021-09-22   
Affected Versions : Photon OS 3.0    
   
## Details   
An update of {'consul', 'haproxy', 'kubernetes', 'libtiff', 'libsepol', 'httpd'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
haproxy - ['[CVE-2021-40346](https://nvd.nist.gov/vuln/detail/CVE-2021-40346)']    
consul - ['[CVE-2021-3121](https://nvd.nist.gov/vuln/detail/CVE-2021-3121)', '[CVE-2021-37219](https://nvd.nist.gov/vuln/detail/CVE-2021-37219)']    
kubernetes - ['[CVE-2021-25741](https://nvd.nist.gov/vuln/detail/CVE-2021-25741)']    
httpd - ['[CVE-2021-33193](https://nvd.nist.gov/vuln/detail/CVE-2021-33193)']    
### Moderate    
consul - ['[CVE-2021-38698](https://nvd.nist.gov/vuln/detail/CVE-2021-38698)']   
libtiff - ['[CVE-2020-35521](https://nvd.nist.gov/vuln/detail/CVE-2020-35521)', '[CVE-2020-35522](https://nvd.nist.gov/vuln/detail/CVE-2020-35522)']   
libsepol - ['[CVE-2021-36085](https://nvd.nist.gov/vuln/detail/CVE-2021-36085)', '[CVE-2021-36084](https://nvd.nist.gov/vuln/detail/CVE-2021-36084)', '[CVE-2021-36086](https://nvd.nist.gov/vuln/detail/CVE-2021-36086)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
consul-1.8.14-3.ph3.x86_64.rpm , sha256 : b684b1de7d2db83450f27dd52d1e440a8b21c2319dbbdd7996932cb48a98b750 , size : 20M , build_date : Tue, 21 Sep 2021 19:19:41 PDT    
haproxy-2.2.6-3.ph3.x86_64.rpm , sha256 : d1ce25408354c7e48fa58e37975bd0306539f97d07c3a9ba3381be651a7784d9 , size : 1.1M , build_date : Tue, 21 Sep 2021 19:18:43 PDT    
haproxy-doc-2.2.6-3.ph3.x86_64.rpm , sha256 : 8545e74f580dc81b27e544656ab108a75d2da169f9d30a378d45ffd103b62a49 , size : 435K , build_date : Tue, 21 Sep 2021 19:18:43 PDT    
kubernetes-1.18.19-7.ph3.x86_64.rpm , sha256 : ec432c6de9621ddf628f27417f7575acddff0210d8bc3c97190e84db8c33e916 , size : 128M , build_date : Tue, 21 Sep 2021 19:23:34 PDT    
kubernetes-kubeadm-1.18.19-7.ph3.x86_64.rpm , sha256 : d903589c37d427b727ea8f535cb5956ddb61f223ff12eb6471b7ba49a7bcf586 , size : 11M , build_date : Tue, 21 Sep 2021 19:23:34 PDT    
kubernetes-kubectl-extras-1.18.19-7.ph3.x86_64.rpm , sha256 : 2b2a4125952ab2f03950dcf794bf5c5b9a9604109f3a82b13d03a654dff61c03 , size : 35M , build_date : Tue, 21 Sep 2021 19:23:34 PDT    
kubernetes-pause-1.18.19-7.ph3.x86_64.rpm , sha256 : 18b00437d281f45969324631934fcb8f9e8658e2c1f445e0759d5057b9f73c12 , size : 282K , build_date : Tue, 21 Sep 2021 19:23:34 PDT    
libsepol-2.8-2.ph3.x86_64.rpm , sha256 : d819f720305005d85b092095f3e8585bdaff3d20e40a6508421374b3577330ba , size : 319K , build_date : Tue, 21 Sep 2021 19:18:28 PDT    
libsepol-devel-2.8-2.ph3.x86_64.rpm , sha256 : 92de756f836487e00071122169679f3ff8c035a606a669e3345d78ac86cd2fb4 , size : 469K , build_date : Tue, 21 Sep 2021 19:18:28 PDT    
libtiff-4.1.0-3.ph3.x86_64.rpm , sha256 : b4334509c4b90e7947ad760e9744196204729858e0e7a474045a3ea392b8f6e4 , size : 462K , build_date : Tue, 21 Sep 2021 19:19:25 PDT    
libtiff-devel-4.1.0-3.ph3.x86_64.rpm , sha256 : 08c91f4d793582d94d29cb8bfdd57a7cdfe98688320c9c813871eb0565a53c58 , size : 573K , build_date : Tue, 21 Sep 2021 19:19:25 PDT    

