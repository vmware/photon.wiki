



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-0349
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2021-05-28
  
Affected Release: 2.0

## Details
  
Updates of ['dhcp', 'gnutls', 'curl', 'nginx'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
gnutls - ['[CVE-2021-20231](https://nvd.nist.gov/vuln/detail/CVE-2021-20231)', 
'[CVE-2021-20232](https://nvd.nist.gov/vuln/detail/CVE-2021-20232)']

### Important
  
curl - ['[CVE-2021-22901](https://nvd.nist.gov/vuln/detail/CVE-2021-22901)']
  
nginx - ['[CVE-2021-23017](https://nvd.nist.gov/vuln/detail/CVE-2021-23017)']

### Moderate
  
dhcp - ['[CVE-2021-25217](https://nvd.nist.gov/vuln/detail/CVE-2021-25217)']
  
curl - ['[CVE-2021-22898](https://nvd.nist.gov/vuln/detail/CVE-2021-22898)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
dhcp-client-4.3.5-7.ph2.x86_64.rpm | size : 908K , sha256 : 
f62b9a0448c693c10c38c4a4caa251dfc998bccc3785d9144ccd1dc3d87f43e7 , build time : Thu, 27 May 2021 16:51:07 UTC
  
dhcp-server-4.3.5-7.ph2.x86_64.rpm | size : 2.7M , sha256 : 
fc3740ab534a005a18e7d25a33c5859147260bffcc96f918895bc2391a905fe0 , build time : Thu, 27 May 2021 16:51:07 UTC
  
dhcp-devel-4.3.5-7.ph2.x86_64.rpm | size : 24K , sha256 : 
ee5e1e5af66a0d81f2914cf35d814cee63d526e847cc86a2a071633690240945 , build time : Thu, 27 May 2021 16:51:07 UTC
  
dhcp-libs-4.3.5-7.ph2.x86_64.rpm | size : 68K , sha256 : 
e4d730454ad6dc5100a5ded74cc12324d0f04183f9b24c8df068f7717fb05c4f , build time : Thu, 27 May 2021 16:51:07 UTC
  
gnutls-devel-3.6.15-3.ph2.x86_64.rpm | size : 1.2M , sha256 : 
5af2da28bc7fc6e5b1273ea230ac2fa3e7b337b7b0a96cc42d79e8a1c5bf51b0 , build time : Thu, 27 May 2021 17:02:17 UTC
  
gnutls-3.6.15-3.ph2.x86_64.rpm | size : 1.5M , sha256 : 1af1ad70632e0ce586ce1572847a17cbc43307267714cb96b45f15285a417fc0
 , build time : Thu, 27 May 2021 17:02:17 UTC
  
curl-7.75.0-2.ph2.x86_64.rpm | size : 196K , sha256 : a20e6a374f220cfaa312675ff214592fb8fc017edae9a20f716a528a8f0a3690 ,
 build time : Thu, 27 May 2021 16:44:56 UTC
  
curl-devel-7.75.0-2.ph2.x86_64.rpm | size : 748K , sha256 : 
b9f070de8162dfce3b9401f50adbc1b7bba8b55aa20a219d799c251742fe4251 , build time : Thu, 27 May 2021 16:44:56 UTC
  
curl-libs-7.75.0-2.ph2.x86_64.rpm | size : 292K , sha256 : 
bac8b152b0fd7bb94d6da497ea805f264965144f0449f3336a5a1a1b6ead8809 , build time : Thu, 27 May 2021 16:44:56 UTC
  
curl-7.75.0-2.ph2.x86_64.rpm | size : 196K , sha256 : a20e6a374f220cfaa312675ff214592fb8fc017edae9a20f716a528a8f0a3690 ,
 build time : Thu, 27 May 2021 16:44:56 UTC
  
curl-devel-7.75.0-2.ph2.x86_64.rpm | size : 748K , sha256 : 
b9f070de8162dfce3b9401f50adbc1b7bba8b55aa20a219d799c251742fe4251 , build time : Thu, 27 May 2021 16:44:56 UTC
  
curl-libs-7.75.0-2.ph2.x86_64.rpm | size : 292K , sha256 : 
bac8b152b0fd7bb94d6da497ea805f264965144f0449f3336a5a1a1b6ead8809 , build time : Thu, 27 May 2021 16:44:56 UTC
  
nginx-1.16.1-3.ph2.x86_64.rpm | size : 616K , sha256 : 0c62de719e7cc0f93143f10de48e382780e6638a5138ebdde196d73cd7424007 
, build time : Thu, 27 May 2021 16:44:02 UTC
