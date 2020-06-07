# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2020-3.0-0102    
Type : Security   
Severity : {'Critical', 'Important'}    
Issued on : 2020-06-07   
Affected Versions : Photon OS 3.0    
   
## Details   
An update of {'linux-secure', 'vim', 'linux-aws', 'linux', 'runc', 'linux-esx'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
vim - ['[CVE-2019-20807](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-20807)']    
### Important    
linux-secure - ['[CVE-2020-10757](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-10757)']    
linux-aws - ['[CVE-2020-10757](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-10757)']    
linux - ['[CVE-2020-10757](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-10757)']    
runc - ['[CVE-2019-19921](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19921)']    
linux-esx - ['[CVE-2020-10757](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-10757)']    
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux-secure', 'linux-aws', 'linux', 'linux-esx'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-secure-hmacgen-4.19.124-2.ph3.x86_64.rpm , sha256 : 6f802b7cf5179ddd0379aba97673b323cf086f41e6b2829f3e482097bca1215d , size : 25K , build_date : Sat, 06 Jun 2020 02:48:07 UTC    
linux-secure-devel-4.19.124-2.ph3.x86_64.rpm , sha256 : 499df3f2ee2f1fa6e1b683e0be09c3b1d6e2e6e6ca37e83bcf52c73ccb60a123 , size : 13M , build_date : Sat, 06 Jun 2020 02:48:07 UTC    
linux-secure-4.19.124-2.ph3.x86_64.rpm , sha256 : ed80fb15276e53b60468cf0fb6f1bfdcfda087ae0be2d9e433c51e882a1fd568 , size : 23M , build_date : Sat, 06 Jun 2020 03:32:21 UTC    
linux-secure-lkcm-4.19.124-2.ph3.x86_64.rpm , sha256 : c46db8e432d02e998d222cbebc215210c6c68bb3cdc87d4cb5e34be89037267a , size : 27K , build_date : Sat, 06 Jun 2020 02:48:07 UTC    
linux-secure-docs-4.19.124-2.ph3.x86_64.rpm , sha256 : 4f4f44ebca8ee44cb9afbef0b76ad140e4c4d5569e21e848bf59589846fa9a40 , size : 8.2M , build_date : Sat, 06 Jun 2020 02:48:07 UTC    
linux-secure-hmacgen-4.19.124-2.ph3.x86_64.rpm , sha256 : 6f802b7cf5179ddd0379aba97673b323cf086f41e6b2829f3e482097bca1215d , size : 25K , build_date : Sat, 06 Jun 2020 02:48:07 UTC    
linux-secure-devel-4.19.124-2.ph3.x86_64.rpm , sha256 : 499df3f2ee2f1fa6e1b683e0be09c3b1d6e2e6e6ca37e83bcf52c73ccb60a123 , size : 13M , build_date : Sat, 06 Jun 2020 02:48:07 UTC    
linux-secure-4.19.124-2.ph3.x86_64.rpm , sha256 : ed80fb15276e53b60468cf0fb6f1bfdcfda087ae0be2d9e433c51e882a1fd568 , size : 23M , build_date : Sat, 06 Jun 2020 03:32:21 UTC    
linux-secure-lkcm-4.19.124-2.ph3.x86_64.rpm , sha256 : c46db8e432d02e998d222cbebc215210c6c68bb3cdc87d4cb5e34be89037267a , size : 27K , build_date : Sat, 06 Jun 2020 02:48:07 UTC    
linux-secure-docs-4.19.124-2.ph3.x86_64.rpm , sha256 : 4f4f44ebca8ee44cb9afbef0b76ad140e4c4d5569e21e848bf59589846fa9a40 , size : 8.2M , build_date : Sat, 06 Jun 2020 02:48:07 UTC    
vim-extra-8.1.1365-1.ph3.x86_64.rpm , sha256 : 9c62872f4837e0c718f1e58701b86a416bc282e3796b813e1e3083b4eb33a0e6 , size : 9.6M , build_date : Sat, 06 Jun 2020 02:18:55 UTC    
vim-8.1.1365-1.ph3.x86_64.rpm , sha256 : 4afd99e98e04c453c6e36132e733b1c5f71f1eedb6c48c2cd87e64eb95a44bb6 , size : 1.4M , build_date : Sat, 06 Jun 2020 02:18:55 UTC    
vim-extra-8.1.1365-1.ph3.x86_64.rpm , sha256 : 9c62872f4837e0c718f1e58701b86a416bc282e3796b813e1e3083b4eb33a0e6 , size : 9.6M , build_date : Sat, 06 Jun 2020 02:18:55 UTC    
vim-8.1.1365-1.ph3.x86_64.rpm , sha256 : 4afd99e98e04c453c6e36132e733b1c5f71f1eedb6c48c2cd87e64eb95a44bb6 , size : 1.4M , build_date : Sat, 06 Jun 2020 02:18:55 UTC    
linux-aws-4.19.124-2.ph3.x86_64.rpm , sha256 : 8bfc26de6f4c7c813681f08c6a3f799ef3e7ed07a7f858207f5bf5c58df91385 , size : 17M , build_date : Sat, 06 Jun 2020 02:50:14 UTC    
linux-aws-devel-4.19.124-2.ph3.x86_64.rpm , sha256 : ffd0d2af65ca57d8440f6aee6e9defec770335383fc3aeea3b006954ef0421e5 , size : 16M , build_date : Sat, 06 Jun 2020 02:50:14 UTC    
linux-aws-sound-4.19.124-2.ph3.x86_64.rpm , sha256 : 210be539c44567c06caf46638d479a0f376cdca952d0ffe3856fe49e223aafce , size : 241K , build_date : Sat, 06 Jun 2020 02:50:14 UTC    
linux-aws-hmacgen-4.19.124-2.ph3.x86_64.rpm , sha256 : 98589c54037f4030e082abaa4a595c4607e0fc0039f04e897aab706e7c17caf8 , size : 18K , build_date : Sat, 06 Jun 2020 02:50:14 UTC    
linux-aws-drivers-gpu-4.19.124-2.ph3.x86_64.rpm , sha256 : 334085cda1bbc7a6d2ec320fb6ec3ea18a9f08e6f8786a7c0e46b9d00404895a , size : 1.5M , build_date : Sat, 06 Jun 2020 02:50:14 UTC    
linux-aws-oprofile-4.19.124-2.ph3.x86_64.rpm , sha256 : 4508fb86f420a1283c8132d9031353faf604a7099cd483b3e70c015f1d3105c9 , size : 34K , build_date : Sat, 06 Jun 2020 02:50:14 UTC    
linux-aws-docs-4.19.124-2.ph3.x86_64.rpm , sha256 : d8b9263f8306a6439883739198e156f55b8e44a6e17a3b74432d27fb68c9c59a , size : 8.2M , build_date : Sat, 06 Jun 2020 02:50:14 UTC    
linux-aws-4.19.124-2.ph3.x86_64.rpm , sha256 : 8bfc26de6f4c7c813681f08c6a3f799ef3e7ed07a7f858207f5bf5c58df91385 , size : 17M , build_date : Sat, 06 Jun 2020 02:50:14 UTC    
linux-aws-devel-4.19.124-2.ph3.x86_64.rpm , sha256 : ffd0d2af65ca57d8440f6aee6e9defec770335383fc3aeea3b006954ef0421e5 , size : 16M , build_date : Sat, 06 Jun 2020 02:50:14 UTC    
linux-aws-sound-4.19.124-2.ph3.x86_64.rpm , sha256 : 210be539c44567c06caf46638d479a0f376cdca952d0ffe3856fe49e223aafce , size : 241K , build_date : Sat, 06 Jun 2020 02:50:14 UTC    
linux-aws-hmacgen-4.19.124-2.ph3.x86_64.rpm , sha256 : 98589c54037f4030e082abaa4a595c4607e0fc0039f04e897aab706e7c17caf8 , size : 18K , build_date : Sat, 06 Jun 2020 02:50:14 UTC    
linux-aws-drivers-gpu-4.19.124-2.ph3.x86_64.rpm , sha256 : 334085cda1bbc7a6d2ec320fb6ec3ea18a9f08e6f8786a7c0e46b9d00404895a , size : 1.5M , build_date : Sat, 06 Jun 2020 02:50:14 UTC    
linux-aws-oprofile-4.19.124-2.ph3.x86_64.rpm , sha256 : 4508fb86f420a1283c8132d9031353faf604a7099cd483b3e70c015f1d3105c9 , size : 34K , build_date : Sat, 06 Jun 2020 02:50:14 UTC    
linux-aws-docs-4.19.124-2.ph3.x86_64.rpm , sha256 : d8b9263f8306a6439883739198e156f55b8e44a6e17a3b74432d27fb68c9c59a , size : 8.2M , build_date : Sat, 06 Jun 2020 02:50:14 UTC    
linux-aws-4.19.124-2.ph3.x86_64.rpm , sha256 : 8bfc26de6f4c7c813681f08c6a3f799ef3e7ed07a7f858207f5bf5c58df91385 , size : 17M , build_date : Sat, 06 Jun 2020 02:50:14 UTC    
linux-secure-hmacgen-4.19.124-2.ph3.x86_64.rpm , sha256 : 6f802b7cf5179ddd0379aba97673b323cf086f41e6b2829f3e482097bca1215d , size : 25K , build_date : Sat, 06 Jun 2020 02:48:07 UTC    
linux-aws-devel-4.19.124-2.ph3.x86_64.rpm , sha256 : ffd0d2af65ca57d8440f6aee6e9defec770335383fc3aeea3b006954ef0421e5 , size : 16M , build_date : Sat, 06 Jun 2020 02:50:14 UTC    
linux-python3-perf-4.19.124-2.ph3.x86_64.rpm , sha256 : f7ee612caac0824cd353c387e8c51e3fd73dab145eb32dbfb16ffbc5e14d337c , size : 156K , build_date : Sat, 06 Jun 2020 02:51:39 UTC    
linux-secure-devel-4.19.124-2.ph3.x86_64.rpm , sha256 : 499df3f2ee2f1fa6e1b683e0be09c3b1d6e2e6e6ca37e83bcf52c73ccb60a123 , size : 13M , build_date : Sat, 06 Jun 2020 02:48:07 UTC    
linux-hmacgen-4.19.124-2.ph3.x86_64.rpm , sha256 : f2d5b5ac84247f9a863222827deb09f088e83d4365e3037c0e26cbfc71aba904 , size : 34K , build_date : Sat, 06 Jun 2020 02:51:39 UTC    
linux-aws-sound-4.19.124-2.ph3.x86_64.rpm , sha256 : 210be539c44567c06caf46638d479a0f376cdca952d0ffe3856fe49e223aafce , size : 241K , build_date : Sat, 06 Jun 2020 02:50:14 UTC    
linux-aws-hmacgen-4.19.124-2.ph3.x86_64.rpm , sha256 : 98589c54037f4030e082abaa4a595c4607e0fc0039f04e897aab706e7c17caf8 , size : 18K , build_date : Sat, 06 Jun 2020 02:50:14 UTC    
linux-aws-drivers-gpu-4.19.124-2.ph3.x86_64.rpm , sha256 : 334085cda1bbc7a6d2ec320fb6ec3ea18a9f08e6f8786a7c0e46b9d00404895a , size : 1.5M , build_date : Sat, 06 Jun 2020 02:50:14 UTC    
linux-secure-4.19.124-2.ph3.x86_64.rpm , sha256 : ed80fb15276e53b60468cf0fb6f1bfdcfda087ae0be2d9e433c51e882a1fd568 , size : 23M , build_date : Sat, 06 Jun 2020 03:32:21 UTC    
linux-drivers-gpu-4.19.124-2.ph3.x86_64.rpm , sha256 : 433ab9c295a23e94288c40444a351987c42d782d094865499669edda9d99f994 , size : 1.5M , build_date : Sat, 06 Jun 2020 02:51:39 UTC    
linux-drivers-sound-4.19.124-2.ph3.x86_64.rpm , sha256 : 06a358037303143f52598b1d7ce346e035a771ad2e63169dd9d50b4adb1c98dc , size : 536K , build_date : Sat, 06 Jun 2020 02:51:39 UTC    
linux-secure-lkcm-4.19.124-2.ph3.x86_64.rpm , sha256 : c46db8e432d02e998d222cbebc215210c6c68bb3cdc87d4cb5e34be89037267a , size : 27K , build_date : Sat, 06 Jun 2020 02:48:07 UTC    
linux-tools-4.19.124-2.ph3.x86_64.rpm , sha256 : ed5d873e9fc3b9eaa34eca65b16193d39e32dfecb4f3efadec9ca968d02e96e4 , size : 9.8M , build_date : Sat, 06 Jun 2020 02:51:39 UTC    
linux-esx-4.19.124-3.ph3.x86_64.rpm , sha256 : da9fccb7cc0015ab74f95e30c1c0b15788e751a40f126a7ae6ff1152cd9f34d3 , size : 10M , build_date : Sat, 06 Jun 2020 03:32:05 UTC    
linux-esx-docs-4.19.124-3.ph3.x86_64.rpm , sha256 : 5e7253851e9a9cc48d04b382bfcdb560e0b500d6927b82944f2dca27ca0f2d34 , size : 8.2M , build_date : Sat, 06 Jun 2020 02:47:25 UTC    
linux-4.19.124-2.ph3.x86_64.rpm , sha256 : 3555640ac4c58b53a991fb523d931519fa2dca88b69e1ea2db0b3ddae38065e8 , size : 22M , build_date : Sat, 06 Jun 2020 03:32:21 UTC    
linux-aws-oprofile-4.19.124-2.ph3.x86_64.rpm , sha256 : 4508fb86f420a1283c8132d9031353faf604a7099cd483b3e70c015f1d3105c9 , size : 34K , build_date : Sat, 06 Jun 2020 02:50:14 UTC    
linux-aws-docs-4.19.124-2.ph3.x86_64.rpm , sha256 : d8b9263f8306a6439883739198e156f55b8e44a6e17a3b74432d27fb68c9c59a , size : 8.2M , build_date : Sat, 06 Jun 2020 02:50:14 UTC    
linux-docs-4.19.124-2.ph3.x86_64.rpm , sha256 : b76a9b1ecb8a501ab47e7f23d036e2f5fe435167b2419b344237f95f0a1fa65a , size : 8.2M , build_date : Sat, 06 Jun 2020 02:51:39 UTC    
linux-esx-devel-4.19.124-3.ph3.x86_64.rpm , sha256 : 1be28a4f9a6655c2ebe398539ceb8c0ed8425893b20c56f7ba673fb3e1869cd2 , size : 12M , build_date : Sat, 06 Jun 2020 02:47:25 UTC    
linux-secure-docs-4.19.124-2.ph3.x86_64.rpm , sha256 : 4f4f44ebca8ee44cb9afbef0b76ad140e4c4d5569e21e848bf59589846fa9a40 , size : 8.2M , build_date : Sat, 06 Jun 2020 02:48:07 UTC    
linux-esx-hmacgen-4.19.124-3.ph3.x86_64.rpm , sha256 : 382b4121ac64a69c2cbd9abcce838fd432cbc4b64a80f755450cc94534e61ac5 , size : 30K , build_date : Sat, 06 Jun 2020 02:47:25 UTC    
linux-oprofile-4.19.124-2.ph3.x86_64.rpm , sha256 : 7a514f36b16fdc572c43097fba26859d1da3bb7393aa0661c2811273bb352412 , size : 49K , build_date : Sat, 06 Jun 2020 02:51:39 UTC    
linux-devel-4.19.124-2.ph3.x86_64.rpm , sha256 : af5fca3f47219d33c910e91970a037c7a12ad88276255f00cbceefb8cfdecfdc , size : 13M , build_date : Sat, 06 Jun 2020 02:51:39 UTC    
linux-aws-4.19.124-2.ph3.x86_64.rpm , sha256 : 8bfc26de6f4c7c813681f08c6a3f799ef3e7ed07a7f858207f5bf5c58df91385 , size : 17M , build_date : Sat, 06 Jun 2020 02:50:14 UTC    
linux-secure-hmacgen-4.19.124-2.ph3.x86_64.rpm , sha256 : 6f802b7cf5179ddd0379aba97673b323cf086f41e6b2829f3e482097bca1215d , size : 25K , build_date : Sat, 06 Jun 2020 02:48:07 UTC    
linux-aws-devel-4.19.124-2.ph3.x86_64.rpm , sha256 : ffd0d2af65ca57d8440f6aee6e9defec770335383fc3aeea3b006954ef0421e5 , size : 16M , build_date : Sat, 06 Jun 2020 02:50:14 UTC    
linux-python3-perf-4.19.124-2.ph3.x86_64.rpm , sha256 : f7ee612caac0824cd353c387e8c51e3fd73dab145eb32dbfb16ffbc5e14d337c , size : 156K , build_date : Sat, 06 Jun 2020 02:51:39 UTC    
linux-secure-devel-4.19.124-2.ph3.x86_64.rpm , sha256 : 499df3f2ee2f1fa6e1b683e0be09c3b1d6e2e6e6ca37e83bcf52c73ccb60a123 , size : 13M , build_date : Sat, 06 Jun 2020 02:48:07 UTC    
linux-hmacgen-4.19.124-2.ph3.x86_64.rpm , sha256 : f2d5b5ac84247f9a863222827deb09f088e83d4365e3037c0e26cbfc71aba904 , size : 34K , build_date : Sat, 06 Jun 2020 02:51:39 UTC    
linux-aws-sound-4.19.124-2.ph3.x86_64.rpm , sha256 : 210be539c44567c06caf46638d479a0f376cdca952d0ffe3856fe49e223aafce , size : 241K , build_date : Sat, 06 Jun 2020 02:50:14 UTC    
linux-aws-hmacgen-4.19.124-2.ph3.x86_64.rpm , sha256 : 98589c54037f4030e082abaa4a595c4607e0fc0039f04e897aab706e7c17caf8 , size : 18K , build_date : Sat, 06 Jun 2020 02:50:14 UTC    
linux-aws-drivers-gpu-4.19.124-2.ph3.x86_64.rpm , sha256 : 334085cda1bbc7a6d2ec320fb6ec3ea18a9f08e6f8786a7c0e46b9d00404895a , size : 1.5M , build_date : Sat, 06 Jun 2020 02:50:14 UTC    
linux-secure-4.19.124-2.ph3.x86_64.rpm , sha256 : ed80fb15276e53b60468cf0fb6f1bfdcfda087ae0be2d9e433c51e882a1fd568 , size : 23M , build_date : Sat, 06 Jun 2020 03:32:21 UTC    
linux-drivers-gpu-4.19.124-2.ph3.x86_64.rpm , sha256 : 433ab9c295a23e94288c40444a351987c42d782d094865499669edda9d99f994 , size : 1.5M , build_date : Sat, 06 Jun 2020 02:51:39 UTC    
linux-drivers-sound-4.19.124-2.ph3.x86_64.rpm , sha256 : 06a358037303143f52598b1d7ce346e035a771ad2e63169dd9d50b4adb1c98dc , size : 536K , build_date : Sat, 06 Jun 2020 02:51:39 UTC    
linux-secure-lkcm-4.19.124-2.ph3.x86_64.rpm , sha256 : c46db8e432d02e998d222cbebc215210c6c68bb3cdc87d4cb5e34be89037267a , size : 27K , build_date : Sat, 06 Jun 2020 02:48:07 UTC    
linux-tools-4.19.124-2.ph3.x86_64.rpm , sha256 : ed5d873e9fc3b9eaa34eca65b16193d39e32dfecb4f3efadec9ca968d02e96e4 , size : 9.8M , build_date : Sat, 06 Jun 2020 02:51:39 UTC    
linux-esx-4.19.124-3.ph3.x86_64.rpm , sha256 : da9fccb7cc0015ab74f95e30c1c0b15788e751a40f126a7ae6ff1152cd9f34d3 , size : 10M , build_date : Sat, 06 Jun 2020 03:32:05 UTC    
linux-esx-docs-4.19.124-3.ph3.x86_64.rpm , sha256 : 5e7253851e9a9cc48d04b382bfcdb560e0b500d6927b82944f2dca27ca0f2d34 , size : 8.2M , build_date : Sat, 06 Jun 2020 02:47:25 UTC    
linux-4.19.124-2.ph3.x86_64.rpm , sha256 : 3555640ac4c58b53a991fb523d931519fa2dca88b69e1ea2db0b3ddae38065e8 , size : 22M , build_date : Sat, 06 Jun 2020 03:32:21 UTC    
linux-aws-oprofile-4.19.124-2.ph3.x86_64.rpm , sha256 : 4508fb86f420a1283c8132d9031353faf604a7099cd483b3e70c015f1d3105c9 , size : 34K , build_date : Sat, 06 Jun 2020 02:50:14 UTC    
linux-aws-docs-4.19.124-2.ph3.x86_64.rpm , sha256 : d8b9263f8306a6439883739198e156f55b8e44a6e17a3b74432d27fb68c9c59a , size : 8.2M , build_date : Sat, 06 Jun 2020 02:50:14 UTC    
linux-docs-4.19.124-2.ph3.x86_64.rpm , sha256 : b76a9b1ecb8a501ab47e7f23d036e2f5fe435167b2419b344237f95f0a1fa65a , size : 8.2M , build_date : Sat, 06 Jun 2020 02:51:39 UTC    
linux-esx-devel-4.19.124-3.ph3.x86_64.rpm , sha256 : 1be28a4f9a6655c2ebe398539ceb8c0ed8425893b20c56f7ba673fb3e1869cd2 , size : 12M , build_date : Sat, 06 Jun 2020 02:47:25 UTC    
linux-secure-docs-4.19.124-2.ph3.x86_64.rpm , sha256 : 4f4f44ebca8ee44cb9afbef0b76ad140e4c4d5569e21e848bf59589846fa9a40 , size : 8.2M , build_date : Sat, 06 Jun 2020 02:48:07 UTC    
linux-esx-hmacgen-4.19.124-3.ph3.x86_64.rpm , sha256 : 382b4121ac64a69c2cbd9abcce838fd432cbc4b64a80f755450cc94534e61ac5 , size : 30K , build_date : Sat, 06 Jun 2020 02:47:25 UTC    
linux-oprofile-4.19.124-2.ph3.x86_64.rpm , sha256 : 7a514f36b16fdc572c43097fba26859d1da3bb7393aa0661c2811273bb352412 , size : 49K , build_date : Sat, 06 Jun 2020 02:51:39 UTC    
linux-devel-4.19.124-2.ph3.x86_64.rpm , sha256 : af5fca3f47219d33c910e91970a037c7a12ad88276255f00cbceefb8cfdecfdc , size : 13M , build_date : Sat, 06 Jun 2020 02:51:39 UTC    
runc-doc-1.0.0.rc9-3.ph3.x86_64.rpm , sha256 : 45760f8c1b655637d5327fd5adb5ccde3a1ba5e7e91bfbbc8b65d75b0dcca65b , size : 15K , build_date : Sat, 06 Jun 2020 02:16:37 UTC    
runc-1.0.0.rc9-3.ph3.x86_64.rpm , sha256 : 1de2404ae56192341ccbe436f1a36c48209fca49d755bc042d3543f1a6352ea3 , size : 3.2M , build_date : Sat, 06 Jun 2020 02:16:37 UTC    
runc-doc-1.0.0.rc9-3.ph3.x86_64.rpm , sha256 : 45760f8c1b655637d5327fd5adb5ccde3a1ba5e7e91bfbbc8b65d75b0dcca65b , size : 15K , build_date : Sat, 06 Jun 2020 02:16:37 UTC    
runc-1.0.0.rc9-3.ph3.x86_64.rpm , sha256 : 1de2404ae56192341ccbe436f1a36c48209fca49d755bc042d3543f1a6352ea3 , size : 3.2M , build_date : Sat, 06 Jun 2020 02:16:37 UTC    
linux-esx-4.19.124-3.ph3.x86_64.rpm , sha256 : da9fccb7cc0015ab74f95e30c1c0b15788e751a40f126a7ae6ff1152cd9f34d3 , size : 10M , build_date : Sat, 06 Jun 2020 03:32:05 UTC    
linux-esx-docs-4.19.124-3.ph3.x86_64.rpm , sha256 : 5e7253851e9a9cc48d04b382bfcdb560e0b500d6927b82944f2dca27ca0f2d34 , size : 8.2M , build_date : Sat, 06 Jun 2020 02:47:25 UTC    
linux-esx-devel-4.19.124-3.ph3.x86_64.rpm , sha256 : 1be28a4f9a6655c2ebe398539ceb8c0ed8425893b20c56f7ba673fb3e1869cd2 , size : 12M , build_date : Sat, 06 Jun 2020 02:47:25 UTC    
linux-esx-hmacgen-4.19.124-3.ph3.x86_64.rpm , sha256 : 382b4121ac64a69c2cbd9abcce838fd432cbc4b64a80f755450cc94534e61ac5 , size : 30K , build_date : Sat, 06 Jun 2020 02:47:25 UTC    
linux-esx-4.19.124-3.ph3.x86_64.rpm , sha256 : da9fccb7cc0015ab74f95e30c1c0b15788e751a40f126a7ae6ff1152cd9f34d3 , size : 10M , build_date : Sat, 06 Jun 2020 03:32:05 UTC    
linux-esx-docs-4.19.124-3.ph3.x86_64.rpm , sha256 : 5e7253851e9a9cc48d04b382bfcdb560e0b500d6927b82944f2dca27ca0f2d34 , size : 8.2M , build_date : Sat, 06 Jun 2020 02:47:25 UTC    
linux-esx-devel-4.19.124-3.ph3.x86_64.rpm , sha256 : 1be28a4f9a6655c2ebe398539ceb8c0ed8425893b20c56f7ba673fb3e1869cd2 , size : 12M , build_date : Sat, 06 Jun 2020 02:47:25 UTC    
linux-esx-hmacgen-4.19.124-3.ph3.x86_64.rpm , sha256 : 382b4121ac64a69c2cbd9abcce838fd432cbc4b64a80f755450cc94534e61ac5 , size : 30K , build_date : Sat, 06 Jun 2020 02:47:25 UTC    
