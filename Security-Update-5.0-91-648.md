



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2025-5.0-91-0648
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2025-10-21
  
Affected Release: 5.0-91

## Details
  
Updates of ['linux', 'openssl', 'gdb', 'krb5', 'linux-esx', 'samba-client'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
samba-client - ['[CVE-2025-10230](https://nvd.nist.gov/vuln/detail/CVE-2025-10230)', '[BDSA-2025-13946](https://nvd.nist.gov/vuln/detail/BDSA-2025-13946)']

### Important
  
linux - ['[CVE-2024-35949](https://nvd.nist.gov/vuln/detail/CVE-2024-35949)']
  
openssl - ['[CVE-2025-9230](https://nvd.nist.gov/vuln/detail/CVE-2025-9230)']
  
krb5 - ['[BDSA-2025-0719](https://nvd.nist.gov/vuln/detail/BDSA-2025-0719)', '[CVE-2025-24528](https://nvd.nist.gov/vuln/detail/CVE-2025-24528)']
  
linux-esx - ['[CVE-2024-35949](https://nvd.nist.gov/vuln/detail/CVE-2024-35949)']

### Moderate
  
openssl - ['[CVE-2025-9232](https://nvd.nist.gov/vuln/detail/CVE-2025-9232)']
  
gdb - ['[CVE-2023-39128](https://nvd.nist.gov/vuln/detail/CVE-2023-39128)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-6.1.155-5.ph5.x86_64.rpm | size : 46M , sha256 : 0823ac5fedabc22510ba1a3c17cdfc280fadadaf551f8700347d7b76c24131f4 , build time : Tue, 21 Oct 2025 12:55:43 UTC
  
linux-devel-6.1.155-5.ph5.x86_64.rpm | size : 13M , sha256 : 8fd3dd37a5905fc45e1abdff055ecacf1841a0a55a6550286631ea21a9536bfa , build time : Tue, 21 Oct 2025 12:55:43 UTC
  
linux-docs-6.1.155-5.ph5.x86_64.rpm | size : 9.3M , sha256 : bc6b9d1f469f038bfc32d153b5e1c32758ae6fee011f904ab71b01dca3462e42 , build time : Tue, 21 Oct 2025 12:55:43 UTC
  
linux-drivers-gpu-6.1.155-5.ph5.x86_64.rpm | size : 5.2M , sha256 : d78ededbfa10aa6ef953be69a9e5a30f69f7921acd2260f2e354cc9ef4131c4f , build time : Tue, 21 Oct 2025 12:55:43 UTC
  
linux-drivers-intel-i40e-2.22.18-7.0601155005.ph5.x86_64.rpm | size : 268K , sha256 : fdd18ba20a88c4229b055cb63151709629a881b297f09173b7cb37b780728082 , build time : Tue, 21 Oct 2025 13:50:48 UTC
  
linux-drivers-intel-i40e-docs-2.22.18-7.0601155005.ph5.x86_64.rpm | size : 12K , sha256 : f8bfa4ff294ebf8b91866fdcec1001dc8e98b7b1f6c0f7a047d5635d10512264 , build time : Tue, 21 Oct 2025 13:50:48 UTC
  
linux-drivers-intel-iavf-4.9.5-7.0601155005.ph5.x86_64.rpm | size : 108K , sha256 : a14102186fccd47427e19f0a2886fe8995415379ca88ba5400b8e79b8eaa9245 , build time : Tue, 21 Oct 2025 13:50:48 UTC
  
linux-drivers-intel-iavf-docs-4.9.5-7.0601155005.ph5.x86_64.rpm | size : 12K , sha256 : 2781f399ddd57368a842398fb84291155d0db46c1f624a4e0d687c7c40ca6482 , build time : Tue, 21 Oct 2025 13:50:48 UTC
  
linux-drivers-intel-ice-1.13.7-7.0601155005.ph5.x86_64.rpm | size : 528K , sha256 : 560987f0dccc1d0100c934c31c6b11e41a81d65f75b4383e406c015bb4ee4d53 , build time : Tue, 21 Oct 2025 13:50:48 UTC
  
linux-drivers-intel-ice-docs-1.13.7-7.0601155005.ph5.x86_64.rpm | size : 12K , sha256 : 9305c6b6405d3992dd6cf1bcf6dbefd0969537509893ac9126341a7a8d5e80f4 , build time : Tue, 21 Oct 2025 13:50:48 UTC
  
linux-drivers-sound-6.1.155-5.ph5.x86_64.rpm | size : 1012K , sha256 : f349ac1f46ede22b0a43edfccb9dec7f38b9b2e9aec683d0bea4ecf4c8e8e3b2 , build time : Tue, 21 Oct 2025 12:55:43 UTC
  
linux-esx-6.1.155-5.ph5.x86_64.rpm | size : 17M , sha256 : 5dc5d7e77ee62f864623b56ad947c652ce764f24816a6b32abd24cf10c39fbb3 , build time : Tue, 21 Oct 2025 12:56:00 UTC
  
linux-esx-devel-6.1.155-5.ph5.x86_64.rpm | size : 12M , sha256 : 92b61802a6265e7d522255c626dd6154c02080750104c612d28fcc32990f3a96 , build time : Tue, 21 Oct 2025 12:56:00 UTC
  
linux-esx-docs-6.1.155-5.ph5.x86_64.rpm | size : 9.3M , sha256 : 78447234c8a7484aebdeb27a3f71f619a6045aafaed511be754b1bdb60308434 , build time : Tue, 21 Oct 2025 12:56:00 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-7.0601155005.ph5.x86_64.rpm | size : 232K , sha256 : f2c639854db0d916966bbe1f873d61d492a8e5dad3570cb232dfd6cfd10e620a , build time : Tue, 21 Oct 2025 13:27:44 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-7.0601155005.ph5.x86_64.rpm | size : 12K , sha256 : cb0812b8f1d4385298ff6bc6c2817979f0f79286cd4f95e849c06b7c2e185fe4 , build time : Tue, 21 Oct 2025 13:27:44 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-7.0601155005.ph5.x86_64.rpm | size : 96K , sha256 : 8e47925b394673a319250d5f0832e7f0565ddea4b216fa5c651dee873580e23b , build time : Tue, 21 Oct 2025 13:27:53 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-7.0601155005.ph5.x86_64.rpm | size : 12K , sha256 : 6b2fe64ff44f846e990f116389713d867d7043b75b5e1c07fe5eef57070800ee , build time : Tue, 21 Oct 2025 13:27:53 UTC
  
linux-esx-drivers-intel-ice-1.13.7-7.0601155005.ph5.x86_64.rpm | size : 456K , sha256 : b408dcc76f68e32c609d2f22458c1ac74f28c619da0a9ac1e77083ac6507b469 , build time : Tue, 21 Oct 2025 13:28:45 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-7.0601155005.ph5.x86_64.rpm | size : 12K , sha256 : 5e8b35c381cfaa835b3d82c6997956f4a1c595ca208d93141a1ea0f5df408b8a , build time : Tue, 21 Oct 2025 13:28:45 UTC
  
linux-python3-perf-6.1.155-5.ph5.x86_64.rpm | size : 216K , sha256 : 16ff6998d884007d11b49329e6c4fcf274e93367d3872d30c772bdd42f2db8c9 , build time : Tue, 21 Oct 2025 12:55:43 UTC
  
linux-rt-6.1.155-5.ph5.x86_64.rpm | size : 33M , sha256 : 2bee05ac81f953af85a0e81d62bbca0044e54d39ec724ec0475e74f2519d9f1a , build time : Tue, 21 Oct 2025 12:55:47 UTC
  
linux-rt-devel-6.1.155-5.ph5.x86_64.rpm | size : 12M , sha256 : 69452c2a2ad7b1aad4d993a02340a1483f624e1541e7e946d20bf9a431563793 , build time : Tue, 21 Oct 2025 12:55:47 UTC
  
linux-rt-docs-6.1.155-5.ph5.x86_64.rpm | size : 9.3M , sha256 : 438ee5fdc7bca7999b5f9201def1d72aa8e82efa1248f54da3f0c7651bbc01bd , build time : Tue, 21 Oct 2025 12:55:47 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-7.0601155005.ph5.x86_64.rpm | size : 252K , sha256 : a23e077b042c9a3d4059534d8b9d9411a727872d47bdb04e39b948172224debe , build time : Tue, 21 Oct 2025 13:41:48 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-7.0601155005.ph5.x86_64.rpm | size : 256K , sha256 : 1c2ec0955d03057631152eaa42f93c4e2be22a91f67691f84272bde3e1939a49 , build time : Tue, 21 Oct 2025 13:41:49 UTC
  
linux-rt-drivers-intel-i40e-2.25.7-5.0601155005.ph5.x86_64.rpm | size : 264K , sha256 : d21686776dcaf6473fe2a90ce993e3c3a9e5f6712ef5d85e854cccefde3d6ca8 , build time : Tue, 21 Oct 2025 13:41:48 UTC
  
linux-rt-drivers-intel-i40e-docs-2.22.18-7.0601155005.ph5.x86_64.rpm | size : 12K , sha256 : 03f51b2bf5b8e7ad4c8daacce8cccbfe2be95f86c31475007d37ee85c4a095f5 , build time : Tue, 21 Oct 2025 13:41:48 UTC
  
linux-rt-drivers-intel-i40e-docs-2.23.17-7.0601155005.ph5.x86_64.rpm | size : 12K , sha256 : 1f68cb76c63bda44549eb0f2e9fb7ec5a4354b6da2221e8e448b3b5c51f658f9 , build time : Tue, 21 Oct 2025 13:41:49 UTC
  
linux-rt-drivers-intel-i40e-docs-2.25.7-5.0601155005.ph5.x86_64.rpm | size : 12K , sha256 : ff6b04b68b82602a730a5397aa50148adea30db7616b0677b0401c15954759c2 , build time : Tue, 21 Oct 2025 13:41:48 UTC
  
linux-rt-drivers-intel-iavf-4.11.1-5.0601155005.ph5.x86_64.rpm | size : 108K , sha256 : 2e2d91ee69d5e4e35b01f7e7b638e9297402cd471cd60416eeb8ba8a2e895718 , build time : Tue, 21 Oct 2025 13:42:57 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-7.0601155005.ph5.x86_64.rpm | size : 88K , sha256 : 0657f768955ca670d68cd27d64827a9b27a25940e7196f83363f58387707eac7 , build time : Tue, 21 Oct 2025 13:43:00 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-7.0601155005.ph5.x86_64.rpm | size : 100K , sha256 : 8e295e879b2b7c5eefb0c0fdbf0dee5d5efff398a8433cc2bd83d15ed6c8e1f4 , build time : Tue, 21 Oct 2025 13:43:00 UTC
  
linux-rt-drivers-intel-iavf-4.9.5-7.0601155005.ph5.x86_64.rpm | size : 104K , sha256 : e550d773f0b68df83a18def8daba3767652bb740dc05e2a3a3b51fe75f31cdc0 , build time : Tue, 21 Oct 2025 13:43:49 UTC
  
linux-rt-drivers-intel-iavf-docs-4.11.1-5.0601155005.ph5.x86_64.rpm | size : 12K , sha256 : 78b51b2510ff8ca73c2f6699d46fd6dbfb3dc08d49b1bf6d35af41577db7960b , build time : Tue, 21 Oct 2025 13:42:57 UTC
  
linux-rt-drivers-intel-iavf-docs-4.5.3-7.0601155005.ph5.x86_64.rpm | size : 12K , sha256 : 9dcb542e70a8562d0328573e04467b3c38f3c3085dae2bdc2ccd5b717e27ddd8 , build time : Tue, 21 Oct 2025 13:43:00 UTC
  
linux-rt-drivers-intel-iavf-docs-4.8.2-7.0601155005.ph5.x86_64.rpm | size : 12K , sha256 : b63ab3b13b91aa558113e1019bcdf3b2424f9571f2a578cc8cdaefeefad9a201 , build time : Tue, 21 Oct 2025 13:43:00 UTC
  
linux-rt-drivers-intel-iavf-docs-4.9.5-7.0601155005.ph5.x86_64.rpm | size : 12K , sha256 : 98528427063adf511f93e45f682c8b616d900fc06d316f1f741bbc90f88f2307 , build time : Tue, 21 Oct 2025 13:43:49 UTC
  
linux-rt-drivers-intel-ice-1.11.14-7.0601155005.ph5.x86_64.rpm | size : 464K , sha256 : 478527ab2be8db8123ddb234f2bfd65536ef75cc3149d110dde07f2203866919 , build time : Tue, 21 Oct 2025 13:43:55 UTC
  
linux-rt-drivers-intel-ice-1.12.7-7.0601155005.ph5.x86_64.rpm | size : 480K , sha256 : 47069c65889ba1705cab8fc6a7430d300032cd92b5311d94c88976f61c8f8e7c , build time : Tue, 21 Oct 2025 13:44:01 UTC
  
linux-rt-drivers-intel-ice-1.13.7-7.0601155005.ph5.x86_64.rpm | size : 492K , sha256 : da706709a2ed5d9024a5e83af38f791a3b2e90f2d2aeb7eb91b76f7fd6ddb23c , build time : Tue, 21 Oct 2025 13:44:41 UTC
  
linux-rt-drivers-intel-ice-1.14.9-5.0601155005.ph5.x86_64.rpm | size : 500K , sha256 : 999fa56f96043786dbaa900a501e286c66fc2f527608d469ff1a6a4415ca1689 , build time : Tue, 21 Oct 2025 13:45:19 UTC
  
linux-rt-drivers-intel-ice-1.9.11-7.0601155005.ph5.x86_64.rpm | size : 420K , sha256 : afc83932168c2b9abed0ff560137adcbe9a4358899a60c719a3d4de1fc5a4788 , build time : Tue, 21 Oct 2025 13:45:33 UTC
  
linux-rt-drivers-intel-ice-docs-1.11.14-7.0601155005.ph5.x86_64.rpm | size : 12K , sha256 : 10cb95b3ef6bb567e321706ab1a8645c6b7ef2af6a23a0a4bd7f54cc3ca770c8 , build time : Tue, 21 Oct 2025 13:43:55 UTC
  
linux-rt-drivers-intel-ice-docs-1.12.7-7.0601155005.ph5.x86_64.rpm | size : 12K , sha256 : ee7ea8ccd1eae3a55f57b382868d11af778611cc4c35b110eb5f132d86d48bfd , build time : Tue, 21 Oct 2025 13:44:01 UTC
  
linux-rt-drivers-intel-ice-docs-1.13.7-7.0601155005.ph5.x86_64.rpm | size : 12K , sha256 : dbbbeaeda75829e668d1af728f87a5550fee9286c67d4a875217d9a03c13cdde , build time : Tue, 21 Oct 2025 13:44:41 UTC
  
linux-rt-drivers-intel-ice-docs-1.14.9-5.0601155005.ph5.x86_64.rpm | size : 52K , sha256 : 2671dcc173aa5457e81bc38890d42a67fd84e3276a9423f6b3dca5420f14e4d3 , build time : Tue, 21 Oct 2025 13:45:19 UTC
  
linux-rt-drivers-intel-ice-docs-1.9.11-7.0601155005.ph5.x86_64.rpm | size : 12K , sha256 : 20a32316dff3c84f35a2750611cda6144991ee88aa072dae862444f643fef649 , build time : Tue, 21 Oct 2025 13:45:33 UTC
  
linux-rt-stalld-ebpf-plugin-6.1.155-5.ph5.x86_64.rpm | size : 104K , sha256 : ff4c6b85cb6eaeaf4449965447991e63cf99b7f1cd57c895b6483f2aa1caa959 , build time : Tue, 21 Oct 2025 12:55:47 UTC
  
linux-tools-6.1.155-5.ph5.x86_64.rpm | size : 2.1M , sha256 : d4639f72734449701a2bdfef81498e260551d2aa1de6acf1d033012bb733ee3c , build time : Tue, 21 Oct 2025 12:55:43 UTC
  
openssl-3.0.18-1.ph5.x86_64.rpm | size : 352K , sha256 : 5061b262e7376546fefb0f8fe48a0be1a2857168fbeaab731a3081b44ba73341 , build time : Tue, 21 Oct 2025 12:40:33 UTC
  
openssl-c_rehash-3.0.18-1.ph5.x86_64.rpm | size : 20K , sha256 : cb6ff7967907a34998a0986bde888082c58760af2ae211b1fd209f79b05ff74e , build time : Tue, 21 Oct 2025 12:40:33 UTC
  
openssl-devel-3.0.18-1.ph5.x86_64.rpm | size : 4.4M , sha256 : 5051509b2fdd4cb529fbb0e6f2ee85eed27b4895ab31500d856a718087c33a8c , build time : Tue, 21 Oct 2025 12:40:33 UTC
  
openssl-docs-3.0.18-1.ph5.x86_64.rpm | size : 1.9M , sha256 : ad70770563a0aee42eb0576d2cb7ce94b7eae39b867f4b9755b07829c55a1796 , build time : Tue, 21 Oct 2025 12:40:33 UTC
  
openssl-libs-3.0.18-1.ph5.x86_64.rpm | size : 2.0M , sha256 : 6872a857c994e97f2779a41b42bc54d33a109e50acb081824b816e1793030eff , build time : Tue, 21 Oct 2025 12:40:33 UTC
  
openssl-perl-3.0.18-1.ph5.x86_64.rpm | size : 24K , sha256 : 12785e3cae73ae44a8715475f54be98717522c57c6fe089fe44c60102ba0dc5a , build time : Tue, 21 Oct 2025 12:40:33 UTC
  
gdb-13.2-6.ph5.x86_64.rpm | size : 4.9M , sha256 : 262e9a10d21355d9edf149508fb207278d15d860e00b5be7b9cb78393806a9a9 , build time : Tue, 21 Oct 2025 12:43:23 UTC
  
gdb-minimal-13.2-6.ph5.x86_64.rpm | size : 3.5M , sha256 : 0620bf519f203de9e5b8acb5c138cdf0312deafe5b295e9325c4cb3f6308ab57 , build time : Tue, 21 Oct 2025 12:43:23 UTC
  
krb5-1.20.2-10.ph5.x86_64.rpm | size : 1.1M , sha256 : ea6c6a662a50c0bc815f8952a5b106b011997a3e47da9605b5cc6dbed620007e , build time : Tue, 21 Oct 2025 12:43:22 UTC
  
krb5-devel-1.20.2-10.ph5.x86_64.rpm | size : 140K , sha256 : 72b16a291e652911824068c8615b170d16da3e9e615c54ce82e6e75b76537232 , build time : Tue, 21 Oct 2025 12:43:22 UTC
  
krb5-doc-1.20.2-10.ph5.x86_64.rpm | size : 96K , sha256 : 1215dac82e0ec16f067e3f2cd3cb46f813c5395bbae01d943fb814a9e64594c7 , build time : Tue, 21 Oct 2025 12:43:22 UTC
  
krb5-lang-1.20.2-10.ph5.x86_64.rpm | size : 68K , sha256 : 64d23d6845ffef3ba1bf68d5ac19f0752440ca723015d33c70a135b3d2a5bdd0 , build time : Tue, 21 Oct 2025 12:43:22 UTC
  
linux-esx-6.1.155-5.ph5.x86_64.rpm | size : 17M , sha256 : 5dc5d7e77ee62f864623b56ad947c652ce764f24816a6b32abd24cf10c39fbb3 , build time : Tue, 21 Oct 2025 12:56:00 UTC
  
linux-esx-devel-6.1.155-5.ph5.x86_64.rpm | size : 12M , sha256 : 92b61802a6265e7d522255c626dd6154c02080750104c612d28fcc32990f3a96 , build time : Tue, 21 Oct 2025 12:56:00 UTC
  
linux-esx-docs-6.1.155-5.ph5.x86_64.rpm | size : 9.3M , sha256 : 78447234c8a7484aebdeb27a3f71f619a6045aafaed511be754b1bdb60308434 , build time : Tue, 21 Oct 2025 12:56:00 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-7.0601155005.ph5.x86_64.rpm | size : 232K , sha256 : f2c639854db0d916966bbe1f873d61d492a8e5dad3570cb232dfd6cfd10e620a , build time : Tue, 21 Oct 2025 13:27:44 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-7.0601155005.ph5.x86_64.rpm | size : 12K , sha256 : cb0812b8f1d4385298ff6bc6c2817979f0f79286cd4f95e849c06b7c2e185fe4 , build time : Tue, 21 Oct 2025 13:27:44 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-7.0601155005.ph5.x86_64.rpm | size : 96K , sha256 : 8e47925b394673a319250d5f0832e7f0565ddea4b216fa5c651dee873580e23b , build time : Tue, 21 Oct 2025 13:27:53 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-7.0601155005.ph5.x86_64.rpm | size : 12K , sha256 : 6b2fe64ff44f846e990f116389713d867d7043b75b5e1c07fe5eef57070800ee , build time : Tue, 21 Oct 2025 13:27:53 UTC
  
linux-esx-drivers-intel-ice-1.13.7-7.0601155005.ph5.x86_64.rpm | size : 456K , sha256 : b408dcc76f68e32c609d2f22458c1ac74f28c619da0a9ac1e77083ac6507b469 , build time : Tue, 21 Oct 2025 13:28:45 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-7.0601155005.ph5.x86_64.rpm | size : 12K , sha256 : 5e8b35c381cfaa835b3d82c6997956f4a1c595ca208d93141a1ea0f5df408b8a , build time : Tue, 21 Oct 2025 13:28:45 UTC
  
samba-client-4.19.3-4.ph5.x86_64.rpm | size : 1.2M , sha256 : 000b84d584467d8f973c2326a77818252156cebdda9cfe0eabaf6c0c36d56381 , build time : Tue, 21 Oct 2025 12:45:24 UTC
  
samba-client-devel-4.19.3-4.ph5.x86_64.rpm | size : 216K , sha256 : 57c3031929b9e1a88642a3997c3e46aa142ef629f3a238fbeabc285bddd70f38 , build time : Tue, 21 Oct 2025 12:45:24 UTC
  
samba-client-libs-4.19.3-4.ph5.x86_64.rpm | size : 6.1M , sha256 : 6dcb5d09a4d1521c4fccfcf5fb79045881bfa5365ee038726612de7045073b39 , build time : Tue, 21 Oct 2025 12:45:24 UTC
