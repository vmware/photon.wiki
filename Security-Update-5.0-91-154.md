



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-5.0-91-0154
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2023-11-24
  
Affected Release: 5.0-91

## Details
  
Updates of ['linux-esx', 'wireshark', 'squid', 'vim', 'linux', 'linux-secure', 'linux-rt'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-esx - ['[CVE-2023-2176](https://nvd.nist.gov/vuln/detail/CVE-2023-2176)']
  
wireshark - ['[CVE-2023-6175](https://nvd.nist.gov/vuln/detail/CVE-2023-6175)']
  
squid - ['[CVE-2023-46847](https://nvd.nist.gov/vuln/detail/CVE-2023-46847)', '[CVE-2023-46848](https://nvd.nist.gov/vuln/detail/CVE-2023-46848)', '[CVE-2023-46728](https://nvd.nist.gov/vuln/detail/CVE-2023-46728)', '[CVE-2023-46724](https://nvd.nist.gov/vuln/detail/CVE-2023-46724)', '[CVE-2023-5824](https://nvd.nist.gov/vuln/detail/CVE-2023-5824)']
  
linux - ['[CVE-2023-2176](https://nvd.nist.gov/vuln/detail/CVE-2023-2176)']
  
linux-secure - ['[CVE-2023-2176](https://nvd.nist.gov/vuln/detail/CVE-2023-2176)']
  
linux-rt - ['[CVE-2023-2176](https://nvd.nist.gov/vuln/detail/CVE-2023-2176)']

### Moderate
  
wireshark - ['[CVE-2023-6174](https://nvd.nist.gov/vuln/detail/CVE-2023-6174)']
  
squid - ['[CVE-2023-46846](https://nvd.nist.gov/vuln/detail/CVE-2023-46846)']
  
vim - ['[CVE-2023-48235](https://nvd.nist.gov/vuln/detail/CVE-2023-48235)', '[CVE-2023-48234](https://nvd.nist.gov/vuln/detail/CVE-2023-48234)', '[CVE-2023-48233](https://nvd.nist.gov/vuln/detail/CVE-2023-48233)', '[CVE-2023-48237](https://nvd.nist.gov/vuln/detail/CVE-2023-48237)', '[CVE-2023-48236](https://nvd.nist.gov/vuln/detail/CVE-2023-48236)', '[CVE-2023-48232](https://nvd.nist.gov/vuln/detail/CVE-2023-48232)', '[CVE-2023-48231](https://nvd.nist.gov/vuln/detail/CVE-2023-48231)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-esx', 'linux', 'linux-secure', 'linux-rt'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-esx-6.1.62-5.ph5.x86_64.rpm | size : 17M , sha256 : b8b54fc706e06e09e4c4d2db8b38f35e9aea8350d327f2b85154cc180eab1b57 , build time : Fri, 24 Nov 2023 04:32:44 UTC
  
linux-esx-devel-6.1.62-5.ph5.x86_64.rpm | size : 12M , sha256 : e67b88e3e35c3bd35ed1ae709350107252c0035c586d9f1307c62821d53372e7 , build time : Fri, 24 Nov 2023 02:42:52 UTC
  
linux-esx-docs-6.1.62-5.ph5.x86_64.rpm | size : 9.3M , sha256 : 30ae4425f9b6ede8157679a7649358aaa8617a7c453d1033025e0b3b41075d91 , build time : Fri, 24 Nov 2023 02:42:52 UTC
  
wireshark-4.0.11-1.ph5.x86_64.rpm | size : 26M , sha256 : cb02ab7b838f704bc08bf19df0520e3e9fbf20a3c22729f16638b4c8faf79d79 , build time : Fri, 24 Nov 2023 02:42:55 UTC
  
wireshark-devel-4.0.11-1.ph5.x86_64.rpm | size : 928K , sha256 : 69ffb9b361facb655fc2b70c8cdd045f8ca035007f833e8d562a2d79e2c4397d , build time : Fri, 24 Nov 2023 02:42:55 UTC
  
squid-6.5-1.ph5.x86_64.rpm | size : 3.2M , sha256 : f2c12bce86e57f58e94f866964612499c2f22a39de133c04172d9e08ba50e905 , build time : Fri, 24 Nov 2023 02:42:55 UTC
  
vim-9.0.2112-1.ph5.x86_64.rpm | size : 1.7M , sha256 : b30dbcb15b3d0fc5c4712744cef979aeca5f66399c297611bc45940c21d0d98d , build time : Fri, 24 Nov 2023 02:42:42 UTC
  
vim-extra-9.0.2112-1.ph5.x86_64.rpm | size : 7.5M , sha256 : 29fed5ba15af4c4a50c29e7fbe22c7bf6c6eabfff97e5e5e6c90b77b2e4ef6ff , build time : Fri, 24 Nov 2023 02:42:42 UTC
  
linux-6.1.62-4.ph5.x86_64.rpm | size : 36M , sha256 : 0fb18de20b4a7761df3f6e8417fc2d404ac6f1b9fad32034fb32c370ff29ec32 , build time : Fri, 24 Nov 2023 04:31:46 UTC
  
linux-devel-6.1.62-4.ph5.x86_64.rpm | size : 12M , sha256 : 7800aabeae268de269fd08c39bbbb754082fc0249908ccb5bc93bdad6700132f , build time : Fri, 24 Nov 2023 02:42:57 UTC
  
linux-docs-6.1.62-4.ph5.x86_64.rpm | size : 9.3M , sha256 : ea239731e9fe7fe72308bbd68ad59a974cd4632b7da9b47a1e5351d070881315 , build time : Fri, 24 Nov 2023 02:42:57 UTC
  
linux-drivers-gpu-6.1.62-4.ph5.x86_64.rpm | size : 4.8M , sha256 : 1387d48cc0c654e86b71faf1912ac85622de4f1ad0e0035dca23e0d7d8700cd1 , build time : Fri, 24 Nov 2023 02:42:57 UTC
  
linux-drivers-sound-6.1.62-4.ph5.x86_64.rpm | size : 724K , sha256 : f668f3b4c2c28d8a036e743f8b131689f3258eeb0659ceaabe7152d6d2ffd682 , build time : Fri, 24 Nov 2023 02:42:57 UTC
  
linux-esx-6.1.62-5.ph5.x86_64.rpm | size : 17M , sha256 : b8b54fc706e06e09e4c4d2db8b38f35e9aea8350d327f2b85154cc180eab1b57 , build time : Fri, 24 Nov 2023 04:32:44 UTC
  
linux-esx-devel-6.1.62-5.ph5.x86_64.rpm | size : 12M , sha256 : e67b88e3e35c3bd35ed1ae709350107252c0035c586d9f1307c62821d53372e7 , build time : Fri, 24 Nov 2023 02:42:52 UTC
  
linux-esx-docs-6.1.62-5.ph5.x86_64.rpm | size : 9.3M , sha256 : 30ae4425f9b6ede8157679a7649358aaa8617a7c453d1033025e0b3b41075d91 , build time : Fri, 24 Nov 2023 02:42:52 UTC
  
linux-python3-perf-6.1.62-4.ph5.x86_64.rpm | size : 200K , sha256 : 3c518fd6d2f9c08110948365310347ed252e1d2c3f873cc3459037f2536e3233 , build time : Fri, 24 Nov 2023 02:42:57 UTC
  
linux-rt-6.1.62-4.ph5.x86_64.rpm | size : 34M , sha256 : db634ba40e4b872ef9ba710c0d9cb07f3978015d1b5c8825e902c3c85b534a92 , build time : Fri, 24 Nov 2023 04:32:21 UTC
  
linux-rt-devel-6.1.62-4.ph5.x86_64.rpm | size : 12M , sha256 : 7c89d67cad95c8fe4f5d289a5854e633392c4e4398d669bef8524f3b27295357 , build time : Fri, 24 Nov 2023 02:42:57 UTC
  
linux-rt-docs-6.1.62-4.ph5.x86_64.rpm | size : 9.2M , sha256 : 390c8fb1df3ce4f900dbb63731581fa063c1612fe5e89d2253b9f6f56bec8912 , build time : Fri, 24 Nov 2023 02:42:57 UTC
  
linux-secure-6.1.62-4.ph5.x86_64.rpm | size : 30M , sha256 : 043883e12ff4abf4cd519d0343b186b2f32f022ddd4b1ca6e323db32b58c71c8 , build time : Fri, 24 Nov 2023 04:32:41 UTC
  
linux-secure-devel-6.1.62-4.ph5.x86_64.rpm | size : 12M , sha256 : ecc8e770af38edb2eca121cac04061b945005515d4ec0917fba42718e6c6b5ec , build time : Fri, 24 Nov 2023 02:42:52 UTC
  
linux-secure-docs-6.1.62-4.ph5.x86_64.rpm | size : 9.3M , sha256 : 70e4ca186caf1064cb53a8357f49f877f958b66e30823f73b6f894b4c5023003 , build time : Fri, 24 Nov 2023 02:42:52 UTC
  
linux-tools-6.1.62-4.ph5.x86_64.rpm | size : 2.2M , sha256 : ac2dd0676e221e79018135d937eb0bef461d45ce69158d3917dd781b78302465 , build time : Fri, 24 Nov 2023 02:42:57 UTC
  
linux-secure-6.1.62-4.ph5.x86_64.rpm | size : 30M , sha256 : 043883e12ff4abf4cd519d0343b186b2f32f022ddd4b1ca6e323db32b58c71c8 , build time : Fri, 24 Nov 2023 04:32:41 UTC
  
linux-secure-devel-6.1.62-4.ph5.x86_64.rpm | size : 12M , sha256 : ecc8e770af38edb2eca121cac04061b945005515d4ec0917fba42718e6c6b5ec , build time : Fri, 24 Nov 2023 02:42:52 UTC
  
linux-secure-docs-6.1.62-4.ph5.x86_64.rpm | size : 9.3M , sha256 : 70e4ca186caf1064cb53a8357f49f877f958b66e30823f73b6f894b4c5023003 , build time : Fri, 24 Nov 2023 02:42:52 UTC
  
linux-rt-6.1.62-4.ph5.x86_64.rpm | size : 34M , sha256 : db634ba40e4b872ef9ba710c0d9cb07f3978015d1b5c8825e902c3c85b534a92 , build time : Fri, 24 Nov 2023 04:32:21 UTC
  
linux-rt-devel-6.1.62-4.ph5.x86_64.rpm | size : 12M , sha256 : 7c89d67cad95c8fe4f5d289a5854e633392c4e4398d669bef8524f3b27295357 , build time : Fri, 24 Nov 2023 02:42:57 UTC
  
linux-rt-docs-6.1.62-4.ph5.x86_64.rpm | size : 9.2M , sha256 : 390c8fb1df3ce4f900dbb63731581fa063c1612fe5e89d2253b9f6f56bec8912 , build time : Fri, 24 Nov 2023 02:42:57 UTC
