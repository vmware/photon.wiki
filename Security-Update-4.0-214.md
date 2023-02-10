



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2022-4.0-0214
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2022-07-21
  
Affected Release: 4.0

## Details
  
Updates of ['linux', 'libtiff', 'linux-aws', 'linux-secure', 'lua', 'linux-rt', 'go', 'ImageMagick', 'linux-esx'] 
packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2022-21505](https://nvd.nist.gov/vuln/detail/CVE-2022-21505)']
  
linux-aws - ['[CVE-2022-21505](https://nvd.nist.gov/vuln/detail/CVE-2022-21505)']
  
linux-secure - ['[CVE-2022-21505](https://nvd.nist.gov/vuln/detail/CVE-2022-21505)']
  
lua - ['[CVE-2022-33099](https://nvd.nist.gov/vuln/detail/CVE-2022-33099)']
  
linux-rt - ['[CVE-2022-21505](https://nvd.nist.gov/vuln/detail/CVE-2022-21505)']
  
ImageMagick - ['[CVE-2022-32545](https://nvd.nist.gov/vuln/detail/CVE-2022-32545)', 
'[CVE-2022-32547](https://nvd.nist.gov/vuln/detail/CVE-2022-32547)', 
'[CVE-2022-32546](https://nvd.nist.gov/vuln/detail/CVE-2022-32546)']
  
linux-esx - ['[CVE-2022-21505](https://nvd.nist.gov/vuln/detail/CVE-2022-21505)']

### Moderate
  
libtiff - ['[CVE-2022-2057](https://nvd.nist.gov/vuln/detail/CVE-2022-2057)', 
'[CVE-2022-2056](https://nvd.nist.gov/vuln/detail/CVE-2022-2056)', 
'[CVE-2022-2058](https://nvd.nist.gov/vuln/detail/CVE-2022-2058)']
  
go - ['[CVE-2022-29526](https://nvd.nist.gov/vuln/detail/CVE-2022-29526)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-aws', 'linux-secure', 'linux-rt', 'linux-esx'] after updating, a reboot is required 
for taking effect.
## Updated Packages Information
  
linux-5.10.118-6.ph4.x86_64.rpm | size : 30M , sha256 : 197030c4753dc7c3184f3b5993c68fdedfae9c40b242155b7f5bcf63b97c14e6
 , build time : Thu, 21 Jul 2022 04:51:55 UTC
  
linux-aws-5.10.118-4.ph4.x86_64.rpm | size : 23M , sha256 : 
1b08aa6b6442189f41b4c1c3cb11c81aa6c4360373bab7bca1eec2ad75df80cc , build time : Thu, 21 Jul 2022 03:01:34 UTC
  
linux-aws-devel-5.10.118-4.ph4.x86_64.rpm | size : 12M , sha256 : 
f4300b216cbf16fe086db88a4f70768179ea4222d444bcefc82f6ae78fb7f552 , build time : Thu, 21 Jul 2022 03:01:34 UTC
  
linux-aws-docs-5.10.118-4.ph4.x86_64.rpm | size : 7.8M , sha256 : 
3506fdfb08a3735ab7cdb5d6d237bc6ea15af367af1cbcf8cd7681ed15cf36b5 , build time : Thu, 21 Jul 2022 03:01:34 UTC
  
linux-aws-drivers-gpu-5.10.118-4.ph4.x86_64.rpm | size : 2.2M , sha256 : 
24f6c1e7a1779218ca80a3c5f6b15a6543592d8638e940accf5a44c0aa989c53 , build time : Thu, 21 Jul 2022 03:01:34 UTC
  
linux-aws-oprofile-5.10.118-4.ph4.x86_64.rpm | size : 40K , sha256 : 
e2f54b93c94b20242e45fb92b5f1833bc1931c68964d0e3acbb62da924a2a427 , build time : Thu, 21 Jul 2022 03:01:34 UTC
  
linux-aws-sound-5.10.118-4.ph4.x86_64.rpm | size : 256K , sha256 : 
042c00252e17aa0df6b5dd2a84f63d6a1a8cb117cb1a513fc354cb2d59189911 , build time : Thu, 21 Jul 2022 03:01:34 UTC
  
linux-devel-5.10.118-6.ph4.x86_64.rpm | size : 12M , sha256 : 
f04c8e9b7ee6e9216adaed8bbd5c4c9c05b569a2899984081dc18505f938f6e5 , build time : Thu, 21 Jul 2022 03:01:41 UTC
  
linux-docs-5.10.118-6.ph4.x86_64.rpm | size : 7.9M , sha256 : 
e94457127490d66115c4ec322116909f576577b455c77fbe3bc6f56fd9089bbf , build time : Thu, 21 Jul 2022 03:01:41 UTC
  
linux-drivers-gpu-5.10.118-6.ph4.x86_64.rpm | size : 3.6M , sha256 : 
e7872fcc42bb4ab6bcef0a3d38702c3a94aff4e5cb4577779472753fc353a79c , build time : Thu, 21 Jul 2022 03:01:41 UTC
  
linux-drivers-intel-sgx-5.10.118-6.ph4.x86_64.rpm | size : 56K , sha256 : 
57b8461a29f00bb19cb5ec1a4ace94e7b6ad6581d65b703ca8c5b1b3b2eb4d8c , build time : Thu, 21 Jul 2022 03:01:41 UTC
  
linux-drivers-sound-5.10.118-6.ph4.x86_64.rpm | size : 632K , sha256 : 
6cf1b371d0ac70c7fa360a7e7e0c6ecf0a89e97b956250117322d85515d38579 , build time : Thu, 21 Jul 2022 03:01:41 UTC
  
linux-esx-5.10.118-5.ph4.x86_64.rpm | size : 13M , sha256 : 
f07a66a2b8297059c139acd80980766a3187bda62b7d20da6e3b7a6a2f29d600 , build time : Thu, 21 Jul 2022 04:52:27 UTC
  
linux-esx-devel-5.10.118-5.ph4.x86_64.rpm | size : 11M , sha256 : 
a3d479fc9e7a19d49bbbea48328217a7edc087f62e29cd933fb68f7ef39a8e04 , build time : Thu, 21 Jul 2022 02:59:10 UTC
  
linux-esx-docs-5.10.118-5.ph4.x86_64.rpm | size : 7.8M , sha256 : 
f934b7eee3149735458fe3e5ddc3e01a411f2cdddf9094807023f0d08e57f0e9 , build time : Thu, 21 Jul 2022 02:59:10 UTC
  
linux-oprofile-5.10.118-6.ph4.x86_64.rpm | size : 64K , sha256 : 
99c1e6739ed7ceaf386aa023ba19c1af0fb52d377cfcb4c5d24cabcedacd4068 , build time : Thu, 21 Jul 2022 03:01:41 UTC
  
linux-python3-perf-5.10.118-6.ph4.x86_64.rpm | size : 172K , sha256 : 
b58cc89e4957a512ee6fa587f3e4ed452632faf1b3709a142e0d0dbc9a57089a , build time : Thu, 21 Jul 2022 03:01:41 UTC
  
linux-rt-5.10.118-6.ph4.x86_64.rpm | size : 28M , sha256 : 
ab835665e89d46dc01ad68e88700db9ba466b261c3bdb7d88206b626fba98a5e , build time : Thu, 21 Jul 2022 04:54:49 UTC
  
linux-rt-devel-5.10.118-6.ph4.x86_64.rpm | size : 12M , sha256 : 
0c22fc689e45e6bd7ab38c033f6d3e60e0a5baf25e0a8c21461c8d03b3556038 , build time : Thu, 21 Jul 2022 03:02:16 UTC
  
linux-rt-docs-5.10.118-6.ph4.x86_64.rpm | size : 7.8M , sha256 : 
873a149adf6ca1936096f017c82ef35ef047fab3e8ac371baa4b67e46566f5e6 , build time : Thu, 21 Jul 2022 03:02:16 UTC
  
linux-secure-5.10.118-5.ph4.x86_64.rpm | size : 26M , sha256 : 
21dacabd9ac5c8c92d5fe36265ed73582091f1715a69dab2990a3e4869d3210f , build time : Thu, 21 Jul 2022 04:52:29 UTC
  
linux-secure-devel-5.10.118-5.ph4.x86_64.rpm | size : 12M , sha256 : 
84585625e29f4834cafe515dafd0682141c0b1b9d01cc93fcb09451f1a5a4708 , build time : Thu, 21 Jul 2022 02:59:09 UTC
  
linux-secure-docs-5.10.118-5.ph4.x86_64.rpm | size : 7.8M , sha256 : 
6c8a01b2f65d52c05be4d3b79a89b6e5fe9c6d2e393511bc6445af7d676e61a9 , build time : Thu, 21 Jul 2022 02:59:09 UTC
  
linux-tools-5.10.118-6.ph4.x86_64.rpm | size : 1.7M , sha256 : 
5497e391d0bf22e750b8e3f6d49fffab976b6525add4fcb29d00a8c9ce327891 , build time : Thu, 21 Jul 2022 03:01:41 UTC
  
libtiff-4.4.0-3.ph4.x86_64.rpm | size : 420K , sha256 : bc8531757147c9b5800c0751d1291604aff4c58124e7899e84e05fa3a26b4586
 , build time : Thu, 21 Jul 2022 02:58:59 UTC
  
libtiff-devel-4.4.0-3.ph4.x86_64.rpm | size : 516K , sha256 : 
03d1a787a175d7053c98e5cdb8210cd5046d8d7cc5097b9f09e8d2692648559f , build time : Thu, 21 Jul 2022 02:58:59 UTC
  
libtiff-4.4.0-3.ph4.x86_64.rpm | size : 420K , sha256 : bc8531757147c9b5800c0751d1291604aff4c58124e7899e84e05fa3a26b4586
 , build time : Thu, 21 Jul 2022 02:58:59 UTC
  
libtiff-devel-4.4.0-3.ph4.x86_64.rpm | size : 516K , sha256 : 
03d1a787a175d7053c98e5cdb8210cd5046d8d7cc5097b9f09e8d2692648559f , build time : Thu, 21 Jul 2022 02:58:59 UTC
  
libtiff-4.4.0-3.ph4.x86_64.rpm | size : 420K , sha256 : bc8531757147c9b5800c0751d1291604aff4c58124e7899e84e05fa3a26b4586
 , build time : Thu, 21 Jul 2022 02:58:59 UTC
  
libtiff-devel-4.4.0-3.ph4.x86_64.rpm | size : 516K , sha256 : 
03d1a787a175d7053c98e5cdb8210cd5046d8d7cc5097b9f09e8d2692648559f , build time : Thu, 21 Jul 2022 02:58:59 UTC
  
linux-aws-5.10.118-4.ph4.x86_64.rpm | size : 23M , sha256 : 
1b08aa6b6442189f41b4c1c3cb11c81aa6c4360373bab7bca1eec2ad75df80cc , build time : Thu, 21 Jul 2022 03:01:34 UTC
  
linux-aws-devel-5.10.118-4.ph4.x86_64.rpm | size : 12M , sha256 : 
f4300b216cbf16fe086db88a4f70768179ea4222d444bcefc82f6ae78fb7f552 , build time : Thu, 21 Jul 2022 03:01:34 UTC
  
linux-aws-docs-5.10.118-4.ph4.x86_64.rpm | size : 7.8M , sha256 : 
3506fdfb08a3735ab7cdb5d6d237bc6ea15af367af1cbcf8cd7681ed15cf36b5 , build time : Thu, 21 Jul 2022 03:01:34 UTC
  
linux-aws-drivers-gpu-5.10.118-4.ph4.x86_64.rpm | size : 2.2M , sha256 : 
24f6c1e7a1779218ca80a3c5f6b15a6543592d8638e940accf5a44c0aa989c53 , build time : Thu, 21 Jul 2022 03:01:34 UTC
  
linux-aws-oprofile-5.10.118-4.ph4.x86_64.rpm | size : 40K , sha256 : 
e2f54b93c94b20242e45fb92b5f1833bc1931c68964d0e3acbb62da924a2a427 , build time : Thu, 21 Jul 2022 03:01:34 UTC
  
linux-aws-sound-5.10.118-4.ph4.x86_64.rpm | size : 256K , sha256 : 
042c00252e17aa0df6b5dd2a84f63d6a1a8cb117cb1a513fc354cb2d59189911 , build time : Thu, 21 Jul 2022 03:01:34 UTC
  
linux-secure-5.10.118-5.ph4.x86_64.rpm | size : 26M , sha256 : 
21dacabd9ac5c8c92d5fe36265ed73582091f1715a69dab2990a3e4869d3210f , build time : Thu, 21 Jul 2022 04:52:29 UTC
  
linux-secure-devel-5.10.118-5.ph4.x86_64.rpm | size : 12M , sha256 : 
84585625e29f4834cafe515dafd0682141c0b1b9d01cc93fcb09451f1a5a4708 , build time : Thu, 21 Jul 2022 02:59:09 UTC
  
linux-secure-docs-5.10.118-5.ph4.x86_64.rpm | size : 7.8M , sha256 : 
6c8a01b2f65d52c05be4d3b79a89b6e5fe9c6d2e393511bc6445af7d676e61a9 , build time : Thu, 21 Jul 2022 02:59:09 UTC
  
lua-5.4.4-3.ph4.x86_64.rpm | size : 200K , sha256 : 6f09e65a8ef355f864ddb3ecbddf6b2b27d45c4187c4b0a28cb9f51c330f8b54 , 
build time : Thu, 21 Jul 2022 02:58:52 UTC
  
lua-devel-5.4.4-3.ph4.x86_64.rpm | size : 24K , sha256 : 
29c77e67cbd6c69b2ce1127f319b80b52ebd7bce2245a904f1fc21a377a2d4ab , build time : Thu, 21 Jul 2022 02:58:52 UTC
  
linux-rt-5.10.118-6.ph4.x86_64.rpm | size : 28M , sha256 : 
ab835665e89d46dc01ad68e88700db9ba466b261c3bdb7d88206b626fba98a5e , build time : Thu, 21 Jul 2022 04:54:49 UTC
  
linux-rt-devel-5.10.118-6.ph4.x86_64.rpm | size : 12M , sha256 : 
0c22fc689e45e6bd7ab38c033f6d3e60e0a5baf25e0a8c21461c8d03b3556038 , build time : Thu, 21 Jul 2022 03:02:16 UTC
  
linux-rt-docs-5.10.118-6.ph4.x86_64.rpm | size : 7.8M , sha256 : 
873a149adf6ca1936096f017c82ef35ef047fab3e8ac371baa4b67e46566f5e6 , build time : Thu, 21 Jul 2022 03:02:16 UTC
  
go-1.18.1-2.ph4.x86_64.rpm | size : 112M , sha256 : 0802f9088c37e116d14b3ad8bb14c1022b51b367de564b54d7734d46a545b0e6 , 
build time : Thu, 21 Jul 2022 02:58:58 UTC
  
go-md2man-2.0.0-11.ph4.x86_64.rpm | size : 708K , sha256 : 
c4f5ebc2f302ca6ab0c5f082e73969cb982193e2e6d94ba8ca8daf0d46a5e2df , build time : Thu, 21 Jul 2022 03:39:21 UTC
  
ImageMagick-7.1.0.19-3.ph4.x86_64.rpm | size : 100K , sha256 : 
ce021db651ebc44ec82de7a0301702f3615db8761a98e4d82b3132f43b7e8a87 , build time : Thu, 21 Jul 2022 02:58:52 UTC
  
ImageMagick-c++-7.1.0.19-3.ph4.x86_64.rpm | size : 208K , sha256 : 
49271f4c8ed82f8b0ee49f528adb8bddaa704d13c9eedc71ab2ffc1c4c7ef477 , build time : Thu, 21 Jul 2022 02:58:52 UTC
  
ImageMagick-c++-devel-7.1.0.19-3.ph4.x86_64.rpm | size : 92K , sha256 : 
fa09ec6eb2ed6b3cd6addc58e1bd2ec1d66b9702c721f67650fd43e493e25aa2 , build time : Thu, 21 Jul 2022 02:58:52 UTC
  
ImageMagick-devel-7.1.0.19-3.ph4.x86_64.rpm | size : 88K , sha256 : 
b17b98e7e99cc34b2cd67fce5b8aa145d3c51b9eddf0232dfe9560a3b5f53a55 , build time : Thu, 21 Jul 2022 02:58:52 UTC
  
ImageMagick-doc-7.1.0.19-3.ph4.x86_64.rpm | size : 5.6M , sha256 : 
c41f83b466ba09c15c6ed9c397e41defc75d2629994ca843cc88a2bbb8ac825e , build time : Thu, 21 Jul 2022 02:58:52 UTC
  
ImageMagick-libs-7.1.0.19-3.ph4.x86_64.rpm | size : 1.7M , sha256 : 
614ea05f4bd4bce39079be0dd16edad1ae3e90b60391c2dda22af70debb79043 , build time : Thu, 21 Jul 2022 02:58:52 UTC
  
ImageMagick-7.1.0.19-3.ph4.x86_64.rpm | size : 100K , sha256 : 
ce021db651ebc44ec82de7a0301702f3615db8761a98e4d82b3132f43b7e8a87 , build time : Thu, 21 Jul 2022 02:58:52 UTC
  
ImageMagick-c++-7.1.0.19-3.ph4.x86_64.rpm | size : 208K , sha256 : 
49271f4c8ed82f8b0ee49f528adb8bddaa704d13c9eedc71ab2ffc1c4c7ef477 , build time : Thu, 21 Jul 2022 02:58:52 UTC
  
ImageMagick-c++-devel-7.1.0.19-3.ph4.x86_64.rpm | size : 92K , sha256 : 
fa09ec6eb2ed6b3cd6addc58e1bd2ec1d66b9702c721f67650fd43e493e25aa2 , build time : Thu, 21 Jul 2022 02:58:52 UTC
  
ImageMagick-devel-7.1.0.19-3.ph4.x86_64.rpm | size : 88K , sha256 : 
b17b98e7e99cc34b2cd67fce5b8aa145d3c51b9eddf0232dfe9560a3b5f53a55 , build time : Thu, 21 Jul 2022 02:58:52 UTC
  
ImageMagick-doc-7.1.0.19-3.ph4.x86_64.rpm | size : 5.6M , sha256 : 
c41f83b466ba09c15c6ed9c397e41defc75d2629994ca843cc88a2bbb8ac825e , build time : Thu, 21 Jul 2022 02:58:52 UTC
  
ImageMagick-libs-7.1.0.19-3.ph4.x86_64.rpm | size : 1.7M , sha256 : 
614ea05f4bd4bce39079be0dd16edad1ae3e90b60391c2dda22af70debb79043 , build time : Thu, 21 Jul 2022 02:58:52 UTC
  
ImageMagick-7.1.0.19-3.ph4.x86_64.rpm | size : 100K , sha256 : 
ce021db651ebc44ec82de7a0301702f3615db8761a98e4d82b3132f43b7e8a87 , build time : Thu, 21 Jul 2022 02:58:52 UTC
  
ImageMagick-c++-7.1.0.19-3.ph4.x86_64.rpm | size : 208K , sha256 : 
49271f4c8ed82f8b0ee49f528adb8bddaa704d13c9eedc71ab2ffc1c4c7ef477 , build time : Thu, 21 Jul 2022 02:58:52 UTC
  
ImageMagick-c++-devel-7.1.0.19-3.ph4.x86_64.rpm | size : 92K , sha256 : 
fa09ec6eb2ed6b3cd6addc58e1bd2ec1d66b9702c721f67650fd43e493e25aa2 , build time : Thu, 21 Jul 2022 02:58:52 UTC
  
ImageMagick-devel-7.1.0.19-3.ph4.x86_64.rpm | size : 88K , sha256 : 
b17b98e7e99cc34b2cd67fce5b8aa145d3c51b9eddf0232dfe9560a3b5f53a55 , build time : Thu, 21 Jul 2022 02:58:52 UTC
  
ImageMagick-doc-7.1.0.19-3.ph4.x86_64.rpm | size : 5.6M , sha256 : 
c41f83b466ba09c15c6ed9c397e41defc75d2629994ca843cc88a2bbb8ac825e , build time : Thu, 21 Jul 2022 02:58:52 UTC
  
ImageMagick-libs-7.1.0.19-3.ph4.x86_64.rpm | size : 1.7M , sha256 : 
614ea05f4bd4bce39079be0dd16edad1ae3e90b60391c2dda22af70debb79043 , build time : Thu, 21 Jul 2022 02:58:52 UTC
  
linux-esx-5.10.118-5.ph4.x86_64.rpm | size : 13M , sha256 : 
f07a66a2b8297059c139acd80980766a3187bda62b7d20da6e3b7a6a2f29d600 , build time : Thu, 21 Jul 2022 04:52:27 UTC
  
linux-esx-devel-5.10.118-5.ph4.x86_64.rpm | size : 11M , sha256 : 
a3d479fc9e7a19d49bbbea48328217a7edc087f62e29cd933fb68f7ef39a8e04 , build time : Thu, 21 Jul 2022 02:59:10 UTC
  
linux-esx-docs-5.10.118-5.ph4.x86_64.rpm | size : 7.8M , sha256 : 
f934b7eee3149735458fe3e5ddc3e01a411f2cdddf9094807023f0d08e57f0e9 , build time : Thu, 21 Jul 2022 02:59:10 UTC
