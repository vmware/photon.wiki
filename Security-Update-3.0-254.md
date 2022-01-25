



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-0254
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2021-06-17
  
Affected Release: 3.0

## Details
  
Updates of ['nss', 'linux-rt', 'libjpeg-turbo', 'linux-esx', 'linux', 'zookeeper', 'linux-secure', 'linux-aws'] packages
 of Photon OS have been released.
## Affected Packages

### Critical
  
nss - ['[CVE-2020-12403](https://nvd.nist.gov/vuln/detail/CVE-2020-12403)']

### Important
  
linux-rt - ['[CVE-2021-32399](https://nvd.nist.gov/vuln/detail/CVE-2021-32399)']
  
libjpeg-turbo - ['[CVE-2020-17541](https://nvd.nist.gov/vuln/detail/CVE-2020-17541)']
  
linux-esx - ['[CVE-2021-32399](https://nvd.nist.gov/vuln/detail/CVE-2021-32399)']
  
linux - ['[CVE-2020-25670](https://nvd.nist.gov/vuln/detail/CVE-2020-25670)', 
'[CVE-2021-32399](https://nvd.nist.gov/vuln/detail/CVE-2021-32399)', 
'[CVE-2020-25671](https://nvd.nist.gov/vuln/detail/CVE-2020-25671)']
  
linux-secure - ['[CVE-2021-32399](https://nvd.nist.gov/vuln/detail/CVE-2021-32399)']
  
linux-aws - ['[CVE-2021-32399](https://nvd.nist.gov/vuln/detail/CVE-2021-32399)']

### Moderate
  
linux-rt - ['[CVE-2021-33034](https://nvd.nist.gov/vuln/detail/CVE-2021-33034)']
  
linux-esx - ['[CVE-2021-33034](https://nvd.nist.gov/vuln/detail/CVE-2021-33034)']
  
linux - ['[CVE-2021-33034](https://nvd.nist.gov/vuln/detail/CVE-2021-33034)']
  
zookeeper - ['[CVE-2021-21409](https://nvd.nist.gov/vuln/detail/CVE-2021-21409)']
  
linux-secure - ['[CVE-2021-33034](https://nvd.nist.gov/vuln/detail/CVE-2021-33034)']
  
linux-aws - ['[CVE-2021-33034](https://nvd.nist.gov/vuln/detail/CVE-2021-33034)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-rt', 'linux-esx', 'linux', 'linux-secure', 'linux-aws'] after updating, a reboot is required 
for taking effect.
## Updated Packages Information
  
nss-devel-3.44-6.ph3.x86_64.rpm | size : 496K , sha256 : 
b9f9d9d506de597d2ff6669364b44bee0250e52e2ec3dd992f7374ca491938d6 , build time : Wed, 16 Jun 2021 22:02:18 UTC
  
nss-libs-3.44-6.ph3.x86_64.rpm | size : 908K , sha256 : bea09980ce19d31c096a226ba531a8c167f1f59cb83f20b8263d4cae9aeeee8f
 , build time : Wed, 16 Jun 2021 22:02:18 UTC
  
nss-3.44-6.ph3.x86_64.rpm | size : 916K , sha256 : c563b64c9b0458c7e687599c45273608fbca7018c70d6777b03e90dae48287ec , 
build time : Wed, 16 Jun 2021 22:02:18 UTC
  
linux-rt-docs-4.19.191-2.ph3.x86_64.rpm | size : 8.2M , sha256 : 
55993d2658a5128a5ec1bc6b913ed5aeed7cbbc60afdd84fb2df0abc2956d49c , build time : Wed, 16 Jun 2021 22:42:20 UTC
  
linux-rt-devel-4.19.191-2.ph3.x86_64.rpm | size : 13M , sha256 : 
7907238640648f283720a5ac2c606cf488358047eccb19b0967ddd556a4ac259 , build time : Wed, 16 Jun 2021 22:42:20 UTC
  
linux-rt-4.19.191-2.ph3.x86_64.rpm | size : 22M , sha256 : 
bc9e3f839cbe4b5d5d7f82de1dc1c2a3074a7dcf558c51bcef9e2d6aadeecbab , build time : Wed, 16 Jun 2021 23:16:44 UTC
  
