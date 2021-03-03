# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2021-3.0-0201    
Type : Security   
Severity : ['Important']    
Issued on : 2021-03-02   
Affected Versions : Photon OS 3.0    
   
## Details   
An update of {'openldap', 'linux-secure', 'linux', 'linux-rt', 'glib', 'linux-aws', 'linux-esx'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
openldap - ['[CVE-2021-27212](https://nvd.nist.gov/vuln/detail/CVE-2021-27212)']    
linux-secure - ['[CVE-2021-26930](https://nvd.nist.gov/vuln/detail/CVE-2021-26930)']    
linux - ['[CVE-2021-26930](https://nvd.nist.gov/vuln/detail/CVE-2021-26930)']    
linux-rt - ['[CVE-2021-26930](https://nvd.nist.gov/vuln/detail/CVE-2021-26930)']    
glib - ['[CVE-2021-27219](https://nvd.nist.gov/vuln/detail/CVE-2021-27219)', '[CVE-2021-27218](https://nvd.nist.gov/vuln/detail/CVE-2021-27218)']    
linux-aws - ['[CVE-2021-26930](https://nvd.nist.gov/vuln/detail/CVE-2021-26930)']    
linux-esx - ['[CVE-2021-26930](https://nvd.nist.gov/vuln/detail/CVE-2021-26930)']    
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux-secure', 'linux', 'linux-rt', 'linux-aws', 'linux-esx'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-api-headers-4.19.177-1.ph3.noarch.rpm , sha256 : a9c70a973ab066a88d279dfcd2e56ddba1aa1b916fc162e50c3b6f2a6aaa1e4c , size : 1.4M , build_date : Tue, 02 Mar 2021 02:18:04 UTC    
glib-2.58.0-6.ph3.x86_64.rpm , sha256 : d88c26be7e79e1cf9e5258082ad11dbe6bb03d010996b0bc7c57f29b0af19508 , size : 1.3M , build_date : Tue, 02 Mar 2021 02:21:16 UTC    
glib-devel-2.58.0-6.ph3.x86_64.rpm , sha256 : efd27706c4cd99b0e862bce58c39109d118f902583fdf4416308d0a599f8290f , size : 3.1M , build_date : Tue, 02 Mar 2021 02:21:16 UTC    
glib-schemas-2.58.0-6.ph3.x86_64.rpm , sha256 : ce3e2091904592e4df04be1e44c2e49f97ba0a6b51a8e3960a90ddd8968814f9 , size : 40K , build_date : Tue, 02 Mar 2021 02:21:16 UTC    
linux-4.19.177-1.ph3.x86_64.rpm , sha256 : f45aacb5e1c12a487f1b6432049b55907a11391c73689bbaadc1f7f52e6aecc9 , size : 22M , build_date : Tue, 02 Mar 2021 04:09:43 UTC    
linux-aws-4.19.177-1.ph3.x86_64.rpm , sha256 : a064257fca01f0eea347395e5d0b2309ce36414810133ffd80171a62f601d44a , size : 17M , build_date : Tue, 02 Mar 2021 03:03:25 UTC    
linux-aws-devel-4.19.177-1.ph3.x86_64.rpm , sha256 : 19087de7b6236bc2795f653ee297d9a45bdccd5f4f6bb421dc3ef1427ba6e630 , size : 16M , build_date : Tue, 02 Mar 2021 03:03:25 UTC    
linux-aws-docs-4.19.177-1.ph3.x86_64.rpm , sha256 : 7db421fdab49ec9d7a5e7c4704b412fdc73a9760ded4842d3d554d20f715094e , size : 8.2M , build_date : Tue, 02 Mar 2021 03:03:25 UTC    
linux-aws-drivers-gpu-4.19.177-1.ph3.x86_64.rpm , sha256 : 285d94cec13714107ef99fbbaefcf600e86c5893ed20f4603f7abaf61b9463ff , size : 1.5M , build_date : Tue, 02 Mar 2021 03:03:25 UTC    
linux-aws-hmacgen-4.19.177-1.ph3.x86_64.rpm , sha256 : 80c7b1e01b349494a04788186e4dcb430de078c4d59126d720bbcd83cf8bf3eb , size : 21K , build_date : Tue, 02 Mar 2021 03:03:25 UTC    
linux-aws-oprofile-4.19.177-1.ph3.x86_64.rpm , sha256 : 82abb2d697efc76beab889649d919e2a0febdb92fe2ff40728cf1c2a1d7b85b5 , size : 36K , build_date : Tue, 02 Mar 2021 03:03:25 UTC    
linux-aws-sound-4.19.177-1.ph3.x86_64.rpm , sha256 : 581a6161a1df15040ef6a65e7d24cd6fa401305724fb7666da325f06ee7937da , size : 244K , build_date : Tue, 02 Mar 2021 03:03:25 UTC    
linux-devel-4.19.177-1.ph3.x86_64.rpm , sha256 : 959a4e51d3634aba8e4ad54679d0fe214982c6ae92ca472a55d595d5db0d5288 , size : 13M , build_date : Tue, 02 Mar 2021 03:07:29 UTC    
linux-docs-4.19.177-1.ph3.x86_64.rpm , sha256 : 34725ee5b2ea2d8e5756b5bd8ab1200e0012254a2ed4c07efd353c9772e453ad , size : 8.3M , build_date : Tue, 02 Mar 2021 03:07:29 UTC    
linux-drivers-gpu-4.19.177-1.ph3.x86_64.rpm , sha256 : 10cf0cc0b6a7994ea58cdb788aae2b20a77377ec36ddea8ca0d515125d9577f7 , size : 1.5M , build_date : Tue, 02 Mar 2021 03:07:29 UTC    
linux-drivers-intel-sgx-4.19.177-1.ph3.x86_64.rpm , sha256 : 4652e22547212fbb0a4b97218a28902a48b4fe473947212f2684adcc97258b4e , size : 49K , build_date : Tue, 02 Mar 2021 03:07:29 UTC    
linux-drivers-sound-4.19.177-1.ph3.x86_64.rpm , sha256 : ef50922a93766f992b191134978d76e1306cfa9d1a0901863012503719c75e19 , size : 542K , build_date : Tue, 02 Mar 2021 03:07:29 UTC    
linux-esx-4.19.177-1.ph3.x86_64.rpm , sha256 : 10d29fcda10be68f25594dfc06c0c04f852176be6ca17cd1b822c101cb182578 , size : 11M , build_date : Tue, 02 Mar 2021 04:09:36 UTC    
linux-esx-devel-4.19.177-1.ph3.x86_64.rpm , sha256 : 8c38ec5060f4f9592c84e0e8d8eec3898b3d19edbe303f27283062ab92dfbee0 , size : 12M , build_date : Tue, 02 Mar 2021 02:56:00 UTC    
linux-esx-docs-4.19.177-1.ph3.x86_64.rpm , sha256 : dc87721d11d798b3f6988be29976104baed02b976090dc4d5c6f2c53333b11f3 , size : 8.2M , build_date : Tue, 02 Mar 2021 02:56:00 UTC    
linux-esx-hmacgen-4.19.177-1.ph3.x86_64.rpm , sha256 : 68a93762fedd694fde9b775633355c0300d064c5504ac2b7aa3f6f759ceff42a , size : 36K , build_date : Tue, 02 Mar 2021 02:56:00 UTC    
linux-hmacgen-4.19.177-1.ph3.x86_64.rpm , sha256 : 97f33e057f7c2efb2bd28d80804a97325cb8b7235d20311a7b7154c464d328a7 , size : 39K , build_date : Tue, 02 Mar 2021 03:07:29 UTC    
linux-oprofile-4.19.177-1.ph3.x86_64.rpm , sha256 : 2dbcbcbb58d64e2ad182d3dccd9e0053bfb55172c7b25d6d17b818541f1e7d51 , size : 54K , build_date : Tue, 02 Mar 2021 03:07:29 UTC    
linux-python3-perf-4.19.177-1.ph3.x86_64.rpm , sha256 : 3218f38ce8bcda4d4555e5dc278cf7ee5b83cc6908b14e1e5834b6b6f246aadb , size : 161K , build_date : Tue, 02 Mar 2021 03:07:29 UTC    
linux-rt-4.19.177-1.ph3.x86_64.rpm , sha256 : 0b748940a724066b0819adb756aafd142fc781a625a80159844b2b7be416e7c8 , size : 21M , build_date : Tue, 02 Mar 2021 04:12:21 UTC    
linux-rt-devel-4.19.177-1.ph3.x86_64.rpm , sha256 : 54fb160407d0e524b56bce36b0c6cd3c7b46ca1d525c42946674cfd239bdcf0e , size : 13M , build_date : Tue, 02 Mar 2021 03:03:45 UTC    
linux-rt-docs-4.19.177-1.ph3.x86_64.rpm , sha256 : 2405fdcec9cf112ff68d6dbf954d7d8678356f07571581aee1c8d26f1ac45de1 , size : 8.2M , build_date : Tue, 02 Mar 2021 03:03:45 UTC    
linux-secure-4.19.177-1.ph3.x86_64.rpm , sha256 : 928cec0debc9576b68fcbd80ba5e80a0d849af5519f0492a93fb69bc2ee1ce3a , size : 23M , build_date : Tue, 02 Mar 2021 04:11:28 UTC    
linux-secure-devel-4.19.177-1.ph3.x86_64.rpm , sha256 : f323d376904b188796c2f521760297a7399ed02e4541ec2a6faf862da6d53c39 , size : 13M , build_date : Tue, 02 Mar 2021 02:59:02 UTC    
linux-secure-docs-4.19.177-1.ph3.x86_64.rpm , sha256 : dcf0f1dc4fc1b5896d71e8babc3d887bf7a9b7e293fc6a4fb9b7ed1301325cf3 , size : 8.2M , build_date : Tue, 02 Mar 2021 02:59:02 UTC    
linux-secure-hmacgen-4.19.177-1.ph3.x86_64.rpm , sha256 : fbd7e53c47b7487f66e986f9969f08a04208bcb88a7e338b3f007f0d70699ba6 , size : 28K , build_date : Tue, 02 Mar 2021 02:59:02 UTC    
linux-secure-lkcm-4.19.177-1.ph3.x86_64.rpm , sha256 : 629f7c80560d8236b1f066d5f044d4bd025d1cdca976d626c8923147e67c2cb1 , size : 30K , build_date : Tue, 02 Mar 2021 02:59:02 UTC    
linux-tools-4.19.177-1.ph3.x86_64.rpm , sha256 : 3d3efa4a7ab6bf253b66cf75fddc363d7e31aa7625ef30c857710bfaa8d7f2c1 , size : 9.8M , build_date : Tue, 02 Mar 2021 03:07:29 UTC    
openldap-2.4.57-2.ph3.x86_64.rpm , sha256 : eaa82195a00497370481058fb16c96241ce153245d626aefb30b5acec27a16bf , size : 887K , build_date : Tue, 02 Mar 2021 02:30:51 UTC    

