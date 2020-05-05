# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2020-3.0-0065    
Type : Security   
Severity : {'Moderate', 'Important'}    
Issued on : 2020-03-03   
Affected Versions : Photon OS 3.0    
   
## Details   
An update of {'linux-esx', 'cloud-init', 'linux-aws', 'linux-secure', 'linux'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
linux-esx - ['[CVE-2019-16234](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-16234)']    
linux-aws - ['[CVE-2019-16234](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-16234)']    
linux - ['[CVE-2019-16234](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-16234)']    
linux-secure - ['[CVE-2019-16234](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-16234)']    
### Moderate    
cloud-init - ['[CVE-2020-8631](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-8631)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux-esx', 'linux-aws', 'linux-secure', 'linux'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-esx-hmacgen-4.19.97-5.ph3.x86_64.rpm , sha256 : 734eb508a8988772e77ad786fa58aa9152839ac7789ab4d971f609f59c8334cb , size : 27K , build_date : Tue, 03 Mar 2020 03:50:18 UTC    
linux-esx-4.19.97-5.ph3.x86_64.rpm , sha256 : 21642c49730b594711e2398c6e6cf5b967eff7f409e49fd0610c5a6ccfbe6ea4 , size : 9.7M , build_date : Tue, 03 Mar 2020 04:46:10 UTC    
linux-esx-debuginfo-4.19.97-5.ph3.x86_64.rpm , sha256 : a2d9180d962fbb0d00ee48df7a4dbbd7c51f6b9009443a9304552b181a9e08dd , size : 248M , build_date : Tue, 03 Mar 2020 03:50:18 UTC    
linux-esx-docs-4.19.97-5.ph3.x86_64.rpm , sha256 : 04e66e88b449b096bde33d43cf6799b2391551811bde57232a040b688c1f967e , size : 8.2M , build_date : Tue, 03 Mar 2020 03:50:18 UTC    
linux-esx-devel-4.19.97-5.ph3.x86_64.rpm , sha256 : 24f610e7eabf4a2cd10a66d9c5ea7fa7d429cac9c9afe97483dc43952bbe0d2a , size : 12M , build_date : Tue, 03 Mar 2020 03:50:18 UTC    
linux-esx-hmacgen-4.19.97-5.ph3.x86_64.rpm , sha256 : 734eb508a8988772e77ad786fa58aa9152839ac7789ab4d971f609f59c8334cb , size : 27K , build_date : Tue, 03 Mar 2020 03:50:18 UTC    
linux-esx-4.19.97-5.ph3.x86_64.rpm , sha256 : 21642c49730b594711e2398c6e6cf5b967eff7f409e49fd0610c5a6ccfbe6ea4 , size : 9.7M , build_date : Tue, 03 Mar 2020 04:46:10 UTC    
linux-esx-debuginfo-4.19.97-5.ph3.x86_64.rpm , sha256 : a2d9180d962fbb0d00ee48df7a4dbbd7c51f6b9009443a9304552b181a9e08dd , size : 248M , build_date : Tue, 03 Mar 2020 03:50:18 UTC    
linux-esx-docs-4.19.97-5.ph3.x86_64.rpm , sha256 : 04e66e88b449b096bde33d43cf6799b2391551811bde57232a040b688c1f967e , size : 8.2M , build_date : Tue, 03 Mar 2020 03:50:18 UTC    
linux-esx-devel-4.19.97-5.ph3.x86_64.rpm , sha256 : 24f610e7eabf4a2cd10a66d9c5ea7fa7d429cac9c9afe97483dc43952bbe0d2a , size : 12M , build_date : Tue, 03 Mar 2020 03:50:18 UTC    
cloud-init-19.1-6.ph3.noarch.rpm , sha256 : 4f3c09b5b318d43f38552135fbcd56df15242f40652492195e51c81ec303d5d6 , size : 1.2M , build_date : Tue, 03 Mar 2020 03:15:55 UTC    
cloud-init-19.1-6.ph3.noarch.rpm , sha256 : 4f3c09b5b318d43f38552135fbcd56df15242f40652492195e51c81ec303d5d6 , size : 1.2M , build_date : Tue, 03 Mar 2020 03:15:55 UTC    
linux-aws-oprofile-4.19.97-4.ph3.x86_64.rpm , sha256 : ef5389905503a9dea7060e4e02f6506a14e20d0978dd0d055d95cfdc26c8a789 , size : 32K , build_date : Tue, 03 Mar 2020 03:54:26 UTC    
linux-aws-sound-4.19.97-4.ph3.x86_64.rpm , sha256 : 17c56628ff3efef1e9143095cd5f23ca38529f672ce97d20c7ff668fe5888b73 , size : 239K , build_date : Tue, 03 Mar 2020 03:54:26 UTC    
linux-aws-docs-4.19.97-4.ph3.x86_64.rpm , sha256 : 43b14bf5858885fabed476a5c0ac4ddffc0dc33036bc0189f0736d340cb28090 , size : 8.2M , build_date : Tue, 03 Mar 2020 03:54:26 UTC    
linux-aws-devel-4.19.97-4.ph3.x86_64.rpm , sha256 : 6b704d75ac97335c7d86e2e49e1aff7f5f3fb6af0346d93685813eafb8057b91 , size : 16M , build_date : Tue, 03 Mar 2020 03:54:26 UTC    
linux-aws-debuginfo-4.19.97-4.ph3.x86_64.rpm , sha256 : c73df4dd676483940591efe76278c78888ed9c1a32fda354f65200303850d44f , size : 468M , build_date : Tue, 03 Mar 2020 03:54:26 UTC    
linux-aws-drivers-gpu-4.19.97-4.ph3.x86_64.rpm , sha256 : d209961d20c8555188e81b585f28a2c3b9215b1cac7063c4fbc17e11f4949186 , size : 1.5M , build_date : Tue, 03 Mar 2020 03:54:26 UTC    
linux-aws-4.19.97-4.ph3.x86_64.rpm , sha256 : 3b9a73a42764b1eb050db533d2a5e0afea6986fe633cf721f4833fae45c77c2c , size : 17M , build_date : Tue, 03 Mar 2020 03:54:26 UTC    
linux-aws-hmacgen-4.19.97-4.ph3.x86_64.rpm , sha256 : 5fd03e7e2c6d592b0e7263c99bdbea076df113fdf742e499c78c9b1a8c14e7b7 , size : 17K , build_date : Tue, 03 Mar 2020 03:54:26 UTC    
linux-aws-oprofile-4.19.97-4.ph3.x86_64.rpm , sha256 : ef5389905503a9dea7060e4e02f6506a14e20d0978dd0d055d95cfdc26c8a789 , size : 32K , build_date : Tue, 03 Mar 2020 03:54:26 UTC    
linux-aws-sound-4.19.97-4.ph3.x86_64.rpm , sha256 : 17c56628ff3efef1e9143095cd5f23ca38529f672ce97d20c7ff668fe5888b73 , size : 239K , build_date : Tue, 03 Mar 2020 03:54:26 UTC    
linux-aws-docs-4.19.97-4.ph3.x86_64.rpm , sha256 : 43b14bf5858885fabed476a5c0ac4ddffc0dc33036bc0189f0736d340cb28090 , size : 8.2M , build_date : Tue, 03 Mar 2020 03:54:26 UTC    
linux-aws-devel-4.19.97-4.ph3.x86_64.rpm , sha256 : 6b704d75ac97335c7d86e2e49e1aff7f5f3fb6af0346d93685813eafb8057b91 , size : 16M , build_date : Tue, 03 Mar 2020 03:54:26 UTC    
linux-aws-debuginfo-4.19.97-4.ph3.x86_64.rpm , sha256 : c73df4dd676483940591efe76278c78888ed9c1a32fda354f65200303850d44f , size : 468M , build_date : Tue, 03 Mar 2020 03:54:26 UTC    
linux-aws-drivers-gpu-4.19.97-4.ph3.x86_64.rpm , sha256 : d209961d20c8555188e81b585f28a2c3b9215b1cac7063c4fbc17e11f4949186 , size : 1.5M , build_date : Tue, 03 Mar 2020 03:54:26 UTC    
linux-aws-4.19.97-4.ph3.x86_64.rpm , sha256 : 3b9a73a42764b1eb050db533d2a5e0afea6986fe633cf721f4833fae45c77c2c , size : 17M , build_date : Tue, 03 Mar 2020 03:54:26 UTC    
linux-aws-hmacgen-4.19.97-4.ph3.x86_64.rpm , sha256 : 5fd03e7e2c6d592b0e7263c99bdbea076df113fdf742e499c78c9b1a8c14e7b7 , size : 17K , build_date : Tue, 03 Mar 2020 03:54:26 UTC    
linux-secure-debuginfo-4.19.97-4.ph3.x86_64.rpm , sha256 : 74c9ba98b415f44a8a36e4de4a613c148543eb573383425b51814a439d877d90 , size : 204M , build_date : Tue, 03 Mar 2020 03:53:56 UTC    
linux-secure-hmacgen-4.19.97-4.ph3.x86_64.rpm , sha256 : 20c717626d93d1b4213af29970d843cba9c3397d9db78828deb9e6d4ba3e0801 , size : 23K , build_date : Tue, 03 Mar 2020 03:53:56 UTC    
linux-secure-4.19.97-4.ph3.x86_64.rpm , sha256 : ea5c478f8cc65cabf9f42703d72c7db4175f1e4cb3c8d38f68f7a1b5c8334abf , size : 23M , build_date : Tue, 03 Mar 2020 04:45:26 UTC    
linux-secure-lkcm-4.19.97-4.ph3.x86_64.rpm , sha256 : 44cc9e65ce6622e6ed7df1d851bfb44ccb93392f77b04f11d8070dfc4065ed36 , size : 26K , build_date : Tue, 03 Mar 2020 03:53:56 UTC    
linux-secure-docs-4.19.97-4.ph3.x86_64.rpm , sha256 : 6f426a8ea0b6952394e5b47098f8bcd64ba5759e91df408f5bba27577b8bb219 , size : 8.2M , build_date : Tue, 03 Mar 2020 03:53:56 UTC    
linux-secure-devel-4.19.97-4.ph3.x86_64.rpm , sha256 : 08a2b4d3ff64749d89f004fc9eabf012968615f975f160ab9c86e564adf35ebc , size : 13M , build_date : Tue, 03 Mar 2020 03:53:56 UTC    
linux-secure-debuginfo-4.19.97-4.ph3.x86_64.rpm , sha256 : 74c9ba98b415f44a8a36e4de4a613c148543eb573383425b51814a439d877d90 , size : 204M , build_date : Tue, 03 Mar 2020 03:53:56 UTC    
linux-secure-hmacgen-4.19.97-4.ph3.x86_64.rpm , sha256 : 20c717626d93d1b4213af29970d843cba9c3397d9db78828deb9e6d4ba3e0801 , size : 23K , build_date : Tue, 03 Mar 2020 03:53:56 UTC    
linux-secure-4.19.97-4.ph3.x86_64.rpm , sha256 : ea5c478f8cc65cabf9f42703d72c7db4175f1e4cb3c8d38f68f7a1b5c8334abf , size : 23M , build_date : Tue, 03 Mar 2020 04:45:26 UTC    
linux-secure-lkcm-4.19.97-4.ph3.x86_64.rpm , sha256 : 44cc9e65ce6622e6ed7df1d851bfb44ccb93392f77b04f11d8070dfc4065ed36 , size : 26K , build_date : Tue, 03 Mar 2020 03:53:56 UTC    
linux-secure-docs-4.19.97-4.ph3.x86_64.rpm , sha256 : 6f426a8ea0b6952394e5b47098f8bcd64ba5759e91df408f5bba27577b8bb219 , size : 8.2M , build_date : Tue, 03 Mar 2020 03:53:56 UTC    
linux-secure-devel-4.19.97-4.ph3.x86_64.rpm , sha256 : 08a2b4d3ff64749d89f004fc9eabf012968615f975f160ab9c86e564adf35ebc , size : 13M , build_date : Tue, 03 Mar 2020 03:53:56 UTC    
linux-aws-oprofile-4.19.97-4.ph3.x86_64.rpm , sha256 : ef5389905503a9dea7060e4e02f6506a14e20d0978dd0d055d95cfdc26c8a789 , size : 32K , build_date : Tue, 03 Mar 2020 03:54:26 UTC    
linux-esx-hmacgen-4.19.97-5.ph3.x86_64.rpm , sha256 : 734eb508a8988772e77ad786fa58aa9152839ac7789ab4d971f609f59c8334cb , size : 27K , build_date : Tue, 03 Mar 2020 03:50:18 UTC    
linux-hmacgen-4.19.97-5.ph3.x86_64.rpm , sha256 : 8da5e1a7bfb2994d7a352bf64e4a33533dee4088bd8e22b52bf4e37d4e916be0 , size : 32K , build_date : Tue, 03 Mar 2020 03:57:11 UTC    
linux-secure-debuginfo-4.19.97-4.ph3.x86_64.rpm , sha256 : 74c9ba98b415f44a8a36e4de4a613c148543eb573383425b51814a439d877d90 , size : 204M , build_date : Tue, 03 Mar 2020 03:53:56 UTC    
linux-secure-hmacgen-4.19.97-4.ph3.x86_64.rpm , sha256 : 20c717626d93d1b4213af29970d843cba9c3397d9db78828deb9e6d4ba3e0801 , size : 23K , build_date : Tue, 03 Mar 2020 03:53:56 UTC    
linux-aws-sound-4.19.97-4.ph3.x86_64.rpm , sha256 : 17c56628ff3efef1e9143095cd5f23ca38529f672ce97d20c7ff668fe5888b73 , size : 239K , build_date : Tue, 03 Mar 2020 03:54:26 UTC    
linux-esx-4.19.97-5.ph3.x86_64.rpm , sha256 : 21642c49730b594711e2398c6e6cf5b967eff7f409e49fd0610c5a6ccfbe6ea4 , size : 9.7M , build_date : Tue, 03 Mar 2020 04:46:10 UTC    
linux-esx-debuginfo-4.19.97-5.ph3.x86_64.rpm , sha256 : a2d9180d962fbb0d00ee48df7a4dbbd7c51f6b9009443a9304552b181a9e08dd , size : 248M , build_date : Tue, 03 Mar 2020 03:50:18 UTC    
linux-aws-docs-4.19.97-4.ph3.x86_64.rpm , sha256 : 43b14bf5858885fabed476a5c0ac4ddffc0dc33036bc0189f0736d340cb28090 , size : 8.2M , build_date : Tue, 03 Mar 2020 03:54:26 UTC    
linux-aws-devel-4.19.97-4.ph3.x86_64.rpm , sha256 : 6b704d75ac97335c7d86e2e49e1aff7f5f3fb6af0346d93685813eafb8057b91 , size : 16M , build_date : Tue, 03 Mar 2020 03:54:26 UTC    
linux-oprofile-4.19.97-5.ph3.x86_64.rpm , sha256 : 22ff1e42bb8deedfe0be9efbed58c6c7f8b58da434d1a451be2f5d10e2970499 , size : 48K , build_date : Tue, 03 Mar 2020 03:57:11 UTC    
linux-aws-debuginfo-4.19.97-4.ph3.x86_64.rpm , sha256 : c73df4dd676483940591efe76278c78888ed9c1a32fda354f65200303850d44f , size : 468M , build_date : Tue, 03 Mar 2020 03:54:26 UTC    
linux-aws-drivers-gpu-4.19.97-4.ph3.x86_64.rpm , sha256 : d209961d20c8555188e81b585f28a2c3b9215b1cac7063c4fbc17e11f4949186 , size : 1.5M , build_date : Tue, 03 Mar 2020 03:54:26 UTC    
linux-aws-4.19.97-4.ph3.x86_64.rpm , sha256 : 3b9a73a42764b1eb050db533d2a5e0afea6986fe633cf721f4833fae45c77c2c , size : 17M , build_date : Tue, 03 Mar 2020 03:54:26 UTC    
linux-esx-docs-4.19.97-5.ph3.x86_64.rpm , sha256 : 04e66e88b449b096bde33d43cf6799b2391551811bde57232a040b688c1f967e , size : 8.2M , build_date : Tue, 03 Mar 2020 03:50:18 UTC    
linux-secure-4.19.97-4.ph3.x86_64.rpm , sha256 : ea5c478f8cc65cabf9f42703d72c7db4175f1e4cb3c8d38f68f7a1b5c8334abf , size : 23M , build_date : Tue, 03 Mar 2020 04:45:26 UTC    
linux-drivers-gpu-4.19.97-5.ph3.x86_64.rpm , sha256 : eadc8b0634142c4df640984ed3a43134f18aa6e2525eead56a2f537a34415767 , size : 1.5M , build_date : Tue, 03 Mar 2020 03:57:11 UTC    
linux-secure-lkcm-4.19.97-4.ph3.x86_64.rpm , sha256 : 44cc9e65ce6622e6ed7df1d851bfb44ccb93392f77b04f11d8070dfc4065ed36 , size : 26K , build_date : Tue, 03 Mar 2020 03:53:56 UTC    
linux-drivers-sound-4.19.97-5.ph3.x86_64.rpm , sha256 : 47abd17ecef6dcf919636eaf1ed4ba934df40189d5d27822ee944fcfdd9114f9 , size : 533K , build_date : Tue, 03 Mar 2020 03:57:11 UTC    
linux-secure-docs-4.19.97-4.ph3.x86_64.rpm , sha256 : 6f426a8ea0b6952394e5b47098f8bcd64ba5759e91df408f5bba27577b8bb219 , size : 8.2M , build_date : Tue, 03 Mar 2020 03:53:56 UTC    
linux-secure-devel-4.19.97-4.ph3.x86_64.rpm , sha256 : 08a2b4d3ff64749d89f004fc9eabf012968615f975f160ab9c86e564adf35ebc , size : 13M , build_date : Tue, 03 Mar 2020 03:53:56 UTC    
linux-aws-hmacgen-4.19.97-4.ph3.x86_64.rpm , sha256 : 5fd03e7e2c6d592b0e7263c99bdbea076df113fdf742e499c78c9b1a8c14e7b7 , size : 17K , build_date : Tue, 03 Mar 2020 03:54:26 UTC    
linux-4.19.97-5.ph3.x86_64.rpm , sha256 : 33596cdf53808df9c65617208d3810682dfa152096b0c53818341979d746bfc6 , size : 22M , build_date : Tue, 03 Mar 2020 04:45:17 UTC    
linux-devel-4.19.97-5.ph3.x86_64.rpm , sha256 : 2501b1d77692eb96b17672d18c9f07612b5dd5850967a27b7a279c93b3520738 , size : 13M , build_date : Tue, 03 Mar 2020 03:57:11 UTC    
linux-tools-4.19.97-5.ph3.x86_64.rpm , sha256 : 9519aa086170415994f8fa9b3469f0a3b511779b088d0adb009731f8b4a9eabf , size : 9.7M , build_date : Tue, 03 Mar 2020 03:57:11 UTC    
linux-debuginfo-4.19.97-5.ph3.x86_64.rpm , sha256 : afbe98a7e2c6745ee2e72b8a3687e842cca84d02ebfaeddda26a2a427a480706 , size : 573M , build_date : Tue, 03 Mar 2020 03:57:11 UTC    
linux-esx-devel-4.19.97-5.ph3.x86_64.rpm , sha256 : 24f610e7eabf4a2cd10a66d9c5ea7fa7d429cac9c9afe97483dc43952bbe0d2a , size : 12M , build_date : Tue, 03 Mar 2020 03:50:18 UTC    
linux-docs-4.19.97-5.ph3.x86_64.rpm , sha256 : 2384a34e1734f5d701cde6cd63fa9293d95eaf416ef99cfbb5530f4cd07ac771 , size : 8.2M , build_date : Tue, 03 Mar 2020 03:57:11 UTC    
linux-aws-oprofile-4.19.97-4.ph3.x86_64.rpm , sha256 : ef5389905503a9dea7060e4e02f6506a14e20d0978dd0d055d95cfdc26c8a789 , size : 32K , build_date : Tue, 03 Mar 2020 03:54:26 UTC    
linux-esx-hmacgen-4.19.97-5.ph3.x86_64.rpm , sha256 : 734eb508a8988772e77ad786fa58aa9152839ac7789ab4d971f609f59c8334cb , size : 27K , build_date : Tue, 03 Mar 2020 03:50:18 UTC    
linux-hmacgen-4.19.97-5.ph3.x86_64.rpm , sha256 : 8da5e1a7bfb2994d7a352bf64e4a33533dee4088bd8e22b52bf4e37d4e916be0 , size : 32K , build_date : Tue, 03 Mar 2020 03:57:11 UTC    
linux-secure-debuginfo-4.19.97-4.ph3.x86_64.rpm , sha256 : 74c9ba98b415f44a8a36e4de4a613c148543eb573383425b51814a439d877d90 , size : 204M , build_date : Tue, 03 Mar 2020 03:53:56 UTC    
linux-secure-hmacgen-4.19.97-4.ph3.x86_64.rpm , sha256 : 20c717626d93d1b4213af29970d843cba9c3397d9db78828deb9e6d4ba3e0801 , size : 23K , build_date : Tue, 03 Mar 2020 03:53:56 UTC    
linux-aws-sound-4.19.97-4.ph3.x86_64.rpm , sha256 : 17c56628ff3efef1e9143095cd5f23ca38529f672ce97d20c7ff668fe5888b73 , size : 239K , build_date : Tue, 03 Mar 2020 03:54:26 UTC    
linux-esx-4.19.97-5.ph3.x86_64.rpm , sha256 : 21642c49730b594711e2398c6e6cf5b967eff7f409e49fd0610c5a6ccfbe6ea4 , size : 9.7M , build_date : Tue, 03 Mar 2020 04:46:10 UTC    
linux-esx-debuginfo-4.19.97-5.ph3.x86_64.rpm , sha256 : a2d9180d962fbb0d00ee48df7a4dbbd7c51f6b9009443a9304552b181a9e08dd , size : 248M , build_date : Tue, 03 Mar 2020 03:50:18 UTC    
linux-aws-docs-4.19.97-4.ph3.x86_64.rpm , sha256 : 43b14bf5858885fabed476a5c0ac4ddffc0dc33036bc0189f0736d340cb28090 , size : 8.2M , build_date : Tue, 03 Mar 2020 03:54:26 UTC    
linux-aws-devel-4.19.97-4.ph3.x86_64.rpm , sha256 : 6b704d75ac97335c7d86e2e49e1aff7f5f3fb6af0346d93685813eafb8057b91 , size : 16M , build_date : Tue, 03 Mar 2020 03:54:26 UTC    
linux-oprofile-4.19.97-5.ph3.x86_64.rpm , sha256 : 22ff1e42bb8deedfe0be9efbed58c6c7f8b58da434d1a451be2f5d10e2970499 , size : 48K , build_date : Tue, 03 Mar 2020 03:57:11 UTC    
linux-aws-debuginfo-4.19.97-4.ph3.x86_64.rpm , sha256 : c73df4dd676483940591efe76278c78888ed9c1a32fda354f65200303850d44f , size : 468M , build_date : Tue, 03 Mar 2020 03:54:26 UTC    
linux-aws-drivers-gpu-4.19.97-4.ph3.x86_64.rpm , sha256 : d209961d20c8555188e81b585f28a2c3b9215b1cac7063c4fbc17e11f4949186 , size : 1.5M , build_date : Tue, 03 Mar 2020 03:54:26 UTC    
linux-aws-4.19.97-4.ph3.x86_64.rpm , sha256 : 3b9a73a42764b1eb050db533d2a5e0afea6986fe633cf721f4833fae45c77c2c , size : 17M , build_date : Tue, 03 Mar 2020 03:54:26 UTC    
linux-esx-docs-4.19.97-5.ph3.x86_64.rpm , sha256 : 04e66e88b449b096bde33d43cf6799b2391551811bde57232a040b688c1f967e , size : 8.2M , build_date : Tue, 03 Mar 2020 03:50:18 UTC    
linux-secure-4.19.97-4.ph3.x86_64.rpm , sha256 : ea5c478f8cc65cabf9f42703d72c7db4175f1e4cb3c8d38f68f7a1b5c8334abf , size : 23M , build_date : Tue, 03 Mar 2020 04:45:26 UTC    
linux-drivers-gpu-4.19.97-5.ph3.x86_64.rpm , sha256 : eadc8b0634142c4df640984ed3a43134f18aa6e2525eead56a2f537a34415767 , size : 1.5M , build_date : Tue, 03 Mar 2020 03:57:11 UTC    
linux-secure-lkcm-4.19.97-4.ph3.x86_64.rpm , sha256 : 44cc9e65ce6622e6ed7df1d851bfb44ccb93392f77b04f11d8070dfc4065ed36 , size : 26K , build_date : Tue, 03 Mar 2020 03:53:56 UTC    
linux-drivers-sound-4.19.97-5.ph3.x86_64.rpm , sha256 : 47abd17ecef6dcf919636eaf1ed4ba934df40189d5d27822ee944fcfdd9114f9 , size : 533K , build_date : Tue, 03 Mar 2020 03:57:11 UTC    
linux-secure-docs-4.19.97-4.ph3.x86_64.rpm , sha256 : 6f426a8ea0b6952394e5b47098f8bcd64ba5759e91df408f5bba27577b8bb219 , size : 8.2M , build_date : Tue, 03 Mar 2020 03:53:56 UTC    
linux-secure-devel-4.19.97-4.ph3.x86_64.rpm , sha256 : 08a2b4d3ff64749d89f004fc9eabf012968615f975f160ab9c86e564adf35ebc , size : 13M , build_date : Tue, 03 Mar 2020 03:53:56 UTC    
linux-aws-hmacgen-4.19.97-4.ph3.x86_64.rpm , sha256 : 5fd03e7e2c6d592b0e7263c99bdbea076df113fdf742e499c78c9b1a8c14e7b7 , size : 17K , build_date : Tue, 03 Mar 2020 03:54:26 UTC    
linux-4.19.97-5.ph3.x86_64.rpm , sha256 : 33596cdf53808df9c65617208d3810682dfa152096b0c53818341979d746bfc6 , size : 22M , build_date : Tue, 03 Mar 2020 04:45:17 UTC    
linux-devel-4.19.97-5.ph3.x86_64.rpm , sha256 : 2501b1d77692eb96b17672d18c9f07612b5dd5850967a27b7a279c93b3520738 , size : 13M , build_date : Tue, 03 Mar 2020 03:57:11 UTC    
linux-tools-4.19.97-5.ph3.x86_64.rpm , sha256 : 9519aa086170415994f8fa9b3469f0a3b511779b088d0adb009731f8b4a9eabf , size : 9.7M , build_date : Tue, 03 Mar 2020 03:57:11 UTC    
linux-debuginfo-4.19.97-5.ph3.x86_64.rpm , sha256 : afbe98a7e2c6745ee2e72b8a3687e842cca84d02ebfaeddda26a2a427a480706 , size : 573M , build_date : Tue, 03 Mar 2020 03:57:11 UTC    
linux-esx-devel-4.19.97-5.ph3.x86_64.rpm , sha256 : 24f610e7eabf4a2cd10a66d9c5ea7fa7d429cac9c9afe97483dc43952bbe0d2a , size : 12M , build_date : Tue, 03 Mar 2020 03:50:18 UTC    
linux-docs-4.19.97-5.ph3.x86_64.rpm , sha256 : 2384a34e1734f5d701cde6cd63fa9293d95eaf416ef99cfbb5530f4cd07ac771 , size : 8.2M , build_date : Tue, 03 Mar 2020 03:57:11 UTC    

