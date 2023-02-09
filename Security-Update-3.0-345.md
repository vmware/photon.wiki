



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-3.0-0345
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2021-12-20
  
Affected Release: 3.0

## Details
  
Updates of ['linux-rt', 'linux-esx', 'linux', 'linux-secure', 'linux-aws', 'runc'] packages of Photon OS have been 
released.
## Affected Packages

### Important
  
linux-rt - ['[CVE-2020-36385](https://nvd.nist.gov/vuln/detail/CVE-2020-36385)']
  
linux-esx - ['[CVE-2020-36385](https://nvd.nist.gov/vuln/detail/CVE-2020-36385)']
  
linux - ['[CVE-2020-36385](https://nvd.nist.gov/vuln/detail/CVE-2020-36385)']
  
linux-secure - ['[CVE-2020-36385](https://nvd.nist.gov/vuln/detail/CVE-2020-36385)']
  
linux-aws - ['[CVE-2020-36385](https://nvd.nist.gov/vuln/detail/CVE-2020-36385)']

### Moderate
  
runc - ['[CVE-2021-43784](https://nvd.nist.gov/vuln/detail/CVE-2021-43784)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-rt', 'linux-esx', 'linux', 'linux-secure', 'linux-aws'] after updating, a reboot is required 
for taking effect.
## Updated Packages Information
  
linux-rt-4.19.219-3.ph3.x86_64.rpm | size : 22M , sha256 : 
0bac0d2b0d03ffa39b8b689c96ecd6b88e0de0e4a21b5c54e8af4e76bab9d825 , build time : Mon, 20 Dec 2021 03:44:33 UTC
  
linux-rt-devel-4.19.219-3.ph3.x86_64.rpm | size : 13M , sha256 : 
76390386234f0dd65fc84dae7df72982f5cb700eeb302ea66c7d2c36da542fcb , build time : Mon, 20 Dec 2021 02:56:09 UTC
  
linux-rt-docs-4.19.219-3.ph3.x86_64.rpm | size : 8.2M , sha256 : 
522f47aa5d849e979efa901db77976270585e10618ed759ec0f10ffcd1faa044 , build time : Mon, 20 Dec 2021 02:56:09 UTC
  
linux-esx-4.19.219-4.ph3.x86_64.rpm | size : 11M , sha256 : 
88a74abbd30001fdaa895fc782cddb6165449b7f64ecd8402829485cda41029b , build time : Mon, 20 Dec 2021 03:46:51 UTC
  
linux-esx-devel-4.19.219-4.ph3.x86_64.rpm | size : 12M , sha256 : 
466b7985f1c34fe34e1e2929f28ab4b7ae5a903c54917d3c1058210f0540e3ba , build time : Mon, 20 Dec 2021 02:53:38 UTC
  
linux-esx-docs-4.19.219-4.ph3.x86_64.rpm | size : 8.3M , sha256 : 
1dd223f6358c1477ff97d2da5e354b7748c77ce3ed3e97c2a64f414f9d6928d3 , build time : Mon, 20 Dec 2021 02:53:38 UTC
  
linux-esx-hmacgen-4.19.219-4.ph3.x86_64.rpm | size : 44K , sha256 : 
08581532c065cd43f71c7764199c6c1a8b6d519537310a75186b6c96ab2933f9 , build time : Mon, 20 Dec 2021 02:53:38 UTC
  
linux-4.19.219-3.ph3.x86_64.rpm | size : 23M , sha256 : aa729ed394250ff84f654cd4029a594b1ae7ccdc38a3b3aef59adbec93066bc4
 , build time : Mon, 20 Dec 2021 03:45:02 UTC
  
linux-aws-4.19.219-2.ph3.x86_64.rpm | size : 17M , sha256 : 
4afe5da8bc0882aa91e5c9de0fe450af4462efd1d1ca30f3b5dfdb1058243a7b , build time : Mon, 20 Dec 2021 02:56:02 UTC
  
