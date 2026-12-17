



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-92-0991

Type            : Security

Severity        : ['Critical', 'Important', 'Moderate', 'Low']

Issue date      : 2026-09-08

Affected Release: 5.0-92

## Details

Updates of ['rsync', 'linux', 'openssh', 'python3-tornado', 'go', 'wget', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Critical

rsync - ['[CVE-2026-53791](https://nvd.nist.gov/vuln/detail/CVE-2026-53791)']

linux - ['[CVE-2026-72463](https://nvd.nist.gov/vuln/detail/CVE-2026-72463)', '[CVE-2026-74268](https://nvd.nist.gov/vuln/detail/CVE-2026-74268)', '[CVE-2026-72366](https://nvd.nist.gov/vuln/detail/CVE-2026-72366)', '[CVE-2026-74269](https://nvd.nist.gov/vuln/detail/CVE-2026-74269)', '[CVE-2026-72493](https://nvd.nist.gov/vuln/detail/CVE-2026-72493)']

linux-esx - ['[CVE-2026-72463](https://nvd.nist.gov/vuln/detail/CVE-2026-72463)', '[CVE-2026-74268](https://nvd.nist.gov/vuln/detail/CVE-2026-74268)', '[CVE-2026-72366](https://nvd.nist.gov/vuln/detail/CVE-2026-72366)', '[CVE-2026-74269](https://nvd.nist.gov/vuln/detail/CVE-2026-74269)', '[CVE-2026-72493](https://nvd.nist.gov/vuln/detail/CVE-2026-72493)']

### Important

rsync - ['[CVE-2026-53789](https://nvd.nist.gov/vuln/detail/CVE-2026-53789)', '[CVE-2026-70456](https://nvd.nist.gov/vuln/detail/CVE-2026-70456)', '[CVE-2026-53790](https://nvd.nist.gov/vuln/detail/CVE-2026-53790)', '[CVE-2026-70463](https://nvd.nist.gov/vuln/detail/CVE-2026-70463)', '[CVE-2026-70453](https://nvd.nist.gov/vuln/detail/CVE-2026-70453)', '[CVE-2026-53803](https://nvd.nist.gov/vuln/detail/CVE-2026-53803)', '[CVE-2026-53785](https://nvd.nist.gov/vuln/detail/CVE-2026-53785)', '[CVE-2026-70461](https://nvd.nist.gov/vuln/detail/CVE-2026-70461)', '[CVE-2026-70458](https://nvd.nist.gov/vuln/detail/CVE-2026-70458)', '[CVE-2026-53784](https://nvd.nist.gov/vuln/detail/CVE-2026-53784)', '[CVE-2026-70460](https://nvd.nist.gov/vuln/detail/CVE-2026-70460)', '[CVE-2026-53802](https://nvd.nist.gov/vuln/detail/CVE-2026-53802)', '[CVE-2026-53795](https://nvd.nist.gov/vuln/detail/CVE-2026-53795)', '[CVE-2026-70457](https://nvd.nist.gov/vuln/detail/CVE-2026-70457)', '[CVE-2026-53793](https://nvd.nist.gov/vuln/detail/CVE-2026-53793)', '[CVE-2026-70452](https://nvd.nist.gov/vuln/detail/CVE-2026-70452)', '[CVE-2026-70455](https://nvd.nist.gov/vuln/detail/CVE-2026-70455)']

linux - ['[CVE-2026-72413](https://nvd.nist.gov/vuln/detail/CVE-2026-72413)', '[CVE-2026-72423](https://nvd.nist.gov/vuln/detail/CVE-2026-72423)']

python3-tornado - ['[CVE-2026-82397](https://nvd.nist.gov/vuln/detail/CVE-2026-82397)']

go - ['[CVE-2026-33818](https://nvd.nist.gov/vuln/detail/CVE-2026-33818)', '[CVE-2026-56864](https://nvd.nist.gov/vuln/detail/CVE-2026-56864)', '[CVE-2026-56865](https://nvd.nist.gov/vuln/detail/CVE-2026-56865)']

linux-esx - ['[CVE-2026-72413](https://nvd.nist.gov/vuln/detail/CVE-2026-72413)', '[CVE-2026-72423](https://nvd.nist.gov/vuln/detail/CVE-2026-72423)']

### Moderate

rsync - ['[CVE-2026-70459](https://nvd.nist.gov/vuln/detail/CVE-2026-70459)', '[CVE-2026-53799](https://nvd.nist.gov/vuln/detail/CVE-2026-53799)', '[CVE-2026-53788](https://nvd.nist.gov/vuln/detail/CVE-2026-53788)', '[CVE-2026-53801](https://nvd.nist.gov/vuln/detail/CVE-2026-53801)', '[CVE-2026-53797](https://nvd.nist.gov/vuln/detail/CVE-2026-53797)', '[CVE-2026-53800](https://nvd.nist.gov/vuln/detail/CVE-2026-53800)', '[CVE-2026-53786](https://nvd.nist.gov/vuln/detail/CVE-2026-53786)', '[CVE-2026-53798](https://nvd.nist.gov/vuln/detail/CVE-2026-53798)', '[CVE-2026-53796](https://nvd.nist.gov/vuln/detail/CVE-2026-53796)', '[CVE-2026-53792](https://nvd.nist.gov/vuln/detail/CVE-2026-53792)', '[CVE-2026-53794](https://nvd.nist.gov/vuln/detail/CVE-2026-53794)']

openssh - ['[CVE-2026-73282](https://nvd.nist.gov/vuln/detail/CVE-2026-73282)']

wget - ['[CVE-2026-16599](https://nvd.nist.gov/vuln/detail/CVE-2026-16599)']

### Low

openssh - ['[CVE-2026-73283](https://nvd.nist.gov/vuln/detail/CVE-2026-73283)', '[CVE-2026-73281](https://nvd.nist.gov/vuln/detail/CVE-2026-73281)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information

rsync-3.5.0-1.ph5.x86_64.rpm | size : 380K , sha256 : 68af7109ad9b2d4cf165a3e6ddbc8bce52ca9bf81a514ad0e856e373ed04303c , build time : Tue, 08 Sep 2026 12:41:45 UTC

linux-6.12.107-6.ph5.x86_64.rpm | size : 52M , sha256 : 3731a6be5d593e6664c20818472d18d0b02fe458fe221e27500486232db4f689 , build time : Tue, 08 Sep 2026 12:48:12 UTC

linux-devel-6.12.107-6.ph5.x86_64.rpm | size : 14M , sha256 : f2c6c544b1f82d263553d074f36f4e3af81d800359b9a1c3fb510a6f0bc48948 , build time : Tue, 08 Sep 2026 12:48:12 UTC

linux-docs-6.12.107-6.ph5.x86_64.rpm | size : 11M , sha256 : 530b14eb6afa877c519b220f845077d67822d2fd28656cd0d34b38a79e4f10f4 , build time : Tue, 08 Sep 2026 12:48:12 UTC

linux-drivers-gpu-6.12.107-6.ph5.x86_64.rpm | size : 7.8M , sha256 : 37693cce5fbe87aefdd673007d4162f7b647b4a80c42f386c47340a05f42d2bf , build time : Tue, 08 Sep 2026 12:48:12 UTC

linux-drivers-intel-i40e-2.30.18-2.0612107006.ph5.x86_64.rpm | size : 288K , sha256 : 6c61300a91960ad63c793c2a949bd5b9927d65e05144e85091f1405250fd31bf , build time : Tue, 08 Sep 2026 13:39:12 UTC

linux-drivers-intel-i40e-docs-2.30.18-2.0612107006.ph5.x86_64.rpm | size : 40K , sha256 : 0f922126e02dce1931f93d39f2f6a1c7bc7416d61d5cba8d6a0203afb046a85c , build time : Tue, 08 Sep 2026 13:39:12 UTC

linux-drivers-intel-iavf-4.13.16-2.0612107006.ph5.x86_64.rpm | size : 120K , sha256 : 1b82e6f2249aad68aa4f21ce0947cb905ba855c33295e33ca1fb138a38a57e9c , build time : Tue, 08 Sep 2026 13:39:22 UTC

linux-drivers-intel-iavf-docs-4.13.16-2.0612107006.ph5.x86_64.rpm | size : 24K , sha256 : cc8e3b4b8099c022e5971a420c1153ec24bf7b518a69aee076746518b9ccae04 , build time : Tue, 08 Sep 2026 13:39:22 UTC

linux-drivers-intel-ice-2.3.10-2.0612107006.ph5.x86_64.rpm | size : 592K , sha256 : ea3c25ac24847e1b5c1988e26eda8b6fbc6fa0fc5b9212a3e55c3b955bc5ee05 , build time : Tue, 08 Sep 2026 13:39:30 UTC

linux-drivers-intel-ice-docs-2.3.10-2.0612107006.ph5.x86_64.rpm | size : 56K , sha256 : 893044d8ddcb50b608e56216d22ae52e560143e9ad69728b8d60522884b92659 , build time : Tue, 08 Sep 2026 13:39:30 UTC

linux-drivers-sound-6.12.107-6.ph5.x86_64.rpm | size : 972K , sha256 : 00ab5498c161f04e6d537f1ff2b3b5b0c9d68488ee1a50fd3581223471f50d6a , build time : Tue, 08 Sep 2026 12:48:12 UTC

linux-esx-6.12.107-6.ph5.x86_64.rpm | size : 19M , sha256 : c4a7866731afefa7de3fd3a245257f9d733e2979c7cd7cdc471282d5dff0fb66 , build time : Tue, 08 Sep 2026 12:48:11 UTC

linux-esx-devel-6.12.107-6.ph5.x86_64.rpm | size : 13M , sha256 : 560bf088d954fb2674cd7ccffe26fcca0680bc67e0530f684a4ecdab2c98c4cd , build time : Tue, 08 Sep 2026 12:48:11 UTC

linux-esx-docs-6.12.107-6.ph5.x86_64.rpm | size : 11M , sha256 : 0553d062f6abbdac90cdb7e673bb8839c17a09e0ef1bc6b2d21a311db60ad183 , build time : Tue, 08 Sep 2026 12:48:11 UTC

linux-esx-drivers-bcm-bnxt_en-238.1.138.5-1.0612107006.ph5.x86_64.rpm | size : 556K , sha256 : 6ba0eb47a982749cf2977e212bc62774e219e43cdc74c659e328f777230861f9 , build time : Tue, 08 Sep 2026 13:17:56 UTC

linux-esx-drivers-intel-i40e-2.30.18-2.0612107006.ph5.x86_64.rpm | size : 228K , sha256 : 0b9611ed784cc26c8e68d3d0e59c6b3ecf4ae4763402cc7e69c1a11f2111200f , build time : Tue, 08 Sep 2026 13:17:45 UTC

linux-esx-drivers-intel-i40e-docs-2.30.18-2.0612107006.ph5.x86_64.rpm | size : 40K , sha256 : 784dad9d05cb8c9acc0b90827e3f887207d9f43117998455ddd1364e12c90e3e , build time : Tue, 08 Sep 2026 13:17:45 UTC

linux-esx-drivers-intel-iavf-4.13.16-2.0612107006.ph5.x86_64.rpm | size : 100K , sha256 : b61a8ad961c73c98d4d97f51774c1d195ea07bd778cef2e8579d01721c523ce8 , build time : Tue, 08 Sep 2026 13:17:26 UTC

linux-esx-drivers-intel-iavf-docs-4.13.16-2.0612107006.ph5.x86_64.rpm | size : 24K , sha256 : 7f598be295114c4354d935cab6385115c69db6c7e67377a553b6824b67d33018 , build time : Tue, 08 Sep 2026 13:17:26 UTC

linux-esx-drivers-intel-ice-2.3.10-2.0612107006.ph5.x86_64.rpm | size : 476K , sha256 : f7bc29e29141cb09af8395009c256ca714416d5066264acc63fa4e8d1f8facc7 , build time : Tue, 08 Sep 2026 13:17:34 UTC

linux-esx-drivers-intel-ice-docs-2.3.10-2.0612107006.ph5.x86_64.rpm | size : 56K , sha256 : 1cc32586335f041cc8b4c6e927dd3ad6bdfb8404051bc6b7146d59177355d3e3 , build time : Tue, 08 Sep 2026 13:17:34 UTC

linux-python3-perf-6.12.107-6.ph5.x86_64.rpm | size : 1.7M , sha256 : c6262f2aac43135fbde679f3baf36f01bc328191191c5c42992592410a8f852d , build time : Tue, 08 Sep 2026 12:48:12 UTC

linux-tools-6.12.107-6.ph5.x86_64.rpm | size : 2.4M , sha256 : f6437dcf5b5de03a184538bca7a837d20cb252a604518513d2b0884e5ec89058 , build time : Tue, 08 Sep 2026 12:48:12 UTC

openssh-10.5p1-1.ph5.x86_64.rpm | size : 16K , sha256 : bfe6bac5c8570b541da2a49a38bcae730fc267a98f4d88b8619c232637fb739e , build time : Tue, 08 Sep 2026 12:47:32 UTC

openssh-clients-10.5p1-1.ph5.x86_64.rpm | size : 1.1M , sha256 : 18494ad81efc33101929c7bbd22254099c9fb6ba78e247a54c88526fa2ec0549 , build time : Tue, 08 Sep 2026 12:47:32 UTC

openssh-server-10.5p1-1.ph5.x86_64.rpm | size : 748K , sha256 : 21d77b1204bf674b117f59f941b909829364526c19cbf35a668d05f18e13bd0f , build time : Tue, 08 Sep 2026 12:47:32 UTC

openssh-socket-10.5p1-1.ph5.x86_64.rpm | size : 20K , sha256 : 41abd50ae807bbc71f874e0ad0d8b17dfed57becc56e4344180d4eb9b60f290a , build time : Tue, 08 Sep 2026 12:47:32 UTC

python3-tornado-6.5.8-1.ph5.x86_64.rpm | size : 348K , sha256 : 08615b68e1e998a77c7d4031712e247d299edc825f64e4466c1011cb8c389b74 , build time : Tue, 08 Sep 2026 12:47:27 UTC

go-1.26.8-1.ph5.x86_64.rpm | size : 40M , sha256 : 1a4aeb4f17455c181d5686249e9ee0e09d70226c8f34d3e4f5253de8c30fb1a1 , build time : Tue, 08 Sep 2026 12:47:26 UTC

wget-1.21.3-8.ph5.x86_64.rpm | size : 664K , sha256 : 915c2a555be86279d16551cb3d81d07de808ce55b5970d8cacad5ca1fbce9692 , build time : Tue, 08 Sep 2026 12:41:43 UTC

linux-esx-6.12.107-6.ph5.x86_64.rpm | size : 19M , sha256 : c4a7866731afefa7de3fd3a245257f9d733e2979c7cd7cdc471282d5dff0fb66 , build time : Tue, 08 Sep 2026 12:48:11 UTC

linux-esx-devel-6.12.107-6.ph5.x86_64.rpm | size : 13M , sha256 : 560bf088d954fb2674cd7ccffe26fcca0680bc67e0530f684a4ecdab2c98c4cd , build time : Tue, 08 Sep 2026 12:48:11 UTC

linux-esx-docs-6.12.107-6.ph5.x86_64.rpm | size : 11M , sha256 : 0553d062f6abbdac90cdb7e673bb8839c17a09e0ef1bc6b2d21a311db60ad183 , build time : Tue, 08 Sep 2026 12:48:11 UTC

linux-esx-drivers-bcm-bnxt_en-238.1.138.5-1.0612107006.ph5.x86_64.rpm | size : 556K , sha256 : 6ba0eb47a982749cf2977e212bc62774e219e43cdc74c659e328f777230861f9 , build time : Tue, 08 Sep 2026 13:17:56 UTC

linux-esx-drivers-intel-i40e-2.30.18-2.0612107006.ph5.x86_64.rpm | size : 228K , sha256 : 0b9611ed784cc26c8e68d3d0e59c6b3ecf4ae4763402cc7e69c1a11f2111200f , build time : Tue, 08 Sep 2026 13:17:45 UTC

linux-esx-drivers-intel-i40e-docs-2.30.18-2.0612107006.ph5.x86_64.rpm | size : 40K , sha256 : 784dad9d05cb8c9acc0b90827e3f887207d9f43117998455ddd1364e12c90e3e , build time : Tue, 08 Sep 2026 13:17:45 UTC

linux-esx-drivers-intel-iavf-4.13.16-2.0612107006.ph5.x86_64.rpm | size : 100K , sha256 : b61a8ad961c73c98d4d97f51774c1d195ea07bd778cef2e8579d01721c523ce8 , build time : Tue, 08 Sep 2026 13:17:26 UTC

linux-esx-drivers-intel-iavf-docs-4.13.16-2.0612107006.ph5.x86_64.rpm | size : 24K , sha256 : 7f598be295114c4354d935cab6385115c69db6c7e67377a553b6824b67d33018 , build time : Tue, 08 Sep 2026 13:17:26 UTC

linux-esx-drivers-intel-ice-2.3.10-2.0612107006.ph5.x86_64.rpm | size : 476K , sha256 : f7bc29e29141cb09af8395009c256ca714416d5066264acc63fa4e8d1f8facc7 , build time : Tue, 08 Sep 2026 13:17:34 UTC

linux-esx-drivers-intel-ice-docs-2.3.10-2.0612107006.ph5.x86_64.rpm | size : 56K , sha256 : 1cc32586335f041cc8b4c6e927dd3ad6bdfb8404051bc6b7146d59177355d3e3 , build time : Tue, 08 Sep 2026 13:17:34 UTC
