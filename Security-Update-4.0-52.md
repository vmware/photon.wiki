



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-4.0-0052
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2021-06-25
  
Affected Release: 4.0

## Details
  
Updates of ['linux-aws', 'rpm', 'linux-rt', 'linux-esx', 'linux', 'linux-secure'] packages of Photon OS have been 
released.
## Affected Packages

### Important
  
linux-aws - ['[CVE-2021-3609](https://nvd.nist.gov/vuln/detail/CVE-2021-3609)']
  
rpm - ['[CVE-2021-20271](https://nvd.nist.gov/vuln/detail/CVE-2021-20271)']
  
linux-rt - ['[CVE-2021-3609](https://nvd.nist.gov/vuln/detail/CVE-2021-3609)']
  
linux-esx - ['[CVE-2021-3609](https://nvd.nist.gov/vuln/detail/CVE-2021-3609)']
  
linux - ['[CVE-2021-3609](https://nvd.nist.gov/vuln/detail/CVE-2021-3609)']
  
linux-secure - ['[CVE-2021-3609](https://nvd.nist.gov/vuln/detail/CVE-2021-3609)']

### Moderate
  
rpm - ['[CVE-2021-3421](https://nvd.nist.gov/vuln/detail/CVE-2021-3421)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-aws', 'linux-rt', 'linux-esx', 'linux', 'linux-secure'] after updating, a reboot is required 
for taking effect.
## Updated Packages Information
  
linux-aws-5.10.42-2.ph4.x86_64.rpm | size : 23M , sha256 : 
62c564d876df0b5c13c95294f342b1611ba5c0a8d6ea7a32d590111818c4b418 , build time : Thu, 24 Jun 2021 19:22:29 UTC
  
linux-aws-devel-5.10.42-2.ph4.x86_64.rpm | size : 12M , sha256 : 
d7dee4e652683c659d2fb6c4fd3a1f0c5278dc5dee7af7d59fc5d8f046c72e5a , build time : Thu, 24 Jun 2021 19:22:29 UTC
  
linux-aws-docs-5.10.42-2.ph4.x86_64.rpm | size : 7.8M , sha256 : 
33e59bebcfe71cde7bc73a16c5b596b693aac8ef5e2deb31cc609b94add3ea46 , build time : Thu, 24 Jun 2021 19:22:29 UTC
  
linux-aws-drivers-gpu-5.10.42-2.ph4.x86_64.rpm | size : 2.2M , sha256 : 
71594e447c26eafa5a85b975ba6351ed2867507b6e7b2162d22926ba9a10de43 , build time : Thu, 24 Jun 2021 19:22:29 UTC
  
linux-aws-oprofile-5.10.42-2.ph4.x86_64.rpm | size : 40K , sha256 : 
b07813914eaac48cc882a9ed4d1e34a0891e0717ae0f3425882094e16b3c0c98 , build time : Thu, 24 Jun 2021 19:22:29 UTC
  
linux-aws-sound-5.10.42-2.ph4.x86_64.rpm | size : 252K , sha256 : 
6d2a234a39558c4503f8abeda49dc12edae3d8faa0b2b9a5e451efff38855650 , build time : Thu, 24 Jun 2021 19:22:29 UTC
  
rpm-4.16.1.2-5.ph4.x86_64.rpm | size : 92K , sha256 : f5a0fb92f0e735a5d0b9a92a7def5fde4431bdb11c33a7863687f2f99208428a ,
 build time : Thu, 24 Jun 2021 19:20:32 UTC
  
rpm-build-4.16.1.2-5.ph4.x86_64.rpm | size : 180K , sha256 : 
6a2f62883dc678e135709032811ec3870d6eb44777fec4e365c06598cbcc0dce , build time : Thu, 24 Jun 2021 19:20:32 UTC
  
rpm-devel-4.16.1.2-5.ph4.x86_64.rpm | size : 84K , sha256 : 
65facb1e9e16a44f6d30b2a3bc9017666373fdd62ba66b266e962025129d2377 , build time : Thu, 24 Jun 2021 19:20:32 UTC
  
rpm-lang-4.16.1.2-5.ph4.x86_64.rpm | size : 308K , sha256 : 
57767734ca44d72550642990c9a57e240ea00251bcf4b6f4d8dbc9ee35ed4112 , build time : Thu, 24 Jun 2021 19:20:32 UTC
  
rpm-libs-4.16.1.2-5.ph4.x86_64.rpm | size : 316K , sha256 : 
e05197cd288e2b3b22f63b270c3b5363e6db3828713c4b349a50ab5d57e1f547 , build time : Thu, 24 Jun 2021 19:20:32 UTC
  
