



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2024-5.0-91-0195

Type            : Security

Severity        : ['Critical', 'Important', 'Moderate']

Issue date      : 2024-01-25

Affected Release: 5.0-91

## Details

Updates of ['powershell', 'gnutls', 'linux-secure', 'linux-rt', 'ntpsec', 'linux-esx', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Critical

powershell - ['[CVE-2024-0057](https://nvd.nist.gov/vuln/detail/CVE-2024-0057)']

### Important

gnutls - ['[CVE-2024-0567](https://nvd.nist.gov/vuln/detail/CVE-2024-0567)', '[CVE-2024-0553](https://nvd.nist.gov/vuln/detail/CVE-2024-0553)']

ntpsec - ['[CVE-2023-4012](https://nvd.nist.gov/vuln/detail/CVE-2023-4012)']

### Moderate

linux-secure - ['[CVE-2024-0340](https://nvd.nist.gov/vuln/detail/CVE-2024-0340)']

linux-rt - ['[CVE-2024-0340](https://nvd.nist.gov/vuln/detail/CVE-2024-0340)']

linux-esx - ['[CVE-2024-0340](https://nvd.nist.gov/vuln/detail/CVE-2024-0340)']

linux - ['[CVE-2024-0340](https://nvd.nist.gov/vuln/detail/CVE-2024-0340)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux-secure', 'linux-rt', 'linux-esx', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information

powershell-7.4.1-1.ph5.x86_64.rpm | size : 14M , sha256 : b86aa8777dfee04e9c54286021b2426b14d3b8d295b3445689dc3f3be8b5b493 , build time : Thu, 25 Jan 2024 03:05:53 UTC

gnutls-3.7.10-2.ph5.x86_64.rpm | size : 1.5M , sha256 : 9cf44e2c273f590ff96bb7a0a42c3d58bebdb074606013357fbdd7851469ef95 , build time : Thu, 25 Jan 2024 02:42:43 UTC

gnutls-devel-3.7.10-2.ph5.x86_64.rpm | size : 1.2M , sha256 : c65c996191320492a8903008b90b562ccd8f579af5de1e7f6efadd85f895d6a7 , build time : Thu, 25 Jan 2024 02:42:43 UTC

linux-secure-6.1.70-3.ph5.x86_64.rpm | size : 30M , sha256 : efac3ec81d1173d0826868b64b2d1a7ef80a5643c8392a67def4a0a852c1f3a1 , build time : Thu, 25 Jan 2024 05:28:00 UTC

linux-secure-devel-6.1.70-3.ph5.x86_64.rpm | size : 12M , sha256 : 3851de8d7b8cfcbb122f4ab81936424f716c449d06b140c35106aef4db7de0c7 , build time : Thu, 25 Jan 2024 02:42:50 UTC

linux-secure-docs-6.1.70-3.ph5.x86_64.rpm | size : 9.3M , sha256 : 65cfe38ff6295891bae8c0dd004ade2a082c33cb56039479add01cbeb3e4d19d , build time : Thu, 25 Jan 2024 02:42:50 UTC

linux-rt-6.1.70-3.ph5.x86_64.rpm | size : 33M , sha256 : 43e75896f52a34145c26ce0e821c76b5e6344d637cf3adf8be98ad95d9ccaf19 , build time : Thu, 25 Jan 2024 05:29:07 UTC

linux-rt-devel-6.1.70-3.ph5.x86_64.rpm | size : 12M , sha256 : 33a927dc83aa239bbac0a30ade77b264d7325298d38564763ce4da63c381d993 , build time : Thu, 25 Jan 2024 02:51:47 UTC

linux-rt-docs-6.1.70-3.ph5.x86_64.rpm | size : 9.2M , sha256 : 75a00adf26bb846a89b3706e4ee31dbffa64011cdb13a3a025859760fb2d7c87 , build time : Thu, 25 Jan 2024 02:51:47 UTC

ntpsec-1.2.3-1.ph5.x86_64.rpm | size : 244K , sha256 : 6e244cd5a8a72eae13d53e4452ab69d0b8bb70216699660ee4f20537582e526c , build time : Thu, 25 Jan 2024 02:53:09 UTC

linux-esx-6.1.70-2.ph5.x86_64.rpm | size : 17M , sha256 : 6d99a521dcbc3a087ddd8b9cf9fc14baebc14740a587aabcc04edc9143722839 , build time : Thu, 25 Jan 2024 05:29:19 UTC

linux-esx-devel-6.1.70-2.ph5.x86_64.rpm | size : 12M , sha256 : 78ef43cf348e5cac6d06e7e3d0c8ec719e4e93f4012e98bb37bb3add165398ae , build time : Thu, 25 Jan 2024 02:42:50 UTC

linux-esx-docs-6.1.70-2.ph5.x86_64.rpm | size : 9.3M , sha256 : 0d320596bc0cfabfdfa7d7bcbe39af47026b14ccbe859efbd0c15a6775d7d91d , build time : Thu, 25 Jan 2024 02:42:50 UTC

linux-6.1.70-2.ph5.x86_64.rpm | size : 36M , sha256 : 629344bab09aa50edc714c4f5100cd8e9b441347b90ee0635863679d808a4dac , build time : Thu, 25 Jan 2024 05:29:25 UTC

linux-devel-6.1.70-2.ph5.x86_64.rpm | size : 12M , sha256 : c984a4d900bc7cede2c99bcc06ad4eebfe1d04d4c51de7c5bbc0374be18f0324 , build time : Thu, 25 Jan 2024 02:51:46 UTC

linux-docs-6.1.70-2.ph5.x86_64.rpm | size : 9.3M , sha256 : 6b9af919cebd47554d04f3cb1e90e59ac7f4ccf1cf4fcb76782df001fd8ff44f , build time : Thu, 25 Jan 2024 02:51:46 UTC

linux-drivers-gpu-6.1.70-2.ph5.x86_64.rpm | size : 4.8M , sha256 : a3a62393ddd000a7c63da529910c6c3513ea3a2170fe2ac946e8980303f24190 , build time : Thu, 25 Jan 2024 02:51:46 UTC

linux-drivers-sound-6.1.70-2.ph5.x86_64.rpm | size : 724K , sha256 : 36b487c98482468a3d85f4baf13bfa7fe8b799cfaa28796ad4b0adcedda10e4c , build time : Thu, 25 Jan 2024 02:51:46 UTC

linux-esx-6.1.70-2.ph5.x86_64.rpm | size : 17M , sha256 : 6d99a521dcbc3a087ddd8b9cf9fc14baebc14740a587aabcc04edc9143722839 , build time : Thu, 25 Jan 2024 05:29:19 UTC

linux-esx-devel-6.1.70-2.ph5.x86_64.rpm | size : 12M , sha256 : 78ef43cf348e5cac6d06e7e3d0c8ec719e4e93f4012e98bb37bb3add165398ae , build time : Thu, 25 Jan 2024 02:42:50 UTC

linux-esx-docs-6.1.70-2.ph5.x86_64.rpm | size : 9.3M , sha256 : 0d320596bc0cfabfdfa7d7bcbe39af47026b14ccbe859efbd0c15a6775d7d91d , build time : Thu, 25 Jan 2024 02:42:50 UTC

linux-python3-perf-6.1.70-2.ph5.x86_64.rpm | size : 200K , sha256 : a0916578b684eb558990e9e04b438adabca9b8d05ffc7a6565df8ac878f7507d , build time : Thu, 25 Jan 2024 02:51:46 UTC

linux-tools-6.1.70-2.ph5.x86_64.rpm | size : 2.2M , sha256 : a299b8b35faa866cd767493d716ff49bc64daf9e0a59cc28f67ed4529085bd3b , build time : Thu, 25 Jan 2024 02:51:46 UTC
