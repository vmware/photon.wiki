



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
  
linux - ['[CVE-2025-38718](https://nvd.nist.gov/vuln/detail/CVE-2025-38718)', '[CVE-2025-68219](https://nvd.nist.gov/vuln/detail/CVE-2025-68219)', '[CVE-2026-22992](https://nvd.nist.gov/vuln/detail/CVE-2026-22992)', '[CVE-2026-22990](https://nvd.nist.gov/vuln/detail/CVE-2026-22990)', '[CVE-2026-22982](https://nvd.nist.gov/vuln/detail/CVE-2026-22982)', '[CVE-2026-22991](https://nvd.nist.gov/vuln/detail/CVE-2026-22991)', '[CVE-2025-40328](https://nvd.nist.gov/vuln/detail/CVE-2025-40328)', '[CVE-2026-22988](https://nvd.nist.gov/vuln/detail/CVE-2026-22988)', '[CVE-2026-22984](https://nvd.nist.gov/vuln/detail/CVE-2026-22984)', '[CVE-2026-22976](https://nvd.nist.gov/vuln/detail/CVE-2026-22976)']
  
linux-esx - ['[CVE-2025-38718](https://nvd.nist.gov/vuln/detail/CVE-2025-38718)', '[CVE-2025-68219](https://nvd.nist.gov/vuln/detail/CVE-2025-68219)', '[CVE-2026-22992](https://nvd.nist.gov/vuln/detail/CVE-2026-22992)', '[CVE-2026-22990](https://nvd.nist.gov/vuln/detail/CVE-2026-22990)', '[CVE-2026-22982](https://nvd.nist.gov/vuln/detail/CVE-2026-22982)', '[CVE-2026-22991](https://nvd.nist.gov/vuln/detail/CVE-2026-22991)', '[CVE-2025-40328](https://nvd.nist.gov/vuln/detail/CVE-2025-40328)', '[CVE-2026-22988](https://nvd.nist.gov/vuln/detail/CVE-2026-22988)', '[CVE-2026-22984](https://nvd.nist.gov/vuln/detail/CVE-2026-22984)', '[CVE-2026-22976](https://nvd.nist.gov/vuln/detail/CVE-2026-22976)']

### Moderate
  
linux - ['[CVE-2026-22977](https://nvd.nist.gov/vuln/detail/CVE-2026-22977)', '[CVE-2026-22994](https://nvd.nist.gov/vuln/detail/CVE-2026-22994)', '[CVE-2026-22979](https://nvd.nist.gov/vuln/detail/CVE-2026-22979)', '[CVE-2026-22980](https://nvd.nist.gov/vuln/detail/CVE-2026-22980)']
  
linux-esx - ['[CVE-2026-22977](https://nvd.nist.gov/vuln/detail/CVE-2026-22977)', '[CVE-2026-22994](https://nvd.nist.gov/vuln/detail/CVE-2026-22994)', '[CVE-2026-22979](https://nvd.nist.gov/vuln/detail/CVE-2026-22979)', '[CVE-2026-22980](https://nvd.nist.gov/vuln/detail/CVE-2026-22980)']

### Low
  
linux - ['[CVE-2025-68211](https://nvd.nist.gov/vuln/detail/CVE-2025-68211)', '[CVE-2026-22978](https://nvd.nist.gov/vuln/detail/CVE-2026-22978)']
  
