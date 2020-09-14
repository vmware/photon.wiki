# [Moderate] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2020-3.0-0140    
Type : Security   
Severity : ['Moderate']    
Issued on : 2020-09-13   
Affected Versions : Photon OS 3.0    
   
## Details   
An update of {'linux-rt', 'linux-esx', 'linux-aws', 'linux', 'linux-secure'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Moderate    
linux-rt - ['[CVE-2020-14386](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14386)']   
linux-esx - ['[CVE-2020-14386](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14386)']   
linux-aws - ['[CVE-2020-14386](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14386)']   
linux - ['[CVE-2020-14386](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14386)']   
linux-secure - ['[CVE-2020-14386](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14386)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux-rt', 'linux-esx', 'linux-aws', 'linux', 'linux-secure'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-4.19.138-4.ph3.x86_64.rpm , sha256 : 511fea43abae4bc5976cd4c0c921a833dc0aead43a673bb43ec8262e3c28d5d9 , size : 22M , build_date : Sun, 13 Sep 2020 04:30:23 UTC    
linux-aws-4.19.138-2.ph3.x86_64.rpm , sha256 : 2776ed177ef61c4a572d29914ada4f3154cb1cca9e6d18aa1a58157867642f88 , size : 17M , build_date : Sun, 13 Sep 2020 02:52:31 UTC    
linux-aws-devel-4.19.138-2.ph3.x86_64.rpm , sha256 : 683fb8445e8208a61abe4522e6828ec7b3d6aa251ae0fe7c680c43cb1e5caf29 , size : 16M , build_date : Sun, 13 Sep 2020 02:52:31 UTC    
linux-aws-docs-4.19.138-2.ph3.x86_64.rpm , sha256 : 76ea89a480462461d2ff76f8ae96178cfd5e16434f02686c8f24824871939b75 , size : 8.2M , build_date : Sun, 13 Sep 2020 02:52:31 UTC    
linux-aws-drivers-gpu-4.19.138-2.ph3.x86_64.rpm , sha256 : 8af768d158351d593a4bc52e89b101feaf9972a1b3599700c15d58e2699734b8 , size : 1.5M , build_date : Sun, 13 Sep 2020 02:52:31 UTC    
linux-aws-hmacgen-4.19.138-2.ph3.x86_64.rpm , sha256 : 8cdd1871b361209dcee29de9f7279015d5f83c6f5abb938336c9d691f61bd153 , size : 19K , build_date : Sun, 13 Sep 2020 02:52:31 UTC    
linux-aws-oprofile-4.19.138-2.ph3.x86_64.rpm , sha256 : f7eae280940243536c822da57a3745d733f176c975c39e0c079dd66b1f888614 , size : 34K , build_date : Sun, 13 Sep 2020 02:52:31 UTC    
linux-aws-sound-4.19.138-2.ph3.x86_64.rpm , sha256 : 29a882e05503e920c2d6340d95e48587eb2dce0aba50a0e2a3f72792d02e4ff2 , size : 242K , build_date : Sun, 13 Sep 2020 02:52:31 UTC    
linux-devel-4.19.138-4.ph3.x86_64.rpm , sha256 : cc2f359edd55165708386c36bf91e652bb470e54fd602856c3b5964b6ae0c320 , size : 13M , build_date : Sun, 13 Sep 2020 02:56:09 UTC    
linux-docs-4.19.138-4.ph3.x86_64.rpm , sha256 : a905b452a663aa90dfee8e42eea97d577a1a00f2f9ca2a4ec9eee570a2f1dfee , size : 8.3M , build_date : Sun, 13 Sep 2020 02:56:09 UTC    
linux-drivers-gpu-4.19.138-4.ph3.x86_64.rpm , sha256 : e0c4e073d6d752d07b8f87910a832b10e490cf3ae93b55749eaee3b40deb5562 , size : 1.5M , build_date : Sun, 13 Sep 2020 02:56:09 UTC    
linux-drivers-intel-sgx-4.19.138-4.ph3.x86_64.rpm , sha256 : 50f558ed5c51cd18052645947afb93997f2701eb09f3faeaa1b1bcd0235fc188 , size : 46K , build_date : Sun, 13 Sep 2020 02:56:09 UTC    
linux-drivers-sound-4.19.138-4.ph3.x86_64.rpm , sha256 : 09d19337c7a31440497143f6bbf1412b96880038a42bd189c4a4c94852759ddf , size : 537K , build_date : Sun, 13 Sep 2020 02:56:09 UTC    
linux-esx-4.19.138-11.ph3.x86_64.rpm , sha256 : 847984395770580cec615fb5223925ebcaddc1f722009dc3810b02a2cbd526db , size : 11M , build_date : Sun, 13 Sep 2020 04:31:39 UTC    
linux-esx-devel-4.19.138-11.ph3.x86_64.rpm , sha256 : a7ce26d5f5255c979d594c345d22f12cd7c175705de36d3e61a490a0ed01564d , size : 12M , build_date : Sun, 13 Sep 2020 02:51:43 UTC    
linux-esx-docs-4.19.138-11.ph3.x86_64.rpm , sha256 : b16d9c19d6dc41e6eb2d1c392d5a3bb316bb6bdf652c47056cc122c175e1c427 , size : 8.2M , build_date : Sun, 13 Sep 2020 02:51:43 UTC    
linux-esx-hmacgen-4.19.138-11.ph3.x86_64.rpm , sha256 : 61a937be51c75178600360f78be891586ca59a6822510e590f3b7856c4c06201 , size : 32K , build_date : Sun, 13 Sep 2020 02:51:43 UTC    
linux-hmacgen-4.19.138-4.ph3.x86_64.rpm , sha256 : f46ac4a4b78fa20e4bbef9a73a2f9db4ab4865781b31356a164b718ff02ca942 , size : 36K , build_date : Sun, 13 Sep 2020 02:56:09 UTC    
linux-oprofile-4.19.138-4.ph3.x86_64.rpm , sha256 : 005d986c420cb1c691721cc0aa0bebee92fe3df5342ca334ad5a56824606e81a , size : 51K , build_date : Sun, 13 Sep 2020 02:56:09 UTC    
linux-python3-perf-4.19.138-4.ph3.x86_64.rpm , sha256 : 720a3e38197beaeff57623c1ebd3efa361c456e284b08182c4bba1a30786c780 , size : 158K , build_date : Sun, 13 Sep 2020 02:56:09 UTC    
linux-rt-4.19.138-2.ph3.x86_64.rpm , sha256 : bb51b539ffa9444b74631e5a41cd5c216b1eadf6431249ec2842f905e5bade74 , size : 21M , build_date : Sun, 13 Sep 2020 04:32:05 UTC    
linux-rt-devel-4.19.138-2.ph3.x86_64.rpm , sha256 : e5c645388fdc00545bdbdb7b9e633c5aa4b971ac1c720ef5f60e2aa1ffde120d , size : 13M , build_date : Sun, 13 Sep 2020 02:52:39 UTC    
linux-rt-docs-4.19.138-2.ph3.x86_64.rpm , sha256 : 344028ecf2e08c294a04a3eca284b4d5f9e8d09546c57f897644c78b14261264 , size : 8.2M , build_date : Sun, 13 Sep 2020 02:52:39 UTC    
linux-secure-4.19.138-2.ph3.x86_64.rpm , sha256 : 0854c7084df2608b505fb72595549ab69fae7cf456eb151a4c4c13d47123a2b6 , size : 23M , build_date : Sun, 13 Sep 2020 04:31:06 UTC    
linux-secure-devel-4.19.138-2.ph3.x86_64.rpm , sha256 : 498ddd416b4b8a72401ee9cb79413bab58785597db0c9d9849df643ba3634753 , size : 13M , build_date : Sun, 13 Sep 2020 02:52:42 UTC    
linux-secure-docs-4.19.138-2.ph3.x86_64.rpm , sha256 : 31f90ba766c21c71dd279de3e30edcb2fbd1ca7213f08c176c0807e32756b17a , size : 8.2M , build_date : Sun, 13 Sep 2020 02:52:42 UTC    
linux-secure-hmacgen-4.19.138-2.ph3.x86_64.rpm , sha256 : 8e1d3c15131ab4575b5ee1ff2e1df2ba448c091fdb868d5f434ce992ef379e74 , size : 26K , build_date : Sun, 13 Sep 2020 02:52:42 UTC    
linux-secure-lkcm-4.19.138-2.ph3.x86_64.rpm , sha256 : 3f82ee76b4b291682d35e7052fab9020f8db1217e8706d3c792a683e932760f7 , size : 28K , build_date : Sun, 13 Sep 2020 02:52:42 UTC    
linux-tools-4.19.138-4.ph3.x86_64.rpm , sha256 : 1a3e94de03a6b67669204a2dc5ad18f3fb305a41fb14c8ca0a11827a67ee6714 , size : 9.8M , build_date : Sun, 13 Sep 2020 02:56:09 UTC    
