# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2020-2.0-0287    
Type : Security   
Severity : ['Important']    
Issued on : 2020-09-25   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'linux', 'linux-esx', 'linux-secure', 'linux-aws'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
linux - ['[CVE-2019-19813](https://nvd.nist.gov/vuln/detail/CVE-2019-19813)', '[CVE-2019-19816](https://nvd.nist.gov/vuln/detail/CVE-2019-19816)']    
linux-esx - ['[CVE-2019-19813](https://nvd.nist.gov/vuln/detail/CVE-2019-19813)', '[CVE-2019-19816](https://nvd.nist.gov/vuln/detail/CVE-2019-19816)']    
linux-secure - ['[CVE-2019-19813](https://nvd.nist.gov/vuln/detail/CVE-2019-19813)', '[CVE-2019-19816](https://nvd.nist.gov/vuln/detail/CVE-2019-19816)']    
linux-aws - ['[CVE-2019-19813](https://nvd.nist.gov/vuln/detail/CVE-2019-19813)', '[CVE-2019-19816](https://nvd.nist.gov/vuln/detail/CVE-2019-19816)']    
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux', 'linux-esx', 'linux-secure', 'linux-aws'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-4.9.228-8.ph2.x86_64.rpm , sha256 : f7341f7e7b5d04495b59f9866170769fef0628d263899809499db373a7137787 , size : 20M , build_date : Fri, 25 Sep 2020 06:41:55 UTC    
linux-aws-4.9.228-8.ph2.x86_64.rpm , sha256 : 7744c201b817462430b930c6b8399a04882b85410bfdafeb38fed88f34ac2979 , size : 17M , build_date : Fri, 25 Sep 2020 04:14:41 UTC    
linux-aws-devel-4.9.228-8.ph2.x86_64.rpm , sha256 : 5c1d92acc284f6a3ae41f92cd5c53782a1922fb8d3806e2bf3aaa4e386093cbd , size : 11M , build_date : Fri, 25 Sep 2020 04:14:41 UTC    
linux-aws-docs-4.9.228-8.ph2.x86_64.rpm , sha256 : 08a5f2caea0c073aee18bb03e5d412b432efbfda9ae136749dd70dcec96e7b15 , size : 7.3M , build_date : Fri, 25 Sep 2020 04:14:41 UTC    
linux-aws-drivers-gpu-4.9.228-8.ph2.x86_64.rpm , sha256 : 582e3d5a5fc7166e3b3daac8315ec96dc467862435d38d6a8ba10b05a36b85ac , size : 1.5M , build_date : Fri, 25 Sep 2020 04:14:41 UTC    
linux-aws-oprofile-4.9.228-8.ph2.x86_64.rpm , sha256 : b87752ea637d50da6a56ab0ab636fbcc1b0d658fd1c4ca7fad8b3e0fe4d74af3 , size : 38K , build_date : Fri, 25 Sep 2020 04:14:41 UTC    
linux-aws-sound-4.9.228-8.ph2.x86_64.rpm , sha256 : e4ce6de09ced4a2127331b2a6c1e4461f1987efadcba90ddb6f6fe7423853952 , size : 266K , build_date : Fri, 25 Sep 2020 04:14:41 UTC    
linux-devel-4.9.228-8.ph2.x86_64.rpm , sha256 : 1b3d3f1556c75b4cc3705173c701b25b49d5fcb6c4b11703cc6fadf42f39e1de , size : 11M , build_date : Fri, 25 Sep 2020 04:15:39 UTC    
linux-docs-4.9.228-8.ph2.x86_64.rpm , sha256 : 53d6f9f459f81df96556893f07f83f8ae36dae6071c3bde890ce291816ccd1c0 , size : 7.3M , build_date : Fri, 25 Sep 2020 04:15:39 UTC    
linux-drivers-gpu-4.9.228-8.ph2.x86_64.rpm , sha256 : 6b9aeca29ff90973f4657d9cb466e42a67903948374c7e95cff8e0f92b7af6a9 , size : 1.5M , build_date : Fri, 25 Sep 2020 04:15:39 UTC    
linux-esx-4.9.228-8.ph2.x86_64.rpm , sha256 : 43dd5386e528b38d15b50775c9b9b7716e46bb0bf9712be568f4abff90caf843 , size : 8.9M , build_date : Fri, 25 Sep 2020 06:41:06 UTC    
linux-esx-devel-4.9.228-8.ph2.x86_64.rpm , sha256 : c79f49bd237d874703f99b56e30e5a13b5847f98f9022de10d1868ab069bfe87 , size : 11M , build_date : Fri, 25 Sep 2020 04:09:59 UTC    
linux-esx-docs-4.9.228-8.ph2.x86_64.rpm , sha256 : 7f5802e35eec1143cb5d751fa2c20a0290ddc92a18a683cbdb33ab4fe40830a0 , size : 7.3M , build_date : Fri, 25 Sep 2020 04:09:59 UTC    
linux-oprofile-4.9.228-8.ph2.x86_64.rpm , sha256 : 57425a280e39200dd21bf17f922dbdda98fef56f943d8e9de08049a61caccac8 , size : 50K , build_date : Fri, 25 Sep 2020 04:15:39 UTC    
linux-secure-4.9.228-8.ph2.x86_64.rpm , sha256 : d6d4827be0f60f59d61f43699c0fb2ff07e8a5007cfa594fb912481faeb80af9 , size : 22M , build_date : Fri, 25 Sep 2020 06:41:16 UTC    
linux-secure-devel-4.9.228-8.ph2.x86_64.rpm , sha256 : 388118ec3828d3ae33d8666c724bd3166de558419c6d761147461dea495e7399 , size : 11M , build_date : Fri, 25 Sep 2020 04:12:06 UTC    
linux-secure-docs-4.9.228-8.ph2.x86_64.rpm , sha256 : b4724994c4042c1e4f96df07d2f3bdbebc10a588fe9b1c41002b99330e58a646 , size : 7.3M , build_date : Fri, 25 Sep 2020 04:12:06 UTC    
linux-secure-lkcm-4.9.228-8.ph2.x86_64.rpm , sha256 : b21b73221056dd63cd72baa7fb22f1f6c5f1ea07725c82144459420ebe09e79e , size : 28K , build_date : Fri, 25 Sep 2020 04:12:06 UTC    
linux-sound-4.9.228-8.ph2.x86_64.rpm , sha256 : 3eba3ef309ccff274fcbfbbe06a0eafb89150c79d714b94c24c59c9b7a78a1da , size : 272K , build_date : Fri, 25 Sep 2020 04:15:39 UTC    
linux-tools-4.9.228-8.ph2.x86_64.rpm , sha256 : 2c3cbd941f35cba6155af6dc656883b6b2901379311fa10ca5cb5d640be8a43c , size : 8.3M , build_date : Fri, 25 Sep 2020 04:15:39 UTC    