rpm-4.16.1.2-5.ph4.x86_64.rpm | size : 92K , sha256 : f5a0fb92f0e735a5d0b9a92a7def5fde4431bdb11c33a7863687f2f99208428a ,
 build time : Thu, 24 Jun 2021 19:20:32 UTC
  
rpm-build-4.16.1.2-5.ph4.x86_64.rpm | size : 180K , sha256 : 
6a2f62883dc678e135709032811ec3870d6eb44777fec4e365c06598cbcc0dce , build time : Thu, 24 Jun 2021 19:20:32 UTC
  
rpm-devel-4.16.1.2-5.ph4.x86_64.rpm | size : 84K , sha256 : 
65facb1e9e16a44f6d30b2a3bc9017666373fdd62ba66b266e962025129d2377 , build time : Thu, 24 Jun 2021 19:20:32 UTC
  
rpm-lang-4.16.1.2-5.ph4.x86_64.rpm | size : 308K , sha256 : 
57767734ca44d72550642990c9a57e240ea00251bcf4b6f4d8dbc9ee35ed4112 , build time : Thu, 24 Jun 2021 19:20:32 UTC
  
rpm-libs-4.16.1.2-5.ph4.x86_64.rpm | size : 316K , sha256 : 
e05197cd288e2b3b22f63b270c3b5363e6db3828713c4b349a50ab5d57e1f547 , build time : Thu, 24 Jun 2021 19:20:32 UTC
  
rpm-4.16.1.2-5.ph4.x86_64.rpm | size : 92K , sha256 : f5a0fb92f0e735a5d0b9a92a7def5fde4431bdb11c33a7863687f2f99208428a ,
 build time : Thu, 24 Jun 2021 19:20:32 UTC
  
rpm-build-4.16.1.2-5.ph4.x86_64.rpm | size : 180K , sha256 : 
6a2f62883dc678e135709032811ec3870d6eb44777fec4e365c06598cbcc0dce , build time : Thu, 24 Jun 2021 19:20:32 UTC
  
rpm-devel-4.16.1.2-5.ph4.x86_64.rpm | size : 84K , sha256 : 
65facb1e9e16a44f6d30b2a3bc9017666373fdd62ba66b266e962025129d2377 , build time : Thu, 24 Jun 2021 19:20:32 UTC
  
rpm-lang-4.16.1.2-5.ph4.x86_64.rpm | size : 308K , sha256 : 
57767734ca44d72550642990c9a57e240ea00251bcf4b6f4d8dbc9ee35ed4112 , build time : Thu, 24 Jun 2021 19:20:32 UTC
  
rpm-libs-4.16.1.2-5.ph4.x86_64.rpm | size : 316K , sha256 : 
e05197cd288e2b3b22f63b270c3b5363e6db3828713c4b349a50ab5d57e1f547 , build time : Thu, 24 Jun 2021 19:20:32 UTC
  
rpm-4.16.1.2-5.ph4.x86_64.rpm | size : 92K , sha256 : f5a0fb92f0e735a5d0b9a92a7def5fde4431bdb11c33a7863687f2f99208428a ,
 build time : Thu, 24 Jun 2021 19:20:32 UTC
  
rpm-build-4.16.1.2-5.ph4.x86_64.rpm | size : 180K , sha256 : 
6a2f62883dc678e135709032811ec3870d6eb44777fec4e365c06598cbcc0dce , build time : Thu, 24 Jun 2021 19:20:32 UTC
  
rpm-devel-4.16.1.2-5.ph4.x86_64.rpm | size : 84K , sha256 : 
65facb1e9e16a44f6d30b2a3bc9017666373fdd62ba66b266e962025129d2377 , build time : Thu, 24 Jun 2021 19:20:32 UTC
  
rpm-lang-4.16.1.2-5.ph4.x86_64.rpm | size : 308K , sha256 : 
57767734ca44d72550642990c9a57e240ea00251bcf4b6f4d8dbc9ee35ed4112 , build time : Thu, 24 Jun 2021 19:20:32 UTC
  
rpm-libs-4.16.1.2-5.ph4.x86_64.rpm | size : 316K , sha256 : 
e05197cd288e2b3b22f63b270c3b5363e6db3828713c4b349a50ab5d57e1f547 , build time : Thu, 24 Jun 2021 19:20:32 UTC
  
linux-rt-5.10.42-3.ph4.x86_64.rpm | size : 28M , sha256 : 
644b1ba54b1306aed15027e347097c5936bfc283aa9e52465a47bfb761dff96a , build time : Thu, 24 Jun 2021 21:11:11 UTC
  
