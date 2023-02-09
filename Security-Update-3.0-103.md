



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2020-3.0-0103
  
Type            : Security
  
Severity        : ['Important', 'Moderate', 'Low']
  
Issue date      : 2020-06-12
  
Affected Release: 3.0

## Details
  
Updates of ['elasticsearch', 'kibana', 'gnutls', 'linux-esx', 'glib-networking', 'linux', 'openssh', 'linux-secure', 
'systemd', 'glibc', 'linux-aws'] packages of Photon OS have been released.
## Affected Packages

### Important
  
elasticsearch - ['[CVE-2020-7014](https://nvd.nist.gov/vuln/detail/CVE-2020-7014)']
  
kibana - ['[CVE-2020-7012](https://nvd.nist.gov/vuln/detail/CVE-2020-7012)', 
'[CVE-2020-7013](https://nvd.nist.gov/vuln/detail/CVE-2020-7013)']
  
gnutls - ['[CVE-2020-13777](https://nvd.nist.gov/vuln/detail/CVE-2020-13777)']
  
openssh - ['[CVE-2020-12062](https://nvd.nist.gov/vuln/detail/CVE-2020-12062)']

### Moderate
  
linux-esx - ['[CVE-2020-12768](https://nvd.nist.gov/vuln/detail/CVE-2020-12768)']
  
glib-networking - ['[CVE-2020-13645](https://nvd.nist.gov/vuln/detail/CVE-2020-13645)']
  
linux - ['[CVE-2020-12768](https://nvd.nist.gov/vuln/detail/CVE-2020-12768)']
  
linux-secure - ['[CVE-2020-12768](https://nvd.nist.gov/vuln/detail/CVE-2020-12768)']
  
systemd - ['[CVE-2020-13776](https://nvd.nist.gov/vuln/detail/CVE-2020-13776)']
  
linux-aws - ['[CVE-2020-12768](https://nvd.nist.gov/vuln/detail/CVE-2020-12768)']

### Low
  
glibc - ['[CVE-2019-19126](https://nvd.nist.gov/vuln/detail/CVE-2019-19126)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-esx', 'linux', 'linux-secure', 'systemd', 'glibc', 'linux-aws'] after updating, a reboot is 
required for taking effect.
## Updated Packages Information
  
elasticsearch-6.8.9-1.ph3.x86_64.rpm | size : 66M , sha256 : 
5bed54e9bfd24dfea056ee7899b7336b95c62f7838a02c6987ae9b299f6f9710 , build time : Thu, 11 Jun 2020 02:26:36 UTC
  
kibana-6.8.9-1.ph3.x86_64.rpm | size : 70M , sha256 : e00db649f18af6aab372094253252718ac5bb9137e3dd1d7ca78a149a8c0ff6d ,
 build time : Thu, 11 Jun 2020 03:09:20 UTC
  
kibana-6.8.9-1.ph3.x86_64.rpm | size : 70M , sha256 : e00db649f18af6aab372094253252718ac5bb9137e3dd1d7ca78a149a8c0ff6d ,
 build time : Thu, 11 Jun 2020 03:09:20 UTC
  
gnutls-3.6.14-1.ph3.x86_64.rpm | size : 1.6M , sha256 : b95dca0ade02466f8f92a826c975ee4e690a1cefdef857b8102ef781be4a6c81
 , build time : Thu, 11 Jun 2020 02:31:50 UTC
  
gnutls-devel-3.6.14-1.ph3.x86_64.rpm | size : 1.2M , sha256 : 
70674a82f9c816442dc1f7752538d7da476fab723e9062c4ce4188737054265e , build time : Thu, 11 Jun 2020 02:31:50 UTC
  
linux-esx-4.19.126-1.ph3.x86_64.rpm | size : 10M , sha256 : 
41e7472842c1f29a8e45859d4d2f5a13bda44f38a96d54eef3dbec32a590c969 , build time : Thu, 11 Jun 2020 03:53:38 UTC
  
