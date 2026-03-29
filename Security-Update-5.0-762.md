



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2026-5.0-0762
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2026-02-13
  
Affected Release: 5.0

## Details
  
Updates of ['postgresql15', 'postgresql14', 'rubygem-faraday'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
postgresql15 - ['[BDSA-2026-1823](https://nvd.nist.gov/vuln/detail/BDSA-2026-1823)']
  
postgresql14 - ['[BDSA-2026-1823](https://nvd.nist.gov/vuln/detail/BDSA-2026-1823)']

### Important
  
postgresql15 - ['[CVE-2026-2004](https://nvd.nist.gov/vuln/detail/CVE-2026-2004)', '[CVE-2026-2005](https://nvd.nist.gov/vuln/detail/CVE-2026-2005)', '[BDSA-2026-1776](https://nvd.nist.gov/vuln/detail/BDSA-2026-1776)', '[CVE-2026-2006](https://nvd.nist.gov/vuln/detail/CVE-2026-2006)', '[BDSA-2026-1777](https://nvd.nist.gov/vuln/detail/BDSA-2026-1777)', '[BDSA-2026-1825](https://nvd.nist.gov/vuln/detail/BDSA-2026-1825)']
  
postgresql14 - ['[CVE-2026-2004](https://nvd.nist.gov/vuln/detail/CVE-2026-2004)', '[CVE-2026-2005](https://nvd.nist.gov/vuln/detail/CVE-2026-2005)', '[BDSA-2026-1776](https://nvd.nist.gov/vuln/detail/BDSA-2026-1776)', '[CVE-2026-2006](https://nvd.nist.gov/vuln/detail/CVE-2026-2006)', '[BDSA-2026-1777](https://nvd.nist.gov/vuln/detail/BDSA-2026-1777)', '[BDSA-2026-1825](https://nvd.nist.gov/vuln/detail/BDSA-2026-1825)']

### Moderate
  
postgresql15 - ['[CVE-2026-2003](https://nvd.nist.gov/vuln/detail/CVE-2026-2003)']
  
postgresql14 - ['[CVE-2026-2003](https://nvd.nist.gov/vuln/detail/CVE-2026-2003)']
  
rubygem-faraday - ['[CVE-2026-25765](https://nvd.nist.gov/vuln/detail/CVE-2026-25765)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
postgresql15-15.16-1.ph5.x86_64.rpm | size : 12K , sha256 : 03116ac7815c301df4e4ac9c0da31c2ee496f717d1c0a21e0bba7877c25d1511 , build time : Fri, 13 Feb 2026 17:52:22 UTC
  
postgresql15-client-15.16-1.ph5.x86_64.rpm | size : 1.1M , sha256 : 5b437374f09dcddca327db6d7dad8e7ac55c11e21a5ebafc1482014ebd4977aa , build time : Fri, 13 Feb 2026 17:52:22 UTC
  
postgresql15-contrib-15.16-1.ph5.x86_64.rpm | size : 644K , sha256 : 9ccd273067e467c62c8640e84eb50c64175038af4c7b0b9dcf5ca02e299f7e80 , build time : Fri, 13 Feb 2026 17:52:22 UTC
  
postgresql15-devel-15.16-1.ph5.x86_64.rpm | size : 1.7M , sha256 : 6713d7bdf261571795be94a79b09c8da483a66c52b543083941b402ec60d95dc , build time : Fri, 13 Feb 2026 17:52:22 UTC
  
postgresql15-docs-15.16-1.ph5.x86_64.rpm | size : 2.1M , sha256 : 46652663b0e0b4e39021c44111952c1bc0c7a92f596c2ed9404b471d7c0aa4d7 , build time : Fri, 13 Feb 2026 17:52:22 UTC
  
postgresql15-i18n-15.16-1.ph5.x86_64.rpm | size : 2.3M , sha256 : 187691da79ec8a08defa3f0b85da789ab5bf00a605a196160d236c05e088c85a , build time : Fri, 13 Feb 2026 17:52:22 UTC
  
postgresql15-libs-15.16-1.ph5.x86_64.rpm | size : 228K , sha256 : b23c6fedba02041225f7d5cb74c41f9f0c049694dc174df351594e6590a44e02 , build time : Fri, 13 Feb 2026 17:52:22 UTC
  
postgresql15-llvmjit-15.16-1.ph5.x86_64.rpm | size : 9.3M , sha256 : c4c3390b629952a78994e220c0ef08018fd5987363beeb6f4f1a1e24828cf049 , build time : Fri, 13 Feb 2026 17:52:22 UTC
  
postgresql15-plperl-15.16-1.ph5.x86_64.rpm | size : 60K , sha256 : 381952f0fd133b420d722b0e55249adacda9771ea24a90d594294e1cc9093322 , build time : Fri, 13 Feb 2026 17:52:22 UTC
  
postgresql15-plpython3-15.16-1.ph5.x86_64.rpm | size : 68K , sha256 : 7019a0ac8592cf6fe5c8dff3b98fc1dec1e1d8a0a0dae7f12317400c549f5b96 , build time : Fri, 13 Feb 2026 17:52:22 UTC
  
postgresql15-pltcl-15.16-1.ph5.x86_64.rpm | size : 36K , sha256 : 35464ffde684f59e4f65a32ef9deb7000969d5bfec10c1efb18576ef6624e5cd , build time : Fri, 13 Feb 2026 17:52:22 UTC
  
postgresql15-server-15.16-1.ph5.x86_64.rpm | size : 4.5M , sha256 : be2a2b2cab1849cbbbb3fe070808614871f61c54de88cba613bf9e6679c4a682 , build time : Fri, 13 Feb 2026 17:52:22 UTC
  
postgresql14-14.21-1.ph5.x86_64.rpm | size : 16K , sha256 : 1e835606bec75c49ef4d37b00046f46089c04caa922c424ecef0912e2bc92d97 , build time : Fri, 13 Feb 2026 17:52:22 UTC
  
postgresql14-client-14.21-1.ph5.x86_64.rpm | size : 1.1M , sha256 : ec5e88577791219906143363d5239a4bea89c97a7b09ad450a482f0115b3bcd9 , build time : Fri, 13 Feb 2026 17:52:22 UTC
  
postgresql14-contrib-14.21-1.ph5.x86_64.rpm | size : 632K , sha256 : a8408cab38b412a2965a1d1414eea1e1a494f54f40e5ad90ed951bad7b3de4a7 , build time : Fri, 13 Feb 2026 17:52:22 UTC
  
postgresql14-devel-14.21-1.ph5.x86_64.rpm | size : 1.7M , sha256 : b53e0e8d1eab76ff02384057e28af87138cb124d10a114ab22a0928f858135d5 , build time : Fri, 13 Feb 2026 17:52:22 UTC
  
postgresql14-docs-14.21-1.ph5.x86_64.rpm | size : 2.1M , sha256 : 19a76ec2bc1c99e24d0dd69f4c82c52ced6c99b6ca7ab3485d1c6459e5c61302 , build time : Fri, 13 Feb 2026 17:52:22 UTC
  
postgresql14-i18n-14.21-1.ph5.x86_64.rpm | size : 2.1M , sha256 : a279f5533399a2fa34d67c726116286e8e9c8d15ca93c50cc9b9b4b34c2bd7f8 , build time : Fri, 13 Feb 2026 17:52:22 UTC
  
postgresql14-libs-14.21-1.ph5.x86_64.rpm | size : 228K , sha256 : b81a0ee872fa1041f87b56cd95dfdd7343578e4d76d443d717c72564c4938bd8 , build time : Fri, 13 Feb 2026 17:52:22 UTC
  
postgresql14-llvmjit-14.21-1.ph5.x86_64.rpm | size : 9.1M , sha256 : 13ef58d9935c912cba76535e8db1de39d7a73760fac8bcbe8ea018601e3e2a3f , build time : Fri, 13 Feb 2026 17:52:22 UTC
  
postgresql14-plperl-14.21-1.ph5.x86_64.rpm | size : 68K , sha256 : b80828aba86de7fa34d2b80bf72755d92559fe7d21a15b1a51fbbeb8c612b244 , build time : Fri, 13 Feb 2026 17:52:22 UTC
  
postgresql14-plpython3-14.21-1.ph5.x86_64.rpm | size : 76K , sha256 : 6dad705ba58ff4cdeb9ac338223c171884339d7b56610bbbf0773dbd37a709c7 , build time : Fri, 13 Feb 2026 17:52:22 UTC
  
postgresql14-pltcl-14.21-1.ph5.x86_64.rpm | size : 44K , sha256 : 12b4c0038f8dbf58f43310d48586a1666ecd9f5a6019ea4f6c10113489baf444 , build time : Fri, 13 Feb 2026 17:52:22 UTC
  
postgresql14-server-14.21-1.ph5.x86_64.rpm | size : 4.5M , sha256 : 45db4666b55912d8730e4f591e6c03536d006512789c41730f877e9d98dafa41 , build time : Fri, 13 Feb 2026 17:52:22 UTC
  
rubygem-faraday-2.14.1-1.ph5.x86_64.rpm | size : 152K , sha256 : 0f47687524e8a917f2d485824fa6d2e5da7b68e80b84c44a145121ffce71f980 , build time : Fri, 13 Feb 2026 17:52:05 UTC
