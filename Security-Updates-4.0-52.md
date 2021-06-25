# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2021-4.0-0052    
Type : Security   
Severity : ['Important', 'Moderate']    
Issued on : 2021-06-25   
Affected Versions : Photon OS 4.0    
   
## Details   
An update of {'linux-aws', 'linux-secure', 'linux-esx', 'linux-rt', 'rpm', 'linux'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
linux-aws - ['[CVE-2021-3609](https://nvd.nist.gov/vuln/detail/CVE-2021-3609)']    
linux-secure - ['[CVE-2021-3609](https://nvd.nist.gov/vuln/detail/CVE-2021-3609)']    
linux-esx - ['[CVE-2021-3609](https://nvd.nist.gov/vuln/detail/CVE-2021-3609)']    
linux-rt - ['[CVE-2021-3609](https://nvd.nist.gov/vuln/detail/CVE-2021-3609)']    
rpm - ['[CVE-2021-20271](https://nvd.nist.gov/vuln/detail/CVE-2021-20271)']    
linux - ['[CVE-2021-3609](https://nvd.nist.gov/vuln/detail/CVE-2021-3609)']    
### Moderate    
rpm - ['[CVE-2021-3421](https://nvd.nist.gov/vuln/detail/CVE-2021-3421)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux-aws', 'linux-secure', 'linux-esx', 'linux-rt', 'linux'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-5.10.42-3.ph4.x86_64.rpm , sha256 : 59661375a085282222aa46a1a1465e088ba5a37d45492a48a1b0035c2219da03 , size : 29M , build_date : Thu, 24 Jun 2021 14:10:31 PDT    
linux-aws-5.10.42-2.ph4.x86_64.rpm , sha256 : 62c564d876df0b5c13c95294f342b1611ba5c0a8d6ea7a32d590111818c4b418 , size : 23M , build_date : Thu, 24 Jun 2021 12:22:29 PDT    
linux-aws-devel-5.10.42-2.ph4.x86_64.rpm , sha256 : d7dee4e652683c659d2fb6c4fd3a1f0c5278dc5dee7af7d59fc5d8f046c72e5a , size : 12M , build_date : Thu, 24 Jun 2021 12:22:29 PDT    
linux-aws-docs-5.10.42-2.ph4.x86_64.rpm , sha256 : 33e59bebcfe71cde7bc73a16c5b596b693aac8ef5e2deb31cc609b94add3ea46 , size : 7.8M , build_date : Thu, 24 Jun 2021 12:22:29 PDT    
linux-aws-drivers-gpu-5.10.42-2.ph4.x86_64.rpm , sha256 : 71594e447c26eafa5a85b975ba6351ed2867507b6e7b2162d22926ba9a10de43 , size : 2.2M , build_date : Thu, 24 Jun 2021 12:22:29 PDT    
linux-aws-oprofile-5.10.42-2.ph4.x86_64.rpm , sha256 : b07813914eaac48cc882a9ed4d1e34a0891e0717ae0f3425882094e16b3c0c98 , size : 38K , build_date : Thu, 24 Jun 2021 12:22:29 PDT    
linux-aws-sound-5.10.42-2.ph4.x86_64.rpm , sha256 : 6d2a234a39558c4503f8abeda49dc12edae3d8faa0b2b9a5e451efff38855650 , size : 251K , build_date : Thu, 24 Jun 2021 12:22:29 PDT    
linux-devel-5.10.42-3.ph4.x86_64.rpm , sha256 : 40e32e392e50a8578c1ba58904a2982becd15ea2097b5dd700798b796695f21b , size : 12M , build_date : Thu, 24 Jun 2021 12:22:32 PDT    
linux-docs-5.10.42-3.ph4.x86_64.rpm , sha256 : c403155eebbd091004c2b17e74f63b45dc30d767072154a086b84552891d8f8a , size : 7.8M , build_date : Thu, 24 Jun 2021 12:22:32 PDT    
linux-drivers-gpu-5.10.42-3.ph4.x86_64.rpm , sha256 : f8c9f9eee59a86447bcfa5e5af47d0595827509f419e2b81c9ce1eb719f121a0 , size : 3.5M , build_date : Thu, 24 Jun 2021 12:22:32 PDT    
linux-drivers-intel-sgx-5.10.42-3.ph4.x86_64.rpm , sha256 : 2bcc576fbf7d3133f420056f15532d5929752b5a021793591d1b2f7832ca674f , size : 51K , build_date : Thu, 24 Jun 2021 12:22:32 PDT    
linux-drivers-sound-5.10.42-3.ph4.x86_64.rpm , sha256 : 3876aae67780b4b28995da9e6d728f136434a3f0683fe0d0b0606e6bbb3221b5 , size : 610K , build_date : Thu, 24 Jun 2021 12:22:32 PDT    
linux-esx-5.10.42-3.ph4.x86_64.rpm , sha256 : 2bee04d7845c676b725ccb9b85679d2adcd6fdb3be0bc9635f10bddf0202ebd1 , size : 12M , build_date : Thu, 24 Jun 2021 14:11:49 PDT    
linux-esx-devel-5.10.42-3.ph4.x86_64.rpm , sha256 : e0e89033b730d969b7ef2ad57bba6f9aaaf86d42271ac46fcb1b0d312d5e38c2 , size : 11M , build_date : Thu, 24 Jun 2021 12:22:31 PDT    
linux-esx-docs-5.10.42-3.ph4.x86_64.rpm , sha256 : b9c7cf31c0382b44988e4e4e1d73f554e54620d47e495d9ebd356fb575668e1a , size : 7.8M , build_date : Thu, 24 Jun 2021 12:22:31 PDT    
linux-oprofile-5.10.42-3.ph4.x86_64.rpm , sha256 : 2eb2106529770eb1ed66a49382a4c8afc5b116be20c0e2f5597fe58f68fa35b8 , size : 57K , build_date : Thu, 24 Jun 2021 12:22:32 PDT    
linux-python3-perf-5.10.42-3.ph4.x86_64.rpm , sha256 : 42c19bf7986d2606d9540da1e62a562aa440a2593ef51e07b686cab861bf1880 , size : 168K , build_date : Thu, 24 Jun 2021 12:22:32 PDT    
linux-rt-5.10.42-3.ph4.x86_64.rpm , sha256 : 644b1ba54b1306aed15027e347097c5936bfc283aa9e52465a47bfb761dff96a , size : 28M , build_date : Thu, 24 Jun 2021 14:11:11 PDT    
linux-rt-devel-5.10.42-3.ph4.x86_64.rpm , sha256 : 02c980819e8dac31791f7dc04ae0870d8e22e289a792e46789a77b2735a0e45d , size : 12M , build_date : Thu, 24 Jun 2021 12:22:39 PDT    
linux-rt-docs-5.10.42-3.ph4.x86_64.rpm , sha256 : 72ef333a51ad1e4cd41f8fb3bd2d14851e28161e32a1b6c8e84f4263fcf76aed , size : 7.8M , build_date : Thu, 24 Jun 2021 12:22:39 PDT    
linux-secure-5.10.42-3.ph4.x86_64.rpm , sha256 : 38e11358a2eb06522748190a3148ad2540e2f0ccef54913cfb88230aee6f659e , size : 26M , build_date : Thu, 24 Jun 2021 14:14:17 PDT    
linux-secure-devel-5.10.42-3.ph4.x86_64.rpm , sha256 : 84f8cc10bff7e7d7a2ab67fb466cdf3af8544cc1bfec9bd69e7db674aa182396 , size : 12M , build_date : Thu, 24 Jun 2021 12:22:29 PDT    
linux-secure-docs-5.10.42-3.ph4.x86_64.rpm , sha256 : 22877ea293bde9ffa1cfe24bbb522d86929ef4fb125ae396f1920cbce34f8451 , size : 7.8M , build_date : Thu, 24 Jun 2021 12:22:29 PDT    
linux-tools-5.10.42-3.ph4.x86_64.rpm , sha256 : ad6ab336e74a3e5b38061258ae28e0b40b4e8185a7a94d3dfdc4b60120d6f26e , size : 1.7M , build_date : Thu, 24 Jun 2021 12:22:32 PDT    
python3-rpm-4.16.1.2-5.ph4.x86_64.rpm , sha256 : 9f4a3c065566661fe60ada3c210fd8bd0b96ab09386e8351e74b9f008538da54 , size : 98K , build_date : Thu, 24 Jun 2021 12:20:32 PDT    
rpm-4.16.1.2-5.ph4.x86_64.rpm , sha256 : f5a0fb92f0e735a5d0b9a92a7def5fde4431bdb11c33a7863687f2f99208428a , size : 90K , build_date : Thu, 24 Jun 2021 12:20:32 PDT    
rpm-build-4.16.1.2-5.ph4.x86_64.rpm , sha256 : 6a2f62883dc678e135709032811ec3870d6eb44777fec4e365c06598cbcc0dce , size : 180K , build_date : Thu, 24 Jun 2021 12:20:32 PDT    
rpm-devel-4.16.1.2-5.ph4.x86_64.rpm , sha256 : 65facb1e9e16a44f6d30b2a3bc9017666373fdd62ba66b266e962025129d2377 , size : 81K , build_date : Thu, 24 Jun 2021 12:20:32 PDT    
rpm-lang-4.16.1.2-5.ph4.x86_64.rpm , sha256 : 57767734ca44d72550642990c9a57e240ea00251bcf4b6f4d8dbc9ee35ed4112 , size : 307K , build_date : Thu, 24 Jun 2021 12:20:32 PDT    
rpm-libs-4.16.1.2-5.ph4.x86_64.rpm , sha256 : e05197cd288e2b3b22f63b270c3b5363e6db3828713c4b349a50ab5d57e1f547 , size : 315K , build_date : Thu, 24 Jun 2021 12:20:32 PDT    

