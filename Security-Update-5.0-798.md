



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2026-5.0-0798
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2026-03-27
  
Affected Release: 5.0

## Details
  
Updates of ['linux-esx', 'apache-tomcat9', 'linux', 'apache-tomcat10'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-esx - ['[CVE-2026-23268](https://nvd.nist.gov/vuln/detail/CVE-2026-23268)']
  
apache-tomcat9 - ['[CVE-2026-24734](https://nvd.nist.gov/vuln/detail/CVE-2026-24734)']
  
linux - ['[CVE-2026-23268](https://nvd.nist.gov/vuln/detail/CVE-2026-23268)']
  
apache-tomcat10 - ['[CVE-2026-24734](https://nvd.nist.gov/vuln/detail/CVE-2026-24734)']

### Moderate
  
linux-esx - ['[CVE-2026-23277](https://nvd.nist.gov/vuln/detail/CVE-2026-23277)']
  
linux - ['[CVE-2026-23277](https://nvd.nist.gov/vuln/detail/CVE-2026-23277)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-esx', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-esx-6.1.166-2.ph5.x86_64.rpm | size : 17M , sha256 : 6e070e1df7a2ec79b6bf3fd18d08199cb9bc28cd7e4a5fd88d6c23d13076cc6a , build time : Fri, 27 Mar 2026 07:49:35 UTC
  
linux-esx-devel-6.1.166-2.ph5.x86_64.rpm | size : 12M , sha256 : 4e309bb6d765f62b6f6cd0837e1a2e41f16d8acfea13b3351ea14d0893b2c3ac , build time : Fri, 27 Mar 2026 07:49:35 UTC
  
linux-esx-docs-6.1.166-2.ph5.x86_64.rpm | size : 9.3M , sha256 : 2867fbff149da61209b287c6905f8b2567a660c900dbbc832719562e0c70658d , build time : Fri, 27 Mar 2026 07:49:35 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-10.0601166002.ph5.x86_64.rpm | size : 228K , sha256 : fe631bc7a3ade91ed2b156dbb2d79f26644b12a710960146b210ba1178ce46a2 , build time : Fri, 27 Mar 2026 08:24:25 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-10.0601166002.ph5.x86_64.rpm | size : 12K , sha256 : 3c930c811da5a4d4b51ac67c58a4ae3e8c7d014c380b9c0cfad4f3f6acf71baa , build time : Fri, 27 Mar 2026 08:24:25 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-9.0601166002.ph5.x86_64.rpm | size : 96K , sha256 : e2b985ee599002f2e844154bd7242ed9998dca355d9424769181b3f85a48e810 , build time : Fri, 27 Mar 2026 08:24:31 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-9.0601166002.ph5.x86_64.rpm | size : 12K , sha256 : 8fc7ee792d222ab0d4dbda710c9ce13edaf8c2be37b184aa2d9c7366d3e77583 , build time : Fri, 27 Mar 2026 08:24:31 UTC
  
linux-esx-drivers-intel-ice-1.13.7-9.0601166002.ph5.x86_64.rpm | size : 456K , sha256 : 7d6712c4cf8bfd4760fa43d8a22dd04a91348e24ae9946a56a8b39c566cee351 , build time : Fri, 27 Mar 2026 08:24:20 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-9.0601166002.ph5.x86_64.rpm | size : 12K , sha256 : 9700368f695df7cb870fddbf05331b9c19479231173a259dada32d24851ccbc6 , build time : Fri, 27 Mar 2026 08:24:20 UTC
  
apache-tomcat9-9.0.116-1.ph5.noarch.rpm | size : 9.2M , sha256 : 3a316cc347c12b6ba56215dec140c01ddb55f8862582baf7281de97ddf30eb36 , build time : Fri, 27 Mar 2026 07:49:52 UTC
  
apache-tomcat9-webapps-9.0.116-1.ph5.noarch.rpm | size : 96K , sha256 : 1c13fb34aefc55be32826562b1c59e163d4ee1a73ce23d7ed560161984dc1087 , build time : Fri, 27 Mar 2026 07:49:52 UTC
  
linux-6.1.166-2.ph5.x86_64.rpm | size : 46M , sha256 : 1f13fa8e64914d426f138d6129965142a8553ea104cbe6c946a49474fab25f61 , build time : Fri, 27 Mar 2026 07:49:58 UTC
  
linux-devel-6.1.166-2.ph5.x86_64.rpm | size : 13M , sha256 : f7303ffa411755f1eaa761418dd619d78200aec8399593fc5bfb7ab7e0a9daa8 , build time : Fri, 27 Mar 2026 07:49:58 UTC
  
linux-docs-6.1.166-2.ph5.x86_64.rpm | size : 9.3M , sha256 : bc0087f58fc2341e65ff9cf4bcefaf4abd3841a4d1036bf213fa5183c164ece2 , build time : Fri, 27 Mar 2026 07:49:58 UTC
  
linux-drivers-gpu-6.1.166-2.ph5.x86_64.rpm | size : 5.2M , sha256 : f04be7ef63cb58bf7e5aa5c4181caa8de148539c3c5aabcff92786b04677cd10 , build time : Fri, 27 Mar 2026 07:49:58 UTC
  
linux-drivers-intel-i40e-2.22.18-10.0601166002.ph5.x86_64.rpm | size : 268K , sha256 : 2897ecbbd99a1e3b62a0a48cf9b7d9ce4efa41a1692b31390c9854aafa4ff642 , build time : Fri, 27 Mar 2026 08:53:27 UTC
  
linux-drivers-intel-i40e-docs-2.22.18-10.0601166002.ph5.x86_64.rpm | size : 12K , sha256 : 9b29c757c066950c4577d5dfcf17ccdec0f3de7d6b1fabf2fbc489056301695b , build time : Fri, 27 Mar 2026 08:53:27 UTC
  
linux-drivers-intel-iavf-4.9.5-9.0601166002.ph5.x86_64.rpm | size : 108K , sha256 : 4054c01d953e7b5fb646e6503b1dde721fd6d22fb4eb18c26a4b21f2bd066795 , build time : Fri, 27 Mar 2026 08:53:20 UTC
  
linux-drivers-intel-iavf-docs-4.9.5-9.0601166002.ph5.x86_64.rpm | size : 12K , sha256 : e1b60a002f63da65d043204b79eb720b90c100e1dfddf2f159ffe42255d9e5ea , build time : Fri, 27 Mar 2026 08:53:20 UTC
  
linux-drivers-intel-ice-1.13.7-9.0601166002.ph5.x86_64.rpm | size : 524K , sha256 : 4b6e326e251e0216360f5b49e576c6421bdfe335d98ae05f65ee93b96e8e77ff , build time : Fri, 27 Mar 2026 08:53:11 UTC
  
linux-drivers-intel-ice-docs-1.13.7-9.0601166002.ph5.x86_64.rpm | size : 12K , sha256 : 1993633de1be12475ffbc2c5a34f496481b382d9ef89fdc60609e15e3b2a4acd , build time : Fri, 27 Mar 2026 08:53:11 UTC
  
linux-drivers-sound-6.1.166-2.ph5.x86_64.rpm | size : 1016K , sha256 : e62479ae20d45e642139a57a8baed6f049cf22c044d9da996bc4d672890b16ff , build time : Fri, 27 Mar 2026 07:49:58 UTC
  
linux-esx-6.1.166-2.ph5.x86_64.rpm | size : 17M , sha256 : 6e070e1df7a2ec79b6bf3fd18d08199cb9bc28cd7e4a5fd88d6c23d13076cc6a , build time : Fri, 27 Mar 2026 07:49:35 UTC
  
linux-esx-devel-6.1.166-2.ph5.x86_64.rpm | size : 12M , sha256 : 4e309bb6d765f62b6f6cd0837e1a2e41f16d8acfea13b3351ea14d0893b2c3ac , build time : Fri, 27 Mar 2026 07:49:35 UTC
  
linux-esx-docs-6.1.166-2.ph5.x86_64.rpm | size : 9.3M , sha256 : 2867fbff149da61209b287c6905f8b2567a660c900dbbc832719562e0c70658d , build time : Fri, 27 Mar 2026 07:49:35 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-10.0601166002.ph5.x86_64.rpm | size : 228K , sha256 : fe631bc7a3ade91ed2b156dbb2d79f26644b12a710960146b210ba1178ce46a2 , build time : Fri, 27 Mar 2026 08:24:25 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-10.0601166002.ph5.x86_64.rpm | size : 12K , sha256 : 3c930c811da5a4d4b51ac67c58a4ae3e8c7d014c380b9c0cfad4f3f6acf71baa , build time : Fri, 27 Mar 2026 08:24:25 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-9.0601166002.ph5.x86_64.rpm | size : 96K , sha256 : e2b985ee599002f2e844154bd7242ed9998dca355d9424769181b3f85a48e810 , build time : Fri, 27 Mar 2026 08:24:31 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-9.0601166002.ph5.x86_64.rpm | size : 12K , sha256 : 8fc7ee792d222ab0d4dbda710c9ce13edaf8c2be37b184aa2d9c7366d3e77583 , build time : Fri, 27 Mar 2026 08:24:31 UTC
  
linux-esx-drivers-intel-ice-1.13.7-9.0601166002.ph5.x86_64.rpm | size : 456K , sha256 : 7d6712c4cf8bfd4760fa43d8a22dd04a91348e24ae9946a56a8b39c566cee351 , build time : Fri, 27 Mar 2026 08:24:20 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-9.0601166002.ph5.x86_64.rpm | size : 12K , sha256 : 9700368f695df7cb870fddbf05331b9c19479231173a259dada32d24851ccbc6 , build time : Fri, 27 Mar 2026 08:24:20 UTC
  
linux-python3-perf-6.1.166-2.ph5.x86_64.rpm | size : 220K , sha256 : cb5dda1a88f717c2eed385c0be7e3e13938091424c2029a9365c7e6ba8723dad , build time : Fri, 27 Mar 2026 07:49:58 UTC
  
linux-rt-6.1.166-2.ph5.x86_64.rpm | size : 33M , sha256 : 86d1068c13b79d10e520e63d500dd36a390219858cccad5ce95fdb0af640b40a , build time : Fri, 27 Mar 2026 07:49:47 UTC
  
linux-rt-devel-6.1.166-2.ph5.x86_64.rpm | size : 12M , sha256 : 972f7d142c47f0ffb4a3a66277b2a8137c77ce46b1194ccd177980f2179650c8 , build time : Fri, 27 Mar 2026 07:49:47 UTC
  
linux-rt-docs-6.1.166-2.ph5.x86_64.rpm | size : 9.3M , sha256 : d089fc17131fe6d0752ee33a4faef89df7a0211e6a59ec27327fbaf820546667 , build time : Fri, 27 Mar 2026 07:49:47 UTC
  
linux-rt-drivers-intel-i40e-2.25.7-8.0601166002.ph5.x86_64.rpm | size : 260K , sha256 : fc10ac85015d2818c7be797792a2cd93bc06372aea263c1b73630d8183cc3403 , build time : Fri, 27 Mar 2026 08:38:04 UTC
  
linux-rt-drivers-intel-i40e-docs-2.25.7-8.0601166002.ph5.x86_64.rpm | size : 12K , sha256 : df10773da092fc952cf9c1b37fa76d6dc8190cff67ec4ec762a5fe7359f85bc1 , build time : Fri, 27 Mar 2026 08:38:04 UTC
  
linux-rt-drivers-intel-iavf-4.11.1-7.0601166002.ph5.x86_64.rpm | size : 108K , sha256 : d56638b8105652dd8d445c10e4d00de03e9ff7ae9c4cef875fe58643403949b5 , build time : Fri, 27 Mar 2026 08:38:17 UTC
  
linux-rt-drivers-intel-iavf-docs-4.11.1-7.0601166002.ph5.x86_64.rpm | size : 12K , sha256 : a82de7fc22b363c24cd3be18feee8ecf0eb41ae0a65584e930663912220d70c2 , build time : Fri, 27 Mar 2026 08:38:17 UTC
  
linux-rt-drivers-intel-ice-1.14.9-7.0601166002.ph5.x86_64.rpm | size : 500K , sha256 : 15527dce40a305e5bf2438564a59b3625b8678f0c76f31f0c2afa16de5d9ccdb , build time : Fri, 27 Mar 2026 08:38:10 UTC
  
linux-rt-drivers-intel-ice-docs-1.14.9-7.0601166002.ph5.x86_64.rpm | size : 48K , sha256 : 60fc2e1c2dd267f8a5b228eba47b9bf5aac0d7582de607787e11f77d1066bc5c , build time : Fri, 27 Mar 2026 08:38:10 UTC
  
linux-rt-stalld-ebpf-plugin-6.1.166-2.ph5.x86_64.rpm | size : 80K , sha256 : e26cfe465d7a22b08bccf70e69e39ebf26f86835a762f2e6512b5c1fb63beadd , build time : Fri, 27 Mar 2026 07:49:47 UTC
  
linux-tools-6.1.166-2.ph5.x86_64.rpm | size : 2.1M , sha256 : ebce3cf25ee021c2b46e62de4aa8ddd565039a73aa0595cc23d4de71a231fca0 , build time : Fri, 27 Mar 2026 07:49:58 UTC
  
apache-tomcat10-10.1.53-1.ph5.noarch.rpm | size : 11M , sha256 : 0140757c7e1894775f38f3d94771c5aea64d2f9ef8ba7fc0c0e2de6bbce2e962 , build time : Fri, 27 Mar 2026 07:49:38 UTC
  
apache-tomcat10-webapps-10.1.53-1.ph5.noarch.rpm | size : 96K , sha256 : cc9bfa99d378ab1591ea49ca57c8d4bba2cf3324e52b801baa99d60e7dd42690 , build time : Fri, 27 Mar 2026 07:49:38 UTC