linux-rt-docs-4.19.191-2.ph3.x86_64.rpm | size : 8.2M , sha256 : 
55993d2658a5128a5ec1bc6b913ed5aeed7cbbc60afdd84fb2df0abc2956d49c , build time : Wed, 16 Jun 2021 22:42:20 UTC
  
linux-rt-devel-4.19.191-2.ph3.x86_64.rpm | size : 13M , sha256 : 
7907238640648f283720a5ac2c606cf488358047eccb19b0967ddd556a4ac259 , build time : Wed, 16 Jun 2021 22:42:20 UTC
  
linux-rt-4.19.191-2.ph3.x86_64.rpm | size : 22M , sha256 : 
bc9e3f839cbe4b5d5d7f82de1dc1c2a3074a7dcf558c51bcef9e2d6aadeecbab , build time : Wed, 16 Jun 2021 23:16:44 UTC
  
libjpeg-turbo-devel-2.1.0-1.ph3.x86_64.rpm | size : 48K , sha256 : 
129b34a387e646e16919bd7bce7f74c4ef09ccc379a48d0d96d3e821690deabb , build time : Wed, 16 Jun 2021 22:03:00 UTC
  
libjpeg-turbo-2.1.0-1.ph3.x86_64.rpm | size : 656K , sha256 : 
d25df1cfc99656fe845c64913cc6860a443fa3142893e13464ef7e536012fbce , build time : Wed, 16 Jun 2021 22:03:00 UTC
  
linux-esx-hmacgen-4.19.191-1.ph3.x86_64.rpm | size : 40K , sha256 : 
4b9beab2fabe2253637cb40897bba69749f0756ea4f2e66a59f3b23ac4f224ee , build time : Wed, 16 Jun 2021 22:39:32 UTC
  
linux-esx-docs-4.19.191-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 
59f7da0404c5c15f9749dd0b720c188c4505ba07f8276f213315eabb323935f7 , build time : Wed, 16 Jun 2021 22:39:32 UTC
  
linux-esx-4.19.191-1.ph3.x86_64.rpm | size : 11M , sha256 : 
0eae86eb53392eefeac717fab055ec9a25f0823ceb7eb70404f33c0e814641f6 , build time : Wed, 16 Jun 2021 23:16:29 UTC
  
linux-esx-devel-4.19.191-1.ph3.x86_64.rpm | size : 12M , sha256 : 
6e9742a84913e4121d1a64a9edfab9dd0d337d660b242b24ad8494401e1ba63d , build time : Wed, 16 Jun 2021 22:39:32 UTC
  
linux-esx-hmacgen-4.19.191-1.ph3.x86_64.rpm | size : 40K , sha256 : 
4b9beab2fabe2253637cb40897bba69749f0756ea4f2e66a59f3b23ac4f224ee , build time : Wed, 16 Jun 2021 22:39:32 UTC
  
linux-esx-docs-4.19.191-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 
59f7da0404c5c15f9749dd0b720c188c4505ba07f8276f213315eabb323935f7 , build time : Wed, 16 Jun 2021 22:39:32 UTC
  
linux-esx-4.19.191-1.ph3.x86_64.rpm | size : 11M , sha256 : 
0eae86eb53392eefeac717fab055ec9a25f0823ceb7eb70404f33c0e814641f6 , build time : Wed, 16 Jun 2021 23:16:29 UTC
  
linux-esx-devel-4.19.191-1.ph3.x86_64.rpm | size : 12M , sha256 : 
6e9742a84913e4121d1a64a9edfab9dd0d337d660b242b24ad8494401e1ba63d , build time : Wed, 16 Jun 2021 22:39:32 UTC
  
linux-docs-4.19.191-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 
fec46edb2d3293fda3715bb0bcfcc5f61b467ae56cc5e40477bc3ea7816e40ce , build time : Wed, 16 Jun 2021 22:46:55 UTC
  
linux-esx-hmacgen-4.19.191-1.ph3.x86_64.rpm | size : 40K , sha256 : 
4b9beab2fabe2253637cb40897bba69749f0756ea4f2e66a59f3b23ac4f224ee , build time : Wed, 16 Jun 2021 22:39:32 UTC
  
