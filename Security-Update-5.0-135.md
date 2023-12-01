



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-5.0-0135
  
Type            : Security
  
Severity        : ['Critical', 'Moderate']
  
Issue date      : 2023-11-03
  
Affected Release: 5.0

## Details
  
Updates of ['coredns', 'traceroute', 'linux-secure', 'linux-esx', 'linux-rt'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
coredns - ['[CVE-2021-28235](https://nvd.nist.gov/vuln/detail/CVE-2021-28235)']

### Moderate
  
coredns - ['[CVE-2023-32082](https://nvd.nist.gov/vuln/detail/CVE-2023-32082)']
  
traceroute - ['[CVE-2023-46316](https://nvd.nist.gov/vuln/detail/CVE-2023-46316)']
  
linux-secure - ['[CVE-2023-0597](https://nvd.nist.gov/vuln/detail/CVE-2023-0597)']
  
linux-esx - ['[CVE-2023-0597](https://nvd.nist.gov/vuln/detail/CVE-2023-0597)']
  
linux-rt - ['[CVE-2023-0597](https://nvd.nist.gov/vuln/detail/CVE-2023-0597)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-secure', 'linux-esx', 'linux-rt'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
coredns-1.11.1-1.ph5.x86_64.rpm | size : 12M , sha256 : f3e27880fda31b004d471c74d2b2cb07f0f365608771644b2175ab54875842ab , build time : Fri, 03 Nov 2023 15:58:49 UTC
  
traceroute-2.1.3-1.ph5.x86_64.rpm | size : 56K , sha256 : 6ec6d485933e61f833f4d273e7b08a93e4c51524cd88116d4a5cfa69a46e1fd7 , build time : Fri, 03 Nov 2023 15:58:37 UTC
  
linux-secure-6.1.60-5.ph5.x86_64.rpm | size : 30M , sha256 : 988c1ea3c617a24baf11535ccee4aaf112cbd87746598b3f0ae8752064013a60 , build time : Fri, 03 Nov 2023 17:41:48 UTC
  
linux-secure-devel-6.1.60-5.ph5.x86_64.rpm | size : 12M , sha256 : 463e8c48bf0bfa31b6a1c7831964ba39bd76dea1419d62724299a75090b55ab7 , build time : Fri, 03 Nov 2023 15:58:46 UTC
  
linux-secure-docs-6.1.60-5.ph5.x86_64.rpm | size : 9.3M , sha256 : b006eb5e0a211b9976711a9263f5af17898a48a76e66f032d8f406ec67345df5 , build time : Fri, 03 Nov 2023 15:58:46 UTC
  
linux-esx-6.1.60-4.ph5.x86_64.rpm | size : 17M , sha256 : 59d660b0ed3d21b3e40a8010c30100ab28c7b22d0eaa4d62b6667e0b112ddc8c , build time : Fri, 03 Nov 2023 17:41:38 UTC
  
linux-esx-devel-6.1.60-4.ph5.x86_64.rpm | size : 12M , sha256 : 57562c4ef368fcf0c061d488a67fa0e99440e9e4e9b3ded11853a6766243a550 , build time : Fri, 03 Nov 2023 15:58:47 UTC
  
linux-esx-docs-6.1.60-4.ph5.x86_64.rpm | size : 9.3M , sha256 : 54d33ef465b13d068a2baaf858d0eeb6db41c78c70c39a92b3076ac32f1b1244 , build time : Fri, 03 Nov 2023 15:58:47 UTC
  
linux-rt-6.1.60-4.ph5.x86_64.rpm | size : 34M , sha256 : 26e9e0244a7677d3303e94dcb53e2bed1441d0c2db51ba7b5672b57103bbaca7 , build time : Fri, 03 Nov 2023 17:41:57 UTC
  
linux-rt-devel-6.1.60-4.ph5.x86_64.rpm | size : 12M , sha256 : 740345b49fddf807aaf58c39ffbd553daec336a9be63fe52d0a8e90166d82335 , build time : Fri, 03 Nov 2023 15:58:52 UTC
  
linux-rt-docs-6.1.60-4.ph5.x86_64.rpm | size : 9.2M , sha256 : 7927c44c0645dfcd547a84f661a1fcff22f0fe7012876d36a175e22c9393afa3 , build time : Fri, 03 Nov 2023 15:58:52 UTC
