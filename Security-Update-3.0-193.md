



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-0193
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2021-02-12
  
Affected Release: 3.0

## Details
  
Updates of ['glibc', 'linux-rt', 'linux-esx', 'linux', 'cassandra', 'linux-secure', 'linux-aws'] packages of Photon OS 
have been released.
## Affected Packages

### Important
  
glibc - ['[CVE-2021-3326](https://nvd.nist.gov/vuln/detail/CVE-2021-3326)']
  
linux-rt - ['[CVE-2021-3348](https://nvd.nist.gov/vuln/detail/CVE-2021-3348)', 
'[CVE-2021-3347](https://nvd.nist.gov/vuln/detail/CVE-2021-3347)']
  
linux-esx - ['[CVE-2021-3348](https://nvd.nist.gov/vuln/detail/CVE-2021-3348)', 
'[CVE-2021-3347](https://nvd.nist.gov/vuln/detail/CVE-2021-3347)']
  
linux - ['[CVE-2021-3348](https://nvd.nist.gov/vuln/detail/CVE-2021-3348)', 
'[CVE-2021-3347](https://nvd.nist.gov/vuln/detail/CVE-2021-3347)']
  
cassandra - ['[CVE-2020-17516](https://nvd.nist.gov/vuln/detail/CVE-2020-17516)']
  
linux-secure - ['[CVE-2021-3348](https://nvd.nist.gov/vuln/detail/CVE-2021-3348)', 
'[CVE-2021-3347](https://nvd.nist.gov/vuln/detail/CVE-2021-3347)']
  
linux-aws - ['[CVE-2021-3348](https://nvd.nist.gov/vuln/detail/CVE-2021-3348)', 
'[CVE-2021-3347](https://nvd.nist.gov/vuln/detail/CVE-2021-3347)']

### Moderate
  
linux-rt - ['[CVE-2020-36158](https://nvd.nist.gov/vuln/detail/CVE-2020-36158)', 
'[CVE-2021-3178](https://nvd.nist.gov/vuln/detail/CVE-2021-3178)', 
'[CVE-2020-27825](https://nvd.nist.gov/vuln/detail/CVE-2020-27825)']
  
linux-esx - ['[CVE-2020-36158](https://nvd.nist.gov/vuln/detail/CVE-2020-36158)', 
'[CVE-2021-3178](https://nvd.nist.gov/vuln/detail/CVE-2021-3178)', 
'[CVE-2020-27825](https://nvd.nist.gov/vuln/detail/CVE-2020-27825)']
  
linux - ['[CVE-2020-36158](https://nvd.nist.gov/vuln/detail/CVE-2020-36158)', 
'[CVE-2021-3178](https://nvd.nist.gov/vuln/detail/CVE-2021-3178)', 
'[CVE-2020-27825](https://nvd.nist.gov/vuln/detail/CVE-2020-27825)']
  
linux-secure - ['[CVE-2020-36158](https://nvd.nist.gov/vuln/detail/CVE-2020-36158)', 
'[CVE-2021-3178](https://nvd.nist.gov/vuln/detail/CVE-2021-3178)', 
'[CVE-2020-27825](https://nvd.nist.gov/vuln/detail/CVE-2020-27825)']
  
