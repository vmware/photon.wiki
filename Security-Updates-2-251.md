# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2020-2.0-0251    
Type : Security   
Severity : {'Critical', 'Important', 'Moderate'}    
Issued on : 2020-06-06   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'linux', 'linux-esx', 'linux-aws', 'vim', 'erlang', 'linux-secure'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
vim - ['[CVE-2019-20807](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-20807)']    
### Important    
linux - ['[CVE-2020-10757](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-10757)']    
linux-secure - ['[CVE-2020-10757](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-10757)']    
linux-esx - ['[CVE-2020-10757](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-10757)']    
linux-aws - ['[CVE-2020-10757](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-10757)']    
### Moderate    
erlang - ['[CVE-2017-1000385](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-1000385)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux', 'linux-esx', 'linux-aws', 'linux-secure'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-esx-docs-4.9.224-3.ph2.x86_64.rpm , sha256 : 80a26baa61fe9ba3b991f83b9950bd84aa51cd6386314d6f5b558905efb9af35 , size : 7.3M , build_date : Fri, 05 Jun 2020 21:24:04 UTC    
linux-secure-docs-4.9.224-3.ph2.x86_64.rpm , sha256 : 66632241d5a4eaf3a1dcaf2488145f7d743499e2e6d1fdb42849b8eb6d82ac30 , size : 7.3M , build_date : Fri, 05 Jun 2020 21:23:48 UTC    
linux-aws-4.9.224-3.ph2.x86_64.rpm , sha256 : d1e14da00f466f089024d30a233a04c693491259e695a23b4281f1c8c1556ca8 , size : 17M , build_date : Fri, 05 Jun 2020 21:27:43 UTC    
linux-4.9.224-3.ph2.x86_64.rpm , sha256 : d88e41a156766e9933cded110bd9930ff2eb68adce758ffc43c9cdcf9ebbc996 , size : 20M , build_date : Fri, 05 Jun 2020 22:22:53 UTC    
linux-oprofile-4.9.224-3.ph2.x86_64.rpm , sha256 : 1fe5737b1a1ea58c2c8bfd407651c9ca9d0e0736d3a259cf48c1a12858188c05 , size : 50K , build_date : Fri, 05 Jun 2020 21:28:38 UTC    
linux-aws-sound-4.9.224-3.ph2.x86_64.rpm , sha256 : 38e2f4509a0ee97ad21935b5cd175bf5cd235fe08283c70e0407432af2dd2569 , size : 265K , build_date : Fri, 05 Jun 2020 21:27:43 UTC    
linux-esx-devel-4.9.224-3.ph2.x86_64.rpm , sha256 : a376b06ad7a40dc44a41f7e2941f780592f9943bc64cd8452a138cd960ff4252 , size : 11M , build_date : Fri, 05 Jun 2020 21:24:04 UTC    
linux-secure-4.9.224-3.ph2.x86_64.rpm , sha256 : 945db76e44617babe7aaba5e659b7b6c8dcaed401eaca8f76b10b34e85c7b28c , size : 22M , build_date : Fri, 05 Jun 2020 22:23:59 UTC    
linux-devel-4.9.224-3.ph2.x86_64.rpm , sha256 : f3af76ee10fa0cb04257c79b6c218897abfd980b5ecf9bee486a7aaea081ded1 , size : 11M , build_date : Fri, 05 Jun 2020 21:28:38 UTC    
linux-sound-4.9.224-3.ph2.x86_64.rpm , sha256 : e1640c84b43ddc187db4e0124993cbf972debb9964d276cb6e8d013867c77ed3 , size : 271K , build_date : Fri, 05 Jun 2020 21:28:38 UTC    
linux-drivers-gpu-4.9.224-3.ph2.x86_64.rpm , sha256 : 2a0fcb89d2052c5c0ef642e02a230936b402b266091d5a988953e149e034850d , size : 1.5M , build_date : Fri, 05 Jun 2020 21:28:38 UTC    
linux-aws-oprofile-4.9.224-3.ph2.x86_64.rpm , sha256 : d5dd9993f54692a002e770f80b79c266da2bfee036c67c04723ffc6f520b0ec1 , size : 37K , build_date : Fri, 05 Jun 2020 21:27:43 UTC    
linux-aws-drivers-gpu-4.9.224-3.ph2.x86_64.rpm , sha256 : 2d8fb2bd99153d9a35725ea4cf28a50189b5ee2904c1e66fe95ea0b94462890f , size : 1.5M , build_date : Fri, 05 Jun 2020 21:27:43 UTC    
linux-esx-4.9.224-3.ph2.x86_64.rpm , sha256 : 1a72527ee15f377b67340a282272bad326f9e9b03e243ae62169d865d1d4465e , size : 8.9M , build_date : Fri, 05 Jun 2020 22:22:53 UTC    
linux-docs-4.9.224-3.ph2.x86_64.rpm , sha256 : 07c64704ce7e5a7fe9b4d1627ee2142a7213951bb825f4f9ab0584771713891c , size : 7.3M , build_date : Fri, 05 Jun 2020 21:28:38 UTC    
linux-secure-devel-4.9.224-3.ph2.x86_64.rpm , sha256 : b464aa119991a71d2c44ef3a26b01bbb0cfe8df22ffc41b3602f1137a12aa338 , size : 11M , build_date : Fri, 05 Jun 2020 21:23:48 UTC    
linux-aws-devel-4.9.224-3.ph2.x86_64.rpm , sha256 : 33a2032a10209620cbc7a14aca2e6f61df7a6ac42cacc033df201fed92cebe43 , size : 11M , build_date : Fri, 05 Jun 2020 21:27:43 UTC    
linux-aws-docs-4.9.224-3.ph2.x86_64.rpm , sha256 : 2391c751adeafc5991ebaa258c2b7050188210cabd37b924486ce08a53ef3754 , size : 7.3M , build_date : Fri, 05 Jun 2020 21:27:43 UTC    
linux-secure-lkcm-4.9.224-3.ph2.x86_64.rpm , sha256 : 7109767c8d2faa827cf8503b3dc1964f3b7fdccd0bd8767063cae97ecb6a7134 , size : 27K , build_date : Fri, 05 Jun 2020 21:23:48 UTC    
linux-tools-4.9.224-3.ph2.x86_64.rpm , sha256 : 8482761ef378a3028531d5ee7ce91e8837a613e73f865201fcf69b51fba4fd62 , size : 8.3M , build_date : Fri, 05 Jun 2020 21:28:38 UTC    
linux-esx-docs-4.9.224-3.ph2.x86_64.rpm , sha256 : 80a26baa61fe9ba3b991f83b9950bd84aa51cd6386314d6f5b558905efb9af35 , size : 7.3M , build_date : Fri, 05 Jun 2020 21:24:04 UTC    
linux-esx-devel-4.9.224-3.ph2.x86_64.rpm , sha256 : a376b06ad7a40dc44a41f7e2941f780592f9943bc64cd8452a138cd960ff4252 , size : 11M , build_date : Fri, 05 Jun 2020 21:24:04 UTC    
linux-esx-4.9.224-3.ph2.x86_64.rpm , sha256 : 1a72527ee15f377b67340a282272bad326f9e9b03e243ae62169d865d1d4465e , size : 8.9M , build_date : Fri, 05 Jun 2020 22:22:53 UTC    
linux-aws-4.9.224-3.ph2.x86_64.rpm , sha256 : d1e14da00f466f089024d30a233a04c693491259e695a23b4281f1c8c1556ca8 , size : 17M , build_date : Fri, 05 Jun 2020 21:27:43 UTC    
linux-aws-sound-4.9.224-3.ph2.x86_64.rpm , sha256 : 38e2f4509a0ee97ad21935b5cd175bf5cd235fe08283c70e0407432af2dd2569 , size : 265K , build_date : Fri, 05 Jun 2020 21:27:43 UTC    
linux-aws-oprofile-4.9.224-3.ph2.x86_64.rpm , sha256 : d5dd9993f54692a002e770f80b79c266da2bfee036c67c04723ffc6f520b0ec1 , size : 37K , build_date : Fri, 05 Jun 2020 21:27:43 UTC    
linux-aws-drivers-gpu-4.9.224-3.ph2.x86_64.rpm , sha256 : 2d8fb2bd99153d9a35725ea4cf28a50189b5ee2904c1e66fe95ea0b94462890f , size : 1.5M , build_date : Fri, 05 Jun 2020 21:27:43 UTC    
linux-aws-devel-4.9.224-3.ph2.x86_64.rpm , sha256 : 33a2032a10209620cbc7a14aca2e6f61df7a6ac42cacc033df201fed92cebe43 , size : 11M , build_date : Fri, 05 Jun 2020 21:27:43 UTC    
linux-aws-docs-4.9.224-3.ph2.x86_64.rpm , sha256 : 2391c751adeafc5991ebaa258c2b7050188210cabd37b924486ce08a53ef3754 , size : 7.3M , build_date : Fri, 05 Jun 2020 21:27:43 UTC    
vim-extra-8.0.0533-8.ph2.x86_64.rpm , sha256 : 86343066362fb34854fe641a61cd2c1666aacdb2cd13358de72f6bd751bf920c , size : 9.0M , build_date : Fri, 05 Jun 2020 20:53:27 UTC    
vim-8.0.0533-8.ph2.x86_64.rpm , sha256 : 4b1e141e4c14f37504850134546f51259df439944e572511ebe1196415fdceab , size : 1.2M , build_date : Fri, 05 Jun 2020 20:53:27 UTC    
erlang-19.3-4.ph2.x86_64.rpm , sha256 : 8d270d8d19410030c724717d8e63c4224ccf47d50911c08f4f66d2cbbab53604 , size : 46M , build_date : Fri, 05 Jun 2020 21:16:52 UTC    
linux-secure-docs-4.9.224-3.ph2.x86_64.rpm , sha256 : 66632241d5a4eaf3a1dcaf2488145f7d743499e2e6d1fdb42849b8eb6d82ac30 , size : 7.3M , build_date : Fri, 05 Jun 2020 21:23:48 UTC    
linux-secure-4.9.224-3.ph2.x86_64.rpm , sha256 : 945db76e44617babe7aaba5e659b7b6c8dcaed401eaca8f76b10b34e85c7b28c , size : 22M , build_date : Fri, 05 Jun 2020 22:23:59 UTC    
linux-secure-devel-4.9.224-3.ph2.x86_64.rpm , sha256 : b464aa119991a71d2c44ef3a26b01bbb0cfe8df22ffc41b3602f1137a12aa338 , size : 11M , build_date : Fri, 05 Jun 2020 21:23:48 UTC    
linux-secure-lkcm-4.9.224-3.ph2.x86_64.rpm , sha256 : 7109767c8d2faa827cf8503b3dc1964f3b7fdccd0bd8767063cae97ecb6a7134 , size : 27K , build_date : Fri, 05 Jun 2020 21:23:48 UTC    

