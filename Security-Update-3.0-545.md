



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-3.0-0545
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate', 'Low']
  
Issue date      : 2023-03-07
  
Affected Release: 3.0

## Details
  
Updates of ['nodejs', 'haproxy', 'containerd', 'curl'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
haproxy - ['[CVE-2023-25725](https://nvd.nist.gov/vuln/detail/CVE-2023-25725)']
  
curl - ['[CVE-2023-23914](https://nvd.nist.gov/vuln/detail/CVE-2023-23914)']

### Important
  
nodejs - ['[CVE-2019-9513](https://nvd.nist.gov/vuln/detail/CVE-2019-9513)', '[CVE-2019-9512](https://nvd.nist.gov/vuln/detail/CVE-2019-9512)']
  
containerd - ['[CVE-2023-25173](https://nvd.nist.gov/vuln/detail/CVE-2023-25173)']
  
curl - ['[CVE-2023-23916](https://nvd.nist.gov/vuln/detail/CVE-2023-23916)']

### Moderate
  
nodejs - ['[CVE-2023-23919](https://nvd.nist.gov/vuln/detail/CVE-2023-23919)', '[CVE-2019-9514](https://nvd.nist.gov/vuln/detail/CVE-2019-9514)', '[CVE-2019-9515](https://nvd.nist.gov/vuln/detail/CVE-2019-9515)', '[CVE-2023-23918](https://nvd.nist.gov/vuln/detail/CVE-2023-23918)']
  
containerd - ['[CVE-2023-25153](https://nvd.nist.gov/vuln/detail/CVE-2023-25153)']
  
curl - ['[CVE-2023-23915](https://nvd.nist.gov/vuln/detail/CVE-2023-23915)']

### Low
  
nodejs - ['[CVE-2023-23920](https://nvd.nist.gov/vuln/detail/CVE-2023-23920)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
nodejs-16.19.1-1.ph3.x86_64.rpm | size : 32M , sha256 : 3a996b9466d9d4f10170de10a362506f490c491de4a235d6582b6c00190820c5 , build time : Tue, 07 Mar 2023 08:30:08 UTC
  
nodejs-devel-16.19.1-1.ph3.x86_64.rpm | size : 648K , sha256 : b762d33bb1d9fb92c6e0846737823ef90876ef72c70f5552bfb9c00ce0b9c2a0 , build time : Tue, 07 Mar 2023 08:30:08 UTC
  
haproxy-2.2.6-5.ph3.x86_64.rpm | size : 1.1M , sha256 : a13e9bb7eb3971ad2e2b95da7b638bb34b027994dea708bbea806f5e3655a44d , build time : Tue, 07 Mar 2023 08:14:25 UTC
  
haproxy-doc-2.2.6-5.ph3.x86_64.rpm | size : 436K , sha256 : 288ea515c6a001f0c5d0dc6ab8f7db9f506bf683966651e0d7967ab59c33f87f , build time : Tue, 07 Mar 2023 08:14:25 UTC
  
containerd-1.6.8-3.ph3.x86_64.rpm | size : 28M , sha256 : ceb11e811e6594f505f5705715ca57728782f884f8957ba9c2213110e21ca7e4 , build time : Tue, 07 Mar 2023 08:15:24 UTC
  
containerd-doc-1.6.8-3.ph3.x86_64.rpm | size : 20K , sha256 : e15879a47c62438e388c856f9215bb0fdbdf93f4059df68c64eaa84735ca5388 , build time : Tue, 07 Mar 2023 08:15:24 UTC
  
containerd-extras-1.6.8-3.ph3.x86_64.rpm | size : 14M , sha256 : 2490b3ea7483341d8a46868af586c6e17ce51b3cfbde6cec95a0e43c295d09a4 , build time : Tue, 07 Mar 2023 08:15:24 UTC
  
curl-7.86.0-4.ph3.x86_64.rpm | size : 160K , sha256 : deb267bc3641d19754f1c6f2866e3af33516d0fe88fee706a2f0cee4ad227cd6 , build time : Tue, 07 Mar 2023 08:15:47 UTC
  
curl-devel-7.86.0-4.ph3.x86_64.rpm | size : 836K , sha256 : bd4d3de861761f1e8cea7a3ae736925e9652b4c96ec168681f2d8517226622b9 , build time : Tue, 07 Mar 2023 08:15:47 UTC
  
curl-libs-7.86.0-4.ph3.x86_64.rpm | size : 312K , sha256 : 19753e3bcd86f927d2b7f4a0c796bc0f6a208f5bca8fff5743b69e497e375267 , build time : Tue, 07 Mar 2023 08:15:47 UTC
