



# Moderate Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2018-0044
  
Type            : Security
  
Severity        : ['Moderate']
  
Issue date      : 2018-05-09
  
Affected Release: 2.0

## Details
  
Updates of ['linux', 'linux-esx', 'linux-aws', 'linux-secure'] packages of Photon OS have been released.
## Affected Packages

### Moderate
  
linux - ['[CVE-2018-8043](https://nvd.nist.gov/vuln/detail/CVE-2018-8043)', 
'[CVE-2018-8087](https://nvd.nist.gov/vuln/detail/CVE-2018-8087)', 
'[CVE-2017-18224](https://nvd.nist.gov/vuln/detail/CVE-2017-18224)', 
'[CVE-2018-7273](https://nvd.nist.gov/vuln/detail/CVE-2018-7273)', 
'[CVE-2017-18241](https://nvd.nist.gov/vuln/detail/CVE-2017-18241)', 
'[CVE-2017-18216](https://nvd.nist.gov/vuln/detail/CVE-2017-18216)', 
'[CVE-2018-7755](https://nvd.nist.gov/vuln/detail/CVE-2018-7755)']
  
linux-esx - ['[CVE-2018-8043](https://nvd.nist.gov/vuln/detail/CVE-2018-8043)', 
'[CVE-2018-8087](https://nvd.nist.gov/vuln/detail/CVE-2018-8087)', 
'[CVE-2017-18224](https://nvd.nist.gov/vuln/detail/CVE-2017-18224)', 
'[CVE-2018-7273](https://nvd.nist.gov/vuln/detail/CVE-2018-7273)', 
'[CVE-2017-18241](https://nvd.nist.gov/vuln/detail/CVE-2017-18241)', 
'[CVE-2017-18216](https://nvd.nist.gov/vuln/detail/CVE-2017-18216)', 
'[CVE-2018-7755](https://nvd.nist.gov/vuln/detail/CVE-2018-7755)']
  
linux-aws - ['[CVE-2018-8043](https://nvd.nist.gov/vuln/detail/CVE-2018-8043)', 
'[CVE-2018-8087](https://nvd.nist.gov/vuln/detail/CVE-2018-8087)', 
'[CVE-2017-18224](https://nvd.nist.gov/vuln/detail/CVE-2017-18224)', 
'[CVE-2018-7273](https://nvd.nist.gov/vuln/detail/CVE-2018-7273)', 
'[CVE-2017-18241](https://nvd.nist.gov/vuln/detail/CVE-2017-18241)', 
'[CVE-2017-18216](https://nvd.nist.gov/vuln/detail/CVE-2017-18216)', 
'[CVE-2018-7755](https://nvd.nist.gov/vuln/detail/CVE-2018-7755)']
  
