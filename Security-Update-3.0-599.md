



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-3.0-0599
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2023-06-17
  
Affected Release: 3.0

## Details
  
Updates of ['apache-tomcat', 'falco', 'libX11'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
falco - ['[CVE-2020-27304](https://nvd.nist.gov/vuln/detail/CVE-2020-27304)']

### Important
  
apache-tomcat - ['[CVE-2023-28709](https://nvd.nist.gov/vuln/detail/CVE-2023-28709)']

### Moderate
  
libX11 - ['[CVE-2023-3138](https://nvd.nist.gov/vuln/detail/CVE-2023-3138)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
apache-tomcat-8.5.88-1.ph3.noarch.rpm | size : 8.2M , sha256 : 2e81708e31b627d62248d66f2a59c2ba1b436cdd8221db89e0c608e5e5de8a90 , build time : Sat, 17 Jun 2023 02:22:37 UTC
  
apache-tomcat-webapps-8.5.88-1.ph3.noarch.rpm | size : 208K , sha256 : 70ba6ca3955d1dd735c67a4c4e660fc2b3a00a6646e252acb182ea5496dc81ca , build time : Sat, 17 Jun 2023 02:22:37 UTC
  
falco-0.31.1-1.0419283003.ph3.x86_64.rpm | size : 8.2M , sha256 : 845e11af2a6ddd7d788bcc4041ed5214fba43bef97dda3f6664b73b757250466 , build time : Sat, 17 Jun 2023 02:24:46 UTC
  
libX11-1.8.5-1.ph3.x86_64.rpm | size : 952K , sha256 : 5632d077633687bccf2132cf4074cc1c6ea80eefc1b15cf370ac8eba152d04d2 , build time : Sat, 17 Jun 2023 02:23:39 UTC
  
libX11-devel-1.8.5-1.ph3.x86_64.rpm | size : 2.6M , sha256 : 4e6d7f4a081662535d3037f126fce12bda475088b3f73a9ac078d979ca990849 , build time : Sat, 17 Jun 2023 02:23:39 UTC
