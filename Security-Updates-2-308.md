# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2021-2.0-0308    
Type : Security   
Severity : ['Critical', 'Important', 'Moderate']    
Issued on : 2021-01-05   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'influxdb', 'openldap', 'linux-aws', 'glib', 'linux', 'apache-tomcat', 'linux-secure', 'linux-esx'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
influxdb - ['[CVE-2019-20933](https://nvd.nist.gov/vuln/detail/CVE-2019-20933)']    
### Important    
openldap - ['[CVE-2020-25692](https://nvd.nist.gov/vuln/detail/CVE-2020-25692)']    
linux-aws - ['[CVE-2020-29661](https://nvd.nist.gov/vuln/detail/CVE-2020-29661)']    
glib - ['[CVE-2020-35457](https://nvd.nist.gov/vuln/detail/CVE-2020-35457)']    
linux - ['[CVE-2020-29661](https://nvd.nist.gov/vuln/detail/CVE-2020-29661)']    
apache-tomcat - ['[CVE-2020-17527](https://nvd.nist.gov/vuln/detail/CVE-2020-17527)']    
linux-secure - ['[CVE-2020-29661](https://nvd.nist.gov/vuln/detail/CVE-2020-29661)']    
linux-esx - ['[CVE-2020-29661](https://nvd.nist.gov/vuln/detail/CVE-2020-29661)']    
### Moderate    
linux-esx - ['[CVE-2020-29660](https://nvd.nist.gov/vuln/detail/CVE-2020-29660)']   
linux - ['[CVE-2020-29660](https://nvd.nist.gov/vuln/detail/CVE-2020-29660)']   
linux-aws - ['[CVE-2020-29660](https://nvd.nist.gov/vuln/detail/CVE-2020-29660)']   
linux-secure - ['[CVE-2020-29660](https://nvd.nist.gov/vuln/detail/CVE-2020-29660)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux-aws', 'linux', 'linux-secure', 'linux-esx'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
apache-tomcat-8.5.60-1.ph2.noarch.rpm , sha256 : dd830509ee132ff5bf1ff694aece09ab021596329333f5c7b75c3a80b5f073fe , size : 8.2M , build_date : Mon, 04 Jan 2021 08:43:44 UTC    
linux-api-headers-4.9.248-1.ph2.noarch.rpm , sha256 : 933a8d900ee6a78d6bb0627a9ea924c6111066b6770df23c0dc3c04cc2148262 , size : 1.2M , build_date : Mon, 04 Jan 2021 08:15:50 UTC    
glib-2.58.3-2.ph2.x86_64.rpm , sha256 : 14ea0fb7479b54fa1c3f7f4529267eeac8f678e179ce2a0957daf47fd91e064e , size : 1.3M , build_date : Mon, 04 Jan 2021 08:42:20 UTC    
glib-devel-2.58.3-2.ph2.x86_64.rpm , sha256 : 499a6d2feb24fef9c86690e785da05d4025499b0f9a9bd326a9c9ed5cd2905b7 , size : 3.1M , build_date : Mon, 04 Jan 2021 08:42:20 UTC    
glib-schemas-2.58.3-2.ph2.x86_64.rpm , sha256 : 267c2bd537f5e347172935bb83d1bd9b93cd743589fec844b972da0b5507da1e , size : 40K , build_date : Mon, 04 Jan 2021 08:42:20 UTC    
influxdb-1.6.0-6.ph2.x86_64.rpm , sha256 : c0d344d37f46f046bd09067a46476f0a97d649d6b26bda9daee3bb3bac652310 , size : 30M , build_date : Mon, 04 Jan 2021 08:43:55 UTC    
linux-4.9.248-1.ph2.x86_64.rpm , sha256 : 5e111e96b56ad1bd941f6299e9f7f70dbefe4eeae9f48f57d394af0d2aa791ab , size : 20M , build_date : Mon, 04 Jan 2021 10:17:05 UTC    
linux-aws-4.9.248-1.ph2.x86_64.rpm , sha256 : 5198fe7c8cd64e93c26e40abacbca16e6e5b4cd988071691573efb22a9c90203 , size : 17M , build_date : Mon, 04 Jan 2021 09:13:29 UTC    
linux-aws-devel-4.9.248-1.ph2.x86_64.rpm , sha256 : 86f6af801cc2a3438d90bcf4e5ae7c6b97d8b1be2daecf67ad978e758c4c89c5 , size : 11M , build_date : Mon, 04 Jan 2021 09:13:29 UTC    
linux-aws-docs-4.9.248-1.ph2.x86_64.rpm , sha256 : 83c5b72a4688153c7404d6b7f8e6e59fecdc07367890452ec2012237ed1f4e8c , size : 7.3M , build_date : Mon, 04 Jan 2021 09:13:29 UTC    
linux-aws-drivers-gpu-4.9.248-1.ph2.x86_64.rpm , sha256 : 9d71ad0352efb8ed1a59d65d1b2d53b83d90beb10deca68fc73da987d2ec0d63 , size : 1.5M , build_date : Mon, 04 Jan 2021 09:13:29 UTC    
linux-aws-oprofile-4.9.248-1.ph2.x86_64.rpm , sha256 : 6d7b6a6ec6d72a51ef21531623e18aab9ee3b374607b186480380edc910b241d , size : 40K , build_date : Mon, 04 Jan 2021 09:13:29 UTC    
linux-aws-sound-4.9.248-1.ph2.x86_64.rpm , sha256 : 8afcc56b6df9a262a6c927c646556ec5cf44422c3560fdc8b12ffbd745f59db1 , size : 268K , build_date : Mon, 04 Jan 2021 09:13:29 UTC    
linux-devel-4.9.248-1.ph2.x86_64.rpm , sha256 : a973c93f348d0754c67eb097f469f65f2603e7a5b7ad79627023dfe90c0ad3c8 , size : 11M , build_date : Mon, 04 Jan 2021 09:14:39 UTC    
linux-docs-4.9.248-1.ph2.x86_64.rpm , sha256 : fedc87b206434827d027e0dba4bb064d23011b8ed7305746c8ad03cfb2b2e683 , size : 7.3M , build_date : Mon, 04 Jan 2021 09:14:39 UTC    
linux-drivers-gpu-4.9.248-1.ph2.x86_64.rpm , sha256 : 94d5802b23dfe91ea53ac1c8d2d3589f2b04b8b8f31cc313ec0e7dd4743e712a , size : 1.5M , build_date : Mon, 04 Jan 2021 09:14:39 UTC    
linux-esx-4.9.248-1.ph2.x86_64.rpm , sha256 : e857aca6facb13a102331f6f2a0924b84f1d71ba097b4db0f01a4eda611d44c1 , size : 8.9M , build_date : Mon, 04 Jan 2021 10:16:34 UTC    
linux-esx-devel-4.9.248-1.ph2.x86_64.rpm , sha256 : 8617fd85f52c6201f601e22a03effb26760c0b70b914ec03934202dd8e5d9f1d , size : 11M , build_date : Mon, 04 Jan 2021 09:05:48 UTC    
linux-esx-docs-4.9.248-1.ph2.x86_64.rpm , sha256 : 9392cc5e0c777f31ec9ab8da9e7883a45b1bebb9b8beb82072252b10927c0e23 , size : 7.3M , build_date : Mon, 04 Jan 2021 09:05:48 UTC    
linux-oprofile-4.9.248-1.ph2.x86_64.rpm , sha256 : 5a7db0ed270e6bf74571f6ef74083b19a5c9ab32ea05a8af98e0df24e79eaa3e , size : 52K , build_date : Mon, 04 Jan 2021 09:14:39 UTC    
linux-secure-4.9.248-1.ph2.x86_64.rpm , sha256 : 99fab33bb5d0a7a10fa9ee3dabb4e8e20673ddca5cf3255abc3436e52b509505 , size : 22M , build_date : Mon, 04 Jan 2021 10:16:11 UTC    
linux-secure-devel-4.9.248-1.ph2.x86_64.rpm , sha256 : 7c3777a43e13a8e2d3156cfcd4ebcbb8ec7f1e62fc86983b48635f46a00fdb93 , size : 11M , build_date : Mon, 04 Jan 2021 09:07:55 UTC    
linux-secure-docs-4.9.248-1.ph2.x86_64.rpm , sha256 : 8e392636d34944e1c03762344eef7e45400e9afd2aa871dc4fd221b97fc2f767 , size : 7.3M , build_date : Mon, 04 Jan 2021 09:07:55 UTC    
linux-secure-lkcm-4.9.248-1.ph2.x86_64.rpm , sha256 : cc76566aff7fef25afacfcbefd377412a0c1ab1de8302f3ec1bf6c38c678cdfd , size : 29K , build_date : Mon, 04 Jan 2021 09:07:55 UTC    
linux-sound-4.9.248-1.ph2.x86_64.rpm , sha256 : 343e541313c52c5935e018d6576fc1264ce7e642210e523e71fa0b510ed9ee69 , size : 274K , build_date : Mon, 04 Jan 2021 09:14:39 UTC    
linux-tools-4.9.248-1.ph2.x86_64.rpm , sha256 : 2fa27c6e1f92c59896fe2355dcde8ed525fb413bf633dba2e6ba2a20d8cc1101 , size : 8.3M , build_date : Mon, 04 Jan 2021 09:14:39 UTC    
openldap-2.4.48-3.ph2.x86_64.rpm , sha256 : 147859a291479d3b5266e5ea56c70b4e938e03a32b51fa02be06b3a5cfde8625 , size : 879K , build_date : Mon, 04 Jan 2021 08:48:23 UTC    

