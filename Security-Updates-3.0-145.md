# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2020-3.0-0145    
Type : Security   
Severity : ['Important', 'Moderate']    
Issued on : 2020-09-27   
Affected Versions : Photon OS 3.0    
   
## Details   
An update of {'linux-secure', 'linux-esx', 'linux', 'linux-aws'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
linux-secure - ['[CVE-2019-19813](https://nvd.nist.gov/vuln/detail/CVE-2019-19813)', '[CVE-2019-19816](https://nvd.nist.gov/vuln/detail/CVE-2019-19816)']    
linux-esx - ['[CVE-2019-19813](https://nvd.nist.gov/vuln/detail/CVE-2019-19813)', '[CVE-2019-19816](https://nvd.nist.gov/vuln/detail/CVE-2019-19816)']    
linux - ['[CVE-2019-19813](https://nvd.nist.gov/vuln/detail/CVE-2019-19813)', '[CVE-2019-19816](https://nvd.nist.gov/vuln/detail/CVE-2019-19816)']    
linux-aws - ['[CVE-2019-19813](https://nvd.nist.gov/vuln/detail/CVE-2019-19813)', '[CVE-2019-19816](https://nvd.nist.gov/vuln/detail/CVE-2019-19816)']    
### Moderate    
linux-secure - ['[CVE-2020-14390](https://nvd.nist.gov/vuln/detail/CVE-2020-14390)']   
linux - ['[CVE-2020-14390](https://nvd.nist.gov/vuln/detail/CVE-2020-14390)']   
linux-aws - ['[CVE-2020-14390](https://nvd.nist.gov/vuln/detail/CVE-2020-14390)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux-secure', 'linux-esx', 'linux', 'linux-aws'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-4.19.145-4.ph3.x86_64.rpm , sha256 : fbf1637abfcf33096aec8c1156893e7c93e8da22fb2a96cad8ff643ca6ce3ff6 , size : 22M , build_date : Sat, 26 Sep 2020 03:43:10 UTC    
linux-aws-4.19.145-4.ph3.x86_64.rpm , sha256 : a241dcf534cd6d679552cebda04b8f24ae1b384e2108019ac9989c6cfde7e69d , size : 17M , build_date : Sat, 26 Sep 2020 02:55:51 UTC    
linux-aws-devel-4.19.145-4.ph3.x86_64.rpm , sha256 : fa38cc9699a2cbab3cbd09cc31dbd14862e33e2f6d4cf5aec8d4db42a4ff5239 , size : 16M , build_date : Sat, 26 Sep 2020 02:55:51 UTC    
linux-aws-docs-4.19.145-4.ph3.x86_64.rpm , sha256 : fa0bcc20f613d892b605204174089ba2518a813b13e579c53a0068543d40b90c , size : 8.2M , build_date : Sat, 26 Sep 2020 02:55:51 UTC    
linux-aws-drivers-gpu-4.19.145-4.ph3.x86_64.rpm , sha256 : 95da8c9c6c7fc18c3b1f1333c901d539969402754df5d116fb40f088a4e68c2e , size : 1.5M , build_date : Sat, 26 Sep 2020 02:55:51 UTC    
linux-aws-hmacgen-4.19.145-4.ph3.x86_64.rpm , sha256 : a435c0454d5eb93547e3b8456664717efc3e194e1da084920694dd1adcd1f4a8 , size : 19K , build_date : Sat, 26 Sep 2020 02:55:51 UTC    
linux-aws-oprofile-4.19.145-4.ph3.x86_64.rpm , sha256 : d0961770d08f87b55c29f75f6a3663fcec87d1389c7bb5716953a4d88f3262bc , size : 35K , build_date : Sat, 26 Sep 2020 02:55:51 UTC    
linux-aws-sound-4.19.145-4.ph3.x86_64.rpm , sha256 : 7f494fc2a6e0b0c1c74a5fa162c62371f044afb2557a8222106e3431e23b64a1 , size : 242K , build_date : Sat, 26 Sep 2020 02:55:51 UTC    
linux-devel-4.19.145-4.ph3.x86_64.rpm , sha256 : 7d03d45df523a2c513507b19161ea8f40a43c7a015997d82165712ae2751da8f , size : 13M , build_date : Sat, 26 Sep 2020 02:58:10 UTC    
linux-docs-4.19.145-4.ph3.x86_64.rpm , sha256 : 8ff812cf9e83ed1ea488bcade42a1ccc52e362fa8f072c29fdcb0c271f3246c8 , size : 8.3M , build_date : Sat, 26 Sep 2020 02:58:10 UTC    
linux-drivers-gpu-4.19.145-4.ph3.x86_64.rpm , sha256 : f7f1ae555de7d2bf0ec9c1ddd844876e8b6e0c9993ed025e8d5d5f6d2c6bdb01 , size : 1.5M , build_date : Sat, 26 Sep 2020 02:58:10 UTC    
linux-drivers-intel-sgx-4.19.145-4.ph3.x86_64.rpm , sha256 : 774bebbbf3d57cd5fca6bbe6acfb6a8f0517e1f7b6b987686cddaf52dd2409ba , size : 46K , build_date : Sat, 26 Sep 2020 02:58:10 UTC    
linux-drivers-sound-4.19.145-4.ph3.x86_64.rpm , sha256 : 2795b8abf23dc29fa549256c8fc0999369500a52276f8db92c70b619db8d5e13 , size : 538K , build_date : Sat, 26 Sep 2020 02:58:10 UTC    
linux-esx-4.19.145-5.ph3.x86_64.rpm , sha256 : 6030dd3be78135435bbd318a5e5739f631f25538bcaf70b60495a93acd2c3f98 , size : 11M , build_date : Sat, 26 Sep 2020 03:42:00 UTC    
linux-esx-devel-4.19.145-5.ph3.x86_64.rpm , sha256 : 463c37ffb048340d8c6f8489440dde2f19768b88c5fae062cc99f00c7818ba99 , size : 12M , build_date : Sat, 26 Sep 2020 02:50:50 UTC    
linux-esx-docs-4.19.145-5.ph3.x86_64.rpm , sha256 : bb10d46c6db6e39a4e5c61ce25584069474539eae7b3256efda0994b84a4ff29 , size : 8.2M , build_date : Sat, 26 Sep 2020 02:50:50 UTC    
linux-esx-hmacgen-4.19.145-5.ph3.x86_64.rpm , sha256 : 083db81cc86850fc71f1a653e446fd4d31d8a508a009185ef4b74caff2ad8a53 , size : 32K , build_date : Sat, 26 Sep 2020 02:50:50 UTC    
linux-hmacgen-4.19.145-4.ph3.x86_64.rpm , sha256 : a0d5558dbd44909d628fdd96e17248ce430129c69c8abbb7cdd5b53e701eea42 , size : 36K , build_date : Sat, 26 Sep 2020 02:58:10 UTC    
linux-oprofile-4.19.145-4.ph3.x86_64.rpm , sha256 : de98462b4177af9d986c806eead9b00bac67189b6c034a8c37fd01b1dc8bbe24 , size : 51K , build_date : Sat, 26 Sep 2020 02:58:10 UTC    
linux-python3-perf-4.19.145-4.ph3.x86_64.rpm , sha256 : 61910b0129f4c754f6fc7b032eae0cbb6af571b54b8f77132d56750bf556161c , size : 158K , build_date : Sat, 26 Sep 2020 02:58:10 UTC    
linux-rt-4.19.145-4.ph3.x86_64.rpm , sha256 : 2c230a404f3c68f2b977d114c07f90f289bfab2d8d9e5925112f53eb1063351e , size : 21M , build_date : Sat, 26 Sep 2020 03:42:05 UTC    
linux-rt-devel-4.19.145-4.ph3.x86_64.rpm , sha256 : b275194a34fb50968a46543a192831c5889058041fd3bd25512c62bba3262ffc , size : 13M , build_date : Sat, 26 Sep 2020 02:55:03 UTC    
linux-rt-docs-4.19.145-4.ph3.x86_64.rpm , sha256 : b9f8df0a674c5521431bdc6aca34775f5a27c245530601db7f3347baed513b36 , size : 8.2M , build_date : Sat, 26 Sep 2020 02:55:03 UTC    
linux-secure-4.19.145-4.ph3.x86_64.rpm , sha256 : 9d5fd5407a1ab07ae2279e255280f8f33d9288b0ad66d26d6469dff978cbb9fb , size : 23M , build_date : Sat, 26 Sep 2020 03:42:06 UTC    
linux-secure-devel-4.19.145-4.ph3.x86_64.rpm , sha256 : 8f872f84eda6e0efc846fb2c7fac6291bc448888263a4bae0f821559dffac500 , size : 13M , build_date : Sat, 26 Sep 2020 02:54:26 UTC    
linux-secure-docs-4.19.145-4.ph3.x86_64.rpm , sha256 : cc6180755e1582d87cc79c9bb1f4cb9fb531a30d8fb25adf90c5f5bf3b4d4625 , size : 8.2M , build_date : Sat, 26 Sep 2020 02:54:26 UTC    
linux-secure-hmacgen-4.19.145-4.ph3.x86_64.rpm , sha256 : 5cff4e6de4b375cc847dc5ea450c685e55c0b2b04e0c55ad8197e9529b3de304 , size : 26K , build_date : Sat, 26 Sep 2020 02:54:26 UTC    
linux-secure-lkcm-4.19.145-4.ph3.x86_64.rpm , sha256 : 05c2ace764db334f312bc5aab25532439568181c52b96fe2816001bad0ffefb3 , size : 28K , build_date : Sat, 26 Sep 2020 02:54:26 UTC    
linux-tools-4.19.145-4.ph3.x86_64.rpm , sha256 : 78d999f575120ab89300102a23ffcc1744c86b20b908e5f1714e643c78c536fd , size : 9.8M , build_date : Sat, 26 Sep 2020 02:58:10 UTC    
