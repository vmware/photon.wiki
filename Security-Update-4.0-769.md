



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2025-4.0-0769
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2025-03-18
  
Affected Release: 4.0

## Details
  
Updates of ['linux', 'kubernetes'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2024-26669](https://nvd.nist.gov/vuln/detail/CVE-2024-26669)']
  
kubernetes - ['[CVE-2024-10220](https://nvd.nist.gov/vuln/detail/CVE-2024-10220)']

### Moderate
  
linux - ['[CVE-2024-26718](https://nvd.nist.gov/vuln/detail/CVE-2024-26718)', '[CVE-2024-26668](https://nvd.nist.gov/vuln/detail/CVE-2024-26668)']
  
kubernetes - ['[CVE-2024-5321](https://nvd.nist.gov/vuln/detail/CVE-2024-5321)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-5.10.234-9.ph4.x86_64.rpm | size : 32M , sha256 : 91f300bbfa22b2b7c30992d793ac9b63bd7177a82214778cc1ad1d47ed8dc432 , build time : Tue, 18 Mar 2025 11:44:38 UTC
  
linux-aws-5.10.234-9.ph4.x86_64.rpm | size : 25M , sha256 : 12155c37a1395c4bff91796992ef01094d5efb1a1028d53387abab8c2e573347 , build time : Tue, 18 Mar 2025 09:49:59 UTC
  
linux-aws-devel-5.10.234-9.ph4.x86_64.rpm | size : 12M , sha256 : b4bd9d8437893e4e2a806409a0ea8685bdecdfb3f85cef6a243c036a42381ba8 , build time : Tue, 18 Mar 2025 09:49:59 UTC
  
linux-aws-docs-5.10.234-9.ph4.x86_64.rpm | size : 7.8M , sha256 : edc440ff2a06e6d00b911198af4cd910ba55a9bd80c756c0f0e604507cd4a55a , build time : Tue, 18 Mar 2025 09:49:59 UTC
  
linux-aws-drivers-gpu-5.10.234-9.ph4.x86_64.rpm | size : 2.3M , sha256 : ad875a2973aeb2cb75bfaf2518a922446de8d456ce084f5b6a7601b232dc3499 , build time : Tue, 18 Mar 2025 09:49:59 UTC
  
linux-aws-oprofile-5.10.234-9.ph4.x86_64.rpm | size : 56K , sha256 : 128c3a03db97b21143da1899f4b5a030ad232af2960b774b992c80f2bd6ec080 , build time : Tue, 18 Mar 2025 09:49:59 UTC
  
linux-aws-sound-5.10.234-9.ph4.x86_64.rpm | size : 280K , sha256 : 424672543588d25a6867993e847906c61a24d2a5d001db90ef4e096b6672239c , build time : Tue, 18 Mar 2025 09:49:59 UTC
  
linux-devel-5.10.234-9.ph4.x86_64.rpm | size : 12M , sha256 : 157429e461c3faf5fec11cbe566ef5f1245d4003a40bebd2d65ebfbf9cac1e83 , build time : Tue, 18 Mar 2025 09:50:00 UTC
  
linux-docs-5.10.234-9.ph4.x86_64.rpm | size : 7.9M , sha256 : 5f893328e6cc9cfc77bc0b9465eb13b519288bcd64fecc7ad71bdb2bb62821e1 , build time : Tue, 18 Mar 2025 09:50:00 UTC
  
linux-drivers-gpu-5.10.234-9.ph4.x86_64.rpm | size : 3.8M , sha256 : 05e9714be3178b8d06c45dc1435ea878e4078ad23a166572a606586071a4148f , build time : Tue, 18 Mar 2025 09:50:00 UTC
  
linux-drivers-intel-sgx-5.10.234-9.ph4.x86_64.rpm | size : 72K , sha256 : 3a867b9b60f14d483746909030b105a6570942ea5de5a55666bb01870c99d5d4 , build time : Tue, 18 Mar 2025 09:50:00 UTC
  
linux-drivers-sound-5.10.234-9.ph4.x86_64.rpm | size : 672K , sha256 : 6c8ba63a4f6e8ba549e3edb6ff27d42035804ce10ef51fb261a2dd5e136e8bba , build time : Tue, 18 Mar 2025 09:50:00 UTC
  
linux-esx-5.10.234-9.ph4.x86_64.rpm | size : 14M , sha256 : da228d2f635701a7b336344149549dc75728f0920caab2579a9990161ad68aa3 , build time : Tue, 18 Mar 2025 11:43:33 UTC
  
linux-esx-devel-5.10.234-9.ph4.x86_64.rpm | size : 11M , sha256 : 7ab80b9ed605c83d80fcef4d823ea87084fa1ead1479e1b1f04e0fd1a5ce8f72 , build time : Tue, 18 Mar 2025 09:49:59 UTC
  
linux-esx-docs-5.10.234-9.ph4.x86_64.rpm | size : 7.9M , sha256 : e7db842585a09c231b3bc9b6c3dea61f1e50a9e072a18fa6dff87430684575ae , build time : Tue, 18 Mar 2025 09:49:59 UTC
  
linux-oprofile-5.10.234-9.ph4.x86_64.rpm | size : 76K , sha256 : dca3e2dc4e0f8d3267d60ec5045658059c00deaf939c77de26f43bf253ff5d88 , build time : Tue, 18 Mar 2025 09:50:00 UTC
  
linux-python3-perf-5.10.234-9.ph4.x86_64.rpm | size : 184K , sha256 : 6d7cb80f77f0666fb1ebda8984a04a01e49838a7792c60fbcc7232d9b4d963f1 , build time : Tue, 18 Mar 2025 09:50:00 UTC
  
linux-secure-5.10.234-9.ph4.x86_64.rpm | size : 26M , sha256 : 283ecfd3cd362a890adcbe1b850eba40d4e2349bd548800113b61edaefb6fb94 , build time : Tue, 18 Mar 2025 11:44:19 UTC
  
linux-secure-devel-5.10.234-9.ph4.x86_64.rpm | size : 12M , sha256 : ddf5cc79e42dd8e1c94a7853ccaaec6d96b027df3a3ca1a33327c78ed59a88fc , build time : Tue, 18 Mar 2025 09:49:59 UTC
  
linux-secure-docs-5.10.234-9.ph4.x86_64.rpm | size : 7.8M , sha256 : 201258eab95351b0a4475417eed931d6c4e3af121478780b13bdf62c0274e688 , build time : Tue, 18 Mar 2025 09:49:59 UTC
  
linux-tools-5.10.234-9.ph4.x86_64.rpm | size : 1.7M , sha256 : 96816f6c9488353584bba4fc2362ee789a136e338211f853ca8e6b9d7e86d197 , build time : Tue, 18 Mar 2025 09:50:00 UTC
  
kubernetes-1.27.16-1.ph4.x86_64.rpm | size : 113M , sha256 : 637c2d153a48f43aef7ce4a25782691ac240eec411af402d6f591d3676bd8de1 , build time : Tue, 18 Mar 2025 09:50:10 UTC
  
kubernetes-kubeadm-1.27.16-1.ph4.x86_64.rpm | size : 11M , sha256 : 27e0ebf263f7e16d88d13e4efc78e3cdcfe5212fa390fb7f21c48db9d628dd4c , build time : Tue, 18 Mar 2025 09:50:10 UTC
  
kubernetes-pause-1.27.16-1.ph4.x86_64.rpm | size : 272K , sha256 : fe9abe84d6b547e2fcf015be6a4bbaee9de241965441af075deb2da11357a331 , build time : Tue, 18 Mar 2025 09:50:10 UTC
