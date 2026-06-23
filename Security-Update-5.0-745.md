



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2026-5.0-0745
  
Type            : Security
  
Severity        : ['Important', 'Moderate', 'Low']
  
Issue date      : 2026-01-25
  
Affected Release: 5.0

## Details
  
Updates of ['linux', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2025-38718](https://nvd.nist.gov/vuln/detail/CVE-2025-38718)', '[CVE-2025-68219](https://nvd.nist.gov/vuln/detail/CVE-2025-68219)', '[CVE-2025-40328](https://nvd.nist.gov/vuln/detail/CVE-2025-40328)', '[CVE-2026-22984](https://nvd.nist.gov/vuln/detail/CVE-2026-22984)', '[CVE-2026-22980](https://nvd.nist.gov/vuln/detail/CVE-2026-22980)']
  
linux-esx - ['[CVE-2025-38718](https://nvd.nist.gov/vuln/detail/CVE-2025-38718)', '[CVE-2025-68219](https://nvd.nist.gov/vuln/detail/CVE-2025-68219)', '[CVE-2025-40328](https://nvd.nist.gov/vuln/detail/CVE-2025-40328)', '[CVE-2026-22984](https://nvd.nist.gov/vuln/detail/CVE-2026-22984)', '[CVE-2026-22980](https://nvd.nist.gov/vuln/detail/CVE-2026-22980)']

### Moderate
  
linux - ['[CVE-2026-22982](https://nvd.nist.gov/vuln/detail/CVE-2026-22982)', '[CVE-2025-68211](https://nvd.nist.gov/vuln/detail/CVE-2025-68211)', '[CVE-2026-22988](https://nvd.nist.gov/vuln/detail/CVE-2026-22988)', '[CVE-2026-22991](https://nvd.nist.gov/vuln/detail/CVE-2026-22991)', '[CVE-2026-22977](https://nvd.nist.gov/vuln/detail/CVE-2026-22977)', '[CVE-2026-22992](https://nvd.nist.gov/vuln/detail/CVE-2026-22992)', '[CVE-2026-22994](https://nvd.nist.gov/vuln/detail/CVE-2026-22994)', '[CVE-2026-22979](https://nvd.nist.gov/vuln/detail/CVE-2026-22979)', '[CVE-2026-22990](https://nvd.nist.gov/vuln/detail/CVE-2026-22990)', '[CVE-2026-22976](https://nvd.nist.gov/vuln/detail/CVE-2026-22976)']
  
linux-esx - ['[CVE-2026-22982](https://nvd.nist.gov/vuln/detail/CVE-2026-22982)', '[CVE-2025-68211](https://nvd.nist.gov/vuln/detail/CVE-2025-68211)', '[CVE-2026-22988](https://nvd.nist.gov/vuln/detail/CVE-2026-22988)', '[CVE-2026-22991](https://nvd.nist.gov/vuln/detail/CVE-2026-22991)', '[CVE-2026-22977](https://nvd.nist.gov/vuln/detail/CVE-2026-22977)', '[CVE-2026-22992](https://nvd.nist.gov/vuln/detail/CVE-2026-22992)', '[CVE-2026-22994](https://nvd.nist.gov/vuln/detail/CVE-2026-22994)', '[CVE-2026-22979](https://nvd.nist.gov/vuln/detail/CVE-2026-22979)', '[CVE-2026-22990](https://nvd.nist.gov/vuln/detail/CVE-2026-22990)', '[CVE-2026-22976](https://nvd.nist.gov/vuln/detail/CVE-2026-22976)']

### Low
  
linux - ['[CVE-2026-22978](https://nvd.nist.gov/vuln/detail/CVE-2026-22978)']
  
linux-esx - ['[CVE-2026-22978](https://nvd.nist.gov/vuln/detail/CVE-2026-22978)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-6.1.161-1.ph5.x86_64.rpm | size : 46M , sha256 : 5fae385fa4aa2cfd135f7b99bb8c4719b5f7af3d4dcb77e57240d0076749face , build time : Sat, 24 Jan 2026 22:18:36 UTC
  
linux-6.12.60-13.ph5.x86_64.rpm | size : 53M , sha256 : 067b6e0da835f01667c1de737c8fb2e2ec4135f02a36f650c128527902f49f83 , build time : Sat, 24 Jan 2026 23:44:16 UTC
  
linux-devel-6.1.161-1.ph5.x86_64.rpm | size : 13M , sha256 : 3e52e20f0de8f641af8996b3b8e731e825166a31b831fb2f345e7bc67cda22ab , build time : Sat, 24 Jan 2026 22:18:36 UTC
  
linux-devel-6.12.60-13.ph5.x86_64.rpm | size : 14M , sha256 : 72e2837f38d3a7ae1677fde08d43c5ec2e6f8d686acbabd106713825f37f6326 , build time : Sat, 24 Jan 2026 23:44:16 UTC
  
linux-docs-6.1.161-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 82d005a45d74a4957119b1dbec6856b05bdc33b0ed819037f6d4b604acd83fc5 , build time : Sat, 24 Jan 2026 22:18:36 UTC
  
linux-docs-6.12.60-13.ph5.x86_64.rpm | size : 11M , sha256 : 164cd0cd424c223c17e76597eccd9d83a716a655c234849e5fd8d016d0b051e8 , build time : Sat, 24 Jan 2026 23:44:16 UTC
  
linux-drivers-gpu-6.1.161-1.ph5.x86_64.rpm | size : 5.2M , sha256 : ffa5c85019596df15b67fe5b7cb0102a273896b0f31c2a8306257e68fd72a7b6 , build time : Sat, 24 Jan 2026 22:18:36 UTC
  
linux-drivers-gpu-6.12.60-13.ph5.x86_64.rpm | size : 7.9M , sha256 : dd47544b94e10e488671a740f829c5de61a274f7584a921817d68debae45ac94 , build time : Sat, 24 Jan 2026 23:44:16 UTC
  
linux-drivers-intel-i40e-2.22.18-10.0601161001.ph5.x86_64.rpm | size : 268K , sha256 : 30bad5cfc91b0d2cd320386f4b9b9a8b5d8655dffe6e79d19c7589d6dcb14754 , build time : Sat, 24 Jan 2026 23:16:00 UTC
  
linux-drivers-intel-i40e-2.28.10-1.0612060013.ph5.x86_64.rpm | size : 292K , sha256 : 42e04d90f9ffb8225715a43efe1abcb5d34bfc4085690074573156662b7f8628 , build time : Sun, 25 Jan 2026 00:45:30 UTC
  
linux-drivers-intel-i40e-docs-2.22.18-10.0601161001.ph5.x86_64.rpm | size : 12K , sha256 : 7aff02ebda86dd11c5dda9452f0026ab586297f96391019ebbd59ca02fc919e8 , build time : Sat, 24 Jan 2026 23:16:00 UTC
  
linux-drivers-intel-i40e-docs-2.28.10-1.0612060013.ph5.x86_64.rpm | size : 40K , sha256 : 1d350e5c2d79eec3676286a3b6ded703ab53d773740809a209130fb6a42a1992 , build time : Sun, 25 Jan 2026 00:45:30 UTC
  
linux-drivers-intel-iavf-4.13.16-1.0612060013.ph5.x86_64.rpm | size : 120K , sha256 : 29d286d6ef8555f86978e449b4d81a84640a24613d7cf101d3af5f38e585ae6a , build time : Sun, 25 Jan 2026 00:45:30 UTC
  
linux-drivers-intel-iavf-4.9.5-9.0601161001.ph5.x86_64.rpm | size : 108K , sha256 : c277ab5de7880b4ef92b35c330ddb9e3e3ae7c744586405b4e0e733e54a6a08c , build time : Sat, 24 Jan 2026 23:16:01 UTC
  
linux-drivers-intel-iavf-docs-4.13.16-1.0612060013.ph5.x86_64.rpm | size : 20K , sha256 : bc60521023c919b573a463d4a68f2672d5a4f0e23bf182df604963bf80df6bcd , build time : Sun, 25 Jan 2026 00:45:30 UTC
  
linux-drivers-intel-iavf-docs-4.9.5-9.0601161001.ph5.x86_64.rpm | size : 12K , sha256 : 94531b412812ae8251f9cc534da9ae0e699841cb9f702e67b513eac335ff2691 , build time : Sat, 24 Jan 2026 23:16:01 UTC
  
linux-drivers-intel-ice-1.13.7-9.0601161001.ph5.x86_64.rpm | size : 528K , sha256 : 21a5d3e4e70f45cae5635caa485b7600ace2e4af482a3c1e65ea2929f52e2ccd , build time : Sat, 24 Jan 2026 23:16:00 UTC
  
linux-drivers-intel-ice-2.3.10-1.0612060013.ph5.x86_64.rpm | size : 592K , sha256 : 90f442d8e2a2c078594fab91c2315a68d634589a6f43ef0a251b1a9370cdfcc7 , build time : Sun, 25 Jan 2026 00:45:30 UTC
  
linux-drivers-intel-ice-docs-1.13.7-9.0601161001.ph5.x86_64.rpm | size : 12K , sha256 : 1c76620ff414bd4c0841693f746c46e6cbc67905fae694d6796e3fc6cd51a6e0 , build time : Sat, 24 Jan 2026 23:16:00 UTC
  
linux-drivers-intel-ice-docs-2.3.10-1.0612060013.ph5.x86_64.rpm | size : 52K , sha256 : cd50b3e37e18aa5a35fe477d6cd8f8d8fb4eff11749172ded96152a7ffe05259 , build time : Sun, 25 Jan 2026 00:45:30 UTC
  
linux-drivers-sound-6.1.161-1.ph5.x86_64.rpm | size : 1012K , sha256 : 86661fc51edb6a5cc2a88d4f7926275a8c3e0e919cca87da76f45ea7441454b8 , build time : Sat, 24 Jan 2026 22:18:36 UTC
  
linux-drivers-sound-6.12.60-13.ph5.x86_64.rpm | size : 968K , sha256 : 52781a8b3f0d6c4936a67d62d8fc5f4c97b8a2bd54ae454288d90827d74b3030 , build time : Sat, 24 Jan 2026 23:44:16 UTC
  
linux-esx-6.1.161-1.ph5.x86_64.rpm | size : 17M , sha256 : 590b3cc5dd5bda84bc9e6741f030fd03e63a6ab08e55e99f0381b7e7f3a200db , build time : Sat, 24 Jan 2026 22:18:34 UTC
  
linux-esx-6.12.60-8.ph5.x86_64.rpm | size : 18M , sha256 : 96af0d4e0c1ce483a964117c140d16ae8913dadba68a2d58549c0dfee8c4ba45 , build time : Sat, 24 Jan 2026 23:46:25 UTC
  
linux-esx-devel-6.1.161-1.ph5.x86_64.rpm | size : 12M , sha256 : fa7c19877b220d64b2e6339a31d599f10e7b9d91cfc6d6902bc0c72eff8b6606 , build time : Sat, 24 Jan 2026 22:18:34 UTC
  
linux-esx-devel-6.12.60-8.ph5.x86_64.rpm | size : 13M , sha256 : 85a7498c241e08f9b05c78ccf7d69c1d52cc28ce7b1a30364605dd166c0cb54f , build time : Sat, 24 Jan 2026 23:46:25 UTC
  
linux-esx-docs-6.1.161-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 42fe8f37f4200915cddbf6c613a017b83354e8b7efd1b39e7642a725e8ccec56 , build time : Sat, 24 Jan 2026 22:18:34 UTC
  
linux-esx-docs-6.12.60-8.ph5.x86_64.rpm | size : 11M , sha256 : f07de7884f078bff21833280e530dd12a0ce0854c36ee9811557e9848c3a9e47 , build time : Sat, 24 Jan 2026 23:46:25 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-10.0601161001.ph5.x86_64.rpm | size : 232K , sha256 : 0407c7ddc9d030e75ef7b7cfa141574aa61db78c726c56306b790c60d03c33f1 , build time : Sat, 24 Jan 2026 22:51:18 UTC
  
linux-esx-drivers-intel-i40e-2.28.10-1.0612060008.ph5.x86_64.rpm | size : 228K , sha256 : 3e0c9a5a0d170158b2eb0a23bd1ebb8c995b73f15b920c546893a2629d34a070 , build time : Sun, 25 Jan 2026 00:13:52 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-10.0601161001.ph5.x86_64.rpm | size : 12K , sha256 : ce9922cea45baa59ee7997a6e29c571f2b7531eaf215e5b6c53c2439d07f0f45 , build time : Sat, 24 Jan 2026 22:51:18 UTC
  
linux-esx-drivers-intel-i40e-docs-2.28.10-1.0612060008.ph5.x86_64.rpm | size : 40K , sha256 : 02fe4fa32f2e25b763b32c39d52c2199e9cd16370ef5d16e361d97a82d6f1506 , build time : Sun, 25 Jan 2026 00:13:52 UTC
  
linux-esx-drivers-intel-iavf-4.13.16-1.0612060008.ph5.x86_64.rpm | size : 104K , sha256 : afb832548520134fec3ce71496cdffbfa2d6545c5fe8ebe0f5b9502700b1e850 , build time : Sun, 25 Jan 2026 00:13:52 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-9.0601161001.ph5.x86_64.rpm | size : 96K , sha256 : 02b497e3b6d100847399779b870c4d8da47636ce12bcf56ab5824ddcdd1266e0 , build time : Sat, 24 Jan 2026 22:51:18 UTC
  
linux-esx-drivers-intel-iavf-docs-4.13.16-1.0612060008.ph5.x86_64.rpm | size : 20K , sha256 : 4133f8258fab7b8062a25c31e804f468fd0bc93a80b547f438e3c4885de3ead8 , build time : Sun, 25 Jan 2026 00:13:52 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-9.0601161001.ph5.x86_64.rpm | size : 12K , sha256 : c31c64b8208c0353a92cfd667df43dc6d8be45fbf8b8ccd1b3eb99e4eb86e408 , build time : Sat, 24 Jan 2026 22:51:18 UTC
  
linux-esx-drivers-intel-ice-1.13.7-9.0601161001.ph5.x86_64.rpm | size : 456K , sha256 : a9b4ce4b6fb28ebd040bb68184700dc2f6c3fe4347e038ee42d8a9e1b73b31ec , build time : Sat, 24 Jan 2026 22:52:44 UTC
  
linux-esx-drivers-intel-ice-2.3.10-1.0612060008.ph5.x86_64.rpm | size : 476K , sha256 : d2bff3dfbc99114af5a91212a2125c768717689f5f4a9b690d7f59bdc2e472d6 , build time : Sun, 25 Jan 2026 00:13:51 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-9.0601161001.ph5.x86_64.rpm | size : 12K , sha256 : c3a362bdacbd26c5e13c8c1c311702d276e204ba5df18088fca43cc5e737b703 , build time : Sat, 24 Jan 2026 22:52:44 UTC
  
linux-esx-drivers-intel-ice-docs-2.3.10-1.0612060008.ph5.x86_64.rpm | size : 52K , sha256 : 170f229660ab7f8847df1da9950f9b2dba6bd90adb68ba46e94f1219ee18a58d , build time : Sun, 25 Jan 2026 00:13:51 UTC
  
linux-fips-canister-6.12.60-13.ph5.x86_64.rpm | size : 1.1M , sha256 : feefe5817dcefd1a322a233f8bd6642ea8b339b26119de8431abd834c8b795c9 , build time : Sat, 24 Jan 2026 23:44:16 UTC
  
linux-python3-perf-6.1.161-1.ph5.x86_64.rpm | size : 220K , sha256 : 6a61906d21378037f12bcf23ba4fdc93d1f18a0b4655bae9004dca477a633cd6 , build time : Sat, 24 Jan 2026 22:18:36 UTC
  
linux-python3-perf-6.12.60-13.ph5.x86_64.rpm | size : 1.7M , sha256 : f73f9a599839899ac437c7e2c706f27d8d20ade8d87767709b5703d7aabec963 , build time : Sat, 24 Jan 2026 23:44:16 UTC
  
linux-rt-6.1.161-1.ph5.x86_64.rpm | size : 33M , sha256 : 613bab153aafa06c0b0621e2cac3bfa04a6ee6fd5e32586910daa84648129765 , build time : Sat, 24 Jan 2026 22:18:38 UTC
  
linux-rt-devel-6.1.161-1.ph5.x86_64.rpm | size : 12M , sha256 : e6850815dd2e5dcea14a43ebb4d5c141c8581d9afb316311e1b0a89b0422ad33 , build time : Sat, 24 Jan 2026 22:18:38 UTC
  
linux-rt-docs-6.1.161-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 27170d24e97e3e17d3b1f71d54368f73300c8c37ae1615f8dbe1776eac948595 , build time : Sat, 24 Jan 2026 22:18:38 UTC
  
linux-rt-drivers-intel-i40e-2.25.7-8.0601161001.ph5.x86_64.rpm | size : 260K , sha256 : 7d3da787350583d04586471064e0d6db5cdc1075141a7524ef6185afa279fcfa , build time : Sat, 24 Jan 2026 23:04:46 UTC
  
linux-rt-drivers-intel-i40e-docs-2.25.7-8.0601161001.ph5.x86_64.rpm | size : 12K , sha256 : 979751f82e8ecdc5bf5e46e3dcf4d62bb1728f294cb512540048dbe08038707e , build time : Sat, 24 Jan 2026 23:04:46 UTC
  
linux-rt-drivers-intel-iavf-4.11.1-7.0601161001.ph5.x86_64.rpm | size : 108K , sha256 : e9a2c3ee543dae1276a2206792093f19f8b2ebfc2067a8fadb99e844d6f6f068 , build time : Sat, 24 Jan 2026 23:04:46 UTC
  
linux-rt-drivers-intel-iavf-docs-4.11.1-7.0601161001.ph5.x86_64.rpm | size : 12K , sha256 : 7ab38903cab44a548b6adcb109e312a09023d14af904442cd2d3e11708902b8d , build time : Sat, 24 Jan 2026 23:04:46 UTC
  
linux-rt-drivers-intel-ice-1.14.9-7.0601161001.ph5.x86_64.rpm | size : 500K , sha256 : 8a3dbf64da3789cbca231e0a85f4c36111c025822869ea8e42e8b38ee98ae0e0 , build time : Sat, 24 Jan 2026 23:04:46 UTC
  
linux-rt-drivers-intel-ice-docs-1.14.9-7.0601161001.ph5.x86_64.rpm | size : 48K , sha256 : 645e414c91181f9290d9df73611e34c4a737f4be9398843ee2df81ec81eb0146 , build time : Sat, 24 Jan 2026 23:04:46 UTC
  
linux-rt-stalld-ebpf-plugin-6.1.161-1.ph5.x86_64.rpm | size : 80K , sha256 : 18e0b9ed0c834fad7ecc9ecccab7a64d58082c49e0aa9b0ef7ece61950a2949b , build time : Sat, 24 Jan 2026 22:18:38 UTC
  
linux-tools-6.1.161-1.ph5.x86_64.rpm | size : 2.1M , sha256 : c98fe9dbb679f10bcdf004a4142880348a2939e083aa30eeda40d9190052001c , build time : Sat, 24 Jan 2026 22:18:36 UTC
  
linux-tools-6.12.60-13.ph5.x86_64.rpm | size : 2.4M , sha256 : 9dc8650085b5290c06bb423ec3309061d1cd3a844976f7479fc274b828b8f65d , build time : Sat, 24 Jan 2026 23:44:16 UTC
  
linux-esx-6.1.161-1.ph5.x86_64.rpm | size : 17M , sha256 : 590b3cc5dd5bda84bc9e6741f030fd03e63a6ab08e55e99f0381b7e7f3a200db , build time : Sat, 24 Jan 2026 22:18:34 UTC
  
linux-esx-6.12.60-8.ph5.x86_64.rpm | size : 18M , sha256 : 96af0d4e0c1ce483a964117c140d16ae8913dadba68a2d58549c0dfee8c4ba45 , build time : Sat, 24 Jan 2026 23:46:25 UTC
  
linux-esx-devel-6.1.161-1.ph5.x86_64.rpm | size : 12M , sha256 : fa7c19877b220d64b2e6339a31d599f10e7b9d91cfc6d6902bc0c72eff8b6606 , build time : Sat, 24 Jan 2026 22:18:34 UTC
  
linux-esx-devel-6.12.60-8.ph5.x86_64.rpm | size : 13M , sha256 : 85a7498c241e08f9b05c78ccf7d69c1d52cc28ce7b1a30364605dd166c0cb54f , build time : Sat, 24 Jan 2026 23:46:25 UTC
  
linux-esx-docs-6.1.161-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 42fe8f37f4200915cddbf6c613a017b83354e8b7efd1b39e7642a725e8ccec56 , build time : Sat, 24 Jan 2026 22:18:34 UTC
  
linux-esx-docs-6.12.60-8.ph5.x86_64.rpm | size : 11M , sha256 : f07de7884f078bff21833280e530dd12a0ce0854c36ee9811557e9848c3a9e47 , build time : Sat, 24 Jan 2026 23:46:25 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-10.0601161001.ph5.x86_64.rpm | size : 232K , sha256 : 0407c7ddc9d030e75ef7b7cfa141574aa61db78c726c56306b790c60d03c33f1 , build time : Sat, 24 Jan 2026 22:51:18 UTC
  
linux-esx-drivers-intel-i40e-2.28.10-1.0612060008.ph5.x86_64.rpm | size : 228K , sha256 : 3e0c9a5a0d170158b2eb0a23bd1ebb8c995b73f15b920c546893a2629d34a070 , build time : Sun, 25 Jan 2026 00:13:52 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-10.0601161001.ph5.x86_64.rpm | size : 12K , sha256 : ce9922cea45baa59ee7997a6e29c571f2b7531eaf215e5b6c53c2439d07f0f45 , build time : Sat, 24 Jan 2026 22:51:18 UTC
  
linux-esx-drivers-intel-i40e-docs-2.28.10-1.0612060008.ph5.x86_64.rpm | size : 40K , sha256 : 02fe4fa32f2e25b763b32c39d52c2199e9cd16370ef5d16e361d97a82d6f1506 , build time : Sun, 25 Jan 2026 00:13:52 UTC
  
linux-esx-drivers-intel-iavf-4.13.16-1.0612060008.ph5.x86_64.rpm | size : 104K , sha256 : afb832548520134fec3ce71496cdffbfa2d6545c5fe8ebe0f5b9502700b1e850 , build time : Sun, 25 Jan 2026 00:13:52 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-9.0601161001.ph5.x86_64.rpm | size : 96K , sha256 : 02b497e3b6d100847399779b870c4d8da47636ce12bcf56ab5824ddcdd1266e0 , build time : Sat, 24 Jan 2026 22:51:18 UTC
  
linux-esx-drivers-intel-iavf-docs-4.13.16-1.0612060008.ph5.x86_64.rpm | size : 20K , sha256 : 4133f8258fab7b8062a25c31e804f468fd0bc93a80b547f438e3c4885de3ead8 , build time : Sun, 25 Jan 2026 00:13:52 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-9.0601161001.ph5.x86_64.rpm | size : 12K , sha256 : c31c64b8208c0353a92cfd667df43dc6d8be45fbf8b8ccd1b3eb99e4eb86e408 , build time : Sat, 24 Jan 2026 22:51:18 UTC
  
linux-esx-drivers-intel-ice-1.13.7-9.0601161001.ph5.x86_64.rpm | size : 456K , sha256 : a9b4ce4b6fb28ebd040bb68184700dc2f6c3fe4347e038ee42d8a9e1b73b31ec , build time : Sat, 24 Jan 2026 22:52:44 UTC
  
linux-esx-drivers-intel-ice-2.3.10-1.0612060008.ph5.x86_64.rpm | size : 476K , sha256 : d2bff3dfbc99114af5a91212a2125c768717689f5f4a9b690d7f59bdc2e472d6 , build time : Sun, 25 Jan 2026 00:13:51 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-9.0601161001.ph5.x86_64.rpm | size : 12K , sha256 : c3a362bdacbd26c5e13c8c1c311702d276e204ba5df18088fca43cc5e737b703 , build time : Sat, 24 Jan 2026 22:52:44 UTC
  
linux-esx-drivers-intel-ice-docs-2.3.10-1.0612060008.ph5.x86_64.rpm | size : 52K , sha256 : 170f229660ab7f8847df1da9950f9b2dba6bd90adb68ba46e94f1219ee18a58d , build time : Sun, 25 Jan 2026 00:13:51 UTC
