



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2019-0221
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2019-04-01
  
Affected Release: 1.0

## Details
  
Updates of ['python-requests', 'linux', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
python-requests - ['[CVE-2018-18074](https://nvd.nist.gov/vuln/detail/CVE-2018-18074)']

### Important
  
linux - ['[CVE-2019-6974](https://nvd.nist.gov/vuln/detail/CVE-2019-6974)', 
'[CVE-2019-7221](https://nvd.nist.gov/vuln/detail/CVE-2019-7221)', 
'[CVE-2019-12818](https://nvd.nist.gov/vuln/detail/CVE-2019-12818)', 
'[CVE-2019-15916](https://nvd.nist.gov/vuln/detail/CVE-2019-15916)']
  
linux-esx - ['[CVE-2019-6974](https://nvd.nist.gov/vuln/detail/CVE-2019-6974)', 
'[CVE-2019-7221](https://nvd.nist.gov/vuln/detail/CVE-2019-7221)', 
'[CVE-2019-12818](https://nvd.nist.gov/vuln/detail/CVE-2019-12818)', 
'[CVE-2019-15916](https://nvd.nist.gov/vuln/detail/CVE-2019-15916)']

### Moderate
  
linux - ['[CVE-2019-12819](https://nvd.nist.gov/vuln/detail/CVE-2019-12819)', 
'[CVE-2019-9213](https://nvd.nist.gov/vuln/detail/CVE-2019-9213)']
  
linux-esx - ['[CVE-2019-12819](https://nvd.nist.gov/vuln/detail/CVE-2019-12819)', 
'[CVE-2019-9213](https://nvd.nist.gov/vuln/detail/CVE-2019-9213)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
python-requests-2.13.0-2.ph1.noarch.rpm | size : 972K , sha256 : 
8de807af6bc277ffa12c8d5edd3ebfb682e37e55948783106591afe550db5eff , build time : Mon, 01 Apr 2019 07:01:36 UTC
  
linux-dev-4.4.177-1.ph1.x86_64.rpm | size : 10M , sha256 : 
504d98850fcac233a4a770c8a64ca697428c9ee1ce14f4af2980fa0faed03543 , build time : Mon, 01 Apr 2019 07:15:53 UTC
  
linux-oprofile-4.4.177-1.ph1.x86_64.rpm | size : 48K , sha256 : 
73a61f5b1a8793036cc5feb29de7f3cc70205b63ef7a076f0c573d6073505d6b , build time : Mon, 01 Apr 2019 07:15:53 UTC
  
linux-sound-4.4.177-1.ph1.x86_64.rpm | size : 260K , sha256 : 
dee057ff2767b434bc218c87d96639f4b17a6608844e0f54a034ec6307383319 , build time : Mon, 01 Apr 2019 07:15:53 UTC
  
linux-esx-devel-4.4.177-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
b4fff09721b059e81a5d230b865a4252740e833fa772d712c38eb68c4b7ae7df , build time : Mon, 01 Apr 2019 07:12:42 UTC
  
linux-api-headers-4.4.177-1.ph1.noarch.rpm | size : 1.1M , sha256 : 
57c6992920d017e791b09f0c5a8bcf64d8b1ab918689026319b691d539934ab4 , build time : Mon, 01 Apr 2019 06:59:19 UTC
  
linux-esx-debuginfo-4.4.177-1.ph1.x86_64.rpm | size : 191M , sha256 : 
b3b406e4301e4f0030ec8f0702076c035955dff843d74d5533bf50475fa40e48 , build time : Mon, 01 Apr 2019 07:12:42 UTC
  
linux-drivers-gpu-4.4.177-1.ph1.x86_64.rpm | size : 1.5M , sha256 : 
19eb6b2cce89b3e33c91fb0965d94b47449071f34417d4ce6e636b8ef58924ab , build time : Mon, 01 Apr 2019 07:15:53 UTC
  
linux-4.4.177-1.ph1.x86_64.rpm | size : 19M , sha256 : dbf589f9ad491af7b908b37e37585ef16f9bec165a4a097e16b32ed3a4016e9d 
, build time : Mon, 01 Apr 2019 07:15:53 UTC
  
linux-debuginfo-4.4.177-1.ph1.x86_64.rpm | size : 426M , sha256 : 
fb7f7fe7b618dc55ae255dd70c9a793606b36d32a27f247e4d27b2605fff8efd , build time : Mon, 01 Apr 2019 07:15:53 UTC
  
linux-esx-docs-4.4.177-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
247d943ce38b1e6679365457f0132a656fad8cf728574bbac05181488b09e75b , build time : Mon, 01 Apr 2019 07:12:42 UTC
  
linux-tools-4.4.177-1.ph1.x86_64.rpm | size : 828K , sha256 : 
a4876a1c2fdbd89a6d47e1778a4aadc965c89d207e7a78a8a58149e913a2c5b1 , build time : Mon, 01 Apr 2019 07:15:53 UTC
  
linux-docs-4.4.177-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
ca14d9fac0cd27f29d971cfb2221316d69b34c160f05acac3d484b379f955f9a , build time : Mon, 01 Apr 2019 07:15:53 UTC
  
linux-esx-4.4.177-1.ph1.x86_64.rpm | size : 7.7M , sha256 : 
6591060f742e3b4c3dfc37f6ed86402aa7d4ae72d0d508b56358ed03cf4d76bc , build time : Mon, 01 Apr 2019 07:12:42 UTC
  
linux-dev-4.4.177-1.ph1.x86_64.rpm | size : 10M , sha256 : 
504d98850fcac233a4a770c8a64ca697428c9ee1ce14f4af2980fa0faed03543 , build time : Mon, 01 Apr 2019 07:15:53 UTC
  
linux-oprofile-4.4.177-1.ph1.x86_64.rpm | size : 48K , sha256 : 
73a61f5b1a8793036cc5feb29de7f3cc70205b63ef7a076f0c573d6073505d6b , build time : Mon, 01 Apr 2019 07:15:53 UTC
  
linux-sound-4.4.177-1.ph1.x86_64.rpm | size : 260K , sha256 : 
dee057ff2767b434bc218c87d96639f4b17a6608844e0f54a034ec6307383319 , build time : Mon, 01 Apr 2019 07:15:53 UTC
  
linux-esx-devel-4.4.177-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
b4fff09721b059e81a5d230b865a4252740e833fa772d712c38eb68c4b7ae7df , build time : Mon, 01 Apr 2019 07:12:42 UTC
  
linux-api-headers-4.4.177-1.ph1.noarch.rpm | size : 1.1M , sha256 : 
57c6992920d017e791b09f0c5a8bcf64d8b1ab918689026319b691d539934ab4 , build time : Mon, 01 Apr 2019 06:59:19 UTC
  
linux-esx-debuginfo-4.4.177-1.ph1.x86_64.rpm | size : 191M , sha256 : 
b3b406e4301e4f0030ec8f0702076c035955dff843d74d5533bf50475fa40e48 , build time : Mon, 01 Apr 2019 07:12:42 UTC
  
linux-drivers-gpu-4.4.177-1.ph1.x86_64.rpm | size : 1.5M , sha256 : 
19eb6b2cce89b3e33c91fb0965d94b47449071f34417d4ce6e636b8ef58924ab , build time : Mon, 01 Apr 2019 07:15:53 UTC
  
linux-4.4.177-1.ph1.x86_64.rpm | size : 19M , sha256 : dbf589f9ad491af7b908b37e37585ef16f9bec165a4a097e16b32ed3a4016e9d 
, build time : Mon, 01 Apr 2019 07:15:53 UTC
  
linux-debuginfo-4.4.177-1.ph1.x86_64.rpm | size : 426M , sha256 : 
fb7f7fe7b618dc55ae255dd70c9a793606b36d32a27f247e4d27b2605fff8efd , build time : Mon, 01 Apr 2019 07:15:53 UTC
  
linux-esx-docs-4.4.177-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
247d943ce38b1e6679365457f0132a656fad8cf728574bbac05181488b09e75b , build time : Mon, 01 Apr 2019 07:12:42 UTC
  
linux-tools-4.4.177-1.ph1.x86_64.rpm | size : 828K , sha256 : 
a4876a1c2fdbd89a6d47e1778a4aadc965c89d207e7a78a8a58149e913a2c5b1 , build time : Mon, 01 Apr 2019 07:15:53 UTC
  
linux-docs-4.4.177-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
ca14d9fac0cd27f29d971cfb2221316d69b34c160f05acac3d484b379f955f9a , build time : Mon, 01 Apr 2019 07:15:53 UTC
  
linux-esx-4.4.177-1.ph1.x86_64.rpm | size : 7.7M , sha256 : 
6591060f742e3b4c3dfc37f6ed86402aa7d4ae72d0d508b56358ed03cf4d76bc , build time : Mon, 01 Apr 2019 07:12:42 UTC
  
linux-esx-docs-4.4.177-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
247d943ce38b1e6679365457f0132a656fad8cf728574bbac05181488b09e75b , build time : Mon, 01 Apr 2019 07:12:42 UTC
  
linux-esx-4.4.177-1.ph1.x86_64.rpm | size : 7.7M , sha256 : 
6591060f742e3b4c3dfc37f6ed86402aa7d4ae72d0d508b56358ed03cf4d76bc , build time : Mon, 01 Apr 2019 07:12:42 UTC
  
linux-esx-debuginfo-4.4.177-1.ph1.x86_64.rpm | size : 191M , sha256 : 
b3b406e4301e4f0030ec8f0702076c035955dff843d74d5533bf50475fa40e48 , build time : Mon, 01 Apr 2019 07:12:42 UTC
  
linux-esx-devel-4.4.177-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
b4fff09721b059e81a5d230b865a4252740e833fa772d712c38eb68c4b7ae7df , build time : Mon, 01 Apr 2019 07:12:42 UTC
  
linux-esx-docs-4.4.177-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
247d943ce38b1e6679365457f0132a656fad8cf728574bbac05181488b09e75b , build time : Mon, 01 Apr 2019 07:12:42 UTC
  
linux-esx-4.4.177-1.ph1.x86_64.rpm | size : 7.7M , sha256 : 
6591060f742e3b4c3dfc37f6ed86402aa7d4ae72d0d508b56358ed03cf4d76bc , build time : Mon, 01 Apr 2019 07:12:42 UTC
  
linux-esx-debuginfo-4.4.177-1.ph1.x86_64.rpm | size : 191M , sha256 : 
b3b406e4301e4f0030ec8f0702076c035955dff843d74d5533bf50475fa40e48 , build time : Mon, 01 Apr 2019 07:12:42 UTC
  
linux-esx-devel-4.4.177-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
b4fff09721b059e81a5d230b865a4252740e833fa772d712c38eb68c4b7ae7df , build time : Mon, 01 Apr 2019 07:12:42 UTC
