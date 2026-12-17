



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-92-1051

Type            : Security

Severity        : ['Critical', 'Important']

Issue date      : 2026-10-23

Affected Release: 5.0-92

## Details

Updates of ['linux', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Critical

linux - ['[CVE-2026-89637](https://nvd.nist.gov/vuln/detail/CVE-2026-89637)', '[CVE-2026-89654](https://nvd.nist.gov/vuln/detail/CVE-2026-89654)', '[CVE-2026-72355](https://nvd.nist.gov/vuln/detail/CVE-2026-72355)']

linux-esx - ['[CVE-2026-89637](https://nvd.nist.gov/vuln/detail/CVE-2026-89637)', '[CVE-2026-89654](https://nvd.nist.gov/vuln/detail/CVE-2026-89654)', '[CVE-2026-72355](https://nvd.nist.gov/vuln/detail/CVE-2026-72355)']

### Important

linux - ['[BDSA-2026-36517](https://nvd.nist.gov/vuln/detail/BDSA-2026-36517)', '[BDSA-2026-36485](https://nvd.nist.gov/vuln/detail/BDSA-2026-36485)']

linux-esx - ['[BDSA-2026-36333](https://nvd.nist.gov/vuln/detail/BDSA-2026-36333)', '[BDSA-2026-36517](https://nvd.nist.gov/vuln/detail/BDSA-2026-36517)', '[BDSA-2026-36485](https://nvd.nist.gov/vuln/detail/BDSA-2026-36485)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information

linux-6.12.113-5.ph5.x86_64.rpm | size : 52M , sha256 : 2987a19840476e522f2d19431b60b5e146b3a03fab17287ec211f1cf7e6e8bd4 , build time : Fri, 23 Oct 2026 17:49:23 UTC

linux-devel-6.12.113-5.ph5.x86_64.rpm | size : 14M , sha256 : 5eb539d8218b76070494c8efbae74c03289960e411b3cdc14cf6abac6b856721 , build time : Fri, 23 Oct 2026 17:49:23 UTC

linux-docs-6.12.113-5.ph5.x86_64.rpm | size : 11M , sha256 : 63003abb2140de39862e659690437c2190190faf9fcc0f815f4553a79d03dbae , build time : Fri, 23 Oct 2026 17:49:23 UTC

linux-drivers-gpu-6.12.113-5.ph5.x86_64.rpm | size : 7.8M , sha256 : 4ae80bfa97917bc61dd1544082546985e91abd6210705c373928c416d123eb06 , build time : Fri, 23 Oct 2026 17:49:23 UTC

linux-drivers-intel-i40e-2.30.18-2.0612113005.ph5.x86_64.rpm | size : 288K , sha256 : 90b1704cfb0833ed3bccbc269c0827d8063154931a79ad65137441495da0b7ba , build time : Fri, 23 Oct 2026 18:47:39 UTC

linux-drivers-intel-i40e-docs-2.30.18-2.0612113005.ph5.x86_64.rpm | size : 40K , sha256 : 9e754bd8f63fe98484816462fa4e904886d6c36e49125e4661f7fb478dd7691f , build time : Fri, 23 Oct 2026 18:47:39 UTC

linux-drivers-intel-iavf-4.13.16-2.0612113005.ph5.x86_64.rpm | size : 120K , sha256 : 095229bafbac0bf96700b1ccb5541c7778be0eeb12be4439040f76673b491194 , build time : Fri, 23 Oct 2026 18:47:56 UTC

linux-drivers-intel-iavf-docs-4.13.16-2.0612113005.ph5.x86_64.rpm | size : 20K , sha256 : 386fc6f07d44652f070d13cd8683ee1a454326939fe3b463babea82e282c7758 , build time : Fri, 23 Oct 2026 18:47:56 UTC

linux-drivers-intel-ice-2.3.10-2.0612113005.ph5.x86_64.rpm | size : 588K , sha256 : 1ef61f23720905a453a2cfdc7c58f486c752e3753a0994dd2499826fb594406a , build time : Fri, 23 Oct 2026 18:48:15 UTC

linux-drivers-intel-ice-docs-2.3.10-2.0612113005.ph5.x86_64.rpm | size : 52K , sha256 : 1ba56232fa86f140d38b1ddcf8854ad1d4818f3428ed7870e77dae5371f8ca64 , build time : Fri, 23 Oct 2026 18:48:15 UTC

linux-drivers-sound-6.12.113-5.ph5.x86_64.rpm | size : 976K , sha256 : 24e0f8e129c293b71283e8a8b0c55115c46ffdb48e6b0d4d02bba232791ccf8e , build time : Fri, 23 Oct 2026 17:49:23 UTC

linux-esx-6.12.113-5.ph5.x86_64.rpm | size : 19M , sha256 : 2561afde39b642352f03739220ee59f767e3e958b71f4310b785da67df9b9920 , build time : Fri, 23 Oct 2026 17:49:24 UTC

linux-esx-devel-6.12.113-5.ph5.x86_64.rpm | size : 13M , sha256 : a5eb33e148d58384e425bd73ca185234d1179b1a2f998c229cf8b08a52a400c4 , build time : Fri, 23 Oct 2026 17:49:24 UTC

linux-esx-docs-6.12.113-5.ph5.x86_64.rpm | size : 11M , sha256 : 4fdbca62bfa3229aec357b8516a9291c3f510bd9e6eedc0b75bd2055c4a2f7f4 , build time : Fri, 23 Oct 2026 17:49:24 UTC

linux-esx-drivers-bcm-bnxt_en-238.1.138.5-1.0612113005.ph5.x86_64.rpm | size : 552K , sha256 : 0eee63cd9e144af2e8be327ace9f075b9ba07a0a036a4db243d30f09f7274ddb , build time : Fri, 23 Oct 2026 18:21:53 UTC

linux-esx-drivers-intel-i40e-2.30.18-2.0612113005.ph5.x86_64.rpm | size : 228K , sha256 : 47be584549177abfdec0ccbeaee84e194c9972b9098e3743afb2f69881d1cad1 , build time : Fri, 23 Oct 2026 18:22:01 UTC

linux-esx-drivers-intel-i40e-docs-2.30.18-2.0612113005.ph5.x86_64.rpm | size : 40K , sha256 : 3ecb2ee0b69b8c3440b9c0f2b5f921ee2963fd48d332a1c195bc8bf169cf2e9b , build time : Fri, 23 Oct 2026 18:22:01 UTC

linux-esx-drivers-intel-iavf-4.13.16-2.0612113005.ph5.x86_64.rpm | size : 100K , sha256 : e83ce01814c12413c24b0db6e3f2912f59fe4d3a6f36bf7b78938ade7478397d , build time : Fri, 23 Oct 2026 18:21:41 UTC

linux-esx-drivers-intel-iavf-docs-4.13.16-2.0612113005.ph5.x86_64.rpm | size : 20K , sha256 : 414425bf68ba18252185405263270c243f0932fb4d34e1f12ab36ad11d9578d4 , build time : Fri, 23 Oct 2026 18:21:41 UTC

linux-esx-drivers-intel-ice-2.3.10-2.0612113005.ph5.x86_64.rpm | size : 472K , sha256 : 3e56e7d601c4f4fc31070250b419527c29a0c6e4d095f17569a37453b5ca4284 , build time : Fri, 23 Oct 2026 18:22:10 UTC

linux-esx-drivers-intel-ice-docs-2.3.10-2.0612113005.ph5.x86_64.rpm | size : 52K , sha256 : d7accb16a6cd79210ef5e8350b45f68fd2ece178eda976f2cfab00074b813e29 , build time : Fri, 23 Oct 2026 18:22:10 UTC

linux-python3-perf-6.12.113-5.ph5.x86_64.rpm | size : 1.7M , sha256 : 5e965c7b88be19a5c18f46307115c0d384510173a85318cfac4d966578d7d761 , build time : Fri, 23 Oct 2026 17:49:23 UTC

linux-tools-6.12.113-5.ph5.x86_64.rpm | size : 2.4M , sha256 : 8737298c084cb44adf205d0b36d485b10382206d9908f898723f2b21e3d344b8 , build time : Fri, 23 Oct 2026 17:49:23 UTC

linux-esx-6.12.113-5.ph5.x86_64.rpm | size : 19M , sha256 : 2561afde39b642352f03739220ee59f767e3e958b71f4310b785da67df9b9920 , build time : Fri, 23 Oct 2026 17:49:24 UTC

linux-esx-devel-6.12.113-5.ph5.x86_64.rpm | size : 13M , sha256 : a5eb33e148d58384e425bd73ca185234d1179b1a2f998c229cf8b08a52a400c4 , build time : Fri, 23 Oct 2026 17:49:24 UTC

linux-esx-docs-6.12.113-5.ph5.x86_64.rpm | size : 11M , sha256 : 4fdbca62bfa3229aec357b8516a9291c3f510bd9e6eedc0b75bd2055c4a2f7f4 , build time : Fri, 23 Oct 2026 17:49:24 UTC

linux-esx-drivers-bcm-bnxt_en-238.1.138.5-1.0612113005.ph5.x86_64.rpm | size : 552K , sha256 : 0eee63cd9e144af2e8be327ace9f075b9ba07a0a036a4db243d30f09f7274ddb , build time : Fri, 23 Oct 2026 18:21:53 UTC

linux-esx-drivers-intel-i40e-2.30.18-2.0612113005.ph5.x86_64.rpm | size : 228K , sha256 : 47be584549177abfdec0ccbeaee84e194c9972b9098e3743afb2f69881d1cad1 , build time : Fri, 23 Oct 2026 18:22:01 UTC

linux-esx-drivers-intel-i40e-docs-2.30.18-2.0612113005.ph5.x86_64.rpm | size : 40K , sha256 : 3ecb2ee0b69b8c3440b9c0f2b5f921ee2963fd48d332a1c195bc8bf169cf2e9b , build time : Fri, 23 Oct 2026 18:22:01 UTC

linux-esx-drivers-intel-iavf-4.13.16-2.0612113005.ph5.x86_64.rpm | size : 100K , sha256 : e83ce01814c12413c24b0db6e3f2912f59fe4d3a6f36bf7b78938ade7478397d , build time : Fri, 23 Oct 2026 18:21:41 UTC

linux-esx-drivers-intel-iavf-docs-4.13.16-2.0612113005.ph5.x86_64.rpm | size : 20K , sha256 : 414425bf68ba18252185405263270c243f0932fb4d34e1f12ab36ad11d9578d4 , build time : Fri, 23 Oct 2026 18:21:41 UTC

linux-esx-drivers-intel-ice-2.3.10-2.0612113005.ph5.x86_64.rpm | size : 472K , sha256 : 3e56e7d601c4f4fc31070250b419527c29a0c6e4d095f17569a37453b5ca4284 , build time : Fri, 23 Oct 2026 18:22:10 UTC

linux-esx-drivers-intel-ice-docs-2.3.10-2.0612113005.ph5.x86_64.rpm | size : 52K , sha256 : d7accb16a6cd79210ef5e8350b45f68fd2ece178eda976f2cfab00074b813e29 , build time : Fri, 23 Oct 2026 18:22:10 UTC