linux-aws-devel-4.19.219-2.ph3.x86_64.rpm | size : 17M , sha256 : 
ccd4f201590982ca404b16c3e200f480ad123513fff2407d274757bf5da03c51 , build time : Mon, 20 Dec 2021 02:56:02 UTC
  
linux-aws-docs-4.19.219-2.ph3.x86_64.rpm | size : 8.2M , sha256 : 
c27f7306cccdc30bcdf9cd1dd1cff7ddc2a7ff49b30aec18bba6d8176a74f111 , build time : Mon, 20 Dec 2021 02:56:02 UTC
  
linux-aws-drivers-gpu-4.19.219-2.ph3.x86_64.rpm | size : 1.5M , sha256 : 
e98b6a700b30cf03ac0c2cf506fd0b8bb3b98b76ebe84d285327976d2db88a50 , build time : Mon, 20 Dec 2021 02:56:02 UTC
  
linux-aws-hmacgen-4.19.219-2.ph3.x86_64.rpm | size : 24K , sha256 : 
0e66c3769ddcc79801d0a02ec37846c34036023b42ba666d193c92632c8a9dc4 , build time : Mon, 20 Dec 2021 02:56:02 UTC
  
linux-aws-oprofile-4.19.219-2.ph3.x86_64.rpm | size : 40K , sha256 : 
7d2f55666e9af4424ed4da699520d9926ed1c50ffb0b2a46d330bd844e155a72 , build time : Mon, 20 Dec 2021 02:56:02 UTC
  
linux-aws-sound-4.19.219-2.ph3.x86_64.rpm | size : 248K , sha256 : 
aa71eea1505b0f9a56cd84c6dc51af26b57cd85c33cb0d44f23d79e002689e73 , build time : Mon, 20 Dec 2021 02:56:02 UTC
  
linux-devel-4.19.219-3.ph3.x86_64.rpm | size : 13M , sha256 : 
4dbbeb3fa4173b0d9e240528b05d45b37536fdb4d391b509d8ef5771ac5dea3a , build time : Mon, 20 Dec 2021 03:00:46 UTC
  
linux-docs-4.19.219-3.ph3.x86_64.rpm | size : 8.3M , sha256 : 
0559806d5004c7dad0065f6927ec21b6699b21fec9f22eec494fb7d19042ae67 , build time : Mon, 20 Dec 2021 03:00:46 UTC
  
linux-drivers-gpu-4.19.219-3.ph3.x86_64.rpm | size : 1.5M , sha256 : 
8be57125e2f7daf0c6f19db49c40698b209ac89d31e1ffff1f6000bd4da9e9a7 , build time : Mon, 20 Dec 2021 03:00:46 UTC
  
linux-drivers-intel-sgx-4.19.219-3.ph3.x86_64.rpm | size : 52K , sha256 : 
a6d16b573ba1325333dfde2e6081090589d664f4f4d96c55a4ee7efbdbb5aae9 , build time : Mon, 20 Dec 2021 03:00:46 UTC
  
linux-drivers-sound-4.19.219-3.ph3.x86_64.rpm | size : 548K , sha256 : 
8546d655c1196aa3180561984bd3e059c9f3eafb00ced13984746075ea098f34 , build time : Mon, 20 Dec 2021 03:00:46 UTC
  
linux-esx-4.19.219-4.ph3.x86_64.rpm | size : 11M , sha256 : 
88a74abbd30001fdaa895fc782cddb6165449b7f64ecd8402829485cda41029b , build time : Mon, 20 Dec 2021 03:46:51 UTC
  
linux-esx-devel-4.19.219-4.ph3.x86_64.rpm | size : 12M , sha256 : 
466b7985f1c34fe34e1e2929f28ab4b7ae5a903c54917d3c1058210f0540e3ba , build time : Mon, 20 Dec 2021 02:53:38 UTC
  
linux-esx-docs-4.19.219-4.ph3.x86_64.rpm | size : 8.3M , sha256 : 
1dd223f6358c1477ff97d2da5e354b7748c77ce3ed3e97c2a64f414f9d6928d3 , build time : Mon, 20 Dec 2021 02:53:38 UTC
  
