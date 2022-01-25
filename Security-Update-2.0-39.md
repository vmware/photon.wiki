



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2018-0039
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2018-04-27
  
Affected Release: 2.0

## Details
  
Updates of ['libvirt', 'httpd', 'zsh', 'libtiff', 'openjdk8', 'librelp'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
librelp - ['[CVE-2018-1000140](https://nvd.nist.gov/vuln/detail/CVE-2018-1000140)']

### Important
  
libvirt - ['[CVE-2018-1064](https://nvd.nist.gov/vuln/detail/CVE-2018-1064)']
  
httpd - ['[CVE-2018-1303](https://nvd.nist.gov/vuln/detail/CVE-2018-1303)']
  
zsh - ['[CVE-2018-1083](https://nvd.nist.gov/vuln/detail/CVE-2018-1083)']
  
openjdk8 - ['[CVE-2018-2814](https://nvd.nist.gov/vuln/detail/CVE-2018-2814)', 
'[CVE-2018-2811](https://nvd.nist.gov/vuln/detail/CVE-2018-2811)', 
'[CVE-2018-2826](https://nvd.nist.gov/vuln/detail/CVE-2018-2826)', 
'[CVE-2018-2794](https://nvd.nist.gov/vuln/detail/CVE-2018-2794)', 
'[CVE-2018-2825](https://nvd.nist.gov/vuln/detail/CVE-2018-2825)']

### Moderate
  
httpd - ['[CVE-2018-1301](https://nvd.nist.gov/vuln/detail/CVE-2018-1301)', 
'[CVE-2018-1302](https://nvd.nist.gov/vuln/detail/CVE-2018-1302)']
  
libtiff - ['[CVE-2017-11613](https://nvd.nist.gov/vuln/detail/CVE-2017-11613)', 
'[CVE-2018-5784](https://nvd.nist.gov/vuln/detail/CVE-2018-5784)']
  
openjdk8 - ['[CVE-2018-2795](https://nvd.nist.gov/vuln/detail/CVE-2018-2795)', 
'[CVE-2018-2799](https://nvd.nist.gov/vuln/detail/CVE-2018-2799)', 
'[CVE-2018-2798](https://nvd.nist.gov/vuln/detail/CVE-2018-2798)', 
'[CVE-2018-2797](https://nvd.nist.gov/vuln/detail/CVE-2018-2797)', 
'[CVE-2018-2796](https://nvd.nist.gov/vuln/detail/CVE-2018-2796)', 
'[CVE-2018-2815](https://nvd.nist.gov/vuln/detail/CVE-2018-2815)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
libvirt-devel-3.2.0-5.ph2.x86_64.rpm | size : 204K , sha256 : 
ac99ff83a4a52f5be7c801e56c288cff3135c3d4637cffb765e7c91d0ac23ef2 , build time : Thu, 26 Apr 2018 19:00:17 UTC
  
libvirt-docs-3.2.0-5.ph2.x86_64.rpm | size : 6.3M , sha256 : 
595345eb237737e9d20b09eda958f85c3451685d26e67cb97ee84afd58ee1cf3 , build time : Thu, 26 Apr 2018 19:00:17 UTC
  
libvirt-debuginfo-3.2.0-5.ph2.x86_64.rpm | size : 18M , sha256 : 
58f5c825eefbdb1b451914555afa5524cdacffe9cc32b218d04a1fceccf9d3b1 , build time : Thu, 26 Apr 2018 19:00:17 UTC
  
libvirt-3.2.0-5.ph2.x86_64.rpm | size : 5.4M , sha256 : 5c182ddee77aab5d957483f6a963721da28b9442e0f9160bebebed2efee42178
 , build time : Thu, 26 Apr 2018 19:00:17 UTC
  
httpd-debuginfo-2.4.33-1.ph2.x86_64.rpm | size : 5.2M , sha256 : 
4fe71eb468480a9f6fb35e3096fce410865bbd21b5de519ccd4aba79ba2beb87 , build time : Thu, 26 Apr 2018 19:20:30 UTC
  
httpd-docs-2.4.33-1.ph2.x86_64.rpm | size : 5.3M , sha256 : 
4d0e16416af4c691d3eda2472c0858ea9c4dadc110996a9969189cf67bb3e5a8 , build time : Thu, 26 Apr 2018 19:20:30 UTC
  
httpd-2.4.33-1.ph2.x86_64.rpm | size : 1.9M , sha256 : 571d0007e2e21a4a655009fd7785e0978070fbedfeb26262f2c78692adc07d29 
, build time : Thu, 26 Apr 2018 19:20:30 UTC
  
httpd-devel-2.4.33-1.ph2.x86_64.rpm | size : 192K , sha256 : 
11a61a36418cf639ecb2b17f469a6a5c5c75bd7e5eec832bd8ebb337b8d1e0ef , build time : Thu, 26 Apr 2018 19:20:30 UTC
  
httpd-tools-2.4.33-1.ph2.x86_64.rpm | size : 20K , sha256 : 
1597d3ae1744b27fdd746a5a9d4d52c2ffa6648ad27b82705b006482a0b2acff , build time : Thu, 26 Apr 2018 19:20:30 UTC
  
httpd-debuginfo-2.4.33-1.ph2.x86_64.rpm | size : 5.2M , sha256 : 
4fe71eb468480a9f6fb35e3096fce410865bbd21b5de519ccd4aba79ba2beb87 , build time : Thu, 26 Apr 2018 19:20:30 UTC
  
httpd-docs-2.4.33-1.ph2.x86_64.rpm | size : 5.3M , sha256 : 
4d0e16416af4c691d3eda2472c0858ea9c4dadc110996a9969189cf67bb3e5a8 , build time : Thu, 26 Apr 2018 19:20:30 UTC
  
httpd-2.4.33-1.ph2.x86_64.rpm | size : 1.9M , sha256 : 571d0007e2e21a4a655009fd7785e0978070fbedfeb26262f2c78692adc07d29 
, build time : Thu, 26 Apr 2018 19:20:30 UTC
  
httpd-devel-2.4.33-1.ph2.x86_64.rpm | size : 192K , sha256 : 
11a61a36418cf639ecb2b17f469a6a5c5c75bd7e5eec832bd8ebb337b8d1e0ef , build time : Thu, 26 Apr 2018 19:20:30 UTC
  
httpd-tools-2.4.33-1.ph2.x86_64.rpm | size : 20K , sha256 : 
1597d3ae1744b27fdd746a5a9d4d52c2ffa6648ad27b82705b006482a0b2acff , build time : Thu, 26 Apr 2018 19:20:30 UTC
  
zsh-5.3.1-7.ph2.x86_64.rpm | size : 3.0M , sha256 : 119572f3d70d64bc440615445a75d92be0d4afd423ae9b702497067e0580f13c , 
build time : Thu, 26 Apr 2018 19:26:02 UTC
  
zsh-html-5.3.1-7.ph2.x86_64.rpm | size : 580K , sha256 : 
1e9a0acc1019d1f99df6ac17cafc802458de33c099cb723e28168ab3173d1d13 , build time : Thu, 26 Apr 2018 19:26:02 UTC
  
zsh-debuginfo-5.3.1-7.ph2.x86_64.rpm | size : 1.9M , sha256 : 
ab417fcda1e96b78a2e631e87df466a615cbb53618f7753b7000f7fdc41a0650 , build time : Thu, 26 Apr 2018 19:26:02 UTC
  
libtiff-4.0.9-4.ph2.x86_64.rpm | size : 456K , sha256 : d0c3f314c1f8b3b846898ff52b0362de79c0d04596064a26a3b82a0bfb6432c7
 , build time : Thu, 26 Apr 2018 17:45:49 UTC
  
libtiff-devel-4.0.9-4.ph2.x86_64.rpm | size : 552K , sha256 : 
147b987f8533fe1b22426056ed395bceda2094195470665643195bf10f38455b , build time : Thu, 26 Apr 2018 17:45:49 UTC
  
libtiff-debuginfo-4.0.9-4.ph2.x86_64.rpm | size : 1.2M , sha256 : 
e1b6c65109535e215b447dc4bbed59851b75b348b2aeb6fbd0d00179bb6a6c97 , build time : Thu, 26 Apr 2018 17:45:49 UTC
  
openjdk8-debuginfo-1.8.0.172-1.ph2.x86_64.rpm | size : 2.4M , sha256 : 
3a5727d77dfb7c86168fb9b3f6d4a41475f9aa6dc1e4efa98105d4392981ab96 , build time : Thu, 26 Apr 2018 18:34:12 UTC
  
openjdk8-doc-1.8.0.172-1.ph2.x86_64.rpm | size : 2.4M , sha256 : 
8943af1eedf886012d2fa6fb43cf2e48ba41b6f2baabf75c53e51b1a36f0cedc , build time : Thu, 26 Apr 2018 18:34:12 UTC
  
openjdk8-src-1.8.0.172-1.ph2.x86_64.rpm | size : 22M , sha256 : 
19add5ab0cbf3f210cb7675187088f1f7247107325b1250ad6256ed15ed58e2e , build time : Thu, 26 Apr 2018 18:34:12 UTC
  
openjdk8-1.8.0.172-1.ph2.x86_64.rpm | size : 12M , sha256 : 
08c4da702aca1f525193cb5b05b5509f49f8b97e8303d7613f79164bb3de2e9c , build time : Thu, 26 Apr 2018 18:34:12 UTC
  
openjdk8-sample-1.8.0.172-1.ph2.x86_64.rpm | size : 460K , sha256 : 
ed5d022e24a2e23534fbf8a84334c769383529a3236beed43f7990579e84fb77 , build time : Thu, 26 Apr 2018 18:34:12 UTC
  
openjdk8-debuginfo-1.8.0.172-1.ph2.x86_64.rpm | size : 2.4M , sha256 : 
3a5727d77dfb7c86168fb9b3f6d4a41475f9aa6dc1e4efa98105d4392981ab96 , build time : Thu, 26 Apr 2018 18:34:12 UTC
  
openjdk8-doc-1.8.0.172-1.ph2.x86_64.rpm | size : 2.4M , sha256 : 
8943af1eedf886012d2fa6fb43cf2e48ba41b6f2baabf75c53e51b1a36f0cedc , build time : Thu, 26 Apr 2018 18:34:12 UTC
  
openjdk8-src-1.8.0.172-1.ph2.x86_64.rpm | size : 22M , sha256 : 
19add5ab0cbf3f210cb7675187088f1f7247107325b1250ad6256ed15ed58e2e , build time : Thu, 26 Apr 2018 18:34:12 UTC
  
openjdk8-1.8.0.172-1.ph2.x86_64.rpm | size : 12M , sha256 : 
08c4da702aca1f525193cb5b05b5509f49f8b97e8303d7613f79164bb3de2e9c , build time : Thu, 26 Apr 2018 18:34:12 UTC
  
openjdk8-sample-1.8.0.172-1.ph2.x86_64.rpm | size : 460K , sha256 : 
ed5d022e24a2e23534fbf8a84334c769383529a3236beed43f7990579e84fb77 , build time : Thu, 26 Apr 2018 18:34:12 UTC
  
librelp-1.2.13-2.ph2.x86_64.rpm | size : 76K , sha256 : bcf4227802e9e0984109cacf3c99cc213e65ca6909ed953d6a68eb0c239b5a02
 , build time : Thu, 26 Apr 2018 17:41:42 UTC
  
librelp-debuginfo-1.2.13-2.ph2.x86_64.rpm | size : 160K , sha256 : 
72a708349bc107fa85c3f0675e5c75a7dd81062e3ea533e7f42d2998090ef705 , build time : Thu, 26 Apr 2018 17:41:42 UTC
  
librelp-devel-1.2.13-2.ph2.x86_64.rpm | size : 12K , sha256 : 
47d041e9da10c34d7d502a902123529af7ab94a240b5926c162e469ede9868fd , build time : Thu, 26 Apr 2018 17:41:42 UTC
