



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-4.0-0318
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2023-01-21
  
Affected Release: 4.0

## Details
  
Updates of ['linux', 'krb5', 'linux-aws', 'linux-secure', 'linux-esx', 'linux-rt'] packages of Photon OS have been 
released.
## Affected Packages

### Important
  
krb5 - ['[CVE-2022-42898](https://nvd.nist.gov/vuln/detail/CVE-2022-42898)']

### Moderate
  
linux - ['[CVE-2019-3016](https://nvd.nist.gov/vuln/detail/CVE-2019-3016)']
  
linux-aws - ['[CVE-2020-27152](https://nvd.nist.gov/vuln/detail/CVE-2020-27152)', 
'[CVE-2019-3016](https://nvd.nist.gov/vuln/detail/CVE-2019-3016)', 
'[CVE-2020-25656](https://nvd.nist.gov/vuln/detail/CVE-2020-25656)']
  
linux-secure - ['[CVE-2020-27152](https://nvd.nist.gov/vuln/detail/CVE-2020-27152)', 
'[CVE-2019-3016](https://nvd.nist.gov/vuln/detail/CVE-2019-3016)', 
'[CVE-2020-25656](https://nvd.nist.gov/vuln/detail/CVE-2020-25656)']
  
linux-esx - ['[CVE-2022-42721](https://nvd.nist.gov/vuln/detail/CVE-2022-42721)', 
'[CVE-2019-3016](https://nvd.nist.gov/vuln/detail/CVE-2019-3016)']
  
linux-rt - ['[CVE-2019-3016](https://nvd.nist.gov/vuln/detail/CVE-2019-3016)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-aws', 'linux-secure', 'linux-esx', 'linux-rt'] after updating, a reboot is required 
for taking effect.
## Updated Packages Information
  
linux-5.10.162-1.ph4.x86_64.rpm | size : 31M , sha256 : 7bbaec2d25c4bbda766f6acbd7b55c45baad42e3db92d9fe6d3b9aed0cdb1832
 , build time : Sat, 21 Jan 2023 04:21:03 UTC
  
linux-api-headers-5.10.162-1.ph4.noarch.rpm | size : 1.3M , sha256 : 
bf5d6167e5c5001f7c50d4f4dd3c66688c9dbe5269c0694603cea167c1e7c09f , build time : Sat, 21 Jan 2023 02:54:39 UTC
  
linux-aws-5.10.162-1.ph4.x86_64.rpm | size : 24M , sha256 : 
607c7f04437745e97f75644234761c630bf4188ad72a1dc38015dfbe57cafab0 , build time : Sat, 21 Jan 2023 03:02:01 UTC
  
linux-aws-devel-5.10.162-1.ph4.x86_64.rpm | size : 12M , sha256 : 
ab864b7d87cf757aeb0c1f610ea681d8f41e16a7b0f89076ca610dd6f1504113 , build time : Sat, 21 Jan 2023 03:02:01 UTC
  
linux-aws-docs-5.10.162-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
1f7fd877bced8a45157164381379630f22cc74003024ea48a88a06cddf287e0f , build time : Sat, 21 Jan 2023 03:02:01 UTC
  
linux-aws-drivers-gpu-5.10.162-1.ph4.x86_64.rpm | size : 2.3M , sha256 : 
d1a7e66fee7c1d2ee2f2f499bdf3ed80db150e23683b021993b45e765f4ef0f5 , build time : Sat, 21 Jan 2023 03:02:01 UTC
  
linux-aws-oprofile-5.10.162-1.ph4.x86_64.rpm | size : 44K , sha256 : 
318436718683b803e1e94fa804b4cf50c872f9312484fe94726d371b8ba80168 , build time : Sat, 21 Jan 2023 03:02:01 UTC
  
