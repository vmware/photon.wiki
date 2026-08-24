



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2026-5.0-92-0741
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2026-01-16
  
Affected Release: 5.0-92

## Details
  
Updates of ['linux-esx', 'python3-urllib3'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-esx - ['[CVE-2025-71116](https://nvd.nist.gov/vuln/detail/CVE-2025-71116)', '[CVE-2025-68799](https://nvd.nist.gov/vuln/detail/CVE-2025-68799)', '[CVE-2025-68806](https://nvd.nist.gov/vuln/detail/CVE-2025-68806)', '[CVE-2025-68325](https://nvd.nist.gov/vuln/detail/CVE-2025-68325)', '[CVE-2025-68803](https://nvd.nist.gov/vuln/detail/CVE-2025-68803)', '[CVE-2025-68817](https://nvd.nist.gov/vuln/detail/CVE-2025-68817)', '[CVE-2025-68813](https://nvd.nist.gov/vuln/detail/CVE-2025-68813)', '[CVE-2025-68369](https://nvd.nist.gov/vuln/detail/CVE-2025-68369)', '[CVE-2025-68783](https://nvd.nist.gov/vuln/detail/CVE-2025-68783)']
  
python3-urllib3 - ['[CVE-2025-66471](https://nvd.nist.gov/vuln/detail/CVE-2025-66471)']

### Moderate
  
linux-esx - ['[CVE-2025-71149](https://nvd.nist.gov/vuln/detail/CVE-2025-71149)', '[CVE-2025-71120](https://nvd.nist.gov/vuln/detail/CVE-2025-71120)', '[CVE-2025-68776](https://nvd.nist.gov/vuln/detail/CVE-2025-68776)', '[CVE-2025-71147](https://nvd.nist.gov/vuln/detail/CVE-2025-71147)', '[CVE-2025-71150](https://nvd.nist.gov/vuln/detail/CVE-2025-71150)', '[CVE-2025-71154](https://nvd.nist.gov/vuln/detail/CVE-2025-71154)', '[CVE-2025-71127](https://nvd.nist.gov/vuln/detail/CVE-2025-71127)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-esx-6.1.160-1.ph5.x86_64.rpm | size : 17M , sha256 : dbca1d644c29dfe8cdcf8d151b818589b28c0f60b606c99dff3765f7f89e0b72 , build time : Fri, 16 Jan 2026 07:54:35 UTC
  
linux-esx-devel-6.1.160-1.ph5.x86_64.rpm | size : 12M , sha256 : 8c89d322fda876d6a51ee5f8c59ab758f46b8cd6d52db74a505ee74fd85261b3 , build time : Fri, 16 Jan 2026 07:54:35 UTC
  
linux-esx-docs-6.1.160-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 08e48176b49ff976b0d6f1d836d6bedc01ea392c0da3e1d1fd7017e70d4757c1 , build time : Fri, 16 Jan 2026 07:54:35 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-9.0601160001.ph5.x86_64.rpm | size : 232K , sha256 : 6dd8f761cc6ebcf32f5a7a3e14258ab3eb0dc727c297bfa7e7bda37ec0f03af1 , build time : Fri, 16 Jan 2026 08:32:01 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-9.0601160001.ph5.x86_64.rpm | size : 12K , sha256 : 2e00637c1b9f359a83652826f68a166ad935c85471957ef3309c23fb2a396f19 , build time : Fri, 16 Jan 2026 08:32:01 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-8.0601160001.ph5.x86_64.rpm | size : 96K , sha256 : e5528e46e37cca046827f767497fe5b999e1f57bc8f256bba186e4946e0a2fac , build time : Fri, 16 Jan 2026 08:32:01 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-8.0601160001.ph5.x86_64.rpm | size : 12K , sha256 : 30baa5a37ba8d7cb764933f20ac550222fdbc729a34db0dd6ac03469dda6ab49 , build time : Fri, 16 Jan 2026 08:32:01 UTC
  
linux-esx-drivers-intel-ice-1.13.7-8.0601160001.ph5.x86_64.rpm | size : 456K , sha256 : 34508dbb0dd0a12db51ab7df4a523cc6c98ccfffa314fc8e64a3998d1dd41a4c , build time : Fri, 16 Jan 2026 08:33:32 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-8.0601160001.ph5.x86_64.rpm | size : 12K , sha256 : 9adbe96b2b8fc22b3314ae2f51bbf7bcb1920e99813966b61547245f5c72fe59 , build time : Fri, 16 Jan 2026 08:33:32 UTC
  
linux-esx-debuginfo-6.1.160-1.ph5.x86_64.rpm | size : 259M , sha256 : 3e41409eea621b256b6f57ab7d4e1424ed288f70c095b3b9525cdfc563b1058a , build time : Fri, 16 Jan 2026 07:54:35 UTC
  
linux-esx-drivers-intel-i40e-debuginfo-2.22.18-9.0601160001.ph5.x86_64.rpm | size : 2.4M , sha256 : f8afeeff314abd05343b0a4f4ef8787b947c7e8f12be4455572d99c24ed448c9 , build time : Fri, 16 Jan 2026 08:32:01 UTC
  
linux-esx-drivers-intel-iavf-debuginfo-4.9.5-8.0601160001.ph5.x86_64.rpm | size : 1.5M , sha256 : 118048e660d1363c86f4621e6884eeb4287a1b3ce1179cd657e6a85ca0f6f1dd , build time : Fri, 16 Jan 2026 08:32:01 UTC
  
linux-esx-drivers-intel-ice-debuginfo-1.13.7-8.0601160001.ph5.x86_64.rpm | size : 8.9M , sha256 : edce4443a2f9a3dd28f3b8725a0a8c27ea9f6075af76099037d86b7da299a775 , build time : Fri, 16 Jan 2026 08:33:32 UTC
  
python3-urllib3-1.26.19-5.ph5.noarch.rpm | size : 268K , sha256 : 345662217fb4a43b6c78bdf02ac655b9a7bc3fe2adbda8f3ad797d92e581e755 , build time : Fri, 16 Jan 2026 07:53:16 UTC