linux-esx-devel-4.19.126-1.ph3.x86_64.rpm | size : 12M , sha256 : 
2edf45d8f9e9efbfee2d372a0a29f10aa21281b8f3fa2cee50a38349a71280be , build time : Thu, 11 Jun 2020 02:51:33 UTC
  
linux-esx-docs-4.19.126-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
e4fbb4de5ba3cee041fff77edbbcdd753ac5aae9c85ee4a65047e76c91cb4a39 , build time : Thu, 11 Jun 2020 02:51:33 UTC
  
linux-esx-hmacgen-4.19.126-1.ph3.x86_64.rpm | size : 32K , sha256 : 
034ef30550026cef1a5b2030ed56a81592f023ebbc9c47fc51a008b5ed7db999 , build time : Thu, 11 Jun 2020 02:51:33 UTC
  
glib-networking-2.59.1-3.ph3.x86_64.rpm | size : 56K , sha256 : 
a091e94c41c4b249e3959a9dc31ae74d3282b500974adf6257f49a5f7780ed54 , build time : Thu, 11 Jun 2020 02:34:07 UTC
  
glib-networking-lang-2.59.1-3.ph3.x86_64.rpm | size : 84K , sha256 : 
118c3398cdea37fd9d2165dcb9366bd0d5f36d4514b7c40d56c3200c13eb8732 , build time : Thu, 11 Jun 2020 02:34:07 UTC
  
linux-4.19.126-1.ph3.x86_64.rpm | size : 22M , sha256 : d259091481df5b73d7f308f8622346afeb899be38961b971a583ce18343b9174
 , build time : Thu, 11 Jun 2020 03:52:20 UTC
  
linux-api-headers-4.19.126-1.ph3.noarch.rpm | size : 1.4M , sha256 : 
1d7377090ce1f10d6373308dd951316e337e8364afd66309690ce623d7442d54 , build time : Thu, 11 Jun 2020 02:17:04 UTC
  
linux-aws-4.19.126-1.ph3.x86_64.rpm | size : 17M , sha256 : 
c7653dd4cf0b7ca4ace9b90b95773471004d15b41abfce947c8b282c365f6e91 , build time : Thu, 11 Jun 2020 02:53:08 UTC
  
linux-aws-devel-4.19.126-1.ph3.x86_64.rpm | size : 16M , sha256 : 
90de573d61effe49731cb9f75fd54668dfc63bd79543ca0ecc4bd4c3566d768d , build time : Thu, 11 Jun 2020 02:53:08 UTC
  
linux-aws-docs-4.19.126-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
399085eefb424ddf04877b1f3adbf1110c5231cae85bbc5a622b5a47a3674069 , build time : Thu, 11 Jun 2020 02:53:08 UTC
  
linux-aws-drivers-gpu-4.19.126-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
1a646709fe800efba4ac52623deaa615a4bf7f3c3ed8e326f1b94146262f25da , build time : Thu, 11 Jun 2020 02:53:08 UTC
  
linux-aws-hmacgen-4.19.126-1.ph3.x86_64.rpm | size : 20K , sha256 : 
e788b39d52597690e64d8c74a7a95e6b772c95e5f9c852a8839df99a869db625 , build time : Thu, 11 Jun 2020 02:53:08 UTC
  
linux-aws-oprofile-4.19.126-1.ph3.x86_64.rpm | size : 36K , sha256 : 
3b63876a3057ea0915d1d06e6660462c543339ef0751d4d1c3fb019cc34b54e5 , build time : Thu, 11 Jun 2020 02:53:08 UTC
  
linux-aws-sound-4.19.126-1.ph3.x86_64.rpm | size : 244K , sha256 : 
7952d06af49159b9be185b5bbda5b086ce8eb2c62a9634a7218c37242165891a , build time : Thu, 11 Jun 2020 02:53:08 UTC
  
