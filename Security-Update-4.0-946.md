



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2026-4.0-0946
  
Type            : Security
  
Severity        : ['Critical', 'Important']
  
Issue date      : 2026-01-13
  
Affected Release: 4.0

## Details
  
Updates of ['net-snmp', 'gnupg', 'linux', 'libtasn1', 'python3-tornado'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
net-snmp - ['[CVE-2025-68615](https://nvd.nist.gov/vuln/detail/CVE-2025-68615)']

### Important
  
gnupg - ['[CVE-2025-68973](https://nvd.nist.gov/vuln/detail/CVE-2025-68973)']
  
linux - ['[CVE-2025-68188](https://nvd.nist.gov/vuln/detail/CVE-2025-68188)']
  
libtasn1 - ['[CVE-2025-13151](https://nvd.nist.gov/vuln/detail/CVE-2025-13151)']
  
python3-tornado - ['[CVE-2025-67725](https://nvd.nist.gov/vuln/detail/CVE-2025-67725)', '[CVE-2025-67726](https://nvd.nist.gov/vuln/detail/CVE-2025-67726)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
net-snmp-5.8-13.ph4.x86_64.rpm | size : 2.1M , sha256 : 8f6503c803c1836a9a4524ebe6276bba6068d40cede6ccdfdfe69011974c81d3 , build time : Tue, 13 Jan 2026 14:51:30 UTC
  
net-snmp-devel-5.8-13.ph4.x86_64.rpm | size : 664K , sha256 : 3fa3ab449462f7642b0f57dcfc29bbac306f645bd56b9174098e5489928242ff , build time : Tue, 13 Jan 2026 14:51:30 UTC
  
net-snmp-perl-5.8-13.ph4.x86_64.rpm | size : 132K , sha256 : 18b3ed4cc2af4f3066083187f1541f7529918e4a4933b60dd1f130600bfa1438 , build time : Tue, 13 Jan 2026 14:51:30 UTC
  
gnupg-2.2.23-5.ph4.x86_64.rpm | size : 2.4M , sha256 : 11428f2dcc1c7503e387c9d62374a6e77352a5886dd32380ecaf7b957a389230 , build time : Tue, 13 Jan 2026 14:51:30 UTC
  
linux-5.10.247-9.ph4.x86_64.rpm | size : 32M , sha256 : cdda846ccd10b635ca425111d54d6874d35346d18cda0fcc320afaaf74881299 , build time : Tue, 13 Jan 2026 15:45:08 UTC
  
linux-devel-5.10.247-9.ph4.x86_64.rpm | size : 12M , sha256 : 7201a034ac413def34c87ef259ed9b43e9ff51a1abccf505d4360a775bba2c2a , build time : Tue, 13 Jan 2026 14:51:33 UTC
  
linux-docs-5.10.247-9.ph4.x86_64.rpm | size : 7.9M , sha256 : 48f405e0756cff79e04c1c0a8a74c1acae34cc4f9d2a805ffcea355256be8a11 , build time : Tue, 13 Jan 2026 14:51:33 UTC
  
linux-drivers-gpu-5.10.247-9.ph4.x86_64.rpm | size : 3.8M , sha256 : 62207751ff701a2e18763d3aad1f344ad46d806af4db0a6e75c76acc3da3164b , build time : Tue, 13 Jan 2026 14:51:33 UTC
  
linux-drivers-intel-sgx-5.10.247-9.ph4.x86_64.rpm | size : 76K , sha256 : c5d1844f9f21e529faf52c30fd002cf62e8c61b652a98a2222f7b0cdc3f7691c , build time : Tue, 13 Jan 2026 14:51:33 UTC
  
linux-drivers-sound-5.10.247-9.ph4.x86_64.rpm | size : 680K , sha256 : 7934d18459d7f9ac375263a056c9f63ae8e5c1c63017ed0cd098fbc52108a232 , build time : Tue, 13 Jan 2026 14:51:33 UTC
  
linux-esx-5.10.247-9.ph4.x86_64.rpm | size : 14M , sha256 : 2a91ce6b8a8d38ed1292783457d88ad35aab709fbd78bd40738920e2c062716a , build time : Tue, 13 Jan 2026 15:45:06 UTC
  
linux-esx-devel-5.10.247-9.ph4.x86_64.rpm | size : 11M , sha256 : a61c0b9562057237850ef38327d73d0c6c0e15fa7b24bf79a462b422daecd7c0 , build time : Tue, 13 Jan 2026 14:51:17 UTC
  
linux-esx-docs-5.10.247-9.ph4.x86_64.rpm | size : 7.9M , sha256 : 0ba48e8c0d17ba2549002e8c8a384bd2030c5ffa19cdb2b3792b8aea54e2ead6 , build time : Tue, 13 Jan 2026 14:51:17 UTC
  
linux-oprofile-5.10.247-9.ph4.x86_64.rpm | size : 84K , sha256 : ea6f42767c336ff2f7b257619930fa6425e75ae3a394f9c3a05e47b41ba84bee , build time : Tue, 13 Jan 2026 14:51:33 UTC
  
linux-python3-perf-5.10.247-9.ph4.x86_64.rpm | size : 188K , sha256 : d4c6cc084da02ea605bd7e4d8a3ccaa66e304c250f10ecd60b72747a5ce0e84f , build time : Tue, 13 Jan 2026 14:51:33 UTC
  
linux-secure-5.10.247-9.ph4.x86_64.rpm | size : 26M , sha256 : c8fbf3e41be1f0e2e6cfbe5fc70f2d4b4520dd37350640f3f70f3d7007e9932e , build time : Tue, 13 Jan 2026 15:46:25 UTC
  
linux-secure-devel-5.10.247-9.ph4.x86_64.rpm | size : 12M , sha256 : 41ef263ab09bd5446df08aa9f670d79ebd72e2a60b4bea9dc48679ed21b39e62 , build time : Tue, 13 Jan 2026 14:51:16 UTC
  
linux-secure-docs-5.10.247-9.ph4.x86_64.rpm | size : 7.9M , sha256 : 5db453fd17fd60bbe2f68d5d5d0097a233480c7613519075ac8b11e85202544a , build time : Tue, 13 Jan 2026 14:51:16 UTC
  
linux-tools-5.10.247-9.ph4.x86_64.rpm | size : 1.7M , sha256 : 2ca2794913851b0d2a52f75e1b0c1fbc787f70a9ad1d9e77433e2e98c2d18bbe , build time : Tue, 13 Jan 2026 14:51:33 UTC
  
libtasn1-4.14-4.ph4.x86_64.rpm | size : 60K , sha256 : 4ff2c8ae1356a89ac03d7b5a2a7cb458a2be076e6c953d5f3407bae1b545f748 , build time : Tue, 13 Jan 2026 14:51:11 UTC
  
libtasn1-devel-4.14-4.ph4.x86_64.rpm | size : 96K , sha256 : e6771f363a728dc598a584dc93b701ac8ceb4f88d9367751da682e6435a8287f , build time : Tue, 13 Jan 2026 14:51:11 UTC
  
python3-tornado-6.0.4-6.ph4.x86_64.rpm | size : 636K , sha256 : 2f5fe8d7c1b4d6e139ba4e3b5d0965ba47bb019d97cd402c04bff75e3614698d , build time : Tue, 13 Jan 2026 14:51:12 UTC
