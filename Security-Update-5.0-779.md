



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2026-5.0-0779
  
Type            : Security
  
Severity        : ['Important', 'Moderate', 'Low']
  
Issue date      : 2026-03-02
  
Affected Release: 5.0

## Details
  
Updates of ['python3-filelock', 'linux-esx', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-esx - ['[CVE-2026-23235](https://nvd.nist.gov/vuln/detail/CVE-2026-23235)', '[CVE-2026-23234](https://nvd.nist.gov/vuln/detail/CVE-2026-23234)', '[CVE-2025-71238](https://nvd.nist.gov/vuln/detail/CVE-2025-71238)']
  
linux - ['[CVE-2026-23235](https://nvd.nist.gov/vuln/detail/CVE-2026-23235)', '[CVE-2026-23234](https://nvd.nist.gov/vuln/detail/CVE-2026-23234)', '[CVE-2025-71238](https://nvd.nist.gov/vuln/detail/CVE-2025-71238)']

### Moderate
  
python3-filelock - ['[CVE-2026-22701](https://nvd.nist.gov/vuln/detail/CVE-2026-22701)']
  
linux-esx - ['[CVE-2025-68358](https://nvd.nist.gov/vuln/detail/CVE-2025-68358)', '[CVE-2026-23238](https://nvd.nist.gov/vuln/detail/CVE-2026-23238)', '[CVE-2026-23267](https://nvd.nist.gov/vuln/detail/CVE-2026-23267)', '[CVE-2025-40251](https://nvd.nist.gov/vuln/detail/CVE-2025-40251)', '[CVE-2025-71236](https://nvd.nist.gov/vuln/detail/CVE-2025-71236)', '[CVE-2023-53424](https://nvd.nist.gov/vuln/detail/CVE-2023-53424)', '[CVE-2025-39763](https://nvd.nist.gov/vuln/detail/CVE-2025-39763)', '[CVE-2026-23236](https://nvd.nist.gov/vuln/detail/CVE-2026-23236)', '[CVE-2024-57895](https://nvd.nist.gov/vuln/detail/CVE-2024-57895)', '[CVE-2025-23155](https://nvd.nist.gov/vuln/detail/CVE-2025-23155)', '[CVE-2024-26822](https://nvd.nist.gov/vuln/detail/CVE-2024-26822)', '[CVE-2026-23266](https://nvd.nist.gov/vuln/detail/CVE-2026-23266)', '[CVE-2025-37920](https://nvd.nist.gov/vuln/detail/CVE-2025-37920)', '[CVE-2026-23169](https://nvd.nist.gov/vuln/detail/CVE-2026-23169)', '[CVE-2025-71144](https://nvd.nist.gov/vuln/detail/CVE-2025-71144)', '[CVE-2026-23237](https://nvd.nist.gov/vuln/detail/CVE-2026-23237)']
  
linux - ['[CVE-2025-68358](https://nvd.nist.gov/vuln/detail/CVE-2025-68358)', '[CVE-2026-23238](https://nvd.nist.gov/vuln/detail/CVE-2026-23238)', '[CVE-2026-23267](https://nvd.nist.gov/vuln/detail/CVE-2026-23267)', '[CVE-2025-40251](https://nvd.nist.gov/vuln/detail/CVE-2025-40251)', '[CVE-2025-71236](https://nvd.nist.gov/vuln/detail/CVE-2025-71236)', '[CVE-2023-53424](https://nvd.nist.gov/vuln/detail/CVE-2023-53424)', '[CVE-2025-39763](https://nvd.nist.gov/vuln/detail/CVE-2025-39763)', '[CVE-2026-23236](https://nvd.nist.gov/vuln/detail/CVE-2026-23236)', '[CVE-2024-57895](https://nvd.nist.gov/vuln/detail/CVE-2024-57895)', '[CVE-2025-23155](https://nvd.nist.gov/vuln/detail/CVE-2025-23155)', '[CVE-2024-26822](https://nvd.nist.gov/vuln/detail/CVE-2024-26822)', '[CVE-2026-23266](https://nvd.nist.gov/vuln/detail/CVE-2026-23266)', '[CVE-2025-37920](https://nvd.nist.gov/vuln/detail/CVE-2025-37920)', '[CVE-2026-23169](https://nvd.nist.gov/vuln/detail/CVE-2026-23169)', '[CVE-2025-71144](https://nvd.nist.gov/vuln/detail/CVE-2025-71144)', '[CVE-2026-23237](https://nvd.nist.gov/vuln/detail/CVE-2026-23237)']

### Low
  
linux-esx - ['[CVE-2025-22026](https://nvd.nist.gov/vuln/detail/CVE-2025-22026)', '[CVE-2025-38643](https://nvd.nist.gov/vuln/detail/CVE-2025-38643)']
  
linux - ['[CVE-2025-22026](https://nvd.nist.gov/vuln/detail/CVE-2025-22026)', '[CVE-2025-38643](https://nvd.nist.gov/vuln/detail/CVE-2025-38643)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-esx', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
python3-filelock-3.8.0-3.ph5.noarch.rpm | size : 28K , sha256 : ed21774068fc0ad104a134ff21d06e0394966265272a0112d4f8dcdadeab6ffb , build time : Mon, 02 Mar 2026 17:54:31 UTC
  
linux-esx-6.1.164-1.ph5.x86_64.rpm | size : 17M , sha256 : 389d118931f60a062bdab81f6fe684027ab82a22fb14f7a946db566dc887bcee , build time : Mon, 02 Mar 2026 17:55:07 UTC
  
linux-esx-devel-6.1.164-1.ph5.x86_64.rpm | size : 12M , sha256 : 3df40341f093a5cdab4899ce920b9405b002ddd0980d739a873bffc74ccc873a , build time : Mon, 02 Mar 2026 17:55:07 UTC
  
linux-esx-docs-6.1.164-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 0406c0d993ed6443f310e57d20eaf283ca47f57045cbd6b6dc9af47c8886dbe1 , build time : Mon, 02 Mar 2026 17:55:07 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-10.0601164001.ph5.x86_64.rpm | size : 232K , sha256 : 1b716f1ae16f9d10446ae0df07ac013156c31091cab76fdb465fa54788079c78 , build time : Mon, 02 Mar 2026 18:27:51 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-10.0601164001.ph5.x86_64.rpm | size : 12K , sha256 : fc971ae5e70daca652e73d3a9c64b30d9d3043e22dacd90107067a99a6c45e2e , build time : Mon, 02 Mar 2026 18:27:51 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-9.0601164001.ph5.x86_64.rpm | size : 96K , sha256 : abae05b20adbb2fa2b9a156b866d28f23010b836419532cb6623b7b8405fc7fc , build time : Mon, 02 Mar 2026 18:27:51 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-9.0601164001.ph5.x86_64.rpm | size : 12K , sha256 : af845dc7bf44c6fd7bef948343f2ea3b1fec08c18f66105fe5f5415accae8d1e , build time : Mon, 02 Mar 2026 18:27:51 UTC
  
linux-esx-drivers-intel-ice-1.13.7-9.0601164001.ph5.x86_64.rpm | size : 456K , sha256 : 87c6c49bea90b55764cbeeecee3db44f12f0bbe71a63336a10f4052ab357a57e , build time : Mon, 02 Mar 2026 18:27:51 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-9.0601164001.ph5.x86_64.rpm | size : 12K , sha256 : ded6f4915e4f1a5dd6cc87bf9bda4ac28df2731341df054f96823b0e4557fd1c , build time : Mon, 02 Mar 2026 18:27:51 UTC
  
linux-6.1.164-1.ph5.x86_64.rpm | size : 46M , sha256 : 5624648e1be29f489a7f0287277deb95e42e651f296a6f34959d1df8a6c25058 , build time : Mon, 02 Mar 2026 17:55:09 UTC
  
linux-devel-6.1.164-1.ph5.x86_64.rpm | size : 13M , sha256 : 428102798723b07a05c2ff2c61857f7df0a4a45d5ff8ae6740f38f936acf4f1e , build time : Mon, 02 Mar 2026 17:55:09 UTC
  
linux-docs-6.1.164-1.ph5.x86_64.rpm | size : 9.3M , sha256 : c2c194e0d0420055a3b050bccf89925217ed008aac6b0c825db948db5d9d3ef0 , build time : Mon, 02 Mar 2026 17:55:09 UTC
  
linux-drivers-gpu-6.1.164-1.ph5.x86_64.rpm | size : 5.2M , sha256 : 0d6d6cae28081e5bacc0fdfe1492f743d2ad334f724a53b8779a366fe84657a3 , build time : Mon, 02 Mar 2026 17:55:09 UTC
  
linux-drivers-intel-i40e-2.22.18-10.0601164001.ph5.x86_64.rpm | size : 268K , sha256 : b838ec33404e87af0bdddc166c907b4a6c11a0257b2fa7e3504e80411cc15408 , build time : Mon, 02 Mar 2026 18:51:00 UTC
  
linux-drivers-intel-i40e-docs-2.22.18-10.0601164001.ph5.x86_64.rpm | size : 12K , sha256 : f3f5d35caffc22eba555bf20945721e97e1e6e70e87ba70b84d3f19b17e9dd5f , build time : Mon, 02 Mar 2026 18:51:00 UTC
  
linux-drivers-intel-iavf-4.9.5-9.0601164001.ph5.x86_64.rpm | size : 108K , sha256 : 3c54021eea5b9e244cfac6fd749c8b069533d99a495d5527cf48d3c58a13b8e6 , build time : Mon, 02 Mar 2026 18:51:00 UTC
  
linux-drivers-intel-iavf-docs-4.9.5-9.0601164001.ph5.x86_64.rpm | size : 12K , sha256 : 7e46ce3205a70a8ed135b540993e53b64a3e2f9df6dd64f18dce69fe642d44b5 , build time : Mon, 02 Mar 2026 18:51:00 UTC
  
linux-drivers-intel-ice-1.13.7-9.0601164001.ph5.x86_64.rpm | size : 528K , sha256 : 123f90f54b0a18fce19d9b99b7a4942707d0f927ef8a5a92e18a273cefcc0b95 , build time : Mon, 02 Mar 2026 18:51:00 UTC
  
linux-drivers-intel-ice-docs-1.13.7-9.0601164001.ph5.x86_64.rpm | size : 12K , sha256 : fd3f09a858349c319ffb62bfceeb5016075bb3185daef0d9401fe96a43a564bc , build time : Mon, 02 Mar 2026 18:51:00 UTC
  
linux-drivers-sound-6.1.164-1.ph5.x86_64.rpm | size : 1016K , sha256 : 5223ca497a60143ac8ab122e26c0b69d85e22c12018ddc2a810530214f1bd7f2 , build time : Mon, 02 Mar 2026 17:55:09 UTC
  
linux-esx-6.1.164-1.ph5.x86_64.rpm | size : 17M , sha256 : 389d118931f60a062bdab81f6fe684027ab82a22fb14f7a946db566dc887bcee , build time : Mon, 02 Mar 2026 17:55:07 UTC
  
linux-esx-devel-6.1.164-1.ph5.x86_64.rpm | size : 12M , sha256 : 3df40341f093a5cdab4899ce920b9405b002ddd0980d739a873bffc74ccc873a , build time : Mon, 02 Mar 2026 17:55:07 UTC
  
linux-esx-docs-6.1.164-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 0406c0d993ed6443f310e57d20eaf283ca47f57045cbd6b6dc9af47c8886dbe1 , build time : Mon, 02 Mar 2026 17:55:07 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-10.0601164001.ph5.x86_64.rpm | size : 232K , sha256 : 1b716f1ae16f9d10446ae0df07ac013156c31091cab76fdb465fa54788079c78 , build time : Mon, 02 Mar 2026 18:27:51 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-10.0601164001.ph5.x86_64.rpm | size : 12K , sha256 : fc971ae5e70daca652e73d3a9c64b30d9d3043e22dacd90107067a99a6c45e2e , build time : Mon, 02 Mar 2026 18:27:51 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-9.0601164001.ph5.x86_64.rpm | size : 96K , sha256 : abae05b20adbb2fa2b9a156b866d28f23010b836419532cb6623b7b8405fc7fc , build time : Mon, 02 Mar 2026 18:27:51 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-9.0601164001.ph5.x86_64.rpm | size : 12K , sha256 : af845dc7bf44c6fd7bef948343f2ea3b1fec08c18f66105fe5f5415accae8d1e , build time : Mon, 02 Mar 2026 18:27:51 UTC
  
linux-esx-drivers-intel-ice-1.13.7-9.0601164001.ph5.x86_64.rpm | size : 456K , sha256 : 87c6c49bea90b55764cbeeecee3db44f12f0bbe71a63336a10f4052ab357a57e , build time : Mon, 02 Mar 2026 18:27:51 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-9.0601164001.ph5.x86_64.rpm | size : 12K , sha256 : ded6f4915e4f1a5dd6cc87bf9bda4ac28df2731341df054f96823b0e4557fd1c , build time : Mon, 02 Mar 2026 18:27:51 UTC
  
linux-python3-perf-6.1.164-1.ph5.x86_64.rpm | size : 220K , sha256 : 5dd2b5f8980c99be9aa91eaae0032ceca77fc85e9dba642ac75e4ec6a70188b4 , build time : Mon, 02 Mar 2026 17:55:09 UTC
  
linux-rt-6.1.164-1.ph5.x86_64.rpm | size : 33M , sha256 : 6f7bffbec520263622eef5fde50b675643dd5d9e463cc53d9413fe6a4e66a97a , build time : Mon, 02 Mar 2026 17:55:11 UTC
  
linux-rt-devel-6.1.164-1.ph5.x86_64.rpm | size : 12M , sha256 : 879993256c9c4e48cd65024cea68b035dbee3683ddd8c987f033fe0885fab89d , build time : Mon, 02 Mar 2026 17:55:11 UTC
  
linux-rt-docs-6.1.164-1.ph5.x86_64.rpm | size : 9.3M , sha256 : a29d100f0a00eaa0988ac8e89b44cae794a3225e16ffd64fd4bc5cd96c9227ee , build time : Mon, 02 Mar 2026 17:55:11 UTC
  
linux-rt-drivers-intel-i40e-2.25.7-8.0601164001.ph5.x86_64.rpm | size : 260K , sha256 : 72cac331bca15cb5524232b518d4cd695f1d4ee62bb2f5fb56aefe437a198eb8 , build time : Mon, 02 Mar 2026 18:41:21 UTC
  
linux-rt-drivers-intel-i40e-docs-2.25.7-8.0601164001.ph5.x86_64.rpm | size : 12K , sha256 : b126bb48093806aa758c553c0f420bc33e0e7bf13b69fad207409fd3e903d0bb , build time : Mon, 02 Mar 2026 18:41:21 UTC
  
linux-rt-drivers-intel-iavf-4.11.1-7.0601164001.ph5.x86_64.rpm | size : 108K , sha256 : d8bbe63a0ac87409fd4052884f39a7e823828af906c1a0f43e4619b81ddbaf83 , build time : Mon, 02 Mar 2026 18:41:20 UTC
  
linux-rt-drivers-intel-iavf-docs-4.11.1-7.0601164001.ph5.x86_64.rpm | size : 12K , sha256 : a9459b3fb2ddd5ec42771b14fe572da570836187299388752c8fa51a22f79196 , build time : Mon, 02 Mar 2026 18:41:20 UTC
  
linux-rt-drivers-intel-ice-1.14.9-7.0601164001.ph5.x86_64.rpm | size : 500K , sha256 : d81fdc9d613e72a03a58ba4c8e03dc3f95f145a73e93ad064ebe56b17604057f , build time : Mon, 02 Mar 2026 18:41:19 UTC
  
linux-rt-drivers-intel-ice-docs-1.14.9-7.0601164001.ph5.x86_64.rpm | size : 48K , sha256 : 67652c5b6273bf9efb2ec5aa877fba728ac12c2abdf6b8c915305ad531320355 , build time : Mon, 02 Mar 2026 18:41:19 UTC
  
linux-rt-stalld-ebpf-plugin-6.1.164-1.ph5.x86_64.rpm | size : 80K , sha256 : bf3b48aa82ea2b0ea191bcd78070d592811c11668c76ba131a7cdc07f671c486 , build time : Mon, 02 Mar 2026 17:55:11 UTC
  
linux-tools-6.1.164-1.ph5.x86_64.rpm | size : 2.1M , sha256 : 5a42c35aac622218fe25475a4789190d0e852a659eaca6c23154bfdfb8cb89a4 , build time : Mon, 02 Mar 2026 17:55:09 UTC
