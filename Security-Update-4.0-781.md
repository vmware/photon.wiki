



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2025-4.0-0781
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2025-04-15
  
Affected Release: 4.0

## Details
  
Updates of ['haproxy', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Important
  
haproxy - ['[CVE-2025-32464](https://nvd.nist.gov/vuln/detail/CVE-2025-32464)']
  
linux - ['[CVE-2024-49991](https://nvd.nist.gov/vuln/detail/CVE-2024-49991)', '[CVE-2023-52531](https://nvd.nist.gov/vuln/detail/CVE-2023-52531)', '[CVE-2023-52621](https://nvd.nist.gov/vuln/detail/CVE-2023-52621)', '[CVE-2024-50067](https://nvd.nist.gov/vuln/detail/CVE-2024-50067)']

### Moderate
  
haproxy - ['[CVE-2024-53008](https://nvd.nist.gov/vuln/detail/CVE-2024-53008)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
haproxy-2.6.15-2.ph4.x86_64.rpm | size : 1.1M , sha256 : e30745313b1e473709eb62e103eaa0de6310b639f45f4e311501d40d4004d771 , build time : Tue, 15 Apr 2025 09:51:52 UTC
  
haproxy-doc-2.6.15-2.ph4.x86_64.rpm | size : 384K , sha256 : 8ae9d3e64849c58edb6b1225e87423f265461bb2ef9d0942363cb177594e28ae , build time : Tue, 15 Apr 2025 09:51:52 UTC
  
linux-5.10.235-5.ph4.x86_64.rpm | size : 32M , sha256 : 0809523cdfa6ecd8a516f2655544ba9028cedd15be7d3316d054f364eec74e03 , build time : Tue, 15 Apr 2025 11:48:14 UTC
  
linux-aws-5.10.235-5.ph4.x86_64.rpm | size : 25M , sha256 : bc30ac614bf07887fa3c4b1b2071347146866abe76bcfd7690cac318bca84e98 , build time : Tue, 15 Apr 2025 09:52:08 UTC
  
linux-aws-devel-5.10.235-5.ph4.x86_64.rpm | size : 12M , sha256 : b3ceb3202e74f492262318819811caf5e8a0329187b47f69f1c8a4b0f8f3da3c , build time : Tue, 15 Apr 2025 09:52:08 UTC
  
linux-aws-docs-5.10.235-5.ph4.x86_64.rpm | size : 7.8M , sha256 : 01aea9bdbc53b1e6d2066e25d73125b6316592062879ccab06bb472e35220abc , build time : Tue, 15 Apr 2025 09:52:08 UTC
  
linux-aws-drivers-gpu-5.10.235-5.ph4.x86_64.rpm | size : 2.3M , sha256 : 0195c4d82c0a364ef24e951d2d9b7a8de02262efcdd9a083c3f0943d0b1bc4eb , build time : Tue, 15 Apr 2025 09:52:08 UTC
  
linux-aws-oprofile-5.10.235-5.ph4.x86_64.rpm | size : 56K , sha256 : 3bcfc85caae7cb02a26952d3c926422b75c73bd6aef419baab9a8aa4d89021fc , build time : Tue, 15 Apr 2025 09:52:08 UTC
  
linux-aws-sound-5.10.235-5.ph4.x86_64.rpm | size : 280K , sha256 : 5f55db06ec8916be309f554783ea7811ddd50f0f7dba4c6922f2bcf4221d8047 , build time : Tue, 15 Apr 2025 09:52:08 UTC
  
linux-devel-5.10.235-5.ph4.x86_64.rpm | size : 12M , sha256 : 254c247671a60b05ecd299c2a8df4f41e70e2b07a9861a2c0d24b06de4406c0e , build time : Tue, 15 Apr 2025 09:52:09 UTC
  
linux-docs-5.10.235-5.ph4.x86_64.rpm | size : 7.9M , sha256 : e1da38c3efe00bb65b75ea69ed4f489fdaa3a7270cd0031e11ea493ef3d689ab , build time : Tue, 15 Apr 2025 09:52:09 UTC
  
linux-drivers-gpu-5.10.235-5.ph4.x86_64.rpm | size : 3.8M , sha256 : 6de3db6c468a03d5138177a6c1c06f7271457bd3b621b58cb28f26a1f680b565 , build time : Tue, 15 Apr 2025 09:52:09 UTC
  
linux-drivers-intel-sgx-5.10.235-5.ph4.x86_64.rpm | size : 72K , sha256 : 3d68fd4e03562e81553da34c5c831a90bd0b3299878144f8f99821a1c87088bc , build time : Tue, 15 Apr 2025 09:52:09 UTC
  
linux-drivers-sound-5.10.235-5.ph4.x86_64.rpm | size : 672K , sha256 : 02aa56995c554ff718063928a1cee2c022924ea90d2a35f1727b6ed7936676a2 , build time : Tue, 15 Apr 2025 09:52:09 UTC
  
linux-esx-5.10.235-5.ph4.x86_64.rpm | size : 14M , sha256 : 524bb8b914a012fb730dfd8e97413d68275a3ad7f5bda8de4a1131402fcac679 , build time : Tue, 15 Apr 2025 11:48:03 UTC
  
linux-esx-devel-5.10.235-5.ph4.x86_64.rpm | size : 11M , sha256 : 2969158394ea3cb32402a8450831be48fa07949e1638dfad00eb812220faf276 , build time : Tue, 15 Apr 2025 09:52:08 UTC
  
linux-esx-docs-5.10.235-5.ph4.x86_64.rpm | size : 7.9M , sha256 : 38446ac05d2b683cd907dd4dd57df56db80fcafcc352c33a28000dfac51c6053 , build time : Tue, 15 Apr 2025 09:52:08 UTC
  
linux-oprofile-5.10.235-5.ph4.x86_64.rpm | size : 76K , sha256 : c3de65e4cd9f4c26e2b408b3b2b7e7890438070428697a20271f5121e3275bf5 , build time : Tue, 15 Apr 2025 09:52:09 UTC
  
linux-python3-perf-5.10.235-5.ph4.x86_64.rpm | size : 184K , sha256 : 86ffccd6f7b1e63b46887e3d4922df91ad72e7507b3eaca4ce8f51496f447cbd , build time : Tue, 15 Apr 2025 09:52:09 UTC
  
linux-secure-5.10.235-5.ph4.x86_64.rpm | size : 26M , sha256 : c5c126e98df683fc3f294367666d5af65d748191e57d7bc6b14c6139b81cad43 , build time : Tue, 15 Apr 2025 11:47:27 UTC
  
linux-secure-devel-5.10.235-5.ph4.x86_64.rpm | size : 12M , sha256 : 0224c38631c210d366587eebecd843ca88d30960f08e8e953a66f8b1a0408127 , build time : Tue, 15 Apr 2025 09:52:08 UTC
  
linux-secure-docs-5.10.235-5.ph4.x86_64.rpm | size : 7.8M , sha256 : 1906389bb1c618f341a5adc244a8ac31008bf7df7b3aa2e967ecfc36f231563d , build time : Tue, 15 Apr 2025 09:52:08 UTC
  
linux-tools-5.10.235-5.ph4.x86_64.rpm | size : 1.7M , sha256 : 93eba812ff5eb47979ca08000b15d501144a3d41581d850b71c053ceef5a7f2f , build time : Tue, 15 Apr 2025 09:52:09 UTC
