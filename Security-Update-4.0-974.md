



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2026-4.0-0974
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2026-03-07
  
Affected Release: 4.0

## Details
  
Updates of ['libssh', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Important
  
libssh - ['[BDSA-2026-1843](https://nvd.nist.gov/vuln/detail/BDSA-2026-1843)', '[BDSA-2025-123931](https://nvd.nist.gov/vuln/detail/BDSA-2025-123931)']
  
linux - ['[CVE-2024-47745](https://nvd.nist.gov/vuln/detail/CVE-2024-47745)']

### Moderate
  
libssh - ['[BDSA-2026-1841](https://nvd.nist.gov/vuln/detail/BDSA-2026-1841)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
libssh-0.11.4-1.ph4.x86_64.rpm | size : 228K , sha256 : 3b26f130cc8c539b05fc2439fb60fc1d1358a7a7f0e5c6467d09662673eccf54 , build time : Sat, 07 Mar 2026 01:39:55 UTC
  
libssh-config-0.11.4-1.ph4.noarch.rpm | size : 12K , sha256 : 1292c1cdc10c72839884509f7012a7cf128b6516fd0d353d1f658631ac09af08 , build time : Sat, 07 Mar 2026 01:39:55 UTC
  
libssh-devel-0.11.4-1.ph4.x86_64.rpm | size : 44K , sha256 : c755a21e16c656f2ba1f71d5e552e53b57aadbcff6b097306c319115248cd445 , build time : Sat, 07 Mar 2026 01:39:55 UTC
  
linux-5.10.251-4.ph4.x86_64.rpm | size : 32M , sha256 : ba25ce5d83da22233fedc6774a37b51d90af081f46124457908f452973b316d6 , build time : Sat, 07 Mar 2026 02:33:05 UTC
  
linux-devel-5.10.251-4.ph4.x86_64.rpm | size : 12M , sha256 : 0a74b92531ba6e5a84a1220507fec7945907e3711fa45cc4c2d9acce213501a1 , build time : Sat, 07 Mar 2026 01:39:59 UTC
  
linux-docs-5.10.251-4.ph4.x86_64.rpm | size : 7.9M , sha256 : 35f6d655bd85685fe407f21b349600b8c448807e4588ab95c4d81ac7a11258c1 , build time : Sat, 07 Mar 2026 01:39:59 UTC
  
linux-drivers-gpu-5.10.251-4.ph4.x86_64.rpm | size : 3.8M , sha256 : e2e9b2a8f6474232dff5c0319d6a14426a2fc7e11d98b5948415447ab742958c , build time : Sat, 07 Mar 2026 01:39:59 UTC
  
linux-drivers-intel-sgx-5.10.251-4.ph4.x86_64.rpm | size : 76K , sha256 : a9a9fd252af22fc97a9bc9e9880c3f1abe3ee5243f282e60f3ae7f9889afe097 , build time : Sat, 07 Mar 2026 01:39:59 UTC
  
linux-drivers-sound-5.10.251-4.ph4.x86_64.rpm | size : 680K , sha256 : 4e963e89f40afe392b1b4f8b6732312f34659a0d6d5175b7b811694337e0564d , build time : Sat, 07 Mar 2026 01:39:59 UTC
  
linux-esx-5.10.251-3.ph4.x86_64.rpm | size : 14M , sha256 : 49ed51658d70c02f051ee3859f3b1a247f96f95ebb6aea80b27715e837c62108 , build time : Sat, 07 Mar 2026 02:33:37 UTC
  
linux-esx-devel-5.10.251-3.ph4.x86_64.rpm | size : 11M , sha256 : d0123b8eaca2ffdfcf5847b2704c22b9269fafa7b1d26bb48bfae56dc9d4dd94 , build time : Sat, 07 Mar 2026 01:39:58 UTC
  
linux-esx-docs-5.10.251-3.ph4.x86_64.rpm | size : 7.9M , sha256 : 37f9058c6a3fde44347c9f36f1ac4ca7515d019b182cfdbca43fceb38d13e3d8 , build time : Sat, 07 Mar 2026 01:39:58 UTC
  
linux-oprofile-5.10.251-4.ph4.x86_64.rpm | size : 84K , sha256 : 321508173a711a62661284b8db2998b56ad90211ca71a8761c02aa203419a43b , build time : Sat, 07 Mar 2026 01:39:59 UTC
  
linux-python3-perf-5.10.251-4.ph4.x86_64.rpm | size : 188K , sha256 : 1a487c5fb679cf0fd1b45f3cf99a38117a0c4e0f9fc1d8891500aa37acae2a83 , build time : Sat, 07 Mar 2026 01:39:59 UTC
  
linux-secure-5.10.251-3.ph4.x86_64.rpm | size : 26M , sha256 : 2a5db252f758a025c0cef0129c5619c0ab550bdea7a6e7c07472b6b54fbc02f7 , build time : Sat, 07 Mar 2026 02:39:58 UTC
  
linux-secure-devel-5.10.251-3.ph4.x86_64.rpm | size : 12M , sha256 : 20289c8f4824570abb763ea4647171af42022e54b4456fc75100c03add0b7f85 , build time : Sat, 07 Mar 2026 01:39:58 UTC
  
linux-secure-docs-5.10.251-3.ph4.x86_64.rpm | size : 7.9M , sha256 : fb3748637765e600f5e2c831b8628a1e08985d401bb761ccf3c95c440ae43a10 , build time : Sat, 07 Mar 2026 01:39:58 UTC
  
linux-tools-5.10.251-4.ph4.x86_64.rpm | size : 1.7M , sha256 : db603eb2a432cf3ea5f32afd2790a61cd69608e7a32071940ffbea60fd291aa2 , build time : Sat, 07 Mar 2026 01:39:59 UTC