linux-secure - ['[CVE-2018-8043](https://nvd.nist.gov/vuln/detail/CVE-2018-8043)', 
'[CVE-2018-8087](https://nvd.nist.gov/vuln/detail/CVE-2018-8087)', 
'[CVE-2017-18224](https://nvd.nist.gov/vuln/detail/CVE-2017-18224)', 
'[CVE-2018-7273](https://nvd.nist.gov/vuln/detail/CVE-2018-7273)', 
'[CVE-2017-18241](https://nvd.nist.gov/vuln/detail/CVE-2017-18241)', 
'[CVE-2017-18216](https://nvd.nist.gov/vuln/detail/CVE-2017-18216)', 
'[CVE-2018-7755](https://nvd.nist.gov/vuln/detail/CVE-2018-7755)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx', 'linux-aws', 'linux-secure'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
linux-aws-debuginfo-4.9.98-2.ph2.x86_64.rpm | size : 468M , sha256 : 
bc0aff55f9118a4abb92221effbaa70229cc9b41c6dfb03aeee00aebb279ed26 , build time : Wed, 09 May 2018 14:59:29 UTC
  
linux-sound-4.9.98-2.ph2.x86_64.rpm | size : 264K , sha256 : 
e6ae4734a4a10b395545c6edbc724983adc9105a11362e27bc285130d6ebfe66 , build time : Wed, 09 May 2018 15:00:02 UTC
  
linux-aws-4.9.98-2.ph2.x86_64.rpm | size : 17M , sha256 : 
1e6b2f60df9adafc67d536ab92b4b9dbc01ef512852ca9a992c64e9162a11506 , build time : Wed, 09 May 2018 14:59:29 UTC
  
linux-aws-sound-4.9.98-2.ph2.x86_64.rpm | size : 260K , sha256 : 
ffb316f28b276868cdf1e3924b8a491b8ac64a9aa3df68cec0b3c2a581148111 , build time : Wed, 09 May 2018 14:59:29 UTC
  
linux-secure-4.9.98-2.ph2.x86_64.rpm | size : 21M , sha256 : 
b5680ec68d10a8564b7c37da404b3a75e29ec6516f9c5262a9d2b2fcc4e1ea7b , build time : Wed, 09 May 2018 16:19:32 UTC
  
linux-devel-4.9.98-2.ph2.x86_64.rpm | size : 11M , sha256 : 
15dc25c932bcd4cef4f2e031f308cbf8f6091c18cdf7bfeaf703002502bc2049 , build time : Wed, 09 May 2018 15:00:02 UTC
  
linux-aws-drivers-gpu-4.9.98-2.ph2.x86_64.rpm | size : 1.5M , sha256 : 
68b97b20ce97e9245ff9e2fa323a3968701eefa4bcf15d903b8d7f463a256d5f , build time : Wed, 09 May 2018 14:59:29 UTC
  
linux-aws-devel-4.9.98-2.ph2.x86_64.rpm | size : 11M , sha256 : 
7e3f3fa7a640425a29ee5ed604d4ef9b6f010e51f7d1574f412c1b1d149726d3 , build time : Wed, 09 May 2018 14:59:29 UTC
  
linux-docs-4.9.98-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
59ce4f35d7b23fc4ea7684ab287102d490004a9d169d4cb64842ee9df30a82a2 , build time : Wed, 09 May 2018 15:00:02 UTC
  
linux-secure-lkcm-4.9.98-2.ph2.x86_64.rpm | size : 24K , sha256 : 
e30a367c6eb987dafbc666174d7abc635be88a11c59ba3f413fbfae5d71db75e , build time : Wed, 09 May 2018 14:53:34 UTC
  
linux-secure-docs-4.9.98-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
c5ea3b589c3a9b700cc62acee5e76a53b4f9f2e44b40ae3edcb710f57f6132ed , build time : Wed, 09 May 2018 14:53:34 UTC
  
linux-esx-devel-4.9.98-2.ph2.x86_64.rpm | size : 11M , sha256 : 
a79c013484e55892281259c1503c44b8906b8533891d7573148b72fe7f869a5a , build time : Wed, 09 May 2018 14:47:50 UTC
  
linux-drivers-gpu-4.9.98-2.ph2.x86_64.rpm | size : 1.5M , sha256 : 
ded4f528a32cb8c7d6bb2b46db2522dbba31861f8a87972bbb44d40f8b54d4ca , build time : Wed, 09 May 2018 15:00:02 UTC
  
linux-aws-oprofile-4.9.98-2.ph2.x86_64.rpm | size : 32K , sha256 : 
ee489d7a00ee1cc48286985b9a4c8d624d8d9e09bb45c03d560ebcd357cb9bd3 , build time : Wed, 09 May 2018 14:59:29 UTC
  
linux-aws-docs-4.9.98-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
05ca76eaf37f878dee8705f8885eea27c09fd892e63f852f303b54719827c3f5 , build time : Wed, 09 May 2018 14:59:29 UTC
  
linux-secure-devel-4.9.98-2.ph2.x86_64.rpm | size : 11M , sha256 : 
42803059bbb01caa869988f8cd5e319c50b4d0cf2e2e7605cfa5aa7668a883c9 , build time : Wed, 09 May 2018 14:53:34 UTC
  
linux-secure-debuginfo-4.9.98-2.ph2.x86_64.rpm | size : 179M , sha256 : 
67f03ca3ee535dcdba7524c0a6500c3d1b61c57adcfdd9976cf0d298e738b8a7 , build time : Wed, 09 May 2018 14:53:34 UTC
  
linux-esx-debuginfo-4.9.98-2.ph2.x86_64.rpm | size : 204M , sha256 : 
e6672066ad89857acc77145141638bc3c0e611ab00d3d1823f96f92943266921 , build time : Wed, 09 May 2018 14:47:50 UTC
  
linux-esx-4.9.98-2.ph2.x86_64.rpm | size : 7.8M , sha256 : 
341f768efed9845c3a0df7071c873987b1b0b7c3b2c49bc7ca06d3f23e56d66d , build time : Wed, 09 May 2018 16:19:16 UTC
  
linux-oprofile-4.9.98-2.ph2.x86_64.rpm | size : 44K , sha256 : 
ce2cce5b8c792f060f6f9f95ee7b15b3b6b3667a50391d80236738405a73483c , build time : Wed, 09 May 2018 15:00:02 UTC
  
linux-tools-4.9.98-2.ph2.x86_64.rpm | size : 8.2M , sha256 : 
f4ce0a3538f002070167d3b738b171285dfed8ccca9d5fae563e7a4f53505af5 , build time : Wed, 09 May 2018 15:00:02 UTC
  
linux-esx-docs-4.9.98-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
764ded4cab4ebdb5cf8b9656d80d21762584f8982997bc763f762f8fa328e90b , build time : Wed, 09 May 2018 14:47:50 UTC
  
linux-aws-tools-4.9.98-2.ph2.x86_64.rpm | size : 8.2M , sha256 : 
a366f4e4c642c45d0c573ece4bb9e4471522764466251977f245681b0639bda3 , build time : Wed, 09 May 2018 14:59:29 UTC
  
linux-4.9.98-2.ph2.x86_64.rpm | size : 19M , sha256 : 7ec44e67c5ea8a7ffaea104baf3948fe56299df97b6e4686639239fc9936cf0e ,
 build time : Wed, 09 May 2018 16:18:56 UTC
  
linux-debuginfo-4.9.98-2.ph2.x86_64.rpm | size : 457M , sha256 : 
1adb0e90c28f931f03b8d16691d6aa2d31700aa0f7f380f8d504efddd7b787de , build time : Wed, 09 May 2018 15:00:02 UTC
  
linux-esx-docs-4.9.98-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
764ded4cab4ebdb5cf8b9656d80d21762584f8982997bc763f762f8fa328e90b , build time : Wed, 09 May 2018 14:47:50 UTC
  
linux-esx-debuginfo-4.9.98-2.ph2.x86_64.rpm | size : 204M , sha256 : 
e6672066ad89857acc77145141638bc3c0e611ab00d3d1823f96f92943266921 , build time : Wed, 09 May 2018 14:47:50 UTC
  
linux-esx-4.9.98-2.ph2.x86_64.rpm | size : 7.8M , sha256 : 
341f768efed9845c3a0df7071c873987b1b0b7c3b2c49bc7ca06d3f23e56d66d , build time : Wed, 09 May 2018 16:19:16 UTC
  
linux-esx-devel-4.9.98-2.ph2.x86_64.rpm | size : 11M , sha256 : 
a79c013484e55892281259c1503c44b8906b8533891d7573148b72fe7f869a5a , build time : Wed, 09 May 2018 14:47:50 UTC
  
linux-aws-drivers-gpu-4.9.98-2.ph2.x86_64.rpm | size : 1.5M , sha256 : 
68b97b20ce97e9245ff9e2fa323a3968701eefa4bcf15d903b8d7f463a256d5f , build time : Wed, 09 May 2018 14:59:29 UTC
  
linux-aws-oprofile-4.9.98-2.ph2.x86_64.rpm | size : 32K , sha256 : 
ee489d7a00ee1cc48286985b9a4c8d624d8d9e09bb45c03d560ebcd357cb9bd3 , build time : Wed, 09 May 2018 14:59:29 UTC
  
linux-aws-docs-4.9.98-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
05ca76eaf37f878dee8705f8885eea27c09fd892e63f852f303b54719827c3f5 , build time : Wed, 09 May 2018 14:59:29 UTC
  
linux-aws-debuginfo-4.9.98-2.ph2.x86_64.rpm | size : 468M , sha256 : 
bc0aff55f9118a4abb92221effbaa70229cc9b41c6dfb03aeee00aebb279ed26 , build time : Wed, 09 May 2018 14:59:29 UTC
  
linux-aws-4.9.98-2.ph2.x86_64.rpm | size : 17M , sha256 : 
1e6b2f60df9adafc67d536ab92b4b9dbc01ef512852ca9a992c64e9162a11506 , build time : Wed, 09 May 2018 14:59:29 UTC
  
linux-aws-devel-4.9.98-2.ph2.x86_64.rpm | size : 11M , sha256 : 
7e3f3fa7a640425a29ee5ed604d4ef9b6f010e51f7d1574f412c1b1d149726d3 , build time : Wed, 09 May 2018 14:59:29 UTC
  
linux-aws-sound-4.9.98-2.ph2.x86_64.rpm | size : 260K , sha256 : 
ffb316f28b276868cdf1e3924b8a491b8ac64a9aa3df68cec0b3c2a581148111 , build time : Wed, 09 May 2018 14:59:29 UTC
  
linux-aws-tools-4.9.98-2.ph2.x86_64.rpm | size : 8.2M , sha256 : 
a366f4e4c642c45d0c573ece4bb9e4471522764466251977f245681b0639bda3 , build time : Wed, 09 May 2018 14:59:29 UTC
  
linux-secure-devel-4.9.98-2.ph2.x86_64.rpm | size : 11M , sha256 : 
42803059bbb01caa869988f8cd5e319c50b4d0cf2e2e7605cfa5aa7668a883c9 , build time : Wed, 09 May 2018 14:53:34 UTC
  
linux-secure-4.9.98-2.ph2.x86_64.rpm | size : 21M , sha256 : 
b5680ec68d10a8564b7c37da404b3a75e29ec6516f9c5262a9d2b2fcc4e1ea7b , build time : Wed, 09 May 2018 16:19:32 UTC
  
linux-secure-lkcm-4.9.98-2.ph2.x86_64.rpm | size : 24K , sha256 : 
e30a367c6eb987dafbc666174d7abc635be88a11c59ba3f413fbfae5d71db75e , build time : Wed, 09 May 2018 14:53:34 UTC
  
linux-secure-docs-4.9.98-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
c5ea3b589c3a9b700cc62acee5e76a53b4f9f2e44b40ae3edcb710f57f6132ed , build time : Wed, 09 May 2018 14:53:34 UTC
  
linux-secure-debuginfo-4.9.98-2.ph2.x86_64.rpm | size : 179M , sha256 : 
67f03ca3ee535dcdba7524c0a6500c3d1b61c57adcfdd9976cf0d298e738b8a7 , build time : Wed, 09 May 2018 14:53:34 UTC
