# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-3.0-0026    
Type : Security   
Severity : {'Moderate', 'Important', 'Low', 'Critical'}    
Issued on : 2019-08-21   
Affected Versions : Photon OS 3.0    
   
## Details   
An update of {'libssh2', 'postgresql', 'mysql', 'zeromq', 'u-boot', 'linux-secure', 'linux', 'binutils', 'expat', 'linux-esx', 'haproxy', 'linux-aws'} packages of Photon OS has been released.  
This kernel update fixes vulnerability CVE-2019-1125 which is commonly known as SWAPGS vulnerability.      
   
## Affected Packages:    
### Critical    
u-boot - ['[CVE-2019-13103](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-13103)']    
linux-secure - ['[CVE-2019-10126](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-10126)']    
linux - ['[CVE-2019-10126](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-10126)']    
linux-aws - ['[CVE-2019-10126](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-10126)']    
### Important    
libssh2 - ['[CVE-2019-13115](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-13115)']    
postgresql - ['[CVE-2019-10208](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-10208)']    
mysql - ['[CVE-2019-2822](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-2822)', '[CVE-2019-2800](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-2800)']    
zeromq - ['[CVE-2019-6250](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-6250)']    
linux-secure - ['[CVE-2019-15090](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15090)', '[CVE-2019-3846](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-3846)', '[CVE-2019-13272](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-13272)', '[CVE-2019-15807](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15807)', '[CVE-2019-15925](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15925)']    
linux - ['[CVE-2019-15090](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15090)', '[CVE-2019-3846](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-3846)', '[CVE-2019-13272](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-13272)', '[CVE-2019-15807](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15807)', '[CVE-2019-15925](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15925)']    
expat - ['[CVE-2018-20843](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-20843)']    
linux-esx - ['[CVE-2019-15925](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15925)', '[CVE-2019-15090](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15090)', '[CVE-2019-15807](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15807)', '[CVE-2019-13272](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-13272)']    
haproxy - ['[CVE-2019-14241](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-14241)']    
linux-aws - ['[CVE-2019-15090](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15090)', '[CVE-2019-3846](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-3846)', '[CVE-2019-13272](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-13272)', '[CVE-2019-15807](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15807)', '[CVE-2019-15925](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15925)']    
### Moderate    
mysql - ['[CVE-2019-2879](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-2879)', '[CVE-2019-2808](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-2808)', '[CVE-2019-2741](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-2741)', '[CVE-2019-2802](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-2802)', '[CVE-2019-2805](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-2805)', '[CVE-2019-2810](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-2810)', '[CVE-2019-2830](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-2830)', '[CVE-2019-2795](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-2795)', '[CVE-2019-2826](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-2826)', '[CVE-2019-2798](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-2798)', '[CVE-2019-2812](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-2812)', '[CVE-2019-2803](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-2803)', '[CVE-2019-2801](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-2801)', '[CVE-2019-2737](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-2737)', '[CVE-2019-2815](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-2815)', '[CVE-2019-2796](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-2796)', '[CVE-2019-2797](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-2797)', '[CVE-2019-2739](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-2739)', '[CVE-2019-2811](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-2811)', '[CVE-2019-2819](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-2819)', '[CVE-2019-2740](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-2740)', '[CVE-2019-2834](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-2834)']   
linux-secure - ['[CVE-2019-15215](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15215)', '[CVE-2019-14284](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-14284)', '[CVE-2019-15213](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15213)', '[CVE-2019-15220](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15220)', '[CVE-2019-17351](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-17351)', '[CVE-2019-10638](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-10638)', '[CVE-2019-14283](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-14283)', '[CVE-2019-3900](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-3900)', '[CVE-2019-15211](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15211)']   
linux - ['[CVE-2019-15215](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15215)', '[CVE-2019-14284](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-14284)', '[CVE-2019-15213](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15213)', '[CVE-2019-15220](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15220)', '[CVE-2019-17351](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-17351)', '[CVE-2019-10638](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-10638)', '[CVE-2019-14283](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-14283)', '[CVE-2019-3900](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-3900)', '[CVE-2019-15211](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15211)']   
binutils - ['[CVE-2019-14250](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-14250)', '[CVE-2019-12972](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-12972)', '[CVE-2019-14444](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-14444)']   
linux-esx - ['[CVE-2019-15215](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15215)', '[CVE-2019-14284](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-14284)', '[CVE-2019-15213](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15213)', '[CVE-2019-15220](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15220)', '[CVE-2019-17351](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-17351)', '[CVE-2019-10638](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-10638)', '[CVE-2019-14283](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-14283)', '[CVE-2019-3900](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-3900)', '[CVE-2019-15211](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15211)']   
linux-aws - ['[CVE-2019-15215](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15215)', '[CVE-2019-14284](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-14284)', '[CVE-2019-15213](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15213)', '[CVE-2019-15220](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15220)', '[CVE-2019-17351](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-17351)', '[CVE-2019-10638](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-10638)', '[CVE-2019-14283](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-14283)', '[CVE-2019-3900](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-3900)', '[CVE-2019-15211](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15211)']   
### Low   
mysql - ['[CVE-2019-2738](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-2738)', '[CVE-2019-2814](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-2814)', '[CVE-2019-2789](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-2789)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux-secure', 'linux', 'linux-esx', 'linux-aws'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
libssh2-debuginfo-1.9.0-1.ph3.x86_64.rpm , sha256 : 087e544d4780da57cb8c80f49ddaa77ed33a876fc380900b7dffdb57d64f2483 , size : 506K , build_date : Tue, 20 Aug 2019 19:48:43 UTC    
libssh2-devel-1.9.0-1.ph3.x86_64.rpm , sha256 : 0385dc367f83a92b72f8f971d572a3f8364873d671773a8b20c8c1904202d392 , size : 138K , build_date : Tue, 20 Aug 2019 19:48:43 UTC    
libssh2-1.9.0-1.ph3.x86_64.rpm , sha256 : 377d5b1f60ff94ce930d6079b1650db9c33f9369b76195f30a825db8efdb56e2 , size : 110K , build_date : Tue, 20 Aug 2019 19:48:43 UTC    
libssh2-debuginfo-1.9.0-1.ph3.x86_64.rpm , sha256 : 087e544d4780da57cb8c80f49ddaa77ed33a876fc380900b7dffdb57d64f2483 , size : 506K , build_date : Tue, 20 Aug 2019 19:48:43 UTC    
libssh2-devel-1.9.0-1.ph3.x86_64.rpm , sha256 : 0385dc367f83a92b72f8f971d572a3f8364873d671773a8b20c8c1904202d392 , size : 138K , build_date : Tue, 20 Aug 2019 19:48:43 UTC    
libssh2-1.9.0-1.ph3.x86_64.rpm , sha256 : 377d5b1f60ff94ce930d6079b1650db9c33f9369b76195f30a825db8efdb56e2 , size : 110K , build_date : Tue, 20 Aug 2019 19:48:43 UTC    
postgresql-debuginfo-10.10-1.ph3.x86_64.rpm , sha256 : ac166747910dc8c4c179dedae896c46e68762d587b2b3ae1bad1a3acc11c3946 , size : 29M , build_date : Tue, 20 Aug 2019 20:05:00 UTC    
postgresql-devel-10.10-1.ph3.x86_64.rpm , sha256 : db383e04a2ebd7cba51f570f6695c0ef57e6f45dc0bb634404732a8bc74e694e , size : 1.5M , build_date : Tue, 20 Aug 2019 20:05:00 UTC    
postgresql-libs-10.10-1.ph3.x86_64.rpm , sha256 : 74f8bfb3fb72b379e20853e4c0d2c80522393511e88af702e59193f871943630 , size : 1.1M , build_date : Tue, 20 Aug 2019 20:05:00 UTC    
postgresql-10.10-1.ph3.x86_64.rpm , sha256 : 8f5a4121a1976a18315dc84ed035c4d36c4da09d09c0b8a050caa09951cf758a , size : 5.2M , build_date : Tue, 20 Aug 2019 20:05:00 UTC    
postgresql-debuginfo-10.10-1.ph3.x86_64.rpm , sha256 : ac166747910dc8c4c179dedae896c46e68762d587b2b3ae1bad1a3acc11c3946 , size : 29M , build_date : Tue, 20 Aug 2019 20:05:00 UTC    
postgresql-devel-10.10-1.ph3.x86_64.rpm , sha256 : db383e04a2ebd7cba51f570f6695c0ef57e6f45dc0bb634404732a8bc74e694e , size : 1.5M , build_date : Tue, 20 Aug 2019 20:05:00 UTC    
postgresql-libs-10.10-1.ph3.x86_64.rpm , sha256 : 74f8bfb3fb72b379e20853e4c0d2c80522393511e88af702e59193f871943630 , size : 1.1M , build_date : Tue, 20 Aug 2019 20:05:00 UTC    
postgresql-10.10-1.ph3.x86_64.rpm , sha256 : 8f5a4121a1976a18315dc84ed035c4d36c4da09d09c0b8a050caa09951cf758a , size : 5.2M , build_date : Tue, 20 Aug 2019 20:05:00 UTC    
mysql-debuginfo-8.0.17-1.ph3.x86_64.rpm , sha256 : c04c72c89f1796f43c3b43e3a20949f62652080b04458c15e2f57a40da45aa21 , size : 3.0M , build_date : Tue, 20 Aug 2019 20:22:27 UTC    
mysql-8.0.17-1.ph3.x86_64.rpm , sha256 : b7a1e9450032495bbc1c46979f38bced2922ccd3eeaae4cd734f6f84d5f13068 , size : 57M , build_date : Tue, 20 Aug 2019 20:22:27 UTC    
mysql-devel-8.0.17-1.ph3.x86_64.rpm , sha256 : 52da2cc551ec67d3806c46a3c508f8359d73dcb8c866a83fbee5b57e12a9890b , size : 2.7M , build_date : Tue, 20 Aug 2019 20:22:27 UTC    
mysql-debuginfo-8.0.17-1.ph3.x86_64.rpm , sha256 : c04c72c89f1796f43c3b43e3a20949f62652080b04458c15e2f57a40da45aa21 , size : 3.0M , build_date : Tue, 20 Aug 2019 20:22:27 UTC    
mysql-8.0.17-1.ph3.x86_64.rpm , sha256 : b7a1e9450032495bbc1c46979f38bced2922ccd3eeaae4cd734f6f84d5f13068 , size : 57M , build_date : Tue, 20 Aug 2019 20:22:27 UTC    
mysql-devel-8.0.17-1.ph3.x86_64.rpm , sha256 : 52da2cc551ec67d3806c46a3c508f8359d73dcb8c866a83fbee5b57e12a9890b , size : 2.7M , build_date : Tue, 20 Aug 2019 20:22:27 UTC    
zeromq-4.2.3-3.ph3.x86_64.rpm , sha256 : b0e0b9da4cdc1498697e9ccc5708d4d9ad2c62f47bc9b475d50b768ac0a81b1b , size : 305K , build_date : Tue, 20 Aug 2019 19:48:35 UTC    
zeromq-debuginfo-4.2.3-3.ph3.x86_64.rpm , sha256 : 941c76777a515127a987188e069f97a1b705fdef18ee0b3ab1cae475d6586484 , size : 3.3M , build_date : Tue, 20 Aug 2019 19:48:35 UTC    
zeromq-devel-4.2.3-3.ph3.x86_64.rpm , sha256 : dc9148bbb5d83d13d52d12d16f0f5290a1f3eddde62e203b9c0bb227c7b25e4f , size : 144K , build_date : Tue, 20 Aug 2019 19:48:35 UTC    
zeromq-4.2.3-3.ph3.x86_64.rpm , sha256 : b0e0b9da4cdc1498697e9ccc5708d4d9ad2c62f47bc9b475d50b768ac0a81b1b , size : 305K , build_date : Tue, 20 Aug 2019 19:48:35 UTC    
zeromq-debuginfo-4.2.3-3.ph3.x86_64.rpm , sha256 : 941c76777a515127a987188e069f97a1b705fdef18ee0b3ab1cae475d6586484 , size : 3.3M , build_date : Tue, 20 Aug 2019 19:48:35 UTC    
zeromq-devel-4.2.3-3.ph3.x86_64.rpm , sha256 : dc9148bbb5d83d13d52d12d16f0f5290a1f3eddde62e203b9c0bb227c7b25e4f , size : 144K , build_date : Tue, 20 Aug 2019 19:48:35 UTC    
linux-secure-devel-4.19.65-1.ph3.x86_64.rpm , sha256 : 868c8e73ac47d401caaf1aaf0fe8e3d8ca8dee9c22bdd20c9d7ab904003b0a4c , size : 13M , build_date : Tue, 20 Aug 2019 20:19:49 UTC    
linux-secure-debuginfo-4.19.65-1.ph3.x86_64.rpm , sha256 : a83f99e6f73f00bb27ce64508757f008e6fbf63f833d0f8979470d0bc1e86166 , size : 204M , build_date : Tue, 20 Aug 2019 20:19:49 UTC    
linux-secure-lkcm-4.19.65-1.ph3.x86_64.rpm , sha256 : d1517960c720bd84b89d5c75c1c5c786311ed278d07acccb83836a6f9a9861c7 , size : 24K , build_date : Tue, 20 Aug 2019 20:19:49 UTC    
linux-secure-docs-4.19.65-1.ph3.x86_64.rpm , sha256 : 86bf82bbabbf1c3b0833dba980873019c264622834d92ab025381f3c6fdbad7b , size : 8.2M , build_date : Tue, 20 Aug 2019 20:19:49 UTC    
linux-secure-4.19.65-1.ph3.x86_64.rpm , sha256 : b73776e760b9108a371aa0eb7df545ef8052d02fec42d9dff8c6134b4110eaa0 , size : 23M , build_date : Tue, 20 Aug 2019 22:23:44 UTC    
linux-secure-devel-4.19.65-1.ph3.x86_64.rpm , sha256 : 868c8e73ac47d401caaf1aaf0fe8e3d8ca8dee9c22bdd20c9d7ab904003b0a4c , size : 13M , build_date : Tue, 20 Aug 2019 20:19:49 UTC    
linux-secure-debuginfo-4.19.65-1.ph3.x86_64.rpm , sha256 : a83f99e6f73f00bb27ce64508757f008e6fbf63f833d0f8979470d0bc1e86166 , size : 204M , build_date : Tue, 20 Aug 2019 20:19:49 UTC    
linux-secure-lkcm-4.19.65-1.ph3.x86_64.rpm , sha256 : d1517960c720bd84b89d5c75c1c5c786311ed278d07acccb83836a6f9a9861c7 , size : 24K , build_date : Tue, 20 Aug 2019 20:19:49 UTC    
linux-secure-docs-4.19.65-1.ph3.x86_64.rpm , sha256 : 86bf82bbabbf1c3b0833dba980873019c264622834d92ab025381f3c6fdbad7b , size : 8.2M , build_date : Tue, 20 Aug 2019 20:19:49 UTC    
linux-secure-4.19.65-1.ph3.x86_64.rpm , sha256 : b73776e760b9108a371aa0eb7df545ef8052d02fec42d9dff8c6134b4110eaa0 , size : 23M , build_date : Tue, 20 Aug 2019 22:23:44 UTC    
linux-api-headers-4.19.65-1.ph3.noarch.rpm , sha256 : 692141c141ddf1fd516a204ddc9b06eeb93addba5afa6c96e0d3014b6803efe6 , size : 1.4M , build_date : Tue, 20 Aug 2019 19:38:19 UTC    
linux-aws-sound-4.19.65-1.ph3.x86_64.rpm , sha256 : 5ea52c88b62a1b25589eb64dc456b94a797a051899a9be70129d84329b62c0e2 , size : 237K , build_date : Tue, 20 Aug 2019 20:21:09 UTC    
linux-esx-debuginfo-4.19.65-2.ph3.x86_64.rpm , sha256 : 47cceaca0e01c38f2b8494f3f14bb7165e9f9d62eeb605454df6f83c609965cf , size : 245M , build_date : Tue, 20 Aug 2019 20:15:24 UTC    
linux-secure-devel-4.19.65-1.ph3.x86_64.rpm , sha256 : 868c8e73ac47d401caaf1aaf0fe8e3d8ca8dee9c22bdd20c9d7ab904003b0a4c , size : 13M , build_date : Tue, 20 Aug 2019 20:19:49 UTC    
linux-aws-oprofile-4.19.65-1.ph3.x86_64.rpm , sha256 : 5d2af53e52fc4df4d62d83207cbd7d30654362a43c8dc9fcff6040f8f9e988c8 , size : 30K , build_date : Tue, 20 Aug 2019 20:21:09 UTC    
linux-esx-devel-4.19.65-2.ph3.x86_64.rpm , sha256 : c6ed554f16f3f4fbe047c5a8c22e01dd1063d880a28fd9fc83623bad962e12fa , size : 12M , build_date : Tue, 20 Aug 2019 20:15:24 UTC    
linux-aws-devel-4.19.65-1.ph3.x86_64.rpm , sha256 : fc2d289c7a8532bf8287f9539e9163f1054fdf528ddc9dca8c7414f8110c89c8 , size : 16M , build_date : Tue, 20 Aug 2019 20:21:09 UTC    
linux-aws-debuginfo-4.19.65-1.ph3.x86_64.rpm , sha256 : af345ead6445945c46786e3ade90cf6997cb699597428c4402964575cc83e026 , size : 467M , build_date : Tue, 20 Aug 2019 20:21:09 UTC    
linux-aws-docs-4.19.65-1.ph3.x86_64.rpm , sha256 : d217d34a64c67b852af9f600251e7b49933efdf0bf9dd9b801bbf2ef50578376 , size : 8.2M , build_date : Tue, 20 Aug 2019 20:21:09 UTC    
linux-drivers-sound-4.19.65-2.ph3.x86_64.rpm , sha256 : dc7c1d5421bb2f7be7c77dee284fc1787ce26df3ae60e7ba904e9398a929aa00 , size : 529K , build_date : Tue, 20 Aug 2019 20:24:00 UTC    
linux-secure-debuginfo-4.19.65-1.ph3.x86_64.rpm , sha256 : a83f99e6f73f00bb27ce64508757f008e6fbf63f833d0f8979470d0bc1e86166 , size : 204M , build_date : Tue, 20 Aug 2019 20:19:49 UTC    
linux-devel-4.19.65-2.ph3.x86_64.rpm , sha256 : 74a384a2429ee7e4f2496cc92543ed6dddc16b25cba1373ca998ee453eca37c5 , size : 17M , build_date : Tue, 20 Aug 2019 20:24:00 UTC    
linux-oprofile-4.19.65-2.ph3.x86_64.rpm , sha256 : c684f5ea7d6f9cbdfafed0b2658960fd2c3f356477f6e94c931f72377e71a776 , size : 44K , build_date : Tue, 20 Aug 2019 20:24:00 UTC    
linux-secure-lkcm-4.19.65-1.ph3.x86_64.rpm , sha256 : d1517960c720bd84b89d5c75c1c5c786311ed278d07acccb83836a6f9a9861c7 , size : 24K , build_date : Tue, 20 Aug 2019 20:19:49 UTC    
linux-aws-4.19.65-1.ph3.x86_64.rpm , sha256 : f86928a52bc09453cb926ce8bb536cfe6e65e9b5a09003ea1303c621a0045e3d , size : 17M , build_date : Tue, 20 Aug 2019 20:21:09 UTC    
linux-debuginfo-4.19.65-2.ph3.x86_64.rpm , sha256 : 19865af6e0a295e1482ddc398b2e05ea99e248c7048180ac2f29f1e74c7b0d66 , size : 554M , build_date : Tue, 20 Aug 2019 20:24:00 UTC    
linux-tools-4.19.65-2.ph3.x86_64.rpm , sha256 : 0af41870eb0c44b5c16b5489644eeb955750100affde0fafd71db2e977f78a01 , size : 9.6M , build_date : Tue, 20 Aug 2019 20:24:00 UTC    
linux-secure-docs-4.19.65-1.ph3.x86_64.rpm , sha256 : 86bf82bbabbf1c3b0833dba980873019c264622834d92ab025381f3c6fdbad7b , size : 8.2M , build_date : Tue, 20 Aug 2019 20:19:49 UTC    
linux-aws-drivers-gpu-4.19.65-1.ph3.x86_64.rpm , sha256 : 0ed4d63157354d10332be0c71ebe1357eed542518711f2c86753e34623fef9da , size : 1.5M , build_date : Tue, 20 Aug 2019 20:21:09 UTC    
linux-drivers-gpu-4.19.65-2.ph3.x86_64.rpm , sha256 : 742d301954941ff3aba902b768f8551c82ec25c330252f3968afcfa2fd51b52a , size : 1.5M , build_date : Tue, 20 Aug 2019 20:24:00 UTC    
linux-esx-4.19.65-2.ph3.x86_64.rpm , sha256 : 99d719f1e80d2085e2ceaaa685ffabdc809883ce1d386e9a310adeb03f47e7f8 , size : 9.6M , build_date : Tue, 20 Aug 2019 22:23:35 UTC    
linux-esx-docs-4.19.65-2.ph3.x86_64.rpm , sha256 : b50a55222b6a3a3281d4414d5713a4bf1f18ff9af7a87a6c97907454edfd7814 , size : 8.2M , build_date : Tue, 20 Aug 2019 20:15:24 UTC    
linux-docs-4.19.65-2.ph3.x86_64.rpm , sha256 : 15e907dd19624c5b285c6db5124801fda72b1aafb5a40335079b76722490adcb , size : 8.2M , build_date : Tue, 20 Aug 2019 20:24:00 UTC    
linux-secure-4.19.65-1.ph3.x86_64.rpm , sha256 : b73776e760b9108a371aa0eb7df545ef8052d02fec42d9dff8c6134b4110eaa0 , size : 23M , build_date : Tue, 20 Aug 2019 22:23:44 UTC    
linux-4.19.65-2.ph3.x86_64.rpm , sha256 : 75049799a83006872ed6caaf066c85529b5dc5daf2cd932edab7504e1e0cbd3f , size : 21M , build_date : Tue, 20 Aug 2019 22:23:25 UTC    
linux-api-headers-4.19.65-1.ph3.noarch.rpm , sha256 : 692141c141ddf1fd516a204ddc9b06eeb93addba5afa6c96e0d3014b6803efe6 , size : 1.4M , build_date : Tue, 20 Aug 2019 19:38:19 UTC    
linux-aws-sound-4.19.65-1.ph3.x86_64.rpm , sha256 : 5ea52c88b62a1b25589eb64dc456b94a797a051899a9be70129d84329b62c0e2 , size : 237K , build_date : Tue, 20 Aug 2019 20:21:09 UTC    
linux-esx-debuginfo-4.19.65-2.ph3.x86_64.rpm , sha256 : 47cceaca0e01c38f2b8494f3f14bb7165e9f9d62eeb605454df6f83c609965cf , size : 245M , build_date : Tue, 20 Aug 2019 20:15:24 UTC    
linux-secure-devel-4.19.65-1.ph3.x86_64.rpm , sha256 : 868c8e73ac47d401caaf1aaf0fe8e3d8ca8dee9c22bdd20c9d7ab904003b0a4c , size : 13M , build_date : Tue, 20 Aug 2019 20:19:49 UTC    
linux-aws-oprofile-4.19.65-1.ph3.x86_64.rpm , sha256 : 5d2af53e52fc4df4d62d83207cbd7d30654362a43c8dc9fcff6040f8f9e988c8 , size : 30K , build_date : Tue, 20 Aug 2019 20:21:09 UTC    
linux-esx-devel-4.19.65-2.ph3.x86_64.rpm , sha256 : c6ed554f16f3f4fbe047c5a8c22e01dd1063d880a28fd9fc83623bad962e12fa , size : 12M , build_date : Tue, 20 Aug 2019 20:15:24 UTC    
linux-aws-devel-4.19.65-1.ph3.x86_64.rpm , sha256 : fc2d289c7a8532bf8287f9539e9163f1054fdf528ddc9dca8c7414f8110c89c8 , size : 16M , build_date : Tue, 20 Aug 2019 20:21:09 UTC    
linux-aws-debuginfo-4.19.65-1.ph3.x86_64.rpm , sha256 : af345ead6445945c46786e3ade90cf6997cb699597428c4402964575cc83e026 , size : 467M , build_date : Tue, 20 Aug 2019 20:21:09 UTC    
linux-aws-docs-4.19.65-1.ph3.x86_64.rpm , sha256 : d217d34a64c67b852af9f600251e7b49933efdf0bf9dd9b801bbf2ef50578376 , size : 8.2M , build_date : Tue, 20 Aug 2019 20:21:09 UTC    
linux-drivers-sound-4.19.65-2.ph3.x86_64.rpm , sha256 : dc7c1d5421bb2f7be7c77dee284fc1787ce26df3ae60e7ba904e9398a929aa00 , size : 529K , build_date : Tue, 20 Aug 2019 20:24:00 UTC    
linux-secure-debuginfo-4.19.65-1.ph3.x86_64.rpm , sha256 : a83f99e6f73f00bb27ce64508757f008e6fbf63f833d0f8979470d0bc1e86166 , size : 204M , build_date : Tue, 20 Aug 2019 20:19:49 UTC    
linux-devel-4.19.65-2.ph3.x86_64.rpm , sha256 : 74a384a2429ee7e4f2496cc92543ed6dddc16b25cba1373ca998ee453eca37c5 , size : 17M , build_date : Tue, 20 Aug 2019 20:24:00 UTC    
linux-oprofile-4.19.65-2.ph3.x86_64.rpm , sha256 : c684f5ea7d6f9cbdfafed0b2658960fd2c3f356477f6e94c931f72377e71a776 , size : 44K , build_date : Tue, 20 Aug 2019 20:24:00 UTC    
linux-secure-lkcm-4.19.65-1.ph3.x86_64.rpm , sha256 : d1517960c720bd84b89d5c75c1c5c786311ed278d07acccb83836a6f9a9861c7 , size : 24K , build_date : Tue, 20 Aug 2019 20:19:49 UTC    
linux-aws-4.19.65-1.ph3.x86_64.rpm , sha256 : f86928a52bc09453cb926ce8bb536cfe6e65e9b5a09003ea1303c621a0045e3d , size : 17M , build_date : Tue, 20 Aug 2019 20:21:09 UTC    
linux-debuginfo-4.19.65-2.ph3.x86_64.rpm , sha256 : 19865af6e0a295e1482ddc398b2e05ea99e248c7048180ac2f29f1e74c7b0d66 , size : 554M , build_date : Tue, 20 Aug 2019 20:24:00 UTC    
linux-tools-4.19.65-2.ph3.x86_64.rpm , sha256 : 0af41870eb0c44b5c16b5489644eeb955750100affde0fafd71db2e977f78a01 , size : 9.6M , build_date : Tue, 20 Aug 2019 20:24:00 UTC    
linux-secure-docs-4.19.65-1.ph3.x86_64.rpm , sha256 : 86bf82bbabbf1c3b0833dba980873019c264622834d92ab025381f3c6fdbad7b , size : 8.2M , build_date : Tue, 20 Aug 2019 20:19:49 UTC    
linux-aws-drivers-gpu-4.19.65-1.ph3.x86_64.rpm , sha256 : 0ed4d63157354d10332be0c71ebe1357eed542518711f2c86753e34623fef9da , size : 1.5M , build_date : Tue, 20 Aug 2019 20:21:09 UTC    
linux-drivers-gpu-4.19.65-2.ph3.x86_64.rpm , sha256 : 742d301954941ff3aba902b768f8551c82ec25c330252f3968afcfa2fd51b52a , size : 1.5M , build_date : Tue, 20 Aug 2019 20:24:00 UTC    
linux-esx-4.19.65-2.ph3.x86_64.rpm , sha256 : 99d719f1e80d2085e2ceaaa685ffabdc809883ce1d386e9a310adeb03f47e7f8 , size : 9.6M , build_date : Tue, 20 Aug 2019 22:23:35 UTC    
linux-esx-docs-4.19.65-2.ph3.x86_64.rpm , sha256 : b50a55222b6a3a3281d4414d5713a4bf1f18ff9af7a87a6c97907454edfd7814 , size : 8.2M , build_date : Tue, 20 Aug 2019 20:15:24 UTC    
linux-docs-4.19.65-2.ph3.x86_64.rpm , sha256 : 15e907dd19624c5b285c6db5124801fda72b1aafb5a40335079b76722490adcb , size : 8.2M , build_date : Tue, 20 Aug 2019 20:24:00 UTC    
linux-secure-4.19.65-1.ph3.x86_64.rpm , sha256 : b73776e760b9108a371aa0eb7df545ef8052d02fec42d9dff8c6134b4110eaa0 , size : 23M , build_date : Tue, 20 Aug 2019 22:23:44 UTC    
linux-4.19.65-2.ph3.x86_64.rpm , sha256 : 75049799a83006872ed6caaf066c85529b5dc5daf2cd932edab7504e1e0cbd3f , size : 21M , build_date : Tue, 20 Aug 2019 22:23:25 UTC    
binutils-2.31.1-6.ph3.x86_64.rpm , sha256 : 31d4ae18dbc85c2cd53063c3cfc3723a16bb9ac4352b3688d4963add1eadead1 , size : 8.4M , build_date : Tue, 20 Aug 2019 19:40:26 UTC    
binutils-debuginfo-2.31.1-6.ph3.x86_64.rpm , sha256 : 548ca5b579dc7f4a63ce2986e3b29b74d58035fc37413f3eb98771ef20c1b329 , size : 52M , build_date : Tue, 20 Aug 2019 19:40:26 UTC    
binutils-devel-2.31.1-6.ph3.x86_64.rpm , sha256 : 93abe2e09d150195bd33eac2577a3903e931e6aeb972ab6dda526c35036496a4 , size : 954K , build_date : Tue, 20 Aug 2019 19:40:26 UTC    
binutils-2.31.1-6.ph3.x86_64.rpm , sha256 : 31d4ae18dbc85c2cd53063c3cfc3723a16bb9ac4352b3688d4963add1eadead1 , size : 8.4M , build_date : Tue, 20 Aug 2019 19:40:26 UTC    
binutils-debuginfo-2.31.1-6.ph3.x86_64.rpm , sha256 : 548ca5b579dc7f4a63ce2986e3b29b74d58035fc37413f3eb98771ef20c1b329 , size : 52M , build_date : Tue, 20 Aug 2019 19:40:26 UTC    
binutils-devel-2.31.1-6.ph3.x86_64.rpm , sha256 : 93abe2e09d150195bd33eac2577a3903e931e6aeb972ab6dda526c35036496a4 , size : 954K , build_date : Tue, 20 Aug 2019 19:40:26 UTC    
expat-devel-2.2.6-2.ph3.x86_64.rpm , sha256 : d03802073a0c5b614eaff81d9c10d8c5562cb2ea16f9d713bb17265c9f220d9f , size : 22K , build_date : Tue, 20 Aug 2019 19:41:17 UTC    
expat-libs-2.2.6-2.ph3.x86_64.rpm , sha256 : a414f9bbef081001021bc490d0e234c8e301e1e7b9e09bef042cb29c0fa46ffd , size : 81K , build_date : Tue, 20 Aug 2019 19:41:17 UTC    
expat-2.2.6-2.ph3.x86_64.rpm , sha256 : abec973ac12bcb1a54c2ab6f822610196da1fed799ce1fe4d52af3a87dd055a1 , size : 36K , build_date : Tue, 20 Aug 2019 19:41:17 UTC    
expat-debuginfo-2.2.6-2.ph3.x86_64.rpm , sha256 : 7939a0233702d0f61c56ecb54335a8101767c7447a0fc9bd906605a3af2ed354 , size : 244K , build_date : Tue, 20 Aug 2019 19:41:17 UTC    
expat-devel-2.2.6-2.ph3.x86_64.rpm , sha256 : d03802073a0c5b614eaff81d9c10d8c5562cb2ea16f9d713bb17265c9f220d9f , size : 22K , build_date : Tue, 20 Aug 2019 19:41:17 UTC    
expat-libs-2.2.6-2.ph3.x86_64.rpm , sha256 : a414f9bbef081001021bc490d0e234c8e301e1e7b9e09bef042cb29c0fa46ffd , size : 81K , build_date : Tue, 20 Aug 2019 19:41:17 UTC    
expat-2.2.6-2.ph3.x86_64.rpm , sha256 : abec973ac12bcb1a54c2ab6f822610196da1fed799ce1fe4d52af3a87dd055a1 , size : 36K , build_date : Tue, 20 Aug 2019 19:41:17 UTC    
expat-debuginfo-2.2.6-2.ph3.x86_64.rpm , sha256 : 7939a0233702d0f61c56ecb54335a8101767c7447a0fc9bd906605a3af2ed354 , size : 244K , build_date : Tue, 20 Aug 2019 19:41:17 UTC    
linux-esx-debuginfo-4.19.65-2.ph3.x86_64.rpm , sha256 : 47cceaca0e01c38f2b8494f3f14bb7165e9f9d62eeb605454df6f83c609965cf , size : 245M , build_date : Tue, 20 Aug 2019 20:15:24 UTC    
linux-esx-devel-4.19.65-2.ph3.x86_64.rpm , sha256 : c6ed554f16f3f4fbe047c5a8c22e01dd1063d880a28fd9fc83623bad962e12fa , size : 12M , build_date : Tue, 20 Aug 2019 20:15:24 UTC    
linux-esx-4.19.65-2.ph3.x86_64.rpm , sha256 : 99d719f1e80d2085e2ceaaa685ffabdc809883ce1d386e9a310adeb03f47e7f8 , size : 9.6M , build_date : Tue, 20 Aug 2019 22:23:35 UTC    
linux-esx-docs-4.19.65-2.ph3.x86_64.rpm , sha256 : b50a55222b6a3a3281d4414d5713a4bf1f18ff9af7a87a6c97907454edfd7814 , size : 8.2M , build_date : Tue, 20 Aug 2019 20:15:24 UTC    
linux-esx-debuginfo-4.19.65-2.ph3.x86_64.rpm , sha256 : 47cceaca0e01c38f2b8494f3f14bb7165e9f9d62eeb605454df6f83c609965cf , size : 245M , build_date : Tue, 20 Aug 2019 20:15:24 UTC    
linux-esx-devel-4.19.65-2.ph3.x86_64.rpm , sha256 : c6ed554f16f3f4fbe047c5a8c22e01dd1063d880a28fd9fc83623bad962e12fa , size : 12M , build_date : Tue, 20 Aug 2019 20:15:24 UTC    
linux-esx-4.19.65-2.ph3.x86_64.rpm , sha256 : 99d719f1e80d2085e2ceaaa685ffabdc809883ce1d386e9a310adeb03f47e7f8 , size : 9.6M , build_date : Tue, 20 Aug 2019 22:23:35 UTC    
linux-esx-docs-4.19.65-2.ph3.x86_64.rpm , sha256 : b50a55222b6a3a3281d4414d5713a4bf1f18ff9af7a87a6c97907454edfd7814 , size : 8.2M , build_date : Tue, 20 Aug 2019 20:15:24 UTC    
haproxy-2.0.3-1.ph3.x86_64.rpm , sha256 : d5363dd997e4218a29bd526e64a0db008bcb8e074faa07b65b86cf0b9421086c , size : 836K , build_date : Tue, 20 Aug 2019 20:06:44 UTC    
haproxy-debuginfo-2.0.3-1.ph3.x86_64.rpm , sha256 : d51727394ceff0651b359e09fa94d70f5842401b35da583fb23361f613bea4a3 , size : 5.9M , build_date : Tue, 20 Aug 2019 20:06:44 UTC    
haproxy-doc-2.0.3-1.ph3.x86_64.rpm , sha256 : b5ad772755fa849d3cf739bd64d284484cb0ddd32fb273a9e7f5a1db50ef5564 , size : 397K , build_date : Tue, 20 Aug 2019 20:06:44 UTC    
haproxy-2.0.3-1.ph3.x86_64.rpm , sha256 : d5363dd997e4218a29bd526e64a0db008bcb8e074faa07b65b86cf0b9421086c , size : 836K , build_date : Tue, 20 Aug 2019 20:06:44 UTC    
haproxy-debuginfo-2.0.3-1.ph3.x86_64.rpm , sha256 : d51727394ceff0651b359e09fa94d70f5842401b35da583fb23361f613bea4a3 , size : 5.9M , build_date : Tue, 20 Aug 2019 20:06:44 UTC    
haproxy-doc-2.0.3-1.ph3.x86_64.rpm , sha256 : b5ad772755fa849d3cf739bd64d284484cb0ddd32fb273a9e7f5a1db50ef5564 , size : 397K , build_date : Tue, 20 Aug 2019 20:06:44 UTC    
linux-aws-sound-4.19.65-1.ph3.x86_64.rpm , sha256 : 5ea52c88b62a1b25589eb64dc456b94a797a051899a9be70129d84329b62c0e2 , size : 237K , build_date : Tue, 20 Aug 2019 20:21:09 UTC    
linux-aws-oprofile-4.19.65-1.ph3.x86_64.rpm , sha256 : 5d2af53e52fc4df4d62d83207cbd7d30654362a43c8dc9fcff6040f8f9e988c8 , size : 30K , build_date : Tue, 20 Aug 2019 20:21:09 UTC    
linux-aws-devel-4.19.65-1.ph3.x86_64.rpm , sha256 : fc2d289c7a8532bf8287f9539e9163f1054fdf528ddc9dca8c7414f8110c89c8 , size : 16M , build_date : Tue, 20 Aug 2019 20:21:09 UTC    
linux-aws-debuginfo-4.19.65-1.ph3.x86_64.rpm , sha256 : af345ead6445945c46786e3ade90cf6997cb699597428c4402964575cc83e026 , size : 467M , build_date : Tue, 20 Aug 2019 20:21:09 UTC    
linux-aws-docs-4.19.65-1.ph3.x86_64.rpm , sha256 : d217d34a64c67b852af9f600251e7b49933efdf0bf9dd9b801bbf2ef50578376 , size : 8.2M , build_date : Tue, 20 Aug 2019 20:21:09 UTC    
linux-aws-4.19.65-1.ph3.x86_64.rpm , sha256 : f86928a52bc09453cb926ce8bb536cfe6e65e9b5a09003ea1303c621a0045e3d , size : 17M , build_date : Tue, 20 Aug 2019 20:21:09 UTC    
linux-aws-drivers-gpu-4.19.65-1.ph3.x86_64.rpm , sha256 : 0ed4d63157354d10332be0c71ebe1357eed542518711f2c86753e34623fef9da , size : 1.5M , build_date : Tue, 20 Aug 2019 20:21:09 UTC    
linux-aws-sound-4.19.65-1.ph3.x86_64.rpm , sha256 : 5ea52c88b62a1b25589eb64dc456b94a797a051899a9be70129d84329b62c0e2 , size : 237K , build_date : Tue, 20 Aug 2019 20:21:09 UTC    
linux-aws-oprofile-4.19.65-1.ph3.x86_64.rpm , sha256 : 5d2af53e52fc4df4d62d83207cbd7d30654362a43c8dc9fcff6040f8f9e988c8 , size : 30K , build_date : Tue, 20 Aug 2019 20:21:09 UTC    
linux-aws-devel-4.19.65-1.ph3.x86_64.rpm , sha256 : fc2d289c7a8532bf8287f9539e9163f1054fdf528ddc9dca8c7414f8110c89c8 , size : 16M , build_date : Tue, 20 Aug 2019 20:21:09 UTC    
linux-aws-debuginfo-4.19.65-1.ph3.x86_64.rpm , sha256 : af345ead6445945c46786e3ade90cf6997cb699597428c4402964575cc83e026 , size : 467M , build_date : Tue, 20 Aug 2019 20:21:09 UTC    
linux-aws-docs-4.19.65-1.ph3.x86_64.rpm , sha256 : d217d34a64c67b852af9f600251e7b49933efdf0bf9dd9b801bbf2ef50578376 , size : 8.2M , build_date : Tue, 20 Aug 2019 20:21:09 UTC    
linux-aws-4.19.65-1.ph3.x86_64.rpm , sha256 : f86928a52bc09453cb926ce8bb536cfe6e65e9b5a09003ea1303c621a0045e3d , size : 17M , build_date : Tue, 20 Aug 2019 20:21:09 UTC    
linux-aws-drivers-gpu-4.19.65-1.ph3.x86_64.rpm , sha256 : 0ed4d63157354d10332be0c71ebe1357eed542518711f2c86753e34623fef9da , size : 1.5M , build_date : Tue, 20 Aug 2019 20:21:09 UTC    
