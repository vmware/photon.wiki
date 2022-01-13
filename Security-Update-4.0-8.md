



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-0008
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2021-04-13
  
Affected Release: 4.0

## Details
  
Updates of ['ruby', 'redis', 'openvswitch', 'subversion', 'glibc', 'openldap'] packages of Photon OS have been released.
## Affected Packages

### Important
  
ruby - ['[CVE-2013-1655](https://nvd.nist.gov/vuln/detail/CVE-2013-1655)']
  
openvswitch - ['[CVE-2020-27827](https://nvd.nist.gov/vuln/detail/CVE-2020-27827)']
  
subversion - ['[CVE-2020-17525](https://nvd.nist.gov/vuln/detail/CVE-2020-17525)']
  
openldap - ['[CVE-2020-36227](https://nvd.nist.gov/vuln/detail/CVE-2020-36227)', 
'[CVE-2020-36228](https://nvd.nist.gov/vuln/detail/CVE-2020-36228)', 
'[CVE-2020-36222](https://nvd.nist.gov/vuln/detail/CVE-2020-36222)', 
'[CVE-2020-36223](https://nvd.nist.gov/vuln/detail/CVE-2020-36223)', 
'[CVE-2020-36230](https://nvd.nist.gov/vuln/detail/CVE-2020-36230)', 
'[CVE-2020-25692](https://nvd.nist.gov/vuln/detail/CVE-2020-25692)', 
'[CVE-2020-36221](https://nvd.nist.gov/vuln/detail/CVE-2020-36221)', 
'[CVE-2021-27212](https://nvd.nist.gov/vuln/detail/CVE-2021-27212)', 
'[CVE-2020-36226](https://nvd.nist.gov/vuln/detail/CVE-2020-36226)', 
'[CVE-2020-36224](https://nvd.nist.gov/vuln/detail/CVE-2020-36224)', 
'[CVE-2020-36229](https://nvd.nist.gov/vuln/detail/CVE-2020-36229)', 
'[CVE-2020-36225](https://nvd.nist.gov/vuln/detail/CVE-2020-36225)']

### Moderate
  
redis - ['[CVE-2021-3470](https://nvd.nist.gov/vuln/detail/CVE-2021-3470)']
  
glibc - ['[CVE-2020-27618](https://nvd.nist.gov/vuln/detail/CVE-2020-27618)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['glibc'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
ruby-2.7.3-1.ph4.aarch64.rpm | size : 9.1M , sha256 : 2ede0133ddbb1e197995ef212a750d3e15895df9917915a0e120d4c5556b2c3a ,
 build time : Mon, 12 Apr 2021 16:33:50 UTC
  
redis-6.0.9-1.ph4.aarch64.rpm | size : 1.2M , sha256 : 1fd732f8e59577212ebbd77209c4476e29a51dc9f4087326dd7d0734b9cffeb5 
, build time : Mon, 12 Apr 2021 16:33:53 UTC
  
openvswitch-devel-2.14.0-5.ph4.aarch64.rpm | size : 128K , sha256 : 
4423620bd47502b0b26a2e9ae2fa643560fa0b27dfdf2415f680d63634bf3a1b , build time : Mon, 12 Apr 2021 16:51:54 UTC
  
python3-openvswitch-2.14.0-5.ph4.aarch64.rpm | size : 96K , sha256 : 
5e28a0ede103deb7a1f298d644232cd40f786f56f9531d7abca9e82212b82be2 , build time : Mon, 12 Apr 2021 16:51:54 UTC
  
openvswitch-devel-static-2.14.0-5.ph4.aarch64.rpm | size : 1.5M , sha256 : 
15a5b56e7eed002586fe3a7b59270861c2ab70bccded4ff82362cd35213cda30 , build time : Mon, 12 Apr 2021 16:51:54 UTC
  
openvswitch-devel-static-2.14.0-5.ph4.x86_64.rpm | size : 1.5M , sha256 : 
056cd6ee46a1f717fa1989402d9e85b6a5194278807f9a6f41f107e37a20a2db , build time : Mon, 12 Apr 2021 16:49:23 UTC
  
openvswitch-doc-2.14.0-5.ph4.x86_64.rpm | size : 292K , sha256 : 
c3aba13dff4c3febd0cd1e72f78164245dea2e47fca81167f8a41839538190c5 , build time : Mon, 12 Apr 2021 16:49:23 UTC
  
subversion-1.14.1-1.ph4.x86_64.rpm | size : 2.2M , sha256 : 
9b921364ac548f4d5b80497851ca8a2d878866c32c316c32791be1d4b068ca81 , build time : Mon, 12 Apr 2021 16:42:40 UTC
  
subversion-devel-1.14.1-1.ph4.x86_64.rpm | size : 312K , sha256 : 
3dc965de1ca04d41e0be9cd8a45a5b8bf1988a1143870c12a6dae3688d0f9502 , build time : Mon, 12 Apr 2021 16:42:40 UTC
  
subversion-perl-1.14.1-1.ph4.x86_64.rpm | size : 1.1M , sha256 : 
737214083ca6efe20440e3870576a86cbcc522e2d70cbbf6198ec7cb0789a2b7 , build time : Mon, 12 Apr 2021 16:42:40 UTC
  
glibc-i18n-2.32-5.ph4.aarch64.rpm | size : 3.7M , sha256 : 
650bcc8edda66b67665467c80440f99c835163825b09ad990c66f61424f3bd66 , build time : Mon, 12 Apr 2021 16:31:44 UTC
  
glibc-devel-2.32-5.ph4.aarch64.rpm | size : 1.6M , sha256 : 
3c25ba0f305ec2f93e6e1fb8dddcf180dfbf15cd1ec33fb40cd632834901028c , build time : Mon, 12 Apr 2021 16:31:44 UTC
  
glibc-lang-2.32-5.ph4.aarch64.rpm | size : 720K , sha256 : 
ebd8a59f7ce540b97e98f55fc71b01593858d3e751fc4caf149aed7c6f1002ee , build time : Mon, 12 Apr 2021 16:31:44 UTC
  
glibc-i18n-2.32-5.ph4.aarch64.rpm | size : 3.7M , sha256 : 
650bcc8edda66b67665467c80440f99c835163825b09ad990c66f61424f3bd66 , build time : Mon, 12 Apr 2021 16:31:44 UTC
  
glibc-iconv-2.32-5.ph4.aarch64.rpm | size : 1.6M , sha256 : 
320afae17a9ee10fcba8e7bfb71316314ee5512a82eb664b46674b8a4bdb5f7e , build time : Mon, 12 Apr 2021 16:31:44 UTC
  
glibc-tools-2.32-5.ph4.aarch64.rpm | size : 292K , sha256 : 
d3472a450938b30eb49634891b3c1372c8ec822a557048cae0d93d43d208d828 , build time : Mon, 12 Apr 2021 16:31:44 UTC
  
glibc-nscd-2.32-5.ph4.aarch64.rpm | size : 72K , sha256 : 
cd63af0f5ee8daf9f0a93125dc757584879419db2b6e7f7162bc432c838d96b4 , build time : Mon, 12 Apr 2021 16:31:44 UTC
  
openldap-2.4.57-1.ph4.x86_64.rpm | size : 684K , sha256 : 
ef4cc48ea546d551d81199b0fe0a6e970d641a490711b2302acf86d6befc7eb8 , build time : Mon, 12 Apr 2021 16:41:00 UTC