linux-aws-sound-4.19.191-1.ph3.x86_64.rpm | size : 248K , sha256 : 
8ec3ae4826d6e7891538bfa88c550431cb618c0510c8860ac8f686577cde02c7 , build time : Wed, 16 Jun 2021 22:42:50 UTC
  
linux-oprofile-4.19.191-1.ph3.x86_64.rpm | size : 56K , sha256 : 
a21834a2ad1db213fc0365c4dfb7c46624a798959ef9af3c43ee127984a2866a , build time : Wed, 16 Jun 2021 22:46:55 UTC
  
linux-esx-docs-4.19.191-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 
59f7da0404c5c15f9749dd0b720c188c4505ba07f8276f213315eabb323935f7 , build time : Wed, 16 Jun 2021 22:39:32 UTC
  
linux-secure-devel-4.19.191-1.ph3.x86_64.rpm | size : 13M , sha256 : 
2ba8223363f48862b4442355a93990d95a26a0a49fca561109de44c4e4266a42 , build time : Wed, 16 Jun 2021 22:40:51 UTC
  
linux-aws-4.19.191-1.ph3.x86_64.rpm | size : 17M , sha256 : 
d5cd773d28f11a67864b835980efe2053a347aca1cdde64318dbc4329685891e , build time : Wed, 16 Jun 2021 22:42:50 UTC
  
linux-hmacgen-4.19.191-1.ph3.x86_64.rpm | size : 44K , sha256 : 
4ec7f663f43d617b78def4694373544b3472592867ab4592fc1b4fd0b13d3b8e , build time : Wed, 16 Jun 2021 22:46:55 UTC
  
linux-esx-devel-4.19.191-1.ph3.x86_64.rpm | size : 12M , sha256 : 
6e9742a84913e4121d1a64a9edfab9dd0d337d660b242b24ad8494401e1ba63d , build time : Wed, 16 Jun 2021 22:39:32 UTC
  
linux-secure-hmacgen-4.19.191-1.ph3.x86_64.rpm | size : 32K , sha256 : 
9efefd5dae71e7641dd59e31194f92276ac03b49e12e6531b42c171818212129 , build time : Wed, 16 Jun 2021 22:40:51 UTC
  
linux-esx-4.19.191-1.ph3.x86_64.rpm | size : 11M , sha256 : 
0eae86eb53392eefeac717fab055ec9a25f0823ceb7eb70404f33c0e814641f6 , build time : Wed, 16 Jun 2021 23:16:29 UTC
  
linux-aws-docs-4.19.191-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
3ba10366d74fadc81ed24ca5484cef1f016ced2e0f4cad30077611b9e559346b , build time : Wed, 16 Jun 2021 22:42:50 UTC
  
linux-devel-4.19.191-1.ph3.x86_64.rpm | size : 13M , sha256 : 
a42b102ff4751a6a8b3c9c09430ee02b3b7d11534780d1a58b8c7bac62691ba1 , build time : Wed, 16 Jun 2021 22:46:55 UTC
  
linux-python3-perf-4.19.191-1.ph3.x86_64.rpm | size : 164K , sha256 : 
258647fe6f682e7ca96bfd614029df577826ae5e503bbecfdefcafecfd683a40 , build time : Wed, 16 Jun 2021 22:46:55 UTC
  
linux-drivers-sound-4.19.191-1.ph3.x86_64.rpm | size : 544K , sha256 : 
53911011ac8af729c816c17468159efb450804dfa53e2b879c7bf629f75b496c , build time : Wed, 16 Jun 2021 22:46:55 UTC
  
linux-aws-drivers-gpu-4.19.191-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
f49819cc5676859181acea942ab5cc77acabe381ad2bf60886fd2c3f3333ac2e , build time : Wed, 16 Jun 2021 22:42:50 UTC
  
linux-tools-4.19.191-1.ph3.x86_64.rpm | size : 9.8M , sha256 : 
d367593ba478c7954df10b5962d76d411bcfa177f813d15e8d479c27cffa356c , build time : Wed, 16 Jun 2021 22:46:55 UTC
  