linux-devel-4.19.126-1.ph3.x86_64.rpm | size : 13M , sha256 : 
853029c404fa1e442366703e83d63cdb6715980672f4ca027227861886636631 , build time : Thu, 11 Jun 2020 02:55:02 UTC
  
linux-docs-4.19.126-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
b5ea75a127d1dc5a953ddee8fe84d5b319b668cb68f4b522af0db1f1ad199013 , build time : Thu, 11 Jun 2020 02:55:02 UTC
  
linux-drivers-gpu-4.19.126-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
78a00d2f7340630db3e18e6de7f11e17d6f249d8ef5368cbb7e48975bf97077d , build time : Thu, 11 Jun 2020 02:55:02 UTC
  
linux-drivers-sound-4.19.126-1.ph3.x86_64.rpm | size : 536K , sha256 : 
bfee609c807d4704728df6e964a7cf3de5b2b44a185ede9622b50904d71dddb2 , build time : Thu, 11 Jun 2020 02:55:02 UTC
  
linux-esx-4.19.126-1.ph3.x86_64.rpm | size : 10M , sha256 : 
41e7472842c1f29a8e45859d4d2f5a13bda44f38a96d54eef3dbec32a590c969 , build time : Thu, 11 Jun 2020 03:53:38 UTC
  
linux-esx-devel-4.19.126-1.ph3.x86_64.rpm | size : 12M , sha256 : 
2edf45d8f9e9efbfee2d372a0a29f10aa21281b8f3fa2cee50a38349a71280be , build time : Thu, 11 Jun 2020 02:51:33 UTC
  
linux-esx-docs-4.19.126-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
e4fbb4de5ba3cee041fff77edbbcdd753ac5aae9c85ee4a65047e76c91cb4a39 , build time : Thu, 11 Jun 2020 02:51:33 UTC
  
linux-esx-hmacgen-4.19.126-1.ph3.x86_64.rpm | size : 32K , sha256 : 
034ef30550026cef1a5b2030ed56a81592f023ebbc9c47fc51a008b5ed7db999 , build time : Thu, 11 Jun 2020 02:51:33 UTC
  
linux-hmacgen-4.19.126-1.ph3.x86_64.rpm | size : 36K , sha256 : 
14886df7150a249f19a53d99dcfa10057bf03e522daa8adba71e8728233384e9 , build time : Thu, 11 Jun 2020 02:55:02 UTC
  
linux-oprofile-4.19.126-1.ph3.x86_64.rpm | size : 52K , sha256 : 
4656b458023b937a031b4d7cf109c93c63668b3e3f086d5180a58a04d592fa5e , build time : Thu, 11 Jun 2020 02:55:02 UTC
  
linux-python3-perf-4.19.126-1.ph3.x86_64.rpm | size : 156K , sha256 : 
b61c4bfa2ea3a869cc994cb4f4eed13b56bacd2f00d98bc8b2b15939e9060faf , build time : Thu, 11 Jun 2020 02:55:02 UTC
  
linux-secure-4.19.126-1.ph3.x86_64.rpm | size : 23M , sha256 : 
1dffb6565b2654b697b6255cc734d9f9c415cca67c08a0278affd4bb1b077099 , build time : Thu, 11 Jun 2020 03:52:49 UTC
  
linux-secure-devel-4.19.126-1.ph3.x86_64.rpm | size : 13M , sha256 : 
321aeaa6e10ee8f2fcdf9f830a5bbdff3121920ef6d1fc157eda252a338d68bd , build time : Thu, 11 Jun 2020 02:50:50 UTC
  
linux-secure-docs-4.19.126-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
4841a1cd24f6cdb12e23bf9eb4174f8b8cd89a8c1d48f0d69ab4dd7b82d11794 , build time : Thu, 11 Jun 2020 02:50:50 UTC
  
