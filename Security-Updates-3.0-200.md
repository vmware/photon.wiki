# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2021-3.0-0200    
Type : Security   
Severity : ['Important', 'Moderate']    
Issued on : 2021-02-27   
Affected Versions : Photon OS 3.0    
   
## Details   
An update of {'openssl', 'salt3', 'go', 'openldap', 'nxtgn-openssl'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
openssl - ['[CVE-2021-23840](https://nvd.nist.gov/vuln/detail/CVE-2021-23840)', '[CVE-2021-23839](https://nvd.nist.gov/vuln/detail/CVE-2021-23839)']    
salt3 - ['[CVE-2020-28243](https://nvd.nist.gov/vuln/detail/CVE-2020-28243)', '[CVE-2020-28972](https://nvd.nist.gov/vuln/detail/CVE-2020-28972)', '[CVE-2021-3144](https://nvd.nist.gov/vuln/detail/CVE-2021-3144)', '[CVE-2021-25281](https://nvd.nist.gov/vuln/detail/CVE-2021-25281)', '[CVE-2020-35662](https://nvd.nist.gov/vuln/detail/CVE-2020-35662)', '[CVE-2021-25283](https://nvd.nist.gov/vuln/detail/CVE-2021-25283)']    
go - ['[CVE-2021-3115](https://nvd.nist.gov/vuln/detail/CVE-2021-3115)']    
openldap - ['[CVE-2020-36226](https://nvd.nist.gov/vuln/detail/CVE-2020-36226)', '[CVE-2020-36227](https://nvd.nist.gov/vuln/detail/CVE-2020-36227)', '[CVE-2020-36223](https://nvd.nist.gov/vuln/detail/CVE-2020-36223)', '[CVE-2020-36221](https://nvd.nist.gov/vuln/detail/CVE-2020-36221)', '[CVE-2020-36222](https://nvd.nist.gov/vuln/detail/CVE-2020-36222)', '[CVE-2020-36228](https://nvd.nist.gov/vuln/detail/CVE-2020-36228)', '[CVE-2020-36230](https://nvd.nist.gov/vuln/detail/CVE-2020-36230)', '[CVE-2020-36224](https://nvd.nist.gov/vuln/detail/CVE-2020-36224)', '[CVE-2020-36229](https://nvd.nist.gov/vuln/detail/CVE-2020-36229)', '[CVE-2020-36225](https://nvd.nist.gov/vuln/detail/CVE-2020-36225)']    
nxtgn-openssl - ['[CVE-2021-23840](https://nvd.nist.gov/vuln/detail/CVE-2021-23840)']    
### Moderate    
openssl - ['[CVE-2021-23841](https://nvd.nist.gov/vuln/detail/CVE-2021-23841)']   
salt3 - ['[CVE-2021-25282](https://nvd.nist.gov/vuln/detail/CVE-2021-25282)', '[CVE-2021-3148](https://nvd.nist.gov/vuln/detail/CVE-2021-3148)']   
nxtgn-openssl - ['[CVE-2021-23841](https://nvd.nist.gov/vuln/detail/CVE-2021-23841)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
salt3-2019.2.8-3.ph3.noarch.rpm , sha256 : 39d51931f65657428c2374725033190c3e3a3a5909d6b23dade4a5c811041c9b , size : 14M , build_date : Fri, 26 Feb 2021 04:04:50 PST    
salt3-api-2019.2.8-3.ph3.noarch.rpm , sha256 : 1c67624dfbe3047309a7fe7c9503fb1dd1c4539be9f1b5cc062f2d3e981e3013 , size : 9.6K , build_date : Fri, 26 Feb 2021 04:04:50 PST    
salt3-cloud-2019.2.8-3.ph3.noarch.rpm , sha256 : f90b2dbd80fa29b3c09aa1985d26a8aa9f4fc51cc3ebef3d74928669674c1301 , size : 14K , build_date : Fri, 26 Feb 2021 04:04:50 PST    
salt3-master-2019.2.8-3.ph3.noarch.rpm , sha256 : b1b83591f9b4a9505bd1b2fbb76d03cf6798368f5f2b95c11ff15c465b2fd9bd , size : 3.0M , build_date : Fri, 26 Feb 2021 04:04:50 PST    
salt3-minion-2019.2.8-3.ph3.noarch.rpm , sha256 : cb6ab4f1274d4bdc70d0b607069633629772140d6379a8fdf11baa3304b26da5 , size : 27K , build_date : Fri, 26 Feb 2021 04:04:50 PST    
salt3-proxy-2019.2.8-3.ph3.noarch.rpm , sha256 : 3d0aaeaddde5b30c08f47b7799a40754d53093ad67a667f885c4806a1f581b46 , size : 9.8K , build_date : Fri, 26 Feb 2021 04:04:50 PST    
salt3-spm-2019.2.8-3.ph3.noarch.rpm , sha256 : 84bf00d04887add82439d023c9b8d236e3f2eaffb6a52a36bbdd9a8b57ce9542 , size : 9.4K , build_date : Fri, 26 Feb 2021 04:04:50 PST    
salt3-ssh-2019.2.8-3.ph3.noarch.rpm , sha256 : 0c94ea594ff2d35364e7b75376995ea3315bee537013bf6edeb060501c206828 , size : 12K , build_date : Fri, 26 Feb 2021 04:04:50 PST    
salt3-syndic-2019.2.8-3.ph3.noarch.rpm , sha256 : c752a79a798a0af9d4e0202db306431f74a089c142a8175eaf5dac341e84113e , size : 9.8K , build_date : Fri, 26 Feb 2021 04:04:50 PST    
go-1.13.15-3.ph3.x86_64.rpm , sha256 : 613a4f9d995dd3e824ab5d51773c65dbaaa5279811d0af489f0f3a47ecca9cc9 , size : 119M , build_date : Fri, 26 Feb 2021 04:08:29 PST    
go-md2man-2.0.0-4.ph3.x86_64.rpm , sha256 : 8cacd4d5b02cfe10fb1a92544d02e1a651edf439ba374d5bb9c1124a6f809314 , size : 879K , build_date : Fri, 26 Feb 2021 04:10:45 PST    
nxtgn-openssl-1.1.1j-1.ph3.x86_64.rpm , sha256 : cc7aeabeae68a1bb82ed3a08bed0c92026f426fc6673d0ede7f9c4dbf80efc59 , size : 1.9M , build_date : Fri, 26 Feb 2021 04:08:57 PST    
nxtgn-openssl-c_rehash-1.1.1j-1.ph3.x86_64.rpm , sha256 : 0de97e0c3bcb653438e32822e0c45a17aa2bcc799751b748bcdae8908f015748 , size : 13K , build_date : Fri, 26 Feb 2021 04:08:57 PST    
nxtgn-openssl-devel-1.1.1j-1.ph3.x86_64.rpm , sha256 : 196def3ce7fd52833169219365493be688def728e45315104592afa777f0a7ef , size : 2.1M , build_date : Fri, 26 Feb 2021 04:08:57 PST    
nxtgn-openssl-perl-1.1.1j-1.ph3.x86_64.rpm , sha256 : c163f406a553a93c1f84d7596b83821896de70ce3fa4c5778d80fbcb69791e41 , size : 15K , build_date : Fri, 26 Feb 2021 04:08:57 PST    
openldap-2.4.57-1.ph3.x86_64.rpm , sha256 : 7230957a2eaae1c56adf81fc5f343ebf62503ab980057e003c20d7e246c4dd6d , size : 887K , build_date : Fri, 26 Feb 2021 04:04:22 PST    
openssl-1.0.2y-1.ph3.x86_64.rpm , sha256 : d869874a92afc8d929db322b5ac151dec56d69a5052f27b1860af11f3f4ce32c , size : 2.1M , build_date : Fri, 26 Feb 2021 04:01:43 PST    
openssl-c_rehash-1.0.2y-1.ph3.x86_64.rpm , sha256 : 12b7e385fd02f27f6cd910e829253ff34e0c23c79de24a8d99662d37adfe8553 , size : 13K , build_date : Fri, 26 Feb 2021 04:01:43 PST    
openssl-devel-1.0.2y-1.ph3.x86_64.rpm , sha256 : 7370ca939073fc9e1de5e582a34f868c9ce2f8b0f0bda79bd85e30b7aca9eeaa , size : 3.2M , build_date : Fri, 26 Feb 2021 04:01:43 PST    
openssl-perl-1.0.2y-1.ph3.x86_64.rpm , sha256 : e4eea8edb3dd806b03ec15d86316949fa1f7baf1094589b85fdc9ec60b64651d , size : 15K , build_date : Fri, 26 Feb 2021 04:01:43 PST    

