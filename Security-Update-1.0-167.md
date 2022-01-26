



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2018-0167
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2018-07-27
  
Affected Release: 1.0

## Details
  
Updates of ['systemd', 'libmspack', 'perl', 'blktrace', 'ntp', 'vim', 'openjdk'] packages of Photon OS have been 
released.
## Affected Packages

### Critical
  
perl - ['[CVE-2018-6913](https://nvd.nist.gov/vuln/detail/CVE-2018-6913)', 
'[CVE-2018-6797](https://nvd.nist.gov/vuln/detail/CVE-2018-6797)']
  
ntp - ['[CVE-2018-7183](https://nvd.nist.gov/vuln/detail/CVE-2018-7183)']
  
openjdk - ['[CVE-2018-2938](https://nvd.nist.gov/vuln/detail/CVE-2018-2938)']

### Important
  
perl - ['[CVE-2018-6798](https://nvd.nist.gov/vuln/detail/CVE-2018-6798)']
  
ntp - ['[CVE-2018-7184](https://nvd.nist.gov/vuln/detail/CVE-2018-7184)', 
'[CVE-2018-7185](https://nvd.nist.gov/vuln/detail/CVE-2018-7185)', 
'[CVE-2018-7182](https://nvd.nist.gov/vuln/detail/CVE-2018-7182)']
  
openjdk - ['[CVE-2018-2941](https://nvd.nist.gov/vuln/detail/CVE-2018-2941)', 
'[CVE-2018-2942](https://nvd.nist.gov/vuln/detail/CVE-2018-2942)', 
'[CVE-2018-2964](https://nvd.nist.gov/vuln/detail/CVE-2018-2964)']

### Moderate
  
systemd - ['[CVE-2018-1049](https://nvd.nist.gov/vuln/detail/CVE-2018-1049)']
  
libmspack - ['[CVE-2017-11423](https://nvd.nist.gov/vuln/detail/CVE-2017-11423)']
  
blktrace - ['[CVE-2018-10689](https://nvd.nist.gov/vuln/detail/CVE-2018-10689)']
  
vim - ['[CVE-2017-1000382](https://nvd.nist.gov/vuln/detail/CVE-2017-1000382)']
  
