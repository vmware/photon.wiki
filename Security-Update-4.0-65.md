



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-0065
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2021-07-21
  
Affected Release: 4.0

## Details
  
Updates of ['linux-secure', 'systemd', 'linux', 'linux-esx', 'linux-rt', 'linux-aws'] packages of Photon OS have been 
released.
## Affected Packages

### Important
  
linux-secure - ['[CVE-2021-33909](https://nvd.nist.gov/vuln/detail/CVE-2021-33909)']
  
linux - ['[CVE-2021-33909](https://nvd.nist.gov/vuln/detail/CVE-2021-33909)']
  
linux-esx - ['[CVE-2021-33909](https://nvd.nist.gov/vuln/detail/CVE-2021-33909)']
  
linux-rt - ['[CVE-2021-33909](https://nvd.nist.gov/vuln/detail/CVE-2021-33909)']
  
linux-aws - ['[CVE-2021-33909](https://nvd.nist.gov/vuln/detail/CVE-2021-33909)']

### Moderate
  
systemd - ['[CVE-2021-33910](https://nvd.nist.gov/vuln/detail/CVE-2021-33910)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-secure', 'systemd', 'linux', 'linux-esx', 'linux-rt', 'linux-aws'] after updating, a reboot 
is required for taking effect.
## Updated Packages Information
  
linux-secure-5.10.46-2.ph4.x86_64.rpm | size : 26M , sha256 : 
daa64ad2f4ff1d24cd9586a4983c4ef49ad793b2b8fd9e9cd7a79dff9617c37e , build time : Wed, 21 Jul 2021 04:36:43 UTC
  
linux-secure-docs-5.10.46-2.ph4.x86_64.rpm | size : 7.8M , sha256 : 
ab640e34d832390d51a60e8236733f4c493f6ba965bb9c80999b9939a1a5df12 , build time : Wed, 21 Jul 2021 02:51:57 UTC
  
linux-secure-devel-5.10.46-2.ph4.x86_64.rpm | size : 12M , sha256 : 
e8b14de309fd56400d6d4e0d5819de8394223c05c249281e1acca67a4b166348 , build time : Wed, 21 Jul 2021 02:51:57 UTC
  
systemd-devel-247.6-2.ph4.aarch64.rpm | size : 44K , sha256 : 
bfbbb65cb80ebae43a9798e4a792091b7f823fc0d345fea5755199bef40bd05c , build time : Wed, 21 Jul 2021 02:54:23 UTC
  
systemd-libs-247.6-2.ph4.x86_64.rpm | size : 1.3M , sha256 : 
938faf11d004ca125546dbe8781273f4ce6964eb3f952f8cbd064c69a576ef3b , build time : Wed, 21 Jul 2021 02:51:58 UTC
  
systemd-pam-247.6-2.ph4.x86_64.rpm | size : 468K , sha256 : 
4e5c934a891d804c6f45fbc4f22a5f0f3b885b618b2e58a1a7cf05554ffb80f6 , build time : Wed, 21 Jul 2021 02:51:58 UTC
  
systemd-rpm-macros-247.6-2.ph4.noarch.rpm | size : 20K , sha256 : 
3b03c0f073add98ce10830420bd082931193f4580dbe01365b72b9f4d100c3db , build time : Wed, 21 Jul 2021 02:54:23 UTC
  
systemd-devel-247.6-2.ph4.aarch64.rpm | size : 44K , sha256 : 
bfbbb65cb80ebae43a9798e4a792091b7f823fc0d345fea5755199bef40bd05c , build time : Wed, 21 Jul 2021 02:54:23 UTC
  
systemd-udev-247.6-2.ph4.aarch64.rpm | size : 1.3M , sha256 : 
18907bee1218c0d4405d1992a8f793adabd5e4802dfdf9acce1d82c6fbe96391 , build time : Wed, 21 Jul 2021 02:54:23 UTC
  
systemd-container-247.6-2.ph4.aarch64.rpm | size : 212K , sha256 : 
a038e74bcb37a6e85481ad13584a70b8413db8085dd7b69fa668be0dfeea4893 , build time : Wed, 21 Jul 2021 02:54:23 UTC
  
systemd-journal-remote-247.6-2.ph4.x86_64.rpm | size : 76K , sha256 : 
4e72689b1b5b163a1a8dbefa3c9f9516d1236d461a7223ad48584faabbe6d958 , build time : Wed, 21 Jul 2021 02:51:58 UTC
  
systemd-lang-247.6-2.ph4.aarch64.rpm | size : 96K , sha256 : 
7f72f96baf72e8db21d776052b6b086968d94c3630aa491dd5cdf09f5d23e6d4 , build time : Wed, 21 Jul 2021 02:54:23 UTC
  
systemd-tests-247.6-2.ph4.aarch64.rpm | size : 6.6M , sha256 : 
5e2e206bbfd71e87827ce9d5f3c1d3fb91146d87a90da3c39fde072206b4b7d3 , build time : Wed, 21 Jul 2021 02:54:23 UTC
  
linux-python3-perf-5.10.46-2.ph4.aarch64.rpm | size : 172K , sha256 : 
35b873b9506d25f3a6b95538b05467f69e8334f4eaa8371f8cb22c8a88528074 , build time : Wed, 21 Jul 2021 02:58:48 UTC
  
linux-docs-5.10.46-2.ph4.x86_64.rpm | size : 7.9M , sha256 : 
d5dd396d04c005567fd48a3cfd50f25504cdd3fedba0a35135b0b036b7f11783 , build time : Wed, 21 Jul 2021 03:01:29 UTC
  
