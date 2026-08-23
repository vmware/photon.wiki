



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2026-5.0-92-0935
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate', 'Low']
  
Issue date      : 2026-07-31
  
Affected Release: 5.0-92

## Details
  
Updates of ['go', 'linux', 'libsolv', 'linux-esx', 'nginx', 'erlang'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
linux - ['[CVE-2026-43197](https://nvd.nist.gov/vuln/detail/CVE-2026-43197)', '[CVE-2026-43198](https://nvd.nist.gov/vuln/detail/CVE-2026-43198)', '[BDSA-2026-9256](https://nvd.nist.gov/vuln/detail/BDSA-2026-9256)', '[BDSA-2026-9255](https://nvd.nist.gov/vuln/detail/BDSA-2026-9255)']
  
linux-esx - ['[CVE-2026-43197](https://nvd.nist.gov/vuln/detail/CVE-2026-43197)', '[CVE-2026-43198](https://nvd.nist.gov/vuln/detail/CVE-2026-43198)', '[BDSA-2026-9256](https://nvd.nist.gov/vuln/detail/BDSA-2026-9256)', '[BDSA-2026-9255](https://nvd.nist.gov/vuln/detail/BDSA-2026-9255)']

### Important
  
go - ['[CVE-2026-27145](https://nvd.nist.gov/vuln/detail/CVE-2026-27145)', '[CVE-2026-39822](https://nvd.nist.gov/vuln/detail/CVE-2026-39822)']
  
libsolv - ['[CVE-2026-48863](https://nvd.nist.gov/vuln/detail/CVE-2026-48863)', '[CVE-2026-48864](https://nvd.nist.gov/vuln/detail/CVE-2026-48864)']
  
nginx - ['[CVE-2026-42533](https://nvd.nist.gov/vuln/detail/CVE-2026-42533)', '[CVE-2026-60005](https://nvd.nist.gov/vuln/detail/CVE-2026-60005)', '[CVE-2026-42055](https://nvd.nist.gov/vuln/detail/CVE-2026-42055)']
  
erlang - ['[CVE-2026-55952](https://nvd.nist.gov/vuln/detail/CVE-2026-55952)']

### Moderate
  
go - ['[CVE-2026-42507](https://nvd.nist.gov/vuln/detail/CVE-2026-42507)', '[CVE-2026-42505](https://nvd.nist.gov/vuln/detail/CVE-2026-42505)']
  
libsolv - ['[CVE-2026-9150](https://nvd.nist.gov/vuln/detail/CVE-2026-9150)', '[CVE-2026-9149](https://nvd.nist.gov/vuln/detail/CVE-2026-9149)']
  
nginx - ['[CVE-2026-48142](https://nvd.nist.gov/vuln/detail/CVE-2026-48142)', '[CVE-2026-56434](https://nvd.nist.gov/vuln/detail/CVE-2026-56434)']
  
erlang - ['[CVE-2026-54887](https://nvd.nist.gov/vuln/detail/CVE-2026-54887)', '[CVE-2026-54886](https://nvd.nist.gov/vuln/detail/CVE-2026-54886)', '[CVE-2026-53422](https://nvd.nist.gov/vuln/detail/CVE-2026-53422)', '[CVE-2026-55950](https://nvd.nist.gov/vuln/detail/CVE-2026-55950)']

### Low
  
erlang - ['[CVE-2026-54891](https://nvd.nist.gov/vuln/detail/CVE-2026-54891)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
go-1.26.5-1.ph5.x86_64.rpm | size : 40M , sha256 : bb169c7c942bb030f10349f8b742f710977d8dfa1b15dbb888917e2ae81e7fc6 , build time : Fri, 31 Jul 2026 07:55:13 UTC
  
linux-6.12.96-4.ph5.x86_64.rpm | size : 52M , sha256 : d0260598f7e79d28fd8efa936181f5a84d365633a7f3b7dd283e935172a54092 , build time : Fri, 31 Jul 2026 07:55:56 UTC
  
linux-devel-6.12.96-4.ph5.x86_64.rpm | size : 14M , sha256 : ccc4aaffe32000b481f8ce37e64e43f737c909e934ddc8a17d1d90fb283ea3cb , build time : Fri, 31 Jul 2026 07:55:56 UTC
  
linux-docs-6.12.96-4.ph5.x86_64.rpm | size : 11M , sha256 : 73ce0109015fbfb7f16c0cc60f238941d35cf4c3d1d11053a7e503f631293d65 , build time : Fri, 31 Jul 2026 07:55:56 UTC
  
linux-drivers-gpu-6.12.96-4.ph5.x86_64.rpm | size : 7.9M , sha256 : 9f9daf6d03624e600b30059fe7f859fed473c419e9039289404a1d560f07bdce , build time : Fri, 31 Jul 2026 07:55:56 UTC
  
linux-drivers-intel-i40e-2.28.10-1.0612096004.ph5.x86_64.rpm | size : 288K , sha256 : 490db86488a817a969351ffa10f800098cec2c78a93622c7efca2e94f918380e , build time : Fri, 31 Jul 2026 08:51:29 UTC
  
linux-drivers-intel-i40e-docs-2.28.10-1.0612096004.ph5.x86_64.rpm | size : 40K , sha256 : 9e2bdcaf6ddb8a7036165bf74e5565f679fbc435475adacd92692c747eed2476 , build time : Fri, 31 Jul 2026 08:51:29 UTC
  
linux-drivers-intel-iavf-4.13.16-1.0612096004.ph5.x86_64.rpm | size : 120K , sha256 : c04833c7862011f6e193a22b352e7ad71b45e8310af668d9ea72112a6b0309a0 , build time : Fri, 31 Jul 2026 08:51:38 UTC
  
linux-drivers-intel-iavf-docs-4.13.16-1.0612096004.ph5.x86_64.rpm | size : 20K , sha256 : a4b57bd75eaaa8f946e4df3e09a5ad04c07c8061dea7084a01dbb81ae2efba85 , build time : Fri, 31 Jul 2026 08:51:38 UTC
  
linux-drivers-intel-ice-2.3.10-1.0612096004.ph5.x86_64.rpm | size : 592K , sha256 : 553f19a8500211abb226f970472bdf4894a942d5c0258e42edd0d2eea89c8e14 , build time : Fri, 31 Jul 2026 08:51:46 UTC
  
linux-drivers-intel-ice-docs-2.3.10-1.0612096004.ph5.x86_64.rpm | size : 52K , sha256 : 88c6e3347feceb988b86f7e1f633e6ad2d47eae574c6e755c6598e421d573e3d , build time : Fri, 31 Jul 2026 08:51:46 UTC
  
linux-drivers-sound-6.12.96-4.ph5.x86_64.rpm | size : 972K , sha256 : 0282e8f2ac1369b745237fdeacc019c17b7ec5ac021c3d04ba75d34f0b04a95a , build time : Fri, 31 Jul 2026 07:55:56 UTC
  
linux-esx-6.12.96-4.ph5.x86_64.rpm | size : 19M , sha256 : 55bbe670b9bd47873f0f29f2b246dd2875d658c8777a4c78cd3f1442721cd152 , build time : Fri, 31 Jul 2026 07:55:47 UTC
  
linux-esx-devel-6.12.96-4.ph5.x86_64.rpm | size : 13M , sha256 : 11d7206efa342f7e541409ac10a176830ac20affb93d7f76a785adf4f531ad94 , build time : Fri, 31 Jul 2026 07:55:47 UTC
  
linux-esx-docs-6.12.96-4.ph5.x86_64.rpm | size : 11M , sha256 : 37e61cbfd3eb28039ffd9f070dfb08c3e8913b2df0420590e4f3588834c79cd8 , build time : Fri, 31 Jul 2026 07:55:47 UTC
  
linux-esx-drivers-intel-i40e-2.28.10-1.0612096004.ph5.x86_64.rpm | size : 228K , sha256 : c38414cce936933f5ec458c8267e73bac096b80420f30385625e9512bff97f6e , build time : Fri, 31 Jul 2026 08:28:12 UTC
  
linux-esx-drivers-intel-i40e-docs-2.28.10-1.0612096004.ph5.x86_64.rpm | size : 40K , sha256 : 5929ed55245dd1e7b5e819250331c29fd7765f98b1872c404334cc8234b60e17 , build time : Fri, 31 Jul 2026 08:28:12 UTC
  
linux-esx-drivers-intel-iavf-4.13.16-1.0612096004.ph5.x86_64.rpm | size : 100K , sha256 : 2de2121262b4bcd6f35e60898ca6e6324407dfcbd9c20e24b2e872ec7b97f123 , build time : Fri, 31 Jul 2026 08:28:22 UTC
  
linux-esx-drivers-intel-iavf-docs-4.13.16-1.0612096004.ph5.x86_64.rpm | size : 20K , sha256 : f2a689235c8ee72b497c20eb7796bcc505887fe3294fe5200c1ce20578aa31d9 , build time : Fri, 31 Jul 2026 08:28:22 UTC
  
linux-esx-drivers-intel-ice-2.3.10-1.0612096004.ph5.x86_64.rpm | size : 472K , sha256 : d4c0fb2d2d40ddc89d0e68432df9f433864f0ccb2d4455ade980d3ba4200d65c , build time : Fri, 31 Jul 2026 08:28:17 UTC
  
linux-esx-drivers-intel-ice-docs-2.3.10-1.0612096004.ph5.x86_64.rpm | size : 52K , sha256 : 6ce095e2366f043b6493f5a29ff179442b20e7ac4ed7e5815a29f28693f509b2 , build time : Fri, 31 Jul 2026 08:28:17 UTC
  
linux-python3-perf-6.12.96-4.ph5.x86_64.rpm | size : 1.7M , sha256 : 84536ab94ee6675003f076eabc10de1edbae84774ebff5f65c8db512e2800724 , build time : Fri, 31 Jul 2026 07:55:56 UTC
  
linux-tools-6.12.96-4.ph5.x86_64.rpm | size : 2.4M , sha256 : 7f64633e5b14f2c45f9633b6e3116c927820c74e068f29ed943167580c3cef08 , build time : Fri, 31 Jul 2026 07:55:56 UTC
  
libsolv-0.7.39-1.ph5.x86_64.rpm | size : 336K , sha256 : a252bb8640ba1c74e6b288e1d2e93f8a3277c50f08d90b2a9eadb813f5b4d4bd , build time : Fri, 31 Jul 2026 07:55:26 UTC
  
libsolv-devel-0.7.39-1.ph5.x86_64.rpm | size : 108K , sha256 : 5f4d051cf9fbabebcdee4410e676dd71aeb7e6cc56ebc0b195e68bec557ef78b , build time : Fri, 31 Jul 2026 07:55:26 UTC
  
linux-esx-6.12.96-4.ph5.x86_64.rpm | size : 19M , sha256 : 55bbe670b9bd47873f0f29f2b246dd2875d658c8777a4c78cd3f1442721cd152 , build time : Fri, 31 Jul 2026 07:55:47 UTC
  
linux-esx-devel-6.12.96-4.ph5.x86_64.rpm | size : 13M , sha256 : 11d7206efa342f7e541409ac10a176830ac20affb93d7f76a785adf4f531ad94 , build time : Fri, 31 Jul 2026 07:55:47 UTC
  
linux-esx-docs-6.12.96-4.ph5.x86_64.rpm | size : 11M , sha256 : 37e61cbfd3eb28039ffd9f070dfb08c3e8913b2df0420590e4f3588834c79cd8 , build time : Fri, 31 Jul 2026 07:55:47 UTC
  
linux-esx-drivers-intel-i40e-2.28.10-1.0612096004.ph5.x86_64.rpm | size : 228K , sha256 : c38414cce936933f5ec458c8267e73bac096b80420f30385625e9512bff97f6e , build time : Fri, 31 Jul 2026 08:28:12 UTC
  
linux-esx-drivers-intel-i40e-docs-2.28.10-1.0612096004.ph5.x86_64.rpm | size : 40K , sha256 : 5929ed55245dd1e7b5e819250331c29fd7765f98b1872c404334cc8234b60e17 , build time : Fri, 31 Jul 2026 08:28:12 UTC
  
linux-esx-drivers-intel-iavf-4.13.16-1.0612096004.ph5.x86_64.rpm | size : 100K , sha256 : 2de2121262b4bcd6f35e60898ca6e6324407dfcbd9c20e24b2e872ec7b97f123 , build time : Fri, 31 Jul 2026 08:28:22 UTC
  
linux-esx-drivers-intel-iavf-docs-4.13.16-1.0612096004.ph5.x86_64.rpm | size : 20K , sha256 : f2a689235c8ee72b497c20eb7796bcc505887fe3294fe5200c1ce20578aa31d9 , build time : Fri, 31 Jul 2026 08:28:22 UTC
  
linux-esx-drivers-intel-ice-2.3.10-1.0612096004.ph5.x86_64.rpm | size : 472K , sha256 : d4c0fb2d2d40ddc89d0e68432df9f433864f0ccb2d4455ade980d3ba4200d65c , build time : Fri, 31 Jul 2026 08:28:17 UTC
  
linux-esx-drivers-intel-ice-docs-2.3.10-1.0612096004.ph5.x86_64.rpm | size : 52K , sha256 : 6ce095e2366f043b6493f5a29ff179442b20e7ac4ed7e5815a29f28693f509b2 , build time : Fri, 31 Jul 2026 08:28:17 UTC
  
nginx-1.30.4-1.ph5.x86_64.rpm | size : 472K , sha256 : 7b62909eb33cee015103dc12233b0f5572e123f45305ca360559ca42be936923 , build time : Fri, 31 Jul 2026 07:55:27 UTC
  
nginx-all-modules-1.30.4-1.ph5.noarch.rpm | size : 16K , sha256 : 8c39aba954e212eb8f2cb55fe50e11c69a35b627ad59fec339a1dd62211ed619 , build time : Fri, 31 Jul 2026 07:55:27 UTC
  
nginx-mod-headers-more-1.30.4-1.ph5.x86_64.rpm | size : 24K , sha256 : d284151bc547e55f52b6a690ab442e3544ecb571bb9e60ca98d1ca7cfa2d206c , build time : Fri, 31 Jul 2026 07:55:27 UTC
  
nginx-mod-http-dav-1.30.4-1.ph5.x86_64.rpm | size : 24K , sha256 : df4e702ebaa7e84a6a6d12f6aa8197fd4bc79072cad7fa99fe0598ee342a4d11 , build time : Fri, 31 Jul 2026 07:55:27 UTC
  
nginx-mod-njs-1.30.4-1.ph5.x86_64.rpm | size : 504K , sha256 : 1f14139d53386c0638565cdcbfc3aa0704d1a1b7f40661b876fedb88013d9106 , build time : Fri, 31 Jul 2026 07:55:27 UTC
  
nginx-mod-stream-1.30.4-1.ph5.x86_64.rpm | size : 88K , sha256 : f8e8e7c5152738a671d8bdb958f9d5b17a73af3fe7d10e346557f9c53f3a9402 , build time : Fri, 31 Jul 2026 07:55:27 UTC
  
nginx-mod-stream-ssl-preread-1.30.4-1.ph5.x86_64.rpm | size : 20K , sha256 : c0998dbea9b00d3af50856c91a1ec1436d09f5b67b5423ef4b70f97171041d94 , build time : Fri, 31 Jul 2026 07:55:27 UTC
  
erlang-27.3.4.14-1.ph5.x86_64.rpm | size : 43M , sha256 : a38e05a8c6b7e5d755dead7a66fb11b6c718090352c63999d26c3eb1773966d7 , build time : Fri, 31 Jul 2026 07:55:19 UTC