linux-esx - ['[CVE-2025-68211](https://nvd.nist.gov/vuln/detail/CVE-2025-68211)', '[CVE-2026-22978](https://nvd.nist.gov/vuln/detail/CVE-2026-22978)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-6.12.60-13.ph5.x86_64.rpm | size : 53M , sha256 : 067b6e0da835f01667c1de737c8fb2e2ec4135f02a36f650c128527902f49f83 , build time : Sat, 24 Jan 2026 23:44:16 UTC
  
linux-devel-6.12.60-13.ph5.x86_64.rpm | size : 14M , sha256 : 72e2837f38d3a7ae1677fde08d43c5ec2e6f8d686acbabd106713825f37f6326 , build time : Sat, 24 Jan 2026 23:44:16 UTC
  
linux-docs-6.12.60-13.ph5.x86_64.rpm | size : 11M , sha256 : 164cd0cd424c223c17e76597eccd9d83a716a655c234849e5fd8d016d0b051e8 , build time : Sat, 24 Jan 2026 23:44:16 UTC
  
linux-drivers-gpu-6.12.60-13.ph5.x86_64.rpm | size : 7.9M , sha256 : dd47544b94e10e488671a740f829c5de61a274f7584a921817d68debae45ac94 , build time : Sat, 24 Jan 2026 23:44:16 UTC
  
linux-drivers-intel-i40e-2.28.10-1.0612060013.ph5.x86_64.rpm | size : 292K , sha256 : 42e04d90f9ffb8225715a43efe1abcb5d34bfc4085690074573156662b7f8628 , build time : Sun, 25 Jan 2026 00:45:30 UTC
  
linux-drivers-intel-i40e-docs-2.28.10-1.0612060013.ph5.x86_64.rpm | size : 40K , sha256 : 1d350e5c2d79eec3676286a3b6ded703ab53d773740809a209130fb6a42a1992 , build time : Sun, 25 Jan 2026 00:45:30 UTC
  
linux-drivers-intel-iavf-4.13.16-1.0612060013.ph5.x86_64.rpm | size : 120K , sha256 : 29d286d6ef8555f86978e449b4d81a84640a24613d7cf101d3af5f38e585ae6a , build time : Sun, 25 Jan 2026 00:45:30 UTC
  
linux-drivers-intel-iavf-docs-4.13.16-1.0612060013.ph5.x86_64.rpm | size : 20K , sha256 : bc60521023c919b573a463d4a68f2672d5a4f0e23bf182df604963bf80df6bcd , build time : Sun, 25 Jan 2026 00:45:30 UTC
  
linux-drivers-intel-ice-2.3.10-1.0612060013.ph5.x86_64.rpm | size : 592K , sha256 : 90f442d8e2a2c078594fab91c2315a68d634589a6f43ef0a251b1a9370cdfcc7 , build time : Sun, 25 Jan 2026 00:45:30 UTC
  
linux-drivers-intel-ice-docs-2.3.10-1.0612060013.ph5.x86_64.rpm | size : 52K , sha256 : cd50b3e37e18aa5a35fe477d6cd8f8d8fb4eff11749172ded96152a7ffe05259 , build time : Sun, 25 Jan 2026 00:45:30 UTC
  
linux-drivers-sound-6.12.60-13.ph5.x86_64.rpm | size : 968K , sha256 : 52781a8b3f0d6c4936a67d62d8fc5f4c97b8a2bd54ae454288d90827d74b3030 , build time : Sat, 24 Jan 2026 23:44:16 UTC
  
linux-esx-6.12.60-8.ph5.x86_64.rpm | size : 18M , sha256 : 96af0d4e0c1ce483a964117c140d16ae8913dadba68a2d58549c0dfee8c4ba45 , build time : Sat, 24 Jan 2026 23:46:25 UTC
  
linux-esx-devel-6.12.60-8.ph5.x86_64.rpm | size : 13M , sha256 : 85a7498c241e08f9b05c78ccf7d69c1d52cc28ce7b1a30364605dd166c0cb54f , build time : Sat, 24 Jan 2026 23:46:25 UTC
  
linux-esx-docs-6.12.60-8.ph5.x86_64.rpm | size : 11M , sha256 : f07de7884f078bff21833280e530dd12a0ce0854c36ee9811557e9848c3a9e47 , build time : Sat, 24 Jan 2026 23:46:25 UTC
  
linux-esx-drivers-intel-i40e-2.28.10-1.0612060008.ph5.x86_64.rpm | size : 228K , sha256 : 3e0c9a5a0d170158b2eb0a23bd1ebb8c995b73f15b920c546893a2629d34a070 , build time : Sun, 25 Jan 2026 00:13:52 UTC
  
linux-esx-drivers-intel-i40e-docs-2.28.10-1.0612060008.ph5.x86_64.rpm | size : 40K , sha256 : 02fe4fa32f2e25b763b32c39d52c2199e9cd16370ef5d16e361d97a82d6f1506 , build time : Sun, 25 Jan 2026 00:13:52 UTC
  
linux-esx-drivers-intel-iavf-4.13.16-1.0612060008.ph5.x86_64.rpm | size : 104K , sha256 : afb832548520134fec3ce71496cdffbfa2d6545c5fe8ebe0f5b9502700b1e850 , build time : Sun, 25 Jan 2026 00:13:52 UTC
  
linux-esx-drivers-intel-iavf-docs-4.13.16-1.0612060008.ph5.x86_64.rpm | size : 20K , sha256 : 4133f8258fab7b8062a25c31e804f468fd0bc93a80b547f438e3c4885de3ead8 , build time : Sun, 25 Jan 2026 00:13:52 UTC
  
linux-esx-drivers-intel-ice-2.3.10-1.0612060008.ph5.x86_64.rpm | size : 476K , sha256 : d2bff3dfbc99114af5a91212a2125c768717689f5f4a9b690d7f59bdc2e472d6 , build time : Sun, 25 Jan 2026 00:13:51 UTC
  
linux-esx-drivers-intel-ice-docs-2.3.10-1.0612060008.ph5.x86_64.rpm | size : 52K , sha256 : 170f229660ab7f8847df1da9950f9b2dba6bd90adb68ba46e94f1219ee18a58d , build time : Sun, 25 Jan 2026 00:13:51 UTC
  
linux-fips-canister-6.12.60-13.ph5.x86_64.rpm | size : 1.1M , sha256 : feefe5817dcefd1a322a233f8bd6642ea8b339b26119de8431abd834c8b795c9 , build time : Sat, 24 Jan 2026 23:44:16 UTC
  
linux-python3-perf-6.12.60-13.ph5.x86_64.rpm | size : 1.7M , sha256 : f73f9a599839899ac437c7e2c706f27d8d20ade8d87767709b5703d7aabec963 , build time : Sat, 24 Jan 2026 23:44:16 UTC
  
linux-tools-6.12.60-13.ph5.x86_64.rpm | size : 2.4M , sha256 : 9dc8650085b5290c06bb423ec3309061d1cd3a844976f7479fc274b828b8f65d , build time : Sat, 24 Jan 2026 23:44:16 UTC
  
linux-esx-6.12.60-8.ph5.x86_64.rpm | size : 18M , sha256 : 96af0d4e0c1ce483a964117c140d16ae8913dadba68a2d58549c0dfee8c4ba45 , build time : Sat, 24 Jan 2026 23:46:25 UTC
  
linux-esx-devel-6.12.60-8.ph5.x86_64.rpm | size : 13M , sha256 : 85a7498c241e08f9b05c78ccf7d69c1d52cc28ce7b1a30364605dd166c0cb54f , build time : Sat, 24 Jan 2026 23:46:25 UTC
  
linux-esx-docs-6.12.60-8.ph5.x86_64.rpm | size : 11M , sha256 : f07de7884f078bff21833280e530dd12a0ce0854c36ee9811557e9848c3a9e47 , build time : Sat, 24 Jan 2026 23:46:25 UTC
  
linux-esx-drivers-intel-i40e-2.28.10-1.0612060008.ph5.x86_64.rpm | size : 228K , sha256 : 3e0c9a5a0d170158b2eb0a23bd1ebb8c995b73f15b920c546893a2629d34a070 , build time : Sun, 25 Jan 2026 00:13:52 UTC
  
linux-esx-drivers-intel-i40e-docs-2.28.10-1.0612060008.ph5.x86_64.rpm | size : 40K , sha256 : 02fe4fa32f2e25b763b32c39d52c2199e9cd16370ef5d16e361d97a82d6f1506 , build time : Sun, 25 Jan 2026 00:13:52 UTC
  
linux-esx-drivers-intel-iavf-4.13.16-1.0612060008.ph5.x86_64.rpm | size : 104K , sha256 : afb832548520134fec3ce71496cdffbfa2d6545c5fe8ebe0f5b9502700b1e850 , build time : Sun, 25 Jan 2026 00:13:52 UTC
  
linux-esx-drivers-intel-iavf-docs-4.13.16-1.0612060008.ph5.x86_64.rpm | size : 20K , sha256 : 4133f8258fab7b8062a25c31e804f468fd0bc93a80b547f438e3c4885de3ead8 , build time : Sun, 25 Jan 2026 00:13:52 UTC
  
linux-esx-drivers-intel-ice-2.3.10-1.0612060008.ph5.x86_64.rpm | size : 476K , sha256 : d2bff3dfbc99114af5a91212a2125c768717689f5f4a9b690d7f59bdc2e472d6 , build time : Sun, 25 Jan 2026 00:13:51 UTC
  
linux-esx-drivers-intel-ice-docs-2.3.10-1.0612060008.ph5.x86_64.rpm | size : 52K , sha256 : 170f229660ab7f8847df1da9950f9b2dba6bd90adb68ba46e94f1219ee18a58d , build time : Sun, 25 Jan 2026 00:13:51 UTC
