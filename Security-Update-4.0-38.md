



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-0038
  
Type            : Security
  
Severity        : ['Critical', 'Important']
  
Issue date      : 2021-06-02
  
Affected Release: 4.0

## Details
  
Updates of ['ansible', 'glibc'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
glibc - ['[CVE-2021-33574](https://nvd.nist.gov/vuln/detail/CVE-2021-33574)']

### Important
  
ansible - ['[CVE-2020-20178](https://nvd.nist.gov/vuln/detail/CVE-2020-20178)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['glibc'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
ansible-2.9.22-1.ph4.noarch.rpm | size : 15M , sha256 : a6a781fe1a77e95318596a146d80a9c69453766b3a2828d781417dd6a233144f
 , build time : Fri, 04 Jun 2021 02:58:39 UTC
  
glibc-2.32-6.ph4.aarch64.rpm | size : 2.4M , sha256 : 69109ef6ece1b92590f47563af38b5cc63f5995afa148f9300f4eac01856330c ,
 build time : Fri, 04 Jun 2021 02:56:42 UTC
  
glibc-devel-2.32-6.ph4.aarch64.rpm | size : 1.6M , sha256 : 
9f755e2b230f42783ca2242cab03b2e6b98afb2d6009ceacee36989e6ee1728d , build time : Fri, 04 Jun 2021 02:56:42 UTC
  
glibc-lang-2.32-6.ph4.aarch64.rpm | size : 720K , sha256 : 
014ab3cf75c8bcb51c66a1c0c4c83f4d85e26af0f1804e70a25219a93d55ee70 , build time : Fri, 04 Jun 2021 02:56:42 UTC
  
glibc-i18n-2.32-6.ph4.x86_64.rpm | size : 3.7M , sha256 : 
880891f75c7a9b9f57dcaf943ea7d64e9db6521824f0910f99383a7327e7f6fa , build time : Fri, 04 Jun 2021 02:56:10 UTC
  
glibc-iconv-2.32-6.ph4.aarch64.rpm | size : 1.6M , sha256 : 
64d950d9f89d0c8569d2bdb5990ea82c5aaf27dc68da4c0f6af5c90ea3eb3900 , build time : Fri, 04 Jun 2021 02:56:42 UTC
  
glibc-tools-2.32-6.ph4.aarch64.rpm | size : 292K , sha256 : 
3e95635353551a7491302118a5083ab33eb39584b379822b3a4a083b683c85eb , build time : Fri, 04 Jun 2021 02:56:42 UTC
  
glibc-nscd-2.32-6.ph4.aarch64.rpm | size : 72K , sha256 : 
51860e4b9d7734579c5624925e08af09394a683dd7fa9526f277bcb5b518f445 , build time : Fri, 04 Jun 2021 02:56:42 UTC
