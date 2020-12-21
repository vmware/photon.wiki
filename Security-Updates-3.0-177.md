# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2020-3.0-0177    
Type : Security   
Severity : ['Important']    
Issued on : 2020-12-14   
Affected Versions : Photon OS 3.0    
   
## Details   
An update of {'linux-esx', 'linux-aws', 'linux', 'linux-secure', 'linux-rt'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
linux-esx - ['[CVE-2019-19770](https://nvd.nist.gov/vuln/detail/CVE-2019-19770)']    
linux-aws - ['[CVE-2019-19770](https://nvd.nist.gov/vuln/detail/CVE-2019-19770)']    
linux - ['[CVE-2019-19770](https://nvd.nist.gov/vuln/detail/CVE-2019-19770)']    
linux-secure - ['[CVE-2019-19770](https://nvd.nist.gov/vuln/detail/CVE-2019-19770)']    
linux-rt - ['[CVE-2019-19770](https://nvd.nist.gov/vuln/detail/CVE-2019-19770)']    
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux-esx', 'linux-aws', 'linux', 'linux-secure', 'linux-rt'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-api-headers-4.19.160-3.ph3.noarch.rpm , sha256 : 6ebdd61f8b56af245aaf5e8feea8b25d5d57665a3fb16f96832f31da21d0c615 , size : 1.4M , build_date : Mon, 14 Dec 2020 02:17:07 UTC    
linux-4.19.160-4.ph3.x86_64.rpm , sha256 : 9d9abbc18d65bd49a7d9a3c6e75c3977a4fab17ba22c963b6f852a715b17fb5f , size : 22M , build_date : Mon, 14 Dec 2020 03:49:20 UTC    
linux-aws-4.19.160-2.ph3.x86_64.rpm , sha256 : 59087d29e980d6ed4d9eb64449f23c728fd084d54600c2b22687e4d75f3351ba , size : 17M , build_date : Mon, 14 Dec 2020 03:02:32 UTC    
linux-aws-devel-4.19.160-2.ph3.x86_64.rpm , sha256 : 624d3b94710ce41aee0f8fb8cc8537a4325ffabdebe4590f27439faf21969089 , size : 16M , build_date : Mon, 14 Dec 2020 03:02:32 UTC    
linux-aws-docs-4.19.160-2.ph3.x86_64.rpm , sha256 : f6d9f6fcc02969715933bed440362d719d9f9fb478c790adadbb5c4d70c16696 , size : 8.2M , build_date : Mon, 14 Dec 2020 03:02:32 UTC    
linux-aws-drivers-gpu-4.19.160-2.ph3.x86_64.rpm , sha256 : ef2faeba012141069de9bfc1903b5bbe4a15616254a394ad0ce7d5b7ca8074bb , size : 1.5M , build_date : Mon, 14 Dec 2020 03:02:32 UTC    
linux-aws-hmacgen-4.19.160-2.ph3.x86_64.rpm , sha256 : 10b4ed8e409b9a3b060dfdfe45debcac5ecfa3eed3a80605d2e87c0bef828bbf , size : 21K , build_date : Mon, 14 Dec 2020 03:02:32 UTC    
linux-aws-oprofile-4.19.160-2.ph3.x86_64.rpm , sha256 : ea410d62afa5891dc06b8f5b4c68c0985d948ead3f7349ef8d11f6c2f50d7957 , size : 36K , build_date : Mon, 14 Dec 2020 03:02:32 UTC    
linux-aws-sound-4.19.160-2.ph3.x86_64.rpm , sha256 : 2301bb28a310bbf47d8cb3f7cd9d9df2632e2f273d9ddaf0da34fb73f08ab087 , size : 243K , build_date : Mon, 14 Dec 2020 03:02:32 UTC    
linux-devel-4.19.160-4.ph3.x86_64.rpm , sha256 : baf44736d7d9e6b0d9027673ba1f865d18c8ed75b4dd4e805e93dc9d9672d179 , size : 13M , build_date : Mon, 14 Dec 2020 03:06:24 UTC    
linux-docs-4.19.160-4.ph3.x86_64.rpm , sha256 : 16fbab68ef8afb0dd9b28930c50af64effbd5cd7cb6507a648e9bc3245f71974 , size : 8.3M , build_date : Mon, 14 Dec 2020 03:06:24 UTC    
linux-drivers-gpu-4.19.160-4.ph3.x86_64.rpm , sha256 : e5e86f8c93b735be78c08aa71d5599b8a52f739e067a46f69c618fdd36e0fcd6 , size : 1.5M , build_date : Mon, 14 Dec 2020 03:06:24 UTC    
linux-drivers-intel-sgx-4.19.160-4.ph3.x86_64.rpm , sha256 : 1900c89e17e14d5986f7bf98b11c1f093259c5f1c6b081a2299861a8c8011b09 , size : 48K , build_date : Mon, 14 Dec 2020 03:06:24 UTC    
linux-drivers-sound-4.19.160-4.ph3.x86_64.rpm , sha256 : 4f29525ae8b55c4de660c69381b56eda539a0285e82f0027a78232ac8bddc581 , size : 540K , build_date : Mon, 14 Dec 2020 03:06:24 UTC    
linux-esx-4.19.160-4.ph3.x86_64.rpm , sha256 : 1804a227108138997679538e41341760a13c5fddc21986aa9dd7549a133a0e73 , size : 11M , build_date : Mon, 14 Dec 2020 03:50:40 UTC    
linux-esx-devel-4.19.160-4.ph3.x86_64.rpm , sha256 : 9463a9a83084f3b0771468f03a082719bc7966cea7a6adc62c15201817985b4c , size : 12M , build_date : Mon, 14 Dec 2020 02:57:58 UTC    
linux-esx-docs-4.19.160-4.ph3.x86_64.rpm , sha256 : 567b32bd92dc7b08c29f059a713dbefc1afe6d8b825b3dee3c277782000d8d58 , size : 8.2M , build_date : Mon, 14 Dec 2020 02:57:58 UTC    
linux-esx-hmacgen-4.19.160-4.ph3.x86_64.rpm , sha256 : 62e0c6ce9962c56de6e2a283c4c97c1b8af7c4a3fe0db06c557429e08cb5ac90 , size : 35K , build_date : Mon, 14 Dec 2020 02:57:58 UTC    
linux-hmacgen-4.19.160-4.ph3.x86_64.rpm , sha256 : cf4d1715ae2fc7e2739ebae320acca16e50d2c292b6455a8cda71d737554d512 , size : 38K , build_date : Mon, 14 Dec 2020 03:06:24 UTC    
linux-oprofile-4.19.160-4.ph3.x86_64.rpm , sha256 : 9a98fbe88c11fd2becae66e37aa1a55675e467d19636e6de3153457b8e97a626 , size : 53K , build_date : Mon, 14 Dec 2020 03:06:24 UTC    
linux-python3-perf-4.19.160-4.ph3.x86_64.rpm , sha256 : e6aea4d887b2786ca5231b02f4fa109b0ff250324e9365f5900f9fe28385716e , size : 160K , build_date : Mon, 14 Dec 2020 03:06:24 UTC    
linux-rt-4.19.160-3.ph3.x86_64.rpm , sha256 : 959c9c0f6c3334b1104a648ba537215444ddd0e3edc22f871caac6bf564fd75c , size : 21M , build_date : Mon, 14 Dec 2020 03:50:19 UTC    
linux-rt-devel-4.19.160-3.ph3.x86_64.rpm , sha256 : beac4388597d395894c3a9053bf3553be737c5642b433991029bd3b845126265 , size : 13M , build_date : Mon, 14 Dec 2020 03:01:11 UTC    
linux-rt-docs-4.19.160-3.ph3.x86_64.rpm , sha256 : 90ca1456a396c93eecb3cb45bbe4c6b2a6e70ef18ee5fc47cf74129d2463943b , size : 8.2M , build_date : Mon, 14 Dec 2020 03:01:11 UTC    
linux-secure-4.19.160-2.ph3.x86_64.rpm , sha256 : 7792df4150070b58bef190c236fb1e84d26e7df23a9caddf963497dba3b15f5b , size : 23M , build_date : Mon, 14 Dec 2020 03:49:40 UTC    
linux-secure-devel-4.19.160-2.ph3.x86_64.rpm , sha256 : b31e16f48b043acdb2f877594dc39ece98945e32618280ccbccaa826e26446d4 , size : 13M , build_date : Mon, 14 Dec 2020 03:00:33 UTC    
linux-secure-docs-4.19.160-2.ph3.x86_64.rpm , sha256 : 2d48a8750bdeb0143a6b6b4a2b66be1a640fa304eaf729f42ee01303d622b6bc , size : 8.2M , build_date : Mon, 14 Dec 2020 03:00:33 UTC    
linux-secure-hmacgen-4.19.160-2.ph3.x86_64.rpm , sha256 : d3a4ae9ba9d340cf35e224c9dc9c015e1f4b8e3fa8bdf34a6116615eb45069df , size : 27K , build_date : Mon, 14 Dec 2020 03:00:33 UTC    
linux-secure-lkcm-4.19.160-2.ph3.x86_64.rpm , sha256 : 5dc0172a425b84ca92a9df105323d44d15e3a4b64a0873eaade0539ac5b5ce98 , size : 29K , build_date : Mon, 14 Dec 2020 03:00:33 UTC    
linux-tools-4.19.160-4.ph3.x86_64.rpm , sha256 : 0607002e7e5b3f9b43105145b9e5e768870146ed559d1cc301e3552a66066931 , size : 9.8M , build_date : Mon, 14 Dec 2020 03:06:24 UTC    