linux-aws-sound-5.10.162-1.ph4.x86_64.rpm | size : 268K , sha256 : 
c3427ec037ab2caff4ffa28160c1de934ee250d250c7f97f4e7cae92e76fddaf , build time : Sat, 21 Jan 2023 03:02:01 UTC
  
linux-devel-5.10.162-1.ph4.x86_64.rpm | size : 12M , sha256 : 
b91bf3616880b3b6e399e507f0e1ba9baf10edea00e53506716176c3457283ef , build time : Sat, 21 Jan 2023 03:02:04 UTC
  
linux-docs-5.10.162-1.ph4.x86_64.rpm | size : 7.9M , sha256 : 
a1ea051e939ffbcd0067927ac929e40a1e4dc323147132ff44bbf73e37cfc842 , build time : Sat, 21 Jan 2023 03:02:04 UTC
  
linux-drivers-gpu-5.10.162-1.ph4.x86_64.rpm | size : 3.8M , sha256 : 
9e9debff5eaae1800a79a0f656f4efd4821efaab1d29de376ad59aaf53a6bc64 , build time : Sat, 21 Jan 2023 03:02:04 UTC
  
linux-drivers-intel-sgx-5.10.162-1.ph4.x86_64.rpm | size : 60K , sha256 : 
7d3fca6d6e175375b80ad38d73176f21ba5a85c200662fbcc9a553b1e19f3642 , build time : Sat, 21 Jan 2023 03:02:04 UTC
  
linux-drivers-sound-5.10.162-1.ph4.x86_64.rpm | size : 660K , sha256 : 
d808196fc103ff1187b48b6820e551a93c98484dbf8a33e66db64c5c4039be73 , build time : Sat, 21 Jan 2023 03:02:04 UTC
  
linux-esx-5.10.162-1.ph4.x86_64.rpm | size : 14M , sha256 : 
b211ec5c0d126d99d132d1d79c016fef2074736427321e02707d858ea3ee9061 , build time : Sat, 21 Jan 2023 04:19:35 UTC
  
linux-esx-devel-5.10.162-1.ph4.x86_64.rpm | size : 11M , sha256 : 
1890138a5937fd9b824186fbeae90bd4319b40e9f75071c087766946194ed2fb , build time : Sat, 21 Jan 2023 02:56:15 UTC
  
linux-esx-docs-5.10.162-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
c37dc255021e0bdc29cb844d5f853a9d586f70539a7ddb1e893cc69bef11bd52 , build time : Sat, 21 Jan 2023 02:56:15 UTC
  
linux-oprofile-5.10.162-1.ph4.x86_64.rpm | size : 68K , sha256 : 
7941ef8426fc0d750529b5f88ce7e757b5dee7b4959fe3d1a061e0a4c037c31c , build time : Sat, 21 Jan 2023 03:02:04 UTC
  
linux-python3-perf-5.10.162-1.ph4.x86_64.rpm | size : 172K , sha256 : 
ec419e20cd2ad239872915cd7afb6412d208151cf8f1bc895c3f94732e077a19 , build time : Sat, 21 Jan 2023 03:02:04 UTC
  
linux-rt-5.10.162-1.ph4.x86_64.rpm | size : 29M , sha256 : 
24efe89cdf5ebbe24e2db5f34b703131044553b5dfb39788346130bf60e63107 , build time : Sat, 21 Jan 2023 04:19:32 UTC
  
linux-rt-devel-5.10.162-1.ph4.x86_64.rpm | size : 12M , sha256 : 
d070da2990860f683d8659b5ce4b2e2753e53c6867e3eee721e6a34b5183cad2 , build time : Sat, 21 Jan 2023 03:02:47 UTC
  
linux-rt-docs-5.10.162-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
6d780ba2ed76748cc6ee8e6e88ad6112edf942bba4da0559a96d1cac4dd7af2b , build time : Sat, 21 Jan 2023 03:02:47 UTC
  
