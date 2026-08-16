



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-5.0-91-0195
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2024-01-25
  
Affected Release: 5.0-91

## Details
  
Updates of ['powershell', 'linux-secure', 'linux', 'gnutls', 'linux-rt', 'ntpsec', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
powershell - ['[CVE-2024-0057](https://nvd.nist.gov/vuln/detail/CVE-2024-0057)']

### Important
  
gnutls - ['[CVE-2024-0567](https://nvd.nist.gov/vuln/detail/CVE-2024-0567)', '[CVE-2024-0553](https://nvd.nist.gov/vuln/detail/CVE-2024-0553)']
  
ntpsec - ['[CVE-2023-4012](https://nvd.nist.gov/vuln/detail/CVE-2023-4012)']

### Moderate
  
linux-secure - ['[CVE-2024-0340](https://nvd.nist.gov/vuln/detail/CVE-2024-0340)']
  
linux - ['[CVE-2024-0340](https://nvd.nist.gov/vuln/detail/CVE-2024-0340)']
  
linux-rt - ['[CVE-2024-0340](https://nvd.nist.gov/vuln/detail/CVE-2024-0340)']
  
linux-esx - ['[CVE-2024-0340](https://nvd.nist.gov/vuln/detail/CVE-2024-0340)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-secure', 'linux', 'linux-rt', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
powershell-7.4.1-1.ph5.x86_64.rpm | size : 14M , sha256 : b86aa8777dfee04e9c54286021b2426b14d3b8d295b3445689dc3f3be8b5b493 , build time : Thu, 25 Jan 2024 03:05:53 UTC
  
linux-secure-6.1.70-3.ph5.x86_64.rpm | size : 30M , sha256 : efac3ec81d1173d0826868b64b2d1a7ef80a5643c8392a67def4a0a852c1f3a1 , build time : Thu, 25 Jan 2024 05:28:00 UTC
  
linux-secure-devel-6.1.70-3.ph5.x86_64.rpm | size : 12M , sha256 : 3851de8d7b8cfcbb122f4ab81936424f716c449d06b140c35106aef4db7de0c7 , build time : Thu, 25 Jan 2024 02:42:50 UTC
  
linux-secure-docs-6.1.70-3.ph5.x86_64.rpm | size : 9.3M , sha256 : 65cfe38ff6295891bae8c0dd004ade2a082c33cb56039479add01cbeb3e4d19d , build time : Thu, 25 Jan 2024 02:42:50 UTC
  
linux-6.1.70-2.ph5.x86_64.rpm | size : 36M , sha256 : 629344bab09aa50edc714c4f5100cd8e9b441347b90ee0635863679d808a4dac , build time : Thu, 25 Jan 2024 05:29:25 UTC
  
linux-devel-6.1.70-2.ph5.x86_64.rpm | size : 12M , sha256 : c984a4d900bc7cede2c99bcc06ad4eebfe1d04d4c51de7c5bbc0374be18f0324 , build time : Thu, 25 Jan 2024 02:51:46 UTC
  
linux-docs-6.1.70-2.ph5.x86_64.rpm | size : 9.3M , sha256 : 6b9af919cebd47554d04f3cb1e90e59ac7f4ccf1cf4fcb76782df001fd8ff44f , build time : Thu, 25 Jan 2024 02:51:46 UTC
  
linux-drivers-gpu-6.1.70-2.ph5.x86_64.rpm | size : 4.8M , sha256 : a3a62393ddd000a7c63da529910c6c3513ea3a2170fe2ac946e8980303f24190 , build time : Thu, 25 Jan 2024 02:51:46 UTC
  
linux-drivers-sound-6.1.70-2.ph5.x86_64.rpm | size : 724K , sha256 : 36b487c98482468a3d85f4baf13bfa7fe8b799cfaa28796ad4b0adcedda10e4c , build time : Thu, 25 Jan 2024 02:51:46 UTC
  
linux-esx-6.1.70-2.ph5.x86_64.rpm | size : 17M , sha256 : 6d99a521dcbc3a087ddd8b9cf9fc14baebc14740a587aabcc04edc9143722839 , build time : Thu, 25 Jan 2024 05:29:19 UTC
  
linux-esx-devel-6.1.70-2.ph5.x86_64.rpm | size : 12M , sha256 : 78ef43cf348e5cac6d06e7e3d0c8ec719e4e93f4012e98bb37bb3add165398ae , build time : Thu, 25 Jan 2024 02:42:50 UTC
  
linux-esx-docs-6.1.70-2.ph5.x86_64.rpm | size : 9.3M , sha256 : 0d320596bc0cfabfdfa7d7bcbe39af47026b14ccbe859efbd0c15a6775d7d91d , build time : Thu, 25 Jan 2024 02:42:50 UTC
  
linux-python3-perf-6.1.70-2.ph5.x86_64.rpm | size : 200K , sha256 : a0916578b684eb558990e9e04b438adabca9b8d05ffc7a6565df8ac878f7507d , build time : Thu, 25 Jan 2024 02:51:46 UTC
  
linux-rt-6.1.70-3.ph5.x86_64.rpm | size : 33M , sha256 : 43e75896f52a34145c26ce0e821c76b5e6344d637cf3adf8be98ad95d9ccaf19 , build time : Thu, 25 Jan 2024 05:29:07 UTC
  
linux-rt-devel-6.1.70-3.ph5.x86_64.rpm | size : 12M , sha256 : 33a927dc83aa239bbac0a30ade77b264d7325298d38564763ce4da63c381d993 , build time : Thu, 25 Jan 2024 02:51:47 UTC
  
linux-rt-docs-6.1.70-3.ph5.x86_64.rpm | size : 9.2M , sha256 : 75a00adf26bb846a89b3706e4ee31dbffa64011cdb13a3a025859760fb2d7c87 , build time : Thu, 25 Jan 2024 02:51:47 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-1.0601070003.ph5.x86_64.rpm | size : 2.5M , sha256 : 3cb296efd1863edd27af121e09fdcab7f805cc2395aa2815b849a352811ff919 , build time : Thu, 25 Jan 2024 04:02:24 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-1.0601070003.ph5.x86_64.rpm | size : 2.6M , sha256 : a96e91a4203f76cea36833e09e2ba6fe8fbab3cc6c7de38ecf6ad0ba10bd4ee9 , build time : Thu, 25 Jan 2024 04:02:24 UTC
  
linux-rt-drivers-intel-i40e-docs-2.22.18-1.0601070003.ph5.x86_64.rpm | size : 12K , sha256 : b4a9c3dd4d63663a52dbd914fcfa9ab4cab4fa60c3f4235b63b91a0431c370df , build time : Thu, 25 Jan 2024 04:02:24 UTC
  
linux-rt-drivers-intel-i40e-docs-2.23.17-1.0601070003.ph5.x86_64.rpm | size : 12K , sha256 : de1d7a3678df287f0179d6e2ceb1af512051edac784282c03311c57e746a6023 , build time : Thu, 25 Jan 2024 04:02:24 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-1.0601070003.ph5.x86_64.rpm | size : 1.1M , sha256 : dfe18df0422d7d84a84771145e6817fd9c7eb3765b3c7bafccc67db727a7b2a2 , build time : Thu, 25 Jan 2024 04:02:24 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-1.0601070003.ph5.x86_64.rpm | size : 1.2M , sha256 : 4fe5eef7b410370d45e55e6ed75182e7864e1fa5aeccc9642c2867578c1b8dcf , build time : Thu, 25 Jan 2024 04:02:24 UTC
  
linux-rt-drivers-intel-iavf-4.9.1-1.0601070003.ph5.x86_64.rpm | size : 1.3M , sha256 : e90a8b5010138ce04bc992f0b760714f3091c588aa7af276e15adbb54ae93130 , build time : Thu, 25 Jan 2024 04:02:24 UTC
  
linux-rt-drivers-intel-iavf-docs-4.5.3-1.0601070003.ph5.x86_64.rpm | size : 12K , sha256 : a74db318ba0eb78e25685772eafcdc30d8a4827eb520dd0604f15694b4e23099 , build time : Thu, 25 Jan 2024 04:02:24 UTC
  
linux-rt-drivers-intel-iavf-docs-4.8.2-1.0601070003.ph5.x86_64.rpm | size : 12K , sha256 : 5d37fd787f141aee15b55ddaaf09ee4eb800d8558bf4df97c264f3d21aa98beb , build time : Thu, 25 Jan 2024 04:02:24 UTC
  
linux-rt-drivers-intel-iavf-docs-4.9.1-1.0601070003.ph5.x86_64.rpm | size : 12K , sha256 : 994c4664557d9c2e24224b2c97a3724cc635bda2e102b278f79380c1a9bbe4f9 , build time : Thu, 25 Jan 2024 04:02:24 UTC
  
linux-rt-drivers-intel-ice-1.11.14-1.0601070003.ph5.x86_64.rpm | size : 6.9M , sha256 : 637b3e8cca588500581075f0d4b1b5934789e4eeb047ded364baa98b31e56bd9 , build time : Thu, 25 Jan 2024 04:02:24 UTC
  
linux-rt-drivers-intel-ice-1.12.7-1.0601070003.ph5.x86_64.rpm | size : 7.6M , sha256 : 49861385c59b19d7c5f7ba73e16cad762538a1cb8b7c18cc7487ba1c2ad978f9 , build time : Thu, 25 Jan 2024 04:02:24 UTC
  
linux-rt-drivers-intel-ice-1.9.11-1.0601070003.ph5.x86_64.rpm | size : 6.2M , sha256 : a07904a9785b3d799b3b413fb3d493a7687c6100f043fc06d0a19012d81cc228 , build time : Thu, 25 Jan 2024 04:03:21 UTC
  
linux-rt-drivers-intel-ice-docs-1.11.14-1.0601070003.ph5.x86_64.rpm | size : 12K , sha256 : 83f57707eedf4d5355e84f1c608f2951048abe953743bf73ff14fc6f1ca3f9a3 , build time : Thu, 25 Jan 2024 04:02:24 UTC
  
linux-rt-drivers-intel-ice-docs-1.12.7-1.0601070003.ph5.x86_64.rpm | size : 12K , sha256 : c1bf1c3fd13dc7ca8beebd47000f5f48e15632a491fff14b870faf47223e9a19 , build time : Thu, 25 Jan 2024 04:02:24 UTC
  
linux-rt-drivers-intel-ice-docs-1.9.11-1.0601070003.ph5.x86_64.rpm | size : 12K , sha256 : d417e4571cf91f01922d8d3985ae0eede0ad5770a3a894b5661309193da043f5 , build time : Thu, 25 Jan 2024 04:03:21 UTC
  
linux-secure-6.1.70-3.ph5.x86_64.rpm | size : 30M , sha256 : efac3ec81d1173d0826868b64b2d1a7ef80a5643c8392a67def4a0a852c1f3a1 , build time : Thu, 25 Jan 2024 05:28:00 UTC
  
linux-secure-devel-6.1.70-3.ph5.x86_64.rpm | size : 12M , sha256 : 3851de8d7b8cfcbb122f4ab81936424f716c449d06b140c35106aef4db7de0c7 , build time : Thu, 25 Jan 2024 02:42:50 UTC
  
linux-secure-docs-6.1.70-3.ph5.x86_64.rpm | size : 9.3M , sha256 : 65cfe38ff6295891bae8c0dd004ade2a082c33cb56039479add01cbeb3e4d19d , build time : Thu, 25 Jan 2024 02:42:50 UTC
  
linux-tools-6.1.70-2.ph5.x86_64.rpm | size : 2.2M , sha256 : a299b8b35faa866cd767493d716ff49bc64daf9e0a59cc28f67ed4529085bd3b , build time : Thu, 25 Jan 2024 02:51:46 UTC
  
gnutls-3.7.10-2.ph5.x86_64.rpm | size : 1.5M , sha256 : 9cf44e2c273f590ff96bb7a0a42c3d58bebdb074606013357fbdd7851469ef95 , build time : Thu, 25 Jan 2024 02:42:43 UTC
  
gnutls-devel-3.7.10-2.ph5.x86_64.rpm | size : 1.2M , sha256 : c65c996191320492a8903008b90b562ccd8f579af5de1e7f6efadd85f895d6a7 , build time : Thu, 25 Jan 2024 02:42:43 UTC
  
linux-rt-6.1.70-3.ph5.x86_64.rpm | size : 33M , sha256 : 43e75896f52a34145c26ce0e821c76b5e6344d637cf3adf8be98ad95d9ccaf19 , build time : Thu, 25 Jan 2024 05:29:07 UTC
  
linux-rt-devel-6.1.70-3.ph5.x86_64.rpm | size : 12M , sha256 : 33a927dc83aa239bbac0a30ade77b264d7325298d38564763ce4da63c381d993 , build time : Thu, 25 Jan 2024 02:51:47 UTC
  
linux-rt-docs-6.1.70-3.ph5.x86_64.rpm | size : 9.2M , sha256 : 75a00adf26bb846a89b3706e4ee31dbffa64011cdb13a3a025859760fb2d7c87 , build time : Thu, 25 Jan 2024 02:51:47 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-1.0601070003.ph5.x86_64.rpm | size : 2.5M , sha256 : 3cb296efd1863edd27af121e09fdcab7f805cc2395aa2815b849a352811ff919 , build time : Thu, 25 Jan 2024 04:02:24 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-1.0601070003.ph5.x86_64.rpm | size : 2.6M , sha256 : a96e91a4203f76cea36833e09e2ba6fe8fbab3cc6c7de38ecf6ad0ba10bd4ee9 , build time : Thu, 25 Jan 2024 04:02:24 UTC
  
linux-rt-drivers-intel-i40e-docs-2.22.18-1.0601070003.ph5.x86_64.rpm | size : 12K , sha256 : b4a9c3dd4d63663a52dbd914fcfa9ab4cab4fa60c3f4235b63b91a0431c370df , build time : Thu, 25 Jan 2024 04:02:24 UTC
  
linux-rt-drivers-intel-i40e-docs-2.23.17-1.0601070003.ph5.x86_64.rpm | size : 12K , sha256 : de1d7a3678df287f0179d6e2ceb1af512051edac784282c03311c57e746a6023 , build time : Thu, 25 Jan 2024 04:02:24 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-1.0601070003.ph5.x86_64.rpm | size : 1.1M , sha256 : dfe18df0422d7d84a84771145e6817fd9c7eb3765b3c7bafccc67db727a7b2a2 , build time : Thu, 25 Jan 2024 04:02:24 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-1.0601070003.ph5.x86_64.rpm | size : 1.2M , sha256 : 4fe5eef7b410370d45e55e6ed75182e7864e1fa5aeccc9642c2867578c1b8dcf , build time : Thu, 25 Jan 2024 04:02:24 UTC
  
linux-rt-drivers-intel-iavf-4.9.1-1.0601070003.ph5.x86_64.rpm | size : 1.3M , sha256 : e90a8b5010138ce04bc992f0b760714f3091c588aa7af276e15adbb54ae93130 , build time : Thu, 25 Jan 2024 04:02:24 UTC
  
linux-rt-drivers-intel-iavf-docs-4.5.3-1.0601070003.ph5.x86_64.rpm | size : 12K , sha256 : a74db318ba0eb78e25685772eafcdc30d8a4827eb520dd0604f15694b4e23099 , build time : Thu, 25 Jan 2024 04:02:24 UTC
  
linux-rt-drivers-intel-iavf-docs-4.8.2-1.0601070003.ph5.x86_64.rpm | size : 12K , sha256 : 5d37fd787f141aee15b55ddaaf09ee4eb800d8558bf4df97c264f3d21aa98beb , build time : Thu, 25 Jan 2024 04:02:24 UTC
  
linux-rt-drivers-intel-iavf-docs-4.9.1-1.0601070003.ph5.x86_64.rpm | size : 12K , sha256 : 994c4664557d9c2e24224b2c97a3724cc635bda2e102b278f79380c1a9bbe4f9 , build time : Thu, 25 Jan 2024 04:02:24 UTC
  
linux-rt-drivers-intel-ice-1.11.14-1.0601070003.ph5.x86_64.rpm | size : 6.9M , sha256 : 637b3e8cca588500581075f0d4b1b5934789e4eeb047ded364baa98b31e56bd9 , build time : Thu, 25 Jan 2024 04:02:24 UTC
  
linux-rt-drivers-intel-ice-1.12.7-1.0601070003.ph5.x86_64.rpm | size : 7.6M , sha256 : 49861385c59b19d7c5f7ba73e16cad762538a1cb8b7c18cc7487ba1c2ad978f9 , build time : Thu, 25 Jan 2024 04:02:24 UTC
  
linux-rt-drivers-intel-ice-1.9.11-1.0601070003.ph5.x86_64.rpm | size : 6.2M , sha256 : a07904a9785b3d799b3b413fb3d493a7687c6100f043fc06d0a19012d81cc228 , build time : Thu, 25 Jan 2024 04:03:21 UTC
  
linux-rt-drivers-intel-ice-docs-1.11.14-1.0601070003.ph5.x86_64.rpm | size : 12K , sha256 : 83f57707eedf4d5355e84f1c608f2951048abe953743bf73ff14fc6f1ca3f9a3 , build time : Thu, 25 Jan 2024 04:02:24 UTC
  
linux-rt-drivers-intel-ice-docs-1.12.7-1.0601070003.ph5.x86_64.rpm | size : 12K , sha256 : c1bf1c3fd13dc7ca8beebd47000f5f48e15632a491fff14b870faf47223e9a19 , build time : Thu, 25 Jan 2024 04:02:24 UTC
  
linux-rt-drivers-intel-ice-docs-1.9.11-1.0601070003.ph5.x86_64.rpm | size : 12K , sha256 : d417e4571cf91f01922d8d3985ae0eede0ad5770a3a894b5661309193da043f5 , build time : Thu, 25 Jan 2024 04:03:21 UTC
  
ntpsec-1.2.3-1.ph5.x86_64.rpm | size : 244K , sha256 : 6e244cd5a8a72eae13d53e4452ab69d0b8bb70216699660ee4f20537582e526c , build time : Thu, 25 Jan 2024 02:53:09 UTC
  
linux-esx-6.1.70-2.ph5.x86_64.rpm | size : 17M , sha256 : 6d99a521dcbc3a087ddd8b9cf9fc14baebc14740a587aabcc04edc9143722839 , build time : Thu, 25 Jan 2024 05:29:19 UTC
  
linux-esx-devel-6.1.70-2.ph5.x86_64.rpm | size : 12M , sha256 : 78ef43cf348e5cac6d06e7e3d0c8ec719e4e93f4012e98bb37bb3add165398ae , build time : Thu, 25 Jan 2024 02:42:50 UTC
  
linux-esx-docs-6.1.70-2.ph5.x86_64.rpm | size : 9.3M , sha256 : 0d320596bc0cfabfdfa7d7bcbe39af47026b14ccbe859efbd0c15a6775d7d91d , build time : Thu, 25 Jan 2024 02:42:50 UTC
