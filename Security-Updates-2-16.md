# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2018-2.0-0016    
Type : Security   
Severity : {'Low', 'Moderate', 'Critical', 'Important'}    
Issued on : 2018-02-14   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'linux', 'curl', 'binutils', 'postgresql', 'libtiff'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
curl - ['[CVE-2017-8817](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-8817)', '[CVE-2017-8816](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-8816)', '[CVE-2018-1000007](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1000007)']    
### Important    
linux - ['[CVE-2018-5344](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-5344)']    
### Moderate    
libtiff - ['[CVE-2017-9935](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-9935)']   
postgresql - ['[CVE-2018-1052](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1052)', '[CVE-2018-1053](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1053)']   
### Low   
binutils - ['[CVE-2017-14930](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-14930)', '[CVE-2017-14932](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-14932)', '[CVE-2017-14933](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-14933)', '[CVE-2017-14938](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-14938)', '[CVE-2017-14939](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-14939)', '[CVE-2017-14940](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-14940)', '[CVE-2017-14934](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-14934)', '[CVE-2017-14974](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-14974)', '[CVE-2017-17123](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-17123)', '[CVE-2017-17080](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-17080)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-api-headers-4.9.80-1.ph2.noarch.rpm , sha256 : 51cfd4e81219d66a0d98aba4ebcebb9d5199b124109fc90f75ff8afaef48ea83 , size : 1.2M , date : 2018-02-14    
linux-aws-tools-4.9.80-1.ph2.x86_64.rpm , sha256 : 72ee4dc6069d9918a775ca4a01103b61a950517c568b1c6432a3616067d2b317 , size : 8.2M , date : 2018-02-14    
linux-4.9.80-1.ph2.x86_64.rpm , sha256 : f2330e1543988b2e3ce38dc8da225f862d5b8b82b14098bb7a543ddb7048e84a , size : 19M , date : 2018-02-14    
linux-esx-debuginfo-4.9.80-1.ph2.x86_64.rpm , sha256 : a1852f6e929f7ae57176010eb4f6fffe02aff222560ad3493902cc8e35d99cd9 , size : 202M , date : 2018-02-14    
linux-sound-4.9.80-1.ph2.x86_64.rpm , sha256 : 4e6ef6f74d4fb1b2549dceed97556a94af27dc53a3d2dea07f4ba8b4d9077030 , size : 261K , date : 2018-02-14    
linux-esx-docs-4.9.80-1.ph2.x86_64.rpm , sha256 : a967c3cc80ea84ccafe16669f615c5eb3e34c78fdb84656a7ca8daba88315d37 , size : 7.3M , date : 2018-02-14    
linux-aws-sound-4.9.80-1.ph2.x86_64.rpm , sha256 : f5f7fe30020f1e326732ba45bb21f6a4877d86f0fa9abba7ff7c35bbcc903465 , size : 249K , date : 2018-02-14    
linux-secure-docs-4.9.80-1.ph2.x86_64.rpm , sha256 : 92075e08664c024d641cb7852ce479d65ded3082722e054d6b0723478c0b8b9b , size : 7.3M , date : 2018-02-14    
linux-aws-docs-4.9.80-1.ph2.x86_64.rpm , sha256 : 4245afba273eb6d5182adf035c0d702a1f5fe3dfa144d4047f3230d173c44804 , size : 7.3M , date : 2018-02-14    
linux-esx-4.9.80-1.ph2.x86_64.rpm , sha256 : 4da8e88a51408b6bf18a01547a6da819001efa64a81ff6eb4d117344ab67a5d7 , size : 7.8M , date : 2018-02-14    
linux-secure-devel-4.9.80-1.ph2.x86_64.rpm , sha256 : 455c251656a441eadf324d45a675819ea771efcdf2243dc185ba17f08e748ae6 , size : 11M , date : 2018-02-14    
linux-secure-4.9.80-1.ph2.x86_64.rpm , sha256 : c64e8dcd9bb23f6f324c8c4ef4317d002579adabef388babd856466afc153030 , size : 21M , date : 2018-02-14    
linux-devel-4.9.80-1.ph2.x86_64.rpm , sha256 : a6621b3cd01baf1ad54b2fa0e428024645a57c98712d1a345a1fcdb921c26eaf , size : 11M , date : 2018-02-14    
linux-drivers-gpu-4.9.80-1.ph2.x86_64.rpm , sha256 : 3659f498035c3a38e044f124608634eaea184a60a2efd161fec31e335f9092f5 , size : 1.5M , date : 2018-02-14    
linux-debuginfo-4.9.80-1.ph2.x86_64.rpm , sha256 : 300833fca31a337848e850fd936413d5e004beffa36153656571043c880c2db7 , size : 453M , date : 2018-02-14    
linux-oprofile-4.9.80-1.ph2.x86_64.rpm , sha256 : b965656b2aac306b418af879a5258ebd176d42dca0424fb846b49c00abfd7e7e , size : 42K , date : 2018-02-14    
linux-tools-4.9.80-1.ph2.x86_64.rpm , sha256 : 5eba840fcdd2a8f9cfae595b7ae6823eae6221ac8309d52d87e41f8e047690d9 , size : 8.2M , date : 2018-02-14    
linux-docs-4.9.80-1.ph2.x86_64.rpm , sha256 : 4e09934a7efc5164e3bc73041d436a745ca34b61ec8ecfb3c1e3337187a7eb23 , size : 7.3M , date : 2018-02-14    
linux-esx-devel-4.9.80-1.ph2.x86_64.rpm , sha256 : 4b897c16680db2b368f60230779379f8cda3d8da61b80e88b4dd45d29f9d4c97 , size : 11M , date : 2018-02-14    
linux-secure-lkcm-4.9.80-1.ph2.x86_64.rpm , sha256 : 4f19f00bfaecaf040c345beded0ca6c6e1db61ed465833d84af513432b0dccfc , size : 21K , date : 2018-02-14    
linux-secure-debuginfo-4.9.80-1.ph2.x86_64.rpm , sha256 : 3d02482e634becd6f5aaa867b771b280be65a2a352adf8f7f1007e0c4e313547 , size : 179M , date : 2018-02-14    
linux-aws-oprofile-4.9.80-1.ph2.x86_64.rpm , sha256 : e109a0255d69a834a8627343082273b8cba24481819f5570037785a7624d45e1 , size : 29K , date : 2018-02-14    
linux-aws-4.9.80-1.ph2.x86_64.rpm , sha256 : 757ab360ff1e419165503bc51faef6ef8f65c2c467ec30fb1e2f51f909308e5e , size : 19M , date : 2018-02-14    
linux-aws-drivers-gpu-4.9.80-1.ph2.x86_64.rpm , sha256 : 9fc69f568a72c7eb04a3d302a525d5112051afc6e1951923ae530e8070ca2dea , size : 1.4M , date : 2018-02-14    
linux-aws-devel-4.9.80-1.ph2.x86_64.rpm , sha256 : 100ba53210ee33f42a754a5f020bb85510041ea44c450b9f23fa1402f2d88a0b , size : 11M , date : 2018-02-14    
linux-aws-debuginfo-4.9.80-1.ph2.x86_64.rpm , sha256 : 5069e781fc523f4104740d17f8ab0274849a728eb95d0d0a1309441155336aeb , size : 453M , date : 2018-02-14    
curl-debuginfo-7.58.0-1.ph2.x86_64.rpm , sha256 : 151aee1a1f0e1ff9a931088e71100106e39cf9490e52bf89b1054e38bffe8981 , size : 35K , date : 2018-02-14    
curl-devel-7.58.0-1.ph2.x86_64.rpm , sha256 : 8e26e91c8d2e941eb82bf02440b1597013992ca43365a3f629f62df9d3cef18d , size : 645K , date : 2018-02-14    
curl-libs-7.58.0-1.ph2.x86_64.rpm , sha256 : 44988517dc262d3eb6c9fec8eba3bbbfb77a1935dd7a4c73f55b8be104557e3e , size : 258K , date : 2018-02-14    
curl-7.58.0-1.ph2.x86_64.rpm , sha256 : 7dad22e0ae344e266c807f4046fd30561816ede57651274a0afc8fc32c7320df , size : 177K , date : 2018-02-14    
binutils-2.30-1.ph2.x86_64.rpm , sha256 : e64d7e0ebee9af9dee261d6171bd29aaa95a36ba53137b7bd695fb51fa9ee715 , size : 8.2M , date : 2018-02-14    
binutils-debuginfo-2.30-1.ph2.x86_64.rpm , sha256 : 057ec1083a3ba6d6222ab82aae051be4981c143236d2aac1192c67691ecb7dbc , size : 44M , date : 2018-02-14    
binutils-devel-2.30-1.ph2.x86_64.rpm , sha256 : 61cc791287ce5133662589726104303efdd719bfd0c3794e26d03239c9de0f55 , size : 784K , date : 2018-02-14    
postgresql-debuginfo-9.6.7-1.ph2.x86_64.rpm , sha256 : e9c7f4d2357796faddc89b0091d8f611c5195cbbd161a0c4bb6802698a1de6f4 , size : 573K , date : 2018-02-14    
postgresql-9.6.7-1.ph2.x86_64.rpm , sha256 : 3872e7ac6f07f5b4e5c39b8b978edd88d6a01f2661425676e49ac01bc2f1720c , size : 5.8M , date : 2018-02-14    
postgresql-devel-9.6.7-1.ph2.x86_64.rpm , sha256 : 7d9900b2c7d4bbf5a8ffe54683addcd8d777b7bf00c338cc685ae0e3b6552fb2 , size : 1.2M , date : 2018-02-14    
postgresql-libs-9.6.7-1.ph2.x86_64.rpm , sha256 : 8f2f1b4020bebed11b5166b5b1b937bcf85f2219443dc523f6f0bd6684b98dc2 , size : 1.1M , date : 2018-02-14    
libtiff-4.0.9-2.ph2.x86_64.rpm , sha256 : cfbc138817550ead518f9abfe800d6312cc8b1857e9ca82e5e861ed58c3a1ce6 , size : 453K , date : 2018-02-14    
libtiff-devel-4.0.9-2.ph2.x86_64.rpm , sha256 : a5fa3013bb7c14fd41f1261a766e04ef25baed5c7d8d991e99a53ff60cb36d21 , size : 549K , date : 2018-02-14    
libtiff-debuginfo-4.0.9-2.ph2.x86_64.rpm , sha256 : 61d6cdbfca93f1602c97e352f7fd1e778159dd2f97dd16e8d0167a63b7aca9bf , size : 1.2M , date : 2018-02-14    

