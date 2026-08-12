



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-5.0-91-0418
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2024-12-06
  
Affected Release: 5.0-91

## Details
  
Updates of ['linux', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2024-50055](https://nvd.nist.gov/vuln/detail/CVE-2024-50055)']
  
linux-esx - ['[CVE-2024-50055](https://nvd.nist.gov/vuln/detail/CVE-2024-50055)']

### Moderate
  
linux - ['[CVE-2024-50018](https://nvd.nist.gov/vuln/detail/CVE-2024-50018)', '[CVE-2024-50014](https://nvd.nist.gov/vuln/detail/CVE-2024-50014)']
  
linux-esx - ['[CVE-2024-50014](https://nvd.nist.gov/vuln/detail/CVE-2024-50014)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-6.1.118-5.ph5.x86_64.rpm | size : 47M , sha256 : e5e632c7c21f72852128111953251db017d34f2858ec458d2c5d7654ce753e94 , build time : Fri, 06 Dec 2024 03:59:11 UTC
  
linux-devel-6.1.118-5.ph5.x86_64.rpm | size : 13M , sha256 : f76f75099410d800b9b422b98457ef0bfd86ca428a6715b6b4f15569e5c5317b , build time : Fri, 06 Dec 2024 02:38:52 UTC
  
linux-docs-6.1.118-5.ph5.x86_64.rpm | size : 9.3M , sha256 : 4f22816c440723a5019681f8d3ae47a18688ff15fef8450147f2c1befa0ffbd2 , build time : Fri, 06 Dec 2024 02:38:52 UTC
  
linux-drivers-gpu-6.1.118-5.ph5.x86_64.rpm | size : 6.0M , sha256 : 4a55e7e759b9c13c7d6d6d764977aec3265e41ccc93e8182f298175bb3fb5e53 , build time : Fri, 06 Dec 2024 02:38:52 UTC
  
linux-drivers-intel-i40e-2.22.18-4.0601118005.ph5.x86_64.rpm | size : 268K , sha256 : 785bc4b693fdf9146d960db4c00fa4d3291243ac9ee73a0570d0b97e1a5c0bee , build time : Fri, 06 Dec 2024 03:43:56 UTC
  
linux-drivers-intel-i40e-docs-2.22.18-4.0601118005.ph5.x86_64.rpm | size : 12K , sha256 : d870cf8c2463dee8123640a52bd58afe9609942dfde9991ee72d5204cac0315f , build time : Fri, 06 Dec 2024 03:43:56 UTC
  
linux-drivers-intel-iavf-4.9.5-4.0601118005.ph5.x86_64.rpm | size : 108K , sha256 : af9f64cd703a4164fcc15a39f373827b1f064dfa3a5178044732f8f372878433 , build time : Fri, 06 Dec 2024 03:43:56 UTC
  
linux-drivers-intel-iavf-docs-4.9.5-4.0601118005.ph5.x86_64.rpm | size : 12K , sha256 : 569df109762bb48e820dcd208de3325f6ad6ab479d82a9d55e0e6268619ba587 , build time : Fri, 06 Dec 2024 03:43:56 UTC
  
linux-drivers-intel-ice-1.13.7-4.0601118005.ph5.x86_64.rpm | size : 528K , sha256 : da4271450523f2459df43b7d7849c860c582be7ed49458078b78bc8778effa0f , build time : Fri, 06 Dec 2024 03:43:56 UTC
  
linux-drivers-intel-ice-docs-1.13.7-4.0601118005.ph5.x86_64.rpm | size : 12K , sha256 : 8346b1f3fdb6eb239b03df765c09413adc527bec7f9120fdf9c4cd23dd304c1b , build time : Fri, 06 Dec 2024 03:43:56 UTC
  
linux-drivers-sound-6.1.118-5.ph5.x86_64.rpm | size : 1000K , sha256 : 2cd5c271c51a53a6571808b7984886dc107d34fa6c1274426227fdd4c665214a , build time : Fri, 06 Dec 2024 02:38:52 UTC
  
linux-esx-6.1.118-4.ph5.x86_64.rpm | size : 16M , sha256 : 539d20117e463cae1da0dfeedd0c86999a3bfd4b970b667d7d6ce8434c2d4011 , build time : Fri, 06 Dec 2024 04:00:40 UTC
  
linux-esx-devel-6.1.118-4.ph5.x86_64.rpm | size : 12M , sha256 : b9ba1c00863963dbb9447e15c90b5827a6c720ab6da6b1b9ea470124c53c38d8 , build time : Fri, 06 Dec 2024 02:38:47 UTC
  
linux-esx-docs-6.1.118-4.ph5.x86_64.rpm | size : 9.3M , sha256 : 3f64de89be6ab87613708fc7f048027bf973c21eab3fc797fe5ebfc79803d187 , build time : Fri, 06 Dec 2024 02:38:47 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-4.0601118004.ph5.x86_64.rpm | size : 228K , sha256 : 498515b184393d1b3e6137d611501a065b5129957d65798d4642f02a052cbf33 , build time : Fri, 06 Dec 2024 03:09:53 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-4.0601118004.ph5.x86_64.rpm | size : 12K , sha256 : 37e90d3f5ac3fee4f201d86fc17b93c99c1615d871fd1d586caaa4c54e654390 , build time : Fri, 06 Dec 2024 03:09:53 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-4.0601118004.ph5.x86_64.rpm | size : 96K , sha256 : d04df5b953af4097b63fa5d8763b59a4d19154f0c96c987282044949961faa0c , build time : Fri, 06 Dec 2024 03:09:53 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-4.0601118004.ph5.x86_64.rpm | size : 12K , sha256 : aed1854b10ae346387cd0e8f65a8bc5b2fb52e23223b58a06c84a97f7b4159d9 , build time : Fri, 06 Dec 2024 03:09:53 UTC
  
linux-esx-drivers-intel-ice-1.13.7-4.0601118004.ph5.x86_64.rpm | size : 456K , sha256 : 9fae930e7e4ff576b22ecb1952685672854c5d17def06aa3937c07d0ead7ad75 , build time : Fri, 06 Dec 2024 03:09:53 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-4.0601118004.ph5.x86_64.rpm | size : 12K , sha256 : bf7aefac12eef5b1c3f7f821efddd8ee384c8f3bef13606c421925d92783a059 , build time : Fri, 06 Dec 2024 03:09:53 UTC
  
linux-python3-perf-6.1.118-5.ph5.x86_64.rpm | size : 208K , sha256 : f768e0e203702f2ef93a3f0b26b2f45feeeb4c808fa6e60683bb61c45304fbf9 , build time : Fri, 06 Dec 2024 02:38:52 UTC
  
linux-rt-6.1.118-3.ph5.x86_64.rpm | size : 33M , sha256 : aace3b2c038740acaa1f87a5335245ead26c0af88e5c2689bb62725f8f35cd37 , build time : Fri, 06 Dec 2024 03:59:54 UTC
  
linux-rt-devel-6.1.118-3.ph5.x86_64.rpm | size : 12M , sha256 : df4f9a23cbde44fc94d0eaf403f2cf7d70e3b548a662ba9763cbab271ac0a0cf , build time : Fri, 06 Dec 2024 02:39:14 UTC
  
linux-rt-docs-6.1.118-3.ph5.x86_64.rpm | size : 9.3M , sha256 : e2870b948ad9cea0cd03489191dbbfd79af7fc31ecea36ff6f87a8242d731a0b , build time : Fri, 06 Dec 2024 02:39:14 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-4.0601118003.ph5.x86_64.rpm | size : 252K , sha256 : 4328de7d771e8a89460e745b848a3232b16ef64b675d66edcd2ba699952ea0bf , build time : Fri, 06 Dec 2024 03:29:35 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-4.0601118003.ph5.x86_64.rpm | size : 256K , sha256 : aa8130d2da2ce074705910a4af97606a16c956a69de23dfdee85b4b9cbdaf6e4 , build time : Fri, 06 Dec 2024 03:29:35 UTC
  
linux-rt-drivers-intel-i40e-2.25.7-2.0601118003.ph5.x86_64.rpm | size : 260K , sha256 : 0fae070ec34de4618149f6ba3693281255d005af825fb68a541785ea9b4e1886 , build time : Fri, 06 Dec 2024 03:29:35 UTC
  
linux-rt-drivers-intel-i40e-docs-2.22.18-4.0601118003.ph5.x86_64.rpm | size : 12K , sha256 : 55fa8d5505f7cd5b78570acbd1434077f8af9b498b0bab922016a21ccf65a38a , build time : Fri, 06 Dec 2024 03:29:35 UTC
  
linux-rt-drivers-intel-i40e-docs-2.23.17-4.0601118003.ph5.x86_64.rpm | size : 12K , sha256 : 7ac3287019c655d8dd38cce89fdccc2759bddd2deb308f352c1e21cb58da6085 , build time : Fri, 06 Dec 2024 03:29:35 UTC
  
linux-rt-drivers-intel-i40e-docs-2.25.7-2.0601118003.ph5.x86_64.rpm | size : 12K , sha256 : 6f43fecb98d56b279d16567cfd2242247c4be8e6b12e7ad8e77a843c23ebcb23 , build time : Fri, 06 Dec 2024 03:29:35 UTC
  
linux-rt-drivers-intel-iavf-4.11.1-2.0601118003.ph5.x86_64.rpm | size : 108K , sha256 : 52c70b1f9b14b55d3935831b3826d6228c397bfe8b37450d6c84d7cfe6c768d0 , build time : Fri, 06 Dec 2024 03:29:35 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.0601118003.ph5.x86_64.rpm | size : 84K , sha256 : faf3d1539c472a3f1196250301c527c8d0934d43633bfa7a68b2ba86f729ce6c , build time : Fri, 06 Dec 2024 03:29:35 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-4.0601118003.ph5.x86_64.rpm | size : 96K , sha256 : db5641c208249e718dc37e94b6a80b3f121107c6e6af3bff224d8303515a9016 , build time : Fri, 06 Dec 2024 03:29:35 UTC
  
linux-rt-drivers-intel-iavf-4.9.5-4.0601118003.ph5.x86_64.rpm | size : 100K , sha256 : f3e902eaa573f1adf186bfd94b30538896ecd74a531bab026ee161ec0adea604 , build time : Fri, 06 Dec 2024 03:29:35 UTC
  
linux-rt-drivers-intel-iavf-docs-4.11.1-2.0601118003.ph5.x86_64.rpm | size : 12K , sha256 : 945f7ed244bac1894cccbae43da28fa11224c7cca7a445aaa0c60688ac50b809 , build time : Fri, 06 Dec 2024 03:29:35 UTC
  
linux-rt-drivers-intel-iavf-docs-4.5.3-4.0601118003.ph5.x86_64.rpm | size : 12K , sha256 : c4e0307ca8c97f5ad196c2a4cdd833d600340b817e736da7eab81c1367efb9f0 , build time : Fri, 06 Dec 2024 03:29:35 UTC
  
linux-rt-drivers-intel-iavf-docs-4.8.2-4.0601118003.ph5.x86_64.rpm | size : 12K , sha256 : cc73af6e5ecb702f53c7b31623eb030c60ce9474a924da61cba83be4f218a329 , build time : Fri, 06 Dec 2024 03:29:35 UTC
  
linux-rt-drivers-intel-iavf-docs-4.9.5-4.0601118003.ph5.x86_64.rpm | size : 12K , sha256 : ffb558cb41d1c45ea0e3581d073ebfd26677bca443ac6232e04a6c65ce87bce3 , build time : Fri, 06 Dec 2024 03:29:35 UTC
  
linux-rt-drivers-intel-ice-1.11.14-4.0601118003.ph5.x86_64.rpm | size : 464K , sha256 : 07f2b5e0331bc02e9afe4c542b09848bcf6f69456d0fc7c193c98fdce5261965 , build time : Fri, 06 Dec 2024 03:30:19 UTC
  
linux-rt-drivers-intel-ice-1.12.7-4.0601118003.ph5.x86_64.rpm | size : 480K , sha256 : eb0010fa2c6892e923fb90af542d9aef2a8e5817f1f60d3fe74e208cb43d6002 , build time : Fri, 06 Dec 2024 03:30:41 UTC
  
linux-rt-drivers-intel-ice-1.13.7-4.0601118003.ph5.x86_64.rpm | size : 492K , sha256 : cae15568535587e19027f7cfb9d61d6f482e17cd5f531feeeb9eb3eb5b807e10 , build time : Fri, 06 Dec 2024 03:30:41 UTC
  
linux-rt-drivers-intel-ice-1.14.9-2.0601118003.ph5.x86_64.rpm | size : 500K , sha256 : 8e2948de7209800b0fbed63d7df1294a6c31a37a17abb41fdad8a23d4f674cf0 , build time : Fri, 06 Dec 2024 03:30:41 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.0601118003.ph5.x86_64.rpm | size : 416K , sha256 : de8295a27f78f9b526458c6473477d7d6608038821d3b8bf2737cab030a9a686 , build time : Fri, 06 Dec 2024 03:30:51 UTC
  
linux-rt-drivers-intel-ice-docs-1.11.14-4.0601118003.ph5.x86_64.rpm | size : 12K , sha256 : bf951821f38e5423cc88c24a791a53152a5dbdf9f924a3625e4eeb6bc3f6b642 , build time : Fri, 06 Dec 2024 03:30:19 UTC
  
linux-rt-drivers-intel-ice-docs-1.12.7-4.0601118003.ph5.x86_64.rpm | size : 12K , sha256 : 8e008c80df5148d51c82198b59eed03f64d7be432af275fe942e93482dce2e8d , build time : Fri, 06 Dec 2024 03:30:41 UTC
  
linux-rt-drivers-intel-ice-docs-1.13.7-4.0601118003.ph5.x86_64.rpm | size : 12K , sha256 : 9df2dafcebc9572e01f79e3a9f9c5df9888a5a7c4c60c750e53560c8dd7ab34c , build time : Fri, 06 Dec 2024 03:30:41 UTC
  
linux-rt-drivers-intel-ice-docs-1.14.9-2.0601118003.ph5.x86_64.rpm | size : 48K , sha256 : 657dc3d05fa269baea5bdda92d5398b11956eb2377e158ad2a9196a22df951c0 , build time : Fri, 06 Dec 2024 03:30:41 UTC
  
linux-rt-drivers-intel-ice-docs-1.9.11-4.0601118003.ph5.x86_64.rpm | size : 12K , sha256 : 829a7baf8d1efa870b24329860f309aad80e069787fd5f0001bda817121b6fd7 , build time : Fri, 06 Dec 2024 03:30:51 UTC
  
linux-rt-stalld-ebpf-plugin-6.1.118-3.ph5.x86_64.rpm | size : 96K , sha256 : e80779e2b80495503264e34f7a3f032ffde28ef1cf522b265f39d4a10ace8293 , build time : Fri, 06 Dec 2024 02:39:14 UTC
  
linux-tools-6.1.118-5.ph5.x86_64.rpm | size : 2.1M , sha256 : 76df1df663f02a0a5f87575e5277954a1f5d8c9e5f2474c0d62f54a815d55df8 , build time : Fri, 06 Dec 2024 02:38:52 UTC
  
linux-esx-6.1.118-4.ph5.x86_64.rpm | size : 16M , sha256 : 539d20117e463cae1da0dfeedd0c86999a3bfd4b970b667d7d6ce8434c2d4011 , build time : Fri, 06 Dec 2024 04:00:40 UTC
  
linux-esx-devel-6.1.118-4.ph5.x86_64.rpm | size : 12M , sha256 : b9ba1c00863963dbb9447e15c90b5827a6c720ab6da6b1b9ea470124c53c38d8 , build time : Fri, 06 Dec 2024 02:38:47 UTC
  
linux-esx-docs-6.1.118-4.ph5.x86_64.rpm | size : 9.3M , sha256 : 3f64de89be6ab87613708fc7f048027bf973c21eab3fc797fe5ebfc79803d187 , build time : Fri, 06 Dec 2024 02:38:47 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-4.0601118004.ph5.x86_64.rpm | size : 228K , sha256 : 498515b184393d1b3e6137d611501a065b5129957d65798d4642f02a052cbf33 , build time : Fri, 06 Dec 2024 03:09:53 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-4.0601118004.ph5.x86_64.rpm | size : 12K , sha256 : 37e90d3f5ac3fee4f201d86fc17b93c99c1615d871fd1d586caaa4c54e654390 , build time : Fri, 06 Dec 2024 03:09:53 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-4.0601118004.ph5.x86_64.rpm | size : 96K , sha256 : d04df5b953af4097b63fa5d8763b59a4d19154f0c96c987282044949961faa0c , build time : Fri, 06 Dec 2024 03:09:53 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-4.0601118004.ph5.x86_64.rpm | size : 12K , sha256 : aed1854b10ae346387cd0e8f65a8bc5b2fb52e23223b58a06c84a97f7b4159d9 , build time : Fri, 06 Dec 2024 03:09:53 UTC
  
linux-esx-drivers-intel-ice-1.13.7-4.0601118004.ph5.x86_64.rpm | size : 456K , sha256 : 9fae930e7e4ff576b22ecb1952685672854c5d17def06aa3937c07d0ead7ad75 , build time : Fri, 06 Dec 2024 03:09:53 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-4.0601118004.ph5.x86_64.rpm | size : 12K , sha256 : bf7aefac12eef5b1c3f7f821efddd8ee384c8f3bef13606c421925d92783a059 , build time : Fri, 06 Dec 2024 03:09:53 UTC
