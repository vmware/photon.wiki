



# Moderate Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2020-0065
  
Type            : Security
  
Severity        : ['Moderate']
  
Issue date      : 2020-03-04
  
Affected Release: 3.0

## Details
  
Updates of ['cloud-init', 'linux-aws', 'linux-esx', 'linux', 'linux-secure'] packages of Photon OS have been released.
## Affected Packages

### Moderate
  
cloud-init - ['[CVE-2020-8631](https://nvd.nist.gov/vuln/detail/CVE-2020-8631)']
  
linux-aws - ['[CVE-2019-16234](https://nvd.nist.gov/vuln/detail/CVE-2019-16234)']
  
linux-esx - ['[CVE-2019-16234](https://nvd.nist.gov/vuln/detail/CVE-2019-16234)']
  
linux - ['[CVE-2019-16234](https://nvd.nist.gov/vuln/detail/CVE-2019-16234)']
  
linux-secure - ['[CVE-2019-16234](https://nvd.nist.gov/vuln/detail/CVE-2019-16234)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-aws', 'linux-esx', 'linux', 'linux-secure'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
cloud-init-19.1-6.ph3.noarch.rpm | size : 1.2M , sha256 : 
4f3c09b5b318d43f38552135fbcd56df15242f40652492195e51c81ec303d5d6 , build time : Tue, 03 Mar 2020 03:15:55 UTC
  
linux-aws-4.19.97-4.ph3.x86_64.rpm | size : 17M , sha256 : 
3b9a73a42764b1eb050db533d2a5e0afea6986fe633cf721f4833fae45c77c2c , build time : Tue, 03 Mar 2020 03:54:26 UTC
  
linux-aws-oprofile-4.19.97-4.ph3.x86_64.rpm | size : 32K , sha256 : 
ef5389905503a9dea7060e4e02f6506a14e20d0978dd0d055d95cfdc26c8a789 , build time : Tue, 03 Mar 2020 03:54:26 UTC
  
linux-aws-drivers-gpu-4.19.97-4.ph3.x86_64.rpm | size : 1.5M , sha256 : 
d209961d20c8555188e81b585f28a2c3b9215b1cac7063c4fbc17e11f4949186 , build time : Tue, 03 Mar 2020 03:54:26 UTC
  
linux-aws-docs-4.19.97-4.ph3.x86_64.rpm | size : 8.2M , sha256 : 
43b14bf5858885fabed476a5c0ac4ddffc0dc33036bc0189f0736d340cb28090 , build time : Tue, 03 Mar 2020 03:54:26 UTC
  
linux-aws-debuginfo-4.19.97-4.ph3.x86_64.rpm | size : 468M , sha256 : 
c73df4dd676483940591efe76278c78888ed9c1a32fda354f65200303850d44f , build time : Tue, 03 Mar 2020 03:54:26 UTC
  
linux-aws-devel-4.19.97-4.ph3.x86_64.rpm | size : 16M , sha256 : 
6b704d75ac97335c7d86e2e49e1aff7f5f3fb6af0346d93685813eafb8057b91 , build time : Tue, 03 Mar 2020 03:54:26 UTC
  
linux-aws-sound-4.19.97-4.ph3.x86_64.rpm | size : 240K , sha256 : 
17c56628ff3efef1e9143095cd5f23ca38529f672ce97d20c7ff668fe5888b73 , build time : Tue, 03 Mar 2020 03:54:26 UTC
  
linux-aws-hmacgen-4.19.97-4.ph3.x86_64.rpm | size : 20K , sha256 : 
5fd03e7e2c6d592b0e7263c99bdbea076df113fdf742e499c78c9b1a8c14e7b7 , build time : Tue, 03 Mar 2020 03:54:26 UTC
  
linux-esx-docs-4.19.97-5.ph3.x86_64.rpm | size : 8.2M , sha256 : 
04e66e88b449b096bde33d43cf6799b2391551811bde57232a040b688c1f967e , build time : Tue, 03 Mar 2020 03:50:18 UTC
  
linux-esx-debuginfo-4.19.97-5.ph3.x86_64.rpm | size : 248M , sha256 : 
a2d9180d962fbb0d00ee48df7a4dbbd7c51f6b9009443a9304552b181a9e08dd , build time : Tue, 03 Mar 2020 03:50:18 UTC
  
linux-esx-hmacgen-4.19.97-5.ph3.x86_64.rpm | size : 28K , sha256 : 
734eb508a8988772e77ad786fa58aa9152839ac7789ab4d971f609f59c8334cb , build time : Tue, 03 Mar 2020 03:50:18 UTC
  
linux-esx-4.19.97-5.ph3.x86_64.rpm | size : 9.7M , sha256 : 
21642c49730b594711e2398c6e6cf5b967eff7f409e49fd0610c5a6ccfbe6ea4 , build time : Tue, 03 Mar 2020 04:46:10 UTC
  
linux-esx-devel-4.19.97-5.ph3.x86_64.rpm | size : 12M , sha256 : 
24f610e7eabf4a2cd10a66d9c5ea7fa7d429cac9c9afe97483dc43952bbe0d2a , build time : Tue, 03 Mar 2020 03:50:18 UTC
  
linux-aws-debuginfo-4.19.97-5.ph3.x86_64.rpm | size : 468M , sha256 : 
f4dcc336f6de56c1f78d5ab2a925bcad61b70b9c062b8e2e246ca14a2fe9b54a , build time : Mon, 09 Mar 2020 02:53:46 UTC
  
linux-tools-4.19.97-5.ph3.x86_64.rpm | size : 9.7M , sha256 : 
9519aa086170415994f8fa9b3469f0a3b511779b088d0adb009731f8b4a9eabf , build time : Tue, 03 Mar 2020 03:57:11 UTC
  
linux-debuginfo-4.19.97-5.ph3.x86_64.rpm | size : 573M , sha256 : 
afbe98a7e2c6745ee2e72b8a3687e842cca84d02ebfaeddda26a2a427a480706 , build time : Tue, 03 Mar 2020 03:57:11 UTC
  
linux-secure-4.19.97-5.ph3.x86_64.rpm | size : 23M , sha256 : 
fcc2e8b5f7950d3d1392bed07c05e7a333047ec5be4e1a72580420ddea97f410 , build time : Mon, 09 Mar 2020 03:43:10 UTC
  
linux-drivers-gpu-4.19.97-5.ph3.x86_64.rpm | size : 1.5M , sha256 : 
eadc8b0634142c4df640984ed3a43134f18aa6e2525eead56a2f537a34415767 , build time : Tue, 03 Mar 2020 03:57:11 UTC
  
linux-hmacgen-4.19.97-5.ph3.x86_64.rpm | size : 32K , sha256 : 
8da5e1a7bfb2994d7a352bf64e4a33533dee4088bd8e22b52bf4e37d4e916be0 , build time : Tue, 03 Mar 2020 03:57:11 UTC
  
linux-secure-devel-4.19.97-5.ph3.x86_64.rpm | size : 13M , sha256 : 
4e59c83f0b109ecf225abd655a5e02c05f4d8819cfb01f2e761dfbbe00df9638 , build time : Mon, 09 Mar 2020 02:50:05 UTC
  
linux-aws-sound-4.19.97-5.ph3.x86_64.rpm | size : 240K , sha256 : 
911eb0c3686694f8e80977c7e9fd0bcac04841ff649362244abf81852e06e98f , build time : Mon, 09 Mar 2020 02:53:46 UTC
  
linux-aws-4.19.97-5.ph3.x86_64.rpm | size : 17M , sha256 : 
b9a644d2d5396254582454586550a6f28e1dfce5904e40a26794b12deed4b5af , build time : Mon, 09 Mar 2020 02:53:46 UTC
  
linux-oprofile-4.19.97-5.ph3.x86_64.rpm | size : 48K , sha256 : 
22ff1e42bb8deedfe0be9efbed58c6c7f8b58da434d1a451be2f5d10e2970499 , build time : Tue, 03 Mar 2020 03:57:11 UTC
  
linux-esx-docs-4.19.97-5.ph3.x86_64.rpm | size : 8.2M , sha256 : 
04e66e88b449b096bde33d43cf6799b2391551811bde57232a040b688c1f967e , build time : Tue, 03 Mar 2020 03:50:18 UTC
  
linux-devel-4.19.97-5.ph3.x86_64.rpm | size : 13M , sha256 : 
2501b1d77692eb96b17672d18c9f07612b5dd5850967a27b7a279c93b3520738 , build time : Tue, 03 Mar 2020 03:57:11 UTC
  
linux-secure-hmacgen-4.19.97-5.ph3.x86_64.rpm | size : 24K , sha256 : 
1be6f3a776e1a6ea577adc698c15b1f423fecf39ce3e61f19ddff2c9f4a65971 , build time : Mon, 09 Mar 2020 02:50:05 UTC
  
linux-aws-oprofile-4.19.97-5.ph3.x86_64.rpm | size : 32K , sha256 : 
d41a38c500abe69bba94597596d47f28c7dc658ec35953709c41a89619d18e21 , build time : Mon, 09 Mar 2020 02:53:46 UTC
  
linux-4.19.97-5.ph3.x86_64.rpm | size : 22M , sha256 : 33596cdf53808df9c65617208d3810682dfa152096b0c53818341979d746bfc6 
, build time : Tue, 03 Mar 2020 04:45:17 UTC
  
linux-aws-devel-4.19.97-5.ph3.x86_64.rpm | size : 16M , sha256 : 
5efea125d6e26c2b819dfbe1ab3cc2d39a3f97253311aa533d5db291d59787e3 , build time : Mon, 09 Mar 2020 02:53:46 UTC
  
linux-docs-4.19.97-5.ph3.x86_64.rpm | size : 8.2M , sha256 : 
2384a34e1734f5d701cde6cd63fa9293d95eaf416ef99cfbb5530f4cd07ac771 , build time : Tue, 03 Mar 2020 03:57:11 UTC
  
linux-aws-drivers-gpu-4.19.97-5.ph3.x86_64.rpm | size : 1.5M , sha256 : 
fd0632fe7547914ba2dd2d686516f0d238be7b50b3a3f9609ac8777c77c318f9 , build time : Mon, 09 Mar 2020 02:53:46 UTC
  
linux-esx-debuginfo-4.19.97-5.ph3.x86_64.rpm | size : 248M , sha256 : 
a2d9180d962fbb0d00ee48df7a4dbbd7c51f6b9009443a9304552b181a9e08dd , build time : Tue, 03 Mar 2020 03:50:18 UTC
  
linux-secure-debuginfo-4.19.97-5.ph3.x86_64.rpm | size : 204M , sha256 : 
fc8c04e06c11793a855d0b7072f88d2c94e5c7cb3c66464bf0ac1e30d31a1441 , build time : Mon, 09 Mar 2020 02:50:05 UTC
  
linux-esx-4.19.97-5.ph3.x86_64.rpm | size : 9.7M , sha256 : 
21642c49730b594711e2398c6e6cf5b967eff7f409e49fd0610c5a6ccfbe6ea4 , build time : Tue, 03 Mar 2020 04:46:10 UTC
  
linux-aws-docs-4.19.97-5.ph3.x86_64.rpm | size : 8.2M , sha256 : 
145a2ed4dfacaa7da3eaba3bbd0b10a83232938e8654eae254a8e46698b1dd40 , build time : Mon, 09 Mar 2020 02:53:46 UTC
  
linux-secure-lkcm-4.19.97-5.ph3.x86_64.rpm | size : 28K , sha256 : 
d39d3f7854941f1b29e23e50f9fae69112d1017bb63a4bcb8729d220a0d4c43e , build time : Mon, 09 Mar 2020 02:50:05 UTC
  
linux-aws-hmacgen-4.19.97-5.ph3.x86_64.rpm | size : 20K , sha256 : 
2331a9aa46d9f3b4ba0950b11f30ce0f5eda43743a88bb609a16aa2c9590f0f4 , build time : Mon, 09 Mar 2020 02:53:46 UTC
  
linux-esx-hmacgen-4.19.97-5.ph3.x86_64.rpm | size : 28K , sha256 : 
734eb508a8988772e77ad786fa58aa9152839ac7789ab4d971f609f59c8334cb , build time : Tue, 03 Mar 2020 03:50:18 UTC
  
linux-esx-devel-4.19.97-5.ph3.x86_64.rpm | size : 12M , sha256 : 
24f610e7eabf4a2cd10a66d9c5ea7fa7d429cac9c9afe97483dc43952bbe0d2a , build time : Tue, 03 Mar 2020 03:50:18 UTC
  
linux-secure-docs-4.19.97-5.ph3.x86_64.rpm | size : 8.2M , sha256 : 
1fa6b9e3170ae5abfeba2fc95d4215b02840596b3088d1100acb1fa4bfd38894 , build time : Mon, 09 Mar 2020 02:50:05 UTC
  
linux-drivers-sound-4.19.97-5.ph3.x86_64.rpm | size : 536K , sha256 : 
47abd17ecef6dcf919636eaf1ed4ba934df40189d5d27822ee944fcfdd9114f9 , build time : Tue, 03 Mar 2020 03:57:11 UTC
  
linux-secure-4.19.97-4.ph3.x86_64.rpm | size : 23M , sha256 : 
ea5c478f8cc65cabf9f42703d72c7db4175f1e4cb3c8d38f68f7a1b5c8334abf , build time : Tue, 03 Mar 2020 04:45:26 UTC
  
linux-secure-lkcm-4.19.97-4.ph3.x86_64.rpm | size : 28K , sha256 : 
44cc9e65ce6622e6ed7df1d851bfb44ccb93392f77b04f11d8070dfc4065ed36 , build time : Tue, 03 Mar 2020 03:53:56 UTC
  
linux-secure-hmacgen-4.19.97-4.ph3.x86_64.rpm | size : 24K , sha256 : 
20c717626d93d1b4213af29970d843cba9c3397d9db78828deb9e6d4ba3e0801 , build time : Tue, 03 Mar 2020 03:53:56 UTC
  
linux-secure-debuginfo-4.19.97-4.ph3.x86_64.rpm | size : 204M , sha256 : 
74c9ba98b415f44a8a36e4de4a613c148543eb573383425b51814a439d877d90 , build time : Tue, 03 Mar 2020 03:53:56 UTC
  
linux-secure-devel-4.19.97-4.ph3.x86_64.rpm | size : 13M , sha256 : 
08a2b4d3ff64749d89f004fc9eabf012968615f975f160ab9c86e564adf35ebc , build time : Tue, 03 Mar 2020 03:53:56 UTC
  
linux-secure-docs-4.19.97-4.ph3.x86_64.rpm | size : 8.2M , sha256 : 
6f426a8ea0b6952394e5b47098f8bcd64ba5759e91df408f5bba27577b8bb219 , build time : Tue, 03 Mar 2020 03:53:56 UTC
