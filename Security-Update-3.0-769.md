



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-3.0-0769
  
Type            : Security
  
Severity        : ['Important']
  
Issue date      : 2024-06-28
  
Affected Release: 3.0

## Details
  
Updates of ['linux-rt', 'linux', 'linux-aws', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-rt - ['[CVE-2024-38381](https://nvd.nist.gov/vuln/detail/CVE-2024-38381)', '[CVE-2024-36971](https://nvd.nist.gov/vuln/detail/CVE-2024-36971)']
  
linux - ['[CVE-2024-38381](https://nvd.nist.gov/vuln/detail/CVE-2024-38381)', '[CVE-2024-39480](https://nvd.nist.gov/vuln/detail/CVE-2024-39480)', '[CVE-2024-36971](https://nvd.nist.gov/vuln/detail/CVE-2024-36971)']
  
linux-aws - ['[CVE-2024-38381](https://nvd.nist.gov/vuln/detail/CVE-2024-38381)', '[CVE-2024-36971](https://nvd.nist.gov/vuln/detail/CVE-2024-36971)']
  
linux-esx - ['[CVE-2024-38381](https://nvd.nist.gov/vuln/detail/CVE-2024-38381)', '[CVE-2024-36971](https://nvd.nist.gov/vuln/detail/CVE-2024-36971)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-rt', 'linux', 'linux-aws', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-rt-4.19.316-1.ph3.x86_64.rpm | size : 21M , sha256 : 84cfeb360527a6bd56f2a27ca2756c332aecb19567a8a39bc8112892333c6772 , build time : Fri, 28 Jun 2024 13:08:09 UTC
  
linux-rt-devel-4.19.316-1.ph3.x86_64.rpm | size : 13M , sha256 : 1e6b171d3d0e401d6b14e021fac8727f3fa85c7996d0ff3cd13f67499a8fef56 , build time : Fri, 28 Jun 2024 12:41:51 UTC
  
linux-rt-docs-4.19.316-1.ph3.x86_64.rpm | size : 8.2M , sha256 : c95600362ad0536356cadfa81b18cb8fb589eedb28dadb403b5bf74e4d15a058 , build time : Fri, 28 Jun 2024 12:41:51 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.316-1.ph3.x86_64.rpm | size : 224K , sha256 : 5959caab6559fe6373746f5216f8e8a21aa5a3495716a8b1d8cb9c2f710d44d5 , build time : Fri, 28 Jun 2024 12:41:51 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.316-1.ph3.x86_64.rpm | size : 224K , sha256 : c50bb924df0be5c1c4ceedaee8204eee7d58ca25e01ea08f1dacde3becaf1c64 , build time : Fri, 28 Jun 2024 12:41:51 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-4.19.316-1.ph3.x86_64.rpm | size : 228K , sha256 : 1c84f53c8b86cecfb4d7529c9c1665a6c2bbf50b90cd7fb78218b7a56eb8e9d7 , build time : Fri, 28 Jun 2024 12:41:51 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-4.19.316-1.ph3.x86_64.rpm | size : 228K , sha256 : 255066b51830e5bc3100bc9572554ff284bf5c2fbe500d2080cc29d342aa3095 , build time : Fri, 28 Jun 2024 12:41:51 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.316-1.ph3.x86_64.rpm | size : 84K , sha256 : d2e684525eddbc8c076366ee0a839db855800cbdcdb7b20fc5ed394a47b081ae , build time : Fri, 28 Jun 2024 12:41:51 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.316-1.ph3.x86_64.rpm | size : 92K , sha256 : 3a4720ffa73ea55e4ed0db182784f206d1f4c4b3a70d81a07b70b7089b292eb0 , build time : Fri, 28 Jun 2024 12:41:51 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.316-1.ph3.x86_64.rpm | size : 92K , sha256 : bfc47127ad92d50e236cc1fbbefa6ccc4833f6d6074dd7fd4fb5457d917af9c0 , build time : Fri, 28 Jun 2024 12:41:51 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-4.19.316-1.ph3.x86_64.rpm | size : 104K , sha256 : ab25aca843943bb53ddfefa51adba946fda38377234d41ebee7652f3f64d6b69 , build time : Fri, 28 Jun 2024 12:41:51 UTC
  
linux-rt-drivers-intel-iavf-4.9.1-4.19.316-1.ph3.x86_64.rpm | size : 108K , sha256 : a6eb0dda2c4e7b908e4aa7e2f4ff7680acaa09871323bc8f73e7901b35ced4eb , build time : Fri, 28 Jun 2024 12:41:51 UTC
  
linux-rt-drivers-intel-iavf-4.9.5-4.19.316-1.ph3.x86_64.rpm | size : 108K , sha256 : f59385d4bef8846db2b2fbc6a1136e71813c61ef44efa66dc6bf731bcddb152a , build time : Fri, 28 Jun 2024 12:41:51 UTC
  
linux-rt-drivers-intel-ice-1.11.14-4.19.316-1.ph3.x86_64.rpm | size : 420K , sha256 : b0c977ba919c5146b189c8e434f5fac0af8c548c950e43c6b9280d278e16b50d , build time : Fri, 28 Jun 2024 12:41:51 UTC
  
linux-rt-drivers-intel-ice-1.12.7-4.19.316-1.ph3.x86_64.rpm | size : 432K , sha256 : b8be8c4a9879bab9a0dd7838ba842c2a8de5abf7ea0cd0b03c3d7243a65626fa , build time : Fri, 28 Jun 2024 12:41:51 UTC
  
linux-rt-drivers-intel-ice-1.13.7-4.19.316-1.ph3.x86_64.rpm | size : 444K , sha256 : 542387cfb070f60f4b77b9ca9ae24af7026eb6140a3e6dfe28436cf4ff2c1a0f , build time : Fri, 28 Jun 2024 12:41:51 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.316-1.ph3.x86_64.rpm | size : 352K , sha256 : 9aa4b252631ac7cc1c7822584b5813abdfbc689455c552da3e4457b21c748783 , build time : Fri, 28 Jun 2024 12:41:51 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.316-1.ph3.x86_64.rpm | size : 376K , sha256 : 64f9f93a20afca876a2cb216e637a619adffe778461c6457e3d62d69e859b0d6 , build time : Fri, 28 Jun 2024 12:41:51 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.316-1.ph3.x86_64.rpm | size : 384K , sha256 : d19f2d2bef3d4f84a4b27804fad0c6db2489aaef58028e0da07f434b2e368a34 , build time : Fri, 28 Jun 2024 12:41:51 UTC
  
linux-4.19.316-1.ph3.x86_64.rpm | size : 23M , sha256 : 297437c4f532751ed4578286657641c3c2cf86c68ca705b2b49f18d2ee0bd365 , build time : Fri, 28 Jun 2024 13:09:35 UTC
  
linux-aws-4.19.316-1.ph3.x86_64.rpm | size : 17M , sha256 : aa2d3577f583195386ec1829910d18d931ef301e4eb606a8c2cd3ec9a9f0820b , build time : Fri, 28 Jun 2024 12:38:31 UTC
  
linux-aws-devel-4.19.316-1.ph3.x86_64.rpm | size : 13M , sha256 : b74d193d216ba83cd627cfb0c1b570b0cf8e0863fc28e64591e3a5c83f89a635 , build time : Fri, 28 Jun 2024 12:38:31 UTC
  
linux-aws-docs-4.19.316-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 94d0cecca29b251df0ccf49cb5035662aef09a527d0cb3ad06a03f2354d25e41 , build time : Fri, 28 Jun 2024 12:38:31 UTC
  
linux-aws-drivers-gpu-4.19.316-1.ph3.x86_64.rpm | size : 1.6M , sha256 : b7e14f8502754096e0e4020bd9a3765c44a8191d463fdd2286a6ec2dfdf6ab35 , build time : Fri, 28 Jun 2024 12:38:31 UTC
  
linux-aws-hmacgen-4.19.316-1.ph3.x86_64.rpm | size : 36K , sha256 : 2f358e92da874c810442b216381b1a731afaa5a754b16a21398b1bb9aff9a70d , build time : Fri, 28 Jun 2024 12:38:31 UTC
  
linux-aws-oprofile-4.19.316-1.ph3.x86_64.rpm | size : 48K , sha256 : 1a29724aa8665fb201e07b74473759591b54fcc7f0d0a8fd45a0de94511eb21b , build time : Fri, 28 Jun 2024 12:38:31 UTC
  
linux-aws-sound-4.19.316-1.ph3.x86_64.rpm | size : 264K , sha256 : 0dae20f0b9f296ad73bfdfb753f5c59b3c6a34d25ac5d3be94540fb6a7192415 , build time : Fri, 28 Jun 2024 12:38:31 UTC
  
linux-devel-4.19.316-1.ph3.x86_64.rpm | size : 13M , sha256 : 4bef061d05abd41ef27e376c750dd4e0214d59848d5a8a078dab135afa0f1c62 , build time : Fri, 28 Jun 2024 12:41:30 UTC
  
linux-docs-4.19.316-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 72ef4fccdf4941def74ae07ef6607477b8a1d013cc0decffd510dba2f4ebd2ae , build time : Fri, 28 Jun 2024 12:41:30 UTC
  
linux-drivers-gpu-4.19.316-1.ph3.x86_64.rpm | size : 1.6M , sha256 : 4cc042502ad241312b7c7d4acf0dfec315940d141494d9b17858be1673c63255 , build time : Fri, 28 Jun 2024 12:41:30 UTC
  
linux-drivers-intel-sgx-4.19.316-1.ph3.x86_64.rpm | size : 64K , sha256 : d04d947094a2b052bf705e408ca705796bd346cdde4b568d1b31e56fc6927711 , build time : Fri, 28 Jun 2024 12:41:30 UTC
  
linux-drivers-sound-4.19.316-1.ph3.x86_64.rpm | size : 572K , sha256 : 988dd9b6019a68bb37655590b57fab4ab8f062b5db7aeb888fac9b407f987386 , build time : Fri, 28 Jun 2024 12:41:30 UTC
  
linux-esx-4.19.316-1.ph3.x86_64.rpm | size : 12M , sha256 : 7711ad260f9dbf7ed743a4c50849c55f6c0939a01677d159ab07949bf01c08a8 , build time : Fri, 28 Jun 2024 13:09:44 UTC
  
linux-esx-devel-4.19.316-1.ph3.x86_64.rpm | size : 13M , sha256 : a6dfb51e1bc468af13bd084d614062adc0c4f5f46410df9fa23a129d73fa838b , build time : Fri, 28 Jun 2024 12:37:45 UTC
  
linux-esx-docs-4.19.316-1.ph3.x86_64.rpm | size : 8.3M , sha256 : ce29465a52902fdc5c592ad312d134b3701ea6a6181293c9d202eb660f4d47f5 , build time : Fri, 28 Jun 2024 12:37:45 UTC
  
linux-esx-hmacgen-4.19.316-1.ph3.x86_64.rpm | size : 52K , sha256 : 4d5a84e304901698e5197324560ddd504861af3d315bab3a406164ba8e5ea368 , build time : Fri, 28 Jun 2024 12:37:45 UTC
  
linux-hmacgen-4.19.316-1.ph3.x86_64.rpm | size : 56K , sha256 : 02de5756b34c4e5386638b9772622a27cd4181f6e5dde7e3ab43c24636071685 , build time : Fri, 28 Jun 2024 12:41:30 UTC
  
linux-oprofile-4.19.316-1.ph3.x86_64.rpm | size : 72K , sha256 : 727ae3089b48cb26038c3027cc439ef8a889de50ccb07c7376b9cfb704d302db , build time : Fri, 28 Jun 2024 12:41:30 UTC
  
linux-python3-perf-4.19.316-1.ph3.x86_64.rpm | size : 176K , sha256 : 4f688df2d905c6fb3bf256f0469e4458a8e66fcf50a8ba402eabc149c745649d , build time : Fri, 28 Jun 2024 12:41:30 UTC
  
linux-rt-4.19.316-1.ph3.x86_64.rpm | size : 21M , sha256 : 84cfeb360527a6bd56f2a27ca2756c332aecb19567a8a39bc8112892333c6772 , build time : Fri, 28 Jun 2024 13:08:09 UTC
  
linux-rt-devel-4.19.316-1.ph3.x86_64.rpm | size : 13M , sha256 : 1e6b171d3d0e401d6b14e021fac8727f3fa85c7996d0ff3cd13f67499a8fef56 , build time : Fri, 28 Jun 2024 12:41:51 UTC
  
linux-rt-docs-4.19.316-1.ph3.x86_64.rpm | size : 8.2M , sha256 : c95600362ad0536356cadfa81b18cb8fb589eedb28dadb403b5bf74e4d15a058 , build time : Fri, 28 Jun 2024 12:41:51 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.316-1.ph3.x86_64.rpm | size : 224K , sha256 : 5959caab6559fe6373746f5216f8e8a21aa5a3495716a8b1d8cb9c2f710d44d5 , build time : Fri, 28 Jun 2024 12:41:51 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.316-1.ph3.x86_64.rpm | size : 224K , sha256 : c50bb924df0be5c1c4ceedaee8204eee7d58ca25e01ea08f1dacde3becaf1c64 , build time : Fri, 28 Jun 2024 12:41:51 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-4.19.316-1.ph3.x86_64.rpm | size : 228K , sha256 : 1c84f53c8b86cecfb4d7529c9c1665a6c2bbf50b90cd7fb78218b7a56eb8e9d7 , build time : Fri, 28 Jun 2024 12:41:51 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-4.19.316-1.ph3.x86_64.rpm | size : 228K , sha256 : 255066b51830e5bc3100bc9572554ff284bf5c2fbe500d2080cc29d342aa3095 , build time : Fri, 28 Jun 2024 12:41:51 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.316-1.ph3.x86_64.rpm | size : 84K , sha256 : d2e684525eddbc8c076366ee0a839db855800cbdcdb7b20fc5ed394a47b081ae , build time : Fri, 28 Jun 2024 12:41:51 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.316-1.ph3.x86_64.rpm | size : 92K , sha256 : 3a4720ffa73ea55e4ed0db182784f206d1f4c4b3a70d81a07b70b7089b292eb0 , build time : Fri, 28 Jun 2024 12:41:51 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.316-1.ph3.x86_64.rpm | size : 92K , sha256 : bfc47127ad92d50e236cc1fbbefa6ccc4833f6d6074dd7fd4fb5457d917af9c0 , build time : Fri, 28 Jun 2024 12:41:51 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-4.19.316-1.ph3.x86_64.rpm | size : 104K , sha256 : ab25aca843943bb53ddfefa51adba946fda38377234d41ebee7652f3f64d6b69 , build time : Fri, 28 Jun 2024 12:41:51 UTC
  
linux-rt-drivers-intel-iavf-4.9.1-4.19.316-1.ph3.x86_64.rpm | size : 108K , sha256 : a6eb0dda2c4e7b908e4aa7e2f4ff7680acaa09871323bc8f73e7901b35ced4eb , build time : Fri, 28 Jun 2024 12:41:51 UTC
  
linux-rt-drivers-intel-iavf-4.9.5-4.19.316-1.ph3.x86_64.rpm | size : 108K , sha256 : f59385d4bef8846db2b2fbc6a1136e71813c61ef44efa66dc6bf731bcddb152a , build time : Fri, 28 Jun 2024 12:41:51 UTC
  
linux-rt-drivers-intel-ice-1.11.14-4.19.316-1.ph3.x86_64.rpm | size : 420K , sha256 : b0c977ba919c5146b189c8e434f5fac0af8c548c950e43c6b9280d278e16b50d , build time : Fri, 28 Jun 2024 12:41:51 UTC
  
linux-rt-drivers-intel-ice-1.12.7-4.19.316-1.ph3.x86_64.rpm | size : 432K , sha256 : b8be8c4a9879bab9a0dd7838ba842c2a8de5abf7ea0cd0b03c3d7243a65626fa , build time : Fri, 28 Jun 2024 12:41:51 UTC
  
linux-rt-drivers-intel-ice-1.13.7-4.19.316-1.ph3.x86_64.rpm | size : 444K , sha256 : 542387cfb070f60f4b77b9ca9ae24af7026eb6140a3e6dfe28436cf4ff2c1a0f , build time : Fri, 28 Jun 2024 12:41:51 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.316-1.ph3.x86_64.rpm | size : 352K , sha256 : 9aa4b252631ac7cc1c7822584b5813abdfbc689455c552da3e4457b21c748783 , build time : Fri, 28 Jun 2024 12:41:51 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.316-1.ph3.x86_64.rpm | size : 376K , sha256 : 64f9f93a20afca876a2cb216e637a619adffe778461c6457e3d62d69e859b0d6 , build time : Fri, 28 Jun 2024 12:41:51 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.316-1.ph3.x86_64.rpm | size : 384K , sha256 : d19f2d2bef3d4f84a4b27804fad0c6db2489aaef58028e0da07f434b2e368a34 , build time : Fri, 28 Jun 2024 12:41:51 UTC
  
linux-secure-4.19.316-1.ph3.x86_64.rpm | size : 24M , sha256 : 491adbbb32b2e8b5a7fda66425bd993643a0d02a3ddf97e5ffa9be4b748a6bcb , build time : Fri, 28 Jun 2024 13:09:24 UTC
  
linux-secure-devel-4.19.316-1.ph3.x86_64.rpm | size : 13M , sha256 : dacb7a79955d6d9bf6f67004396a49b61834f42e389821b2b8e915e98bc60d22 , build time : Fri, 28 Jun 2024 12:39:08 UTC
  
linux-secure-docs-4.19.316-1.ph3.x86_64.rpm | size : 8.2M , sha256 : fa792e72e774d2fe0ef17992dfa2729235433d0c629f82cd73f9a5bf7a98da71 , build time : Fri, 28 Jun 2024 12:39:08 UTC
  
linux-secure-hmacgen-4.19.316-1.ph3.x86_64.rpm | size : 40K , sha256 : f2978be2b1680bd9bc7e22fc5a760b983d2cce130dfbbf2638c4e78b5b609d91 , build time : Fri, 28 Jun 2024 12:39:08 UTC
  
linux-secure-lkcm-4.19.316-1.ph3.x86_64.rpm | size : 44K , sha256 : 83ec661a5f1e8bdb6d05a90b82eb8f1293eaa8ddbe7ce6c5b0290f257f2e1006 , build time : Fri, 28 Jun 2024 12:39:08 UTC
  
linux-tools-4.19.316-1.ph3.x86_64.rpm | size : 9.8M , sha256 : f6b452d90c3c252d46d442ba3c13f9697a88d6ff88d433803f6c73d5ca2103a2 , build time : Fri, 28 Jun 2024 12:41:30 UTC
  
linux-aws-4.19.316-1.ph3.x86_64.rpm | size : 17M , sha256 : aa2d3577f583195386ec1829910d18d931ef301e4eb606a8c2cd3ec9a9f0820b , build time : Fri, 28 Jun 2024 12:38:31 UTC
  
linux-aws-devel-4.19.316-1.ph3.x86_64.rpm | size : 13M , sha256 : b74d193d216ba83cd627cfb0c1b570b0cf8e0863fc28e64591e3a5c83f89a635 , build time : Fri, 28 Jun 2024 12:38:31 UTC
  
linux-aws-docs-4.19.316-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 94d0cecca29b251df0ccf49cb5035662aef09a527d0cb3ad06a03f2354d25e41 , build time : Fri, 28 Jun 2024 12:38:31 UTC
  
linux-aws-drivers-gpu-4.19.316-1.ph3.x86_64.rpm | size : 1.6M , sha256 : b7e14f8502754096e0e4020bd9a3765c44a8191d463fdd2286a6ec2dfdf6ab35 , build time : Fri, 28 Jun 2024 12:38:31 UTC
  
linux-aws-hmacgen-4.19.316-1.ph3.x86_64.rpm | size : 36K , sha256 : 2f358e92da874c810442b216381b1a731afaa5a754b16a21398b1bb9aff9a70d , build time : Fri, 28 Jun 2024 12:38:31 UTC
  
linux-aws-oprofile-4.19.316-1.ph3.x86_64.rpm | size : 48K , sha256 : 1a29724aa8665fb201e07b74473759591b54fcc7f0d0a8fd45a0de94511eb21b , build time : Fri, 28 Jun 2024 12:38:31 UTC
  
linux-aws-sound-4.19.316-1.ph3.x86_64.rpm | size : 264K , sha256 : 0dae20f0b9f296ad73bfdfb753f5c59b3c6a34d25ac5d3be94540fb6a7192415 , build time : Fri, 28 Jun 2024 12:38:31 UTC
  
linux-esx-4.19.316-1.ph3.x86_64.rpm | size : 12M , sha256 : 7711ad260f9dbf7ed743a4c50849c55f6c0939a01677d159ab07949bf01c08a8 , build time : Fri, 28 Jun 2024 13:09:44 UTC
  
linux-esx-devel-4.19.316-1.ph3.x86_64.rpm | size : 13M , sha256 : a6dfb51e1bc468af13bd084d614062adc0c4f5f46410df9fa23a129d73fa838b , build time : Fri, 28 Jun 2024 12:37:45 UTC
  
linux-esx-docs-4.19.316-1.ph3.x86_64.rpm | size : 8.3M , sha256 : ce29465a52902fdc5c592ad312d134b3701ea6a6181293c9d202eb660f4d47f5 , build time : Fri, 28 Jun 2024 12:37:45 UTC
  
linux-esx-hmacgen-4.19.316-1.ph3.x86_64.rpm | size : 52K , sha256 : 4d5a84e304901698e5197324560ddd504861af3d315bab3a406164ba8e5ea368 , build time : Fri, 28 Jun 2024 12:37:45 UTC
