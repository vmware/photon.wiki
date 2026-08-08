



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-5.0-91-0032
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate', 'Low']
  
Issue date      : 2023-06-20
  
Affected Release: 5.0-91

## Details
  
Updates of ['linux-esx', 'linux', 'sysstat', 'openjdk11'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
linux - ['[CVE-2023-38428](https://nvd.nist.gov/vuln/detail/CVE-2023-38428)', '[CVE-2023-38429](https://nvd.nist.gov/vuln/detail/CVE-2023-38429)', '[CVE-2023-38426](https://nvd.nist.gov/vuln/detail/CVE-2023-38426)']

### Important
  
linux-esx - ['[CVE-2024-0775](https://nvd.nist.gov/vuln/detail/CVE-2024-0775)']
  
linux - ['[CVE-2024-0775](https://nvd.nist.gov/vuln/detail/CVE-2024-0775)']
  
sysstat - ['[CVE-2023-33204](https://nvd.nist.gov/vuln/detail/CVE-2023-33204)', '[CVE-2022-39377](https://nvd.nist.gov/vuln/detail/CVE-2022-39377)']
  
openjdk11 - ['[CVE-2020-14153](https://nvd.nist.gov/vuln/detail/CVE-2020-14153)', '[CVE-2018-11813](https://nvd.nist.gov/vuln/detail/CVE-2018-11813)', '[CVE-2020-14152](https://nvd.nist.gov/vuln/detail/CVE-2020-14152)', '[CVE-2023-21930](https://nvd.nist.gov/vuln/detail/CVE-2023-21930)']

### Moderate
  
linux-esx - ['[CVE-2023-34256](https://nvd.nist.gov/vuln/detail/CVE-2023-34256)']
  
linux - ['[CVE-2023-34256](https://nvd.nist.gov/vuln/detail/CVE-2023-34256)']
  
openjdk11 - ['[CVE-2023-21835](https://nvd.nist.gov/vuln/detail/CVE-2023-21835)', '[CVE-2023-21939](https://nvd.nist.gov/vuln/detail/CVE-2023-21939)', '[CVE-2023-21954](https://nvd.nist.gov/vuln/detail/CVE-2023-21954)', '[CVE-2023-21967](https://nvd.nist.gov/vuln/detail/CVE-2023-21967)']

### Low
  
openjdk11 - ['[CVE-2023-21938](https://nvd.nist.gov/vuln/detail/CVE-2023-21938)', '[CVE-2023-21843](https://nvd.nist.gov/vuln/detail/CVE-2023-21843)', '[CVE-2023-21937](https://nvd.nist.gov/vuln/detail/CVE-2023-21937)', '[CVE-2023-21968](https://nvd.nist.gov/vuln/detail/CVE-2023-21968)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-esx', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-esx-6.1.32-1.ph5.x86_64.rpm | size : 17M , sha256 : a5c23d94ac3c032ee2f2dddbbd6f1b8abf865e58238bb534e86c6635c5fedf70 , build time : Mon, 19 Jun 2023 20:24:00 UTC
  
linux-esx-devel-6.1.32-1.ph5.x86_64.rpm | size : 12M , sha256 : 5ae234a0a0bb9c4b80186355a53e59e8633cb20e4a2b28c7824763ed5aaa19a5 , build time : Mon, 19 Jun 2023 18:47:34 UTC
  
linux-esx-docs-6.1.32-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 3e5224bec89ada0fb6ec1d44ec7df3043973a01b212a159a9fdd8049d7eb106b , build time : Mon, 19 Jun 2023 18:47:34 UTC
  
linux-6.1.32-1.ph5.x86_64.rpm | size : 34M , sha256 : 8c9b7639b672196525d56dfddc385c8b7274a3ad87ea572bd11e3f06c69fcbb3 , build time : Mon, 19 Jun 2023 20:23:52 UTC
  
linux-api-headers-6.1.32-1.ph5.noarch.rpm | size : 1.4M , sha256 : 72ce68d38725085817b6978776e8141efb67a79b203500a51332565a92abbe85 , build time : Mon, 19 Jun 2023 18:45:47 UTC
  
linux-devel-6.1.32-1.ph5.x86_64.rpm | size : 12M , sha256 : 3401c779807460b384a175f0b681834e9cf574893d8e53eeef675e4aec580848 , build time : Mon, 19 Jun 2023 18:47:53 UTC
  
linux-docs-6.1.32-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 14c47ff42443a7134905c4023fac29e558ef9f74709203c705c795a0c2c03b6f , build time : Mon, 19 Jun 2023 18:47:53 UTC
  
linux-drivers-gpu-6.1.32-1.ph5.x86_64.rpm | size : 4.8M , sha256 : c69883714480a547e33407651034a902f9118d044072028f7581d133ac8787a0 , build time : Mon, 19 Jun 2023 18:47:53 UTC
  
linux-drivers-sound-6.1.32-1.ph5.x86_64.rpm | size : 720K , sha256 : 226deb5f98d0a0bc140cc4d48691d892b178c8fa17479a0f2c74c8817902ed5e , build time : Mon, 19 Jun 2023 18:47:53 UTC
  
linux-esx-6.1.32-1.ph5.x86_64.rpm | size : 17M , sha256 : a5c23d94ac3c032ee2f2dddbbd6f1b8abf865e58238bb534e86c6635c5fedf70 , build time : Mon, 19 Jun 2023 20:24:00 UTC
  
linux-esx-devel-6.1.32-1.ph5.x86_64.rpm | size : 12M , sha256 : 5ae234a0a0bb9c4b80186355a53e59e8633cb20e4a2b28c7824763ed5aaa19a5 , build time : Mon, 19 Jun 2023 18:47:34 UTC
  
linux-esx-docs-6.1.32-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 3e5224bec89ada0fb6ec1d44ec7df3043973a01b212a159a9fdd8049d7eb106b , build time : Mon, 19 Jun 2023 18:47:34 UTC
  
linux-python3-perf-6.1.32-1.ph5.x86_64.rpm | size : 196K , sha256 : 9d8c968b2f2d1a6c89ee596cf4068dd5f7d62b952976cba398080f2fc34d89ee , build time : Mon, 19 Jun 2023 18:47:53 UTC
  
linux-rt-6.1.32-1.ph5.x86_64.rpm | size : 32M , sha256 : c43028589d6fcc65b8cf45007eb70bdeebfddcaeaf3620accbc32af267459a58 , build time : Mon, 19 Jun 2023 20:20:57 UTC
  
linux-rt-devel-6.1.32-1.ph5.x86_64.rpm | size : 12M , sha256 : bf64c5925e9fa62518a31eb9c73e1b99fc9481ac003f97b5055ebb35f10ef41f , build time : Mon, 19 Jun 2023 18:47:53 UTC
  
linux-rt-docs-6.1.32-1.ph5.x86_64.rpm | size : 9.2M , sha256 : 8de8234c883a326d7c951daf5e4e85c0a02270794c1047bf432d082123e0c48e , build time : Mon, 19 Jun 2023 18:47:53 UTC
  
linux-secure-6.1.32-1.ph5.x86_64.rpm | size : 29M , sha256 : b2893fc73260d77332bb63f780f988392deb32478f9762941a36f81154b9bc0a , build time : Mon, 19 Jun 2023 20:21:36 UTC
  
linux-secure-devel-6.1.32-1.ph5.x86_64.rpm | size : 12M , sha256 : aebb96b6dbbd8a9f9b81213d73908c15754c53845e629646473d2a08fdf328cf , build time : Mon, 19 Jun 2023 18:47:32 UTC
  
linux-secure-docs-6.1.32-1.ph5.x86_64.rpm | size : 9.2M , sha256 : 8f265439fd79f49f8a9ab0c4cb11ac3c7d3e8ed1f538008c3147c65f56bb5905 , build time : Mon, 19 Jun 2023 18:47:32 UTC
  
linux-tools-6.1.32-1.ph5.x86_64.rpm | size : 2.2M , sha256 : 16f0c528c5d98c7eff2bbd7975d56585254302537ec7858fb9a6b0c9084fc000 , build time : Mon, 19 Jun 2023 18:47:53 UTC
  
sysstat-12.7.2-1.ph5.x86_64.rpm | size : 480K , sha256 : a0d994fa673334c67adfd15760e20576bbca141d4c5a5659c9ba3082f785af5b , build time : Mon, 19 Jun 2023 18:47:31 UTC
  
openjdk11-11.0.20-1.ph5.x86_64.rpm | size : 163M , sha256 : 67e73e7f18f01807f45175a1a9ebda62ca0fe5aea9a3e673c8de712c642dfa38 , build time : Mon, 19 Jun 2023 18:48:16 UTC
  
openjdk11-doc-11.0.20-1.ph5.x86_64.rpm | size : 4.3M , sha256 : 7fb220b20d19a5094eafe5d1daa362ae29f7ba818dc07974a419b5e1c026d90d , build time : Mon, 19 Jun 2023 18:48:16 UTC
  
openjdk11-src-11.0.20-1.ph5.x86_64.rpm | size : 50M , sha256 : babaa5b151dfb57d14195bd2b0ef0e9045c4615bd753b4149eacf3fb47e06063 , build time : Mon, 19 Jun 2023 18:48:16 UTC
