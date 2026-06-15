



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2026-5.0-0874
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2026-06-11
  
Affected Release: 5.0

## Details
  
Updates of ['linux-esx', 'zlib', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-esx - ['[CVE-2026-23272](https://nvd.nist.gov/vuln/detail/CVE-2026-23272)', '[CVE-2026-23239](https://nvd.nist.gov/vuln/detail/CVE-2026-23239)']
  
linux - ['[CVE-2026-23272](https://nvd.nist.gov/vuln/detail/CVE-2026-23272)', '[CVE-2026-23239](https://nvd.nist.gov/vuln/detail/CVE-2026-23239)']

### Moderate
  
zlib - ['[CVE-2026-27171](https://nvd.nist.gov/vuln/detail/CVE-2026-27171)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-esx', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-esx-6.1.175-4.ph5.x86_64.rpm | size : 17M , sha256 : 892d059273522a79c1691a5afcc765b19b6a27294f3cc4986337f92f3ca5f98d , build time : Wed, 10 Jun 2026 18:52:04 UTC
  
linux-esx-devel-6.1.175-4.ph5.x86_64.rpm | size : 12M , sha256 : dcd8dd61f500ed5da7e00025ba4905c0f7d3d3cfe7fd173d5b5b99267a2358d3 , build time : Wed, 10 Jun 2026 18:52:04 UTC
  
linux-esx-docs-6.1.175-4.ph5.x86_64.rpm | size : 9.3M , sha256 : 5090fd2e43280e8b01337bad03f9574be297068f81547b957c883af0b8261138 , build time : Wed, 10 Jun 2026 18:52:04 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-10.0601175004.ph5.x86_64.rpm | size : 232K , sha256 : 530d354a18049e91bd3111fa87148934f27baf27c87da72410ff6bc7d1dbb25c , build time : Wed, 10 Jun 2026 19:41:09 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-10.0601175004.ph5.x86_64.rpm | size : 12K , sha256 : f08d27f6c6aad4073ea8ecfbdcc9605f653ad92eddc9bdbafa689515541b97a2 , build time : Wed, 10 Jun 2026 19:41:09 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-9.0601175004.ph5.x86_64.rpm | size : 96K , sha256 : 13fa8c3d3d01c1a30f224564c53ec461f10b340766ba8233ff508d255aefa5f2 , build time : Wed, 10 Jun 2026 19:41:17 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-9.0601175004.ph5.x86_64.rpm | size : 12K , sha256 : 6fe76890a7af5ceae7ce2255638fefef7a4720c9c5341627828acb9b9f4ecba9 , build time : Wed, 10 Jun 2026 19:41:17 UTC
  
linux-esx-drivers-intel-ice-1.13.7-9.0601175004.ph5.x86_64.rpm | size : 456K , sha256 : a1b5bcd03374f067032d679547d602d2dfaf75be7d8f3ac9f112402f56a2fe88 , build time : Wed, 10 Jun 2026 19:41:03 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-9.0601175004.ph5.x86_64.rpm | size : 12K , sha256 : 51a7dbc304b3bb0a373bddf419de9090b806c2076e8d730e317c55337935b599 , build time : Wed, 10 Jun 2026 19:41:03 UTC
  
zlib-1.3.2-1.ph5.x86_64.rpm | size : 72K , sha256 : 6d1bf6ecbe426b4a4f2c06c752b062a71e5a8c317c41ada219fdda324414c073 , build time : Wed, 10 Jun 2026 20:47:08 UTC
  
zlib-devel-1.3.2-1.ph5.x86_64.rpm | size : 100K , sha256 : 16bb842c1301a2bf137d107297f4df183a094b158e8e00a9caae58e8ab05fcfe , build time : Wed, 10 Jun 2026 20:47:08 UTC
  
linux-6.1.175-4.ph5.x86_64.rpm | size : 46M , sha256 : 8f8a27c2b041dcc5ef404b9ca983593ed0c5a905b7b0baf09ca8ea136dac77d0 , build time : Wed, 10 Jun 2026 18:52:32 UTC
  
linux-devel-6.1.175-4.ph5.x86_64.rpm | size : 13M , sha256 : 9c623c3a8377208201bb8590d6cb99883ee07fd85769f4a3dee145cebaac1bd2 , build time : Wed, 10 Jun 2026 18:52:32 UTC
  
linux-docs-6.1.175-4.ph5.x86_64.rpm | size : 9.3M , sha256 : a2c60b337b82958dc26e4f6793509cdb797bae975d84ec705b393ab37ed1eebb , build time : Wed, 10 Jun 2026 18:52:32 UTC
  
linux-drivers-gpu-6.1.175-4.ph5.x86_64.rpm | size : 5.2M , sha256 : 22f4b9b6f6f1bc4ed55181a5622aba314991547995f7992caab9650ef77ff627 , build time : Wed, 10 Jun 2026 18:52:32 UTC
  
linux-drivers-intel-i40e-2.22.18-10.0601175004.ph5.x86_64.rpm | size : 264K , sha256 : 27172de4ef2bc9c11e6ceee9b2f8604a45c1d0740210e06dc7c3a778579dc9aa , build time : Wed, 10 Jun 2026 20:20:02 UTC
  
linux-drivers-intel-i40e-docs-2.22.18-10.0601175004.ph5.x86_64.rpm | size : 12K , sha256 : a99800e5fdc2011c9968fced57a19d775b629672c8ba6b48a15bbf6c1b3bdf95 , build time : Wed, 10 Jun 2026 20:20:02 UTC
  
linux-drivers-intel-iavf-4.9.5-9.0601175004.ph5.x86_64.rpm | size : 108K , sha256 : 9a2871378e584472098d5fea1970cdc4a66b8654eecf75893faae27d65f2835c , build time : Wed, 10 Jun 2026 20:19:52 UTC
  
linux-drivers-intel-iavf-docs-4.9.5-9.0601175004.ph5.x86_64.rpm | size : 12K , sha256 : 70c8a19ed9efe1b87d164256d5ae486ff641c4b6885ce9904bf75b3b3a58486a , build time : Wed, 10 Jun 2026 20:19:52 UTC
  
linux-drivers-intel-ice-1.13.7-9.0601175004.ph5.x86_64.rpm | size : 528K , sha256 : 88a197a91549a95d4ee728034d13ad8568e6925f1c8686042ea233a299551418 , build time : Wed, 10 Jun 2026 20:19:42 UTC
  
linux-drivers-intel-ice-docs-1.13.7-9.0601175004.ph5.x86_64.rpm | size : 12K , sha256 : 48f2a9e8fa840e326e042c9a29cfbd37e80c5b4f2b0dd095396dd2d66d040090 , build time : Wed, 10 Jun 2026 20:19:42 UTC
  
linux-drivers-sound-6.1.175-4.ph5.x86_64.rpm | size : 1016K , sha256 : 624d9765023134da6080b5a466c19f95be82d824b513a454a6f286fab8ff66bd , build time : Wed, 10 Jun 2026 18:52:32 UTC
  
linux-esx-6.1.175-4.ph5.x86_64.rpm | size : 17M , sha256 : 892d059273522a79c1691a5afcc765b19b6a27294f3cc4986337f92f3ca5f98d , build time : Wed, 10 Jun 2026 18:52:04 UTC
  
linux-esx-devel-6.1.175-4.ph5.x86_64.rpm | size : 12M , sha256 : dcd8dd61f500ed5da7e00025ba4905c0f7d3d3cfe7fd173d5b5b99267a2358d3 , build time : Wed, 10 Jun 2026 18:52:04 UTC
  
linux-esx-docs-6.1.175-4.ph5.x86_64.rpm | size : 9.3M , sha256 : 5090fd2e43280e8b01337bad03f9574be297068f81547b957c883af0b8261138 , build time : Wed, 10 Jun 2026 18:52:04 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-10.0601175004.ph5.x86_64.rpm | size : 232K , sha256 : 530d354a18049e91bd3111fa87148934f27baf27c87da72410ff6bc7d1dbb25c , build time : Wed, 10 Jun 2026 19:41:09 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-10.0601175004.ph5.x86_64.rpm | size : 12K , sha256 : f08d27f6c6aad4073ea8ecfbdcc9605f653ad92eddc9bdbafa689515541b97a2 , build time : Wed, 10 Jun 2026 19:41:09 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-9.0601175004.ph5.x86_64.rpm | size : 96K , sha256 : 13fa8c3d3d01c1a30f224564c53ec461f10b340766ba8233ff508d255aefa5f2 , build time : Wed, 10 Jun 2026 19:41:17 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-9.0601175004.ph5.x86_64.rpm | size : 12K , sha256 : 6fe76890a7af5ceae7ce2255638fefef7a4720c9c5341627828acb9b9f4ecba9 , build time : Wed, 10 Jun 2026 19:41:17 UTC
  
linux-esx-drivers-intel-ice-1.13.7-9.0601175004.ph5.x86_64.rpm | size : 456K , sha256 : a1b5bcd03374f067032d679547d602d2dfaf75be7d8f3ac9f112402f56a2fe88 , build time : Wed, 10 Jun 2026 19:41:03 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-9.0601175004.ph5.x86_64.rpm | size : 12K , sha256 : 51a7dbc304b3bb0a373bddf419de9090b806c2076e8d730e317c55337935b599 , build time : Wed, 10 Jun 2026 19:41:03 UTC
