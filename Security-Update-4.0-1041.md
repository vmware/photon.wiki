



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2026-4.0-1041
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate', 'Low']
  
Issue date      : 2026-06-24
  
Affected Release: 4.0

## Details
  
Updates of ['nodejs', 'linux', 'mariadb'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
nodejs - ['[BDSA-2026-15681](https://nvd.nist.gov/vuln/detail/BDSA-2026-15681)']
  
mariadb - ['[CVE-2026-49261](https://nvd.nist.gov/vuln/detail/CVE-2026-49261)', '[CVE-2026-44170](https://nvd.nist.gov/vuln/detail/CVE-2026-44170)']

### Important
  
nodejs - ['[BDSA-2026-15682](https://nvd.nist.gov/vuln/detail/BDSA-2026-15682)', '[BDSA-2026-15677](https://nvd.nist.gov/vuln/detail/BDSA-2026-15677)', '[BDSA-2026-15673](https://nvd.nist.gov/vuln/detail/BDSA-2026-15673)']
  
linux - ['[CVE-2026-23449](https://nvd.nist.gov/vuln/detail/CVE-2026-23449)', '[CVE-2026-31663](https://nvd.nist.gov/vuln/detail/CVE-2026-31663)', '[CVE-2026-23392](https://nvd.nist.gov/vuln/detail/CVE-2026-23392)']
  
mariadb - ['[CVE-2026-44171](https://nvd.nist.gov/vuln/detail/CVE-2026-44171)', '[CVE-2026-48165](https://nvd.nist.gov/vuln/detail/CVE-2026-48165)', '[CVE-2026-48163](https://nvd.nist.gov/vuln/detail/CVE-2026-48163)', '[CVE-2026-44168](https://nvd.nist.gov/vuln/detail/CVE-2026-44168)']

### Moderate
  
nodejs - ['[BDSA-2026-15670](https://nvd.nist.gov/vuln/detail/BDSA-2026-15670)', '[BDSA-2026-15671](https://nvd.nist.gov/vuln/detail/BDSA-2026-15671)', '[BDSA-2026-15683](https://nvd.nist.gov/vuln/detail/BDSA-2026-15683)', '[CVE-2026-48937](https://nvd.nist.gov/vuln/detail/CVE-2026-48937)']
  
mariadb - ['[CVE-2026-44173](https://nvd.nist.gov/vuln/detail/CVE-2026-44173)']

### Low
  
nodejs - ['[CVE-2026-48617](https://nvd.nist.gov/vuln/detail/CVE-2026-48617)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
nodejs-22.23.0-1.ph4.x86_64.rpm | size : 21M , sha256 : 48e8d9fc8ab3094687ca0d6f393f0898a784ddb3acbb7c0335ea43dc2d978174 , build time : Wed, 24 Jun 2026 14:51:48 UTC
  
nodejs-devel-22.23.0-1.ph4.x86_64.rpm | size : 252K , sha256 : 9b6e4538785e5e4c2920d1dcbb4e8eeb96fb3c82a46f536919a3c0d476f3d1f2 , build time : Wed, 24 Jun 2026 14:51:48 UTC
  
linux-5.10.258-6.ph4.x86_64.rpm | size : 32M , sha256 : a016e218c8f8171417275a971d13e203f10aeeb163dfa597e97838cf6b89750e , build time : Wed, 24 Jun 2026 16:28:52 UTC
  
linux-devel-5.10.258-6.ph4.x86_64.rpm | size : 12M , sha256 : fee1d298148c9a7dd0ac93d8a2cd2d7907c9e4b7997790b8e504c3f629c662b6 , build time : Wed, 24 Jun 2026 14:51:53 UTC
  
linux-docs-5.10.258-6.ph4.x86_64.rpm | size : 7.9M , sha256 : 06845bd6663604dc8ad66673b75fc656ce310d3acbeabae80957da43dfeef334 , build time : Wed, 24 Jun 2026 14:51:53 UTC
  
linux-drivers-gpu-5.10.258-6.ph4.x86_64.rpm | size : 3.8M , sha256 : b9a34c3a81610f0fce0789de09c7b96b29b5b72578a466c5fd0b184c254138a1 , build time : Wed, 24 Jun 2026 14:51:53 UTC
  
linux-drivers-intel-sgx-5.10.258-6.ph4.x86_64.rpm | size : 80K , sha256 : 52cc79c0f47b79ffcf6c46f7953589b65d897787b084379e1f1bbaa81fa8b345 , build time : Wed, 24 Jun 2026 14:51:53 UTC
  
linux-drivers-sound-5.10.258-6.ph4.x86_64.rpm | size : 684K , sha256 : e8f28c0f75b45ac31dfb3dc0479312f80fb6a054e073de685302101abef95976 , build time : Wed, 24 Jun 2026 14:51:53 UTC
  
linux-esx-5.10.258-6.ph4.x86_64.rpm | size : 14M , sha256 : 969127d4ba39d42e74f8da0600b21bd086631c94a3c722a0e4e3d6a8ef2aa2d9 , build time : Wed, 24 Jun 2026 16:28:38 UTC
  
linux-esx-devel-5.10.258-6.ph4.x86_64.rpm | size : 11M , sha256 : fec3a84b67ac46528c38ee5f3aa68f2e8ec682815fd3eb12eace1173610ff196 , build time : Wed, 24 Jun 2026 14:51:53 UTC
  
linux-esx-docs-5.10.258-6.ph4.x86_64.rpm | size : 7.9M , sha256 : d16d001125f4aa74cafff0932581f3ea3149d4986012e6eb0ac0ba965f92647a , build time : Wed, 24 Jun 2026 14:51:53 UTC
  
linux-oprofile-5.10.258-6.ph4.x86_64.rpm | size : 84K , sha256 : eb766d6a5233620189aeb5cf1c6ec876417e3fac3933ba2dd25735c560c8577d , build time : Wed, 24 Jun 2026 14:51:53 UTC
  
linux-python3-perf-5.10.258-6.ph4.x86_64.rpm | size : 192K , sha256 : c74849785d493a5e4c6a0d21d3f7fad50775d989cb44b87415b76f8716367d51 , build time : Wed, 24 Jun 2026 14:51:53 UTC
  
linux-secure-5.10.258-6.ph4.x86_64.rpm | size : 26M , sha256 : 8c5243e62aaf935363d6e47478a98eca2ece1b63c1b68910cd6e8b86e82c2392 , build time : Wed, 24 Jun 2026 16:28:38 UTC
  
linux-secure-devel-5.10.258-6.ph4.x86_64.rpm | size : 12M , sha256 : 51b20d49903fb166d38bf012995e11d2e8128b4721e8c1cf3c6c069c6dca659e , build time : Wed, 24 Jun 2026 14:51:53 UTC
  
linux-secure-docs-5.10.258-6.ph4.x86_64.rpm | size : 7.9M , sha256 : 94f968b1e23e12fdcd609ce5823a085993715709a576f158e1249fe93c9d71ce , build time : Wed, 24 Jun 2026 14:51:53 UTC
  
linux-tools-5.10.258-6.ph4.x86_64.rpm | size : 1.7M , sha256 : 500c41241c2028256d70cbdfaa8c7f059b1f1836b65d68b7d42292529929a37e , build time : Wed, 24 Jun 2026 14:51:53 UTC
  
mariadb-10.11.18-1.ph4.x86_64.rpm | size : 35M , sha256 : fb39619f8266d647dbf51f6faea12509dd1c222fe286ea509ae215efaef23b34 , build time : Wed, 24 Jun 2026 14:51:53 UTC
  
mariadb-devel-10.11.18-1.ph4.x86_64.rpm | size : 1.2M , sha256 : 473bd5274a979444c67d83774ca66f3fb0e1cf03afcf467f0afb4a2e9d48dcb6 , build time : Wed, 24 Jun 2026 14:51:53 UTC
  
mariadb-errmsg-10.11.18-1.ph4.x86_64.rpm | size : 256K , sha256 : 9e00bd95dce35cc31eb53234d786626450636d9c15fb1ca7c87d306fc7066791 , build time : Wed, 24 Jun 2026 14:51:53 UTC
  
mariadb-server-10.11.18-1.ph4.x86_64.rpm | size : 20M , sha256 : d03a8e5a58fc0859c54abb32494c9333dec5c34d143811744779fd6daa5d05eb , build time : Wed, 24 Jun 2026 14:51:53 UTC
  
mariadb-server-galera-10.11.18-1.ph4.x86_64.rpm | size : 16K , sha256 : 5c54bdfc80b545f5afb6b8d5a1bc8326d47c4c8d630b89a7fed0fd07d9947659 , build time : Wed, 24 Jun 2026 14:51:53 UTC
