



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2026-5.0-0895
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate', 'Low']
  
Issue date      : 2026-06-25
  
Affected Release: 5.0

## Details
  
Updates of ['linux-esx', 'mariadb', 'nodejs', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
mariadb - ['[CVE-2026-49261](https://nvd.nist.gov/vuln/detail/CVE-2026-49261)']
  
nodejs - ['[BDSA-2026-15681](https://nvd.nist.gov/vuln/detail/BDSA-2026-15681)']

### Important
  
linux-esx - ['[CVE-2026-31675](https://nvd.nist.gov/vuln/detail/CVE-2026-31675)']
  
mariadb - ['[CVE-2026-48163](https://nvd.nist.gov/vuln/detail/CVE-2026-48163)', '[CVE-2026-48165](https://nvd.nist.gov/vuln/detail/CVE-2026-48165)']
  
nodejs - ['[BDSA-2026-15677](https://nvd.nist.gov/vuln/detail/BDSA-2026-15677)', '[BDSA-2026-15673](https://nvd.nist.gov/vuln/detail/BDSA-2026-15673)', '[BDSA-2026-15682](https://nvd.nist.gov/vuln/detail/BDSA-2026-15682)']
  
linux - ['[CVE-2026-31675](https://nvd.nist.gov/vuln/detail/CVE-2026-31675)']

### Moderate
  
mariadb - ['[CVE-2026-44169](https://nvd.nist.gov/vuln/detail/CVE-2026-44169)']
  
nodejs - ['[BDSA-2026-15670](https://nvd.nist.gov/vuln/detail/BDSA-2026-15670)', '[BDSA-2026-15683](https://nvd.nist.gov/vuln/detail/BDSA-2026-15683)', '[CVE-2026-48937](https://nvd.nist.gov/vuln/detail/CVE-2026-48937)', '[BDSA-2026-15671](https://nvd.nist.gov/vuln/detail/BDSA-2026-15671)']

### Low
  
nodejs - ['[CVE-2026-48617](https://nvd.nist.gov/vuln/detail/CVE-2026-48617)', '[CVE-2026-48931](https://nvd.nist.gov/vuln/detail/CVE-2026-48931)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-esx', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-esx-6.1.175-12.ph5.x86_64.rpm | size : 17M , sha256 : 03a21799f06c41ec3f5be856e3cfedd6f8db4d3a0a6363dac2e52ee3771eb8fb , build time : Wed, 24 Jun 2026 17:49:24 UTC
  
linux-esx-devel-6.1.175-12.ph5.x86_64.rpm | size : 12M , sha256 : 8902bb9d713ae60853ea3666c8961e705085be4ac7e6ba7ce94fb4394b4a9c45 , build time : Wed, 24 Jun 2026 17:49:24 UTC
  
linux-esx-docs-6.1.175-12.ph5.x86_64.rpm | size : 9.3M , sha256 : fa940db56317dd106ca6c707c762112f91e2cd470b0367adbcf25007ec58af0a , build time : Wed, 24 Jun 2026 17:49:24 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-10.0601175012.ph5.x86_64.rpm | size : 232K , sha256 : fbbac537b1f6b9ebd3b1eb8cd10365dfa014e575d9705c13668586e13c090369 , build time : Wed, 24 Jun 2026 18:19:33 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-10.0601175012.ph5.x86_64.rpm | size : 12K , sha256 : 5e3c6bcf5c6488c7df675bc4af75fcb60163b0e01f47c98f75e921750f12848c , build time : Wed, 24 Jun 2026 18:19:33 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-9.0601175012.ph5.x86_64.rpm | size : 96K , sha256 : 846394bcfe554f8de01a9e6dcbfad0627889d3a37143c67b99b4b05ab25905e0 , build time : Wed, 24 Jun 2026 18:19:38 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-9.0601175012.ph5.x86_64.rpm | size : 12K , sha256 : cbbfd013449872b420c3058c053caeae1c6680a8c75cbe61c8f12b1c1e6d625a , build time : Wed, 24 Jun 2026 18:19:38 UTC
  
linux-esx-drivers-intel-ice-1.13.7-9.0601175012.ph5.x86_64.rpm | size : 456K , sha256 : a2fe7c38f510b04af31ae4949d9383dac55c628b27aa31a496a65251ef945f18 , build time : Wed, 24 Jun 2026 18:19:43 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-9.0601175012.ph5.x86_64.rpm | size : 12K , sha256 : 532b5da58e9e672ae890ce3df156c5f8c42446559e618f2ac14a360e51129d8d , build time : Wed, 24 Jun 2026 18:19:43 UTC
  
mariadb-11.8.8-1.ph5.x86_64.rpm | size : 36M , sha256 : ad505f6dc2e04d5c6af31d1ef1ad60df7780ae30e6b8a38be4adf72165aa4c40 , build time : Wed, 24 Jun 2026 20:24:08 UTC
  
mariadb-devel-11.8.8-1.ph5.x86_64.rpm | size : 1.3M , sha256 : b688c70cc0764c8915e8e744a257c51e76eeb4ba1d58204e9206ed74bf68daec , build time : Wed, 24 Jun 2026 20:24:08 UTC
  
mariadb-errmsg-11.8.8-1.ph5.x86_64.rpm | size : 220K , sha256 : 61eb9d66bae1e9c0a15e6a606606f404d7c7f74a5898b89d2938f4eb37b69bda , build time : Wed, 24 Jun 2026 20:24:08 UTC
  
mariadb-server-11.8.8-1.ph5.x86_64.rpm | size : 21M , sha256 : 174050af81e54014a1517db570c4dee66dc160ea7010a94e1f8ffd8d2c90b232 , build time : Wed, 24 Jun 2026 20:24:08 UTC
  
mariadb-server-galera-11.8.8-1.ph5.x86_64.rpm | size : 20K , sha256 : 97fc80fb07d05dfe46499ebaad5f9f978ea0ec89bbb7095765672fa143a2614f , build time : Wed, 24 Jun 2026 20:24:08 UTC
  
nodejs-24.17.0-1.ph5.x86_64.rpm | size : 22M , sha256 : d91e4f77b85dcb162a11876c8f1884b301621a9fc46578003af5a3c7c17eea6b , build time : Wed, 24 Jun 2026 19:03:18 UTC
  
nodejs-devel-24.17.0-1.ph5.x86_64.rpm | size : 268K , sha256 : 8b2122dda960077e59dfee10706c120b7caa1e11857244cc7cf88a3813d5a4d3 , build time : Wed, 24 Jun 2026 19:03:18 UTC
  
linux-6.1.175-11.ph5.x86_64.rpm | size : 46M , sha256 : 6570524c84f9cdd0ec50d924ff3b164467a887b96d27ed33e6555ec3866e5a7d , build time : Wed, 24 Jun 2026 17:49:24 UTC
  
linux-devel-6.1.175-11.ph5.x86_64.rpm | size : 13M , sha256 : 951d99f2445443cc1aa8d2aeb4ca61616ffe96344f04a2bf9f56a5c4ffe24a22 , build time : Wed, 24 Jun 2026 17:49:24 UTC
  
linux-docs-6.1.175-11.ph5.x86_64.rpm | size : 9.3M , sha256 : 3b0b7036dc9014c9bdb6f02e63167e5ba118af8ea30bcbb9e18a11785a3274d5 , build time : Wed, 24 Jun 2026 17:49:24 UTC
  
linux-drivers-gpu-6.1.175-11.ph5.x86_64.rpm | size : 5.2M , sha256 : 445de02a30889ab359ccbc64b53e42129220f7b33ca8d0ebbe0d983fd80ddf78 , build time : Wed, 24 Jun 2026 17:49:24 UTC
  
linux-drivers-intel-i40e-2.22.18-10.0601175011.ph5.x86_64.rpm | size : 264K , sha256 : 5c4a339bd096ff9310d50b993f398ed198b012b92c9afcaee49c8bd70a34e535 , build time : Wed, 24 Jun 2026 18:39:54 UTC
  
linux-drivers-intel-i40e-docs-2.22.18-10.0601175011.ph5.x86_64.rpm | size : 12K , sha256 : fe26ab26de16c592b55ba5c58b086ff59c35124d095ab15f1cf2202701b817f4 , build time : Wed, 24 Jun 2026 18:39:54 UTC
  
linux-drivers-intel-iavf-4.9.5-9.0601175011.ph5.x86_64.rpm | size : 108K , sha256 : 4539c0d34900cbff3d97c044e35c4ddd1f2a39aeda86cddcb3819b7b6c7d8830 , build time : Wed, 24 Jun 2026 18:40:12 UTC
  
linux-drivers-intel-iavf-docs-4.9.5-9.0601175011.ph5.x86_64.rpm | size : 12K , sha256 : 6b8b1275aca0d408ac6dcd10f64dbd853e1788da481e87f70f614b46e81ae143 , build time : Wed, 24 Jun 2026 18:40:12 UTC
  
linux-drivers-intel-ice-1.13.7-9.0601175011.ph5.x86_64.rpm | size : 528K , sha256 : ef80732cdce77ba80376d2d31f972bab58274de8e1ea30572ee8c19168deb18e , build time : Wed, 24 Jun 2026 18:39:46 UTC
  
linux-drivers-intel-ice-docs-1.13.7-9.0601175011.ph5.x86_64.rpm | size : 12K , sha256 : 7ae43ed5cae3c2eb88e04e0b1adad7ca11e23b696b974ab8843e4b3cb84fb696 , build time : Wed, 24 Jun 2026 18:39:46 UTC
  
linux-drivers-sound-6.1.175-11.ph5.x86_64.rpm | size : 1020K , sha256 : c78afc081283d2fa352a2ed3fc845195a57fe0d6d26e9eeeaf401d21ab557835 , build time : Wed, 24 Jun 2026 17:49:24 UTC
  
linux-esx-6.1.175-12.ph5.x86_64.rpm | size : 17M , sha256 : 03a21799f06c41ec3f5be856e3cfedd6f8db4d3a0a6363dac2e52ee3771eb8fb , build time : Wed, 24 Jun 2026 17:49:24 UTC
  
linux-esx-devel-6.1.175-12.ph5.x86_64.rpm | size : 12M , sha256 : 8902bb9d713ae60853ea3666c8961e705085be4ac7e6ba7ce94fb4394b4a9c45 , build time : Wed, 24 Jun 2026 17:49:24 UTC
  
linux-esx-docs-6.1.175-12.ph5.x86_64.rpm | size : 9.3M , sha256 : fa940db56317dd106ca6c707c762112f91e2cd470b0367adbcf25007ec58af0a , build time : Wed, 24 Jun 2026 17:49:24 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-10.0601175012.ph5.x86_64.rpm | size : 232K , sha256 : fbbac537b1f6b9ebd3b1eb8cd10365dfa014e575d9705c13668586e13c090369 , build time : Wed, 24 Jun 2026 18:19:33 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-10.0601175012.ph5.x86_64.rpm | size : 12K , sha256 : 5e3c6bcf5c6488c7df675bc4af75fcb60163b0e01f47c98f75e921750f12848c , build time : Wed, 24 Jun 2026 18:19:33 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-9.0601175012.ph5.x86_64.rpm | size : 96K , sha256 : 846394bcfe554f8de01a9e6dcbfad0627889d3a37143c67b99b4b05ab25905e0 , build time : Wed, 24 Jun 2026 18:19:38 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-9.0601175012.ph5.x86_64.rpm | size : 12K , sha256 : cbbfd013449872b420c3058c053caeae1c6680a8c75cbe61c8f12b1c1e6d625a , build time : Wed, 24 Jun 2026 18:19:38 UTC
  
linux-esx-drivers-intel-ice-1.13.7-9.0601175012.ph5.x86_64.rpm | size : 456K , sha256 : a2fe7c38f510b04af31ae4949d9383dac55c628b27aa31a496a65251ef945f18 , build time : Wed, 24 Jun 2026 18:19:43 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-9.0601175012.ph5.x86_64.rpm | size : 12K , sha256 : 532b5da58e9e672ae890ce3df156c5f8c42446559e618f2ac14a360e51129d8d , build time : Wed, 24 Jun 2026 18:19:43 UTC
