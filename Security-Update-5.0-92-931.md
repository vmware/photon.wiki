



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2026-5.0-92-0931
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2026-07-27
  
Affected Release: 5.0-92

## Details
  
Updates of ['harfbuzz', 'linux', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
linux - ['[CVE-2026-53224](https://nvd.nist.gov/vuln/detail/CVE-2026-53224)', '[CVE-2026-43465](https://nvd.nist.gov/vuln/detail/CVE-2026-43465)', '[CVE-2026-43414](https://nvd.nist.gov/vuln/detail/CVE-2026-43414)', '[CVE-2026-53246](https://nvd.nist.gov/vuln/detail/CVE-2026-53246)']
  
linux-esx - ['[CVE-2026-53224](https://nvd.nist.gov/vuln/detail/CVE-2026-53224)', '[CVE-2026-43465](https://nvd.nist.gov/vuln/detail/CVE-2026-43465)', '[CVE-2026-43414](https://nvd.nist.gov/vuln/detail/CVE-2026-43414)', '[CVE-2026-53246](https://nvd.nist.gov/vuln/detail/CVE-2026-53246)']

### Important
  
linux - ['[CVE-2026-31589](https://nvd.nist.gov/vuln/detail/CVE-2026-31589)']
  
linux-esx - ['[CVE-2026-31589](https://nvd.nist.gov/vuln/detail/CVE-2026-31589)']

### Moderate
  
harfbuzz - ['[CVE-2026-22693](https://nvd.nist.gov/vuln/detail/CVE-2026-22693)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
harfbuzz-14.2.1-1.ph5.x86_64.rpm | size : 1.3M , sha256 : c2b1e6c327cfb7f52f8f70bd6edc1609bdb5600a94d0a0333f157f3b531eb5fb , build time : Mon, 27 Jul 2026 13:04:00 UTC
  
harfbuzz-devel-14.2.1-1.ph5.x86_64.rpm | size : 164K , sha256 : d6484d4f2fc622d276a36843a1113dd7ba503f24cb18c773d7e50c1b96dcf886 , build time : Mon, 27 Jul 2026 13:04:00 UTC
  
linux-6.12.96-2.ph5.x86_64.rpm | size : 52M , sha256 : cdc1d90b26c6cc2af3a658fd216feae9ec121b2d8d3bd78a4a2dd080c72d1cb4 , build time : Mon, 27 Jul 2026 13:04:31 UTC
  
linux-devel-6.12.96-2.ph5.x86_64.rpm | size : 14M , sha256 : b119be7c93878f311202ab230937ce826b05fb5cd480acaf8255ec759fc9d283 , build time : Mon, 27 Jul 2026 13:04:31 UTC
  
linux-docs-6.12.96-2.ph5.x86_64.rpm | size : 11M , sha256 : a5a92a5645856cda7513ee380ff3107121ae534136334302981e5e0ffba4db31 , build time : Mon, 27 Jul 2026 13:04:31 UTC
  
linux-drivers-gpu-6.12.96-2.ph5.x86_64.rpm | size : 7.8M , sha256 : c06908b00f22301ba3eb64b768b99fba07ad58183ae26bb922215600145026dd , build time : Mon, 27 Jul 2026 13:04:31 UTC
  
linux-drivers-intel-i40e-2.28.10-1.0612096002.ph5.x86_64.rpm | size : 288K , sha256 : 7df557858d90211bad685fb2457cd426f71a738fa6a3c9b7cd619b9a71763eb4 , build time : Mon, 27 Jul 2026 13:59:37 UTC
  
linux-drivers-intel-i40e-docs-2.28.10-1.0612096002.ph5.x86_64.rpm | size : 40K , sha256 : ca5fbe84fb69baf2277521cc9ed412a10090e99a47852d31327b240e26f995c4 , build time : Mon, 27 Jul 2026 13:59:37 UTC
  
linux-drivers-intel-iavf-4.13.16-1.0612096002.ph5.x86_64.rpm | size : 120K , sha256 : e0b7c82323321608b979ff703b40dc80cce202fa8177f43f933cf8789b2eb51d , build time : Mon, 27 Jul 2026 13:59:28 UTC
  
linux-drivers-intel-iavf-docs-4.13.16-1.0612096002.ph5.x86_64.rpm | size : 20K , sha256 : fff66b71994a91d74afdbe0dd0f8c897c7852d315ce98f1598bbb56b0c1d080e , build time : Mon, 27 Jul 2026 13:59:28 UTC
  
linux-drivers-intel-ice-2.3.10-1.0612096002.ph5.x86_64.rpm | size : 588K , sha256 : aaf3a91be4d4b9824422e87ba3f0360aec8dcd0b5d42aa4bb9add714ff884c16 , build time : Mon, 27 Jul 2026 13:59:46 UTC
  
linux-drivers-intel-ice-docs-2.3.10-1.0612096002.ph5.x86_64.rpm | size : 52K , sha256 : 9fb6fea8653807d9ea667ce65e124c3a4b7f2f60ae6d60583f2934baaaf9b83f , build time : Mon, 27 Jul 2026 13:59:46 UTC
  
linux-drivers-sound-6.12.96-2.ph5.x86_64.rpm | size : 972K , sha256 : be05ea33270a9357103e0cfe4cd9d514a732dd879e52576696b4496434a89fb7 , build time : Mon, 27 Jul 2026 13:04:31 UTC
  
linux-esx-6.12.96-2.ph5.x86_64.rpm | size : 19M , sha256 : c9e04d4faea185817b2106e78ef56fb590303cdf424f1a2f9dbafabbe5c74327 , build time : Mon, 27 Jul 2026 13:04:21 UTC
  
linux-esx-devel-6.12.96-2.ph5.x86_64.rpm | size : 13M , sha256 : bf69a803846d3ebac011dfd1819849652eceeec0475305de0c4d98035ef8c467 , build time : Mon, 27 Jul 2026 13:04:21 UTC
  
linux-esx-docs-6.12.96-2.ph5.x86_64.rpm | size : 11M , sha256 : 6eb683cc0e02bdafffde50d28cde2ac20d26d0dfc56ed164c99bb49293ece862 , build time : Mon, 27 Jul 2026 13:04:21 UTC
  
linux-esx-drivers-intel-i40e-2.28.10-1.0612096002.ph5.x86_64.rpm | size : 228K , sha256 : e03c5cb286faca481d0c658e0064adacba282d60bddb00f17f84800817f00b88 , build time : Mon, 27 Jul 2026 13:35:17 UTC
  
linux-esx-drivers-intel-i40e-docs-2.28.10-1.0612096002.ph5.x86_64.rpm | size : 40K , sha256 : ba10835e3b878531102b083d30f03f718b4ca32d20b1545050f8d8d4dc03b19a , build time : Mon, 27 Jul 2026 13:35:17 UTC
  
linux-esx-drivers-intel-iavf-4.13.16-1.0612096002.ph5.x86_64.rpm | size : 100K , sha256 : 2549eba2e6abf730486fcda86294bff74a22efb6c7a00daf11a295c8ae262fc8 , build time : Mon, 27 Jul 2026 13:35:22 UTC
  
linux-esx-drivers-intel-iavf-docs-4.13.16-1.0612096002.ph5.x86_64.rpm | size : 20K , sha256 : 259f4e8ce810cac56d60d9258997d93a33b883f8c0ce96d59b33f3df1d1480f2 , build time : Mon, 27 Jul 2026 13:35:22 UTC
  
linux-esx-drivers-intel-ice-2.3.10-1.0612096002.ph5.x86_64.rpm | size : 476K , sha256 : 42d55f7feb0ca0ae24f3c4109f47bc1580ede0c3c510074d41f1b49c63051ebb , build time : Mon, 27 Jul 2026 13:35:28 UTC
  
linux-esx-drivers-intel-ice-docs-2.3.10-1.0612096002.ph5.x86_64.rpm | size : 52K , sha256 : 66c83cb2fbf3f6a4156edf594dc703333b46a8800b35259473091e32b9a6d190 , build time : Mon, 27 Jul 2026 13:35:28 UTC
  
linux-python3-perf-6.12.96-2.ph5.x86_64.rpm | size : 1.7M , sha256 : 3bb8fa928687ff5e14e865eb4925cb0baaf6575a033c0a8044f8250feece46f7 , build time : Mon, 27 Jul 2026 13:04:31 UTC
  
linux-tools-6.12.96-2.ph5.x86_64.rpm | size : 2.4M , sha256 : 93a959e67d88e7b764d629c1cf2605769e247cb59bf822a005832bb14d40f9a6 , build time : Mon, 27 Jul 2026 13:04:31 UTC
  
linux-esx-6.12.96-2.ph5.x86_64.rpm | size : 19M , sha256 : c9e04d4faea185817b2106e78ef56fb590303cdf424f1a2f9dbafabbe5c74327 , build time : Mon, 27 Jul 2026 13:04:21 UTC
  
linux-esx-devel-6.12.96-2.ph5.x86_64.rpm | size : 13M , sha256 : bf69a803846d3ebac011dfd1819849652eceeec0475305de0c4d98035ef8c467 , build time : Mon, 27 Jul 2026 13:04:21 UTC
  
linux-esx-docs-6.12.96-2.ph5.x86_64.rpm | size : 11M , sha256 : 6eb683cc0e02bdafffde50d28cde2ac20d26d0dfc56ed164c99bb49293ece862 , build time : Mon, 27 Jul 2026 13:04:21 UTC
  
linux-esx-drivers-intel-i40e-2.28.10-1.0612096002.ph5.x86_64.rpm | size : 228K , sha256 : e03c5cb286faca481d0c658e0064adacba282d60bddb00f17f84800817f00b88 , build time : Mon, 27 Jul 2026 13:35:17 UTC
  
linux-esx-drivers-intel-i40e-docs-2.28.10-1.0612096002.ph5.x86_64.rpm | size : 40K , sha256 : ba10835e3b878531102b083d30f03f718b4ca32d20b1545050f8d8d4dc03b19a , build time : Mon, 27 Jul 2026 13:35:17 UTC
  
linux-esx-drivers-intel-iavf-4.13.16-1.0612096002.ph5.x86_64.rpm | size : 100K , sha256 : 2549eba2e6abf730486fcda86294bff74a22efb6c7a00daf11a295c8ae262fc8 , build time : Mon, 27 Jul 2026 13:35:22 UTC
  
linux-esx-drivers-intel-iavf-docs-4.13.16-1.0612096002.ph5.x86_64.rpm | size : 20K , sha256 : 259f4e8ce810cac56d60d9258997d93a33b883f8c0ce96d59b33f3df1d1480f2 , build time : Mon, 27 Jul 2026 13:35:22 UTC
  
linux-esx-drivers-intel-ice-2.3.10-1.0612096002.ph5.x86_64.rpm | size : 476K , sha256 : 42d55f7feb0ca0ae24f3c4109f47bc1580ede0c3c510074d41f1b49c63051ebb , build time : Mon, 27 Jul 2026 13:35:28 UTC
  
linux-esx-drivers-intel-ice-docs-2.3.10-1.0612096002.ph5.x86_64.rpm | size : 52K , sha256 : 66c83cb2fbf3f6a4156edf594dc703333b46a8800b35259473091e32b9a6d190 , build time : Mon, 27 Jul 2026 13:35:28 UTC
