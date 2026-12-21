



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-91-0895

Type            : Security

Severity        : ['Critical', 'Important', 'Moderate', 'Low']

Issue date      : 2026-06-25

Affected Release: 5.0-91

## Details

Updates of ['linux', 'linux-esx', 'mariadb', 'nodejs'] packages of Photon OS have been released.
## Affected Packages

### Critical

mariadb - ['[CVE-2026-49261](https://nvd.nist.gov/vuln/detail/CVE-2026-49261)']

nodejs - ['BDSA-2026-15681']

### Important

linux - ['[CVE-2026-31675](https://nvd.nist.gov/vuln/detail/CVE-2026-31675)']

linux-esx - ['[CVE-2026-31675](https://nvd.nist.gov/vuln/detail/CVE-2026-31675)']

mariadb - ['[CVE-2026-48163](https://nvd.nist.gov/vuln/detail/CVE-2026-48163)', '[CVE-2026-48165](https://nvd.nist.gov/vuln/detail/CVE-2026-48165)']

nodejs - ['BDSA-2026-15673', 'BDSA-2026-15677', 'BDSA-2026-15682', '[CVE-2026-48617](https://nvd.nist.gov/vuln/detail/CVE-2026-48617)', '[CVE-2026-48937](https://nvd.nist.gov/vuln/detail/CVE-2026-48937)']

### Moderate

mariadb - ['[CVE-2026-44169](https://nvd.nist.gov/vuln/detail/CVE-2026-44169)']

nodejs - ['BDSA-2026-15670', 'BDSA-2026-15671', 'BDSA-2026-15683']

### Low

nodejs - ['[CVE-2026-48931](https://nvd.nist.gov/vuln/detail/CVE-2026-48931)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information

linux-6.1.175-11.ph5.x86_64.rpm | size : 46M , sha256 : 6570524c84f9cdd0ec50d924ff3b164467a887b96d27ed33e6555ec3866e5a7d , build time : Wed, 24 Jun 2026 17:49:24 UTC

linux-devel-6.1.175-11.ph5.x86_64.rpm | size : 13M , sha256 : 951d99f2445443cc1aa8d2aeb4ca61616ffe96344f04a2bf9f56a5c4ffe24a22 , build time : Wed, 24 Jun 2026 17:49:24 UTC

linux-docs-6.1.175-11.ph5.x86_64.rpm | size : 9.3M , sha256 : 3b0b7036dc9014c9bdb6f02e63167e5ba118af8ea30bcbb9e18a11785a3274d5 , build time : Wed, 24 Jun 2026 17:49:24 UTC

linux-drivers-gpu-6.1.175-11.ph5.x86_64.rpm | size : 5.2M , sha256 : 445de02a30889ab359ccbc64b53e42129220f7b33ca8d0ebbe0d983fd80ddf78 , build time : Wed, 24 Jun 2026 17:49:24 UTC

linux-drivers-sound-6.1.175-11.ph5.x86_64.rpm | size : 1020K , sha256 : c78afc081283d2fa352a2ed3fc845195a57fe0d6d26e9eeeaf401d21ab557835 , build time : Wed, 24 Jun 2026 17:49:24 UTC

linux-esx-6.1.175-12.ph5.x86_64.rpm | size : 17M , sha256 : 03a21799f06c41ec3f5be856e3cfedd6f8db4d3a0a6363dac2e52ee3771eb8fb , build time : Wed, 24 Jun 2026 17:49:24 UTC

linux-esx-devel-6.1.175-12.ph5.x86_64.rpm | size : 12M , sha256 : 8902bb9d713ae60853ea3666c8961e705085be4ac7e6ba7ce94fb4394b4a9c45 , build time : Wed, 24 Jun 2026 17:49:24 UTC

linux-esx-docs-6.1.175-12.ph5.x86_64.rpm | size : 9.3M , sha256 : fa940db56317dd106ca6c707c762112f91e2cd470b0367adbcf25007ec58af0a , build time : Wed, 24 Jun 2026 17:49:24 UTC

mariadb-11.8.8-1.ph5.x86_64.rpm | size : 36M , sha256 : ad505f6dc2e04d5c6af31d1ef1ad60df7780ae30e6b8a38be4adf72165aa4c40 , build time : Wed, 24 Jun 2026 20:24:08 UTC

mariadb-devel-11.8.8-1.ph5.x86_64.rpm | size : 1.3M , sha256 : b688c70cc0764c8915e8e744a257c51e76eeb4ba1d58204e9206ed74bf68daec , build time : Wed, 24 Jun 2026 20:24:08 UTC

mariadb-errmsg-11.8.8-1.ph5.x86_64.rpm | size : 220K , sha256 : 61eb9d66bae1e9c0a15e6a606606f404d7c7f74a5898b89d2938f4eb37b69bda , build time : Wed, 24 Jun 2026 20:24:08 UTC

mariadb-server-11.8.8-1.ph5.x86_64.rpm | size : 21M , sha256 : 174050af81e54014a1517db570c4dee66dc160ea7010a94e1f8ffd8d2c90b232 , build time : Wed, 24 Jun 2026 20:24:08 UTC

mariadb-server-galera-11.8.8-1.ph5.x86_64.rpm | size : 20K , sha256 : 97fc80fb07d05dfe46499ebaad5f9f978ea0ec89bbb7095765672fa143a2614f , build time : Wed, 24 Jun 2026 20:24:08 UTC

nodejs-24.17.0-1.ph5.x86_64.rpm | size : 22M , sha256 : d91e4f77b85dcb162a11876c8f1884b301621a9fc46578003af5a3c7c17eea6b , build time : Wed, 24 Jun 2026 19:03:18 UTC

nodejs-devel-24.17.0-1.ph5.x86_64.rpm | size : 268K , sha256 : 8b2122dda960077e59dfee10706c120b7caa1e11857244cc7cf88a3813d5a4d3 , build time : Wed, 24 Jun 2026 19:03:18 UTC
