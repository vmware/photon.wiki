



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-0399
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2021-09-28
  
Affected Release: 2.0

## Details
  
Updates of ['linux-aws', 'linux-secure', 'linux-esx', 'linux', 'httpd'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
httpd - ['[CVE-2021-40438](https://nvd.nist.gov/vuln/detail/CVE-2021-40438)']

### Important
  
linux-aws - ['[CVE-2021-3653](https://nvd.nist.gov/vuln/detail/CVE-2021-3653)', 
'[CVE-2021-40490](https://nvd.nist.gov/vuln/detail/CVE-2021-40490)', 
'[CVE-2020-3702](https://nvd.nist.gov/vuln/detail/CVE-2020-3702)']
  
linux-secure - ['[CVE-2021-3653](https://nvd.nist.gov/vuln/detail/CVE-2021-3653)', 
'[CVE-2021-40490](https://nvd.nist.gov/vuln/detail/CVE-2021-40490)', 
'[CVE-2020-3702](https://nvd.nist.gov/vuln/detail/CVE-2020-3702)']
  
linux-esx - ['[CVE-2021-3653](https://nvd.nist.gov/vuln/detail/CVE-2021-3653)', 
'[CVE-2021-40490](https://nvd.nist.gov/vuln/detail/CVE-2021-40490)', 
'[CVE-2020-3702](https://nvd.nist.gov/vuln/detail/CVE-2020-3702)']
  
linux - ['[CVE-2021-3653](https://nvd.nist.gov/vuln/detail/CVE-2021-3653)', 
'[CVE-2021-40490](https://nvd.nist.gov/vuln/detail/CVE-2021-40490)', 
'[CVE-2020-3702](https://nvd.nist.gov/vuln/detail/CVE-2020-3702)', 
'[CVE-2021-42008](https://nvd.nist.gov/vuln/detail/CVE-2021-42008)']
  
httpd - ['[CVE-2021-36160](https://nvd.nist.gov/vuln/detail/CVE-2021-36160)', 
'[CVE-2021-34798](https://nvd.nist.gov/vuln/detail/CVE-2021-34798)']

### Moderate
  
linux-aws - ['[CVE-2020-35513](https://nvd.nist.gov/vuln/detail/CVE-2020-35513)', 
'[CVE-2020-36311](https://nvd.nist.gov/vuln/detail/CVE-2020-36311)', 
'[CVE-2020-36310](https://nvd.nist.gov/vuln/detail/CVE-2020-36310)', 
'[CVE-2020-14385](https://nvd.nist.gov/vuln/detail/CVE-2020-14385)', 
'[CVE-2020-10781](https://nvd.nist.gov/vuln/detail/CVE-2020-10781)', 
'[CVE-2021-38204](https://nvd.nist.gov/vuln/detail/CVE-2021-38204)', 
'[CVE-2020-26541](https://nvd.nist.gov/vuln/detail/CVE-2020-26541)']
  
linux-secure - ['[CVE-2020-35513](https://nvd.nist.gov/vuln/detail/CVE-2020-35513)', 
'[CVE-2020-36311](https://nvd.nist.gov/vuln/detail/CVE-2020-36311)', 
'[CVE-2020-36310](https://nvd.nist.gov/vuln/detail/CVE-2020-36310)', 
'[CVE-2020-14385](https://nvd.nist.gov/vuln/detail/CVE-2020-14385)', 
'[CVE-2020-10781](https://nvd.nist.gov/vuln/detail/CVE-2020-10781)', 
'[CVE-2021-38204](https://nvd.nist.gov/vuln/detail/CVE-2021-38204)', 
'[CVE-2020-26541](https://nvd.nist.gov/vuln/detail/CVE-2020-26541)']
  
linux-esx - ['[CVE-2020-35513](https://nvd.nist.gov/vuln/detail/CVE-2020-35513)', 
'[CVE-2020-36311](https://nvd.nist.gov/vuln/detail/CVE-2020-36311)', 
'[CVE-2020-36310](https://nvd.nist.gov/vuln/detail/CVE-2020-36310)', 
'[CVE-2020-14385](https://nvd.nist.gov/vuln/detail/CVE-2020-14385)', 
'[CVE-2020-10781](https://nvd.nist.gov/vuln/detail/CVE-2020-10781)', 
'[CVE-2021-38204](https://nvd.nist.gov/vuln/detail/CVE-2021-38204)', 
'[CVE-2020-26541](https://nvd.nist.gov/vuln/detail/CVE-2020-26541)']
  
linux - ['[CVE-2020-35513](https://nvd.nist.gov/vuln/detail/CVE-2020-35513)', 
'[CVE-2020-36311](https://nvd.nist.gov/vuln/detail/CVE-2020-36311)', 
'[CVE-2020-36310](https://nvd.nist.gov/vuln/detail/CVE-2020-36310)', 
'[CVE-2020-14385](https://nvd.nist.gov/vuln/detail/CVE-2020-14385)', 
'[CVE-2020-10781](https://nvd.nist.gov/vuln/detail/CVE-2020-10781)', 
'[CVE-2021-38204](https://nvd.nist.gov/vuln/detail/CVE-2021-38204)', 
'[CVE-2020-26541](https://nvd.nist.gov/vuln/detail/CVE-2020-26541)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-aws', 'linux-secure', 'linux-esx', 'linux'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
linux-aws-oprofile-4.9.283-1.ph2.x86_64.rpm | size : 40K , sha256 : 
44760ddcc6827a95f317498e67e9110cb14a409674d007482bf4a2d98aa96df6 , build time : Fri, 01 Oct 2021 03:49:10 UTC
  
linux-aws-4.9.283-1.ph2.x86_64.rpm | size : 16M , sha256 : 
3e98e882a0c2bfddbb0c67fb9e327c7045bfbd935b5ba499fcfd3a3037ae1410 , build time : Fri, 01 Oct 2021 03:49:10 UTC
  
linux-aws-drivers-gpu-4.9.283-1.ph2.x86_64.rpm | size : 1.4M , sha256 : 
e62c4e77dff9c1e601a8ace4455bd8ff87ba9cf95df4734b84b22ac6c08ba158 , build time : Fri, 01 Oct 2021 03:49:10 UTC
  
linux-aws-devel-4.9.283-1.ph2.x86_64.rpm | size : 12M , sha256 : 
3a0975edcda9b4dc165f5ef7d459d6f36591bea21021abea4c7db10c02cf74cb , build time : Fri, 01 Oct 2021 03:49:10 UTC
  
linux-aws-sound-4.9.283-1.ph2.x86_64.rpm | size : 248K , sha256 : 
f7813ad2829c383b1abd0e7320d4ebc3fc7285f9d17fd54f2c9040f9f1bab7f3 , build time : Fri, 01 Oct 2021 03:49:10 UTC
  
linux-aws-docs-4.9.283-1.ph2.x86_64.rpm | size : 7.4M , sha256 : 
4a013f9adace39184f5498e6038614cc777681c2a50af9a445d75df0646a72c6 , build time : Fri, 01 Oct 2021 03:49:10 UTC
  
linux-aws-oprofile-4.9.283-1.ph2.x86_64.rpm | size : 40K , sha256 : 
44760ddcc6827a95f317498e67e9110cb14a409674d007482bf4a2d98aa96df6 , build time : Fri, 01 Oct 2021 03:49:10 UTC
  
linux-aws-4.9.283-1.ph2.x86_64.rpm | size : 16M , sha256 : 
3e98e882a0c2bfddbb0c67fb9e327c7045bfbd935b5ba499fcfd3a3037ae1410 , build time : Fri, 01 Oct 2021 03:49:10 UTC
  
linux-aws-drivers-gpu-4.9.283-1.ph2.x86_64.rpm | size : 1.4M , sha256 : 
e62c4e77dff9c1e601a8ace4455bd8ff87ba9cf95df4734b84b22ac6c08ba158 , build time : Fri, 01 Oct 2021 03:49:10 UTC
  
linux-aws-devel-4.9.283-1.ph2.x86_64.rpm | size : 12M , sha256 : 
3a0975edcda9b4dc165f5ef7d459d6f36591bea21021abea4c7db10c02cf74cb , build time : Fri, 01 Oct 2021 03:49:10 UTC
  
linux-aws-sound-4.9.283-1.ph2.x86_64.rpm | size : 248K , sha256 : 
f7813ad2829c383b1abd0e7320d4ebc3fc7285f9d17fd54f2c9040f9f1bab7f3 , build time : Fri, 01 Oct 2021 03:49:10 UTC
  
linux-aws-docs-4.9.283-1.ph2.x86_64.rpm | size : 7.4M , sha256 : 
4a013f9adace39184f5498e6038614cc777681c2a50af9a445d75df0646a72c6 , build time : Fri, 01 Oct 2021 03:49:10 UTC
  
linux-secure-docs-4.9.283-1.ph2.x86_64.rpm | size : 7.5M , sha256 : 
9b82a59aff62c71588c9cde01abcf07482fd36eb32a4742d005b33d26780ae4d , build time : Fri, 01 Oct 2021 03:48:11 UTC
  
linux-secure-lkcm-4.9.283-1.ph2.x86_64.rpm | size : 32K , sha256 : 
e0c554e1f1f47514e05dcf0f13c4dbfa95a9b254e6ec42b428e3a36f777b5820 , build time : Fri, 01 Oct 2021 03:48:11 UTC
  
linux-secure-devel-4.9.283-1.ph2.x86_64.rpm | size : 12M , sha256 : 
e9f3c1361619c00160ab19385a8fce137c1689bbe89d0f855ed815eb0bc43bb1 , build time : Fri, 01 Oct 2021 03:48:11 UTC
  
linux-secure-4.9.283-1.ph2.x86_64.rpm | size : 22M , sha256 : 
a01e24d3a0a909933353a1dae4b8ec01005ef3fcc1e301f9b1a6459d22bff260 , build time : Fri, 01 Oct 2021 05:10:08 UTC
  
linux-secure-docs-4.9.283-1.ph2.x86_64.rpm | size : 7.5M , sha256 : 
9b82a59aff62c71588c9cde01abcf07482fd36eb32a4742d005b33d26780ae4d , build time : Fri, 01 Oct 2021 03:48:11 UTC
  
linux-secure-lkcm-4.9.283-1.ph2.x86_64.rpm | size : 32K , sha256 : 
e0c554e1f1f47514e05dcf0f13c4dbfa95a9b254e6ec42b428e3a36f777b5820 , build time : Fri, 01 Oct 2021 03:48:11 UTC
  
linux-secure-devel-4.9.283-1.ph2.x86_64.rpm | size : 12M , sha256 : 
e9f3c1361619c00160ab19385a8fce137c1689bbe89d0f855ed815eb0bc43bb1 , build time : Fri, 01 Oct 2021 03:48:11 UTC
  
linux-secure-4.9.283-1.ph2.x86_64.rpm | size : 22M , sha256 : 
a01e24d3a0a909933353a1dae4b8ec01005ef3fcc1e301f9b1a6459d22bff260 , build time : Fri, 01 Oct 2021 05:10:08 UTC
  
linux-esx-4.9.283-1.ph2.x86_64.rpm | size : 8.5M , sha256 : 
7c2cdf3a243af51108591d12b551a453cba79ece2cec8ef5e56393ad66cfc91b , build time : Fri, 01 Oct 2021 05:08:43 UTC
  
linux-esx-devel-4.9.283-1.ph2.x86_64.rpm | size : 11M , sha256 : 
3e6197db41429a3d48654be2efb9a37c00b0574f9c640030997981e23402dfdb , build time : Fri, 01 Oct 2021 03:45:28 UTC
  
linux-esx-docs-4.9.283-1.ph2.x86_64.rpm | size : 7.4M , sha256 : 
23cc29d5456cfcc567f3f180b53f681e798c6f42b3164a8c50888512e96733d2 , build time : Fri, 01 Oct 2021 03:45:28 UTC
  
linux-esx-4.9.283-1.ph2.x86_64.rpm | size : 8.5M , sha256 : 
7c2cdf3a243af51108591d12b551a453cba79ece2cec8ef5e56393ad66cfc91b , build time : Fri, 01 Oct 2021 05:08:43 UTC
  
linux-esx-devel-4.9.283-1.ph2.x86_64.rpm | size : 11M , sha256 : 
3e6197db41429a3d48654be2efb9a37c00b0574f9c640030997981e23402dfdb , build time : Fri, 01 Oct 2021 03:45:28 UTC
  
linux-esx-docs-4.9.283-1.ph2.x86_64.rpm | size : 7.4M , sha256 : 
23cc29d5456cfcc567f3f180b53f681e798c6f42b3164a8c50888512e96733d2 , build time : Fri, 01 Oct 2021 03:45:28 UTC
  
linux-aws-oprofile-4.9.283-1.ph2.x86_64.rpm | size : 40K , sha256 : 
44760ddcc6827a95f317498e67e9110cb14a409674d007482bf4a2d98aa96df6 , build time : Fri, 01 Oct 2021 03:49:10 UTC
  
linux-secure-docs-4.9.283-1.ph2.x86_64.rpm | size : 7.5M , sha256 : 
9b82a59aff62c71588c9cde01abcf07482fd36eb32a4742d005b33d26780ae4d , build time : Fri, 01 Oct 2021 03:48:11 UTC
  
linux-docs-4.9.283-1.ph2.x86_64.rpm | size : 7.4M , sha256 : 
9f91bbf338455b943666cd3b8e5c2243d50fe7516441eff6097b411a80bdd384 , build time : Fri, 01 Oct 2021 03:50:43 UTC
  
linux-devel-4.9.283-1.ph2.x86_64.rpm | size : 12M , sha256 : 
6abfa7ecccb1f1d24cbcb0c5e0ea504795843cc94ecbef94fbba196553733b26 , build time : Fri, 01 Oct 2021 03:50:43 UTC
  
linux-aws-docs-4.9.283-1.ph2.x86_64.rpm | size : 7.4M , sha256 : 
4a013f9adace39184f5498e6038614cc777681c2a50af9a445d75df0646a72c6 , build time : Fri, 01 Oct 2021 03:49:10 UTC
  
linux-tools-4.9.283-1.ph2.x86_64.rpm | size : 8.4M , sha256 : 
e92a09d1f8e09e63ac2fcda0305413e2da9108f1e6d8c95fd34904a11d9ab324 , build time : Fri, 01 Oct 2021 03:50:43 UTC
  
linux-sound-4.9.283-1.ph2.x86_64.rpm | size : 256K , sha256 : 
2256da113fc6def23173e57bcb28c3c8d790749fd3caf7cfd78afd426f373043 , build time : Fri, 01 Oct 2021 03:50:43 UTC
  
linux-aws-devel-4.9.283-1.ph2.x86_64.rpm | size : 12M , sha256 : 
3a0975edcda9b4dc165f5ef7d459d6f36591bea21021abea4c7db10c02cf74cb , build time : Fri, 01 Oct 2021 03:49:10 UTC
  
linux-secure-lkcm-4.9.283-1.ph2.x86_64.rpm | size : 32K , sha256 : 
e0c554e1f1f47514e05dcf0f13c4dbfa95a9b254e6ec42b428e3a36f777b5820 , build time : Fri, 01 Oct 2021 03:48:11 UTC
  
linux-esx-4.9.283-1.ph2.x86_64.rpm | size : 8.5M , sha256 : 
7c2cdf3a243af51108591d12b551a453cba79ece2cec8ef5e56393ad66cfc91b , build time : Fri, 01 Oct 2021 05:08:43 UTC
  
linux-secure-devel-4.9.283-1.ph2.x86_64.rpm | size : 12M , sha256 : 
e9f3c1361619c00160ab19385a8fce137c1689bbe89d0f855ed815eb0bc43bb1 , build time : Fri, 01 Oct 2021 03:48:11 UTC
  
linux-api-headers-4.9.283-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
702b7eac779b6bd1154012bed4466fec4541035e96dd2e3c707d90190752b5d6 , build time : Fri, 01 Oct 2021 02:53:14 UTC
  
linux-aws-4.9.283-1.ph2.x86_64.rpm | size : 16M , sha256 : 
3e98e882a0c2bfddbb0c67fb9e327c7045bfbd935b5ba499fcfd3a3037ae1410 , build time : Fri, 01 Oct 2021 03:49:10 UTC
  
linux-aws-drivers-gpu-4.9.283-1.ph2.x86_64.rpm | size : 1.4M , sha256 : 
e62c4e77dff9c1e601a8ace4455bd8ff87ba9cf95df4734b84b22ac6c08ba158 , build time : Fri, 01 Oct 2021 03:49:10 UTC
  
linux-drivers-gpu-4.9.283-1.ph2.x86_64.rpm | size : 1.4M , sha256 : 
c2533d0a19d798ddee68054462a904ade2db3518a67fbdad7cf1c46219339c68 , build time : Fri, 01 Oct 2021 03:50:43 UTC
  
linux-4.9.283-1.ph2.x86_64.rpm | size : 19M , sha256 : b4e36d3b9677e3ebbfd1c3201d8c90a8ce2ce0cfc8d29cf7e092bb8bfb56dc05 
, build time : Fri, 01 Oct 2021 05:09:10 UTC
  
linux-secure-4.9.283-1.ph2.x86_64.rpm | size : 22M , sha256 : 
a01e24d3a0a909933353a1dae4b8ec01005ef3fcc1e301f9b1a6459d22bff260 , build time : Fri, 01 Oct 2021 05:10:08 UTC
  
linux-esx-devel-4.9.283-1.ph2.x86_64.rpm | size : 11M , sha256 : 
3e6197db41429a3d48654be2efb9a37c00b0574f9c640030997981e23402dfdb , build time : Fri, 01 Oct 2021 03:45:28 UTC
  
linux-aws-sound-4.9.283-1.ph2.x86_64.rpm | size : 248K , sha256 : 
f7813ad2829c383b1abd0e7320d4ebc3fc7285f9d17fd54f2c9040f9f1bab7f3 , build time : Fri, 01 Oct 2021 03:49:10 UTC
  
linux-oprofile-4.9.283-1.ph2.x86_64.rpm | size : 52K , sha256 : 
ddc257617ce97c5ed1f7c46e375b082642315e2c05a86e1d91a42de7c9548052 , build time : Fri, 01 Oct 2021 03:50:43 UTC
  
linux-esx-docs-4.9.283-1.ph2.x86_64.rpm | size : 7.4M , sha256 : 
23cc29d5456cfcc567f3f180b53f681e798c6f42b3164a8c50888512e96733d2 , build time : Fri, 01 Oct 2021 03:45:28 UTC
  
linux-aws-oprofile-4.9.283-1.ph2.x86_64.rpm | size : 40K , sha256 : 
44760ddcc6827a95f317498e67e9110cb14a409674d007482bf4a2d98aa96df6 , build time : Fri, 01 Oct 2021 03:49:10 UTC
  
linux-secure-docs-4.9.283-1.ph2.x86_64.rpm | size : 7.5M , sha256 : 
9b82a59aff62c71588c9cde01abcf07482fd36eb32a4742d005b33d26780ae4d , build time : Fri, 01 Oct 2021 03:48:11 UTC
  
linux-docs-4.9.283-1.ph2.x86_64.rpm | size : 7.4M , sha256 : 
9f91bbf338455b943666cd3b8e5c2243d50fe7516441eff6097b411a80bdd384 , build time : Fri, 01 Oct 2021 03:50:43 UTC
  
linux-devel-4.9.283-1.ph2.x86_64.rpm | size : 12M , sha256 : 
6abfa7ecccb1f1d24cbcb0c5e0ea504795843cc94ecbef94fbba196553733b26 , build time : Fri, 01 Oct 2021 03:50:43 UTC
  
linux-aws-docs-4.9.283-1.ph2.x86_64.rpm | size : 7.4M , sha256 : 
4a013f9adace39184f5498e6038614cc777681c2a50af9a445d75df0646a72c6 , build time : Fri, 01 Oct 2021 03:49:10 UTC
  
linux-tools-4.9.283-1.ph2.x86_64.rpm | size : 8.4M , sha256 : 
e92a09d1f8e09e63ac2fcda0305413e2da9108f1e6d8c95fd34904a11d9ab324 , build time : Fri, 01 Oct 2021 03:50:43 UTC
  
linux-sound-4.9.283-1.ph2.x86_64.rpm | size : 256K , sha256 : 
2256da113fc6def23173e57bcb28c3c8d790749fd3caf7cfd78afd426f373043 , build time : Fri, 01 Oct 2021 03:50:43 UTC
  
linux-aws-devel-4.9.283-1.ph2.x86_64.rpm | size : 12M , sha256 : 
3a0975edcda9b4dc165f5ef7d459d6f36591bea21021abea4c7db10c02cf74cb , build time : Fri, 01 Oct 2021 03:49:10 UTC
  
linux-secure-lkcm-4.9.283-1.ph2.x86_64.rpm | size : 32K , sha256 : 
e0c554e1f1f47514e05dcf0f13c4dbfa95a9b254e6ec42b428e3a36f777b5820 , build time : Fri, 01 Oct 2021 03:48:11 UTC
  
linux-esx-4.9.283-1.ph2.x86_64.rpm | size : 8.5M , sha256 : 
7c2cdf3a243af51108591d12b551a453cba79ece2cec8ef5e56393ad66cfc91b , build time : Fri, 01 Oct 2021 05:08:43 UTC
  
linux-secure-devel-4.9.283-1.ph2.x86_64.rpm | size : 12M , sha256 : 
e9f3c1361619c00160ab19385a8fce137c1689bbe89d0f855ed815eb0bc43bb1 , build time : Fri, 01 Oct 2021 03:48:11 UTC
  
linux-api-headers-4.9.283-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
702b7eac779b6bd1154012bed4466fec4541035e96dd2e3c707d90190752b5d6 , build time : Fri, 01 Oct 2021 02:53:14 UTC
  
linux-aws-4.9.283-1.ph2.x86_64.rpm | size : 16M , sha256 : 
3e98e882a0c2bfddbb0c67fb9e327c7045bfbd935b5ba499fcfd3a3037ae1410 , build time : Fri, 01 Oct 2021 03:49:10 UTC
  
linux-aws-drivers-gpu-4.9.283-1.ph2.x86_64.rpm | size : 1.4M , sha256 : 
e62c4e77dff9c1e601a8ace4455bd8ff87ba9cf95df4734b84b22ac6c08ba158 , build time : Fri, 01 Oct 2021 03:49:10 UTC
  
linux-drivers-gpu-4.9.283-1.ph2.x86_64.rpm | size : 1.4M , sha256 : 
c2533d0a19d798ddee68054462a904ade2db3518a67fbdad7cf1c46219339c68 , build time : Fri, 01 Oct 2021 03:50:43 UTC
  
linux-4.9.283-1.ph2.x86_64.rpm | size : 19M , sha256 : b4e36d3b9677e3ebbfd1c3201d8c90a8ce2ce0cfc8d29cf7e092bb8bfb56dc05 
, build time : Fri, 01 Oct 2021 05:09:10 UTC
  
linux-secure-4.9.283-1.ph2.x86_64.rpm | size : 22M , sha256 : 
a01e24d3a0a909933353a1dae4b8ec01005ef3fcc1e301f9b1a6459d22bff260 , build time : Fri, 01 Oct 2021 05:10:08 UTC
  
linux-esx-devel-4.9.283-1.ph2.x86_64.rpm | size : 11M , sha256 : 
3e6197db41429a3d48654be2efb9a37c00b0574f9c640030997981e23402dfdb , build time : Fri, 01 Oct 2021 03:45:28 UTC
  
linux-aws-sound-4.9.283-1.ph2.x86_64.rpm | size : 248K , sha256 : 
f7813ad2829c383b1abd0e7320d4ebc3fc7285f9d17fd54f2c9040f9f1bab7f3 , build time : Fri, 01 Oct 2021 03:49:10 UTC
  
linux-oprofile-4.9.283-1.ph2.x86_64.rpm | size : 52K , sha256 : 
ddc257617ce97c5ed1f7c46e375b082642315e2c05a86e1d91a42de7c9548052 , build time : Fri, 01 Oct 2021 03:50:43 UTC
  
linux-esx-docs-4.9.283-1.ph2.x86_64.rpm | size : 7.4M , sha256 : 
23cc29d5456cfcc567f3f180b53f681e798c6f42b3164a8c50888512e96733d2 , build time : Fri, 01 Oct 2021 03:45:28 UTC
  
httpd-2.4.48-3.ph2.x86_64.rpm | size : 1.9M , sha256 : fe7ab232fcaf9698894037a126b492dafb5f14c3317311fb625e10b8df9897f1 
, build time : Fri, 01 Oct 2021 03:30:12 UTC
  
httpd-docs-2.4.48-3.ph2.x86_64.rpm | size : 5.5M , sha256 : 
98957b2d7f49c959fb724d8ed14b0eb1840eabe9f555a2aa0a31ba7f07284eab , build time : Fri, 01 Oct 2021 03:30:12 UTC
  
httpd-tools-2.4.48-3.ph2.x86_64.rpm | size : 20K , sha256 : 
fad76af5cab8bdb6a5c04f5d58778de2a49d8184a271c84d43f430aaa0ebbaff , build time : Fri, 01 Oct 2021 03:30:12 UTC
  
httpd-devel-2.4.48-3.ph2.x86_64.rpm | size : 204K , sha256 : 
d8d8f4955b53d5c5e7fa3b8ceca42e47249f600f9d3213ed4160fbd270240306 , build time : Fri, 01 Oct 2021 03:30:12 UTC
  
httpd-2.4.48-3.ph2.x86_64.rpm | size : 1.9M , sha256 : fe7ab232fcaf9698894037a126b492dafb5f14c3317311fb625e10b8df9897f1 
, build time : Fri, 01 Oct 2021 03:30:12 UTC
  
httpd-docs-2.4.48-3.ph2.x86_64.rpm | size : 5.5M , sha256 : 
98957b2d7f49c959fb724d8ed14b0eb1840eabe9f555a2aa0a31ba7f07284eab , build time : Fri, 01 Oct 2021 03:30:12 UTC
  
httpd-tools-2.4.48-3.ph2.x86_64.rpm | size : 20K , sha256 : 
fad76af5cab8bdb6a5c04f5d58778de2a49d8184a271c84d43f430aaa0ebbaff , build time : Fri, 01 Oct 2021 03:30:12 UTC
  
httpd-devel-2.4.48-3.ph2.x86_64.rpm | size : 204K , sha256 : 
d8d8f4955b53d5c5e7fa3b8ceca42e47249f600f9d3213ed4160fbd270240306 , build time : Fri, 01 Oct 2021 03:30:12 UTC
