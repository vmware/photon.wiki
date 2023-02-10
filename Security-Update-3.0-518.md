



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-3.0-0518
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2023-01-19
  
Affected Release: 3.0

## Details
  
Updates of ['krb5', 'e2fsprogs', 'apache-tomcat', 'sudo'] packages of Photon OS have been released.
## Affected Packages

### Important
  
krb5 - ['[CVE-2022-42898](https://nvd.nist.gov/vuln/detail/CVE-2022-42898)']
  
e2fsprogs - ['[CVE-2022-1304](https://nvd.nist.gov/vuln/detail/CVE-2022-1304)']
  
apache-tomcat - ['[CVE-2022-45143](https://nvd.nist.gov/vuln/detail/CVE-2022-45143)', 
'[CVE-2022-42252](https://nvd.nist.gov/vuln/detail/CVE-2022-42252)']

### Moderate
  
sudo - ['[CVE-2023-22809](https://nvd.nist.gov/vuln/detail/CVE-2023-22809)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
krb5-1.17-4.ph3.x86_64.rpm | size : 1.5M , sha256 : e19ba50aee778e697a1d0a3f6379303a2ca007267b2d45761b09cc00f0cf2402 , 
build time : Thu, 19 Jan 2023 02:24:40 UTC
  
krb5-devel-1.17-4.ph3.x86_64.rpm | size : 160K , sha256 : 
54d71a0b14eca87f960a7488fefc6e8ccf8be6a0043d3036df0b40bce9973548 , build time : Thu, 19 Jan 2023 02:24:40 UTC
  
krb5-lang-1.17-4.ph3.x86_64.rpm | size : 72K , sha256 : c00080ed9a66ae68712b08b7d75cb396d7518855b5d145c645849be391ea1ff8
 , build time : Thu, 19 Jan 2023 02:24:40 UTC
  
e2fsprogs-1.46.5-2.ph3.x86_64.rpm | size : 864K , sha256 : 
734878bc9a55f5184a7d1c21980a399c31374f7fddfc9a7e74a7cd5c7fce7101 , build time : Thu, 19 Jan 2023 02:21:24 UTC
  
e2fsprogs-devel-1.46.5-2.ph3.x86_64.rpm | size : 312K , sha256 : 
e2764779467b6e9c2e1e5edd8b92a7ff66051a96d4d087676818ad72426c28eb , build time : Thu, 19 Jan 2023 02:21:24 UTC
  
e2fsprogs-lang-1.46.5-2.ph3.x86_64.rpm | size : 1016K , sha256 : 
1512faf544c5a302e00c191198e59cae9c1fce9b670e90bf3879bf6ad19740d7 , build time : Thu, 19 Jan 2023 02:21:24 UTC
  
e2fsprogs-libs-1.46.5-2.ph3.x86_64.rpm | size : 28K , sha256 : 
80e32b97bee78f6c9236b51150492cfa7de708c718a60e354edf8657121e165f , build time : Thu, 19 Jan 2023 02:21:24 UTC
  
apache-tomcat-8.5.84-1.ph3.noarch.rpm | size : 8.4M , sha256 : 
73425a4fcb44cc15f4133df101e09cccc37d00041aff1b615dcd3a4882001a88 , build time : Thu, 19 Jan 2023 02:23:25 UTC
  
apache-tomcat-8.5.84-1.ph3.noarch.rpm | size : 8.4M , sha256 : 
73425a4fcb44cc15f4133df101e09cccc37d00041aff1b615dcd3a4882001a88 , build time : Thu, 19 Jan 2023 02:23:25 UTC
  
sudo-1.9.5-5.ph3.x86_64.rpm | size : 1.8M , sha256 : fb78c336239650a5049b0c486f60de918d24404b837b20b3feb5d0eed73ba9cc , 
build time : Thu, 19 Jan 2023 02:22:10 UTC
