



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2020-0281
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2020-09-09
  
Affected Release: 2.0

## Details
  
Updates of ['zeromq', 'kibana', 'elasticsearch', 'postgresql'] packages of Photon OS have been released.
## Affected Packages

### Important
  
zeromq - ['[CVE-2020-15166](https://nvd.nist.gov/vuln/detail/CVE-2020-15166)']
  
postgresql - ['[CVE-2020-14349](https://nvd.nist.gov/vuln/detail/CVE-2020-14349)', 
'[CVE-2020-14350](https://nvd.nist.gov/vuln/detail/CVE-2020-14350)']

### Moderate
  
kibana - ['[CVE-2020-7016](https://nvd.nist.gov/vuln/detail/CVE-2020-7016)', 
'[CVE-2020-7017](https://nvd.nist.gov/vuln/detail/CVE-2020-7017)']
  
elasticsearch - ['[CVE-2020-7019](https://nvd.nist.gov/vuln/detail/CVE-2020-7019)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
zeromq-4.1.4-5.ph2.x86_64.rpm | size : 592K , sha256 : 96df88fc147defbff8ecb8b0b3ce4ffe4bb6200a4f2a63fcdaa2177ca426a04b 
, build time : Tue, 08 Sep 2020 16:46:56 UTC
  
zeromq-devel-4.1.4-5.ph2.x86_64.rpm | size : 116K , sha256 : 
ca7295b645d77a47fda3fddd6f617898a2ecc916af8778771cf9bf27dbf29298 , build time : Tue, 08 Sep 2020 16:46:56 UTC
  
kibana-6.8.12-1.ph2.x86_64.rpm | size : 70M , sha256 : 536a0e3abc247dd9b79960c96ef3347fb933453c73f72c850e13454bc2eab835 
, build time : Tue, 08 Sep 2020 17:30:06 UTC
  
elasticsearch-6.8.12-1.ph2.x86_64.rpm | size : 65M , sha256 : 
440a2b5788a5fa9342d5605e60e75e53080c58e47673b0286b819a7bb68e8d9a , build time : Tue, 08 Sep 2020 16:47:37 UTC
  
postgresql-9.6.19-1.ph2.x86_64.rpm | size : 5.8M , sha256 : 
a93092ad83755d7866fe0e61fde525d75180c7bac6ce9a300744e1b503554663 , build time : Tue, 08 Sep 2020 16:51:12 UTC
  
postgresql-libs-9.6.19-1.ph2.x86_64.rpm | size : 1.2M , sha256 : 
a8abf3a966d277a153cb12957d7b7db55df4292c5f59a275a0e2edf871918cac , build time : Tue, 08 Sep 2020 16:51:12 UTC
  
postgresql-devel-9.6.19-1.ph2.x86_64.rpm | size : 1.2M , sha256 : 
fc4488d944319be41d6cb4df5374368ed4191c2aed3890214e03e50a38019629 , build time : Tue, 08 Sep 2020 16:51:12 UTC
