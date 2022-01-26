



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-0375
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2021-03-24
  
Affected Release: 1.0

## Details
  
Updates of ['linux', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2021-27365](https://nvd.nist.gov/vuln/detail/CVE-2021-27365)', 
'[CVE-2021-28972](https://nvd.nist.gov/vuln/detail/CVE-2021-28972)', 
'[CVE-2021-28660](https://nvd.nist.gov/vuln/detail/CVE-2021-28660)', 
'[CVE-2021-3612](https://nvd.nist.gov/vuln/detail/CVE-2021-3612)', 
'[CVE-2021-0512](https://nvd.nist.gov/vuln/detail/CVE-2021-0512)', 
'[CVE-2021-27364](https://nvd.nist.gov/vuln/detail/CVE-2021-27364)']
  
linux-esx - ['[CVE-2021-27365](https://nvd.nist.gov/vuln/detail/CVE-2021-27365)', 
'[CVE-2021-28660](https://nvd.nist.gov/vuln/detail/CVE-2021-28660)', 
'[CVE-2021-27364](https://nvd.nist.gov/vuln/detail/CVE-2021-27364)']

### Moderate
  
linux - ['[CVE-2021-27363](https://nvd.nist.gov/vuln/detail/CVE-2021-27363)', 
'[CVE-2021-29265](https://nvd.nist.gov/vuln/detail/CVE-2021-29265)', 
'[CVE-2021-20261](https://nvd.nist.gov/vuln/detail/CVE-2021-20261)', 
'[CVE-2021-28038](https://nvd.nist.gov/vuln/detail/CVE-2021-28038)', 
'[CVE-2021-28964](https://nvd.nist.gov/vuln/detail/CVE-2021-28964)', 
'[CVE-2021-30002](https://nvd.nist.gov/vuln/detail/CVE-2021-30002)']
  