linux-secure-5.10.162-1.ph4.x86_64.rpm | size : 26M , sha256 : 
c562701275e50a1bcbcb03e95fe605279d77b87a0e1d0f585619abb3fb9939f7 , build time : Sat, 21 Jan 2023 04:22:56 UTC
  
linux-secure-devel-5.10.162-1.ph4.x86_64.rpm | size : 12M , sha256 : 
00ec1fe03f82a44ec198c23cbb337d630a12ed5044e36d02da839ec448742c0e , build time : Sat, 21 Jan 2023 02:56:14 UTC
  
linux-secure-docs-5.10.162-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
97aa0bfd3bd01dfe9d9b9771479409383ed601da2da2b0713e12603332d96db8 , build time : Sat, 21 Jan 2023 02:56:14 UTC
  
linux-tools-5.10.162-1.ph4.x86_64.rpm | size : 1.7M , sha256 : 
265f115cd1e166a7cadc1ac9bf7499f8976dd1c5fd69fd2eab0b07e529f8e01e , build time : Sat, 21 Jan 2023 03:02:04 UTC
  
krb5-1.17-9.ph4.x86_64.rpm | size : 1.2M , sha256 : 31f2512d8c92c59926fca9c5668a86a4a2adf2cf701e5dd8e9d0f3d83af52069 , 
build time : Sat, 21 Jan 2023 02:56:08 UTC
  
krb5-devel-1.17-9.ph4.x86_64.rpm | size : 132K , sha256 : 
c858b33f7119c18d36457d46801b091ac1d77b22d69976e49e12b03f6b9ef078 , build time : Sat, 21 Jan 2023 02:56:08 UTC
  
krb5-lang-1.17-9.ph4.x86_64.rpm | size : 64K , sha256 : 70a6da188a44c85d2240c78eb5aadf13ad274b29ec52f7f2c7c5e133cb5967d6
 , build time : Sat, 21 Jan 2023 02:56:08 UTC
  
linux-aws-5.10.162-1.ph4.x86_64.rpm | size : 24M , sha256 : 
607c7f04437745e97f75644234761c630bf4188ad72a1dc38015dfbe57cafab0 , build time : Sat, 21 Jan 2023 03:02:01 UTC
  
linux-aws-devel-5.10.162-1.ph4.x86_64.rpm | size : 12M , sha256 : 
ab864b7d87cf757aeb0c1f610ea681d8f41e16a7b0f89076ca610dd6f1504113 , build time : Sat, 21 Jan 2023 03:02:01 UTC
  
linux-aws-docs-5.10.162-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
1f7fd877bced8a45157164381379630f22cc74003024ea48a88a06cddf287e0f , build time : Sat, 21 Jan 2023 03:02:01 UTC
  
linux-aws-drivers-gpu-5.10.162-1.ph4.x86_64.rpm | size : 2.3M , sha256 : 
d1a7e66fee7c1d2ee2f2f499bdf3ed80db150e23683b021993b45e765f4ef0f5 , build time : Sat, 21 Jan 2023 03:02:01 UTC
  
linux-aws-oprofile-5.10.162-1.ph4.x86_64.rpm | size : 44K , sha256 : 
318436718683b803e1e94fa804b4cf50c872f9312484fe94726d371b8ba80168 , build time : Sat, 21 Jan 2023 03:02:01 UTC
  
linux-aws-sound-5.10.162-1.ph4.x86_64.rpm | size : 268K , sha256 : 
c3427ec037ab2caff4ffa28160c1de934ee250d250c7f97f4e7cae92e76fddaf , build time : Sat, 21 Jan 2023 03:02:01 UTC
  
linux-aws-5.10.162-1.ph4.x86_64.rpm | size : 24M , sha256 : 
607c7f04437745e97f75644234761c630bf4188ad72a1dc38015dfbe57cafab0 , build time : Sat, 21 Jan 2023 03:02:01 UTC
  
