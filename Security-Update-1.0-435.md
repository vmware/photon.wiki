



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-0435
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2021-09-21
  
Affected Release: 1.0

## Details
  
Updates of ['haproxy', 'httpd', 'libsepol', 'kubernetes'] packages of Photon OS have been released.
## Affected Packages

### Important
  
haproxy - ['[CVE-2021-40346](https://nvd.nist.gov/vuln/detail/CVE-2021-40346)']
  
httpd - ['[CVE-2021-33193](https://nvd.nist.gov/vuln/detail/CVE-2021-33193)']
  
kubernetes - ['[CVE-2021-25741](https://nvd.nist.gov/vuln/detail/CVE-2021-25741)']

### Moderate
  
libsepol - ['[CVE-2021-36084](https://nvd.nist.gov/vuln/detail/CVE-2021-36084)', 
'[CVE-2021-36085](https://nvd.nist.gov/vuln/detail/CVE-2021-36085)', 
'[CVE-2021-36086](https://nvd.nist.gov/vuln/detail/CVE-2021-36086)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
haproxy-doc-2.0.10-3.ph1.x86_64.rpm | size : 400K , sha256 : 
40aa64db3f763d0a1b5ada65d251c53754618646c0f1d754ac8a3ee2942abc3e , build time : Tue, 21 Sep 2021 11:32:26 UTC
  
haproxy-2.0.10-3.ph1.x86_64.rpm | size : 880K , sha256 : 
3b62a4472f74721b6279ae2fe5c6434fe4c2905427deee4dbaa2942308011586 , build time : Tue, 21 Sep 2021 11:32:26 UTC
  
httpd-2.4.48-2.ph1.x86_64.rpm | size : 1.8M , sha256 : 04a0e852c255b1ddce1f5f7e0e71d6b08530a4ba1430b228f8359e9ae9c76b7b 
, build time : Tue, 21 Sep 2021 11:35:24 UTC
  
httpd-docs-2.4.48-2.ph1.x86_64.rpm | size : 5.5M , sha256 : 
7869f6459e06925b72a630557845bb4db8395f8643497088536a7b497c116ac9 , build time : Tue, 21 Sep 2021 11:35:24 UTC
  
httpd-devel-2.4.48-2.ph1.x86_64.rpm | size : 204K , sha256 : 
af7f1419ac77bea94aed5c2c0d2af206dc364d5323f71f942c57282a4253296e , build time : Tue, 21 Sep 2021 11:35:24 UTC
  
httpd-tools-2.4.48-2.ph1.x86_64.rpm | size : 20K , sha256 : 
eadd154b58fcaca9c4b1fa1d7555a464ee37f682981727ad7589eb655ee8c2ff , build time : Tue, 21 Sep 2021 11:35:24 UTC
  
libsepol-devel-2.5-3.ph1.x86_64.rpm | size : 404K , sha256 : 
32375f997bfddcfdaa4002610a2ba4d6f3ca08a81636a9fc6b1d7c1f9a453d23 , build time : Tue, 21 Sep 2021 11:31:58 UTC
  
libsepol-2.5-3.ph1.x86_64.rpm | size : 260K , sha256 : 46c1ac00bc1076c6003f4b2417efc50932c96fdc0033f3c4112f974b43bc897a 
, build time : Tue, 21 Sep 2021 11:31:58 UTC
  
kubernetes-pause-1.17.11-5.ph1.x86_64.rpm | size : 320K , sha256 : 
13c59ab4ec85c29db616b03a148a1311ffbbb5d18cedaa669c837223ba27d45f , build time : Tue, 21 Sep 2021 11:37:43 UTC
  
kubernetes-kubectl-extras-1.17.11-5.ph1.x86_64.rpm | size : 38M , sha256 : 
6fba90faa6240c6f7978a6ce1972e19448ec67272c281c11c1f6c2f444c09995 , build time : Tue, 21 Sep 2021 11:37:43 UTC
  
kubernetes-kubeadm-1.17.11-5.ph1.x86_64.rpm | size : 12M , sha256 : 
a0d8f5ae893ff37e6229a7ca68c220df7d225ac278cf402f5d083ed933cc7ace , build time : Tue, 21 Sep 2021 11:37:43 UTC
  
kubernetes-1.17.11-5.ph1.x86_64.rpm | size : 143M , sha256 : 
5d64455161a0831a2f819775fae235af1c2836c992e32ded4d3a697c651fb3be , build time : Tue, 21 Sep 2021 11:37:43 UTC
