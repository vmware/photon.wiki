# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-3.0-0030    
Type : Security   
Severity : {'Important', 'Critical'}    
Issued on : 2019-09-23   
Affected Versions : Photon OS 3.0    
   
## Details   
An update of {'linux-secure', 'linux-esx', 'python3', 'linux', 'linux-aws', 'sqlite'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
linux-secure - ['[CVE-2019-15902](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15902)']    
linux-aws - ['[CVE-2019-15902](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15902)']    
linux-esx - ['[CVE-2019-15902](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15902)']    
linux - ['[CVE-2019-15902](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15902)']    
### Important    
python3 - ['[CVE-2019-16056](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-16056)']    
sqlite - ['[CVE-2019-16168](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-16168)']    
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux-secure', 'linux-esx', 'linux', 'linux-aws'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-secure-docs-4.19.72-1.ph3.x86_64.rpm , sha256 : 6c1121648c6219d0e3dcd348e72c384bd08707e118e9651b21e11351b817e022 , size : 8.2M , build_date : Sat, 21 Sep 2019 00:31:09 UTC    
linux-secure-4.19.72-1.ph3.x86_64.rpm , sha256 : 962876a95d9b321fdc41715cecd30d510aea5199ce1a7f0d501548b110db1084 , size : 23M , build_date : Sat, 21 Sep 2019 02:41:38 UTC    
linux-secure-lkcm-4.19.72-1.ph3.x86_64.rpm , sha256 : 39204bb0a6f28b17f96b17698207d2159bf0128824e666d9dc36fb76bc80153c , size : 24K , build_date : Sat, 21 Sep 2019 00:31:09 UTC    
linux-secure-devel-4.19.72-1.ph3.x86_64.rpm , sha256 : 80c953ae1d0a626c39ed2800fb40bdcbc6f51995fcbc65a5d062c1fc855c510f , size : 13M , build_date : Sat, 21 Sep 2019 00:31:09 UTC    
linux-secure-debuginfo-4.19.72-1.ph3.x86_64.rpm , sha256 : 6c8f4ab095a36c2e576d01316ec11851be03f981723242d25e496ca5fac00271 , size : 204M , build_date : Sat, 21 Sep 2019 00:31:09 UTC    
linux-esx-debuginfo-4.19.72-1.ph3.x86_64.rpm , sha256 : ed83f55bf43d85f80764b3416e6511552f52a462edb76efe2d780a270d58b24f , size : 246M , build_date : Sat, 21 Sep 2019 00:33:49 UTC    
linux-esx-devel-4.19.72-1.ph3.x86_64.rpm , sha256 : ebd1db1d94704b604282f2eba0e9f21b51dc10c55ec5e655aa1166bde2c5db9d , size : 12M , build_date : Sat, 21 Sep 2019 00:33:49 UTC    
linux-esx-docs-4.19.72-1.ph3.x86_64.rpm , sha256 : 3ba3d89f507dc001f0944d5fa7d8ae9dedf9e5888c440d81cec09ce91fe600d2 , size : 8.2M , build_date : Sat, 21 Sep 2019 00:33:49 UTC    
linux-esx-4.19.72-1.ph3.x86_64.rpm , sha256 : 6dd2cf32641e65b059b223bd0a7c67fbe51f21116e188d51a14f17945e49a6df , size : 9.7M , build_date : Sat, 21 Sep 2019 02:41:30 UTC    
python3-pip-3.7.3-3.ph3.noarch.rpm , sha256 : 6e0ac51ef4f6e66a12c208e7cc2ff5e0c53bcb8663dfed663f04eb63aa5a5dac , size : 1.3M , build_date : Fri, 20 Sep 2019 23:45:04 UTC    
python3-babel-2.6.0-3.ph3.noarch.rpm , sha256 : d5eb5e566d5c962787973b0485db3cb3abb19a7a1a880b71186e8a3ebf065207 , size : 7.7M , build_date : Fri, 20 Sep 2019 23:51:46 UTC    
python3-setuptools-3.7.3-3.ph3.noarch.rpm , sha256 : ed2a0b9c95b506acf45b198ed1fff8fdef162666cd60b650911fd44df9e2d905 , size : 555K , build_date : Fri, 20 Sep 2019 23:45:04 UTC    
python3-curses-3.7.3-3.ph3.x86_64.rpm , sha256 : 34e664e6f7bf9b94166011bb23ce46c238e1bce0084a1e0af6c54880b5e52e9e , size : 51K , build_date : Fri, 20 Sep 2019 23:45:04 UTC    
python3-devel-3.7.3-3.ph3.x86_64.rpm , sha256 : 0420436b386a03fd11a228ee5283c9d8f333126033606b26e0b04cdc21bb3b91 , size : 187K , build_date : Fri, 20 Sep 2019 23:45:04 UTC    
python3-tools-3.7.3-3.ph3.x86_64.rpm , sha256 : 1b0c126b110cdf2e1de1a35d256f758cefc049db8dbe2037d182c0c185e575f0 , size : 171K , build_date : Fri, 20 Sep 2019 23:45:04 UTC    
python3-3.7.3-3.ph3.x86_64.rpm , sha256 : bb64630a0e128b2ef4b723bfcd5c273771abb095e8d563bddf5a153a152869c4 , size : 1.1M , build_date : Fri, 20 Sep 2019 23:45:04 UTC    
python3-debuginfo-3.7.3-3.ph3.x86_64.rpm , sha256 : 93ee33b1e93600d8d6d33653dfc70018a62effba43239396af614c3cf54f0e66 , size : 8.7M , build_date : Fri, 20 Sep 2019 23:45:04 UTC    
python3-libs-3.7.3-3.ph3.x86_64.rpm , sha256 : cd6a34d88d17d52ea8f3ace5aa51052246473847066c21a8d4033b1a5505d2b3 , size : 7.6M , build_date : Fri, 20 Sep 2019 23:45:04 UTC    
python3-test-3.7.3-3.ph3.x86_64.rpm , sha256 : f463ad6e2337b02b343265924d9f5297771fa630c4baee61b751a7a161d11475 , size : 3.6M , build_date : Fri, 20 Sep 2019 23:45:04 UTC    
python3-xml-3.7.3-3.ph3.x86_64.rpm , sha256 : 04a8544af0ad4b309417db62693b7779cf25fee22ee2c8a2de3795eba226dd7a , size : 94K , build_date : Fri, 20 Sep 2019 23:45:04 UTC    
python3-coverage-4.5.1-2.ph3.x86_64.rpm , sha256 : e88f962c68013e426867298a19313aee8602f249292838f7ce861aa819e15396 , size : 277K , build_date : Fri, 20 Sep 2019 23:50:28 UTC    
linux-api-headers-4.19.72-1.ph3.noarch.rpm , sha256 : b80f8b3e2ba6dd4c347085dc1d7fcde0228d4a7071982c9f01ca5ff69d276540 , size : 1.4M , build_date : Fri, 20 Sep 2019 23:40:09 UTC    
linux-aws-devel-4.19.72-1.ph3.x86_64.rpm , sha256 : c34779e6fd54588489d355d310d3d4939efec8d436be03bb665a479e6a880140 , size : 16M , build_date : Sat, 21 Sep 2019 00:28:45 UTC    
linux-esx-debuginfo-4.19.72-1.ph3.x86_64.rpm , sha256 : ed83f55bf43d85f80764b3416e6511552f52a462edb76efe2d780a270d58b24f , size : 246M , build_date : Sat, 21 Sep 2019 00:33:49 UTC    
linux-aws-debuginfo-4.19.72-1.ph3.x86_64.rpm , sha256 : d0d0ad03567564b577d7585b89f29f83983d719a3ab4de84796c470cb88385e0 , size : 467M , build_date : Sat, 21 Sep 2019 00:28:45 UTC    
linux-esx-devel-4.19.72-1.ph3.x86_64.rpm , sha256 : ebd1db1d94704b604282f2eba0e9f21b51dc10c55ec5e655aa1166bde2c5db9d , size : 12M , build_date : Sat, 21 Sep 2019 00:33:49 UTC    
linux-esx-docs-4.19.72-1.ph3.x86_64.rpm , sha256 : 3ba3d89f507dc001f0944d5fa7d8ae9dedf9e5888c440d81cec09ce91fe600d2 , size : 8.2M , build_date : Sat, 21 Sep 2019 00:33:49 UTC    
linux-debuginfo-4.19.72-1.ph3.x86_64.rpm , sha256 : 20c2045a2620d08b8b59e32e06b8666a3c818f23f22dcd40e4cef74dc9a88f5c , size : 555M , build_date : Sat, 21 Sep 2019 00:34:18 UTC    
linux-secure-docs-4.19.72-1.ph3.x86_64.rpm , sha256 : 6c1121648c6219d0e3dcd348e72c384bd08707e118e9651b21e11351b817e022 , size : 8.2M , build_date : Sat, 21 Sep 2019 00:31:09 UTC    
linux-secure-4.19.72-1.ph3.x86_64.rpm , sha256 : 962876a95d9b321fdc41715cecd30d510aea5199ce1a7f0d501548b110db1084 , size : 23M , build_date : Sat, 21 Sep 2019 02:41:38 UTC    
linux-tools-4.19.72-1.ph3.x86_64.rpm , sha256 : 9aa60bd58b0b6c40833fae10bed6adb7c90255323ec1ccfdea824d3cf96a3871 , size : 9.6M , build_date : Sat, 21 Sep 2019 00:34:18 UTC    
linux-secure-lkcm-4.19.72-1.ph3.x86_64.rpm , sha256 : 39204bb0a6f28b17f96b17698207d2159bf0128824e666d9dc36fb76bc80153c , size : 24K , build_date : Sat, 21 Sep 2019 00:31:09 UTC    
linux-devel-4.19.72-1.ph3.x86_64.rpm , sha256 : 7d2516497a614506b6db5e7277ad78393b654a80519a9e8bcccd5365988ab143 , size : 17M , build_date : Sat, 21 Sep 2019 00:34:18 UTC    
linux-aws-oprofile-4.19.72-1.ph3.x86_64.rpm , sha256 : b167975a44dfb43e5d5350bbff83fa94aa2597263237397aea9b1a00549036aa , size : 30K , build_date : Sat, 21 Sep 2019 00:28:45 UTC    
linux-secure-devel-4.19.72-1.ph3.x86_64.rpm , sha256 : 80c953ae1d0a626c39ed2800fb40bdcbc6f51995fcbc65a5d062c1fc855c510f , size : 13M , build_date : Sat, 21 Sep 2019 00:31:09 UTC    
linux-aws-drivers-gpu-4.19.72-1.ph3.x86_64.rpm , sha256 : 3051460c6a12051eb1f6b229e308d26c7696eb2e837baa36bfebe43667f5eb4b , size : 1.5M , build_date : Sat, 21 Sep 2019 00:28:45 UTC    
linux-secure-debuginfo-4.19.72-1.ph3.x86_64.rpm , sha256 : 6c8f4ab095a36c2e576d01316ec11851be03f981723242d25e496ca5fac00271 , size : 204M , build_date : Sat, 21 Sep 2019 00:31:09 UTC    
linux-drivers-gpu-4.19.72-1.ph3.x86_64.rpm , sha256 : c998818bfc1ea1e532ff7d3aeb490782dc3f52faa3ced22a84023734d8ca4380 , size : 1.5M , build_date : Sat, 21 Sep 2019 00:34:18 UTC    
linux-esx-4.19.72-1.ph3.x86_64.rpm , sha256 : 6dd2cf32641e65b059b223bd0a7c67fbe51f21116e188d51a14f17945e49a6df , size : 9.7M , build_date : Sat, 21 Sep 2019 02:41:30 UTC    
linux-drivers-sound-4.19.72-1.ph3.x86_64.rpm , sha256 : 12f1eeaef31bbd95b37fc394c5a30ae411d2b2a5325a9118f5c1c399dd64f23f , size : 530K , build_date : Sat, 21 Sep 2019 00:34:18 UTC    
linux-4.19.72-1.ph3.x86_64.rpm , sha256 : 9ccbc99499e4c76ac9721c087a0141efbe47e4bc8137b1e7ea7e981b2617c6c4 , size : 21M , build_date : Sat, 21 Sep 2019 02:41:21 UTC    
linux-docs-4.19.72-1.ph3.x86_64.rpm , sha256 : 2ae37c37e9f75aac82cf2bed8f26e36f4dcc42d555a3d46c5383ea9bfc9d55b8 , size : 8.2M , build_date : Sat, 21 Sep 2019 00:34:18 UTC    
linux-oprofile-4.19.72-1.ph3.x86_64.rpm , sha256 : bad9af0f4b80a901174e0562b5d869a701207294c51b4f459cdca4e45473ec49 , size : 45K , build_date : Sat, 21 Sep 2019 00:34:18 UTC    
linux-aws-sound-4.19.72-1.ph3.x86_64.rpm , sha256 : fa53b563cd86da212dd87118e7db0caf728b03e4451805de89621868a4cfda8b , size : 237K , build_date : Sat, 21 Sep 2019 00:28:45 UTC    
linux-aws-docs-4.19.72-1.ph3.x86_64.rpm , sha256 : 057566f232d63b0c11a5857a0d78f168ada286bb89d2406c13431f176fe7244e , size : 8.2M , build_date : Sat, 21 Sep 2019 00:28:45 UTC    
linux-aws-4.19.72-1.ph3.x86_64.rpm , sha256 : 9a2a99d77bc228e41cda05562d7471a15f726e7b6b4f04b59abdd1a2b7e18c00 , size : 17M , build_date : Sat, 21 Sep 2019 00:28:45 UTC    
linux-aws-devel-4.19.72-1.ph3.x86_64.rpm , sha256 : c34779e6fd54588489d355d310d3d4939efec8d436be03bb665a479e6a880140 , size : 16M , build_date : Sat, 21 Sep 2019 00:28:45 UTC    
linux-aws-debuginfo-4.19.72-1.ph3.x86_64.rpm , sha256 : d0d0ad03567564b577d7585b89f29f83983d719a3ab4de84796c470cb88385e0 , size : 467M , build_date : Sat, 21 Sep 2019 00:28:45 UTC    
linux-aws-oprofile-4.19.72-1.ph3.x86_64.rpm , sha256 : b167975a44dfb43e5d5350bbff83fa94aa2597263237397aea9b1a00549036aa , size : 30K , build_date : Sat, 21 Sep 2019 00:28:45 UTC    
linux-aws-drivers-gpu-4.19.72-1.ph3.x86_64.rpm , sha256 : 3051460c6a12051eb1f6b229e308d26c7696eb2e837baa36bfebe43667f5eb4b , size : 1.5M , build_date : Sat, 21 Sep 2019 00:28:45 UTC    
linux-aws-sound-4.19.72-1.ph3.x86_64.rpm , sha256 : fa53b563cd86da212dd87118e7db0caf728b03e4451805de89621868a4cfda8b , size : 237K , build_date : Sat, 21 Sep 2019 00:28:45 UTC    
linux-aws-docs-4.19.72-1.ph3.x86_64.rpm , sha256 : 057566f232d63b0c11a5857a0d78f168ada286bb89d2406c13431f176fe7244e , size : 8.2M , build_date : Sat, 21 Sep 2019 00:28:45 UTC    
linux-aws-4.19.72-1.ph3.x86_64.rpm , sha256 : 9a2a99d77bc228e41cda05562d7471a15f726e7b6b4f04b59abdd1a2b7e18c00 , size : 17M , build_date : Sat, 21 Sep 2019 00:28:45 UTC    
sqlite-3.27.2-4.ph3.x86_64.rpm , sha256 : 502d3fa743d2296490a26fe313cf1d9ad615c5eb91b955abfa4743d3e97f00b8 , size : 707K , build_date : Fri, 20 Sep 2019 23:41:51 UTC    
sqlite-devel-3.27.2-4.ph3.x86_64.rpm , sha256 : c08bb96dff5bab8b1391b81e04f309e47897d7d804b6aefe80b3da2575db6c77 , size : 155K , build_date : Fri, 20 Sep 2019 23:41:51 UTC    
sqlite-libs-3.27.2-4.ph3.x86_64.rpm , sha256 : 48f37de720446846643fc129c7b63e0c528392c25b32f4d9c140203636202517 , size : 601K , build_date : Fri, 20 Sep 2019 23:41:51 UTC    
sqlite-debuginfo-3.27.2-4.ph3.x86_64.rpm , sha256 : a9bbb051855571ab2ab809437c48e0b7464b60b606b0d5dfdd426cef3155838f , size : 5.1M , build_date : Fri, 20 Sep 2019 23:41:51 UTC    