linux-esx-hmacgen-4.19.219-4.ph3.x86_64.rpm | size : 44K , sha256 : 
08581532c065cd43f71c7764199c6c1a8b6d519537310a75186b6c96ab2933f9 , build time : Mon, 20 Dec 2021 02:53:38 UTC
  
linux-hmacgen-4.19.219-3.ph3.x86_64.rpm | size : 44K , sha256 : 
b790449c1e6cb0bc0703b6cf8448182b4ba642f43b9e940f3c43d6972ca739fd , build time : Mon, 20 Dec 2021 03:00:46 UTC
  
linux-oprofile-4.19.219-3.ph3.x86_64.rpm | size : 60K , sha256 : 
8c0a848c4084e786c3e9142aa38b7f6148462c01b5b1eb568e46c8e21abe9249 , build time : Mon, 20 Dec 2021 03:00:46 UTC
  
linux-python3-perf-4.19.219-3.ph3.x86_64.rpm | size : 164K , sha256 : 
30f026fe5b108dbeee9e0b0a3e7074dc8938ecd7e60952b2dd8a102fd8349e8b , build time : Mon, 20 Dec 2021 03:00:46 UTC
  
linux-rt-4.19.219-3.ph3.x86_64.rpm | size : 22M , sha256 : 
0bac0d2b0d03ffa39b8b689c96ecd6b88e0de0e4a21b5c54e8af4e76bab9d825 , build time : Mon, 20 Dec 2021 03:44:33 UTC
  
linux-rt-devel-4.19.219-3.ph3.x86_64.rpm | size : 13M , sha256 : 
76390386234f0dd65fc84dae7df72982f5cb700eeb302ea66c7d2c36da542fcb , build time : Mon, 20 Dec 2021 02:56:09 UTC
  
linux-rt-docs-4.19.219-3.ph3.x86_64.rpm | size : 8.2M , sha256 : 
522f47aa5d849e979efa901db77976270585e10618ed759ec0f10ffcd1faa044 , build time : Mon, 20 Dec 2021 02:56:09 UTC
  
linux-secure-4.19.219-3.ph3.x86_64.rpm | size : 24M , sha256 : 
2e0358cb9392fa5448645c1e959b19cd237ea4e4ce8a7b81b16109035271d78b , build time : Mon, 20 Dec 2021 03:46:49 UTC
  
linux-secure-devel-4.19.219-3.ph3.x86_64.rpm | size : 13M , sha256 : 
111996af330ba9b387d5f98f94ed2765c8ffc21dee98c234700c0905155410e9 , build time : Mon, 20 Dec 2021 02:54:34 UTC
  
linux-secure-docs-4.19.219-3.ph3.x86_64.rpm | size : 8.2M , sha256 : 
063ae60dac64b8ea2262566fbcdfce12044219e3e372dc26bbb909913458b5a1 , build time : Mon, 20 Dec 2021 02:54:34 UTC
  
linux-secure-hmacgen-4.19.219-3.ph3.x86_64.rpm | size : 32K , sha256 : 
0dad930d7d564c9b6059e219944fdf1305efabd38727042fa7232d5e30d9ee82 , build time : Mon, 20 Dec 2021 02:54:34 UTC
  
linux-secure-lkcm-4.19.219-3.ph3.x86_64.rpm | size : 32K , sha256 : 
c37539ab723d6f0c75728c9a760cb6600aef83dd308f1517b8f98fad466c8930 , build time : Mon, 20 Dec 2021 02:54:34 UTC
  
linux-tools-4.19.219-3.ph3.x86_64.rpm | size : 11M , sha256 : 
28f41b4cedeb9b18e7e9b8a050ea2a7fe9ec2d1a412152250d4a7c4fcfdcca51 , build time : Mon, 20 Dec 2021 03:00:46 UTC
  
