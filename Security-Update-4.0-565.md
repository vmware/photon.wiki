



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-4.0-0565
  
Type            : Security
  
Severity        : ['Important']
  
Issue date      : 2024-02-15
  
Affected Release: 4.0

## Details
  
Updates of ['linux-rt', 'linux-secure', 'linux', 'unbound', 'linux-aws'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-rt - ['[CVE-2024-1086](https://nvd.nist.gov/vuln/detail/CVE-2024-1086)']
  
linux-secure - ['[CVE-2024-1086](https://nvd.nist.gov/vuln/detail/CVE-2024-1086)']
  
linux - ['[CVE-2024-1086](https://nvd.nist.gov/vuln/detail/CVE-2024-1086)']
  
unbound - ['[CVE-2023-50387](https://nvd.nist.gov/vuln/detail/CVE-2023-50387)', '[CVE-2023-50868](https://nvd.nist.gov/vuln/detail/CVE-2023-50868)']
  
linux-aws - ['[CVE-2024-1086](https://nvd.nist.gov/vuln/detail/CVE-2024-1086)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-rt', 'linux-secure', 'linux', 'linux-aws'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-rt-5.10.209-2.ph4.x86_64.rpm | size : 31M , sha256 : 99f78b13628108e7a94fcebd3227ee9def904b7c34f4773fa739b97d8dc6c5df , build time : Wed, 14 Feb 2024 20:29:22 UTC
  
linux-rt-devel-5.10.209-2.ph4.x86_64.rpm | size : 12M , sha256 : 49ea0a9f85262541cb40d2408e0f679a3b09dce0e093aea8a2fbe02c7a84ebd9 , build time : Wed, 14 Feb 2024 17:33:32 UTC
  
linux-rt-docs-5.10.209-2.ph4.x86_64.rpm | size : 7.8M , sha256 : 4a7ed9288f0cc3b51d3d8f8ed20f444678abddeff4c37f46a003f408ef2f2238 , build time : Wed, 14 Feb 2024 17:33:32 UTC
  
linux-secure-5.10.209-2.ph4.x86_64.rpm | size : 26M , sha256 : 96823670e801e9627c3311a45cb8f3d3f1e6b2a12c43875f9dd72d3c9b8f1b0b , build time : Wed, 14 Feb 2024 20:29:38 UTC
  
linux-secure-devel-5.10.209-2.ph4.x86_64.rpm | size : 12M , sha256 : b96052f3c208795b772c05e2ff793db34aed0bda572999e5d90b6e74704865f7 , build time : Wed, 14 Feb 2024 17:33:29 UTC
  
linux-secure-docs-5.10.209-2.ph4.x86_64.rpm | size : 7.8M , sha256 : bd73f956b883b10ce5b01e6da92dfe209d7cdd1a5f227e8babb05f840b695d83 , build time : Wed, 14 Feb 2024 17:33:29 UTC
  
linux-5.10.209-2.ph4.x86_64.rpm | size : 32M , sha256 : 7a943f718790a48eb5a86591714d5fcbc7faa7c57cad7e800ce0449d2aae7e55 , build time : Wed, 14 Feb 2024 20:25:38 UTC
  
linux-aws-5.10.209-2.ph4.x86_64.rpm | size : 25M , sha256 : 2f9906cda6fca719b035fae396598c6e2c378733aaa88cbe9845b87b74370988 , build time : Wed, 14 Feb 2024 17:33:29 UTC
  
linux-aws-devel-5.10.209-2.ph4.x86_64.rpm | size : 12M , sha256 : 7a321f9b306890ac3a0c597a3da197a68e61d226ab301dfc411d9b34662591f6 , build time : Wed, 14 Feb 2024 17:33:29 UTC
  
linux-aws-docs-5.10.209-2.ph4.x86_64.rpm | size : 7.8M , sha256 : c4721d4f04b1dba6c82ca3014644b5f0044805e43e2d3dfe95f5d718b7afb69f , build time : Wed, 14 Feb 2024 17:33:29 UTC
  
linux-aws-drivers-gpu-5.10.209-2.ph4.x86_64.rpm | size : 2.3M , sha256 : 0e55b8c44dc03f91a61f4531388e49f9f3ab320fcafde07f3129f8b68b329704 , build time : Wed, 14 Feb 2024 17:33:29 UTC
  
linux-aws-oprofile-5.10.209-2.ph4.x86_64.rpm | size : 48K , sha256 : 5f598c6b6882b469fdadca3ab0ff1fc03e36bb3b7b7839c6efda6537e761509c , build time : Wed, 14 Feb 2024 17:33:29 UTC
  
linux-aws-sound-5.10.209-2.ph4.x86_64.rpm | size : 272K , sha256 : 7eda936683ff72db0a0bdba4071ffccc5225683dd34e16b53de46d200672f2c8 , build time : Wed, 14 Feb 2024 17:33:29 UTC
  
linux-devel-5.10.209-2.ph4.x86_64.rpm | size : 12M , sha256 : d5f1a9b6ca452c0fd8948932678097f3e1ba2261066469ca449fc59f05674aa8 , build time : Wed, 14 Feb 2024 17:33:29 UTC
  
linux-docs-5.10.209-2.ph4.x86_64.rpm | size : 7.9M , sha256 : ca6abd104b3811e5eff0fcae1903d63ae06cfd2306b9afd559290324b321bc48 , build time : Wed, 14 Feb 2024 17:33:29 UTC
  
linux-drivers-gpu-5.10.209-2.ph4.x86_64.rpm | size : 3.8M , sha256 : bb085e46acbf3078b976c0a84fad210dbd097bfcdfce59ad1ed57b6f47fed366 , build time : Wed, 14 Feb 2024 17:33:29 UTC
  
linux-drivers-intel-sgx-5.10.209-2.ph4.x86_64.rpm | size : 64K , sha256 : 2f3bde31ece9d3e1f188e83d454ed8dee91da6cd586cbcbb0a84514af5b6ca1a , build time : Wed, 14 Feb 2024 17:33:29 UTC
  
linux-drivers-sound-5.10.209-2.ph4.x86_64.rpm | size : 664K , sha256 : 061b13cc9f464a56c565642f83147f6c97d5798df378a284b0b053889da59122 , build time : Wed, 14 Feb 2024 17:33:29 UTC
  
linux-esx-5.10.209-3.ph4.x86_64.rpm | size : 15M , sha256 : 26d0a3e1fbcdf68d3b0f58b7c1d54152e0afe81ab92bcddcd1a90132a52adeb8 , build time : Wed, 14 Feb 2024 20:26:37 UTC
  
linux-esx-devel-5.10.209-3.ph4.x86_64.rpm | size : 11M , sha256 : 7322d96c6519c4ee4c00a10943ca31617fc9f781a7240d5c5a78201bf329ac77 , build time : Wed, 14 Feb 2024 17:33:30 UTC
  
linux-esx-docs-5.10.209-3.ph4.x86_64.rpm | size : 7.9M , sha256 : fd62834dbbc3f04e99f1d252c866e56a528f236a035eacc795c63205ab387fd6 , build time : Wed, 14 Feb 2024 17:33:30 UTC
  
linux-oprofile-5.10.209-2.ph4.x86_64.rpm | size : 72K , sha256 : e71434fcfc47a5bb46e4756eb58f70d547328ef8c08583eeae64d1c5a8d07147 , build time : Wed, 14 Feb 2024 17:33:29 UTC
  
linux-python3-perf-5.10.209-2.ph4.x86_64.rpm | size : 176K , sha256 : a63337a4924f25d3f64c81116f57c65bdc6da45c90729db7a6cbde0f7916c2a1 , build time : Wed, 14 Feb 2024 17:33:29 UTC
  
linux-rt-5.10.209-2.ph4.x86_64.rpm | size : 31M , sha256 : 99f78b13628108e7a94fcebd3227ee9def904b7c34f4773fa739b97d8dc6c5df , build time : Wed, 14 Feb 2024 20:29:22 UTC
  
linux-rt-devel-5.10.209-2.ph4.x86_64.rpm | size : 12M , sha256 : 49ea0a9f85262541cb40d2408e0f679a3b09dce0e093aea8a2fbe02c7a84ebd9 , build time : Wed, 14 Feb 2024 17:33:32 UTC
  
linux-rt-docs-5.10.209-2.ph4.x86_64.rpm | size : 7.8M , sha256 : 4a7ed9288f0cc3b51d3d8f8ed20f444678abddeff4c37f46a003f408ef2f2238 , build time : Wed, 14 Feb 2024 17:33:32 UTC
  
linux-secure-5.10.209-2.ph4.x86_64.rpm | size : 26M , sha256 : 96823670e801e9627c3311a45cb8f3d3f1e6b2a12c43875f9dd72d3c9b8f1b0b , build time : Wed, 14 Feb 2024 20:29:38 UTC
  
linux-secure-devel-5.10.209-2.ph4.x86_64.rpm | size : 12M , sha256 : b96052f3c208795b772c05e2ff793db34aed0bda572999e5d90b6e74704865f7 , build time : Wed, 14 Feb 2024 17:33:29 UTC
  
linux-secure-docs-5.10.209-2.ph4.x86_64.rpm | size : 7.8M , sha256 : bd73f956b883b10ce5b01e6da92dfe209d7cdd1a5f227e8babb05f840b695d83 , build time : Wed, 14 Feb 2024 17:33:29 UTC
  
linux-tools-5.10.209-2.ph4.x86_64.rpm | size : 1.7M , sha256 : cb654c17eaf3380d917296f20899bc2bb5858b3b83d42e2f46d88241126964a5 , build time : Wed, 14 Feb 2024 17:33:29 UTC
  
unbound-1.16.3-1.ph4.x86_64.rpm | size : 828K , sha256 : 98bbdd1f08f20a091a0ba2f0ed3b346edbad77adfc470bb35b51659f3c48b715 , build time : Wed, 14 Feb 2024 17:33:22 UTC
  
unbound-devel-1.16.3-1.ph4.x86_64.rpm | size : 20K , sha256 : 2518426cf37b86ab27135ce3d78da33ba1387addb8235f1f0c33517a720ff4e2 , build time : Wed, 14 Feb 2024 17:33:22 UTC
  
unbound-docs-1.16.3-1.ph4.x86_64.rpm | size : 76K , sha256 : d6845cc444bca34ed06acc8ed8b4d5edfabc4cbc02fd65ec3a2994fcbea826c3 , build time : Wed, 14 Feb 2024 17:33:22 UTC
  
linux-aws-5.10.209-2.ph4.x86_64.rpm | size : 25M , sha256 : 2f9906cda6fca719b035fae396598c6e2c378733aaa88cbe9845b87b74370988 , build time : Wed, 14 Feb 2024 17:33:29 UTC
  
linux-aws-devel-5.10.209-2.ph4.x86_64.rpm | size : 12M , sha256 : 7a321f9b306890ac3a0c597a3da197a68e61d226ab301dfc411d9b34662591f6 , build time : Wed, 14 Feb 2024 17:33:29 UTC
  
linux-aws-docs-5.10.209-2.ph4.x86_64.rpm | size : 7.8M , sha256 : c4721d4f04b1dba6c82ca3014644b5f0044805e43e2d3dfe95f5d718b7afb69f , build time : Wed, 14 Feb 2024 17:33:29 UTC
  
linux-aws-drivers-gpu-5.10.209-2.ph4.x86_64.rpm | size : 2.3M , sha256 : 0e55b8c44dc03f91a61f4531388e49f9f3ab320fcafde07f3129f8b68b329704 , build time : Wed, 14 Feb 2024 17:33:29 UTC
  
linux-aws-oprofile-5.10.209-2.ph4.x86_64.rpm | size : 48K , sha256 : 5f598c6b6882b469fdadca3ab0ff1fc03e36bb3b7b7839c6efda6537e761509c , build time : Wed, 14 Feb 2024 17:33:29 UTC
  
linux-aws-sound-5.10.209-2.ph4.x86_64.rpm | size : 272K , sha256 : 7eda936683ff72db0a0bdba4071ffccc5225683dd34e16b53de46d200672f2c8 , build time : Wed, 14 Feb 2024 17:33:29 UTC
