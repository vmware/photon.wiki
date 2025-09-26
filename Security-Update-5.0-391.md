



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-5.0-0391
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2024-11-05
  
Affected Release: 5.0

## Details
  
Updates of ['linux-esx', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-esx - ['[CVE-2024-41014](https://nvd.nist.gov/vuln/detail/CVE-2024-41014)']
  
linux - ['[CVE-2024-41014](https://nvd.nist.gov/vuln/detail/CVE-2024-41014)']

### Moderate
  
linux-esx - ['[CVE-2024-41013](https://nvd.nist.gov/vuln/detail/CVE-2024-41013)']
  
linux - ['[CVE-2024-41013](https://nvd.nist.gov/vuln/detail/CVE-2024-41013)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-esx', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-esx-6.1.112-3.ph5.x86_64.rpm | size : 16M , sha256 : 947f971adb41d32d2df67395af6f41ad53b5e7a3d006ddea079b6f69fb9e70ab , build time : Tue, 05 Nov 2024 04:18:09 UTC
  
linux-esx-devel-6.1.112-3.ph5.x86_64.rpm | size : 12M , sha256 : 66991f0816ecea9e471460b8c482dcf07c0861801bee4817b17ba43e6076112d , build time : Tue, 05 Nov 2024 03:01:51 UTC
  
linux-esx-docs-6.1.112-3.ph5.x86_64.rpm | size : 9.3M , sha256 : f68b500fa5222037f0ead9da02f2ddd5f2e5b81bdf6ca83acae44be7a4e8ba0d , build time : Tue, 05 Nov 2024 03:01:51 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-4.0601112003.ph5.x86_64.rpm | size : 228K , sha256 : 1d21b1adc2128505b6aa30c94ccfd953994d83dd3026562e5e22e3a50f8b8821 , build time : Tue, 05 Nov 2024 03:33:06 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-4.0601112003.ph5.x86_64.rpm | size : 12K , sha256 : 36a245d0e90dd1f45169c6f08290f6de6a4c5c724746795e9f6ab335d40ff4dd , build time : Tue, 05 Nov 2024 03:33:06 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-4.0601112003.ph5.x86_64.rpm | size : 96K , sha256 : 2ec6b8dcdb2cf1a70aa1c0a442befa3b1d848ba124279c9973b8d444f76d2e06 , build time : Tue, 05 Nov 2024 03:33:06 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-4.0601112003.ph5.x86_64.rpm | size : 12K , sha256 : d032fcfc6cf64d02741f683162fa307ff6812f78a3362f590d678882d86e61fc , build time : Tue, 05 Nov 2024 03:33:06 UTC
  
linux-esx-drivers-intel-ice-1.13.7-4.0601112003.ph5.x86_64.rpm | size : 452K , sha256 : f73f5dd1cb453b0a7ba89cdfe582adf70010d8701e5a526da91f864e739fdc5c , build time : Tue, 05 Nov 2024 03:33:06 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-4.0601112003.ph5.x86_64.rpm | size : 12K , sha256 : 54fdf30c8eb37fe5070042c6190657a62f9d7cede4aac9ca36e90e802d915ee9 , build time : Tue, 05 Nov 2024 03:33:06 UTC
  
linux-6.1.112-2.ph5.x86_64.rpm | size : 47M , sha256 : 7a044202ff938d735d3be2ffe4f5f7f7d3d515fa6d008323a2bb6433be8b5d5d , build time : Tue, 05 Nov 2024 04:18:44 UTC
  
linux-devel-6.1.112-2.ph5.x86_64.rpm | size : 13M , sha256 : 915e36f05384784e3c7bce5f6dfb4869285cce5c06aa0e770321238b6edef9b5 , build time : Tue, 05 Nov 2024 03:01:57 UTC
  
linux-docs-6.1.112-2.ph5.x86_64.rpm | size : 9.3M , sha256 : 92623ce7b71e3e8684a8d4826b1076484f5f7b021767e3732b132f151eb86852 , build time : Tue, 05 Nov 2024 03:01:57 UTC
  
linux-drivers-gpu-6.1.112-2.ph5.x86_64.rpm | size : 6.0M , sha256 : db953a60277457297d8ee17727f94ae6a8a03afee3358363734628bbd7acd0b8 , build time : Tue, 05 Nov 2024 03:01:57 UTC
  
linux-drivers-intel-i40e-2.22.18-4.0601112002.ph5.x86_64.rpm | size : 264K , sha256 : 7c498ae9e55727a639def6a38729315888e5f95e77877fb35c4d2c02d3e8009f , build time : Tue, 05 Nov 2024 04:04:14 UTC
  
linux-drivers-intel-i40e-docs-2.22.18-4.0601112002.ph5.x86_64.rpm | size : 12K , sha256 : cae89cbda2882689aea4394be3a055ad2081204fc3f2cae45bad937c1dadf21b , build time : Tue, 05 Nov 2024 04:04:14 UTC
  
linux-drivers-intel-iavf-4.9.5-4.0601112002.ph5.x86_64.rpm | size : 108K , sha256 : 165fb691b230c2a196202dca0a2c4740706732ebc996071bb58e923a385dbb48 , build time : Tue, 05 Nov 2024 04:04:14 UTC
  
linux-drivers-intel-iavf-docs-4.9.5-4.0601112002.ph5.x86_64.rpm | size : 12K , sha256 : 0ee086905c9e4053068d98e00a95e24ed8239feae915fdddfbcae9d33a00c247 , build time : Tue, 05 Nov 2024 04:04:14 UTC
  
linux-drivers-intel-ice-1.13.7-4.0601112002.ph5.x86_64.rpm | size : 528K , sha256 : 8b0bb193f770ad81a161bbcf59273252c03b9691a940d0fd66531591fdeb072b , build time : Tue, 05 Nov 2024 04:04:14 UTC
  
linux-drivers-intel-ice-docs-1.13.7-4.0601112002.ph5.x86_64.rpm | size : 12K , sha256 : f5889b8551762b67f4801ae98c6ee9e0aa568315da586eabde9929b271c9418f , build time : Tue, 05 Nov 2024 04:04:14 UTC
  
linux-drivers-sound-6.1.112-2.ph5.x86_64.rpm | size : 1000K , sha256 : dfe999cf749e5c9b87b63babd1dbe82c022ed10649273ffde1f81f5d6156519d , build time : Tue, 05 Nov 2024 03:01:57 UTC
  
linux-esx-6.1.112-3.ph5.x86_64.rpm | size : 16M , sha256 : 947f971adb41d32d2df67395af6f41ad53b5e7a3d006ddea079b6f69fb9e70ab , build time : Tue, 05 Nov 2024 04:18:09 UTC
  
linux-esx-devel-6.1.112-3.ph5.x86_64.rpm | size : 12M , sha256 : 66991f0816ecea9e471460b8c482dcf07c0861801bee4817b17ba43e6076112d , build time : Tue, 05 Nov 2024 03:01:51 UTC
  
linux-esx-docs-6.1.112-3.ph5.x86_64.rpm | size : 9.3M , sha256 : f68b500fa5222037f0ead9da02f2ddd5f2e5b81bdf6ca83acae44be7a4e8ba0d , build time : Tue, 05 Nov 2024 03:01:51 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-4.0601112003.ph5.x86_64.rpm | size : 228K , sha256 : 1d21b1adc2128505b6aa30c94ccfd953994d83dd3026562e5e22e3a50f8b8821 , build time : Tue, 05 Nov 2024 03:33:06 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-4.0601112003.ph5.x86_64.rpm | size : 12K , sha256 : 36a245d0e90dd1f45169c6f08290f6de6a4c5c724746795e9f6ab335d40ff4dd , build time : Tue, 05 Nov 2024 03:33:06 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-4.0601112003.ph5.x86_64.rpm | size : 96K , sha256 : 2ec6b8dcdb2cf1a70aa1c0a442befa3b1d848ba124279c9973b8d444f76d2e06 , build time : Tue, 05 Nov 2024 03:33:06 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-4.0601112003.ph5.x86_64.rpm | size : 12K , sha256 : d032fcfc6cf64d02741f683162fa307ff6812f78a3362f590d678882d86e61fc , build time : Tue, 05 Nov 2024 03:33:06 UTC
  
linux-esx-drivers-intel-ice-1.13.7-4.0601112003.ph5.x86_64.rpm | size : 452K , sha256 : f73f5dd1cb453b0a7ba89cdfe582adf70010d8701e5a526da91f864e739fdc5c , build time : Tue, 05 Nov 2024 03:33:06 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-4.0601112003.ph5.x86_64.rpm | size : 12K , sha256 : 54fdf30c8eb37fe5070042c6190657a62f9d7cede4aac9ca36e90e802d915ee9 , build time : Tue, 05 Nov 2024 03:33:06 UTC
  
linux-python3-perf-6.1.112-2.ph5.x86_64.rpm | size : 204K , sha256 : 38c6856c94d113289aacb6054c63b726854bb9f4cbfa91c7df896c5ba780923c , build time : Tue, 05 Nov 2024 03:01:57 UTC
  
linux-rt-6.1.112-2.ph5.x86_64.rpm | size : 33M , sha256 : feedaed171eb210e3f41c38c0fef74d26484a85eb624746b1c135123cbc77bf8 , build time : Tue, 05 Nov 2024 04:19:03 UTC
  
linux-rt-devel-6.1.112-2.ph5.x86_64.rpm | size : 12M , sha256 : f564f8df896a0ced46ca839fe8f6aad2e5b3eb5079e4d5d54f80e2ee2095f6f6 , build time : Tue, 05 Nov 2024 03:02:19 UTC
  
linux-rt-docs-6.1.112-2.ph5.x86_64.rpm | size : 9.3M , sha256 : 7d595a8f13b65c343900ce7b95980c00c983d92ed39351504ebe40cd4db43534 , build time : Tue, 05 Nov 2024 03:02:19 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-4.0601112002.ph5.x86_64.rpm | size : 252K , sha256 : 2b6bb1f8012a8a159b363f5c1880d87472c2771eaf675ab402b9984c760c9d35 , build time : Tue, 05 Nov 2024 03:51:55 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-4.0601112002.ph5.x86_64.rpm | size : 252K , sha256 : c3164aa5f7ac6422a7c6d013b1592532ab64b1465d0257c9c4168afbbd19d218 , build time : Tue, 05 Nov 2024 03:51:55 UTC
  
linux-rt-drivers-intel-i40e-2.25.7-2.0601112002.ph5.x86_64.rpm | size : 260K , sha256 : 31cfa628837814a738fd0b7d0b2ce1a873a7b89c768d46ede4cc62577e8203fe , build time : Tue, 05 Nov 2024 03:51:55 UTC
  
linux-rt-drivers-intel-i40e-docs-2.22.18-4.0601112002.ph5.x86_64.rpm | size : 12K , sha256 : 38369ec761c79a9a0f0d81951aef6b3c052abd3e000b1d6473cfe00b74991e55 , build time : Tue, 05 Nov 2024 03:51:55 UTC
  
linux-rt-drivers-intel-i40e-docs-2.23.17-4.0601112002.ph5.x86_64.rpm | size : 12K , sha256 : fd0973785d5019e75f0bf600c4d96da9c641e68ad422e4b0836f93166957eef8 , build time : Tue, 05 Nov 2024 03:51:55 UTC
  
linux-rt-drivers-intel-i40e-docs-2.25.7-2.0601112002.ph5.x86_64.rpm | size : 12K , sha256 : 9f59625baa109b28f77f75e666d54d65563b8b914a48a441db721681e231c9d6 , build time : Tue, 05 Nov 2024 03:51:55 UTC
  
linux-rt-drivers-intel-iavf-4.11.1-2.0601112002.ph5.x86_64.rpm | size : 108K , sha256 : ca657257d4431a3cc4c84eb3aeb00f03188b0b02cccf7d3ab89cff85ebf64c42 , build time : Tue, 05 Nov 2024 03:51:55 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.0601112002.ph5.x86_64.rpm | size : 84K , sha256 : 1cd1c132f027c779a4ba48da61ecfcdae0546c17f9acdf667d9f268eaa9b5cc1 , build time : Tue, 05 Nov 2024 03:51:55 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-4.0601112002.ph5.x86_64.rpm | size : 96K , sha256 : b03bcf4cc2d3d851722b461cdb183d951b09f130bd8475f028bda06906ee77da , build time : Tue, 05 Nov 2024 03:51:55 UTC
  
linux-rt-drivers-intel-iavf-4.9.5-4.0601112002.ph5.x86_64.rpm | size : 104K , sha256 : e90129411e809c754459895aec2068ee4db5650da716fda5c448ae3d4c54627c , build time : Tue, 05 Nov 2024 03:51:55 UTC
  
linux-rt-drivers-intel-iavf-docs-4.11.1-2.0601112002.ph5.x86_64.rpm | size : 12K , sha256 : 534dbc2377111bf6406c987707ba070ec212bff664e1213fca6ef8638df9e737 , build time : Tue, 05 Nov 2024 03:51:55 UTC
  
linux-rt-drivers-intel-iavf-docs-4.5.3-4.0601112002.ph5.x86_64.rpm | size : 12K , sha256 : f70b50b885be610bc77b755f0cb271bf3d5097e3ad3b2fa103d0205312d7a3c7 , build time : Tue, 05 Nov 2024 03:51:55 UTC
  
linux-rt-drivers-intel-iavf-docs-4.8.2-4.0601112002.ph5.x86_64.rpm | size : 12K , sha256 : 6a9c84f702ffdee9ff97dda47f5deaaf934727b85208f11c4d797fa2b48162e7 , build time : Tue, 05 Nov 2024 03:51:55 UTC
  
linux-rt-drivers-intel-iavf-docs-4.9.5-4.0601112002.ph5.x86_64.rpm | size : 12K , sha256 : 6ad60cbc16150a844f7e86ab72309f647cc1fcfefc099d8e4b5238869b8c974c , build time : Tue, 05 Nov 2024 03:51:55 UTC
  
linux-rt-drivers-intel-ice-1.11.14-4.0601112002.ph5.x86_64.rpm | size : 464K , sha256 : fe725b1f3883b2f4229e7176eab5c35e58166b24275ac91e170e4ebdf61319fe , build time : Tue, 05 Nov 2024 03:52:36 UTC
  
linux-rt-drivers-intel-ice-1.12.7-4.0601112002.ph5.x86_64.rpm | size : 480K , sha256 : 6410113ec98e11fc4025f758c20fa0d11ccd2a0d73f7f22159228a7bd998c788 , build time : Tue, 05 Nov 2024 03:52:56 UTC
  
linux-rt-drivers-intel-ice-1.13.7-4.0601112002.ph5.x86_64.rpm | size : 492K , sha256 : 06d141ad1d27ee04ddaa9bba01e06f9813aa137b0db9cfba1c76af63882ec645 , build time : Tue, 05 Nov 2024 03:52:56 UTC
  
linux-rt-drivers-intel-ice-1.14.9-2.0601112002.ph5.x86_64.rpm | size : 500K , sha256 : 0ccbacee5a220be1838f12bb74d1724014a44eb703a8e4930b78956b46c03036 , build time : Tue, 05 Nov 2024 03:52:56 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.0601112002.ph5.x86_64.rpm | size : 420K , sha256 : ca8891e4dfb03604d938349559124ddb3ba7e421c89436aeb6534d6e5b6f844f , build time : Tue, 05 Nov 2024 03:53:07 UTC
  
linux-rt-drivers-intel-ice-docs-1.11.14-4.0601112002.ph5.x86_64.rpm | size : 12K , sha256 : 9383393a4e8ec6aeb8a23005ce36ae699fbe167b7f2a4787022e3b147bc03d51 , build time : Tue, 05 Nov 2024 03:52:36 UTC
  
linux-rt-drivers-intel-ice-docs-1.12.7-4.0601112002.ph5.x86_64.rpm | size : 12K , sha256 : dc944a7292b608567cb6b50513b06e5ac685b7580bc2431ba8dc4abeab085fdf , build time : Tue, 05 Nov 2024 03:52:56 UTC
  
linux-rt-drivers-intel-ice-docs-1.13.7-4.0601112002.ph5.x86_64.rpm | size : 12K , sha256 : 7707f27696119f2af6b42b5c0ba46372a5113bfd1f81324376ce2b686ff8217c , build time : Tue, 05 Nov 2024 03:52:56 UTC
  
linux-rt-drivers-intel-ice-docs-1.14.9-2.0601112002.ph5.x86_64.rpm | size : 48K , sha256 : ce0bc96891353ce4d37829e6cc5dd92005173daceca559645ad77de8d233d2d7 , build time : Tue, 05 Nov 2024 03:52:56 UTC
  
linux-rt-drivers-intel-ice-docs-1.9.11-4.0601112002.ph5.x86_64.rpm | size : 12K , sha256 : cb23b3a9a35d499aeb4d3eda5a94ba4e51df636d986d779318138d9b9f4f3726 , build time : Tue, 05 Nov 2024 03:53:07 UTC
  
linux-rt-stalld-ebpf-plugin-6.1.112-2.ph5.x86_64.rpm | size : 96K , sha256 : e421b83515f4cce03eda4c27a765ea3d6510905d4f5eee25ed76e3b485b71e2d , build time : Tue, 05 Nov 2024 03:02:19 UTC
  
linux-tools-6.1.112-2.ph5.x86_64.rpm | size : 2.2M , sha256 : 68b627ef330fcab7615947b016fcf80ccf9caf8868676b606fe25a560fe9f33e , build time : Tue, 05 Nov 2024 03:01:57 UTC
