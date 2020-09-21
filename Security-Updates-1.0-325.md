# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2020-1.0-0325    
Type : Security   
Severity : ['Critical', 'Important', 'Moderate']    
Issued on : 2020-09-19   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'cifs-utils', 'kubernetes', 'libxml2'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
libxml2 - ['[CVE-2020-24977](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-24977)']    
### Important    
cifs-utils - ['[CVE-2020-14342](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14342)']    
### Moderate    
kubernetes - ['[CVE-2020-8555](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-8555)', '[CVE-2019-11252](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-11252)', '[CVE-2020-8559](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-8559)', '[CVE-2020-8557](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-8557)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
cifs-utils-6.4-3.ph1.x86_64.rpm , sha256 : dc2e130e980d44bff95e1e82bd614891485a5e37c0293d445e823278b7de306f , size : 38K , build_date : Fri, 18 Sep 2020 02:54:00 UTC    
cifs-utils-devel-6.4-3.ph1.x86_64.rpm , sha256 : b5bf144a77c8d16a4639abd5d16ad65fef313a8e19b1929570c32b9ba1a99a75 , size : 8.7K , build_date : Fri, 18 Sep 2020 02:54:00 UTC    
kubernetes-1.17.11-1.ph1.x86_64.rpm , sha256 : 5a1d95ace7a00fed6aa64c231979ed9efcccbf41798458cfe26d645ae893f613 , size : 143M , build_date : Fri, 18 Sep 2020 03:07:19 UTC    
kubernetes-kubeadm-1.17.11-1.ph1.x86_64.rpm , sha256 : 14b21b1742b1f4419ef296641035739564cea63b59214b7cc8851d67ed67e6f8 , size : 12M , build_date : Fri, 18 Sep 2020 03:07:19 UTC    
kubernetes-kubectl-extras-1.17.11-1.ph1.x86_64.rpm , sha256 : de78fa53c20a502a28c2009fc0c1ea95c0f1fadd72d67be31ac3bc577860f2a8 , size : 38M , build_date : Fri, 18 Sep 2020 03:07:19 UTC    
kubernetes-pause-1.17.11-1.ph1.x86_64.rpm , sha256 : f203afb9a6d9ef68ff3e85483fac3d28a33d67ee29c349cae12099ea56998ba2 , size : 316K , build_date : Fri, 18 Sep 2020 03:07:19 UTC    
libxml2-2.9.10-3.ph1.x86_64.rpm , sha256 : 247f5360b0572f8e5b9989cfc0d645307417bea3634d20f07c145bc04af2efdc , size : 1.5M , build_date : Fri, 18 Sep 2020 02:54:48 UTC    
libxml2-devel-2.9.10-3.ph1.x86_64.rpm , sha256 : 82ef378656f053de4f0bbb98cb4da87afce8bbe4247c641e1c815e0cf2edf264 , size : 93K , build_date : Fri, 18 Sep 2020 02:54:48 UTC    
libxml2-python-2.9.10-3.ph1.x86_64.rpm , sha256 : f1b1942b17bb75149c45e6c1df8adc81bb9f55b5d2dd6fef9ebbb76abb6dd27c , size : 184K , build_date : Fri, 18 Sep 2020 02:54:48 UTC    
python3-libxml2-2.9.10-3.ph1.x86_64.rpm , sha256 : 831f06bd6b5c4401cd69fbd2a56c7c2ddf57edfb505ae89bea58d3270c39eab5 , size : 184K , build_date : Fri, 18 Sep 2020 02:54:48 UTC    