linux-rt-devel-5.10.42-3.ph4.x86_64.rpm | size : 12M , sha256 : 
02c980819e8dac31791f7dc04ae0870d8e22e289a792e46789a77b2735a0e45d , build time : Thu, 24 Jun 2021 19:22:39 UTC
  
linux-rt-docs-5.10.42-3.ph4.x86_64.rpm | size : 7.8M , sha256 : 
72ef333a51ad1e4cd41f8fb3bd2d14851e28161e32a1b6c8e84f4263fcf76aed , build time : Thu, 24 Jun 2021 19:22:39 UTC
  
linux-esx-5.10.42-3.ph4.x86_64.rpm | size : 12M , sha256 : 
2bee04d7845c676b725ccb9b85679d2adcd6fdb3be0bc9635f10bddf0202ebd1 , build time : Thu, 24 Jun 2021 21:11:49 UTC
  
linux-esx-devel-5.10.42-3.ph4.x86_64.rpm | size : 11M , sha256 : 
e0e89033b730d969b7ef2ad57bba6f9aaaf86d42271ac46fcb1b0d312d5e38c2 , build time : Thu, 24 Jun 2021 19:22:31 UTC
  
linux-esx-docs-5.10.42-3.ph4.x86_64.rpm | size : 7.8M , sha256 : 
b9c7cf31c0382b44988e4e4e1d73f554e54620d47e495d9ebd356fb575668e1a , build time : Thu, 24 Jun 2021 19:22:31 UTC
  
linux-5.10.42-3.ph4.x86_64.rpm | size : 29M , sha256 : 59661375a085282222aa46a1a1465e088ba5a37d45492a48a1b0035c2219da03 
, build time : Thu, 24 Jun 2021 21:10:31 UTC
  
linux-aws-5.10.42-2.ph4.x86_64.rpm | size : 23M , sha256 : 
62c564d876df0b5c13c95294f342b1611ba5c0a8d6ea7a32d590111818c4b418 , build time : Thu, 24 Jun 2021 19:22:29 UTC
  
linux-aws-devel-5.10.42-2.ph4.x86_64.rpm | size : 12M , sha256 : 
d7dee4e652683c659d2fb6c4fd3a1f0c5278dc5dee7af7d59fc5d8f046c72e5a , build time : Thu, 24 Jun 2021 19:22:29 UTC
  
linux-aws-docs-5.10.42-2.ph4.x86_64.rpm | size : 7.8M , sha256 : 
33e59bebcfe71cde7bc73a16c5b596b693aac8ef5e2deb31cc609b94add3ea46 , build time : Thu, 24 Jun 2021 19:22:29 UTC
  
linux-aws-drivers-gpu-5.10.42-2.ph4.x86_64.rpm | size : 2.2M , sha256 : 
71594e447c26eafa5a85b975ba6351ed2867507b6e7b2162d22926ba9a10de43 , build time : Thu, 24 Jun 2021 19:22:29 UTC
  
linux-aws-oprofile-5.10.42-2.ph4.x86_64.rpm | size : 40K , sha256 : 
b07813914eaac48cc882a9ed4d1e34a0891e0717ae0f3425882094e16b3c0c98 , build time : Thu, 24 Jun 2021 19:22:29 UTC
  
linux-aws-sound-5.10.42-2.ph4.x86_64.rpm | size : 252K , sha256 : 
6d2a234a39558c4503f8abeda49dc12edae3d8faa0b2b9a5e451efff38855650 , build time : Thu, 24 Jun 2021 19:22:29 UTC
  
linux-devel-5.10.42-3.ph4.x86_64.rpm | size : 12M , sha256 : 
40e32e392e50a8578c1ba58904a2982becd15ea2097b5dd700798b796695f21b , build time : Thu, 24 Jun 2021 19:22:32 UTC
  
linux-docs-5.10.42-3.ph4.x86_64.rpm | size : 7.9M , sha256 : 
c403155eebbd091004c2b17e74f63b45dc30d767072154a086b84552891d8f8a , build time : Thu, 24 Jun 2021 19:22:32 UTC
  
linux-drivers-gpu-5.10.42-3.ph4.x86_64.rpm | size : 3.5M , sha256 : 
f8c9f9eee59a86447bcfa5e5af47d0595827509f419e2b81c9ce1eb719f121a0 , build time : Thu, 24 Jun 2021 19:22:32 UTC
  
linux-drivers-intel-sgx-5.10.42-3.ph4.x86_64.rpm | size : 52K , sha256 : 
2bcc576fbf7d3133f420056f15532d5929752b5a021793591d1b2f7832ca674f , build time : Thu, 24 Jun 2021 19:22:32 UTC
  