openjdk - ['[CVE-2018-2973](https://nvd.nist.gov/vuln/detail/CVE-2018-2973)', 
'[CVE-2018-2940](https://nvd.nist.gov/vuln/detail/CVE-2018-2940)', 
'[CVE-2018-2972](https://nvd.nist.gov/vuln/detail/CVE-2018-2972)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['systemd'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
systemd-228-47.ph1.x86_64.rpm | size : 13M , sha256 : d37edee3f79a057521fd3d95d14ff440726b12656d2d59187180ab40fe1ba32e ,
 build time : Fri, 27 Jul 2018 12:43:37 UTC
  
systemd-debuginfo-228-47.ph1.x86_64.rpm | size : 66M , sha256 : 
20d4baa29fbe034b1acea531a608d74351c89b49200c5bf3c0b0fd4c295b6250 , build time : Fri, 27 Jul 2018 12:43:37 UTC
  
libmspack-debuginfo-0.5alpha-4.ph1.x86_64.rpm | size : 172K , sha256 : 
6f4dee343bafda16ac063eaff4f9b46966913dbe0cb064b0885ffe7e247fb2ad , build time : Fri, 27 Jul 2018 12:34:12 UTC
  
libmspack-0.5alpha-4.ph1.x86_64.rpm | size : 112K , sha256 : 
783c46d0a52e459fcda716cf671e160d707099020cc294fd255b551aa4991b65 , build time : Fri, 27 Jul 2018 12:34:12 UTC
  
perl-debuginfo-5.24.1-1.ph1.x86_64.rpm | size : 256K , sha256 : 
00ccce4a310d43b6b993771ba2f114e8788c3fb5668adc4bb6065809bc63def1 , build time : Fri, 27 Jul 2018 12:31:24 UTC
  
perl-5.24.1-1.ph1.x86_64.rpm | size : 18M , sha256 : 288bff15684df9a46c6cd428e6cde3b0c08dc69e672812fa0a5a64913b639a57 , 
build time : Fri, 27 Jul 2018 12:31:24 UTC
  
perl-debuginfo-5.24.1-1.ph1.x86_64.rpm | size : 256K , sha256 : 
00ccce4a310d43b6b993771ba2f114e8788c3fb5668adc4bb6065809bc63def1 , build time : Fri, 27 Jul 2018 12:31:24 UTC
  
perl-5.24.1-1.ph1.x86_64.rpm | size : 18M , sha256 : 288bff15684df9a46c6cd428e6cde3b0c08dc69e672812fa0a5a64913b639a57 , 
build time : Fri, 27 Jul 2018 12:31:24 UTC
  
blktrace-1.1.0-3.ph1.x86_64.rpm | size : 188K , sha256 : 
8fd38267730a3fe0c4ead13ccf6460b92de416b1cb8350295bcc998249d97a02 , build time : Fri, 27 Jul 2018 12:35:50 UTC
  
blktrace-debuginfo-1.1.0-3.ph1.x86_64.rpm | size : 452K , sha256 : 
60072edeac262c135e99d07e44d15753a65297529fa8cbc3eb7c36c9fc0168c8 , build time : Fri, 27 Jul 2018 12:35:50 UTC
  
ntpstat-4.2.8p11-1.ph1.x86_64.rpm | size : 16K , sha256 : 
04383dfd4245140079220157138f4369d23e2d9c060ac3b316162fce9f1b4d77 , build time : Fri, 27 Jul 2018 12:51:05 UTC
  
ntp-debuginfo-4.2.8p11-1.ph1.x86_64.rpm | size : 3.7M , sha256 : 
d0ccc7a4b0f9d658def8d0c8e51aa25d61c04d8e987d0b5d28528d9f10b80508 , build time : Fri, 27 Jul 2018 12:51:05 UTC
  
ntp-4.2.8p11-1.ph1.x86_64.rpm | size : 3.5M , sha256 : 1a224301584407d9e2f90edb9c895522ea2463a7956472dae96c0880370841fd 
, build time : Fri, 27 Jul 2018 12:51:05 UTC
  
ntpstat-4.2.8p11-1.ph1.x86_64.rpm | size : 16K , sha256 : 
04383dfd4245140079220157138f4369d23e2d9c060ac3b316162fce9f1b4d77 , build time : Fri, 27 Jul 2018 12:51:05 UTC
  
ntp-debuginfo-4.2.8p11-1.ph1.x86_64.rpm | size : 3.7M , sha256 : 
d0ccc7a4b0f9d658def8d0c8e51aa25d61c04d8e987d0b5d28528d9f10b80508 , build time : Fri, 27 Jul 2018 12:51:05 UTC
  
ntp-4.2.8p11-1.ph1.x86_64.rpm | size : 3.5M , sha256 : 1a224301584407d9e2f90edb9c895522ea2463a7956472dae96c0880370841fd 
, build time : Fri, 27 Jul 2018 12:51:05 UTC
  
vim-7.4-10.ph1.x86_64.rpm | size : 1.1M , sha256 : 7d748df6c66f7eada7174ccb3467dc61388f9461d5ddea349aae8fb7f96ded6a , 
build time : Fri, 27 Jul 2018 12:38:59 UTC
  
vim-extra-7.4-10.ph1.x86_64.rpm | size : 8.3M , sha256 : 
6f6204be68a21006923e49307d650418c0822ed80ea01fc99ac2b7b5f5f3fc49 , build time : Fri, 27 Jul 2018 12:38:59 UTC
  
openjdk-doc-1.8.0.181-1.ph1.x86_64.rpm | size : 2.4M , sha256 : 
e33ca8fc1ca806b9f999bd11400358d0adfeac9b09e2eff9e275c4e98562622d , build time : Fri, 27 Jul 2018 13:05:03 UTC
  
openjdk-1.8.0.181-1.ph1.x86_64.rpm | size : 12M , sha256 : 
29aa58b5156ada83cbb7e77cf701d80c9b18038a837f781d333f11926e90644b , build time : Fri, 27 Jul 2018 13:05:03 UTC
  
openjdk-debuginfo-1.8.0.181-1.ph1.x86_64.rpm | size : 2.3M , sha256 : 
792289b825788df42a7c02f77c5a591cd7ca1d049ac44ee01f09305135f0c878 , build time : Fri, 27 Jul 2018 13:05:03 UTC
  
openjdk-src-1.8.0.181-1.ph1.x86_64.rpm | size : 22M , sha256 : 
1734677fad37f772ecc8cf1dd106b97551d87670756860d4274096beb0ee8fa6 , build time : Fri, 27 Jul 2018 13:05:03 UTC
  
openjdk-sample-1.8.0.181-1.ph1.x86_64.rpm | size : 460K , sha256 : 
3d8b0d86509b3b57a4df081cc74d5fcbac36f11fd296e9048c6f20244bca169e , build time : Fri, 27 Jul 2018 13:05:03 UTC
  
openjdk-doc-1.8.0.181-1.ph1.x86_64.rpm | size : 2.4M , sha256 : 
e33ca8fc1ca806b9f999bd11400358d0adfeac9b09e2eff9e275c4e98562622d , build time : Fri, 27 Jul 2018 13:05:03 UTC
  
openjdk-1.8.0.181-1.ph1.x86_64.rpm | size : 12M , sha256 : 
29aa58b5156ada83cbb7e77cf701d80c9b18038a837f781d333f11926e90644b , build time : Fri, 27 Jul 2018 13:05:03 UTC
  
openjdk-debuginfo-1.8.0.181-1.ph1.x86_64.rpm | size : 2.3M , sha256 : 
792289b825788df42a7c02f77c5a591cd7ca1d049ac44ee01f09305135f0c878 , build time : Fri, 27 Jul 2018 13:05:03 UTC
  
openjdk-src-1.8.0.181-1.ph1.x86_64.rpm | size : 22M , sha256 : 
1734677fad37f772ecc8cf1dd106b97551d87670756860d4274096beb0ee8fa6 , build time : Fri, 27 Jul 2018 13:05:03 UTC
  
openjdk-sample-1.8.0.181-1.ph1.x86_64.rpm | size : 460K , sha256 : 
3d8b0d86509b3b57a4df081cc74d5fcbac36f11fd296e9048c6f20244bca169e , build time : Fri, 27 Jul 2018 13:05:03 UTC
  
openjdk-doc-1.8.0.181-1.ph1.x86_64.rpm | size : 2.4M , sha256 : 
e33ca8fc1ca806b9f999bd11400358d0adfeac9b09e2eff9e275c4e98562622d , build time : Fri, 27 Jul 2018 13:05:03 UTC
  
openjdk-1.8.0.181-1.ph1.x86_64.rpm | size : 12M , sha256 : 
29aa58b5156ada83cbb7e77cf701d80c9b18038a837f781d333f11926e90644b , build time : Fri, 27 Jul 2018 13:05:03 UTC
  
openjdk-debuginfo-1.8.0.181-1.ph1.x86_64.rpm | size : 2.3M , sha256 : 
792289b825788df42a7c02f77c5a591cd7ca1d049ac44ee01f09305135f0c878 , build time : Fri, 27 Jul 2018 13:05:03 UTC
  
openjdk-src-1.8.0.181-1.ph1.x86_64.rpm | size : 22M , sha256 : 
1734677fad37f772ecc8cf1dd106b97551d87670756860d4274096beb0ee8fa6 , build time : Fri, 27 Jul 2018 13:05:03 UTC
  
openjdk-sample-1.8.0.181-1.ph1.x86_64.rpm | size : 460K , sha256 : 
3d8b0d86509b3b57a4df081cc74d5fcbac36f11fd296e9048c6f20244bca169e , build time : Fri, 27 Jul 2018 13:05:03 UTC
