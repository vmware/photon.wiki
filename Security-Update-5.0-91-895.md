



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-91-0895

Type            : Security

Severity        : ['Critical', 'Important', 'Moderate', 'Low']

Issue date      : 2026-06-25

Affected Release: 5.0-91

## Details

Updates of ['nodejs', 'linux', 'mariadb', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Critical

nodejs - ['[BDSA-2026-15681](https://nvd.nist.gov/vuln/detail/BDSA-2026-15681)']

mariadb - ['[CVE-2026-49261](https://nvd.nist.gov/vuln/detail/CVE-2026-49261)']

### Important

nodejs - ['[CVE-2026-48617](https://nvd.nist.gov/vuln/detail/CVE-2026-48617)', '[BDSA-2026-15673](https://nvd.nist.gov/vuln/detail/BDSA-2026-15673)', '[BDSA-2026-15682](https://nvd.nist.gov/vuln/detail/BDSA-2026-15682)', '[CVE-2026-48937](https://nvd.nist.gov/vuln/detail/CVE-2026-48937)', '[BDSA-2026-15677](https://nvd.nist.gov/vuln/detail/BDSA-2026-15677)']

linux - ['[CVE-2026-53232](https://nvd.nist.gov/vuln/detail/CVE-2026-53232)', '[CVE-2026-46320](https://nvd.nist.gov/vuln/detail/CVE-2026-46320)', '[CVE-2026-43303](https://nvd.nist.gov/vuln/detail/CVE-2026-43303)', '[CVE-2026-31675](https://nvd.nist.gov/vuln/detail/CVE-2026-31675)', '[CVE-2026-31663](https://nvd.nist.gov/vuln/detail/CVE-2026-31663)']

mariadb - ['[CVE-2026-48165](https://nvd.nist.gov/vuln/detail/CVE-2026-48165)', '[CVE-2026-48163](https://nvd.nist.gov/vuln/detail/CVE-2026-48163)']

linux-esx - ['[CVE-2026-53232](https://nvd.nist.gov/vuln/detail/CVE-2026-53232)', '[CVE-2026-46320](https://nvd.nist.gov/vuln/detail/CVE-2026-46320)', '[CVE-2026-31675](https://nvd.nist.gov/vuln/detail/CVE-2026-31675)', '[CVE-2026-31663](https://nvd.nist.gov/vuln/detail/CVE-2026-31663)']

### Moderate

nodejs - ['[BDSA-2026-15670](https://nvd.nist.gov/vuln/detail/BDSA-2026-15670)', '[BDSA-2026-15671](https://nvd.nist.gov/vuln/detail/BDSA-2026-15671)', '[BDSA-2026-15683](https://nvd.nist.gov/vuln/detail/BDSA-2026-15683)']

linux - ['[CVE-2026-23247](https://nvd.nist.gov/vuln/detail/CVE-2026-23247)', '[CVE-2026-45930](https://nvd.nist.gov/vuln/detail/CVE-2026-45930)', '[CVE-2026-23346](https://nvd.nist.gov/vuln/detail/CVE-2026-23346)', '[CVE-2025-68768](https://nvd.nist.gov/vuln/detail/CVE-2025-68768)']

mariadb - ['[CVE-2026-44169](https://nvd.nist.gov/vuln/detail/CVE-2026-44169)']

linux-esx - ['[CVE-2026-23247](https://nvd.nist.gov/vuln/detail/CVE-2026-23247)', '[CVE-2026-45930](https://nvd.nist.gov/vuln/detail/CVE-2026-45930)', '[CVE-2026-23346](https://nvd.nist.gov/vuln/detail/CVE-2026-23346)', '[CVE-2025-68768](https://nvd.nist.gov/vuln/detail/CVE-2025-68768)']

### Low

nodejs - ['[CVE-2026-48931](https://nvd.nist.gov/vuln/detail/CVE-2026-48931)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information

nodejs-24.17.0-1.ph5.x86_64.rpm | size : 22M , sha256 : d91e4f77b85dcb162a11876c8f1884b301621a9fc46578003af5a3c7c17eea6b , build time : Wed, 24 Jun 2026 19:03:18 UTC

nodejs-devel-24.17.0-1.ph5.x86_64.rpm | size : 268K , sha256 : 8b2122dda960077e59dfee10706c120b7caa1e11857244cc7cf88a3813d5a4d3 , build time : Wed, 24 Jun 2026 19:03:18 UTC

linux-6.1.175-11.ph5.x86_64.rpm | size : 46M , sha256 : 6570524c84f9cdd0ec50d924ff3b164467a887b96d27ed33e6555ec3866e5a7d , build time : Wed, 24 Jun 2026 17:49:24 UTC

linux-6.12.94-1.ph5.x86_64.rpm | size : 52M , sha256 : 8b88fc528dc5c432e08a57a51a4971995ba44f408bbbaa86098633503d4aba72 , build time : Wed, 24 Jun 2026 20:57:23 UTC

linux-devel-6.1.175-11.ph5.x86_64.rpm | size : 13M , sha256 : 951d99f2445443cc1aa8d2aeb4ca61616ffe96344f04a2bf9f56a5c4ffe24a22 , build time : Wed, 24 Jun 2026 17:49:24 UTC

linux-devel-6.12.94-1.ph5.x86_64.rpm | size : 14M , sha256 : ac70e78f247388c98c1369cfee480bc6d7075f16006dcb42732ef963ca3bf447 , build time : Wed, 24 Jun 2026 20:57:23 UTC

linux-docs-6.1.175-11.ph5.x86_64.rpm | size : 9.3M , sha256 : 3b0b7036dc9014c9bdb6f02e63167e5ba118af8ea30bcbb9e18a11785a3274d5 , build time : Wed, 24 Jun 2026 17:49:24 UTC

linux-docs-6.12.94-1.ph5.x86_64.rpm | size : 11M , sha256 : 95a27ca97afdf608d35265a3b74a1a6a40df97052ffcd3796468b467c5b904ad , build time : Wed, 24 Jun 2026 20:57:23 UTC

linux-drivers-gpu-6.1.175-11.ph5.x86_64.rpm | size : 5.2M , sha256 : 445de02a30889ab359ccbc64b53e42129220f7b33ca8d0ebbe0d983fd80ddf78 , build time : Wed, 24 Jun 2026 17:49:24 UTC

linux-drivers-gpu-6.12.94-1.ph5.x86_64.rpm | size : 7.8M , sha256 : 35663e0fde30351709647db3618f46af2e3810a5a6c134e12c5e84b66f6135ab , build time : Wed, 24 Jun 2026 20:57:23 UTC

linux-drivers-sound-6.1.175-11.ph5.x86_64.rpm | size : 1020K , sha256 : c78afc081283d2fa352a2ed3fc845195a57fe0d6d26e9eeeaf401d21ab557835 , build time : Wed, 24 Jun 2026 17:49:24 UTC

linux-drivers-sound-6.12.94-1.ph5.x86_64.rpm | size : 972K , sha256 : d8c316420f70b08d8656ed6e853c0083e9a1658094f9281b6f748e34be9755bc , build time : Wed, 24 Jun 2026 20:57:23 UTC

linux-esx-6.12.94-1.ph5.x86_64.rpm | size : 19M , sha256 : 8bbf77e2011487507ffce6b3f9a722427a6d452a95c91ae9246bca0b32335249 , build time : Wed, 24 Jun 2026 20:57:25 UTC

linux-esx-devel-6.12.94-1.ph5.x86_64.rpm | size : 13M , sha256 : 4d9b9902fcfde1b5bba99b19e241a17367c062556f586480f9a87466d52bb2e8 , build time : Wed, 24 Jun 2026 20:57:25 UTC

linux-esx-docs-6.12.94-1.ph5.x86_64.rpm | size : 11M , sha256 : 9c0b622a24b410b7e48e791cd3efc9c867be542ca973f50a71937611536fc460 , build time : Wed, 24 Jun 2026 20:57:25 UTC

linux-python3-perf-6.12.94-1.ph5.x86_64.rpm | size : 1.7M , sha256 : 35ba5593a84fcb7f47eb6c8e5b928b4764a15e79dcfa8f6822c0775d481c4504 , build time : Wed, 24 Jun 2026 20:57:23 UTC

linux-tools-6.12.94-1.ph5.x86_64.rpm | size : 2.4M , sha256 : a607d581f8d8e9238f2f2a0cffe2066e13b21e92a877a0c08626dd3bc6464385 , build time : Wed, 24 Jun 2026 20:57:23 UTC

mariadb-11.8.8-1.ph5.x86_64.rpm | size : 36M , sha256 : ad505f6dc2e04d5c6af31d1ef1ad60df7780ae30e6b8a38be4adf72165aa4c40 , build time : Wed, 24 Jun 2026 20:24:08 UTC

mariadb-devel-11.8.8-1.ph5.x86_64.rpm | size : 1.3M , sha256 : b688c70cc0764c8915e8e744a257c51e76eeb4ba1d58204e9206ed74bf68daec , build time : Wed, 24 Jun 2026 20:24:08 UTC

mariadb-errmsg-11.8.8-1.ph5.x86_64.rpm | size : 220K , sha256 : 61eb9d66bae1e9c0a15e6a606606f404d7c7f74a5898b89d2938f4eb37b69bda , build time : Wed, 24 Jun 2026 20:24:08 UTC

mariadb-server-11.8.8-1.ph5.x86_64.rpm | size : 21M , sha256 : 174050af81e54014a1517db570c4dee66dc160ea7010a94e1f8ffd8d2c90b232 , build time : Wed, 24 Jun 2026 20:24:08 UTC

mariadb-server-galera-11.8.8-1.ph5.x86_64.rpm | size : 20K , sha256 : 97fc80fb07d05dfe46499ebaad5f9f978ea0ec89bbb7095765672fa143a2614f , build time : Wed, 24 Jun 2026 20:24:08 UTC

linux-esx-6.1.175-12.ph5.x86_64.rpm | size : 17M , sha256 : 03a21799f06c41ec3f5be856e3cfedd6f8db4d3a0a6363dac2e52ee3771eb8fb , build time : Wed, 24 Jun 2026 17:49:24 UTC

linux-esx-6.12.94-1.ph5.x86_64.rpm | size : 19M , sha256 : 8bbf77e2011487507ffce6b3f9a722427a6d452a95c91ae9246bca0b32335249 , build time : Wed, 24 Jun 2026 20:57:25 UTC

linux-esx-devel-6.1.175-12.ph5.x86_64.rpm | size : 12M , sha256 : 8902bb9d713ae60853ea3666c8961e705085be4ac7e6ba7ce94fb4394b4a9c45 , build time : Wed, 24 Jun 2026 17:49:24 UTC

linux-esx-devel-6.12.94-1.ph5.x86_64.rpm | size : 13M , sha256 : 4d9b9902fcfde1b5bba99b19e241a17367c062556f586480f9a87466d52bb2e8 , build time : Wed, 24 Jun 2026 20:57:25 UTC

linux-esx-docs-6.1.175-12.ph5.x86_64.rpm | size : 9.3M , sha256 : fa940db56317dd106ca6c707c762112f91e2cd470b0367adbcf25007ec58af0a , build time : Wed, 24 Jun 2026 17:49:24 UTC

linux-esx-docs-6.12.94-1.ph5.x86_64.rpm | size : 11M , sha256 : 9c0b622a24b410b7e48e791cd3efc9c867be542ca973f50a71937611536fc460 , build time : Wed, 24 Jun 2026 20:57:25 UTC
