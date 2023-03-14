



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-4.0-0350
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2023-03-07
  
Affected Release: 4.0

## Details
  
Updates of ['haproxy', 'containerd', 'curl'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
haproxy - ['[CVE-2023-25725](https://nvd.nist.gov/vuln/detail/CVE-2023-25725)']
  
curl - ['[CVE-2023-23914](https://nvd.nist.gov/vuln/detail/CVE-2023-23914)']

### Important
  
containerd - ['[CVE-2023-25173](https://nvd.nist.gov/vuln/detail/CVE-2023-25173)']
  
curl - ['[CVE-2023-23916](https://nvd.nist.gov/vuln/detail/CVE-2023-23916)']

### Moderate
  
containerd - ['[CVE-2023-25153](https://nvd.nist.gov/vuln/detail/CVE-2023-25153)']
  
curl - ['[CVE-2023-23915](https://nvd.nist.gov/vuln/detail/CVE-2023-23915)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
haproxy-2.6.0-2.ph4.x86_64.rpm | size : 1.1M , sha256 : d4f118232e02323441848e395264022e579c38b0236ffb79dab4138f28543638
 , build time : Tue, 07 Mar 2023 18:36:14 UTC
  
haproxy-doc-2.6.0-2.ph4.x86_64.rpm | size : 380K , sha256 : 
9524958d0190e0cacc4ee2f5af71afcfef9546896cc93ea566b829f235d2d763 , build time : Tue, 07 Mar 2023 18:36:14 UTC
  
containerd-1.6.8-4.ph4.x86_64.rpm | size : 23M , sha256 : 
8df6d5c7e2c8a2943fd7948cbc245918f9271bc3661600d68b300e66d126c9f8 , build time : Tue, 07 Mar 2023 18:36:22 UTC
  
containerd-doc-1.6.8-4.ph4.x86_64.rpm | size : 20K , sha256 : 
c33e9263297cc6769cf7c0a203a6175d6c4a2828306409692126ca10090740a2 , build time : Tue, 07 Mar 2023 18:36:22 UTC
  
containerd-extras-1.6.8-4.ph4.x86_64.rpm | size : 12M , sha256 : 
2e1667df0ece896cbd6834fff65738fef8bf472d61dffc4fd5a5562d9a61a9d0 , build time : Tue, 07 Mar 2023 18:36:22 UTC
  
curl-7.86.0-4.ph4.x86_64.rpm | size : 152K , sha256 : 6f77a855c7db6169af4a3bea16d25b36bb0c447443a1b7f87435d8127cf4f268 ,
 build time : Tue, 07 Mar 2023 18:35:08 UTC
  
curl-devel-7.86.0-4.ph4.x86_64.rpm | size : 812K , sha256 : 
b277cee51073f90a78a44609ba9904b75d3bb8e2a2d6bec55026804ffc666592 , build time : Tue, 07 Mar 2023 18:35:08 UTC
  
curl-libs-7.86.0-4.ph4.x86_64.rpm | size : 288K , sha256 : 
20663b7a6a22d4dd94bdb049a9a2219ab76468dde917e196453742525010d831 , build time : Tue, 07 Mar 2023 18:35:08 UTC
