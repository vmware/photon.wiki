



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-5.0-91-0160
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2023-12-01
  
Affected Release: 5.0-91

## Details
  
Updates of ['chromium', 'samba-client'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
samba-client - ['[CVE-2023-3961](https://nvd.nist.gov/vuln/detail/CVE-2023-3961)']

### Important
  
chromium - ['[CVE-2023-4429](https://nvd.nist.gov/vuln/detail/CVE-2023-4429)', '[CVE-2023-5186](https://nvd.nist.gov/vuln/detail/CVE-2023-5186)', '[CVE-2023-4761](https://nvd.nist.gov/vuln/detail/CVE-2023-4761)', '[CVE-2023-4762](https://nvd.nist.gov/vuln/detail/CVE-2023-4762)', '[CVE-2023-5474](https://nvd.nist.gov/vuln/detail/CVE-2023-5474)', '[CVE-2023-5187](https://nvd.nist.gov/vuln/detail/CVE-2023-5187)', '[CVE-2023-5218](https://nvd.nist.gov/vuln/detail/CVE-2023-5218)', '[CVE-2023-4428](https://nvd.nist.gov/vuln/detail/CVE-2023-4428)', '[CVE-2023-5217](https://nvd.nist.gov/vuln/detail/CVE-2023-5217)', '[CVE-2023-4431](https://nvd.nist.gov/vuln/detail/CVE-2023-4431)', '[CVE-2023-4863](https://nvd.nist.gov/vuln/detail/CVE-2023-4863)', '[CVE-2023-4572](https://nvd.nist.gov/vuln/detail/CVE-2023-4572)', '[CVE-2023-4763](https://nvd.nist.gov/vuln/detail/CVE-2023-4763)', '[CVE-2023-5476](https://nvd.nist.gov/vuln/detail/CVE-2023-5476)', '[CVE-2023-5346](https://nvd.nist.gov/vuln/detail/CVE-2023-5346)', '[CVE-2023-4430](https://nvd.nist.gov/vuln/detail/CVE-2023-4430)', '[CVE-2023-4427](https://nvd.nist.gov/vuln/detail/CVE-2023-4427)']

### Moderate
  
chromium - ['[CVE-2023-4904](https://nvd.nist.gov/vuln/detail/CVE-2023-4904)', '[CVE-2023-5487](https://nvd.nist.gov/vuln/detail/CVE-2023-5487)', '[CVE-2023-5481](https://nvd.nist.gov/vuln/detail/CVE-2023-5481)', '[CVE-2023-4764](https://nvd.nist.gov/vuln/detail/CVE-2023-4764)', '[CVE-2023-4906](https://nvd.nist.gov/vuln/detail/CVE-2023-4906)', '[CVE-2023-4907](https://nvd.nist.gov/vuln/detail/CVE-2023-4907)', '[CVE-2023-5477](https://nvd.nist.gov/vuln/detail/CVE-2023-5477)', '[CVE-2023-5478](https://nvd.nist.gov/vuln/detail/CVE-2023-5478)', '[CVE-2023-5485](https://nvd.nist.gov/vuln/detail/CVE-2023-5485)', '[CVE-2023-5484](https://nvd.nist.gov/vuln/detail/CVE-2023-5484)', '[CVE-2023-5475](https://nvd.nist.gov/vuln/detail/CVE-2023-5475)', '[CVE-2023-5483](https://nvd.nist.gov/vuln/detail/CVE-2023-5483)', '[CVE-2023-4909](https://nvd.nist.gov/vuln/detail/CVE-2023-4909)', '[CVE-2023-4905](https://nvd.nist.gov/vuln/detail/CVE-2023-4905)', '[CVE-2023-4903](https://nvd.nist.gov/vuln/detail/CVE-2023-4903)', '[CVE-2023-5479](https://nvd.nist.gov/vuln/detail/CVE-2023-5479)', '[CVE-2023-4908](https://nvd.nist.gov/vuln/detail/CVE-2023-4908)', '[CVE-2023-5486](https://nvd.nist.gov/vuln/detail/CVE-2023-5486)', '[CVE-2023-4902](https://nvd.nist.gov/vuln/detail/CVE-2023-4902)', '[CVE-2023-4900](https://nvd.nist.gov/vuln/detail/CVE-2023-4900)', '[CVE-2023-5473](https://nvd.nist.gov/vuln/detail/CVE-2023-5473)', '[CVE-2023-4901](https://nvd.nist.gov/vuln/detail/CVE-2023-4901)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
chromium-119.0.6045.176-1.ph5.x86_64.rpm | size : 74M , sha256 : eb57dd8982d82c2b82ce7407e3d35587a47e9529521b42927051cd1edd43acc0 , build time : Fri, 01 Dec 2023 00:42:27 UTC
  
samba-client-4.18.8-1.ph5.x86_64.rpm | size : 1.2M , sha256 : 51fc40695ec7c1c2eed6595e6b00ad1801685c0b3e8ff4fc8d9ecba60dda7d04 , build time : Thu, 30 Nov 2023 23:02:10 UTC
  
samba-client-devel-4.18.8-1.ph5.x86_64.rpm | size : 212K , sha256 : 3ba6caf00227640374086f7f2724ae4f2688d82dab2db59187fb90318eb43fb3 , build time : Thu, 30 Nov 2023 23:02:10 UTC
  
samba-client-libs-4.18.8-1.ph5.x86_64.rpm | size : 6.2M , sha256 : c57150e292b062578e7900de573575ced90183abe2f5d736494de8ddc56cb819 , build time : Thu, 30 Nov 2023 23:02:10 UTC
