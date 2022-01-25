



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2018-0072
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2018-07-18
  
Affected Release: 2.0

## Details
  
Updates of ['linux', 'linux-esx', 'linux-aws', 'linux-secure'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2017-18249](https://nvd.nist.gov/vuln/detail/CVE-2017-18249)']
  
linux-esx - ['[CVE-2017-18249](https://nvd.nist.gov/vuln/detail/CVE-2017-18249)']
  
linux-secure - ['[CVE-2017-18249](https://nvd.nist.gov/vuln/detail/CVE-2017-18249)']

### Moderate
  
linux - ['[CVE-2017-18232](https://nvd.nist.gov/vuln/detail/CVE-2017-18232)', 
'[CVE-2018-10323](https://nvd.nist.gov/vuln/detail/CVE-2018-10323)']
  
linux-esx - ['[CVE-2017-18232](https://nvd.nist.gov/vuln/detail/CVE-2017-18232)', 
'[CVE-2018-10323](https://nvd.nist.gov/vuln/detail/CVE-2018-10323)']
  
linux-aws - ['[CVE-2017-18232](https://nvd.nist.gov/vuln/detail/CVE-2017-18232)', 
'[CVE-2018-10323](https://nvd.nist.gov/vuln/detail/CVE-2018-10323)']
  
linux-secure - ['[CVE-2017-18232](https://nvd.nist.gov/vuln/detail/CVE-2017-18232)', 
'[CVE-2018-10323](https://nvd.nist.gov/vuln/detail/CVE-2018-10323)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx', 'linux-aws', 'linux-secure'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
linux-secure-debuginfo-4.9.111-3.ph2.x86_64.rpm | size : 180M , sha256 : 
3145f092cc64b4ba9e720d6c2d8986398ad0bee25afabfac5239b3d44ee6c541 , build time : Thu, 19 Jul 2018 14:44:31 UTC
  
linux-esx-devel-4.9.111-3.ph2.x86_64.rpm | size : 11M , sha256 : 
cb78d3b45717e241b86dd60a97bf2a569a317f0c2e4b1e19a4e047ec4d0fd7af , build time : Thu, 19 Jul 2018 14:33:51 UTC
  
linux-aws-devel-4.9.111-3.ph2.x86_64.rpm | size : 11M , sha256 : 
e7318b7c6f283d2a4cb26a5f66fdc4ee0faf8f19b53dbd98f23f3e5c256b8da0 , build time : Tue, 17 Jul 2018 14:41:44 UTC
  
linux-tools-4.9.111-3.ph2.x86_64.rpm | size : 8.2M , sha256 : 
22992ea5f70918c7dd62fa1df35c7d6827acaaac4ffb55523c1342d7c2501410 , build time : Tue, 17 Jul 2018 14:51:48 UTC
  
linux-debuginfo-4.9.111-3.ph2.x86_64.rpm | size : 457M , sha256 : 
1cfd3b42c96886059337cf07c3136243e2c781e4daa217a58707db1466687f85 , build time : Tue, 17 Jul 2018 14:51:48 UTC
  
linux-docs-4.9.111-3.ph2.x86_64.rpm | size : 7.3M , sha256 : 
c03c2d048c0ad796eed7228885252f019ba2bb22fdaf4877a2a8a6c29cc4e814 , build time : Tue, 17 Jul 2018 14:51:48 UTC
  
linux-esx-4.9.111-3.ph2.x86_64.rpm | size : 8.8M , sha256 : 
f126a9284e94e5eb6ba70a04e2dbd226b20d5bd480cd592a4b84453022bb22c3 , build time : Thu, 19 Jul 2018 16:08:31 UTC
  
linux-esx-debuginfo-4.9.111-3.ph2.x86_64.rpm | size : 204M , sha256 : 
1d737d9edeb1da57dc91c719bffced0c08bfb17de291d62cb20fec72da9a0abc , build time : Thu, 19 Jul 2018 14:33:51 UTC
  
linux-aws-oprofile-4.9.111-3.ph2.x86_64.rpm | size : 32K , sha256 : 
23fa6a9a8104ee4aa5fd1db58a851602870ebb64f486c1db2ab036d117c96a06 , build time : Tue, 17 Jul 2018 14:41:44 UTC
  
linux-devel-4.9.111-3.ph2.x86_64.rpm | size : 11M , sha256 : 
bd8f237061f68d1072a23ae4fb36db879f8b6fb5eb02e661ac846cff03a0fdb0 , build time : Tue, 17 Jul 2018 14:51:48 UTC
  
linux-secure-4.9.111-3.ph2.x86_64.rpm | size : 21M , sha256 : 
4dde1636bc39c55d46ca38850fd24ecc1bf836bdb6d33ee50ad8205979ac4e68 , build time : Thu, 19 Jul 2018 16:09:01 UTC
  
linux-sound-4.9.111-3.ph2.x86_64.rpm | size : 268K , sha256 : 
902ada0cb07d925722feb62e277db80b720bf4a216e02dcf37f6f753a510faf4 , build time : Tue, 17 Jul 2018 14:51:48 UTC
  
linux-esx-docs-4.9.111-3.ph2.x86_64.rpm | size : 7.3M , sha256 : 
096f97b4c1ed4f2be256bd3a009dc297e3c957071c3bf4ad703a6cf91af0f269 , build time : Thu, 19 Jul 2018 14:33:51 UTC
  
linux-oprofile-4.9.111-3.ph2.x86_64.rpm | size : 44K , sha256 : 
d547978b5744e943f2cd5192e89ddbe350d64c5823542e2cd5faec5ee85c543d , build time : Tue, 17 Jul 2018 14:51:48 UTC
  
linux-secure-lkcm-4.9.111-3.ph2.x86_64.rpm | size : 24K , sha256 : 
7725cf58aad91692f911a54fb839dc8bec923c7f16337408dffeaf7b9e9878a4 , build time : Thu, 19 Jul 2018 14:44:31 UTC
  
linux-aws-4.9.111-3.ph2.x86_64.rpm | size : 17M , sha256 : 
7fcb11eb83a838cf2bea3677fb962571fa82e3092b59fea488d8747d86939106 , build time : Tue, 17 Jul 2018 14:41:44 UTC
  
linux-aws-tools-4.9.111-3.ph2.x86_64.rpm | size : 8.2M , sha256 : 
88389fb4ba1e24423c8f3d4bb91fc145b067cb5c65d83f1950f226ba4f10d02e , build time : Tue, 17 Jul 2018 14:41:44 UTC
  
linux-4.9.111-3.ph2.x86_64.rpm | size : 19M , sha256 : 13ec851b6f33815c753b90bcb54db00034c6f4961e38fc115ad4a1c7561f7349 
, build time : Tue, 17 Jul 2018 16:10:31 UTC
  
linux-aws-sound-4.9.111-3.ph2.x86_64.rpm | size : 260K , sha256 : 
95b0604daee38e1056670bc9195754865aa1fe000cf7819cef6385410c06770c , build time : Tue, 17 Jul 2018 14:41:44 UTC
  
linux-secure-docs-4.9.111-3.ph2.x86_64.rpm | size : 7.3M , sha256 : 
1720f76502c6d93b05abe826f99b9ec0eb14a2baaaadb073c629ae49fa918ac0 , build time : Thu, 19 Jul 2018 14:44:31 UTC
  
linux-aws-drivers-gpu-4.9.111-3.ph2.x86_64.rpm | size : 1.5M , sha256 : 
60dbbb5f9461bdbc05e523e403bc3d1977cca6ba7bcbc1c6deda07a9dd26c80b , build time : Tue, 17 Jul 2018 14:41:44 UTC
  
linux-drivers-gpu-4.9.111-3.ph2.x86_64.rpm | size : 1.5M , sha256 : 
084a55bb6b95dae01f35f9bc789a5dc5ca33fb331e07e42b1b9de828f2716910 , build time : Tue, 17 Jul 2018 14:51:48 UTC
  
linux-secure-devel-4.9.111-3.ph2.x86_64.rpm | size : 11M , sha256 : 
1d654d91674bd38e8fec4f5c11d27f535e674c8459a2e72042a25c5066bc601c , build time : Thu, 19 Jul 2018 14:44:31 UTC
  
linux-aws-docs-4.9.111-3.ph2.x86_64.rpm | size : 7.3M , sha256 : 
ed0b1d4fea63fcbd6f38742f2870953bb599905ff2b059bc8cb549ecadd331cb , build time : Tue, 17 Jul 2018 14:41:44 UTC
  
linux-aws-debuginfo-4.9.111-3.ph2.x86_64.rpm | size : 469M , sha256 : 
feaf9bff4e15b0dd982b6c50d0dd097cb7f5e1a9b072b85a468fa4386980a8b2 , build time : Tue, 17 Jul 2018 14:41:44 UTC
  
linux-secure-debuginfo-4.9.111-3.ph2.x86_64.rpm | size : 180M , sha256 : 
3145f092cc64b4ba9e720d6c2d8986398ad0bee25afabfac5239b3d44ee6c541 , build time : Thu, 19 Jul 2018 14:44:31 UTC
  
linux-esx-devel-4.9.111-3.ph2.x86_64.rpm | size : 11M , sha256 : 
cb78d3b45717e241b86dd60a97bf2a569a317f0c2e4b1e19a4e047ec4d0fd7af , build time : Thu, 19 Jul 2018 14:33:51 UTC
  
linux-aws-devel-4.9.111-3.ph2.x86_64.rpm | size : 11M , sha256 : 
e7318b7c6f283d2a4cb26a5f66fdc4ee0faf8f19b53dbd98f23f3e5c256b8da0 , build time : Tue, 17 Jul 2018 14:41:44 UTC
  
linux-tools-4.9.111-3.ph2.x86_64.rpm | size : 8.2M , sha256 : 
22992ea5f70918c7dd62fa1df35c7d6827acaaac4ffb55523c1342d7c2501410 , build time : Tue, 17 Jul 2018 14:51:48 UTC
  
linux-debuginfo-4.9.111-3.ph2.x86_64.rpm | size : 457M , sha256 : 
1cfd3b42c96886059337cf07c3136243e2c781e4daa217a58707db1466687f85 , build time : Tue, 17 Jul 2018 14:51:48 UTC
  
linux-docs-4.9.111-3.ph2.x86_64.rpm | size : 7.3M , sha256 : 
c03c2d048c0ad796eed7228885252f019ba2bb22fdaf4877a2a8a6c29cc4e814 , build time : Tue, 17 Jul 2018 14:51:48 UTC
  
linux-esx-4.9.111-3.ph2.x86_64.rpm | size : 8.8M , sha256 : 
f126a9284e94e5eb6ba70a04e2dbd226b20d5bd480cd592a4b84453022bb22c3 , build time : Thu, 19 Jul 2018 16:08:31 UTC
  
linux-esx-debuginfo-4.9.111-3.ph2.x86_64.rpm | size : 204M , sha256 : 
1d737d9edeb1da57dc91c719bffced0c08bfb17de291d62cb20fec72da9a0abc , build time : Thu, 19 Jul 2018 14:33:51 UTC
  
linux-aws-oprofile-4.9.111-3.ph2.x86_64.rpm | size : 32K , sha256 : 
23fa6a9a8104ee4aa5fd1db58a851602870ebb64f486c1db2ab036d117c96a06 , build time : Tue, 17 Jul 2018 14:41:44 UTC
  
linux-devel-4.9.111-3.ph2.x86_64.rpm | size : 11M , sha256 : 
bd8f237061f68d1072a23ae4fb36db879f8b6fb5eb02e661ac846cff03a0fdb0 , build time : Tue, 17 Jul 2018 14:51:48 UTC
  
linux-secure-4.9.111-3.ph2.x86_64.rpm | size : 21M , sha256 : 
4dde1636bc39c55d46ca38850fd24ecc1bf836bdb6d33ee50ad8205979ac4e68 , build time : Thu, 19 Jul 2018 16:09:01 UTC
  
linux-sound-4.9.111-3.ph2.x86_64.rpm | size : 268K , sha256 : 
902ada0cb07d925722feb62e277db80b720bf4a216e02dcf37f6f753a510faf4 , build time : Tue, 17 Jul 2018 14:51:48 UTC
  
linux-esx-docs-4.9.111-3.ph2.x86_64.rpm | size : 7.3M , sha256 : 
096f97b4c1ed4f2be256bd3a009dc297e3c957071c3bf4ad703a6cf91af0f269 , build time : Thu, 19 Jul 2018 14:33:51 UTC
  
linux-oprofile-4.9.111-3.ph2.x86_64.rpm | size : 44K , sha256 : 
d547978b5744e943f2cd5192e89ddbe350d64c5823542e2cd5faec5ee85c543d , build time : Tue, 17 Jul 2018 14:51:48 UTC
  
linux-secure-lkcm-4.9.111-3.ph2.x86_64.rpm | size : 24K , sha256 : 
7725cf58aad91692f911a54fb839dc8bec923c7f16337408dffeaf7b9e9878a4 , build time : Thu, 19 Jul 2018 14:44:31 UTC
  
linux-aws-4.9.111-3.ph2.x86_64.rpm | size : 17M , sha256 : 
7fcb11eb83a838cf2bea3677fb962571fa82e3092b59fea488d8747d86939106 , build time : Tue, 17 Jul 2018 14:41:44 UTC
  
linux-aws-tools-4.9.111-3.ph2.x86_64.rpm | size : 8.2M , sha256 : 
88389fb4ba1e24423c8f3d4bb91fc145b067cb5c65d83f1950f226ba4f10d02e , build time : Tue, 17 Jul 2018 14:41:44 UTC
  
linux-4.9.111-3.ph2.x86_64.rpm | size : 19M , sha256 : 13ec851b6f33815c753b90bcb54db00034c6f4961e38fc115ad4a1c7561f7349 
, build time : Tue, 17 Jul 2018 16:10:31 UTC
  
linux-aws-sound-4.9.111-3.ph2.x86_64.rpm | size : 260K , sha256 : 
95b0604daee38e1056670bc9195754865aa1fe000cf7819cef6385410c06770c , build time : Tue, 17 Jul 2018 14:41:44 UTC
  
linux-secure-docs-4.9.111-3.ph2.x86_64.rpm | size : 7.3M , sha256 : 
1720f76502c6d93b05abe826f99b9ec0eb14a2baaaadb073c629ae49fa918ac0 , build time : Thu, 19 Jul 2018 14:44:31 UTC
  
linux-aws-drivers-gpu-4.9.111-3.ph2.x86_64.rpm | size : 1.5M , sha256 : 
60dbbb5f9461bdbc05e523e403bc3d1977cca6ba7bcbc1c6deda07a9dd26c80b , build time : Tue, 17 Jul 2018 14:41:44 UTC
  
linux-drivers-gpu-4.9.111-3.ph2.x86_64.rpm | size : 1.5M , sha256 : 
084a55bb6b95dae01f35f9bc789a5dc5ca33fb331e07e42b1b9de828f2716910 , build time : Tue, 17 Jul 2018 14:51:48 UTC
  
linux-secure-devel-4.9.111-3.ph2.x86_64.rpm | size : 11M , sha256 : 
1d654d91674bd38e8fec4f5c11d27f535e674c8459a2e72042a25c5066bc601c , build time : Thu, 19 Jul 2018 14:44:31 UTC
  
linux-aws-docs-4.9.111-3.ph2.x86_64.rpm | size : 7.3M , sha256 : 
ed0b1d4fea63fcbd6f38742f2870953bb599905ff2b059bc8cb549ecadd331cb , build time : Tue, 17 Jul 2018 14:41:44 UTC
  
linux-aws-debuginfo-4.9.111-3.ph2.x86_64.rpm | size : 469M , sha256 : 
feaf9bff4e15b0dd982b6c50d0dd097cb7f5e1a9b072b85a468fa4386980a8b2 , build time : Tue, 17 Jul 2018 14:41:44 UTC
  
linux-esx-devel-4.9.111-2.ph2.x86_64.rpm | size : 11M , sha256 : 
55d649f87248da6cf51df046a83cf67e9ff0f2809653ee0e737224236046b20e , build time : Tue, 17 Jul 2018 14:16:12 UTC
  
linux-esx-docs-4.9.111-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
7909adae296436bacb1fe237011972f3c1df366d6d9b8bd8728b58fd0d4d5180 , build time : Tue, 17 Jul 2018 14:16:12 UTC
  
linux-esx-debuginfo-4.9.111-2.ph2.x86_64.rpm | size : 204M , sha256 : 
b11a96e3059716da9bb21b1f8074a55dbd5b72aaffb1d1d27ae1dd69d37536b7 , build time : Tue, 17 Jul 2018 14:16:12 UTC
  
linux-esx-4.9.111-2.ph2.x86_64.rpm | size : 8.8M , sha256 : 
a85fa5c44886ec8e275d00331dec1306f8f14da056b2c87630f4075fe3bb5432 , build time : Tue, 17 Jul 2018 16:10:50 UTC
  
linux-esx-devel-4.9.111-2.ph2.x86_64.rpm | size : 11M , sha256 : 
55d649f87248da6cf51df046a83cf67e9ff0f2809653ee0e737224236046b20e , build time : Tue, 17 Jul 2018 14:16:12 UTC
  
linux-esx-docs-4.9.111-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
7909adae296436bacb1fe237011972f3c1df366d6d9b8bd8728b58fd0d4d5180 , build time : Tue, 17 Jul 2018 14:16:12 UTC
  
linux-esx-debuginfo-4.9.111-2.ph2.x86_64.rpm | size : 204M , sha256 : 
b11a96e3059716da9bb21b1f8074a55dbd5b72aaffb1d1d27ae1dd69d37536b7 , build time : Tue, 17 Jul 2018 14:16:12 UTC
  
linux-esx-4.9.111-2.ph2.x86_64.rpm | size : 8.8M , sha256 : 
a85fa5c44886ec8e275d00331dec1306f8f14da056b2c87630f4075fe3bb5432 , build time : Tue, 17 Jul 2018 16:10:50 UTC
  
linux-aws-sound-4.9.111-3.ph2.x86_64.rpm | size : 260K , sha256 : 
95b0604daee38e1056670bc9195754865aa1fe000cf7819cef6385410c06770c , build time : Tue, 17 Jul 2018 14:41:44 UTC
  
linux-aws-devel-4.9.111-3.ph2.x86_64.rpm | size : 11M , sha256 : 
e7318b7c6f283d2a4cb26a5f66fdc4ee0faf8f19b53dbd98f23f3e5c256b8da0 , build time : Tue, 17 Jul 2018 14:41:44 UTC
  
linux-aws-drivers-gpu-4.9.111-3.ph2.x86_64.rpm | size : 1.5M , sha256 : 
60dbbb5f9461bdbc05e523e403bc3d1977cca6ba7bcbc1c6deda07a9dd26c80b , build time : Tue, 17 Jul 2018 14:41:44 UTC
  
linux-aws-4.9.111-3.ph2.x86_64.rpm | size : 17M , sha256 : 
7fcb11eb83a838cf2bea3677fb962571fa82e3092b59fea488d8747d86939106 , build time : Tue, 17 Jul 2018 14:41:44 UTC
  
linux-aws-tools-4.9.111-3.ph2.x86_64.rpm | size : 8.2M , sha256 : 
88389fb4ba1e24423c8f3d4bb91fc145b067cb5c65d83f1950f226ba4f10d02e , build time : Tue, 17 Jul 2018 14:41:44 UTC
  
linux-aws-docs-4.9.111-3.ph2.x86_64.rpm | size : 7.3M , sha256 : 
ed0b1d4fea63fcbd6f38742f2870953bb599905ff2b059bc8cb549ecadd331cb , build time : Tue, 17 Jul 2018 14:41:44 UTC
  
linux-aws-debuginfo-4.9.111-3.ph2.x86_64.rpm | size : 469M , sha256 : 
feaf9bff4e15b0dd982b6c50d0dd097cb7f5e1a9b072b85a468fa4386980a8b2 , build time : Tue, 17 Jul 2018 14:41:44 UTC
  
linux-aws-oprofile-4.9.111-3.ph2.x86_64.rpm | size : 32K , sha256 : 
23fa6a9a8104ee4aa5fd1db58a851602870ebb64f486c1db2ab036d117c96a06 , build time : Tue, 17 Jul 2018 14:41:44 UTC
  
linux-secure-docs-4.9.111-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
db9d367af36d75482fad7ae7469ef12fc82e7aeedac220cfd63b22e252a70458 , build time : Tue, 17 Jul 2018 15:14:47 UTC
  
linux-secure-lkcm-4.9.111-2.ph2.x86_64.rpm | size : 24K , sha256 : 
8af8f99b05ed5acdf337c7ef93546c30123ea20dfe7b8544e0adc3f9a4f7ef6b , build time : Tue, 17 Jul 2018 15:14:47 UTC
  
linux-secure-devel-4.9.111-2.ph2.x86_64.rpm | size : 11M , sha256 : 
7a82a5c3cf96a5acb040753de1512c9657a2d693d6d017d4b7b48ad146487189 , build time : Tue, 17 Jul 2018 15:14:47 UTC
  
linux-secure-debuginfo-4.9.111-2.ph2.x86_64.rpm | size : 180M , sha256 : 
ccf4f2ff3ffb5ef7f7f4200ebf10dd7342d639286fcb8ba60ab8c0f550d266d9 , build time : Tue, 17 Jul 2018 15:14:47 UTC
  
linux-secure-4.9.111-2.ph2.x86_64.rpm | size : 21M , sha256 : 
2366dfb44ed25dc4f20b01dd02ea06feee53950163fbda92706973c803e9e490 , build time : Tue, 17 Jul 2018 16:11:10 UTC
  
linux-secure-docs-4.9.111-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
db9d367af36d75482fad7ae7469ef12fc82e7aeedac220cfd63b22e252a70458 , build time : Tue, 17 Jul 2018 15:14:47 UTC
  
linux-secure-lkcm-4.9.111-2.ph2.x86_64.rpm | size : 24K , sha256 : 
8af8f99b05ed5acdf337c7ef93546c30123ea20dfe7b8544e0adc3f9a4f7ef6b , build time : Tue, 17 Jul 2018 15:14:47 UTC
  
linux-secure-devel-4.9.111-2.ph2.x86_64.rpm | size : 11M , sha256 : 
7a82a5c3cf96a5acb040753de1512c9657a2d693d6d017d4b7b48ad146487189 , build time : Tue, 17 Jul 2018 15:14:47 UTC
  
linux-secure-debuginfo-4.9.111-2.ph2.x86_64.rpm | size : 180M , sha256 : 
ccf4f2ff3ffb5ef7f7f4200ebf10dd7342d639286fcb8ba60ab8c0f550d266d9 , build time : Tue, 17 Jul 2018 15:14:47 UTC
  
linux-secure-4.9.111-2.ph2.x86_64.rpm | size : 21M , sha256 : 
2366dfb44ed25dc4f20b01dd02ea06feee53950163fbda92706973c803e9e490 , build time : Tue, 17 Jul 2018 16:11:10 UTC
