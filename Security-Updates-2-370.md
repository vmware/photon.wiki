# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2021-2.0-0370    
Type : Security   
Severity : ['Important', 'Moderate']    
Issued on : 2021-07-22   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'linux-secure', 'systemd', 'linux-esx', 'linux', 'linux-aws'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
linux-esx - ['[CVE-2021-33909](https://nvd.nist.gov/vuln/detail/CVE-2021-33909)']    
linux - ['[CVE-2021-33909](https://nvd.nist.gov/vuln/detail/CVE-2021-33909)']    
linux-aws - ['[CVE-2021-33909](https://nvd.nist.gov/vuln/detail/CVE-2021-33909)']    
linux-secure - ['[CVE-2021-33909](https://nvd.nist.gov/vuln/detail/CVE-2021-33909)']    
### Moderate    
systemd - ['[CVE-2021-33910](https://nvd.nist.gov/vuln/detail/CVE-2021-33910)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux-secure', 'systemd', 'linux-esx', 'linux', 'linux-aws'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-4.9.273-2.ph2.x86_64.rpm , sha256 : 0d12fcd505e0a9edbea97c4a6eb49f63f9c92196b3093f4b98197f34a715ddf4 , size : 20M , build_date : Wed, 21 Jul 2021 21:53:05 PDT    
linux-aws-4.9.273-2.ph2.x86_64.rpm , sha256 : 306963747366ead732059d35431a8c1f94449ebcd15c2d9e22146dfd224e0ed5 , size : 17M , build_date : Wed, 21 Jul 2021 20:40:41 PDT    
linux-aws-devel-4.9.273-2.ph2.x86_64.rpm , sha256 : 50134b185260470eef9d364ea290cb160714a29d1a274115a6963d7e85f098ce , size : 11M , build_date : Wed, 21 Jul 2021 20:40:41 PDT    
linux-aws-docs-4.9.273-2.ph2.x86_64.rpm , sha256 : cabd6903b2fa2a43be8f82a35baf236166c02f19730b371390e64c94ee18a663 , size : 7.3M , build_date : Wed, 21 Jul 2021 20:40:41 PDT    
linux-aws-drivers-gpu-4.9.273-2.ph2.x86_64.rpm , sha256 : 7b112d00b34d0c50b7e207ab12584e4d942dd3d767e2b3d274af2e36b0beb369 , size : 1.5M , build_date : Wed, 21 Jul 2021 20:40:41 PDT    
linux-aws-oprofile-4.9.273-2.ph2.x86_64.rpm , sha256 : a4edca91ba08002d249a34518362961c2960d8d2e99908f280f4fe6c4f539109 , size : 41K , build_date : Wed, 21 Jul 2021 20:40:41 PDT    
linux-aws-sound-4.9.273-2.ph2.x86_64.rpm , sha256 : f006cf9cbf2156d063d3507d5ffe69e22ecaa45c792368ab2e702c0364394879 , size : 269K , build_date : Wed, 21 Jul 2021 20:40:41 PDT    
linux-devel-4.9.273-2.ph2.x86_64.rpm , sha256 : 0fc5487c27a2863ef665fe743c7a67b93e568ff3bb1a094b69db59c78a508f2a , size : 11M , build_date : Wed, 21 Jul 2021 20:42:08 PDT    
linux-docs-4.9.273-2.ph2.x86_64.rpm , sha256 : e5bef5da235e67363af7b9af8ec6f504fceab9abf8aa94fc8aed5fe65da953c6 , size : 7.3M , build_date : Wed, 21 Jul 2021 20:42:08 PDT    
linux-drivers-gpu-4.9.273-2.ph2.x86_64.rpm , sha256 : c99209d8a38a1df2cd4f0fbb79218b8b693f4aabbaa893d8b7d0c47ab86923be , size : 1.5M , build_date : Wed, 21 Jul 2021 20:42:08 PDT    
linux-esx-4.9.273-2.ph2.x86_64.rpm , sha256 : 3c1a03c73e6a5db0020911906ec1359a4df6ba5cefc7e6f574a303878e18f046 , size : 8.9M , build_date : Wed, 21 Jul 2021 21:53:19 PDT    
linux-esx-devel-4.9.273-2.ph2.x86_64.rpm , sha256 : 221cad04a0364b193f32775648c68cbebd67f3e9df0c8c98c69a8f2a2345047f , size : 11M , build_date : Wed, 21 Jul 2021 20:28:19 PDT    
linux-esx-docs-4.9.273-2.ph2.x86_64.rpm , sha256 : a569398c01b82bd38d0a18e15f571ddacdd27e83c52e02edf287d62d10a21ec9 , size : 7.3M , build_date : Wed, 21 Jul 2021 20:28:19 PDT    
linux-oprofile-4.9.273-2.ph2.x86_64.rpm , sha256 : 1b40919d020c3a40cd4698f55fcd16e86c9ab47ca53e5537cd9bd20d7a08ba60 , size : 53K , build_date : Wed, 21 Jul 2021 20:42:08 PDT    
linux-secure-4.9.273-2.ph2.x86_64.rpm , sha256 : af9db22932102886d5dce9d6d2457067ac68d48a52e05bcfaa6b7a2daf294dd5 , size : 22M , build_date : Wed, 21 Jul 2021 21:52:53 PDT    
linux-secure-devel-4.9.273-2.ph2.x86_64.rpm , sha256 : 2c232c9ca860d75107e79cd33a2411b771619773f1c1ed18ce77cafa2b411ee0 , size : 11M , build_date : Wed, 21 Jul 2021 20:30:27 PDT    
linux-secure-docs-4.9.273-2.ph2.x86_64.rpm , sha256 : f73706dfb8c0005f05b84e170027aaa057ce3040b6270b714ecde7fb8bbc40b8 , size : 7.3M , build_date : Wed, 21 Jul 2021 20:30:27 PDT    
linux-secure-lkcm-4.9.273-2.ph2.x86_64.rpm , sha256 : 6759208cae3c6530aa45677e899fcd237ddf7b7ec2e071dfa26411cdd3c23818 , size : 30K , build_date : Wed, 21 Jul 2021 20:30:27 PDT    
linux-sound-4.9.273-2.ph2.x86_64.rpm , sha256 : d6c7d9b223de3ceb09e72ab2871a4c78e7f78b6d772751b166abd177903c1f76 , size : 274K , build_date : Wed, 21 Jul 2021 20:42:08 PDT    
linux-tools-4.9.273-2.ph2.x86_64.rpm , sha256 : 42bf5f3bfea4fec4ef46ec35fdaf6fb9624b986d1274c05b2a7f8a9ba3d1d041 , size : 8.3M , build_date : Wed, 21 Jul 2021 20:42:08 PDT    
systemd-233-30.ph2.x86_64.rpm , sha256 : ff4a376ad89268d35362b00802c2b0c985d7b80ae0a59f7fbfc6a78e8fc9ed64 , size : 6.0M , build_date : Wed, 21 Jul 2021 20:14:25 PDT    
systemd-devel-233-30.ph2.x86_64.rpm , sha256 : 76996dcfcd9cc5f7acf76e2afbcb498543215688af6f617b44b020aa88de0d7d , size : 252K , build_date : Wed, 21 Jul 2021 20:14:25 PDT    
systemd-lang-233-30.ph2.x86_64.rpm , sha256 : b97c98fb3d3b50bb7242065c5d4dece56301bd1c8e27cadd7000128e94e50977 , size : 79K , build_date : Wed, 21 Jul 2021 20:14:25 PDT    