linux-aws - ['[CVE-2020-36158](https://nvd.nist.gov/vuln/detail/CVE-2020-36158)', 
'[CVE-2021-3178](https://nvd.nist.gov/vuln/detail/CVE-2021-3178)', 
'[CVE-2020-27825](https://nvd.nist.gov/vuln/detail/CVE-2020-27825)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['glibc', 'linux-rt', 'linux-esx', 'linux', 'linux-secure', 'linux-aws'] after updating, a reboot is 
required for taking effect.
## Updated Packages Information
  
glibc-lang-2.28-11.ph3.x86_64.rpm | size : 1.4M , sha256 : 
caf70ae6fad3f8eb22681efb7391bc9b9a8ccec1860d48fef3fa3c35cd116c57 , build time : Thu, 11 Feb 2021 22:59:36 UTC
  
glibc-i18n-2.28-11.ph3.x86_64.rpm | size : 4.5M , sha256 : 
551cd9e6e985d34ac7a8b78e3bd5f576ea6e479cf5b392be465e652125627ebd , build time : Thu, 11 Feb 2021 22:59:36 UTC
  
glibc-2.28-11.ph3.x86_64.rpm | size : 3.9M , sha256 : 068f49d6cacaf0b07842d49421df4ce17b60fc3c44f2f7c95263b750381ec1ba ,
 build time : Thu, 11 Feb 2021 22:59:36 UTC
  
glibc-iconv-2.28-11.ph3.x86_64.rpm | size : 2.8M , sha256 : 
995019607913d082738fdc20b3a5bc3faac73e123a182c5fdfb5887b1573299a , build time : Thu, 11 Feb 2021 22:59:36 UTC
  
glibc-nscd-2.28-11.ph3.x86_64.rpm | size : 80K , sha256 : 
3d5a57c563da4731b6eba7473b453f5b9935381da00515dd2be9fa236384fdbc , build time : Thu, 11 Feb 2021 22:59:36 UTC
  
glibc-tools-2.28-11.ph3.x86_64.rpm | size : 356K , sha256 : 
4f629650b0b7657c2f891492f0de49b4b614cd145ea1dcf8c37369b3580bc03e , build time : Thu, 11 Feb 2021 22:59:36 UTC
  
glibc-devel-2.28-11.ph3.x86_64.rpm | size : 3.0M , sha256 : 
68df0799ed3b86378a5cabe485f40ad487f73235a334dc17d05421f0f87667d4 , build time : Thu, 11 Feb 2021 22:59:36 UTC
  
linux-rt-docs-4.19.174-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
09918c60ae9361add0193114780aac4e871fd689ff219c77b09e94ec96bf758d , build time : Thu, 11 Feb 2021 23:37:12 UTC
  
linux-rt-4.19.174-1.ph3.x86_64.rpm | size : 21M , sha256 : 
bfa3bc651ddddf4701dcd0f3dd992635d6467bd0396e9df32585fc37fd400d85 , build time : Fri, 12 Feb 2021 00:34:21 UTC
  
linux-rt-devel-4.19.174-1.ph3.x86_64.rpm | size : 13M , sha256 : 
d0cce085b3cc1624be60bea51a231916e12c10675cc5bf55ea399c969d5d64b5 , build time : Thu, 11 Feb 2021 23:37:12 UTC
  
linux-rt-docs-4.19.174-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
09918c60ae9361add0193114780aac4e871fd689ff219c77b09e94ec96bf758d , build time : Thu, 11 Feb 2021 23:37:12 UTC
  
linux-rt-4.19.174-1.ph3.x86_64.rpm | size : 21M , sha256 : 
bfa3bc651ddddf4701dcd0f3dd992635d6467bd0396e9df32585fc37fd400d85 , build time : Fri, 12 Feb 2021 00:34:21 UTC
  
linux-rt-devel-4.19.174-1.ph3.x86_64.rpm | size : 13M , sha256 : 
d0cce085b3cc1624be60bea51a231916e12c10675cc5bf55ea399c969d5d64b5 , build time : Thu, 11 Feb 2021 23:37:12 UTC
  
linux-esx-hmacgen-4.19.174-2.ph3.x86_64.rpm | size : 36K , sha256 : 
fbe49dc3b42e1849561888118ef0dea431acd065dbc1b27f27b3f17a8fbe9d29 , build time : Thu, 11 Feb 2021 23:34:19 UTC
  
linux-esx-devel-4.19.174-2.ph3.x86_64.rpm | size : 12M , sha256 : 
65fea4cd7d38f17225d963f675158cc1a64b68f2b3322fcd098cda501c535748 , build time : Thu, 11 Feb 2021 23:34:19 UTC
  
linux-esx-4.19.174-2.ph3.x86_64.rpm | size : 11M , sha256 : 
d9a61b45ea3e034c7d6fd6dafbed7754111ee962f7e8012229dbc7f989af4caf , build time : Thu, 11 Feb 2021 23:34:19 UTC
  
linux-esx-docs-4.19.174-2.ph3.x86_64.rpm | size : 8.2M , sha256 : 
b5b34cb471eadefc640f85e69055f196e133965be71b57e8a3bffd3b286d6839 , build time : Thu, 11 Feb 2021 23:34:19 UTC
  
linux-esx-hmacgen-4.19.174-2.ph3.x86_64.rpm | size : 36K , sha256 : 
fbe49dc3b42e1849561888118ef0dea431acd065dbc1b27f27b3f17a8fbe9d29 , build time : Thu, 11 Feb 2021 23:34:19 UTC
  
linux-esx-devel-4.19.174-2.ph3.x86_64.rpm | size : 12M , sha256 : 
65fea4cd7d38f17225d963f675158cc1a64b68f2b3322fcd098cda501c535748 , build time : Thu, 11 Feb 2021 23:34:19 UTC
  
linux-esx-4.19.174-2.ph3.x86_64.rpm | size : 11M , sha256 : 
d9a61b45ea3e034c7d6fd6dafbed7754111ee962f7e8012229dbc7f989af4caf , build time : Thu, 11 Feb 2021 23:34:19 UTC
  
linux-esx-docs-4.19.174-2.ph3.x86_64.rpm | size : 8.2M , sha256 : 
b5b34cb471eadefc640f85e69055f196e133965be71b57e8a3bffd3b286d6839 , build time : Thu, 11 Feb 2021 23:34:19 UTC
  
linux-secure-docs-4.19.174-2.ph3.x86_64.rpm | size : 8.2M , sha256 : 
6080aefd61692ca0b0ad34946d55753ac7cf972789615d4789e95cb8aad91494 , build time : Tue, 23 Feb 2021 19:35:17 UTC
  
linux-drivers-gpu-4.19.174-2.ph3.x86_64.rpm | size : 1.5M , sha256 : 
f5b8b908041a055f1ebff75228bd318cfbff56f43cfbf1cef596146bc6fcdf2f , build time : Thu, 11 Feb 2021 23:42:02 UTC
  
linux-rt-docs-4.19.174-2.ph3.x86_64.rpm | size : 8.2M , sha256 : 
80fb456dcaeab936703aa0243c900d52c2357230b11fde0f020718801a7af929 , build time : Thu, 18 Feb 2021 02:43:26 UTC
  
linux-rt-4.19.174-2.ph3.x86_64.rpm | size : 21M , sha256 : 
43ae83310bb730dc9df1131dcab3641d21551a1f29f2156fa4a9e766f4c2780d , build time : Thu, 18 Feb 2021 03:03:50 UTC
  
linux-devel-4.19.174-2.ph3.x86_64.rpm | size : 13M , sha256 : 
120a24ede3d9d4d492c2c590c9c628e99331e7b3b1c10bfa3b9a00213baeb50b , build time : Thu, 11 Feb 2021 23:42:02 UTC
  
linux-4.19.174-2.ph3.x86_64.rpm | size : 22M , sha256 : 5ce95dbefa8b482a386fc842eef7b52c42dcba867f0bf0f04a4fe5a1c168d016
 , build time : Fri, 12 Feb 2021 00:33:37 UTC
  
linux-tools-4.19.174-2.ph3.x86_64.rpm | size : 9.8M , sha256 : 
eeba2f2d0d4aebd7d67fc3807bb065c9df9f48232164bc75ee93d9e651fff9e4 , build time : Thu, 11 Feb 2021 23:42:02 UTC
  
linux-hmacgen-4.19.174-2.ph3.x86_64.rpm | size : 40K , sha256 : 
c236f24059c01d5073b632e26cee477660786b6d52e78f46772d9e6b64e928e3 , build time : Thu, 11 Feb 2021 23:42:02 UTC
  
linux-aws-sound-4.19.174-2.ph3.x86_64.rpm | size : 244K , sha256 : 
4db1e8fd5a955a7b817e2ee020ccb3e1bb12c55c40c9b8011aae46ae71712603 , build time : Tue, 23 Feb 2021 19:36:52 UTC
  
linux-secure-hmacgen-4.19.174-2.ph3.x86_64.rpm | size : 28K , sha256 : 
1f303f1f37e4a42bc9a3a7170b3ea8bcee2955034d1801ab5b4d5e565092b3e0 , build time : Tue, 23 Feb 2021 19:35:17 UTC
  
linux-aws-hmacgen-4.19.174-2.ph3.x86_64.rpm | size : 24K , sha256 : 
8973f1bda6d06ddb5eb092ff5b10e28fff7d0d481cf93ccb5e09a2bb418fb6ba , build time : Tue, 23 Feb 2021 19:36:52 UTC
  
linux-secure-lkcm-4.19.174-2.ph3.x86_64.rpm | size : 32K , sha256 : 
3a853dd51c9442697bdd1986f57dd00a44022d8e4d9002d5d2b8f896984842cd , build time : Tue, 23 Feb 2021 19:35:17 UTC
  
linux-drivers-sound-4.19.174-2.ph3.x86_64.rpm | size : 544K , sha256 : 
53d8f1c6dac2b29959376fbbfea099f927237e3a161c41c432d790ad04f35209 , build time : Thu, 11 Feb 2021 23:42:02 UTC
  
linux-docs-4.19.174-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
834e34ac88baad01f622d8fd2e69a97b7eb09e2ad7171c5c364021b464c80300 , build time : Thu, 11 Feb 2021 23:42:02 UTC
  
linux-esx-devel-4.19.174-2.ph3.x86_64.rpm | size : 12M , sha256 : 
65fea4cd7d38f17225d963f675158cc1a64b68f2b3322fcd098cda501c535748 , build time : Thu, 11 Feb 2021 23:34:19 UTC
  
linux-esx-4.19.174-2.ph3.x86_64.rpm | size : 11M , sha256 : 
d9a61b45ea3e034c7d6fd6dafbed7754111ee962f7e8012229dbc7f989af4caf , build time : Thu, 11 Feb 2021 23:34:19 UTC
  
linux-esx-hmacgen-4.19.174-2.ph3.x86_64.rpm | size : 36K , sha256 : 
fbe49dc3b42e1849561888118ef0dea431acd065dbc1b27f27b3f17a8fbe9d29 , build time : Thu, 11 Feb 2021 23:34:19 UTC
  
linux-esx-docs-4.19.174-2.ph3.x86_64.rpm | size : 8.2M , sha256 : 
b5b34cb471eadefc640f85e69055f196e133965be71b57e8a3bffd3b286d6839 , build time : Thu, 11 Feb 2021 23:34:19 UTC
  
linux-secure-4.19.174-2.ph3.x86_64.rpm | size : 23M , sha256 : 
45731608b3a16e5312addca193229641283864ea912562737d58693d9505cdcc , build time : Tue, 23 Feb 2021 20:23:02 UTC
  
linux-oprofile-4.19.174-2.ph3.x86_64.rpm | size : 56K , sha256 : 
8bb7ad7590aacddb8b46e7e217f161245be29389041e652be0704fed13009b07 , build time : Thu, 11 Feb 2021 23:42:02 UTC
  
linux-aws-oprofile-4.19.174-2.ph3.x86_64.rpm | size : 36K , sha256 : 
e7f3f9b6c2469a97cf430bb7a46346724de0f91d3607024a32e35be1b052deef , build time : Tue, 23 Feb 2021 19:36:52 UTC
  
linux-aws-docs-4.19.174-2.ph3.x86_64.rpm | size : 8.2M , sha256 : 
fb6330170fd52e498c9cd8655d8bf61aeb85437c1c2d5e97ccf57cbf765120b1 , build time : Tue, 23 Feb 2021 19:36:52 UTC
  
linux-aws-4.19.174-2.ph3.x86_64.rpm | size : 17M , sha256 : 
1ba33ae12ce7df00c2e58ce3abbf1aee3be7631dc408c9e0c6441258e000ee54 , build time : Tue, 23 Feb 2021 19:36:52 UTC
  
linux-aws-drivers-gpu-4.19.174-2.ph3.x86_64.rpm | size : 1.5M , sha256 : 
4ccff0ee73dcf6ab8b9a16cc0937b90842bb13e09a0394beba3376c4e5ec7b6f , build time : Tue, 23 Feb 2021 19:36:52 UTC
  
linux-python3-perf-4.19.174-2.ph3.x86_64.rpm | size : 164K , sha256 : 
7e0795e9ed93e5819fa23a67d919e5d52bea890e10883daa751a885b1dcd19bd , build time : Thu, 11 Feb 2021 23:42:02 UTC
  
linux-drivers-intel-sgx-4.19.174-2.ph3.x86_64.rpm | size : 52K , sha256 : 
396e5a6b44163d42a4b8138bd4b36b22135af43f48ea7f083337ad8846c8a6e2 , build time : Thu, 11 Feb 2021 23:42:02 UTC
  
linux-secure-devel-4.19.174-2.ph3.x86_64.rpm | size : 13M , sha256 : 
5a321d7dc27fd517f13cf23eb2a4f808bdc4c885088f525c4ad388786bcd9fff , build time : Tue, 23 Feb 2021 19:35:17 UTC
  
linux-aws-devel-4.19.174-2.ph3.x86_64.rpm | size : 16M , sha256 : 
840ff702267a89c7af1344b9cf845a743cdf7c1fa5cf3f20b4f8b7f89c2b4587 , build time : Tue, 23 Feb 2021 19:36:52 UTC
  
linux-rt-devel-4.19.174-2.ph3.x86_64.rpm | size : 13M , sha256 : 
76fe3ae2f01d1b1b7bd6012daa658127dca939723f25082ae9a920e49e93f83c , build time : Thu, 18 Feb 2021 02:43:26 UTC
  
linux-secure-docs-4.19.174-2.ph3.x86_64.rpm | size : 8.2M , sha256 : 
6080aefd61692ca0b0ad34946d55753ac7cf972789615d4789e95cb8aad91494 , build time : Tue, 23 Feb 2021 19:35:17 UTC
  
linux-drivers-gpu-4.19.174-2.ph3.x86_64.rpm | size : 1.5M , sha256 : 
f5b8b908041a055f1ebff75228bd318cfbff56f43cfbf1cef596146bc6fcdf2f , build time : Thu, 11 Feb 2021 23:42:02 UTC
  
linux-rt-docs-4.19.174-2.ph3.x86_64.rpm | size : 8.2M , sha256 : 
80fb456dcaeab936703aa0243c900d52c2357230b11fde0f020718801a7af929 , build time : Thu, 18 Feb 2021 02:43:26 UTC
  
linux-rt-4.19.174-2.ph3.x86_64.rpm | size : 21M , sha256 : 
43ae83310bb730dc9df1131dcab3641d21551a1f29f2156fa4a9e766f4c2780d , build time : Thu, 18 Feb 2021 03:03:50 UTC
  
linux-devel-4.19.174-2.ph3.x86_64.rpm | size : 13M , sha256 : 
120a24ede3d9d4d492c2c590c9c628e99331e7b3b1c10bfa3b9a00213baeb50b , build time : Thu, 11 Feb 2021 23:42:02 UTC
  
linux-4.19.174-2.ph3.x86_64.rpm | size : 22M , sha256 : 5ce95dbefa8b482a386fc842eef7b52c42dcba867f0bf0f04a4fe5a1c168d016
 , build time : Fri, 12 Feb 2021 00:33:37 UTC
  
linux-tools-4.19.174-2.ph3.x86_64.rpm | size : 9.8M , sha256 : 
eeba2f2d0d4aebd7d67fc3807bb065c9df9f48232164bc75ee93d9e651fff9e4 , build time : Thu, 11 Feb 2021 23:42:02 UTC
  
linux-hmacgen-4.19.174-2.ph3.x86_64.rpm | size : 40K , sha256 : 
c236f24059c01d5073b632e26cee477660786b6d52e78f46772d9e6b64e928e3 , build time : Thu, 11 Feb 2021 23:42:02 UTC
  
linux-aws-sound-4.19.174-2.ph3.x86_64.rpm | size : 244K , sha256 : 
4db1e8fd5a955a7b817e2ee020ccb3e1bb12c55c40c9b8011aae46ae71712603 , build time : Tue, 23 Feb 2021 19:36:52 UTC
  
linux-secure-hmacgen-4.19.174-2.ph3.x86_64.rpm | size : 28K , sha256 : 
1f303f1f37e4a42bc9a3a7170b3ea8bcee2955034d1801ab5b4d5e565092b3e0 , build time : Tue, 23 Feb 2021 19:35:17 UTC
  
linux-aws-hmacgen-4.19.174-2.ph3.x86_64.rpm | size : 24K , sha256 : 
8973f1bda6d06ddb5eb092ff5b10e28fff7d0d481cf93ccb5e09a2bb418fb6ba , build time : Tue, 23 Feb 2021 19:36:52 UTC
  
linux-secure-lkcm-4.19.174-2.ph3.x86_64.rpm | size : 32K , sha256 : 
3a853dd51c9442697bdd1986f57dd00a44022d8e4d9002d5d2b8f896984842cd , build time : Tue, 23 Feb 2021 19:35:17 UTC
  
linux-drivers-sound-4.19.174-2.ph3.x86_64.rpm | size : 544K , sha256 : 
53d8f1c6dac2b29959376fbbfea099f927237e3a161c41c432d790ad04f35209 , build time : Thu, 11 Feb 2021 23:42:02 UTC
  
linux-docs-4.19.174-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
834e34ac88baad01f622d8fd2e69a97b7eb09e2ad7171c5c364021b464c80300 , build time : Thu, 11 Feb 2021 23:42:02 UTC
  
linux-esx-devel-4.19.174-2.ph3.x86_64.rpm | size : 12M , sha256 : 
65fea4cd7d38f17225d963f675158cc1a64b68f2b3322fcd098cda501c535748 , build time : Thu, 11 Feb 2021 23:34:19 UTC
  
linux-esx-4.19.174-2.ph3.x86_64.rpm | size : 11M , sha256 : 
d9a61b45ea3e034c7d6fd6dafbed7754111ee962f7e8012229dbc7f989af4caf , build time : Thu, 11 Feb 2021 23:34:19 UTC
  
linux-esx-hmacgen-4.19.174-2.ph3.x86_64.rpm | size : 36K , sha256 : 
fbe49dc3b42e1849561888118ef0dea431acd065dbc1b27f27b3f17a8fbe9d29 , build time : Thu, 11 Feb 2021 23:34:19 UTC
  
linux-esx-docs-4.19.174-2.ph3.x86_64.rpm | size : 8.2M , sha256 : 
b5b34cb471eadefc640f85e69055f196e133965be71b57e8a3bffd3b286d6839 , build time : Thu, 11 Feb 2021 23:34:19 UTC
  
linux-secure-4.19.174-2.ph3.x86_64.rpm | size : 23M , sha256 : 
45731608b3a16e5312addca193229641283864ea912562737d58693d9505cdcc , build time : Tue, 23 Feb 2021 20:23:02 UTC
  
linux-oprofile-4.19.174-2.ph3.x86_64.rpm | size : 56K , sha256 : 
8bb7ad7590aacddb8b46e7e217f161245be29389041e652be0704fed13009b07 , build time : Thu, 11 Feb 2021 23:42:02 UTC
  
linux-aws-oprofile-4.19.174-2.ph3.x86_64.rpm | size : 36K , sha256 : 
e7f3f9b6c2469a97cf430bb7a46346724de0f91d3607024a32e35be1b052deef , build time : Tue, 23 Feb 2021 19:36:52 UTC
  
linux-aws-docs-4.19.174-2.ph3.x86_64.rpm | size : 8.2M , sha256 : 
fb6330170fd52e498c9cd8655d8bf61aeb85437c1c2d5e97ccf57cbf765120b1 , build time : Tue, 23 Feb 2021 19:36:52 UTC
  
linux-aws-4.19.174-2.ph3.x86_64.rpm | size : 17M , sha256 : 
1ba33ae12ce7df00c2e58ce3abbf1aee3be7631dc408c9e0c6441258e000ee54 , build time : Tue, 23 Feb 2021 19:36:52 UTC
  
linux-aws-drivers-gpu-4.19.174-2.ph3.x86_64.rpm | size : 1.5M , sha256 : 
4ccff0ee73dcf6ab8b9a16cc0937b90842bb13e09a0394beba3376c4e5ec7b6f , build time : Tue, 23 Feb 2021 19:36:52 UTC
  
linux-python3-perf-4.19.174-2.ph3.x86_64.rpm | size : 164K , sha256 : 
7e0795e9ed93e5819fa23a67d919e5d52bea890e10883daa751a885b1dcd19bd , build time : Thu, 11 Feb 2021 23:42:02 UTC
  
linux-drivers-intel-sgx-4.19.174-2.ph3.x86_64.rpm | size : 52K , sha256 : 
396e5a6b44163d42a4b8138bd4b36b22135af43f48ea7f083337ad8846c8a6e2 , build time : Thu, 11 Feb 2021 23:42:02 UTC
  
linux-secure-devel-4.19.174-2.ph3.x86_64.rpm | size : 13M , sha256 : 
5a321d7dc27fd517f13cf23eb2a4f808bdc4c885088f525c4ad388786bcd9fff , build time : Tue, 23 Feb 2021 19:35:17 UTC
  
linux-aws-devel-4.19.174-2.ph3.x86_64.rpm | size : 16M , sha256 : 
840ff702267a89c7af1344b9cf845a743cdf7c1fa5cf3f20b4f8b7f89c2b4587 , build time : Tue, 23 Feb 2021 19:36:52 UTC
  
linux-rt-devel-4.19.174-2.ph3.x86_64.rpm | size : 13M , sha256 : 
76fe3ae2f01d1b1b7bd6012daa658127dca939723f25082ae9a920e49e93f83c , build time : Thu, 18 Feb 2021 02:43:26 UTC
  
cassandra-3.11.10-1.ph3.x86_64.rpm | size : 55M , sha256 : 
7dcdfe1f74226a8bdf152bb120b7ed74da79a3bab341fa67dc69100b3a4ed783 , build time : Thu, 11 Feb 2021 23:06:05 UTC
  
linux-secure-lkcm-4.19.174-1.ph3.x86_64.rpm | size : 32K , sha256 : 
820d5fc114905fdf7a4eaf3bcdc944ce863aaab6ef781f74088abbf64b9d82af , build time : Thu, 11 Feb 2021 23:36:47 UTC
  
linux-secure-4.19.174-1.ph3.x86_64.rpm | size : 23M , sha256 : 
ed322070e2b595813999913960dfb5b262e0ba8e8934749a7817d03cf65869c3 , build time : Fri, 12 Feb 2021 00:33:02 UTC
  
linux-secure-docs-4.19.174-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
e35cb2f563da9197449b29a770dba2efbdc9b97f56722d10e2c0006825cde620 , build time : Thu, 11 Feb 2021 23:36:47 UTC
  
linux-secure-devel-4.19.174-1.ph3.x86_64.rpm | size : 13M , sha256 : 
f6d7bf2c412d78c9bbc5f56d650da55b44db797e969c068173f341e912f981ad , build time : Thu, 11 Feb 2021 23:36:47 UTC
  
linux-secure-hmacgen-4.19.174-1.ph3.x86_64.rpm | size : 28K , sha256 : 
6ca47f31188dc3e94a2c7c9343876abc0c3f343eb4602a332512f16c7246d7f3 , build time : Thu, 11 Feb 2021 23:36:47 UTC
  
linux-secure-lkcm-4.19.174-1.ph3.x86_64.rpm | size : 32K , sha256 : 
820d5fc114905fdf7a4eaf3bcdc944ce863aaab6ef781f74088abbf64b9d82af , build time : Thu, 11 Feb 2021 23:36:47 UTC
  
linux-secure-4.19.174-1.ph3.x86_64.rpm | size : 23M , sha256 : 
ed322070e2b595813999913960dfb5b262e0ba8e8934749a7817d03cf65869c3 , build time : Fri, 12 Feb 2021 00:33:02 UTC
  
linux-secure-docs-4.19.174-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
e35cb2f563da9197449b29a770dba2efbdc9b97f56722d10e2c0006825cde620 , build time : Thu, 11 Feb 2021 23:36:47 UTC
  
linux-secure-devel-4.19.174-1.ph3.x86_64.rpm | size : 13M , sha256 : 
f6d7bf2c412d78c9bbc5f56d650da55b44db797e969c068173f341e912f981ad , build time : Thu, 11 Feb 2021 23:36:47 UTC
  
linux-secure-hmacgen-4.19.174-1.ph3.x86_64.rpm | size : 28K , sha256 : 
6ca47f31188dc3e94a2c7c9343876abc0c3f343eb4602a332512f16c7246d7f3 , build time : Thu, 11 Feb 2021 23:36:47 UTC
  
linux-aws-sound-4.19.174-1.ph3.x86_64.rpm | size : 244K , sha256 : 
88f2d0e61587c780e09ae404af748e12bb8a08f1b3824db8711a8df5bd322849 , build time : Thu, 11 Feb 2021 23:38:00 UTC
  
linux-aws-drivers-gpu-4.19.174-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
1aa23bb0073c96f62e12134f1416e2963e297d23de10e032b842cd606f34662c , build time : Thu, 11 Feb 2021 23:38:00 UTC
  
linux-aws-hmacgen-4.19.174-1.ph3.x86_64.rpm | size : 24K , sha256 : 
b00034aab1184a1c4ffe90a492f8f04cef4244888b3e1ca2a5e5de8b9e02b22b , build time : Thu, 11 Feb 2021 23:38:00 UTC
  
linux-aws-oprofile-4.19.174-1.ph3.x86_64.rpm | size : 36K , sha256 : 
a63aa079157d26d11277c83d3278c36849b0b9fa90c827700dbb670c2778efeb , build time : Thu, 11 Feb 2021 23:38:00 UTC
  
linux-aws-devel-4.19.174-1.ph3.x86_64.rpm | size : 16M , sha256 : 
51d0ec01a5fb6b499be4102455a73dc622e646eba458f81e221293428cabec10 , build time : Thu, 11 Feb 2021 23:38:00 UTC
  
linux-aws-4.19.174-1.ph3.x86_64.rpm | size : 17M , sha256 : 
f44a494516aee9928721915732ee9525486eec0b734dc67c093a166d54dffd9d , build time : Thu, 11 Feb 2021 23:38:00 UTC
  
linux-aws-docs-4.19.174-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
9ca9ab6477400687df9780e5a60d18bd284a057618dc4066a2ef248793893290 , build time : Thu, 11 Feb 2021 23:38:00 UTC
  
linux-aws-sound-4.19.174-1.ph3.x86_64.rpm | size : 244K , sha256 : 
88f2d0e61587c780e09ae404af748e12bb8a08f1b3824db8711a8df5bd322849 , build time : Thu, 11 Feb 2021 23:38:00 UTC
  
linux-aws-drivers-gpu-4.19.174-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
1aa23bb0073c96f62e12134f1416e2963e297d23de10e032b842cd606f34662c , build time : Thu, 11 Feb 2021 23:38:00 UTC
  
linux-aws-hmacgen-4.19.174-1.ph3.x86_64.rpm | size : 24K , sha256 : 
b00034aab1184a1c4ffe90a492f8f04cef4244888b3e1ca2a5e5de8b9e02b22b , build time : Thu, 11 Feb 2021 23:38:00 UTC
  
linux-aws-oprofile-4.19.174-1.ph3.x86_64.rpm | size : 36K , sha256 : 
a63aa079157d26d11277c83d3278c36849b0b9fa90c827700dbb670c2778efeb , build time : Thu, 11 Feb 2021 23:38:00 UTC
  
linux-aws-devel-4.19.174-1.ph3.x86_64.rpm | size : 16M , sha256 : 
51d0ec01a5fb6b499be4102455a73dc622e646eba458f81e221293428cabec10 , build time : Thu, 11 Feb 2021 23:38:00 UTC
  
linux-aws-4.19.174-1.ph3.x86_64.rpm | size : 17M , sha256 : 
f44a494516aee9928721915732ee9525486eec0b734dc67c093a166d54dffd9d , build time : Thu, 11 Feb 2021 23:38:00 UTC
  
linux-aws-docs-4.19.174-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
9ca9ab6477400687df9780e5a60d18bd284a057618dc4066a2ef248793893290 , build time : Thu, 11 Feb 2021 23:38:00 UTC