linux-secure-hmacgen-4.19.126-1.ph3.x86_64.rpm | size : 28K , sha256 : 
bac35173e6152fdb317cb9b5a6ef601beab8ba85b0ede055ab6c9b5d0e2e86ae , build time : Thu, 11 Jun 2020 02:50:50 UTC
  
linux-secure-lkcm-4.19.126-1.ph3.x86_64.rpm | size : 28K , sha256 : 
8522248525e8449ea52fd08b9ca1263c301ab9965c17422b57256b47185462ad , build time : Thu, 11 Jun 2020 02:50:50 UTC
  
linux-tools-4.19.126-1.ph3.x86_64.rpm | size : 9.8M , sha256 : 
db1dccae82c9849d43a55a80ccbaba735545d0736f084b87729b459ee23b3893 , build time : Thu, 11 Jun 2020 02:55:02 UTC
  
openssh-7.8p1-8.ph3.x86_64.rpm | size : 12K , sha256 : b40f38bf1d325f471d563f97b758a8cb5d6b580397ff1c978b9e8ab777f9805b 
, build time : Thu, 11 Jun 2020 02:32:05 UTC
  
openssh-clients-7.8p1-8.ph3.x86_64.rpm | size : 1.5M , sha256 : 
8a65d9e227b941103b5e339a09e3a9080997421e98991e5d3588ed388fd41048 , build time : Thu, 11 Jun 2020 02:32:05 UTC
  
openssh-server-7.8p1-8.ph3.x86_64.rpm | size : 452K , sha256 : 
c22ce083fe9fa28f8a7fe7c15468fd3f1432713d4138182ad21d6d0699571406 , build time : Thu, 11 Jun 2020 02:32:05 UTC
  
linux-secure-4.19.126-1.ph3.x86_64.rpm | size : 23M , sha256 : 
1dffb6565b2654b697b6255cc734d9f9c415cca67c08a0278affd4bb1b077099 , build time : Thu, 11 Jun 2020 03:52:49 UTC
  
linux-secure-devel-4.19.126-1.ph3.x86_64.rpm | size : 13M , sha256 : 
321aeaa6e10ee8f2fcdf9f830a5bbdff3121920ef6d1fc157eda252a338d68bd , build time : Thu, 11 Jun 2020 02:50:50 UTC
  
linux-secure-docs-4.19.126-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
4841a1cd24f6cdb12e23bf9eb4174f8b8cd89a8c1d48f0d69ab4dd7b82d11794 , build time : Thu, 11 Jun 2020 02:50:50 UTC
  
linux-secure-hmacgen-4.19.126-1.ph3.x86_64.rpm | size : 28K , sha256 : 
bac35173e6152fdb317cb9b5a6ef601beab8ba85b0ede055ab6c9b5d0e2e86ae , build time : Thu, 11 Jun 2020 02:50:50 UTC
  
linux-secure-lkcm-4.19.126-1.ph3.x86_64.rpm | size : 28K , sha256 : 
8522248525e8449ea52fd08b9ca1263c301ab9965c17422b57256b47185462ad , build time : Thu, 11 Jun 2020 02:50:50 UTC
  
systemd-239-24.ph3.x86_64.rpm | size : 6.6M , sha256 : afcc6eea0389ab0eeba99247c394eda95dff9f38762c9ff73351f97e8b1fe153 
, build time : Thu, 11 Jun 2020 02:24:23 UTC
  
systemd-devel-239-24.ph3.x86_64.rpm | size : 296K , sha256 : 
fa1df22e858c73c6f951509a14b610ce469282723f66f87196a16f8e81e69207 , build time : Thu, 11 Jun 2020 02:24:23 UTC
  
systemd-lang-239-24.ph3.x86_64.rpm | size : 96K , sha256 : 
557c99a4e722dd535d963c64f32500696f25d9f76dd7ecef3aecddd66ab1cf11 , build time : Thu, 11 Jun 2020 02:24:23 UTC
  
