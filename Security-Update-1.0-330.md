



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2020-0330
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2020-10-09
  
Affected Release: 1.0

## Details
  
Updates of ['gnutls', 'linux', 'linux-esx', 'util-linux'] packages of Photon OS have been released.
## Affected Packages

### Important
  
gnutls - ['[CVE-2020-24659](https://nvd.nist.gov/vuln/detail/CVE-2020-24659)']

### Moderate
  
linux - ['[CVE-2020-25284](https://nvd.nist.gov/vuln/detail/CVE-2020-25284)', 
'[CVE-2020-25285](https://nvd.nist.gov/vuln/detail/CVE-2020-25285)']
  
linux-esx - ['[CVE-2020-25284](https://nvd.nist.gov/vuln/detail/CVE-2020-25284)', 
'[CVE-2020-25285](https://nvd.nist.gov/vuln/detail/CVE-2020-25285)']
  
util-linux - ['[CVE-2016-5011](https://nvd.nist.gov/vuln/detail/CVE-2016-5011)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
gnutls-devel-3.6.15-1.ph1.x86_64.rpm | size : 1.2M , sha256 : 
9daa41ec128179b7a6b652be0d160391e129e713aa583c121065c80d973b1e43 , build time : Fri, 09 Oct 2020 03:08:37 UTC
  
gnutls-3.6.15-1.ph1.x86_64.rpm | size : 1.6M , sha256 : 0385406d9976ad6da4fa209202846c2a39f83555be18aaf2afec35287147c5f8
 , build time : Fri, 09 Oct 2020 03:08:37 UTC
  
linux-tools-4.4.237-2.ph1.x86_64.rpm | size : 836K , sha256 : 
9cac61fca11c5972eb0514b514f0ae0adbe74b8166b0a7bc21d1a5a0b30294d7 , build time : Fri, 09 Oct 2020 03:17:15 UTC
  
linux-drivers-gpu-4.4.237-2.ph1.x86_64.rpm | size : 1.5M , sha256 : 
da262de02d0a10adbb130ea12eaa27df3850d208a686d6ecb0257aeccdf68b33 , build time : Fri, 09 Oct 2020 03:17:15 UTC
  
linux-4.4.237-2.ph1.x86_64.rpm | size : 19M , sha256 : cbb34ae9609eea721341895a082b34e516130461c5fc08d19313338705d909dd 
, build time : Fri, 09 Oct 2020 04:55:18 UTC
  
linux-esx-4.4.237-2.ph1.x86_64.rpm | size : 7.7M , sha256 : 
3bb0bac39a66bfd4dd694f566ae7c764858ef770303b78da81caa6eb92ed22ca , build time : Fri, 09 Oct 2020 04:55:09 UTC
  
linux-oprofile-4.4.237-2.ph1.x86_64.rpm | size : 52K , sha256 : 
466285e6d7e979666bd6f7f8068a275c9de44b93600382ba02cd2cc3bb9d7efb , build time : Fri, 09 Oct 2020 03:17:15 UTC
  
linux-sound-4.4.237-2.ph1.x86_64.rpm | size : 264K , sha256 : 
008dd44a35200cce2d4bf7a47be6ab7ea868bbfedcc84cf20afb19d7545e4b5a , build time : Fri, 09 Oct 2020 03:17:15 UTC
  
linux-esx-docs-4.4.237-2.ph1.x86_64.rpm | size : 6.7M , sha256 : 
be765217729d32701df0267929143db0148855668c650c6962c2a1f3f521cf2d , build time : Fri, 09 Oct 2020 03:13:22 UTC
  
linux-docs-4.4.237-2.ph1.x86_64.rpm | size : 6.7M , sha256 : 
b76732df0aae6fb5f41b5ce0d282c2bcc264eeeee38815a4ee5c9eab8af31fb8 , build time : Fri, 09 Oct 2020 03:17:15 UTC
  
linux-esx-devel-4.4.237-2.ph1.x86_64.rpm | size : 9.8M , sha256 : 
4ac7f96bf063ecf7c27eba9876e440692433deff067dd303f232ce098eea502e , build time : Fri, 09 Oct 2020 03:13:22 UTC
  
linux-dev-4.4.237-2.ph1.x86_64.rpm | size : 10M , sha256 : 
ab2adbf0a67173a5c797954c9ce6aa21ebe122f404c3f2b2668723e7caf208e3 , build time : Fri, 09 Oct 2020 03:17:15 UTC
  
linux-esx-devel-4.4.237-2.ph1.x86_64.rpm | size : 9.8M , sha256 : 
4ac7f96bf063ecf7c27eba9876e440692433deff067dd303f232ce098eea502e , build time : Fri, 09 Oct 2020 03:13:22 UTC
  
linux-esx-docs-4.4.237-2.ph1.x86_64.rpm | size : 6.7M , sha256 : 
be765217729d32701df0267929143db0148855668c650c6962c2a1f3f521cf2d , build time : Fri, 09 Oct 2020 03:13:22 UTC
  
linux-esx-4.4.237-2.ph1.x86_64.rpm | size : 7.7M , sha256 : 
3bb0bac39a66bfd4dd694f566ae7c764858ef770303b78da81caa6eb92ed22ca , build time : Fri, 09 Oct 2020 04:55:09 UTC
  
util-linux-2.27.1-6.ph1.x86_64.rpm | size : 2.2M , sha256 : 
6bc9d89d5601890139d55aba45e777ac98f8033b02e301f5dce513db74628b4e , build time : Fri, 09 Oct 2020 02:58:10 UTC
  
util-linux-devel-2.27.1-6.ph1.x86_64.rpm | size : 28K , sha256 : 
502bec3e3f9de9efe8f8bee94e153cbd333ccb439b50ef92d479daceaccde72e , build time : Fri, 09 Oct 2020 02:58:10 UTC
  
util-linux-lang-2.27.1-6.ph1.x86_64.rpm | size : 1.8M , sha256 : 
5211f9a32591b9a4b2e9d71641aaf21c4fd8c26a8591df23c08aaf552d2b0431 , build time : Fri, 09 Oct 2020 02:58:10 UTC