linux-esx - ['[CVE-2021-27363](https://nvd.nist.gov/vuln/detail/CVE-2021-27363)', 
'[CVE-2021-20261](https://nvd.nist.gov/vuln/detail/CVE-2021-20261)', 
'[CVE-2021-28038](https://nvd.nist.gov/vuln/detail/CVE-2021-28038)', 
'[CVE-2021-28964](https://nvd.nist.gov/vuln/detail/CVE-2021-28964)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-drivers-gpu-4.4.263-1.ph1.x86_64.rpm | size : 1.5M , sha256 : 
42eb1d2f554183555a4ce2a58bae1da904a765d4392df51a72e6b04101364c9c , build time : Sat, 27 Mar 2021 03:20:47 UTC
  
linux-oprofile-4.4.263-1.ph1.x86_64.rpm | size : 52K , sha256 : 
d8965fbe0a193d2299d1a30e8880deeaf01a4264b3efdd56c704d5d132193832 , build time : Sat, 27 Mar 2021 03:20:47 UTC
  
linux-dev-4.4.263-1.ph1.x86_64.rpm | size : 10M , sha256 : 
98d8a3dd76b4537871599895db2f9535dcfa599fd5ee9ea82e07bb9c67bc153a , build time : Sat, 27 Mar 2021 03:20:47 UTC
  
linux-esx-docs-4.4.263-1.ph1.x86_64.rpm | size : 6.7M , sha256 : 
81b043c05c01d5824added592b1be13934e11f79230439b9b8730da7986c14ef , build time : Sat, 27 Mar 2021 03:15:56 UTC
  
linux-tools-4.4.263-1.ph1.x86_64.rpm | size : 836K , sha256 : 
8047116380c54a670d5741559765ad8b89f0397c7a9381b6bdb7e5c769c055d4 , build time : Sat, 27 Mar 2021 03:20:47 UTC
  
linux-sound-4.4.263-1.ph1.x86_64.rpm | size : 268K , sha256 : 
ca5cbb9ee5b64c5d4695e076d60d07ca4a0af77767d2048e833a15a5da1c6620 , build time : Sat, 27 Mar 2021 03:20:47 UTC
  
linux-docs-4.4.263-1.ph1.x86_64.rpm | size : 6.7M , sha256 : 
6684fc7dcae92fa814d8bd2ef116fc50ba32dac1d6b637716f00675ed1d7327d , build time : Sat, 27 Mar 2021 03:20:47 UTC
  
linux-api-headers-4.4.263-1.ph1.noarch.rpm | size : 1.1M , sha256 : 
12cd75bfaf390409c12d1a8df2396df9f47a6d708a2584c008b60239fadfb7d8 , build time : Sat, 27 Mar 2021 02:58:10 UTC
  
linux-esx-devel-4.4.263-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
62573da07d03221e53056cf6d64630a49faec89b819b4198ed50107d2b8e08da , build time : Sat, 27 Mar 2021 03:15:56 UTC
  
linux-esx-4.4.263-1.ph1.x86_64.rpm | size : 7.7M , sha256 : 
f5a6e4cac5fc90b44dda3083b53b72cad7f0f23736f706933b3b816aeb81dc97 , build time : Sat, 27 Mar 2021 04:05:12 UTC
  
linux-4.4.263-1.ph1.x86_64.rpm | size : 19M , sha256 : 645cbc24a7fbffc2ee35fc95bdcb1b24e20b38c5403e944c8e7b8c8122ce2c88 
, build time : Sat, 27 Mar 2021 04:05:13 UTC
  
linux-drivers-gpu-4.4.263-1.ph1.x86_64.rpm | size : 1.5M , sha256 : 
42eb1d2f554183555a4ce2a58bae1da904a765d4392df51a72e6b04101364c9c , build time : Sat, 27 Mar 2021 03:20:47 UTC
  
linux-oprofile-4.4.263-1.ph1.x86_64.rpm | size : 52K , sha256 : 
d8965fbe0a193d2299d1a30e8880deeaf01a4264b3efdd56c704d5d132193832 , build time : Sat, 27 Mar 2021 03:20:47 UTC
  
linux-dev-4.4.263-1.ph1.x86_64.rpm | size : 10M , sha256 : 
98d8a3dd76b4537871599895db2f9535dcfa599fd5ee9ea82e07bb9c67bc153a , build time : Sat, 27 Mar 2021 03:20:47 UTC
  
linux-esx-docs-4.4.263-1.ph1.x86_64.rpm | size : 6.7M , sha256 : 
81b043c05c01d5824added592b1be13934e11f79230439b9b8730da7986c14ef , build time : Sat, 27 Mar 2021 03:15:56 UTC
  
linux-tools-4.4.263-1.ph1.x86_64.rpm | size : 836K , sha256 : 
8047116380c54a670d5741559765ad8b89f0397c7a9381b6bdb7e5c769c055d4 , build time : Sat, 27 Mar 2021 03:20:47 UTC
  
linux-sound-4.4.263-1.ph1.x86_64.rpm | size : 268K , sha256 : 
ca5cbb9ee5b64c5d4695e076d60d07ca4a0af77767d2048e833a15a5da1c6620 , build time : Sat, 27 Mar 2021 03:20:47 UTC
  
linux-docs-4.4.263-1.ph1.x86_64.rpm | size : 6.7M , sha256 : 
6684fc7dcae92fa814d8bd2ef116fc50ba32dac1d6b637716f00675ed1d7327d , build time : Sat, 27 Mar 2021 03:20:47 UTC
  
linux-api-headers-4.4.263-1.ph1.noarch.rpm | size : 1.1M , sha256 : 
12cd75bfaf390409c12d1a8df2396df9f47a6d708a2584c008b60239fadfb7d8 , build time : Sat, 27 Mar 2021 02:58:10 UTC
  
linux-esx-devel-4.4.263-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
62573da07d03221e53056cf6d64630a49faec89b819b4198ed50107d2b8e08da , build time : Sat, 27 Mar 2021 03:15:56 UTC
  
linux-esx-4.4.263-1.ph1.x86_64.rpm | size : 7.7M , sha256 : 
f5a6e4cac5fc90b44dda3083b53b72cad7f0f23736f706933b3b816aeb81dc97 , build time : Sat, 27 Mar 2021 04:05:12 UTC
  
linux-4.4.263-1.ph1.x86_64.rpm | size : 19M , sha256 : 645cbc24a7fbffc2ee35fc95bdcb1b24e20b38c5403e944c8e7b8c8122ce2c88 
, build time : Sat, 27 Mar 2021 04:05:13 UTC
  
linux-esx-4.4.263-1.ph1.x86_64.rpm | size : 7.7M , sha256 : 
f5a6e4cac5fc90b44dda3083b53b72cad7f0f23736f706933b3b816aeb81dc97 , build time : Sat, 27 Mar 2021 04:05:12 UTC
  
linux-esx-docs-4.4.263-1.ph1.x86_64.rpm | size : 6.7M , sha256 : 
81b043c05c01d5824added592b1be13934e11f79230439b9b8730da7986c14ef , build time : Sat, 27 Mar 2021 03:15:56 UTC
  
linux-esx-devel-4.4.263-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
62573da07d03221e53056cf6d64630a49faec89b819b4198ed50107d2b8e08da , build time : Sat, 27 Mar 2021 03:15:56 UTC
  
linux-esx-4.4.263-1.ph1.x86_64.rpm | size : 7.7M , sha256 : 
f5a6e4cac5fc90b44dda3083b53b72cad7f0f23736f706933b3b816aeb81dc97 , build time : Sat, 27 Mar 2021 04:05:12 UTC
  
linux-esx-docs-4.4.263-1.ph1.x86_64.rpm | size : 6.7M , sha256 : 
81b043c05c01d5824added592b1be13934e11f79230439b9b8730da7986c14ef , build time : Sat, 27 Mar 2021 03:15:56 UTC
  
linux-esx-devel-4.4.263-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
62573da07d03221e53056cf6d64630a49faec89b819b4198ed50107d2b8e08da , build time : Sat, 27 Mar 2021 03:15:56 UTC
