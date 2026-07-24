



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-5.0-0237
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2024-04-02
  
Affected Release: 5.0

## Details
  
Updates of ['linux-rt', 'tcpdump', 'linux-secure', 'linux-esx', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-rt - ['[CVE-2023-52585](https://nvd.nist.gov/vuln/detail/CVE-2023-52585)']
  
linux-secure - ['[CVE-2023-52585](https://nvd.nist.gov/vuln/detail/CVE-2023-52585)']
  
linux-esx - ['[CVE-2023-52585](https://nvd.nist.gov/vuln/detail/CVE-2023-52585)']
  
linux - ['[CVE-2023-52585](https://nvd.nist.gov/vuln/detail/CVE-2023-52585)']

### Moderate
  
tcpdump - ['[CVE-2024-2397](https://nvd.nist.gov/vuln/detail/CVE-2024-2397)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-rt', 'linux-secure', 'linux-esx', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-rt-6.1.81-4.ph5.x86_64.rpm | size : 33M , sha256 : 7e5582e91511ec9e77e5a313c9b733d3bef3fedd86bdfc6bfa018bfa578bb38d , build time : Tue, 02 Apr 2024 15:16:40 UTC
  
linux-rt-devel-6.1.81-4.ph5.x86_64.rpm | size : 12M , sha256 : 09cd895d061f6f97ebdf26a2c59aadf9760964376a7ecdab48f8da34e6b66592 , build time : Tue, 02 Apr 2024 11:36:22 UTC
  
linux-rt-docs-6.1.81-4.ph5.x86_64.rpm | size : 9.3M , sha256 : be2b539f918bce1bc63c3f73c17884d88bc3107287ea607b03f0dabf9f6e4a06 , build time : Tue, 02 Apr 2024 11:36:22 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-3.0601081004.ph5.x86_64.rpm | size : 2.6M , sha256 : 0872a3c4b11965178f629b3db908492c094fa0ed46860b96cf6b86f7135989d6 , build time : Tue, 02 Apr 2024 12:50:02 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-3.0601081004.ph5.x86_64.rpm | size : 2.6M , sha256 : 4b2178daad077387b7e03d7d01e3057722d10c7eeac076215d35071cffdd738c , build time : Tue, 02 Apr 2024 12:50:02 UTC
  
linux-rt-drivers-intel-i40e-docs-2.22.18-3.0601081004.ph5.x86_64.rpm | size : 12K , sha256 : 57f34fd9fada8dfaae4fc16ddeef3026bfac864cf65b1f14d2bb52403b220ce7 , build time : Tue, 02 Apr 2024 12:50:02 UTC
  
linux-rt-drivers-intel-i40e-docs-2.23.17-3.0601081004.ph5.x86_64.rpm | size : 12K , sha256 : 900abca5c508a44171890a20cc0c3abaa4089afc7eb07ace009909c3a3f9d3dd , build time : Tue, 02 Apr 2024 12:50:02 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-3.0601081004.ph5.x86_64.rpm | size : 1.1M , sha256 : 1c2bff9037b8137599587513122615646828f9098edce8f8d4fecadcc4b6acc9 , build time : Tue, 02 Apr 2024 12:50:02 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-3.0601081004.ph5.x86_64.rpm | size : 1.2M , sha256 : 66730f26afaf32d75d90e0f821d0736e6582f675ac734ad48c552bea068df595 , build time : Tue, 02 Apr 2024 12:50:02 UTC
  
linux-rt-drivers-intel-iavf-4.9.5-3.0601081004.ph5.x86_64.rpm | size : 1.3M , sha256 : 808efcd7b6c87b76de064b3041f0c7062c8c2c7eba8930fca84eda89ff7ac7dd , build time : Tue, 02 Apr 2024 12:50:02 UTC
  
linux-rt-drivers-intel-iavf-docs-4.5.3-3.0601081004.ph5.x86_64.rpm | size : 12K , sha256 : 049055f895bed81da7ec118b1e0027dfd3f50a0f7fc12ec48a4a02a63d24a7b9 , build time : Tue, 02 Apr 2024 12:50:02 UTC
  
linux-rt-drivers-intel-iavf-docs-4.8.2-3.0601081004.ph5.x86_64.rpm | size : 12K , sha256 : 9f41e7a9dda316f891bb9bf0b44f299c20ddcae12756972f15d5b8c5f3338d52 , build time : Tue, 02 Apr 2024 12:50:02 UTC
  
linux-rt-drivers-intel-iavf-docs-4.9.5-3.0601081004.ph5.x86_64.rpm | size : 12K , sha256 : 54a26ce69631a137fd177a8b17f4540d4a61b28115aef1e144478a656ec416fd , build time : Tue, 02 Apr 2024 12:50:02 UTC
  
linux-rt-drivers-intel-ice-1.11.14-3.0601081004.ph5.x86_64.rpm | size : 6.9M , sha256 : 4faeecabf8c4150d059f995b8cd2ebe10e7f5f060a584eb4146e64bedf266912 , build time : Tue, 02 Apr 2024 12:50:02 UTC
  
linux-rt-drivers-intel-ice-1.12.7-3.0601081004.ph5.x86_64.rpm | size : 7.6M , sha256 : c8d2f794bbe06c8008830d1078f14ed0c47f5bba0b48b64795534c4265aa0eec , build time : Tue, 02 Apr 2024 12:50:02 UTC
  
linux-rt-drivers-intel-ice-1.13.7-3.0601081004.ph5.x86_64.rpm | size : 7.8M , sha256 : 4ae18687df9a4bf38a6fccdecebe9347fcb2fe1ea2fd3cbb6d56b2f542ec768e , build time : Tue, 02 Apr 2024 12:51:13 UTC
  
linux-rt-drivers-intel-ice-1.9.11-3.0601081004.ph5.x86_64.rpm | size : 6.2M , sha256 : 2024fe51e29ea378d436aca7e3646b42476f0774e6c34bddf8b1debcc23474b3 , build time : Tue, 02 Apr 2024 12:51:22 UTC
  
linux-rt-drivers-intel-ice-docs-1.11.14-3.0601081004.ph5.x86_64.rpm | size : 12K , sha256 : 3f6ef24386b474cc827eb199af1252ae2b26d46d06ebe2e16bd432c14b4cb1d8 , build time : Tue, 02 Apr 2024 12:50:02 UTC
  
linux-rt-drivers-intel-ice-docs-1.12.7-3.0601081004.ph5.x86_64.rpm | size : 12K , sha256 : c2d82ed47a53056946b95dc4f3a7db010df23bc6aa904b6e24eae138e4ab0aa1 , build time : Tue, 02 Apr 2024 12:50:02 UTC
  
linux-rt-drivers-intel-ice-docs-1.13.7-3.0601081004.ph5.x86_64.rpm | size : 12K , sha256 : 6a65a9e542c2ffbd68f2005132928e123842e5878878f473555e3af99550ef7d , build time : Tue, 02 Apr 2024 12:51:13 UTC
  
linux-rt-drivers-intel-ice-docs-1.9.11-3.0601081004.ph5.x86_64.rpm | size : 12K , sha256 : 1ff31d9bb0651a8db110490750e24f57e0621171b4bc76a34a8ad0b5242c317d , build time : Tue, 02 Apr 2024 12:51:22 UTC
  
linux-rt-stalld-ebpf-plugin-6.1.81-4.ph5.x86_64.rpm | size : 96K , sha256 : ddb73363a24ba140cb4423b996163724cbb0c3e7a2312938c73c95888c4338a1 , build time : Tue, 02 Apr 2024 11:36:22 UTC
  
tcpdump-4.99.4-2.ph5.x86_64.rpm | size : 468K , sha256 : 31c8e67b3bc1c44db22618372b98104ccd947334b718e3c95868de6c983de1e3 , build time : Tue, 02 Apr 2024 11:31:53 UTC
  
linux-secure-6.1.81-3.ph5.x86_64.rpm | size : 30M , sha256 : fec53c7c006ae261806baa7f7b7e6a33a4e53325247e734a4f9bc7364461dc57 , build time : Tue, 02 Apr 2024 15:16:35 UTC
  
linux-secure-devel-6.1.81-3.ph5.x86_64.rpm | size : 12M , sha256 : aade213af1555c89446f78793d41e25aa4327225326e1fdab707f583aa419de6 , build time : Tue, 02 Apr 2024 11:32:07 UTC
  
linux-secure-docs-6.1.81-3.ph5.x86_64.rpm | size : 9.3M , sha256 : 8fe16eb3f8dd19382ad034127f00ec46ee2c4dd6c4b5a33c684e146f538841a1 , build time : Tue, 02 Apr 2024 11:32:07 UTC
  
linux-esx-6.1.81-3.ph5.x86_64.rpm | size : 17M , sha256 : e560bb458a5c9f062d178001c25f69d844276157e56e4199bc8877a8106a6b5a , build time : Tue, 02 Apr 2024 15:16:40 UTC
  
linux-esx-devel-6.1.81-3.ph5.x86_64.rpm | size : 12M , sha256 : 74658462031a6cfdbaf8e400aede64e8dcd96cbdee20d1d235d1d3cb62ff298e , build time : Tue, 02 Apr 2024 11:32:08 UTC
  
linux-esx-docs-6.1.81-3.ph5.x86_64.rpm | size : 9.3M , sha256 : b5ee23ba74a14490adfe4bc7d37a38950864b69f132b00b6b9f619cdedfc1b72 , build time : Tue, 02 Apr 2024 11:32:08 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-3.0601081003.ph5.x86_64.rpm | size : 1.9M , sha256 : fbffe2793f280eb12976c147e2a18a3a779f24738fdaafed841bcbb8c920d458 , build time : Tue, 02 Apr 2024 12:34:16 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-3.0601081003.ph5.x86_64.rpm | size : 12K , sha256 : 954e5e882128b76eefac43d310e7b12c8ba821f29bcbc2363c94d1f53e474c00 , build time : Tue, 02 Apr 2024 12:34:16 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-3.0601081003.ph5.x86_64.rpm | size : 1.1M , sha256 : 73647ba7211b0616bde345a5363fa0d10b580432ff9724e6dc55aa8834109d57 , build time : Tue, 02 Apr 2024 12:34:16 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-3.0601081003.ph5.x86_64.rpm | size : 12K , sha256 : 3564a5efa18446b6f83c992d7ae4d9a04ce1d7fc86f984cc0b427c2a4f7616dd , build time : Tue, 02 Apr 2024 12:34:16 UTC
  
linux-esx-drivers-intel-ice-1.13.7-3.0601081003.ph5.x86_64.rpm | size : 7.0M , sha256 : e56e5e3b7bd51e235c741064381285a935d1566e7f5b828fcbf3f6088818987a , build time : Tue, 02 Apr 2024 12:34:16 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-3.0601081003.ph5.x86_64.rpm | size : 12K , sha256 : b0da987b6890cb2ebe7cfccd5461a219cc3595ec1faefc86b635fd5e28848e66 , build time : Tue, 02 Apr 2024 12:34:16 UTC
  
linux-6.1.81-3.ph5.x86_64.rpm | size : 35M , sha256 : 1c3e965514c7f7bca70e0e2b57ace402af5fa62f49db6caaab8c35e74a7e5a46 , build time : Tue, 02 Apr 2024 15:18:00 UTC
  
linux-devel-6.1.81-3.ph5.x86_64.rpm | size : 12M , sha256 : 680ec3e7cda67798e5bfe01249cf80da09380b886e1201560d9f1f3f5822e271 , build time : Tue, 02 Apr 2024 11:32:26 UTC
  
linux-docs-6.1.81-3.ph5.x86_64.rpm | size : 9.3M , sha256 : 33bbee5b0e61814c27cfaa8aebaa13f2f38d7c65cba1c6d55e0bec15a5e8a930 , build time : Tue, 02 Apr 2024 11:32:26 UTC
  
linux-drivers-gpu-6.1.81-3.ph5.x86_64.rpm | size : 4.8M , sha256 : 16934c279233a1306d388a3d6ca1b1cecb512456c2a8680bd30e4267b2173822 , build time : Tue, 02 Apr 2024 11:32:26 UTC
  
linux-drivers-intel-i40e-2.22.18-3.0601081003.ph5.x86_64.rpm | size : 2.1M , sha256 : 6f90145882460a0a266050ca14fa49d17b32b39e135ca335b271fcfb7d232078 , build time : Tue, 02 Apr 2024 13:01:24 UTC
  
linux-drivers-intel-i40e-docs-2.22.18-3.0601081003.ph5.x86_64.rpm | size : 12K , sha256 : cd90507e461cb23642de446504808b8ff2cde2c43b59f42110cb8d99a8557798 , build time : Tue, 02 Apr 2024 13:01:24 UTC
  
linux-drivers-intel-iavf-4.9.5-3.0601081003.ph5.x86_64.rpm | size : 1.2M , sha256 : 6ac2dfe6a87ca5926bf3a7a80844b71e8a3a90dbf9f0485941ff90d056e151d8 , build time : Tue, 02 Apr 2024 13:01:24 UTC
  
linux-drivers-intel-iavf-docs-4.9.5-3.0601081003.ph5.x86_64.rpm | size : 12K , sha256 : 76f7afea695fd5483fe4164f756eab1c92fac11562424c9350aca4043d0b3d38 , build time : Tue, 02 Apr 2024 13:01:24 UTC
  
linux-drivers-intel-ice-1.13.7-3.0601081003.ph5.x86_64.rpm | size : 7.7M , sha256 : 940bfc0df8671002fbd10a10f842ba2a9703217bb94f1a55232e281b1fed3ead , build time : Tue, 02 Apr 2024 13:01:24 UTC
  
linux-drivers-intel-ice-docs-1.13.7-3.0601081003.ph5.x86_64.rpm | size : 12K , sha256 : 54097d2cb2a678a0729763e0cda20b34254ab8bbc78fb566b022991606b5c660 , build time : Tue, 02 Apr 2024 13:01:24 UTC
  
linux-drivers-sound-6.1.81-3.ph5.x86_64.rpm | size : 728K , sha256 : 238af0a68bb36fd4d5fc3ce64f6eb2944085da7c5d5e81f650165e79b0094b43 , build time : Tue, 02 Apr 2024 11:32:26 UTC
  
linux-esx-6.1.81-3.ph5.x86_64.rpm | size : 17M , sha256 : e560bb458a5c9f062d178001c25f69d844276157e56e4199bc8877a8106a6b5a , build time : Tue, 02 Apr 2024 15:16:40 UTC
  
linux-esx-devel-6.1.81-3.ph5.x86_64.rpm | size : 12M , sha256 : 74658462031a6cfdbaf8e400aede64e8dcd96cbdee20d1d235d1d3cb62ff298e , build time : Tue, 02 Apr 2024 11:32:08 UTC
  
linux-esx-docs-6.1.81-3.ph5.x86_64.rpm | size : 9.3M , sha256 : b5ee23ba74a14490adfe4bc7d37a38950864b69f132b00b6b9f619cdedfc1b72 , build time : Tue, 02 Apr 2024 11:32:08 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-3.0601081003.ph5.x86_64.rpm | size : 1.9M , sha256 : fbffe2793f280eb12976c147e2a18a3a779f24738fdaafed841bcbb8c920d458 , build time : Tue, 02 Apr 2024 12:34:16 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-3.0601081003.ph5.x86_64.rpm | size : 12K , sha256 : 954e5e882128b76eefac43d310e7b12c8ba821f29bcbc2363c94d1f53e474c00 , build time : Tue, 02 Apr 2024 12:34:16 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-3.0601081003.ph5.x86_64.rpm | size : 1.1M , sha256 : 73647ba7211b0616bde345a5363fa0d10b580432ff9724e6dc55aa8834109d57 , build time : Tue, 02 Apr 2024 12:34:16 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-3.0601081003.ph5.x86_64.rpm | size : 12K , sha256 : 3564a5efa18446b6f83c992d7ae4d9a04ce1d7fc86f984cc0b427c2a4f7616dd , build time : Tue, 02 Apr 2024 12:34:16 UTC
  
linux-esx-drivers-intel-ice-1.13.7-3.0601081003.ph5.x86_64.rpm | size : 7.0M , sha256 : e56e5e3b7bd51e235c741064381285a935d1566e7f5b828fcbf3f6088818987a , build time : Tue, 02 Apr 2024 12:34:16 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-3.0601081003.ph5.x86_64.rpm | size : 12K , sha256 : b0da987b6890cb2ebe7cfccd5461a219cc3595ec1faefc86b635fd5e28848e66 , build time : Tue, 02 Apr 2024 12:34:16 UTC
  
linux-python3-perf-6.1.81-3.ph5.x86_64.rpm | size : 200K , sha256 : c69abca5f6e8a7a99c857ab85a70a553e779886b9ca7b2b1ea757645bdefb365 , build time : Tue, 02 Apr 2024 11:32:26 UTC
  
linux-rt-6.1.81-4.ph5.x86_64.rpm | size : 33M , sha256 : 7e5582e91511ec9e77e5a313c9b733d3bef3fedd86bdfc6bfa018bfa578bb38d , build time : Tue, 02 Apr 2024 15:16:40 UTC
  
linux-rt-devel-6.1.81-4.ph5.x86_64.rpm | size : 12M , sha256 : 09cd895d061f6f97ebdf26a2c59aadf9760964376a7ecdab48f8da34e6b66592 , build time : Tue, 02 Apr 2024 11:36:22 UTC
  
linux-rt-docs-6.1.81-4.ph5.x86_64.rpm | size : 9.3M , sha256 : be2b539f918bce1bc63c3f73c17884d88bc3107287ea607b03f0dabf9f6e4a06 , build time : Tue, 02 Apr 2024 11:36:22 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-3.0601081004.ph5.x86_64.rpm | size : 2.6M , sha256 : 0872a3c4b11965178f629b3db908492c094fa0ed46860b96cf6b86f7135989d6 , build time : Tue, 02 Apr 2024 12:50:02 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-3.0601081004.ph5.x86_64.rpm | size : 2.6M , sha256 : 4b2178daad077387b7e03d7d01e3057722d10c7eeac076215d35071cffdd738c , build time : Tue, 02 Apr 2024 12:50:02 UTC
  
linux-rt-drivers-intel-i40e-docs-2.22.18-3.0601081004.ph5.x86_64.rpm | size : 12K , sha256 : 57f34fd9fada8dfaae4fc16ddeef3026bfac864cf65b1f14d2bb52403b220ce7 , build time : Tue, 02 Apr 2024 12:50:02 UTC
  
linux-rt-drivers-intel-i40e-docs-2.23.17-3.0601081004.ph5.x86_64.rpm | size : 12K , sha256 : 900abca5c508a44171890a20cc0c3abaa4089afc7eb07ace009909c3a3f9d3dd , build time : Tue, 02 Apr 2024 12:50:02 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-3.0601081004.ph5.x86_64.rpm | size : 1.1M , sha256 : 1c2bff9037b8137599587513122615646828f9098edce8f8d4fecadcc4b6acc9 , build time : Tue, 02 Apr 2024 12:50:02 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-3.0601081004.ph5.x86_64.rpm | size : 1.2M , sha256 : 66730f26afaf32d75d90e0f821d0736e6582f675ac734ad48c552bea068df595 , build time : Tue, 02 Apr 2024 12:50:02 UTC
  
linux-rt-drivers-intel-iavf-4.9.5-3.0601081004.ph5.x86_64.rpm | size : 1.3M , sha256 : 808efcd7b6c87b76de064b3041f0c7062c8c2c7eba8930fca84eda89ff7ac7dd , build time : Tue, 02 Apr 2024 12:50:02 UTC
  
linux-rt-drivers-intel-iavf-docs-4.5.3-3.0601081004.ph5.x86_64.rpm | size : 12K , sha256 : 049055f895bed81da7ec118b1e0027dfd3f50a0f7fc12ec48a4a02a63d24a7b9 , build time : Tue, 02 Apr 2024 12:50:02 UTC
  
linux-rt-drivers-intel-iavf-docs-4.8.2-3.0601081004.ph5.x86_64.rpm | size : 12K , sha256 : 9f41e7a9dda316f891bb9bf0b44f299c20ddcae12756972f15d5b8c5f3338d52 , build time : Tue, 02 Apr 2024 12:50:02 UTC
  
linux-rt-drivers-intel-iavf-docs-4.9.5-3.0601081004.ph5.x86_64.rpm | size : 12K , sha256 : 54a26ce69631a137fd177a8b17f4540d4a61b28115aef1e144478a656ec416fd , build time : Tue, 02 Apr 2024 12:50:02 UTC
  
linux-rt-drivers-intel-ice-1.11.14-3.0601081004.ph5.x86_64.rpm | size : 6.9M , sha256 : 4faeecabf8c4150d059f995b8cd2ebe10e7f5f060a584eb4146e64bedf266912 , build time : Tue, 02 Apr 2024 12:50:02 UTC
  
linux-rt-drivers-intel-ice-1.12.7-3.0601081004.ph5.x86_64.rpm | size : 7.6M , sha256 : c8d2f794bbe06c8008830d1078f14ed0c47f5bba0b48b64795534c4265aa0eec , build time : Tue, 02 Apr 2024 12:50:02 UTC
  
linux-rt-drivers-intel-ice-1.13.7-3.0601081004.ph5.x86_64.rpm | size : 7.8M , sha256 : 4ae18687df9a4bf38a6fccdecebe9347fcb2fe1ea2fd3cbb6d56b2f542ec768e , build time : Tue, 02 Apr 2024 12:51:13 UTC
  
linux-rt-drivers-intel-ice-1.9.11-3.0601081004.ph5.x86_64.rpm | size : 6.2M , sha256 : 2024fe51e29ea378d436aca7e3646b42476f0774e6c34bddf8b1debcc23474b3 , build time : Tue, 02 Apr 2024 12:51:22 UTC
  
linux-rt-drivers-intel-ice-docs-1.11.14-3.0601081004.ph5.x86_64.rpm | size : 12K , sha256 : 3f6ef24386b474cc827eb199af1252ae2b26d46d06ebe2e16bd432c14b4cb1d8 , build time : Tue, 02 Apr 2024 12:50:02 UTC
  
linux-rt-drivers-intel-ice-docs-1.12.7-3.0601081004.ph5.x86_64.rpm | size : 12K , sha256 : c2d82ed47a53056946b95dc4f3a7db010df23bc6aa904b6e24eae138e4ab0aa1 , build time : Tue, 02 Apr 2024 12:50:02 UTC
  
linux-rt-drivers-intel-ice-docs-1.13.7-3.0601081004.ph5.x86_64.rpm | size : 12K , sha256 : 6a65a9e542c2ffbd68f2005132928e123842e5878878f473555e3af99550ef7d , build time : Tue, 02 Apr 2024 12:51:13 UTC
  
linux-rt-drivers-intel-ice-docs-1.9.11-3.0601081004.ph5.x86_64.rpm | size : 12K , sha256 : 1ff31d9bb0651a8db110490750e24f57e0621171b4bc76a34a8ad0b5242c317d , build time : Tue, 02 Apr 2024 12:51:22 UTC
  
linux-rt-stalld-ebpf-plugin-6.1.81-4.ph5.x86_64.rpm | size : 96K , sha256 : ddb73363a24ba140cb4423b996163724cbb0c3e7a2312938c73c95888c4338a1 , build time : Tue, 02 Apr 2024 11:36:22 UTC
  
linux-secure-6.1.81-3.ph5.x86_64.rpm | size : 30M , sha256 : fec53c7c006ae261806baa7f7b7e6a33a4e53325247e734a4f9bc7364461dc57 , build time : Tue, 02 Apr 2024 15:16:35 UTC
  
linux-secure-devel-6.1.81-3.ph5.x86_64.rpm | size : 12M , sha256 : aade213af1555c89446f78793d41e25aa4327225326e1fdab707f583aa419de6 , build time : Tue, 02 Apr 2024 11:32:07 UTC
  
linux-secure-docs-6.1.81-3.ph5.x86_64.rpm | size : 9.3M , sha256 : 8fe16eb3f8dd19382ad034127f00ec46ee2c4dd6c4b5a33c684e146f538841a1 , build time : Tue, 02 Apr 2024 11:32:07 UTC
  
linux-tools-6.1.81-3.ph5.x86_64.rpm | size : 2.2M , sha256 : cd5be98849bec279ec1714cb5400b9db2cfbef78bd0ffadb415eec7995e191d6 , build time : Tue, 02 Apr 2024 11:32:26 UTC