linux-drivers-intel-sgx-4.19.191-1.ph3.x86_64.rpm | size : 52K , sha256 : 
39172034236917d460345106f98b56a5a31d8c040089954951e852f066223819 , build time : Wed, 16 Jun 2021 22:46:55 UTC
  
linux-secure-lkcm-4.19.191-1.ph3.x86_64.rpm | size : 32K , sha256 : 
55624ff89bce2049f6c7645d35bc664cda66baf956c96cdb76c4919677a36be5 , build time : Wed, 16 Jun 2021 22:40:51 UTC
  
linux-secure-4.19.191-1.ph3.x86_64.rpm | size : 23M , sha256 : 
ad0a298662054f97a623fbbc714b1e211be456f83537074eecf87f7fca76380e , build time : Wed, 16 Jun 2021 23:14:55 UTC
  
linux-drivers-gpu-4.19.191-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
fc16933807104c899bec55f3c865117e2a6d73d3cdd0da3114e53ed1b614114e , build time : Wed, 16 Jun 2021 22:46:55 UTC
  
linux-secure-docs-4.19.191-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
95c444bb0861df644cada25cc9fd5aa1a9b248e32f23a4c9c6a61e7dfdc97a61 , build time : Wed, 16 Jun 2021 22:40:51 UTC
  
linux-4.19.191-1.ph3.x86_64.rpm | size : 22M , sha256 : b9a74c7cdff961429ad98222053a46acf11df0c2332e00c49eb0f80f80fc6cce
 , build time : Wed, 16 Jun 2021 23:15:04 UTC
  
linux-aws-hmacgen-4.19.191-1.ph3.x86_64.rpm | size : 24K , sha256 : 
91b2b5a5ee3b2c8be397bb04ed6d89d7c2fcc384b516889f8b28618005bf10d3 , build time : Wed, 16 Jun 2021 22:42:50 UTC
  
linux-api-headers-4.19.191-1.ph3.noarch.rpm | size : 1.4M , sha256 : 
b1d35e991caea71aa4acf5334f241c3e8775d8fd2eca2efa040656030178003d , build time : Wed, 16 Jun 2021 21:55:58 UTC
  
linux-aws-devel-4.19.191-1.ph3.x86_64.rpm | size : 17M , sha256 : 
b33359e08a8987c53622a780d7d11547a59371637597e917f1b0c7a951fa2d2a , build time : Wed, 16 Jun 2021 22:42:50 UTC
  
linux-aws-oprofile-4.19.191-1.ph3.x86_64.rpm | size : 40K , sha256 : 
d8c555af0297513895c9069ee76d1141300aef8d7714bfdb711c47a55dcd11c7 , build time : Wed, 16 Jun 2021 22:42:50 UTC
  
linux-docs-4.19.191-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 
fec46edb2d3293fda3715bb0bcfcc5f61b467ae56cc5e40477bc3ea7816e40ce , build time : Wed, 16 Jun 2021 22:46:55 UTC
  
linux-esx-hmacgen-4.19.191-1.ph3.x86_64.rpm | size : 40K , sha256 : 
4b9beab2fabe2253637cb40897bba69749f0756ea4f2e66a59f3b23ac4f224ee , build time : Wed, 16 Jun 2021 22:39:32 UTC
  
linux-aws-sound-4.19.191-1.ph3.x86_64.rpm | size : 248K , sha256 : 
8ec3ae4826d6e7891538bfa88c550431cb618c0510c8860ac8f686577cde02c7 , build time : Wed, 16 Jun 2021 22:42:50 UTC
  
linux-oprofile-4.19.191-1.ph3.x86_64.rpm | size : 56K , sha256 : 
a21834a2ad1db213fc0365c4dfb7c46624a798959ef9af3c43ee127984a2866a , build time : Wed, 16 Jun 2021 22:46:55 UTC
  
linux-esx-docs-4.19.191-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 
59f7da0404c5c15f9749dd0b720c188c4505ba07f8276f213315eabb323935f7 , build time : Wed, 16 Jun 2021 22:39:32 UTC
  
linux-secure-devel-4.19.191-1.ph3.x86_64.rpm | size : 13M , sha256 : 
2ba8223363f48862b4442355a93990d95a26a0a49fca561109de44c4e4266a42 , build time : Wed, 16 Jun 2021 22:40:51 UTC
  