glibc-2.28-7.ph3.x86_64.rpm | size : 3.9M , sha256 : 3bd7fe93eab4204140cfd10586c0a0bb81935f226587ca9530afdc17cafc412e , 
build time : Thu, 11 Jun 2020 02:21:30 UTC
  
glibc-devel-2.28-7.ph3.x86_64.rpm | size : 3.0M , sha256 : 
8cc380abd9189a5a9c5fb2dda7e3ce75d5973d461f466ecae4f1ffe48eb0c092 , build time : Thu, 11 Jun 2020 02:21:30 UTC
  
glibc-i18n-2.28-7.ph3.x86_64.rpm | size : 4.5M , sha256 : 
a488a07feac38e69d5447d5ca25694656960728646d54889f7f81aa98085b63e , build time : Thu, 11 Jun 2020 02:21:30 UTC
  
glibc-iconv-2.28-7.ph3.x86_64.rpm | size : 2.8M , sha256 : 
7bf18fc3e25ce546253a169296478ebccef1dccefb5b3e52f9707b617a56eca4 , build time : Thu, 11 Jun 2020 02:21:30 UTC
  
glibc-lang-2.28-7.ph3.x86_64.rpm | size : 1.4M , sha256 : 
634c363ec718c7ea524d3d36a0585ae2a94577808b2bfcfc6418e99677aa1ec0 , build time : Thu, 11 Jun 2020 02:21:30 UTC
  
glibc-nscd-2.28-7.ph3.x86_64.rpm | size : 80K , sha256 : 
8c0e652fff5470e395c861c01325d7f343e58293d670a37b389f3a289669d4d5 , build time : Thu, 11 Jun 2020 02:21:30 UTC
  
glibc-tools-2.28-7.ph3.x86_64.rpm | size : 356K , sha256 : 
8854b42841fc026bb4fba3f013d5de15f6367c9c49ce0b2bfd9aedd04d44f77d , build time : Thu, 11 Jun 2020 02:21:30 UTC
  
linux-aws-4.19.126-1.ph3.x86_64.rpm | size : 17M , sha256 : 
c7653dd4cf0b7ca4ace9b90b95773471004d15b41abfce947c8b282c365f6e91 , build time : Thu, 11 Jun 2020 02:53:08 UTC
  
linux-aws-devel-4.19.126-1.ph3.x86_64.rpm | size : 16M , sha256 : 
90de573d61effe49731cb9f75fd54668dfc63bd79543ca0ecc4bd4c3566d768d , build time : Thu, 11 Jun 2020 02:53:08 UTC
  
linux-aws-docs-4.19.126-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
399085eefb424ddf04877b1f3adbf1110c5231cae85bbc5a622b5a47a3674069 , build time : Thu, 11 Jun 2020 02:53:08 UTC
  
linux-aws-drivers-gpu-4.19.126-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
1a646709fe800efba4ac52623deaa615a4bf7f3c3ed8e326f1b94146262f25da , build time : Thu, 11 Jun 2020 02:53:08 UTC
  
linux-aws-hmacgen-4.19.126-1.ph3.x86_64.rpm | size : 20K , sha256 : 
e788b39d52597690e64d8c74a7a95e6b772c95e5f9c852a8839df99a869db625 , build time : Thu, 11 Jun 2020 02:53:08 UTC
  
linux-aws-oprofile-4.19.126-1.ph3.x86_64.rpm | size : 36K , sha256 : 
3b63876a3057ea0915d1d06e6660462c543339ef0751d4d1c3fb019cc34b54e5 , build time : Thu, 11 Jun 2020 02:53:08 UTC
  
linux-aws-sound-4.19.126-1.ph3.x86_64.rpm | size : 244K , sha256 : 
7952d06af49159b9be185b5bbda5b086ce8eb2c62a9634a7218c37242165891a , build time : Thu, 11 Jun 2020 02:53:08 UTC