linux-devel-5.10.46-2.ph4.x86_64.rpm | size : 12M , sha256 : 
6a4198c17655946737dcd0e8de549294f0c20bbdbd6e435371bd1d7a93b2e847 , build time : Wed, 21 Jul 2021 03:01:29 UTC
  
linux-drivers-gpu-5.10.46-2.ph4.aarch64.rpm | size : 684K , sha256 : 
f88e2625ee15d0b40b948d6ee3b934b849c733d316bd9f20f2f4900604224e3b , build time : Wed, 21 Jul 2021 02:58:48 UTC
  
linux-drivers-sound-5.10.46-2.ph4.x86_64.rpm | size : 612K , sha256 : 
a5d24039bf952b3c7ea3524789a8e8ded24b6792d83ce60ed62200aa8b2046a7 , build time : Wed, 21 Jul 2021 03:01:29 UTC
  
linux-drivers-intel-sgx-5.10.46-2.ph4.x86_64.rpm | size : 52K , sha256 : 
155e066402a5756935f4cf26c0cb532b24f208414cc96442fec891e01c277434 , build time : Wed, 21 Jul 2021 03:01:29 UTC
  
linux-oprofile-5.10.46-2.ph4.x86_64.rpm | size : 60K , sha256 : 
f32c4190865e25bcaf956119990a78d7b0daa0b7c4b7d963391a4ad49dee5609 , build time : Wed, 21 Jul 2021 03:01:29 UTC
  
linux-tools-5.10.46-2.ph4.x86_64.rpm | size : 1.7M , sha256 : 
736be196d823ca5286b481d7b26617d1dee99a54f305349a356455919a904717 , build time : Wed, 21 Jul 2021 03:01:29 UTC
  
linux-python3-perf-5.10.46-2.ph4.aarch64.rpm | size : 172K , sha256 : 
35b873b9506d25f3a6b95538b05467f69e8334f4eaa8371f8cb22c8a88528074 , build time : Wed, 21 Jul 2021 02:58:48 UTC
  
linux-esx-5.10.46-2.ph4.x86_64.rpm | size : 12M , sha256 : 
5602a6358a11c81149b6d6cddb996a26c2b261426fa49eeb0cf32271ae1a3a4b , build time : Wed, 21 Jul 2021 04:37:17 UTC
  
linux-esx-docs-5.10.46-2.ph4.x86_64.rpm | size : 7.8M , sha256 : 
44ccea89960e4d3f5ae19a862e7875784f3d6e4b3cc4bd906f77663d8fbdc908 , build time : Wed, 21 Jul 2021 02:51:57 UTC
  
linux-esx-devel-5.10.46-2.ph4.x86_64.rpm | size : 11M , sha256 : 
e22225aed4220078ddd6550c14f81e29cb15152955fc70917ccb8a86b1528e11 , build time : Wed, 21 Jul 2021 02:51:57 UTC
  
linux-rt-5.10.46-2.ph4.x86_64.rpm | size : 28M , sha256 : 
fe75afac3d84be440a7617a584f7c2ccdf97d986097da9e6ce5f401f350ba9eb , build time : Wed, 21 Jul 2021 04:36:18 UTC
  
linux-rt-docs-5.10.46-2.ph4.x86_64.rpm | size : 7.8M , sha256 : 
4234e4ba00fc7dd3ecacbd709a0205f9229d6a1e500ef2d17248d0b98ec28b90 , build time : Wed, 21 Jul 2021 03:01:44 UTC
  
linux-rt-devel-5.10.46-2.ph4.x86_64.rpm | size : 12M , sha256 : 
1babe47c8645c1c950cf3fc1a270e8db2c763021f9ee1bf67ae1ac8fbbbe33b1 , build time : Wed, 21 Jul 2021 03:01:44 UTC
  
linux-aws-5.10.46-2.ph4.x86_64.rpm | size : 23M , sha256 : 
3b002b4d63990c30caf08a3ef60ddf8ed13f4969583b6c2960f91e81dfb803b8 , build time : Wed, 21 Jul 2021 03:01:28 UTC
  
linux-aws-docs-5.10.46-2.ph4.x86_64.rpm | size : 7.8M , sha256 : 
7a9705e8a75ca0475e3f11c2a64f3967e1c6e72b738bd736918f384df2ce2cf6 , build time : Wed, 21 Jul 2021 03:01:28 UTC
  
linux-aws-devel-5.10.46-2.ph4.x86_64.rpm | size : 12M , sha256 : 
1ea34bf9027980a2284035bbf7ae9cb8baeaf6f85acd65806f6aba4b8913eddf , build time : Wed, 21 Jul 2021 03:01:28 UTC
  
linux-aws-drivers-gpu-5.10.46-2.ph4.x86_64.rpm | size : 2.2M , sha256 : 
1508ec9085ca4df4ac20784c6614bcb1929c9cad2228ba893b8b6a59bda5eda1 , build time : Wed, 21 Jul 2021 03:01:28 UTC
  
linux-aws-sound-5.10.46-2.ph4.x86_64.rpm | size : 252K , sha256 : 
6a142f1ffa075939134a9b44a1485e27398fb548225493ef7079ec04478e3fe6 , build time : Wed, 21 Jul 2021 03:01:28 UTC
  
linux-aws-oprofile-5.10.46-2.ph4.x86_64.rpm | size : 40K , sha256 : 
60931ee78ac945c70d21de6639353e1f32a9abc1224329cd79663c9490a7c17a , build time : Wed, 21 Jul 2021 03:01:28 UTC