linux-aws-4.19.191-1.ph3.x86_64.rpm | size : 17M , sha256 : 
d5cd773d28f11a67864b835980efe2053a347aca1cdde64318dbc4329685891e , build time : Wed, 16 Jun 2021 22:42:50 UTC
  
linux-hmacgen-4.19.191-1.ph3.x86_64.rpm | size : 44K , sha256 : 
4ec7f663f43d617b78def4694373544b3472592867ab4592fc1b4fd0b13d3b8e , build time : Wed, 16 Jun 2021 22:46:55 UTC
  
linux-esx-devel-4.19.191-1.ph3.x86_64.rpm | size : 12M , sha256 : 
6e9742a84913e4121d1a64a9edfab9dd0d337d660b242b24ad8494401e1ba63d , build time : Wed, 16 Jun 2021 22:39:32 UTC
  
linux-secure-hmacgen-4.19.191-1.ph3.x86_64.rpm | size : 32K , sha256 : 
9efefd5dae71e7641dd59e31194f92276ac03b49e12e6531b42c171818212129 , build time : Wed, 16 Jun 2021 22:40:51 UTC
  
linux-esx-4.19.191-1.ph3.x86_64.rpm | size : 11M , sha256 : 
0eae86eb53392eefeac717fab055ec9a25f0823ceb7eb70404f33c0e814641f6 , build time : Wed, 16 Jun 2021 23:16:29 UTC
  
linux-aws-docs-4.19.191-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
3ba10366d74fadc81ed24ca5484cef1f016ced2e0f4cad30077611b9e559346b , build time : Wed, 16 Jun 2021 22:42:50 UTC
  
linux-devel-4.19.191-1.ph3.x86_64.rpm | size : 13M , sha256 : 
a42b102ff4751a6a8b3c9c09430ee02b3b7d11534780d1a58b8c7bac62691ba1 , build time : Wed, 16 Jun 2021 22:46:55 UTC
  
linux-python3-perf-4.19.191-1.ph3.x86_64.rpm | size : 164K , sha256 : 
258647fe6f682e7ca96bfd614029df577826ae5e503bbecfdefcafecfd683a40 , build time : Wed, 16 Jun 2021 22:46:55 UTC
  
linux-drivers-sound-4.19.191-1.ph3.x86_64.rpm | size : 544K , sha256 : 
53911011ac8af729c816c17468159efb450804dfa53e2b879c7bf629f75b496c , build time : Wed, 16 Jun 2021 22:46:55 UTC
  
linux-aws-drivers-gpu-4.19.191-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
f49819cc5676859181acea942ab5cc77acabe381ad2bf60886fd2c3f3333ac2e , build time : Wed, 16 Jun 2021 22:42:50 UTC
  
linux-tools-4.19.191-1.ph3.x86_64.rpm | size : 9.8M , sha256 : 
d367593ba478c7954df10b5962d76d411bcfa177f813d15e8d479c27cffa356c , build time : Wed, 16 Jun 2021 22:46:55 UTC
  
linux-drivers-intel-sgx-4.19.191-1.ph3.x86_64.rpm | size : 52K , sha256 : 
39172034236917d460345106f98b56a5a31d8c040089954951e852f066223819 , build time : Wed, 16 Jun 2021 22:46:55 UTC
  
linux-secure-lkcm-4.19.191-1.ph3.x86_64.rpm | size : 32K , sha256 : 
55624ff89bce2049f6c7645d35bc664cda66baf956c96cdb76c4919677a36be5 , build time : Wed, 16 Jun 2021 22:40:51 UTC
  
linux-secure-4.19.191-1.ph3.x86_64.rpm | size : 23M , sha256 : 
ad0a298662054f97a623fbbc714b1e211be456f83537074eecf87f7fca76380e , build time : Wed, 16 Jun 2021 23:14:55 UTC
  
linux-drivers-gpu-4.19.191-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
fc16933807104c899bec55f3c865117e2a6d73d3cdd0da3114e53ed1b614114e , build time : Wed, 16 Jun 2021 22:46:55 UTC
  
