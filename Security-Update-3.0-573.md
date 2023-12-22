



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-3.0-0573
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2023-04-28
  
Affected Release: 3.0

## Details
  
Updates of ['linux-secure', 'linux', 'linux-rt', 'linux-aws', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-secure - ['[CVE-2023-1989](https://nvd.nist.gov/vuln/detail/CVE-2023-1989)']
  
linux - ['[CVE-2023-1989](https://nvd.nist.gov/vuln/detail/CVE-2023-1989)']
  
linux-rt - ['[CVE-2023-1989](https://nvd.nist.gov/vuln/detail/CVE-2023-1989)']
  
linux-aws - ['[CVE-2023-1989](https://nvd.nist.gov/vuln/detail/CVE-2023-1989)']
  
linux-esx - ['[CVE-2023-1989](https://nvd.nist.gov/vuln/detail/CVE-2023-1989)']

### Moderate
  
linux - ['[CVE-2023-30772](https://nvd.nist.gov/vuln/detail/CVE-2023-30772)', '[CVE-2023-1990](https://nvd.nist.gov/vuln/detail/CVE-2023-1990)', '[CVE-2023-1855](https://nvd.nist.gov/vuln/detail/CVE-2023-1855)', '[CVE-2023-2194](https://nvd.nist.gov/vuln/detail/CVE-2023-2194)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-secure', 'linux', 'linux-rt', 'linux-aws', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-secure-4.19.280-1.ph3.x86_64.rpm | size : 24M , sha256 : be329a6bdf8a8a96989e7daa856ff79dd6f9a0c2d564476016327f80edcadb80 , build time : Thu, 27 Apr 2023 16:13:53 UTC
  
linux-secure-devel-4.19.280-1.ph3.x86_64.rpm | size : 13M , sha256 : 5f87f735078b9de690e9cca2458fa3bd810d3588b24877aa128931cbefa91787 , build time : Thu, 27 Apr 2023 15:33:39 UTC
  
linux-secure-docs-4.19.280-1.ph3.x86_64.rpm | size : 8.2M , sha256 : a65901f73903e1562314edccb8a3c25b4da488e454fbf6a3d61ddad2b7418ef5 , build time : Thu, 27 Apr 2023 15:33:39 UTC
  
linux-secure-hmacgen-4.19.280-1.ph3.x86_64.rpm | size : 36K , sha256 : bbdbaf2053d31334472eb718c4037307941d92fa9127cf745577aaa148b08013 , build time : Thu, 27 Apr 2023 15:33:39 UTC
  
linux-secure-lkcm-4.19.280-1.ph3.x86_64.rpm | size : 40K , sha256 : 37932393d604628fbaa5bb115efc9fa8d670652fa96284f114c62ee50167e80b , build time : Thu, 27 Apr 2023 15:33:39 UTC
  
linux-4.19.280-1.ph3.x86_64.rpm | size : 23M , sha256 : 506243bb0c2750f54beac8bc45a60e39d39deaea0ec14409cf02e8c0d05e1ee5 , build time : Thu, 27 Apr 2023 16:12:28 UTC
  
linux-api-headers-4.19.280-1.ph3.noarch.rpm | size : 1.4M , sha256 : bb0614cd29bcbfd00bc4b5dc4a51f07f6e1105a51b7172b25b45fc625bd997e1 , build time : Thu, 27 Apr 2023 15:01:13 UTC
  
linux-aws-4.19.280-1.ph3.x86_64.rpm | size : 17M , sha256 : 7ec949fbe24ed7693c16233e501fdc8749ce3918723b485e2351ec751213830b , build time : Thu, 27 Apr 2023 15:33:45 UTC
  
linux-aws-devel-4.19.280-1.ph3.x86_64.rpm | size : 17M , sha256 : 1a6223d6e92d306d7499d8fe9b95235f60e5740824deffffae2a7864536edf8d , build time : Thu, 27 Apr 2023 15:33:45 UTC
  
linux-aws-docs-4.19.280-1.ph3.x86_64.rpm | size : 8.2M , sha256 : e47e9176e9ab846050268d2e534f9cc50ed000b553d1e3ce7d29ee9682743229 , build time : Thu, 27 Apr 2023 15:33:45 UTC
  
linux-aws-drivers-gpu-4.19.280-1.ph3.x86_64.rpm | size : 1.6M , sha256 : 89a48c38005a5ecb46136db3f3cda7db37823b0050d9bb55be532b97dee1ada1 , build time : Thu, 27 Apr 2023 15:33:45 UTC
  
linux-aws-hmacgen-4.19.280-1.ph3.x86_64.rpm | size : 28K , sha256 : 5bcf48cb9e3fc03d87de968a1cbdd93b15bf96f4567ead78e5a648de326f23d6 , build time : Thu, 27 Apr 2023 15:33:45 UTC
  
linux-aws-oprofile-4.19.280-1.ph3.x86_64.rpm | size : 44K , sha256 : a6ac9d0ada57ca7e0124eca32ae5c9885decc77a6d6abb38f25201fc027221fe , build time : Thu, 27 Apr 2023 15:33:45 UTC
  
linux-aws-sound-4.19.280-1.ph3.x86_64.rpm | size : 260K , sha256 : 6afd52422909ace6ed30d6e0414a7796911a433d728d67d4ca63cdee83d08218 , build time : Thu, 27 Apr 2023 15:33:45 UTC
  
linux-devel-4.19.280-1.ph3.x86_64.rpm | size : 13M , sha256 : ed40617ed03baf07e19bf7f54a1c38cccac33fde92f793cbb794a095961f951b , build time : Thu, 27 Apr 2023 15:36:38 UTC
  
linux-docs-4.19.280-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 132adf71e5e0982c794223fa5c4886a83f75af6b1ade5c7af1b938ad4f67df90 , build time : Thu, 27 Apr 2023 15:36:38 UTC
  
linux-drivers-gpu-4.19.280-1.ph3.x86_64.rpm | size : 1.6M , sha256 : af3364c40b55574c5a7e9d84495f1e53c142bbe04674c0b45834a84c523c860f , build time : Thu, 27 Apr 2023 15:36:38 UTC
  
linux-drivers-intel-sgx-4.19.280-1.ph3.x86_64.rpm | size : 60K , sha256 : 14a48a65bd501c167cbaa01ac4da4fd4dcad14f4506f7d984f8f46bd68325738 , build time : Thu, 27 Apr 2023 15:36:38 UTC
  
linux-drivers-sound-4.19.280-1.ph3.x86_64.rpm | size : 568K , sha256 : cd3a3fd314f5d37e54390e1fcefc3a073e797cd88bda76d04162a03863aff75f , build time : Thu, 27 Apr 2023 15:36:38 UTC
  
linux-esx-4.19.280-1.ph3.x86_64.rpm | size : 11M , sha256 : 6126cf84bb8f49f012ab726dd04ba41c5aa8e288fae214d924554bd67b60ce39 , build time : Thu, 27 Apr 2023 16:14:04 UTC
  
linux-esx-devel-4.19.280-1.ph3.x86_64.rpm | size : 13M , sha256 : b0f6225fb2d189cebde262f172fdad956a410353553e4cea1a4581e3fdf8c79b , build time : Thu, 27 Apr 2023 15:31:14 UTC
  
linux-esx-docs-4.19.280-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 83cad09c19300e92da9a3177aab1695e379d4d8c927183d25a76e4ec0133b566 , build time : Thu, 27 Apr 2023 15:31:14 UTC
  
linux-esx-hmacgen-4.19.280-1.ph3.x86_64.rpm | size : 48K , sha256 : 731918f0212cb604bfee893fe4a9adf0f6ac860ed9b5bdf5e9c5fca7ba294a36 , build time : Thu, 27 Apr 2023 15:31:14 UTC
  
linux-hmacgen-4.19.280-1.ph3.x86_64.rpm | size : 52K , sha256 : 436978e143bd2cfbc0f809c41198db07423f7851479ebe2d97d8a5b5f409c0b6 , build time : Thu, 27 Apr 2023 15:36:38 UTC
  
linux-oprofile-4.19.280-1.ph3.x86_64.rpm | size : 64K , sha256 : 2adbcebad122ab54afa55f010e095d23b25a1c46e870ec4983631a91d56e1bcb , build time : Thu, 27 Apr 2023 15:36:38 UTC
  
linux-python3-perf-4.19.280-1.ph3.x86_64.rpm | size : 172K , sha256 : 73ee21a99e7ca669bea0ca567b4418d36f3e2f0b7e0571bb0329c3fe009b8a14 , build time : Thu, 27 Apr 2023 15:36:38 UTC
  
linux-rt-4.19.280-1.ph3.x86_64.rpm | size : 21M , sha256 : fff37513cf748abfc3b06bbc34205f2631f8cb8585963d16b8c7c0b67fcab6b6 , build time : Thu, 27 Apr 2023 16:12:59 UTC
  
linux-rt-devel-4.19.280-1.ph3.x86_64.rpm | size : 13M , sha256 : 0e1ee913f42a105adc605b0ffff796969e872b84a907bf2d62ce330fc8636326 , build time : Thu, 27 Apr 2023 15:36:38 UTC
  
linux-rt-docs-4.19.280-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 516ba8000a6650e877f5e516a8a2e84abb5293379ff9b6cb5a9a29f6d3c0ddb5 , build time : Thu, 27 Apr 2023 15:36:38 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.280-1.ph3.x86_64.rpm | size : 220K , sha256 : bf0c921008b9d57d6d28309061873ff2ec8eed5416fb98afc5cb54e5eb9b58b4 , build time : Thu, 27 Apr 2023 15:36:38 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.280-1.ph3.x86_64.rpm | size : 220K , sha256 : 9385d272b1aa940086ebfcc2c558568be6e2766909dff515ef754b8147173c7a , build time : Thu, 27 Apr 2023 15:36:38 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-4.19.280-1.ph3.x86_64.rpm | size : 224K , sha256 : 924b7912852f8b95fd6e32627cbcf8a14b862514733087441d0d8a12131c8b0c , build time : Thu, 27 Apr 2023 15:36:38 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.280-1.ph3.x86_64.rpm | size : 80K , sha256 : 924bc3eab63a824ab2d1f8c0c907db810db8de7c93bdedf5c6c5db0d53a2a893 , build time : Thu, 27 Apr 2023 15:36:38 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.280-1.ph3.x86_64.rpm | size : 88K , sha256 : 765764b9908d1f74a8a923ad2e7c36979860fc7b4161741fccf28d022de44f24 , build time : Thu, 27 Apr 2023 15:36:38 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.280-1.ph3.x86_64.rpm | size : 88K , sha256 : d4c292b6bc973652651e7464828d617a26c9b8f3508086e2f6900795139aec01 , build time : Thu, 27 Apr 2023 15:36:38 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-4.19.280-1.ph3.x86_64.rpm | size : 100K , sha256 : 6e0fdb6f37c63b36d74c485edb3f8209ba88d009fee1ad93bbbf821746de2df0 , build time : Thu, 27 Apr 2023 15:36:38 UTC
  
linux-rt-drivers-intel-ice-1.11.14-4.19.280-1.ph3.x86_64.rpm | size : 416K , sha256 : 3456765290ceec935c8197e631a7b9bfe7714614de175ba1a83009ca4646ca0e , build time : Thu, 27 Apr 2023 15:36:38 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.280-1.ph3.x86_64.rpm | size : 344K , sha256 : 50b9f5ab9717d469d3a1af26edff51bef2c1a5305cf71753051548a206f033c4 , build time : Thu, 27 Apr 2023 15:36:38 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.280-1.ph3.x86_64.rpm | size : 368K , sha256 : ca164e7be6a6363254598e52f6499074e27a7d3f1dc33ab27dcdea00b06211d5 , build time : Thu, 27 Apr 2023 15:36:38 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.280-1.ph3.x86_64.rpm | size : 376K , sha256 : 4e691131879889a9b886a18ec8a0b535cc9819a49dcda6c3f84386cc82d493d4 , build time : Thu, 27 Apr 2023 15:36:38 UTC
  
linux-secure-4.19.280-1.ph3.x86_64.rpm | size : 24M , sha256 : be329a6bdf8a8a96989e7daa856ff79dd6f9a0c2d564476016327f80edcadb80 , build time : Thu, 27 Apr 2023 16:13:53 UTC
  
linux-secure-devel-4.19.280-1.ph3.x86_64.rpm | size : 13M , sha256 : 5f87f735078b9de690e9cca2458fa3bd810d3588b24877aa128931cbefa91787 , build time : Thu, 27 Apr 2023 15:33:39 UTC
  
linux-secure-docs-4.19.280-1.ph3.x86_64.rpm | size : 8.2M , sha256 : a65901f73903e1562314edccb8a3c25b4da488e454fbf6a3d61ddad2b7418ef5 , build time : Thu, 27 Apr 2023 15:33:39 UTC
  
linux-secure-hmacgen-4.19.280-1.ph3.x86_64.rpm | size : 36K , sha256 : bbdbaf2053d31334472eb718c4037307941d92fa9127cf745577aaa148b08013 , build time : Thu, 27 Apr 2023 15:33:39 UTC
  
linux-secure-lkcm-4.19.280-1.ph3.x86_64.rpm | size : 40K , sha256 : 37932393d604628fbaa5bb115efc9fa8d670652fa96284f114c62ee50167e80b , build time : Thu, 27 Apr 2023 15:33:39 UTC
  
linux-tools-4.19.280-1.ph3.x86_64.rpm | size : 9.8M , sha256 : 113b4b28a5f89d819459ec79e2871f7e725072016a3e7dda1467164b7ae41838 , build time : Thu, 27 Apr 2023 15:36:38 UTC
  
linux-rt-4.19.280-1.ph3.x86_64.rpm | size : 21M , sha256 : fff37513cf748abfc3b06bbc34205f2631f8cb8585963d16b8c7c0b67fcab6b6 , build time : Thu, 27 Apr 2023 16:12:59 UTC
  
linux-rt-devel-4.19.280-1.ph3.x86_64.rpm | size : 13M , sha256 : 0e1ee913f42a105adc605b0ffff796969e872b84a907bf2d62ce330fc8636326 , build time : Thu, 27 Apr 2023 15:36:38 UTC
  
linux-rt-docs-4.19.280-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 516ba8000a6650e877f5e516a8a2e84abb5293379ff9b6cb5a9a29f6d3c0ddb5 , build time : Thu, 27 Apr 2023 15:36:38 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.280-1.ph3.x86_64.rpm | size : 220K , sha256 : bf0c921008b9d57d6d28309061873ff2ec8eed5416fb98afc5cb54e5eb9b58b4 , build time : Thu, 27 Apr 2023 15:36:38 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.280-1.ph3.x86_64.rpm | size : 220K , sha256 : 9385d272b1aa940086ebfcc2c558568be6e2766909dff515ef754b8147173c7a , build time : Thu, 27 Apr 2023 15:36:38 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-4.19.280-1.ph3.x86_64.rpm | size : 224K , sha256 : 924b7912852f8b95fd6e32627cbcf8a14b862514733087441d0d8a12131c8b0c , build time : Thu, 27 Apr 2023 15:36:38 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.280-1.ph3.x86_64.rpm | size : 80K , sha256 : 924bc3eab63a824ab2d1f8c0c907db810db8de7c93bdedf5c6c5db0d53a2a893 , build time : Thu, 27 Apr 2023 15:36:38 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.280-1.ph3.x86_64.rpm | size : 88K , sha256 : 765764b9908d1f74a8a923ad2e7c36979860fc7b4161741fccf28d022de44f24 , build time : Thu, 27 Apr 2023 15:36:38 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.280-1.ph3.x86_64.rpm | size : 88K , sha256 : d4c292b6bc973652651e7464828d617a26c9b8f3508086e2f6900795139aec01 , build time : Thu, 27 Apr 2023 15:36:38 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-4.19.280-1.ph3.x86_64.rpm | size : 100K , sha256 : 6e0fdb6f37c63b36d74c485edb3f8209ba88d009fee1ad93bbbf821746de2df0 , build time : Thu, 27 Apr 2023 15:36:38 UTC
  
linux-rt-drivers-intel-ice-1.11.14-4.19.280-1.ph3.x86_64.rpm | size : 416K , sha256 : 3456765290ceec935c8197e631a7b9bfe7714614de175ba1a83009ca4646ca0e , build time : Thu, 27 Apr 2023 15:36:38 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.280-1.ph3.x86_64.rpm | size : 344K , sha256 : 50b9f5ab9717d469d3a1af26edff51bef2c1a5305cf71753051548a206f033c4 , build time : Thu, 27 Apr 2023 15:36:38 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.280-1.ph3.x86_64.rpm | size : 368K , sha256 : ca164e7be6a6363254598e52f6499074e27a7d3f1dc33ab27dcdea00b06211d5 , build time : Thu, 27 Apr 2023 15:36:38 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.280-1.ph3.x86_64.rpm | size : 376K , sha256 : 4e691131879889a9b886a18ec8a0b535cc9819a49dcda6c3f84386cc82d493d4 , build time : Thu, 27 Apr 2023 15:36:38 UTC
  
linux-aws-4.19.280-1.ph3.x86_64.rpm | size : 17M , sha256 : 7ec949fbe24ed7693c16233e501fdc8749ce3918723b485e2351ec751213830b , build time : Thu, 27 Apr 2023 15:33:45 UTC
  
linux-aws-devel-4.19.280-1.ph3.x86_64.rpm | size : 17M , sha256 : 1a6223d6e92d306d7499d8fe9b95235f60e5740824deffffae2a7864536edf8d , build time : Thu, 27 Apr 2023 15:33:45 UTC
  
linux-aws-docs-4.19.280-1.ph3.x86_64.rpm | size : 8.2M , sha256 : e47e9176e9ab846050268d2e534f9cc50ed000b553d1e3ce7d29ee9682743229 , build time : Thu, 27 Apr 2023 15:33:45 UTC
  
linux-aws-drivers-gpu-4.19.280-1.ph3.x86_64.rpm | size : 1.6M , sha256 : 89a48c38005a5ecb46136db3f3cda7db37823b0050d9bb55be532b97dee1ada1 , build time : Thu, 27 Apr 2023 15:33:45 UTC
  
linux-aws-hmacgen-4.19.280-1.ph3.x86_64.rpm | size : 28K , sha256 : 5bcf48cb9e3fc03d87de968a1cbdd93b15bf96f4567ead78e5a648de326f23d6 , build time : Thu, 27 Apr 2023 15:33:45 UTC
  
linux-aws-oprofile-4.19.280-1.ph3.x86_64.rpm | size : 44K , sha256 : a6ac9d0ada57ca7e0124eca32ae5c9885decc77a6d6abb38f25201fc027221fe , build time : Thu, 27 Apr 2023 15:33:45 UTC
  
linux-aws-sound-4.19.280-1.ph3.x86_64.rpm | size : 260K , sha256 : 6afd52422909ace6ed30d6e0414a7796911a433d728d67d4ca63cdee83d08218 , build time : Thu, 27 Apr 2023 15:33:45 UTC
  
linux-esx-4.19.280-1.ph3.x86_64.rpm | size : 11M , sha256 : 6126cf84bb8f49f012ab726dd04ba41c5aa8e288fae214d924554bd67b60ce39 , build time : Thu, 27 Apr 2023 16:14:04 UTC
  
linux-esx-devel-4.19.280-1.ph3.x86_64.rpm | size : 13M , sha256 : b0f6225fb2d189cebde262f172fdad956a410353553e4cea1a4581e3fdf8c79b , build time : Thu, 27 Apr 2023 15:31:14 UTC
  
linux-esx-docs-4.19.280-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 83cad09c19300e92da9a3177aab1695e379d4d8c927183d25a76e4ec0133b566 , build time : Thu, 27 Apr 2023 15:31:14 UTC
  
linux-esx-hmacgen-4.19.280-1.ph3.x86_64.rpm | size : 48K , sha256 : 731918f0212cb604bfee893fe4a9adf0f6ac860ed9b5bdf5e9c5fca7ba294a36 , build time : Thu, 27 Apr 2023 15:31:14 UTC
