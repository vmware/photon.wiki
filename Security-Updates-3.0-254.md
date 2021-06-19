# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2021-3.0-0254    
Type : Security   
Severity : ['Critical', 'Important', 'Moderate']    
Issued on : 2021-06-17   
Affected Versions : Photon OS 3.0    
   
## Details   
An update of {'linux-aws', 'linux-rt', 'linux-secure', 'linux', 'libjpeg-turbo', 'linux-esx', 'zookeeper', 'nss'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
nss - ['[CVE-2020-12403](https://nvd.nist.gov/vuln/detail/CVE-2020-12403)']    
### Important    
linux-aws - ['[CVE-2021-32399](https://nvd.nist.gov/vuln/detail/CVE-2021-32399)']    
linux-rt - ['[CVE-2021-32399](https://nvd.nist.gov/vuln/detail/CVE-2021-32399)']    
linux-secure - ['[CVE-2021-32399](https://nvd.nist.gov/vuln/detail/CVE-2021-32399)']    
linux - ['[CVE-2021-32399](https://nvd.nist.gov/vuln/detail/CVE-2021-32399)']    
libjpeg-turbo - ['[CVE-2020-17541](https://nvd.nist.gov/vuln/detail/CVE-2020-17541)']    
linux-esx - ['[CVE-2021-32399](https://nvd.nist.gov/vuln/detail/CVE-2021-32399)']    
### Moderate    
linux-aws - ['[CVE-2021-33034](https://nvd.nist.gov/vuln/detail/CVE-2021-33034)']   
linux-rt - ['[CVE-2021-33034](https://nvd.nist.gov/vuln/detail/CVE-2021-33034)']   
linux-secure - ['[CVE-2021-33034](https://nvd.nist.gov/vuln/detail/CVE-2021-33034)']   
linux - ['[CVE-2021-33034](https://nvd.nist.gov/vuln/detail/CVE-2021-33034)']   
linux-esx - ['[CVE-2021-33034](https://nvd.nist.gov/vuln/detail/CVE-2021-33034)']   
zookeeper - ['[CVE-2021-21409](https://nvd.nist.gov/vuln/detail/CVE-2021-21409)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux-aws', 'linux-rt', 'linux-secure', 'linux', 'linux-esx'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-api-headers-4.19.191-1.ph3.noarch.rpm , sha256 : b1d35e991caea71aa4acf5334f241c3e8775d8fd2eca2efa040656030178003d , size : 1.4M , build_date : Wed, 16 Jun 2021 14:55:58 PDT    
libjpeg-turbo-2.1.0-1.ph3.x86_64.rpm , sha256 : d25df1cfc99656fe845c64913cc6860a443fa3142893e13464ef7e536012fbce , size : 654K , build_date : Wed, 16 Jun 2021 15:03:00 PDT    
libjpeg-turbo-devel-2.1.0-1.ph3.x86_64.rpm , sha256 : 129b34a387e646e16919bd7bce7f74c4ef09ccc379a48d0d96d3e821690deabb , size : 48K , build_date : Wed, 16 Jun 2021 15:03:00 PDT    
linux-4.19.191-1.ph3.x86_64.rpm , sha256 : b9a74c7cdff961429ad98222053a46acf11df0c2332e00c49eb0f80f80fc6cce , size : 22M , build_date : Wed, 16 Jun 2021 16:15:04 PDT    
linux-aws-4.19.191-1.ph3.x86_64.rpm , sha256 : d5cd773d28f11a67864b835980efe2053a347aca1cdde64318dbc4329685891e , size : 17M , build_date : Wed, 16 Jun 2021 15:42:50 PDT    
linux-aws-devel-4.19.191-1.ph3.x86_64.rpm , sha256 : b33359e08a8987c53622a780d7d11547a59371637597e917f1b0c7a951fa2d2a , size : 17M , build_date : Wed, 16 Jun 2021 15:42:50 PDT    
linux-aws-docs-4.19.191-1.ph3.x86_64.rpm , sha256 : 3ba10366d74fadc81ed24ca5484cef1f016ced2e0f4cad30077611b9e559346b , size : 8.2M , build_date : Wed, 16 Jun 2021 15:42:50 PDT    
linux-aws-drivers-gpu-4.19.191-1.ph3.x86_64.rpm , sha256 : f49819cc5676859181acea942ab5cc77acabe381ad2bf60886fd2c3f3333ac2e , size : 1.5M , build_date : Wed, 16 Jun 2021 15:42:50 PDT    
linux-aws-hmacgen-4.19.191-1.ph3.x86_64.rpm , sha256 : 91b2b5a5ee3b2c8be397bb04ed6d89d7c2fcc384b516889f8b28618005bf10d3 , size : 23K , build_date : Wed, 16 Jun 2021 15:42:50 PDT    
linux-aws-oprofile-4.19.191-1.ph3.x86_64.rpm , sha256 : d8c555af0297513895c9069ee76d1141300aef8d7714bfdb711c47a55dcd11c7 , size : 37K , build_date : Wed, 16 Jun 2021 15:42:50 PDT    
linux-aws-sound-4.19.191-1.ph3.x86_64.rpm , sha256 : 8ec3ae4826d6e7891538bfa88c550431cb618c0510c8860ac8f686577cde02c7 , size : 245K , build_date : Wed, 16 Jun 2021 15:42:50 PDT    
linux-devel-4.19.191-1.ph3.x86_64.rpm , sha256 : a42b102ff4751a6a8b3c9c09430ee02b3b7d11534780d1a58b8c7bac62691ba1 , size : 13M , build_date : Wed, 16 Jun 2021 15:46:55 PDT    
linux-docs-4.19.191-1.ph3.x86_64.rpm , sha256 : fec46edb2d3293fda3715bb0bcfcc5f61b467ae56cc5e40477bc3ea7816e40ce , size : 8.3M , build_date : Wed, 16 Jun 2021 15:46:55 PDT    
linux-drivers-gpu-4.19.191-1.ph3.x86_64.rpm , sha256 : fc16933807104c899bec55f3c865117e2a6d73d3cdd0da3114e53ed1b614114e , size : 1.5M , build_date : Wed, 16 Jun 2021 15:46:55 PDT    
linux-drivers-intel-sgx-4.19.191-1.ph3.x86_64.rpm , sha256 : 39172034236917d460345106f98b56a5a31d8c040089954951e852f066223819 , size : 51K , build_date : Wed, 16 Jun 2021 15:46:55 PDT    
linux-drivers-sound-4.19.191-1.ph3.x86_64.rpm , sha256 : 53911011ac8af729c816c17468159efb450804dfa53e2b879c7bf629f75b496c , size : 544K , build_date : Wed, 16 Jun 2021 15:46:55 PDT    
linux-esx-4.19.191-1.ph3.x86_64.rpm , sha256 : 0eae86eb53392eefeac717fab055ec9a25f0823ceb7eb70404f33c0e814641f6 , size : 11M , build_date : Wed, 16 Jun 2021 16:16:29 PDT    
linux-esx-devel-4.19.191-1.ph3.x86_64.rpm , sha256 : 6e9742a84913e4121d1a64a9edfab9dd0d337d660b242b24ad8494401e1ba63d , size : 12M , build_date : Wed, 16 Jun 2021 15:39:32 PDT    
linux-esx-docs-4.19.191-1.ph3.x86_64.rpm , sha256 : 59f7da0404c5c15f9749dd0b720c188c4505ba07f8276f213315eabb323935f7 , size : 8.3M , build_date : Wed, 16 Jun 2021 15:39:32 PDT    
linux-esx-hmacgen-4.19.191-1.ph3.x86_64.rpm , sha256 : 4b9beab2fabe2253637cb40897bba69749f0756ea4f2e66a59f3b23ac4f224ee , size : 39K , build_date : Wed, 16 Jun 2021 15:39:32 PDT    
linux-hmacgen-4.19.191-1.ph3.x86_64.rpm , sha256 : 4ec7f663f43d617b78def4694373544b3472592867ab4592fc1b4fd0b13d3b8e , size : 41K , build_date : Wed, 16 Jun 2021 15:46:55 PDT    
linux-oprofile-4.19.191-1.ph3.x86_64.rpm , sha256 : a21834a2ad1db213fc0365c4dfb7c46624a798959ef9af3c43ee127984a2866a , size : 56K , build_date : Wed, 16 Jun 2021 15:46:55 PDT    
linux-python3-perf-4.19.191-1.ph3.x86_64.rpm , sha256 : 258647fe6f682e7ca96bfd614029df577826ae5e503bbecfdefcafecfd683a40 , size : 163K , build_date : Wed, 16 Jun 2021 15:46:55 PDT    
linux-rt-4.19.191-2.ph3.x86_64.rpm , sha256 : bc9e3f839cbe4b5d5d7f82de1dc1c2a3074a7dcf558c51bcef9e2d6aadeecbab , size : 22M , build_date : Wed, 16 Jun 2021 16:16:44 PDT    
linux-rt-devel-4.19.191-2.ph3.x86_64.rpm , sha256 : 7907238640648f283720a5ac2c606cf488358047eccb19b0967ddd556a4ac259 , size : 13M , build_date : Wed, 16 Jun 2021 15:42:20 PDT    
linux-rt-docs-4.19.191-2.ph3.x86_64.rpm , sha256 : 55993d2658a5128a5ec1bc6b913ed5aeed7cbbc60afdd84fb2df0abc2956d49c , size : 8.2M , build_date : Wed, 16 Jun 2021 15:42:20 PDT    
linux-secure-4.19.191-1.ph3.x86_64.rpm , sha256 : ad0a298662054f97a623fbbc714b1e211be456f83537074eecf87f7fca76380e , size : 23M , build_date : Wed, 16 Jun 2021 16:14:55 PDT    
linux-secure-devel-4.19.191-1.ph3.x86_64.rpm , sha256 : 2ba8223363f48862b4442355a93990d95a26a0a49fca561109de44c4e4266a42 , size : 13M , build_date : Wed, 16 Jun 2021 15:40:51 PDT    
linux-secure-docs-4.19.191-1.ph3.x86_64.rpm , sha256 : 95c444bb0861df644cada25cc9fd5aa1a9b248e32f23a4c9c6a61e7dfdc97a61 , size : 8.2M , build_date : Wed, 16 Jun 2021 15:40:51 PDT    
linux-secure-hmacgen-4.19.191-1.ph3.x86_64.rpm , sha256 : 9efefd5dae71e7641dd59e31194f92276ac03b49e12e6531b42c171818212129 , size : 30K , build_date : Wed, 16 Jun 2021 15:40:51 PDT    
linux-secure-lkcm-4.19.191-1.ph3.x86_64.rpm , sha256 : 55624ff89bce2049f6c7645d35bc664cda66baf956c96cdb76c4919677a36be5 , size : 31K , build_date : Wed, 16 Jun 2021 15:40:51 PDT    
linux-tools-4.19.191-1.ph3.x86_64.rpm , sha256 : d367593ba478c7954df10b5962d76d411bcfa177f813d15e8d479c27cffa356c , size : 9.8M , build_date : Wed, 16 Jun 2021 15:46:55 PDT    
nss-3.44-6.ph3.x86_64.rpm , sha256 : c563b64c9b0458c7e687599c45273608fbca7018c70d6777b03e90dae48287ec , size : 916K , build_date : Wed, 16 Jun 2021 15:02:18 PDT    
nss-devel-3.44-6.ph3.x86_64.rpm , sha256 : b9f9d9d506de597d2ff6669364b44bee0250e52e2ec3dd992f7374ca491938d6 , size : 494K , build_date : Wed, 16 Jun 2021 15:02:18 PDT    
nss-libs-3.44-6.ph3.x86_64.rpm , sha256 : bea09980ce19d31c096a226ba531a8c167f1f59cb83f20b8263d4cae9aeeee8f , size : 908K , build_date : Wed, 16 Jun 2021 15:02:18 PDT    
zookeeper-3.6.3-1.ph3.x86_64.rpm , sha256 : 852246e77bd16962476d0aea5ff6236ce41aa7e2f03722d40b699e6248897e70 , size : 9.9M , build_date : Wed, 16 Jun 2021 15:02:44 PDT    

