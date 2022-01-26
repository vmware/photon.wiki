



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2017-0052
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2017-06-30
  
Affected Release: 1.0

## Details
  
Updates of ['linux', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
linux - ['[CVE-2017-1000364](https://nvd.nist.gov/vuln/detail/CVE-2017-1000364)']
  
linux-esx - ['[CVE-2017-1000364](https://nvd.nist.gov/vuln/detail/CVE-2017-1000364)']

### Important
  
linux - ['[CVE-2017-1000379](https://nvd.nist.gov/vuln/detail/CVE-2017-1000379)', 
'[CVE-2017-1000370](https://nvd.nist.gov/vuln/detail/CVE-2017-1000370)', 
'[CVE-2017-1000371](https://nvd.nist.gov/vuln/detail/CVE-2017-1000371)', 
'[CVE-2017-1000365](https://nvd.nist.gov/vuln/detail/CVE-2017-1000365)']
  
linux-esx - ['[CVE-2017-1000379](https://nvd.nist.gov/vuln/detail/CVE-2017-1000379)', 
'[CVE-2017-1000370](https://nvd.nist.gov/vuln/detail/CVE-2017-1000370)', 
'[CVE-2017-1000371](https://nvd.nist.gov/vuln/detail/CVE-2017-1000371)', 
'[CVE-2017-1000365](https://nvd.nist.gov/vuln/detail/CVE-2017-1000365)']

### Moderate
  
linux - ['[CVE-2017-1000380](https://nvd.nist.gov/vuln/detail/CVE-2017-1000380)', 
'[CVE-2017-15274](https://nvd.nist.gov/vuln/detail/CVE-2017-15274)', 
'[CVE-2017-9605](https://nvd.nist.gov/vuln/detail/CVE-2017-9605)']
  
linux-esx - ['[CVE-2017-1000380](https://nvd.nist.gov/vuln/detail/CVE-2017-1000380)', 
'[CVE-2017-15274](https://nvd.nist.gov/vuln/detail/CVE-2017-15274)', 
'[CVE-2017-9605](https://nvd.nist.gov/vuln/detail/CVE-2017-9605)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-docs-4.4.74-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
dbdd0e3f2765b35892ba2bb673844a3f2706331bac3bd736a8e3615b5fbfa316 , build time : Thu, 29 Jun 2017 20:46:31 UTC
  
linux-oprofile-4.4.74-1.ph1.x86_64.rpm | size : 32K , sha256 : 
9e342ac10ce68ef6dd982355e7c0a66c170b7af762cba7789e617f06024c7a11 , build time : Thu, 29 Jun 2017 20:46:31 UTC
  
linux-esx-4.4.74-1.ph1.x86_64.rpm | size : 7.1M , sha256 : 
bdefd4440a888822c27c98e7539bc0e30de0384cace1ebe40effe6fd6f2afdd2 , build time : Thu, 29 Jun 2017 20:41:41 UTC
  
linux-debuginfo-4.4.74-1.ph1.x86_64.rpm | size : 345M , sha256 : 
bbac07c056e8cecb27f5ec4d06ee2ff68bedef5a9da9a9ddc2c38db913d94dd2 , build time : Thu, 29 Jun 2017 20:46:31 UTC
  
linux-esx-devel-4.4.74-1.ph1.x86_64.rpm | size : 9.7M , sha256 : 
8653d520a72e2b9eb37110d07077d03f72e65604af3f8abd586655849d06ffe0 , build time : Thu, 29 Jun 2017 20:41:41 UTC
  
linux-esx-docs-4.4.74-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
6a472b803799b4ecb5d1fb9be6a71ca0d1415850bfa22ae7f6f689f8b5133e4a , build time : Thu, 29 Jun 2017 20:41:41 UTC
  
linux-drivers-gpu-4.4.74-1.ph1.x86_64.rpm | size : 1.4M , sha256 : 
90716f6bda0fcdc68dce1728c5ae77d953b9d0478b354b957ed6904d806e8ea3 , build time : Thu, 29 Jun 2017 20:46:31 UTC
  
linux-4.4.74-1.ph1.x86_64.rpm | size : 18M , sha256 : 3e2f51001816b3c8833189dd522e0c1421fa892e2c290a6686916156aecff2d4 ,
 build time : Thu, 29 Jun 2017 20:46:31 UTC
  
linux-tools-4.4.74-1.ph1.x86_64.rpm | size : 732K , sha256 : 
0c8c973875da9190ecdeb0e884d3d1e78f891c80d72223c50a24544c63483de7 , build time : Thu, 29 Jun 2017 20:46:31 UTC
  
linux-api-headers-4.4.74-1.ph1.noarch.rpm | size : 1.1M , sha256 : 
38856fc91c55bb4f535fe9c491d53a1020958daea8d681ebd735a9689c889e6f , build time : Thu, 29 Jun 2017 20:09:28 UTC
  
linux-esx-debuginfo-4.4.74-1.ph1.x86_64.rpm | size : 155M , sha256 : 
5de47d3c9423660b8e964e2fba1ea272ea98eb99e3431d5bfa32ad77d8006cb0 , build time : Thu, 29 Jun 2017 20:41:41 UTC
  
linux-dev-4.4.74-1.ph1.x86_64.rpm | size : 9.9M , sha256 : 
fa229bce5920eda7e7fe2fc4b8813a4df05ad04d730d38844771703879ccadbc , build time : Thu, 29 Jun 2017 20:46:31 UTC
  
linux-sound-4.4.74-1.ph1.x86_64.rpm | size : 228K , sha256 : 
2b448f84b298b65b41c128ad258d5483ce91f831432d8def48f493fa1a5e725f , build time : Thu, 29 Jun 2017 20:46:31 UTC
  
linux-docs-4.4.74-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
dbdd0e3f2765b35892ba2bb673844a3f2706331bac3bd736a8e3615b5fbfa316 , build time : Thu, 29 Jun 2017 20:46:31 UTC
  
linux-oprofile-4.4.74-1.ph1.x86_64.rpm | size : 32K , sha256 : 
9e342ac10ce68ef6dd982355e7c0a66c170b7af762cba7789e617f06024c7a11 , build time : Thu, 29 Jun 2017 20:46:31 UTC
  
linux-esx-4.4.74-1.ph1.x86_64.rpm | size : 7.1M , sha256 : 
bdefd4440a888822c27c98e7539bc0e30de0384cace1ebe40effe6fd6f2afdd2 , build time : Thu, 29 Jun 2017 20:41:41 UTC
  
linux-debuginfo-4.4.74-1.ph1.x86_64.rpm | size : 345M , sha256 : 
bbac07c056e8cecb27f5ec4d06ee2ff68bedef5a9da9a9ddc2c38db913d94dd2 , build time : Thu, 29 Jun 2017 20:46:31 UTC
  
linux-esx-devel-4.4.74-1.ph1.x86_64.rpm | size : 9.7M , sha256 : 
8653d520a72e2b9eb37110d07077d03f72e65604af3f8abd586655849d06ffe0 , build time : Thu, 29 Jun 2017 20:41:41 UTC
  
linux-esx-docs-4.4.74-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
6a472b803799b4ecb5d1fb9be6a71ca0d1415850bfa22ae7f6f689f8b5133e4a , build time : Thu, 29 Jun 2017 20:41:41 UTC
  
linux-drivers-gpu-4.4.74-1.ph1.x86_64.rpm | size : 1.4M , sha256 : 
90716f6bda0fcdc68dce1728c5ae77d953b9d0478b354b957ed6904d806e8ea3 , build time : Thu, 29 Jun 2017 20:46:31 UTC
  
linux-4.4.74-1.ph1.x86_64.rpm | size : 18M , sha256 : 3e2f51001816b3c8833189dd522e0c1421fa892e2c290a6686916156aecff2d4 ,
 build time : Thu, 29 Jun 2017 20:46:31 UTC
  
linux-tools-4.4.74-1.ph1.x86_64.rpm | size : 732K , sha256 : 
0c8c973875da9190ecdeb0e884d3d1e78f891c80d72223c50a24544c63483de7 , build time : Thu, 29 Jun 2017 20:46:31 UTC
  
linux-api-headers-4.4.74-1.ph1.noarch.rpm | size : 1.1M , sha256 : 
38856fc91c55bb4f535fe9c491d53a1020958daea8d681ebd735a9689c889e6f , build time : Thu, 29 Jun 2017 20:09:28 UTC
  
linux-esx-debuginfo-4.4.74-1.ph1.x86_64.rpm | size : 155M , sha256 : 
5de47d3c9423660b8e964e2fba1ea272ea98eb99e3431d5bfa32ad77d8006cb0 , build time : Thu, 29 Jun 2017 20:41:41 UTC
  
linux-dev-4.4.74-1.ph1.x86_64.rpm | size : 9.9M , sha256 : 
fa229bce5920eda7e7fe2fc4b8813a4df05ad04d730d38844771703879ccadbc , build time : Thu, 29 Jun 2017 20:46:31 UTC
  
linux-sound-4.4.74-1.ph1.x86_64.rpm | size : 228K , sha256 : 
2b448f84b298b65b41c128ad258d5483ce91f831432d8def48f493fa1a5e725f , build time : Thu, 29 Jun 2017 20:46:31 UTC
  
linux-docs-4.4.74-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
dbdd0e3f2765b35892ba2bb673844a3f2706331bac3bd736a8e3615b5fbfa316 , build time : Thu, 29 Jun 2017 20:46:31 UTC
  
linux-oprofile-4.4.74-1.ph1.x86_64.rpm | size : 32K , sha256 : 
9e342ac10ce68ef6dd982355e7c0a66c170b7af762cba7789e617f06024c7a11 , build time : Thu, 29 Jun 2017 20:46:31 UTC
  
linux-esx-4.4.74-1.ph1.x86_64.rpm | size : 7.1M , sha256 : 
bdefd4440a888822c27c98e7539bc0e30de0384cace1ebe40effe6fd6f2afdd2 , build time : Thu, 29 Jun 2017 20:41:41 UTC
  
linux-debuginfo-4.4.74-1.ph1.x86_64.rpm | size : 345M , sha256 : 
bbac07c056e8cecb27f5ec4d06ee2ff68bedef5a9da9a9ddc2c38db913d94dd2 , build time : Thu, 29 Jun 2017 20:46:31 UTC
  
linux-esx-devel-4.4.74-1.ph1.x86_64.rpm | size : 9.7M , sha256 : 
8653d520a72e2b9eb37110d07077d03f72e65604af3f8abd586655849d06ffe0 , build time : Thu, 29 Jun 2017 20:41:41 UTC
  
linux-esx-docs-4.4.74-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
6a472b803799b4ecb5d1fb9be6a71ca0d1415850bfa22ae7f6f689f8b5133e4a , build time : Thu, 29 Jun 2017 20:41:41 UTC
  
linux-drivers-gpu-4.4.74-1.ph1.x86_64.rpm | size : 1.4M , sha256 : 
90716f6bda0fcdc68dce1728c5ae77d953b9d0478b354b957ed6904d806e8ea3 , build time : Thu, 29 Jun 2017 20:46:31 UTC
  
linux-4.4.74-1.ph1.x86_64.rpm | size : 18M , sha256 : 3e2f51001816b3c8833189dd522e0c1421fa892e2c290a6686916156aecff2d4 ,
 build time : Thu, 29 Jun 2017 20:46:31 UTC
  
linux-tools-4.4.74-1.ph1.x86_64.rpm | size : 732K , sha256 : 
0c8c973875da9190ecdeb0e884d3d1e78f891c80d72223c50a24544c63483de7 , build time : Thu, 29 Jun 2017 20:46:31 UTC
  
linux-api-headers-4.4.74-1.ph1.noarch.rpm | size : 1.1M , sha256 : 
38856fc91c55bb4f535fe9c491d53a1020958daea8d681ebd735a9689c889e6f , build time : Thu, 29 Jun 2017 20:09:28 UTC
  
linux-esx-debuginfo-4.4.74-1.ph1.x86_64.rpm | size : 155M , sha256 : 
5de47d3c9423660b8e964e2fba1ea272ea98eb99e3431d5bfa32ad77d8006cb0 , build time : Thu, 29 Jun 2017 20:41:41 UTC
  
linux-dev-4.4.74-1.ph1.x86_64.rpm | size : 9.9M , sha256 : 
fa229bce5920eda7e7fe2fc4b8813a4df05ad04d730d38844771703879ccadbc , build time : Thu, 29 Jun 2017 20:46:31 UTC
  
linux-sound-4.4.74-1.ph1.x86_64.rpm | size : 228K , sha256 : 
2b448f84b298b65b41c128ad258d5483ce91f831432d8def48f493fa1a5e725f , build time : Thu, 29 Jun 2017 20:46:31 UTC
  
linux-esx-4.4.74-1.ph1.x86_64.rpm | size : 7.1M , sha256 : 
bdefd4440a888822c27c98e7539bc0e30de0384cace1ebe40effe6fd6f2afdd2 , build time : Thu, 29 Jun 2017 20:41:41 UTC
  
linux-esx-devel-4.4.74-1.ph1.x86_64.rpm | size : 9.7M , sha256 : 
8653d520a72e2b9eb37110d07077d03f72e65604af3f8abd586655849d06ffe0 , build time : Thu, 29 Jun 2017 20:41:41 UTC
  
linux-esx-docs-4.4.74-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
6a472b803799b4ecb5d1fb9be6a71ca0d1415850bfa22ae7f6f689f8b5133e4a , build time : Thu, 29 Jun 2017 20:41:41 UTC
  
linux-esx-debuginfo-4.4.74-1.ph1.x86_64.rpm | size : 155M , sha256 : 
5de47d3c9423660b8e964e2fba1ea272ea98eb99e3431d5bfa32ad77d8006cb0 , build time : Thu, 29 Jun 2017 20:41:41 UTC
  
linux-esx-4.4.74-1.ph1.x86_64.rpm | size : 7.1M , sha256 : 
bdefd4440a888822c27c98e7539bc0e30de0384cace1ebe40effe6fd6f2afdd2 , build time : Thu, 29 Jun 2017 20:41:41 UTC
  
linux-esx-devel-4.4.74-1.ph1.x86_64.rpm | size : 9.7M , sha256 : 
8653d520a72e2b9eb37110d07077d03f72e65604af3f8abd586655849d06ffe0 , build time : Thu, 29 Jun 2017 20:41:41 UTC
  
linux-esx-docs-4.4.74-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
6a472b803799b4ecb5d1fb9be6a71ca0d1415850bfa22ae7f6f689f8b5133e4a , build time : Thu, 29 Jun 2017 20:41:41 UTC
  
linux-esx-debuginfo-4.4.74-1.ph1.x86_64.rpm | size : 155M , sha256 : 
5de47d3c9423660b8e964e2fba1ea272ea98eb99e3431d5bfa32ad77d8006cb0 , build time : Thu, 29 Jun 2017 20:41:41 UTC
  
linux-esx-4.4.74-1.ph1.x86_64.rpm | size : 7.1M , sha256 : 
bdefd4440a888822c27c98e7539bc0e30de0384cace1ebe40effe6fd6f2afdd2 , build time : Thu, 29 Jun 2017 20:41:41 UTC
  
linux-esx-devel-4.4.74-1.ph1.x86_64.rpm | size : 9.7M , sha256 : 
8653d520a72e2b9eb37110d07077d03f72e65604af3f8abd586655849d06ffe0 , build time : Thu, 29 Jun 2017 20:41:41 UTC
  
linux-esx-docs-4.4.74-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
6a472b803799b4ecb5d1fb9be6a71ca0d1415850bfa22ae7f6f689f8b5133e4a , build time : Thu, 29 Jun 2017 20:41:41 UTC
  
linux-esx-debuginfo-4.4.74-1.ph1.x86_64.rpm | size : 155M , sha256 : 
5de47d3c9423660b8e964e2fba1ea272ea98eb99e3431d5bfa32ad77d8006cb0 , build time : Thu, 29 Jun 2017 20:41:41 UTC