linux-secure-4.19.219-3.ph3.x86_64.rpm | size : 24M , sha256 : 
2e0358cb9392fa5448645c1e959b19cd237ea4e4ce8a7b81b16109035271d78b , build time : Mon, 20 Dec 2021 03:46:49 UTC
  
linux-secure-devel-4.19.219-3.ph3.x86_64.rpm | size : 13M , sha256 : 
111996af330ba9b387d5f98f94ed2765c8ffc21dee98c234700c0905155410e9 , build time : Mon, 20 Dec 2021 02:54:34 UTC
  
linux-secure-docs-4.19.219-3.ph3.x86_64.rpm | size : 8.2M , sha256 : 
063ae60dac64b8ea2262566fbcdfce12044219e3e372dc26bbb909913458b5a1 , build time : Mon, 20 Dec 2021 02:54:34 UTC
  
linux-secure-hmacgen-4.19.219-3.ph3.x86_64.rpm | size : 32K , sha256 : 
0dad930d7d564c9b6059e219944fdf1305efabd38727042fa7232d5e30d9ee82 , build time : Mon, 20 Dec 2021 02:54:34 UTC
  
linux-secure-lkcm-4.19.219-3.ph3.x86_64.rpm | size : 32K , sha256 : 
c37539ab723d6f0c75728c9a760cb6600aef83dd308f1517b8f98fad466c8930 , build time : Mon, 20 Dec 2021 02:54:34 UTC
  
linux-aws-4.19.219-2.ph3.x86_64.rpm | size : 17M , sha256 : 
4afe5da8bc0882aa91e5c9de0fe450af4462efd1d1ca30f3b5dfdb1058243a7b , build time : Mon, 20 Dec 2021 02:56:02 UTC
  
linux-aws-devel-4.19.219-2.ph3.x86_64.rpm | size : 17M , sha256 : 
ccd4f201590982ca404b16c3e200f480ad123513fff2407d274757bf5da03c51 , build time : Mon, 20 Dec 2021 02:56:02 UTC
  
linux-aws-docs-4.19.219-2.ph3.x86_64.rpm | size : 8.2M , sha256 : 
c27f7306cccdc30bcdf9cd1dd1cff7ddc2a7ff49b30aec18bba6d8176a74f111 , build time : Mon, 20 Dec 2021 02:56:02 UTC
  
linux-aws-drivers-gpu-4.19.219-2.ph3.x86_64.rpm | size : 1.5M , sha256 : 
e98b6a700b30cf03ac0c2cf506fd0b8bb3b98b76ebe84d285327976d2db88a50 , build time : Mon, 20 Dec 2021 02:56:02 UTC
  
linux-aws-hmacgen-4.19.219-2.ph3.x86_64.rpm | size : 24K , sha256 : 
0e66c3769ddcc79801d0a02ec37846c34036023b42ba666d193c92632c8a9dc4 , build time : Mon, 20 Dec 2021 02:56:02 UTC
  
linux-aws-oprofile-4.19.219-2.ph3.x86_64.rpm | size : 40K , sha256 : 
7d2f55666e9af4424ed4da699520d9926ed1c50ffb0b2a46d330bd844e155a72 , build time : Mon, 20 Dec 2021 02:56:02 UTC
  
linux-aws-sound-4.19.219-2.ph3.x86_64.rpm | size : 248K , sha256 : 
aa71eea1505b0f9a56cd84c6dc51af26b57cd85c33cb0d44f23d79e002689e73 , build time : Mon, 20 Dec 2021 02:56:02 UTC
  
runc-1.0.0.rc93-9.ph3.x86_64.rpm | size : 3.6M , sha256 : 
9c7829070d8167c904e1ec8963aec0a5b4d115ecc6d817a58435bd3290d3ac05 , build time : Mon, 20 Dec 2021 02:18:37 UTC
  
runc-doc-1.0.0.rc93-9.ph3.x86_64.rpm | size : 16K , sha256 : 
0810d4092269e5e220d5be10608fe5715b6d2aa6fc2e91ff5ee65890540a5bb0 , build time : Mon, 20 Dec 2021 02:18:37 UTC
