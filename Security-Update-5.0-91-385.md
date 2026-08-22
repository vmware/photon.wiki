



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-5.0-91-0385
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2024-10-18
  
Affected Release: 5.0-91

## Details
  
Updates of ['wireshark', 'linux-esx', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Important
  
wireshark - ['[CVE-2024-9781](https://nvd.nist.gov/vuln/detail/CVE-2024-9781)']

### Moderate
  
linux-esx - ['[CVE-2024-42322](https://nvd.nist.gov/vuln/detail/CVE-2024-42322)']
  
linux - ['[CVE-2024-42322](https://nvd.nist.gov/vuln/detail/CVE-2024-42322)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-esx', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
wireshark-4.2.8-1.ph5.x86_64.rpm | size : 28M , sha256 : 4a7f5612fc24671c1404e8689ad574f7871dd23cf72111b0c30a2c5c6ef7740f , build time : Thu, 17 Oct 2024 23:20:21 UTC
  
wireshark-devel-4.2.8-1.ph5.x86_64.rpm | size : 112K , sha256 : 7d7bdc0ffc3fe3d710576c08bdeaf850cb7320155bdb2a2c1ff8f662fb7b70f0 , build time : Thu, 17 Oct 2024 23:20:21 UTC
  
linux-esx-6.1.111-3.ph5.x86_64.rpm | size : 17M , sha256 : 6f452ae0b4ebea14ebae07a6fa5c16953d11d994efc871956f856df282b90dd3 , build time : Fri, 18 Oct 2024 03:49:54 UTC
  
linux-esx-devel-6.1.111-3.ph5.x86_64.rpm | size : 12M , sha256 : b4785b006ab1f8f60ce549952ca926cdd6eee760f5dc575a802e07ee3d0ba7d2 , build time : Thu, 17 Oct 2024 23:19:53 UTC
  
linux-esx-docs-6.1.111-3.ph5.x86_64.rpm | size : 9.3M , sha256 : 1b62094769ddd53e47fbf2192e7be4d0a13d9d8558fee3c0033a92255e5a9c76 , build time : Thu, 17 Oct 2024 23:19:53 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-4.0601111003.ph5.x86_64.rpm | size : 232K , sha256 : 1024ac52bc566649cf049824b99f59d77d4ea03e90d0f083bf08fc6d9f25d345 , build time : Fri, 18 Oct 2024 00:00:44 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-4.0601111003.ph5.x86_64.rpm | size : 12K , sha256 : 5370fc83b8d014eb626bf7f192125f48e0254b154ef9c38c511aad11f7060991 , build time : Fri, 18 Oct 2024 00:00:44 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-4.0601111003.ph5.x86_64.rpm | size : 96K , sha256 : dcd1b72829db01814de596bbed4b8637407df8f1b9f998ebc2ca4c41c6cfacd1 , build time : Fri, 18 Oct 2024 00:00:44 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-4.0601111003.ph5.x86_64.rpm | size : 12K , sha256 : 9dd1b801e144c26bbacc77fafe4969b54b1d2999f467c46a8d4006802a993dfd , build time : Fri, 18 Oct 2024 00:00:44 UTC
  
linux-esx-drivers-intel-ice-1.13.7-4.0601111003.ph5.x86_64.rpm | size : 452K , sha256 : a2d9dd7bf1ff8f9f2b0ba2310e555f3679bcafae5b65dfd29a03f0b4449eb881 , build time : Fri, 18 Oct 2024 00:00:44 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-4.0601111003.ph5.x86_64.rpm | size : 12K , sha256 : f6edad0ba6591fffb6316ba3af86cac7caa114660d628919a018015066386969 , build time : Fri, 18 Oct 2024 00:00:44 UTC
  
linux-6.1.111-3.ph5.x86_64.rpm | size : 47M , sha256 : 7b0a73ba9f0166eb71f44b25ba4e8c53971b6664fb271b05017ce920e6be0397 , build time : Fri, 18 Oct 2024 03:49:17 UTC
  
linux-devel-6.1.111-3.ph5.x86_64.rpm | size : 13M , sha256 : d8553a797317bc4f95ebb42515dd808167e86983d6e5e71ff8397d8d04872406 , build time : Thu, 17 Oct 2024 23:20:23 UTC
  
linux-docs-6.1.111-3.ph5.x86_64.rpm | size : 9.3M , sha256 : 1c5ded1ee4aa1670245ddd3ce008fc286efc613710f6664dda692ee95c95e66c , build time : Thu, 17 Oct 2024 23:20:23 UTC
  
linux-drivers-gpu-6.1.111-3.ph5.x86_64.rpm | size : 6.0M , sha256 : b8bb1470ea28b9a6cdd95d6739c275bada0d2ce7730858af783199d84122b075 , build time : Thu, 17 Oct 2024 23:20:23 UTC
  
linux-drivers-intel-i40e-2.22.18-4.0601111003.ph5.x86_64.rpm | size : 268K , sha256 : 3456b58bbd65dec170e086bf7f9defcb6cbc471eab72d40a7cfa633fef35c9ce , build time : Fri, 18 Oct 2024 00:37:12 UTC
  
linux-drivers-intel-i40e-docs-2.22.18-4.0601111003.ph5.x86_64.rpm | size : 12K , sha256 : e25bf67f7b44ff5a41c7834ded1a908f19a3dcad1265c312a15338e8eb3b1b5a , build time : Fri, 18 Oct 2024 00:37:12 UTC
  
linux-drivers-intel-iavf-4.9.5-4.0601111003.ph5.x86_64.rpm | size : 108K , sha256 : 69ed87d884d0fb417988dd3df7310ca9d60cba6810c8e49cba1b93af1a6b9206 , build time : Fri, 18 Oct 2024 00:37:12 UTC
  
linux-drivers-intel-iavf-docs-4.9.5-4.0601111003.ph5.x86_64.rpm | size : 12K , sha256 : 2dd0732aa78c209abb016991a0c0769a4b8e3ad33d117d878861efe60a7fe0ce , build time : Fri, 18 Oct 2024 00:37:12 UTC
  
linux-drivers-intel-ice-1.13.7-4.0601111003.ph5.x86_64.rpm | size : 528K , sha256 : bd7e32958752905b4b624508d37c5432c397e44e597d0b5d7aa0831513b92194 , build time : Fri, 18 Oct 2024 00:37:12 UTC
  
linux-drivers-intel-ice-docs-1.13.7-4.0601111003.ph5.x86_64.rpm | size : 12K , sha256 : 840c6fc87e24eea9382c0bee91750eb66900be314cc426f0c74ce584f46d2ab3 , build time : Fri, 18 Oct 2024 00:37:12 UTC
  
linux-drivers-sound-6.1.111-3.ph5.x86_64.rpm | size : 1000K , sha256 : 589d95243d44d13e5ea9867c9cc6af5214ae657d9ac9449e36136ced65c06315 , build time : Thu, 17 Oct 2024 23:20:23 UTC
  
linux-esx-6.1.111-3.ph5.x86_64.rpm | size : 17M , sha256 : 6f452ae0b4ebea14ebae07a6fa5c16953d11d994efc871956f856df282b90dd3 , build time : Fri, 18 Oct 2024 03:49:54 UTC
  
linux-esx-devel-6.1.111-3.ph5.x86_64.rpm | size : 12M , sha256 : b4785b006ab1f8f60ce549952ca926cdd6eee760f5dc575a802e07ee3d0ba7d2 , build time : Thu, 17 Oct 2024 23:19:53 UTC
  
linux-esx-docs-6.1.111-3.ph5.x86_64.rpm | size : 9.3M , sha256 : 1b62094769ddd53e47fbf2192e7be4d0a13d9d8558fee3c0033a92255e5a9c76 , build time : Thu, 17 Oct 2024 23:19:53 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-4.0601111003.ph5.x86_64.rpm | size : 232K , sha256 : 1024ac52bc566649cf049824b99f59d77d4ea03e90d0f083bf08fc6d9f25d345 , build time : Fri, 18 Oct 2024 00:00:44 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-4.0601111003.ph5.x86_64.rpm | size : 12K , sha256 : 5370fc83b8d014eb626bf7f192125f48e0254b154ef9c38c511aad11f7060991 , build time : Fri, 18 Oct 2024 00:00:44 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-4.0601111003.ph5.x86_64.rpm | size : 96K , sha256 : dcd1b72829db01814de596bbed4b8637407df8f1b9f998ebc2ca4c41c6cfacd1 , build time : Fri, 18 Oct 2024 00:00:44 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-4.0601111003.ph5.x86_64.rpm | size : 12K , sha256 : 9dd1b801e144c26bbacc77fafe4969b54b1d2999f467c46a8d4006802a993dfd , build time : Fri, 18 Oct 2024 00:00:44 UTC
  
linux-esx-drivers-intel-ice-1.13.7-4.0601111003.ph5.x86_64.rpm | size : 452K , sha256 : a2d9dd7bf1ff8f9f2b0ba2310e555f3679bcafae5b65dfd29a03f0b4449eb881 , build time : Fri, 18 Oct 2024 00:00:44 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-4.0601111003.ph5.x86_64.rpm | size : 12K , sha256 : f6edad0ba6591fffb6316ba3af86cac7caa114660d628919a018015066386969 , build time : Fri, 18 Oct 2024 00:00:44 UTC
  
linux-python3-perf-6.1.111-3.ph5.x86_64.rpm | size : 204K , sha256 : 39804f6338a35c49707ae421b523c6d4dec118da79609fb4706d350050ed8cef , build time : Thu, 17 Oct 2024 23:20:23 UTC
  
linux-rt-6.1.111-3.ph5.x86_64.rpm | size : 33M , sha256 : 1eb7c5cd6871f29e4ca14297ab098fc295a384fc5852b17c51040a1c324537ec , build time : Fri, 18 Oct 2024 03:52:23 UTC
  
linux-rt-devel-6.1.111-3.ph5.x86_64.rpm | size : 12M , sha256 : 8d0ba25b3cc2054f5ccf55e96907038b822216d0fc4c0e701f2299644768e6a3 , build time : Thu, 17 Oct 2024 23:20:41 UTC
  
linux-rt-docs-6.1.111-3.ph5.x86_64.rpm | size : 9.3M , sha256 : 1e7e028ee783064dc8878b95743864c3e80c077df4898a803874e7b0e878d46b , build time : Thu, 17 Oct 2024 23:20:41 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-4.0601111003.ph5.x86_64.rpm | size : 252K , sha256 : 48ec21e45e61468f6090bf9ab115f77d82dc0ca44b870e8616db32afffce498e , build time : Fri, 18 Oct 2024 00:23:43 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-4.0601111003.ph5.x86_64.rpm | size : 252K , sha256 : 5e411af3dcbdfdcb2d3e069b8acfc555479fdaa52643802f20ebb8947d86efdb , build time : Fri, 18 Oct 2024 00:23:43 UTC
  
linux-rt-drivers-intel-i40e-2.25.7-2.0601111003.ph5.x86_64.rpm | size : 260K , sha256 : e553299c35cc8f529f1f750c5db0cc85a73125395c5c962d66c090596d2f0111 , build time : Fri, 18 Oct 2024 00:23:43 UTC
  
linux-rt-drivers-intel-i40e-docs-2.22.18-4.0601111003.ph5.x86_64.rpm | size : 12K , sha256 : f8c598f0db551745baf84d09d38486441b85c3328e76ad382996d43e36bc98f0 , build time : Fri, 18 Oct 2024 00:23:43 UTC
  
linux-rt-drivers-intel-i40e-docs-2.23.17-4.0601111003.ph5.x86_64.rpm | size : 12K , sha256 : f291aec2ce6f310c79dd8c98809c9713b82fa5d8a461a78e00769e1c0050402a , build time : Fri, 18 Oct 2024 00:23:43 UTC
  
linux-rt-drivers-intel-i40e-docs-2.25.7-2.0601111003.ph5.x86_64.rpm | size : 12K , sha256 : 033a161866560255768df9ca7a7662275a90aff16ce9a4e6b042a6743cf9b22b , build time : Fri, 18 Oct 2024 00:23:43 UTC
  
linux-rt-drivers-intel-iavf-4.11.1-2.0601111003.ph5.x86_64.rpm | size : 108K , sha256 : ff0558af1c3248f288c3051bcbfccfca871846616e01d4600a0aeb77c9692c9c , build time : Fri, 18 Oct 2024 00:23:43 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.0601111003.ph5.x86_64.rpm | size : 84K , sha256 : e07119b190ee55be87524c310e80b46539c54d930ce7138c0b40a461ecf85dcd , build time : Fri, 18 Oct 2024 00:23:43 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-4.0601111003.ph5.x86_64.rpm | size : 96K , sha256 : 44e1c2edc03b70626df6358c3600f6462947874aad2123c08b6a8493b66b95a4 , build time : Fri, 18 Oct 2024 00:23:43 UTC
  
linux-rt-drivers-intel-iavf-4.9.5-4.0601111003.ph5.x86_64.rpm | size : 104K , sha256 : 7e02f8035ff2df693a7b39d0b516151df214eaf1b7496d4e6d3fa2c9b4770e7e , build time : Fri, 18 Oct 2024 00:23:43 UTC
  
linux-rt-drivers-intel-iavf-docs-4.11.1-2.0601111003.ph5.x86_64.rpm | size : 12K , sha256 : dd76a64be72ea2d8045b3fed39284fd71657ca2f01fb60a5439e7989f5e02a1f , build time : Fri, 18 Oct 2024 00:23:43 UTC
  
linux-rt-drivers-intel-iavf-docs-4.5.3-4.0601111003.ph5.x86_64.rpm | size : 12K , sha256 : 93541523ca2e6c6f85a8f1cb6425b29d568ac6136b09a0e4db2b560b76aef5d0 , build time : Fri, 18 Oct 2024 00:23:43 UTC
  
linux-rt-drivers-intel-iavf-docs-4.8.2-4.0601111003.ph5.x86_64.rpm | size : 12K , sha256 : 726980c439cff61d87744f330b83ea5db39a53cbf2462dbb051731b1f8004e5e , build time : Fri, 18 Oct 2024 00:23:43 UTC
  
linux-rt-drivers-intel-iavf-docs-4.9.5-4.0601111003.ph5.x86_64.rpm | size : 12K , sha256 : 09efd97dca4751e118eb1aaa19a8ee61bfb904368a0d1ba57794e9735f960c60 , build time : Fri, 18 Oct 2024 00:23:43 UTC
  
linux-rt-drivers-intel-ice-1.11.14-4.0601111003.ph5.x86_64.rpm | size : 464K , sha256 : b69bed2b26eda6c4ac6981182b845b11d4b4706475bd1949a8736ae20f62e17b , build time : Fri, 18 Oct 2024 00:24:34 UTC
  
linux-rt-drivers-intel-ice-1.12.7-4.0601111003.ph5.x86_64.rpm | size : 480K , sha256 : b7b1aabdf8d5a239393ca7f814460d6c6d8165c5bc3b47a5af293114ca1b748a , build time : Fri, 18 Oct 2024 00:24:54 UTC
  
linux-rt-drivers-intel-ice-1.13.7-4.0601111003.ph5.x86_64.rpm | size : 492K , sha256 : 9d9b79e705b2c308918727b3b2f21c1da6ac509103c6fc004a260c3959b360bb , build time : Fri, 18 Oct 2024 00:24:54 UTC
  
linux-rt-drivers-intel-ice-1.14.9-2.0601111003.ph5.x86_64.rpm | size : 500K , sha256 : 655efef42d44ec9de97043a47bb9741f2989942bf837becb3cced8289e732a21 , build time : Fri, 18 Oct 2024 00:24:54 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.0601111003.ph5.x86_64.rpm | size : 416K , sha256 : 0b184525cc083e58dd8c602f5586d79ccb24b1ecc62e4808fa6d86920c1179b8 , build time : Fri, 18 Oct 2024 00:25:00 UTC
  
linux-rt-drivers-intel-ice-docs-1.11.14-4.0601111003.ph5.x86_64.rpm | size : 12K , sha256 : 0af7418018378c2e1f946db6e7e5ae725b92509c5b955140105679a27ae83a4b , build time : Fri, 18 Oct 2024 00:24:34 UTC
  
linux-rt-drivers-intel-ice-docs-1.12.7-4.0601111003.ph5.x86_64.rpm | size : 12K , sha256 : 341a12f70108e03e83fe6ddada5ad3f0aa7234d2dd0fce962e3bddf9cc07f3d3 , build time : Fri, 18 Oct 2024 00:24:54 UTC
  
linux-rt-drivers-intel-ice-docs-1.13.7-4.0601111003.ph5.x86_64.rpm | size : 12K , sha256 : eedeeb368eee2f2f35b20d308c4f2df410761c7cf92ef79202722019c4c36bed , build time : Fri, 18 Oct 2024 00:24:54 UTC
  
linux-rt-drivers-intel-ice-docs-1.14.9-2.0601111003.ph5.x86_64.rpm | size : 48K , sha256 : 7c31b99c1bd99934617f95d4f9d2fc31281eb1d61cd92279447b6529431a4d26 , build time : Fri, 18 Oct 2024 00:24:54 UTC
  
linux-rt-drivers-intel-ice-docs-1.9.11-4.0601111003.ph5.x86_64.rpm | size : 12K , sha256 : 0c45727ee95c77610e2f81c0bfc3c01c6de70582350773f272dd481602eeb9e2 , build time : Fri, 18 Oct 2024 00:25:00 UTC
  
linux-rt-stalld-ebpf-plugin-6.1.111-3.ph5.x86_64.rpm | size : 96K , sha256 : 3bc374241b3f59a8054421b0cc03c5ae3a261a740ab781e49f503263ab444e55 , build time : Thu, 17 Oct 2024 23:20:41 UTC
  
linux-tools-6.1.111-3.ph5.x86_64.rpm | size : 2.2M , sha256 : 6e942fa0c295576e981bf5149f21c7d1299766f70df9f5a4382d64abdff11da7 , build time : Thu, 17 Oct 2024 23:20:23 UTC