linux-secure-docs-4.19.191-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
95c444bb0861df644cada25cc9fd5aa1a9b248e32f23a4c9c6a61e7dfdc97a61 , build time : Wed, 16 Jun 2021 22:40:51 UTC
  
linux-4.19.191-1.ph3.x86_64.rpm | size : 22M , sha256 : b9a74c7cdff961429ad98222053a46acf11df0c2332e00c49eb0f80f80fc6cce
 , build time : Wed, 16 Jun 2021 23:15:04 UTC
  
linux-aws-hmacgen-4.19.191-1.ph3.x86_64.rpm | size : 24K , sha256 : 
91b2b5a5ee3b2c8be397bb04ed6d89d7c2fcc384b516889f8b28618005bf10d3 , build time : Wed, 16 Jun 2021 22:42:50 UTC
  
linux-api-headers-4.19.191-1.ph3.noarch.rpm | size : 1.4M , sha256 : 
b1d35e991caea71aa4acf5334f241c3e8775d8fd2eca2efa040656030178003d , build time : Wed, 16 Jun 2021 21:55:58 UTC
  
linux-aws-devel-4.19.191-1.ph3.x86_64.rpm | size : 17M , sha256 : 
b33359e08a8987c53622a780d7d11547a59371637597e917f1b0c7a951fa2d2a , build time : Wed, 16 Jun 2021 22:42:50 UTC
  
linux-aws-oprofile-4.19.191-1.ph3.x86_64.rpm | size : 40K , sha256 : 
d8c555af0297513895c9069ee76d1141300aef8d7714bfdb711c47a55dcd11c7 , build time : Wed, 16 Jun 2021 22:42:50 UTC
  
zookeeper-3.6.3-1.ph3.x86_64.rpm | size : 9.9M , sha256 : 
852246e77bd16962476d0aea5ff6236ce41aa7e2f03722d40b699e6248897e70 , build time : Wed, 16 Jun 2021 22:02:44 UTC
  
linux-secure-devel-4.19.191-1.ph3.x86_64.rpm | size : 13M , sha256 : 
2ba8223363f48862b4442355a93990d95a26a0a49fca561109de44c4e4266a42 , build time : Wed, 16 Jun 2021 22:40:51 UTC
  
linux-secure-lkcm-4.19.191-1.ph3.x86_64.rpm | size : 32K , sha256 : 
55624ff89bce2049f6c7645d35bc664cda66baf956c96cdb76c4919677a36be5 , build time : Wed, 16 Jun 2021 22:40:51 UTC
  
linux-secure-hmacgen-4.19.191-1.ph3.x86_64.rpm | size : 32K , sha256 : 
9efefd5dae71e7641dd59e31194f92276ac03b49e12e6531b42c171818212129 , build time : Wed, 16 Jun 2021 22:40:51 UTC
  
linux-secure-4.19.191-1.ph3.x86_64.rpm | size : 23M , sha256 : 
ad0a298662054f97a623fbbc714b1e211be456f83537074eecf87f7fca76380e , build time : Wed, 16 Jun 2021 23:14:55 UTC
  
linux-secure-docs-4.19.191-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
95c444bb0861df644cada25cc9fd5aa1a9b248e32f23a4c9c6a61e7dfdc97a61 , build time : Wed, 16 Jun 2021 22:40:51 UTC
  
linux-secure-devel-4.19.191-1.ph3.x86_64.rpm | size : 13M , sha256 : 
2ba8223363f48862b4442355a93990d95a26a0a49fca561109de44c4e4266a42 , build time : Wed, 16 Jun 2021 22:40:51 UTC
  
linux-secure-lkcm-4.19.191-1.ph3.x86_64.rpm | size : 32K , sha256 : 
55624ff89bce2049f6c7645d35bc664cda66baf956c96cdb76c4919677a36be5 , build time : Wed, 16 Jun 2021 22:40:51 UTC
  
linux-secure-hmacgen-4.19.191-1.ph3.x86_64.rpm | size : 32K , sha256 : 
9efefd5dae71e7641dd59e31194f92276ac03b49e12e6531b42c171818212129 , build time : Wed, 16 Jun 2021 22:40:51 UTC
  