linux-aws-devel-5.10.162-1.ph4.x86_64.rpm | size : 12M , sha256 : 
ab864b7d87cf757aeb0c1f610ea681d8f41e16a7b0f89076ca610dd6f1504113 , build time : Sat, 21 Jan 2023 03:02:01 UTC
  
linux-aws-docs-5.10.162-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
1f7fd877bced8a45157164381379630f22cc74003024ea48a88a06cddf287e0f , build time : Sat, 21 Jan 2023 03:02:01 UTC
  
linux-aws-drivers-gpu-5.10.162-1.ph4.x86_64.rpm | size : 2.3M , sha256 : 
d1a7e66fee7c1d2ee2f2f499bdf3ed80db150e23683b021993b45e765f4ef0f5 , build time : Sat, 21 Jan 2023 03:02:01 UTC
  
linux-aws-oprofile-5.10.162-1.ph4.x86_64.rpm | size : 44K , sha256 : 
318436718683b803e1e94fa804b4cf50c872f9312484fe94726d371b8ba80168 , build time : Sat, 21 Jan 2023 03:02:01 UTC
  
linux-aws-sound-5.10.162-1.ph4.x86_64.rpm | size : 268K , sha256 : 
c3427ec037ab2caff4ffa28160c1de934ee250d250c7f97f4e7cae92e76fddaf , build time : Sat, 21 Jan 2023 03:02:01 UTC
  
linux-aws-5.10.162-1.ph4.x86_64.rpm | size : 24M , sha256 : 
607c7f04437745e97f75644234761c630bf4188ad72a1dc38015dfbe57cafab0 , build time : Sat, 21 Jan 2023 03:02:01 UTC
  
linux-aws-devel-5.10.162-1.ph4.x86_64.rpm | size : 12M , sha256 : 
ab864b7d87cf757aeb0c1f610ea681d8f41e16a7b0f89076ca610dd6f1504113 , build time : Sat, 21 Jan 2023 03:02:01 UTC
  
linux-aws-docs-5.10.162-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
1f7fd877bced8a45157164381379630f22cc74003024ea48a88a06cddf287e0f , build time : Sat, 21 Jan 2023 03:02:01 UTC
  
linux-aws-drivers-gpu-5.10.162-1.ph4.x86_64.rpm | size : 2.3M , sha256 : 
d1a7e66fee7c1d2ee2f2f499bdf3ed80db150e23683b021993b45e765f4ef0f5 , build time : Sat, 21 Jan 2023 03:02:01 UTC
  
linux-aws-oprofile-5.10.162-1.ph4.x86_64.rpm | size : 44K , sha256 : 
318436718683b803e1e94fa804b4cf50c872f9312484fe94726d371b8ba80168 , build time : Sat, 21 Jan 2023 03:02:01 UTC
  
linux-aws-sound-5.10.162-1.ph4.x86_64.rpm | size : 268K , sha256 : 
c3427ec037ab2caff4ffa28160c1de934ee250d250c7f97f4e7cae92e76fddaf , build time : Sat, 21 Jan 2023 03:02:01 UTC
  
linux-secure-5.10.162-1.ph4.x86_64.rpm | size : 26M , sha256 : 
c562701275e50a1bcbcb03e95fe605279d77b87a0e1d0f585619abb3fb9939f7 , build time : Sat, 21 Jan 2023 04:22:56 UTC
  
linux-secure-devel-5.10.162-1.ph4.x86_64.rpm | size : 12M , sha256 : 
00ec1fe03f82a44ec198c23cbb337d630a12ed5044e36d02da839ec448742c0e , build time : Sat, 21 Jan 2023 02:56:14 UTC
  
linux-secure-docs-5.10.162-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
97aa0bfd3bd01dfe9d9b9771479409383ed601da2da2b0713e12603332d96db8 , build time : Sat, 21 Jan 2023 02:56:14 UTC
  