linux-drivers-sound-5.10.42-3.ph4.x86_64.rpm | size : 612K , sha256 : 
3876aae67780b4b28995da9e6d728f136434a3f0683fe0d0b0606e6bbb3221b5 , build time : Thu, 24 Jun 2021 19:22:32 UTC
  
linux-esx-5.10.42-3.ph4.x86_64.rpm | size : 12M , sha256 : 
2bee04d7845c676b725ccb9b85679d2adcd6fdb3be0bc9635f10bddf0202ebd1 , build time : Thu, 24 Jun 2021 21:11:49 UTC
  
linux-esx-devel-5.10.42-3.ph4.x86_64.rpm | size : 11M , sha256 : 
e0e89033b730d969b7ef2ad57bba6f9aaaf86d42271ac46fcb1b0d312d5e38c2 , build time : Thu, 24 Jun 2021 19:22:31 UTC
  
linux-esx-docs-5.10.42-3.ph4.x86_64.rpm | size : 7.8M , sha256 : 
b9c7cf31c0382b44988e4e4e1d73f554e54620d47e495d9ebd356fb575668e1a , build time : Thu, 24 Jun 2021 19:22:31 UTC
  
linux-oprofile-5.10.42-3.ph4.x86_64.rpm | size : 60K , sha256 : 
2eb2106529770eb1ed66a49382a4c8afc5b116be20c0e2f5597fe58f68fa35b8 , build time : Thu, 24 Jun 2021 19:22:32 UTC
  
linux-python3-perf-5.10.42-3.ph4.x86_64.rpm | size : 168K , sha256 : 
42c19bf7986d2606d9540da1e62a562aa440a2593ef51e07b686cab861bf1880 , build time : Thu, 24 Jun 2021 19:22:32 UTC
  
linux-rt-5.10.42-3.ph4.x86_64.rpm | size : 28M , sha256 : 
644b1ba54b1306aed15027e347097c5936bfc283aa9e52465a47bfb761dff96a , build time : Thu, 24 Jun 2021 21:11:11 UTC
  
linux-rt-devel-5.10.42-3.ph4.x86_64.rpm | size : 12M , sha256 : 
02c980819e8dac31791f7dc04ae0870d8e22e289a792e46789a77b2735a0e45d , build time : Thu, 24 Jun 2021 19:22:39 UTC
  
linux-rt-docs-5.10.42-3.ph4.x86_64.rpm | size : 7.8M , sha256 : 
72ef333a51ad1e4cd41f8fb3bd2d14851e28161e32a1b6c8e84f4263fcf76aed , build time : Thu, 24 Jun 2021 19:22:39 UTC
  
linux-secure-5.10.42-3.ph4.x86_64.rpm | size : 26M , sha256 : 
38e11358a2eb06522748190a3148ad2540e2f0ccef54913cfb88230aee6f659e , build time : Thu, 24 Jun 2021 21:14:17 UTC
  
linux-secure-devel-5.10.42-3.ph4.x86_64.rpm | size : 12M , sha256 : 
84f8cc10bff7e7d7a2ab67fb466cdf3af8544cc1bfec9bd69e7db674aa182396 , build time : Thu, 24 Jun 2021 19:22:29 UTC
  
linux-secure-docs-5.10.42-3.ph4.x86_64.rpm | size : 7.8M , sha256 : 
22877ea293bde9ffa1cfe24bbb522d86929ef4fb125ae396f1920cbce34f8451 , build time : Thu, 24 Jun 2021 19:22:29 UTC
  
linux-tools-5.10.42-3.ph4.x86_64.rpm | size : 1.7M , sha256 : 
ad6ab336e74a3e5b38061258ae28e0b40b4e8185a7a94d3dfdc4b60120d6f26e , build time : Thu, 24 Jun 2021 19:22:32 UTC
  
linux-secure-5.10.42-3.ph4.x86_64.rpm | size : 26M , sha256 : 
38e11358a2eb06522748190a3148ad2540e2f0ccef54913cfb88230aee6f659e , build time : Thu, 24 Jun 2021 21:14:17 UTC
  
linux-secure-devel-5.10.42-3.ph4.x86_64.rpm | size : 12M , sha256 : 
84f8cc10bff7e7d7a2ab67fb466cdf3af8544cc1bfec9bd69e7db674aa182396 , build time : Thu, 24 Jun 2021 19:22:29 UTC
  
linux-secure-docs-5.10.42-3.ph4.x86_64.rpm | size : 7.8M , sha256 : 
22877ea293bde9ffa1cfe24bbb522d86929ef4fb125ae396f1920cbce34f8451 , build time : Thu, 24 Jun 2021 19:22:29 UTC
