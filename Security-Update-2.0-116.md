



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2018-0116
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate', 'Low']
  
Issue date      : 2018-12-17
  
Affected Release: 2.0

## Details
  
Updates of ['apache-tomcat', 'elasticsearch', 'linux', 'gettext'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
gettext - ['[CVE-2018-18751](https://nvd.nist.gov/vuln/detail/CVE-2018-18751)']

### Important
  
apache-tomcat - ['[CVE-2018-1336](https://nvd.nist.gov/vuln/detail/CVE-2018-1336)', 
'[CVE-2018-8034](https://nvd.nist.gov/vuln/detail/CVE-2018-8034)']
  
elasticsearch - ['[CVE-2018-3831](https://nvd.nist.gov/vuln/detail/CVE-2018-3831)']
  
linux - ['[CVE-2018-7480](https://nvd.nist.gov/vuln/detail/CVE-2018-7480)', 
'[CVE-2018-14634](https://nvd.nist.gov/vuln/detail/CVE-2018-14634)', 
'[CVE-2018-7566](https://nvd.nist.gov/vuln/detail/CVE-2018-7566)']

### Moderate
  
apache-tomcat - ['[CVE-2018-8037](https://nvd.nist.gov/vuln/detail/CVE-2018-8037)']
  
linux - ['[CVE-2018-1068](https://nvd.nist.gov/vuln/detail/CVE-2018-1068)', 
'[CVE-2017-18344](https://nvd.nist.gov/vuln/detail/CVE-2017-18344)', 
'[CVE-2018-1065](https://nvd.nist.gov/vuln/detail/CVE-2018-1065)', 
'[CVE-2017-18193](https://nvd.nist.gov/vuln/detail/CVE-2017-18193)', 
'[CVE-2017-18360](https://nvd.nist.gov/vuln/detail/CVE-2017-18360)', 
'[CVE-2015-5327](https://nvd.nist.gov/vuln/detail/CVE-2015-5327)', 
'[CVE-2018-7191](https://nvd.nist.gov/vuln/detail/CVE-2018-7191)', 
'[CVE-2018-7995](https://nvd.nist.gov/vuln/detail/CVE-2018-7995)', 
'[CVE-2016-9604](https://nvd.nist.gov/vuln/detail/CVE-2016-9604)', 
'[CVE-2018-5750](https://nvd.nist.gov/vuln/detail/CVE-2018-5750)']

### Low
  
linux - ['[CVE-2018-18386](https://nvd.nist.gov/vuln/detail/CVE-2018-18386)', 
'[CVE-2017-17807](https://nvd.nist.gov/vuln/detail/CVE-2017-17807)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
apache-tomcat-8.5.35-1.ph2.noarch.rpm | size : 7.4M , sha256 : 
5734a869c1ceb38afdcf8ac7f5642b29e20379b0f3fe0d29c6df8eea459fab9c , build time : Sat, 22 Dec 2018 14:34:20 UTC
  
apache-tomcat-8.5.35-1.ph2.noarch.rpm | size : 7.4M , sha256 : 
5734a869c1ceb38afdcf8ac7f5642b29e20379b0f3fe0d29c6df8eea459fab9c , build time : Sat, 22 Dec 2018 14:34:20 UTC
  
elasticsearch-6.4.1-1.ph2.x86_64.rpm | size : 33M , sha256 : 
594cb9864f460cc39c557628d223ace33794d808e3f6be72e87bf4d299852d30 , build time : Sat, 22 Dec 2018 14:54:07 UTC
  
linux-4.9.140-2.ph2.x86_64.rpm | size : 20M , sha256 : 30d03773070442c9d9cafa0e149556737aeb511568cdcc196219959b078a1f4b 
, build time : Sat, 22 Dec 2018 18:55:12 UTC
  
linux-docs-4.9.140-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
ee0d8a70b42d2834da62adcf755c9e9acb8ff4be7bf6b7c001e2888b6742f2b0 , build time : Sat, 22 Dec 2018 15:04:02 UTC
  
linux-devel-4.9.140-2.ph2.x86_64.rpm | size : 11M , sha256 : 
855cc00e0616c269ba54c8e3fdbf9c9bfd9f4148fff0038753b6886d7f828911 , build time : Sat, 22 Dec 2018 15:04:02 UTC
  
linux-drivers-gpu-4.9.140-2.ph2.x86_64.rpm | size : 1.5M , sha256 : 
038d04a5256a04c9367e67e553f0e07e7eb865ae630d681c49d15f695821a904 , build time : Sat, 22 Dec 2018 15:04:02 UTC
  
linux-sound-4.9.140-2.ph2.x86_64.rpm | size : 268K , sha256 : 
8728f88727423487332a5301a31b92a8139c00392e92dd5ce7b0ac6be71a403a , build time : Sat, 22 Dec 2018 15:04:02 UTC
  
linux-oprofile-4.9.140-2.ph2.x86_64.rpm | size : 48K , sha256 : 
d67f99cfba5723dd05029fcdf7d50b87dd810b3e71d2ea001452b0bc69c4dd4f , build time : Sat, 22 Dec 2018 15:04:02 UTC
  
linux-tools-4.9.140-2.ph2.x86_64.rpm | size : 8.2M , sha256 : 
7b8266497732969d6c0914d2fb36a96983c0c205a699603fdf6621dd94b542a3 , build time : Sat, 22 Dec 2018 15:04:02 UTC
  
linux-4.9.140-2.ph2.x86_64.rpm | size : 20M , sha256 : 30d03773070442c9d9cafa0e149556737aeb511568cdcc196219959b078a1f4b 
, build time : Sat, 22 Dec 2018 18:55:12 UTC
  
linux-docs-4.9.140-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
ee0d8a70b42d2834da62adcf755c9e9acb8ff4be7bf6b7c001e2888b6742f2b0 , build time : Sat, 22 Dec 2018 15:04:02 UTC
  
linux-devel-4.9.140-2.ph2.x86_64.rpm | size : 11M , sha256 : 
855cc00e0616c269ba54c8e3fdbf9c9bfd9f4148fff0038753b6886d7f828911 , build time : Sat, 22 Dec 2018 15:04:02 UTC
  
linux-drivers-gpu-4.9.140-2.ph2.x86_64.rpm | size : 1.5M , sha256 : 
038d04a5256a04c9367e67e553f0e07e7eb865ae630d681c49d15f695821a904 , build time : Sat, 22 Dec 2018 15:04:02 UTC
  
linux-sound-4.9.140-2.ph2.x86_64.rpm | size : 268K , sha256 : 
8728f88727423487332a5301a31b92a8139c00392e92dd5ce7b0ac6be71a403a , build time : Sat, 22 Dec 2018 15:04:02 UTC
  
linux-oprofile-4.9.140-2.ph2.x86_64.rpm | size : 48K , sha256 : 
d67f99cfba5723dd05029fcdf7d50b87dd810b3e71d2ea001452b0bc69c4dd4f , build time : Sat, 22 Dec 2018 15:04:02 UTC
  
linux-tools-4.9.140-2.ph2.x86_64.rpm | size : 8.2M , sha256 : 
7b8266497732969d6c0914d2fb36a96983c0c205a699603fdf6621dd94b542a3 , build time : Sat, 22 Dec 2018 15:04:02 UTC
  
linux-4.9.140-2.ph2.x86_64.rpm | size : 20M , sha256 : 30d03773070442c9d9cafa0e149556737aeb511568cdcc196219959b078a1f4b 
, build time : Sat, 22 Dec 2018 18:55:12 UTC
  
linux-docs-4.9.140-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
ee0d8a70b42d2834da62adcf755c9e9acb8ff4be7bf6b7c001e2888b6742f2b0 , build time : Sat, 22 Dec 2018 15:04:02 UTC
  
linux-devel-4.9.140-2.ph2.x86_64.rpm | size : 11M , sha256 : 
855cc00e0616c269ba54c8e3fdbf9c9bfd9f4148fff0038753b6886d7f828911 , build time : Sat, 22 Dec 2018 15:04:02 UTC
  
linux-drivers-gpu-4.9.140-2.ph2.x86_64.rpm | size : 1.5M , sha256 : 
038d04a5256a04c9367e67e553f0e07e7eb865ae630d681c49d15f695821a904 , build time : Sat, 22 Dec 2018 15:04:02 UTC
  
linux-sound-4.9.140-2.ph2.x86_64.rpm | size : 268K , sha256 : 
8728f88727423487332a5301a31b92a8139c00392e92dd5ce7b0ac6be71a403a , build time : Sat, 22 Dec 2018 15:04:02 UTC
  
linux-oprofile-4.9.140-2.ph2.x86_64.rpm | size : 48K , sha256 : 
d67f99cfba5723dd05029fcdf7d50b87dd810b3e71d2ea001452b0bc69c4dd4f , build time : Sat, 22 Dec 2018 15:04:02 UTC
  
linux-tools-4.9.140-2.ph2.x86_64.rpm | size : 8.2M , sha256 : 
7b8266497732969d6c0914d2fb36a96983c0c205a699603fdf6621dd94b542a3 , build time : Sat, 22 Dec 2018 15:04:02 UTC
  
gettext-0.19.8.1-1.ph2.x86_64.rpm | size : 3.8M , sha256 : 
dfb217edf84fb24f474f732a05cd1e8de6e96c2443b6495d516e7593656e177b , build time : Sat, 22 Dec 2018 14:23:38 UTC