linux-secure-5.10.162-1.ph4.x86_64.rpm | size : 26M , sha256 : 
c562701275e50a1bcbcb03e95fe605279d77b87a0e1d0f585619abb3fb9939f7 , build time : Sat, 21 Jan 2023 04:22:56 UTC
  
linux-secure-devel-5.10.162-1.ph4.x86_64.rpm | size : 12M , sha256 : 
00ec1fe03f82a44ec198c23cbb337d630a12ed5044e36d02da839ec448742c0e , build time : Sat, 21 Jan 2023 02:56:14 UTC
  
linux-secure-docs-5.10.162-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
97aa0bfd3bd01dfe9d9b9771479409383ed601da2da2b0713e12603332d96db8 , build time : Sat, 21 Jan 2023 02:56:14 UTC
  
linux-secure-5.10.162-1.ph4.x86_64.rpm | size : 26M , sha256 : 
c562701275e50a1bcbcb03e95fe605279d77b87a0e1d0f585619abb3fb9939f7 , build time : Sat, 21 Jan 2023 04:22:56 UTC
  
linux-secure-devel-5.10.162-1.ph4.x86_64.rpm | size : 12M , sha256 : 
00ec1fe03f82a44ec198c23cbb337d630a12ed5044e36d02da839ec448742c0e , build time : Sat, 21 Jan 2023 02:56:14 UTC
  
linux-secure-docs-5.10.162-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
97aa0bfd3bd01dfe9d9b9771479409383ed601da2da2b0713e12603332d96db8 , build time : Sat, 21 Jan 2023 02:56:14 UTC
  
linux-esx-5.10.162-1.ph4.x86_64.rpm | size : 14M , sha256 : 
b211ec5c0d126d99d132d1d79c016fef2074736427321e02707d858ea3ee9061 , build time : Sat, 21 Jan 2023 04:19:35 UTC
  
linux-esx-devel-5.10.162-1.ph4.x86_64.rpm | size : 11M , sha256 : 
1890138a5937fd9b824186fbeae90bd4319b40e9f75071c087766946194ed2fb , build time : Sat, 21 Jan 2023 02:56:15 UTC
  
linux-esx-docs-5.10.162-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
c37dc255021e0bdc29cb844d5f853a9d586f70539a7ddb1e893cc69bef11bd52 , build time : Sat, 21 Jan 2023 02:56:15 UTC
  
linux-esx-5.10.162-1.ph4.x86_64.rpm | size : 14M , sha256 : 
b211ec5c0d126d99d132d1d79c016fef2074736427321e02707d858ea3ee9061 , build time : Sat, 21 Jan 2023 04:19:35 UTC
  
linux-esx-devel-5.10.162-1.ph4.x86_64.rpm | size : 11M , sha256 : 
1890138a5937fd9b824186fbeae90bd4319b40e9f75071c087766946194ed2fb , build time : Sat, 21 Jan 2023 02:56:15 UTC
  
linux-esx-docs-5.10.162-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
c37dc255021e0bdc29cb844d5f853a9d586f70539a7ddb1e893cc69bef11bd52 , build time : Sat, 21 Jan 2023 02:56:15 UTC
  
linux-rt-5.10.162-1.ph4.x86_64.rpm | size : 29M , sha256 : 
24efe89cdf5ebbe24e2db5f34b703131044553b5dfb39788346130bf60e63107 , build time : Sat, 21 Jan 2023 04:19:32 UTC
  
linux-rt-devel-5.10.162-1.ph4.x86_64.rpm | size : 12M , sha256 : 
d070da2990860f683d8659b5ce4b2e2753e53c6867e3eee721e6a34b5183cad2 , build time : Sat, 21 Jan 2023 03:02:47 UTC
  
linux-rt-docs-5.10.162-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
6d780ba2ed76748cc6ee8e6e88ad6112edf942bba4da0559a96d1cac4dd7af2b , build time : Sat, 21 Jan 2023 03:02:47 UTC
