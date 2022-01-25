



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2018-0060
  
Type            : Security
  
Severity        : ['Critical', 'Moderate']
  
Issue date      : 2018-06-21
  
Affected Release: 2.0

## Details
  
Updates of ['libtiff', 'libsoup', 'glibc'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
libsoup - ['[CVE-2017-2885](https://nvd.nist.gov/vuln/detail/CVE-2017-2885)']

### Moderate
  
libtiff - ['[CVE-2018-10963](https://nvd.nist.gov/vuln/detail/CVE-2018-10963)']
  
glibc - ['[CVE-2017-15671](https://nvd.nist.gov/vuln/detail/CVE-2017-15671)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['glibc'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
libtiff-devel-4.0.9-6.ph2.x86_64.rpm | size : 552K , sha256 : 
9964cb6db76ef320f48af82c882c313758ac98ae80731b30202a0fbd54c85a14 , build time : Wed, 20 Jun 2018 14:07:02 UTC
  
libtiff-debuginfo-4.0.9-6.ph2.x86_64.rpm | size : 1.2M , sha256 : 
211d028547fcad1063398dbe86cd6d54b71fde96f61104c8ee6f74defe172022 , build time : Wed, 20 Jun 2018 14:07:02 UTC
  
libtiff-4.0.9-6.ph2.x86_64.rpm | size : 456K , sha256 : c0f969409072bff742e28967fa659a5321b8a77dcc0c586c249d4d6df8373e31
 , build time : Wed, 20 Jun 2018 14:07:02 UTC
  
libsoup-2.57.1-3.ph2.x86_64.rpm | size : 332K , sha256 : 
1bdacd7a98b9b8727cfec7fd3ed55418dc0d7cb079b1bd7c40d8b8e44c36fb32 , build time : Wed, 20 Jun 2018 14:07:00 UTC
  
libsoup-lang-2.57.1-3.ph2.x86_64.rpm | size : 64K , sha256 : 
08b4807cfbb68a4e8a52b1828c5b531d61dccf87d72bc3177f2b40e35ef1b1cc , build time : Wed, 20 Jun 2018 14:07:00 UTC
  
libsoup-debuginfo-2.57.1-3.ph2.x86_64.rpm | size : 1.1M , sha256 : 
7e51070309f1f3294d3ab7a3d57b385a183d784d74b041982f3ebf2a7e8a3e3a , build time : Wed, 20 Jun 2018 14:07:00 UTC
  
libsoup-doc-2.57.1-3.ph2.x86_64.rpm | size : 324K , sha256 : 
2178b977b515e62aa06feacd2d2015280e09ab9a9c53b4e95b9ee594055bf1e0 , build time : Wed, 20 Jun 2018 14:07:00 UTC
  
libsoup-devel-2.57.1-3.ph2.x86_64.rpm | size : 432K , sha256 : 
4bd779a8293906bf13cdb7f758593b065380f1b2c2d28e470d07111fb1509f82 , build time : Wed, 20 Jun 2018 14:07:00 UTC
  
glibc-lang-2.26-11.ph2.x86_64.rpm | size : 1.4M , sha256 : 
485ff2de2d16e30876a7f300eec87962c68d77212748603313b0c048d79555ec , build time : Wed, 20 Jun 2018 13:58:49 UTC
  
glibc-i18n-2.26-11.ph2.x86_64.rpm | size : 3.4M , sha256 : 
ce52ea461bef8b74a9090cf7461adc6576a697ef3ecf51b9d3ad6adeea67a798 , build time : Wed, 20 Jun 2018 13:58:49 UTC
  
glibc-tools-2.26-11.ph2.x86_64.rpm | size : 392K , sha256 : 
a485b7aea143a47ed711904dc58275c19f472edea4cacc89a0dcd4af1091e3f3 , build time : Wed, 20 Jun 2018 13:58:49 UTC
  
glibc-devel-2.26-11.ph2.x86_64.rpm | size : 3.0M , sha256 : 
998f898e6f4c36e56bf5df44d4a91005a50c8e9114d98d82bf40a21351040b1e , build time : Wed, 20 Jun 2018 13:58:49 UTC
  
glibc-debuginfo-2.26-11.ph2.x86_64.rpm | size : 17M , sha256 : 
3073382a0ad6b800e01fc6fc5bd3b23867dda0008a2ad9f8b765480b11b28427 , build time : Wed, 20 Jun 2018 13:58:49 UTC
  
glibc-iconv-2.26-11.ph2.x86_64.rpm | size : 2.6M , sha256 : 
f951d6236cf72d1a96d09c66e4c273dfc6c585e35b340c2b0c0c407e8a30860a , build time : Wed, 20 Jun 2018 13:58:49 UTC
  
glibc-nscd-2.26-11.ph2.x86_64.rpm | size : 80K , sha256 : 
d8cd67faa4c73650e77236f4b1fbf3f010c5184e6b460597475e1c0ec436fb64 , build time : Wed, 20 Jun 2018 13:58:49 UTC
  
glibc-2.26-11.ph2.x86_64.rpm | size : 3.5M , sha256 : 7d100ec09aaa2791463e5f51f5b26ea50645d125ba527f9d9fd9eb819255ddf4 ,
 build time : Wed, 20 Jun 2018 13:58:49 UTC