linux-secure-4.19.191-1.ph3.x86_64.rpm | size : 23M , sha256 : 
ad0a298662054f97a623fbbc714b1e211be456f83537074eecf87f7fca76380e , build time : Wed, 16 Jun 2021 23:14:55 UTC
  
linux-secure-docs-4.19.191-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
95c444bb0861df644cada25cc9fd5aa1a9b248e32f23a4c9c6a61e7dfdc97a61 , build time : Wed, 16 Jun 2021 22:40:51 UTC
  
linux-aws-hmacgen-4.19.191-1.ph3.x86_64.rpm | size : 24K , sha256 : 
91b2b5a5ee3b2c8be397bb04ed6d89d7c2fcc384b516889f8b28618005bf10d3 , build time : Wed, 16 Jun 2021 22:42:50 UTC
  
linux-aws-drivers-gpu-4.19.191-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
f49819cc5676859181acea942ab5cc77acabe381ad2bf60886fd2c3f3333ac2e , build time : Wed, 16 Jun 2021 22:42:50 UTC
  
linux-aws-sound-4.19.191-1.ph3.x86_64.rpm | size : 248K , sha256 : 
8ec3ae4826d6e7891538bfa88c550431cb618c0510c8860ac8f686577cde02c7 , build time : Wed, 16 Jun 2021 22:42:50 UTC
  
linux-aws-4.19.191-1.ph3.x86_64.rpm | size : 17M , sha256 : 
d5cd773d28f11a67864b835980efe2053a347aca1cdde64318dbc4329685891e , build time : Wed, 16 Jun 2021 22:42:50 UTC
  
linux-aws-devel-4.19.191-1.ph3.x86_64.rpm | size : 17M , sha256 : 
b33359e08a8987c53622a780d7d11547a59371637597e917f1b0c7a951fa2d2a , build time : Wed, 16 Jun 2021 22:42:50 UTC
  
linux-aws-docs-4.19.191-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
3ba10366d74fadc81ed24ca5484cef1f016ced2e0f4cad30077611b9e559346b , build time : Wed, 16 Jun 2021 22:42:50 UTC
  
linux-aws-oprofile-4.19.191-1.ph3.x86_64.rpm | size : 40K , sha256 : 
d8c555af0297513895c9069ee76d1141300aef8d7714bfdb711c47a55dcd11c7 , build time : Wed, 16 Jun 2021 22:42:50 UTC
  
linux-aws-hmacgen-4.19.191-1.ph3.x86_64.rpm | size : 24K , sha256 : 
91b2b5a5ee3b2c8be397bb04ed6d89d7c2fcc384b516889f8b28618005bf10d3 , build time : Wed, 16 Jun 2021 22:42:50 UTC
  
linux-aws-drivers-gpu-4.19.191-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
f49819cc5676859181acea942ab5cc77acabe381ad2bf60886fd2c3f3333ac2e , build time : Wed, 16 Jun 2021 22:42:50 UTC
  
linux-aws-sound-4.19.191-1.ph3.x86_64.rpm | size : 248K , sha256 : 
8ec3ae4826d6e7891538bfa88c550431cb618c0510c8860ac8f686577cde02c7 , build time : Wed, 16 Jun 2021 22:42:50 UTC
  
linux-aws-4.19.191-1.ph3.x86_64.rpm | size : 17M , sha256 : 
d5cd773d28f11a67864b835980efe2053a347aca1cdde64318dbc4329685891e , build time : Wed, 16 Jun 2021 22:42:50 UTC
  
linux-aws-devel-4.19.191-1.ph3.x86_64.rpm | size : 17M , sha256 : 
b33359e08a8987c53622a780d7d11547a59371637597e917f1b0c7a951fa2d2a , build time : Wed, 16 Jun 2021 22:42:50 UTC
  
linux-aws-docs-4.19.191-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
3ba10366d74fadc81ed24ca5484cef1f016ced2e0f4cad30077611b9e559346b , build time : Wed, 16 Jun 2021 22:42:50 UTC
  
linux-aws-oprofile-4.19.191-1.ph3.x86_64.rpm | size : 40K , sha256 : 
d8c555af0297513895c9069ee76d1141300aef8d7714bfdb711c47a55dcd11c7 , build time : Wed, 16 Jun 2021 22:42:50 UTC
