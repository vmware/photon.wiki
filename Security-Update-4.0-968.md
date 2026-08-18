



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2026-4.0-0968
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2026-02-25
  
Affected Release: 4.0

## Details
  
Updates of ['vim', 'linux', 'go'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
linux - ['[CVE-2023-53867](https://nvd.nist.gov/vuln/detail/CVE-2023-53867)']
  
go - ['[CVE-2025-22871](https://nvd.nist.gov/vuln/detail/CVE-2025-22871)', '[CVE-2025-68121](https://nvd.nist.gov/vuln/detail/CVE-2025-68121)']

### Important
  
vim - ['[CVE-2026-26269](https://nvd.nist.gov/vuln/detail/CVE-2026-26269)']
  
linux - ['[CVE-2023-53577](https://nvd.nist.gov/vuln/detail/CVE-2023-53577)', '[CVE-2022-50552](https://nvd.nist.gov/vuln/detail/CVE-2022-50552)', '[CVE-2023-53596](https://nvd.nist.gov/vuln/detail/CVE-2023-53596)']

### Moderate
  
linux - ['[CVE-2023-53441](https://nvd.nist.gov/vuln/detail/CVE-2023-53441)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
vim-9.1.1898-2.ph4.x86_64.rpm | size : 1.8M , sha256 : 2d84f7431a7a71352361aefff54303939f33ea37bedfa05a25d7e5cec9b2d0e6 , build time : Wed, 25 Feb 2026 20:39:20 UTC
  
vim-extra-9.1.1898-2.ph4.x86_64.rpm | size : 8.0M , sha256 : 71abe956a8009b14e02cefaae95cfd4df3d8fbc8bbd67ec66d9a36e2e0e7beb7 , build time : Wed, 25 Feb 2026 20:39:20 UTC
  
linux-5.10.250-3.ph4.x86_64.rpm | size : 32M , sha256 : 2fdad22c8bd49b615587d27b9b8768288746b3ecf96d5bdc1a4f6b31e5805065 , build time : Wed, 25 Feb 2026 21:34:40 UTC
  
linux-devel-5.10.250-3.ph4.x86_64.rpm | size : 12M , sha256 : 5436faa433d59a3bba316b5bfc39955f230f7fba759faaac4e0f8c59750ad866 , build time : Wed, 25 Feb 2026 20:39:26 UTC
  
linux-docs-5.10.250-3.ph4.x86_64.rpm | size : 7.9M , sha256 : dfec1faf0fad6ebf68f382cadfa508a767c71bcc92f99e120bf2a206a34933ce , build time : Wed, 25 Feb 2026 20:39:26 UTC
  
linux-drivers-gpu-5.10.250-3.ph4.x86_64.rpm | size : 3.8M , sha256 : 18edc0b65cd88be229e81eb2cef541a759655b449a6a22c768642b045c0e5dae , build time : Wed, 25 Feb 2026 20:39:26 UTC
  
linux-drivers-intel-sgx-5.10.250-3.ph4.x86_64.rpm | size : 76K , sha256 : bcdc340468b589230ded9155a92e07e46477139f0f1dddb1882439bfc5d90516 , build time : Wed, 25 Feb 2026 20:39:26 UTC
  
linux-drivers-sound-5.10.250-3.ph4.x86_64.rpm | size : 680K , sha256 : 9c44fbe2c0283179602a2e97723ab17db1ea3cac55b834bfc0d0f828e787f3af , build time : Wed, 25 Feb 2026 20:39:26 UTC
  
linux-esx-5.10.250-3.ph4.x86_64.rpm | size : 14M , sha256 : 8e7686763040de0d9fec40b9abfe3d223cd67a72a969a6bb7edb43b6f45da4a5 , build time : Wed, 25 Feb 2026 21:34:01 UTC
  
linux-esx-devel-5.10.250-3.ph4.x86_64.rpm | size : 11M , sha256 : 04c430e3828981e789e586a19ef5104ab300c885cd471471690bd81a48ac1bc0 , build time : Wed, 25 Feb 2026 20:39:26 UTC
  
linux-esx-docs-5.10.250-3.ph4.x86_64.rpm | size : 7.9M , sha256 : 5393f4afcb781235e8dd97dcd13212427509ab6c5e68369eb52259454d53c548 , build time : Wed, 25 Feb 2026 20:39:26 UTC
  
linux-oprofile-5.10.250-3.ph4.x86_64.rpm | size : 84K , sha256 : 2a7bbdee3a7f07b74ce53756507ca5021b0c518f78e2090e09074fb937a6bafa , build time : Wed, 25 Feb 2026 20:39:26 UTC
  
linux-python3-perf-5.10.250-3.ph4.x86_64.rpm | size : 188K , sha256 : 36fd58cec17e620ac5a8ab5ffadb6cf0f9819f3aaf8eb40c227ffe74910f2c3b , build time : Wed, 25 Feb 2026 20:39:26 UTC
  
linux-secure-5.10.250-3.ph4.x86_64.rpm | size : 26M , sha256 : 33c44ef283869f4b5009184d822f096b4f976b71e0c77bf4758072a277b36750 , build time : Wed, 25 Feb 2026 21:34:56 UTC
  
linux-secure-devel-5.10.250-3.ph4.x86_64.rpm | size : 12M , sha256 : 360affda058e8430e6e6c34e80eb9d13bd7c8a25b7fbdd3c2e608494cb7c050a , build time : Wed, 25 Feb 2026 20:39:25 UTC
  
linux-secure-docs-5.10.250-3.ph4.x86_64.rpm | size : 7.9M , sha256 : 89dc859ffcde173faf7c9f5e2bfb8c06286f4444a0f706cbee76ea97dfff71f9 , build time : Wed, 25 Feb 2026 20:39:25 UTC
  
linux-tools-5.10.250-3.ph4.x86_64.rpm | size : 1.7M , sha256 : 7be5d5cc942d61d3ea120dc3b4089a60867aa43f0e2282fab07461c3687102b4 , build time : Wed, 25 Feb 2026 20:39:26 UTC
  
go-1.22.12-2.ph4.x86_64.rpm | size : 46M , sha256 : f69ad1a64fec9faa4c939e82441d57949543331af46449de48d378a785cd829d , build time : Wed, 25 Feb 2026 20:39:21 UTC
