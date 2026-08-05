



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2025-5.0-91-0682
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2025-11-18
  
Affected Release: 5.0-91

## Details
  
Updates of ['linux', 'containerd', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2025-39990](https://nvd.nist.gov/vuln/detail/CVE-2025-39990)']
  
containerd - ['[CVE-2024-25621](https://nvd.nist.gov/vuln/detail/CVE-2024-25621)']
  
linux-esx - ['[CVE-2025-39990](https://nvd.nist.gov/vuln/detail/CVE-2025-39990)']

### Moderate
  
containerd - ['[CVE-2025-64329](https://nvd.nist.gov/vuln/detail/CVE-2025-64329)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-6.1.158-3.ph5.x86_64.rpm | size : 46M , sha256 : f628963dfdb36510d38f7a26a57814a8c2458e0a9e8edbc7bedec673de8251bd , build time : Tue, 18 Nov 2025 07:41:34 UTC
  
linux-devel-6.1.158-3.ph5.x86_64.rpm | size : 13M , sha256 : f52ab6469b5778761f487e07988db4e601c5333a09efdf5f33899d5f27c044c1 , build time : Tue, 18 Nov 2025 07:41:34 UTC
  
linux-docs-6.1.158-3.ph5.x86_64.rpm | size : 9.3M , sha256 : af61c4d8b61b8a7826a7283b4c90237a4a8a83a2577fdbf476b51ee8b3a37ae1 , build time : Tue, 18 Nov 2025 07:41:34 UTC
  
linux-drivers-gpu-6.1.158-3.ph5.x86_64.rpm | size : 5.2M , sha256 : 60917c080c6529b8645832ddc7a6d0d5d63ed82e976293b1075f7a88cde4ae01 , build time : Tue, 18 Nov 2025 07:41:34 UTC
  
linux-drivers-intel-i40e-2.22.18-9.0601158003.ph5.x86_64.rpm | size : 268K , sha256 : 568e427dc0dad6dcbf46bc700aeba96381654670394acc902852359ca9627885 , build time : Tue, 18 Nov 2025 08:43:40 UTC
  
linux-drivers-intel-i40e-docs-2.22.18-9.0601158003.ph5.x86_64.rpm | size : 12K , sha256 : 3864d035a897d1cdbcdcbca7c58a06ea54cd08a4d90497d6ad992c2b475ef3e2 , build time : Tue, 18 Nov 2025 08:43:40 UTC
  
linux-drivers-intel-iavf-4.9.5-8.0601158003.ph5.x86_64.rpm | size : 108K , sha256 : c0778bcd825a1adea0b7720728a1740a0255c70b0676c948827e1fe7fb771c73 , build time : Tue, 18 Nov 2025 08:43:39 UTC
  
linux-drivers-intel-iavf-docs-4.9.5-8.0601158003.ph5.x86_64.rpm | size : 12K , sha256 : b35010749102b7cbe14828542a60a234f94821964ae19a1dfea3a9ce10818f66 , build time : Tue, 18 Nov 2025 08:43:39 UTC
  
linux-drivers-intel-ice-1.13.7-8.0601158003.ph5.x86_64.rpm | size : 528K , sha256 : e093499445c4e6268497c516085646f547e7c895d16c2f42eeb61ce8f6d1055b , build time : Tue, 18 Nov 2025 08:43:40 UTC
  
linux-drivers-intel-ice-docs-1.13.7-8.0601158003.ph5.x86_64.rpm | size : 12K , sha256 : 8e1e34febc7ba9cd948b9ea2aafe9f1926ba23ba9827236cb7ee1c777029aab6 , build time : Tue, 18 Nov 2025 08:43:40 UTC
  
linux-drivers-sound-6.1.158-3.ph5.x86_64.rpm | size : 1012K , sha256 : 2062f6dede8fb30ac191f109e18ab9570e05607dae63f57935413eca5254a0a0 , build time : Tue, 18 Nov 2025 07:41:34 UTC
  
linux-esx-6.1.158-3.ph5.x86_64.rpm | size : 17M , sha256 : 9d9e92fb0f31c5b845e5aa686b56e44c7ffed559ca0132b35d49826483d00db6 , build time : Tue, 18 Nov 2025 07:41:33 UTC
  
linux-esx-devel-6.1.158-3.ph5.x86_64.rpm | size : 12M , sha256 : 17576fd060a1046c66f6050f27dbcffb6a16ccaa737f422120048a1789a2ec82 , build time : Tue, 18 Nov 2025 07:41:33 UTC
  
linux-esx-docs-6.1.158-3.ph5.x86_64.rpm | size : 9.3M , sha256 : f7cb3e00e1704d577c7abee8158212cc59e2d9f1eab33c4e2f46a386c21314c8 , build time : Tue, 18 Nov 2025 07:41:33 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-9.0601158003.ph5.x86_64.rpm | size : 232K , sha256 : fc84719b4fc4e9d1b92ee352b4451512d647b3d8a708fd2bc0b8d8e81ca579ca , build time : Tue, 18 Nov 2025 08:12:29 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-9.0601158003.ph5.x86_64.rpm | size : 12K , sha256 : 48d346faa65a3fdb41cf730862411e85209a27f042c545d5d4e94fed1d42afcf , build time : Tue, 18 Nov 2025 08:12:29 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-8.0601158003.ph5.x86_64.rpm | size : 96K , sha256 : da00cc0a9df5558498a8deed3649a493d04595dc559c106b769cc91bdf0acff3 , build time : Tue, 18 Nov 2025 08:12:29 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-8.0601158003.ph5.x86_64.rpm | size : 12K , sha256 : 8545b6f81f0abc0d4bd425b778b29eb3d357c29fdd706d6e70ddd364041f3d9b , build time : Tue, 18 Nov 2025 08:12:29 UTC
  
linux-esx-drivers-intel-ice-1.13.7-8.0601158003.ph5.x86_64.rpm | size : 456K , sha256 : 8cb6c93233f1196c599d21734808dcb0030694d451bb3bafa31c695abef254e7 , build time : Tue, 18 Nov 2025 08:13:21 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-8.0601158003.ph5.x86_64.rpm | size : 12K , sha256 : b8b9270c048bc83ea4f1ad89e19229cbad635349a7d79559b8f35d445c97d60c , build time : Tue, 18 Nov 2025 08:13:21 UTC
  
linux-python3-perf-6.1.158-3.ph5.x86_64.rpm | size : 216K , sha256 : a3390647f532a97d1f80e6494761647101d0ce139c21c62341b6a6eaaaec5c32 , build time : Tue, 18 Nov 2025 07:41:34 UTC
  
linux-rt-6.1.158-3.ph5.x86_64.rpm | size : 33M , sha256 : 88bb575615b1c0b62ddde613377ac8cf554b807a135c54e5e9cc65c4bfcc9c36 , build time : Tue, 18 Nov 2025 07:41:36 UTC
  
linux-rt-devel-6.1.158-3.ph5.x86_64.rpm | size : 12M , sha256 : 04ff88ae220f3340c3f4fe1b15c60901987c0a3bdbbf2b6ca74c4ef6ce5972cd , build time : Tue, 18 Nov 2025 07:41:36 UTC
  
linux-rt-docs-6.1.158-3.ph5.x86_64.rpm | size : 9.3M , sha256 : 37ba6f3c6a774693f055f8b9f97f5ce344cc15500c581f5b26923882c3527289 , build time : Tue, 18 Nov 2025 07:41:36 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-9.0601158003.ph5.x86_64.rpm | size : 252K , sha256 : 544fc2435f85c453828d23f2b69f291d7ab23621e6bbc71a684f56d8d7f0f9dd , build time : Tue, 18 Nov 2025 08:28:44 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-9.0601158003.ph5.x86_64.rpm | size : 256K , sha256 : 1b7127b717d92a64d67733c9ad904bdb81f98121aba338c876d825278b240e5a , build time : Tue, 18 Nov 2025 08:28:45 UTC
  
linux-rt-drivers-intel-i40e-2.25.7-7.0601158003.ph5.x86_64.rpm | size : 260K , sha256 : c35b09270830df98d8dfa14b9c28e15c5ef727648bd39936b39a7238edc13162 , build time : Tue, 18 Nov 2025 08:28:45 UTC
  
linux-rt-drivers-intel-i40e-docs-2.22.18-9.0601158003.ph5.x86_64.rpm | size : 12K , sha256 : 5a75447f9891119a6a81f16f0f12a38f59d1a99865dc51dba8f603e5fd4cb1b1 , build time : Tue, 18 Nov 2025 08:28:44 UTC
  
linux-rt-drivers-intel-i40e-docs-2.23.17-9.0601158003.ph5.x86_64.rpm | size : 12K , sha256 : 796545fc06c51f783f766a5e0750d3f5df79135fd9f6fe9696b3dd7fe9b2b1fc , build time : Tue, 18 Nov 2025 08:28:45 UTC
  
linux-rt-drivers-intel-i40e-docs-2.25.7-7.0601158003.ph5.x86_64.rpm | size : 12K , sha256 : e6c38e39f38da2f3a81d156e38313b939820ad9475c052e07152534617241356 , build time : Tue, 18 Nov 2025 08:28:45 UTC
  
linux-rt-drivers-intel-iavf-4.11.1-6.0601158003.ph5.x86_64.rpm | size : 108K , sha256 : 5b65b8c3151d9ec31190ad1f32a622a0012e7e1ba1c8825dea4bb4ce622f5e49 , build time : Tue, 18 Nov 2025 08:29:48 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-8.0601158003.ph5.x86_64.rpm | size : 88K , sha256 : 04f14d56d6724d575d5fced882b8b1782ec30e128a51cb05e6d0ccdef3cc2e2b , build time : Tue, 18 Nov 2025 08:29:49 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-8.0601158003.ph5.x86_64.rpm | size : 100K , sha256 : c492793de6048f1aabaf7ec180891ff226086811d892e534dba70c57eff2f1f5 , build time : Tue, 18 Nov 2025 08:29:53 UTC
  
linux-rt-drivers-intel-iavf-4.9.5-8.0601158003.ph5.x86_64.rpm | size : 104K , sha256 : d2c61ede3ab2fe94e9b912e638e7abd3b14af8f2cac9cbb710afbb47f02b64fc , build time : Tue, 18 Nov 2025 08:30:41 UTC
  
linux-rt-drivers-intel-iavf-docs-4.11.1-6.0601158003.ph5.x86_64.rpm | size : 12K , sha256 : 9606f737a43e509a6eda0e9b3a0b6889ef6ea46d3e46aa760acdd1a2e551a6fe , build time : Tue, 18 Nov 2025 08:29:48 UTC
  
linux-rt-drivers-intel-iavf-docs-4.5.3-8.0601158003.ph5.x86_64.rpm | size : 12K , sha256 : 0ad9a6f2e4d5f6cf67ec4c43c60739f83858f4ac5fdcbe47d875e99c00396325 , build time : Tue, 18 Nov 2025 08:29:49 UTC
  
linux-rt-drivers-intel-iavf-docs-4.8.2-8.0601158003.ph5.x86_64.rpm | size : 12K , sha256 : 8c72e2b9df1e5f2bc26817fe2616b87697bb28d9bcbbff8be233752051d7c259 , build time : Tue, 18 Nov 2025 08:29:53 UTC
  
linux-rt-drivers-intel-iavf-docs-4.9.5-8.0601158003.ph5.x86_64.rpm | size : 12K , sha256 : e3e228f2f8020894ba27374439ba3266aa4616781caa90ff8f24e2b1325fbfb6 , build time : Tue, 18 Nov 2025 08:30:41 UTC
  
linux-rt-drivers-intel-ice-1.11.14-8.0601158003.ph5.x86_64.rpm | size : 464K , sha256 : c76b1d60b91af4a6fe6717dfeb2944660d25ea78617ea021220ce3faf6ab2b04 , build time : Tue, 18 Nov 2025 08:30:43 UTC
  
linux-rt-drivers-intel-ice-1.12.7-8.0601158003.ph5.x86_64.rpm | size : 480K , sha256 : 20636887ce15ef4da3d77db0a27b2e2cf7e02a86a568d8bccea2db2ef3f67e36 , build time : Tue, 18 Nov 2025 08:30:49 UTC
  
linux-rt-drivers-intel-ice-1.13.7-8.0601158003.ph5.x86_64.rpm | size : 492K , sha256 : a5c35a7a80fc12a9d92c60c47284e5e9c71beb9a2ed9d56fc8d4fd8082d2670f , build time : Tue, 18 Nov 2025 08:31:39 UTC
  
linux-rt-drivers-intel-ice-1.14.9-6.0601158003.ph5.x86_64.rpm | size : 500K , sha256 : 40c1cc45457e8859d9626b5e40b25308a6abfe2065945fe7dd6aa69981659b43 , build time : Tue, 18 Nov 2025 08:32:05 UTC
  
linux-rt-drivers-intel-ice-1.9.11-8.0601158003.ph5.x86_64.rpm | size : 420K , sha256 : 909efc725050fccecd99138afdd18a1e6a0965fc21f22df910acd071da90ec67 , build time : Tue, 18 Nov 2025 08:32:15 UTC
  
linux-rt-drivers-intel-ice-docs-1.11.14-8.0601158003.ph5.x86_64.rpm | size : 12K , sha256 : daaaea6058fe7349d15bf321a0afc1598602f5ee6198bbd3ab3684583872b58a , build time : Tue, 18 Nov 2025 08:30:43 UTC
  
linux-rt-drivers-intel-ice-docs-1.12.7-8.0601158003.ph5.x86_64.rpm | size : 12K , sha256 : ca854b2e2c6fbdc228af536286ee439c2fe8d820cc661c7192c07202de20ae13 , build time : Tue, 18 Nov 2025 08:30:49 UTC
  
linux-rt-drivers-intel-ice-docs-1.13.7-8.0601158003.ph5.x86_64.rpm | size : 12K , sha256 : 4d5ae96322fead130fe5deaef83cfdd06bdcbd2b1b241f138673bb45efe343b6 , build time : Tue, 18 Nov 2025 08:31:39 UTC
  
linux-rt-drivers-intel-ice-docs-1.14.9-6.0601158003.ph5.x86_64.rpm | size : 52K , sha256 : 7d0760d7653dbcc2ed1205bc1f66d3f2edc94f01b5ba6c95bb530d6ae55821bd , build time : Tue, 18 Nov 2025 08:32:05 UTC
  
linux-rt-drivers-intel-ice-docs-1.9.11-8.0601158003.ph5.x86_64.rpm | size : 12K , sha256 : 0c2054fdd7371ac764d16f20f4812fc6f7b4fb14e9d8297fd011f384e8fb136e , build time : Tue, 18 Nov 2025 08:32:15 UTC
  
linux-rt-stalld-ebpf-plugin-6.1.158-3.ph5.x86_64.rpm | size : 80K , sha256 : 70345bb6694272b61e3f55b38051c004582fcf061f2a6eb6be6c899538621feb , build time : Tue, 18 Nov 2025 07:41:36 UTC
  
linux-tools-6.1.158-3.ph5.x86_64.rpm | size : 2.1M , sha256 : 1e0dd1f813175503481a4035d87b8288b714d23d5c2c93dce110c87f0c0f7d08 , build time : Tue, 18 Nov 2025 07:41:34 UTC
  
containerd-2.1.5-1.ph5.x86_64.rpm | size : 18M , sha256 : 9f616d5f449eb27e5b3252204d3e708ba9078357187ebf566fb942529ed50273 , build time : Tue, 18 Nov 2025 07:41:11 UTC
  
containerd-doc-2.1.5-1.ph5.x86_64.rpm | size : 24K , sha256 : 04b4288f8c957f2955e59e19e9499b9ac82b0bb7ac206c0023872a495e77a286 , build time : Tue, 18 Nov 2025 07:41:11 UTC
  
containerd-extras-2.1.5-1.ph5.x86_64.rpm | size : 8.5M , sha256 : 5d2a4a90602b122ae8c8fd57c851c803795cf33e48e4ae3fe38ea29ff3ec767a , build time : Tue, 18 Nov 2025 07:41:11 UTC
  
linux-esx-6.1.158-3.ph5.x86_64.rpm | size : 17M , sha256 : 9d9e92fb0f31c5b845e5aa686b56e44c7ffed559ca0132b35d49826483d00db6 , build time : Tue, 18 Nov 2025 07:41:33 UTC
  
linux-esx-devel-6.1.158-3.ph5.x86_64.rpm | size : 12M , sha256 : 17576fd060a1046c66f6050f27dbcffb6a16ccaa737f422120048a1789a2ec82 , build time : Tue, 18 Nov 2025 07:41:33 UTC
  
linux-esx-docs-6.1.158-3.ph5.x86_64.rpm | size : 9.3M , sha256 : f7cb3e00e1704d577c7abee8158212cc59e2d9f1eab33c4e2f46a386c21314c8 , build time : Tue, 18 Nov 2025 07:41:33 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-9.0601158003.ph5.x86_64.rpm | size : 232K , sha256 : fc84719b4fc4e9d1b92ee352b4451512d647b3d8a708fd2bc0b8d8e81ca579ca , build time : Tue, 18 Nov 2025 08:12:29 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-9.0601158003.ph5.x86_64.rpm | size : 12K , sha256 : 48d346faa65a3fdb41cf730862411e85209a27f042c545d5d4e94fed1d42afcf , build time : Tue, 18 Nov 2025 08:12:29 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-8.0601158003.ph5.x86_64.rpm | size : 96K , sha256 : da00cc0a9df5558498a8deed3649a493d04595dc559c106b769cc91bdf0acff3 , build time : Tue, 18 Nov 2025 08:12:29 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-8.0601158003.ph5.x86_64.rpm | size : 12K , sha256 : 8545b6f81f0abc0d4bd425b778b29eb3d357c29fdd706d6e70ddd364041f3d9b , build time : Tue, 18 Nov 2025 08:12:29 UTC
  
linux-esx-drivers-intel-ice-1.13.7-8.0601158003.ph5.x86_64.rpm | size : 456K , sha256 : 8cb6c93233f1196c599d21734808dcb0030694d451bb3bafa31c695abef254e7 , build time : Tue, 18 Nov 2025 08:13:21 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-8.0601158003.ph5.x86_64.rpm | size : 12K , sha256 : b8b9270c048bc83ea4f1ad89e19229cbad635349a7d79559b8f35d445c97d60c , build time : Tue, 18 Nov 2025 08:13:21 UTC
