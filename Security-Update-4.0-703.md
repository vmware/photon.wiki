



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-4.0-0703
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2024-10-21
  
Affected Release: 4.0

## Details
  
Updates of ['linux', 'linux-aws'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2024-38538](https://nvd.nist.gov/vuln/detail/CVE-2024-38538)', '[CVE-2024-44934](https://nvd.nist.gov/vuln/detail/CVE-2024-44934)', '[CVE-2024-44986](https://nvd.nist.gov/vuln/detail/CVE-2024-44986)']
  
linux-aws - ['[CVE-2024-38538](https://nvd.nist.gov/vuln/detail/CVE-2024-38538)', '[CVE-2024-44934](https://nvd.nist.gov/vuln/detail/CVE-2024-44934)']

### Moderate
  
linux - ['[CVE-2024-38591](https://nvd.nist.gov/vuln/detail/CVE-2024-38591)', '[CVE-2024-42322](https://nvd.nist.gov/vuln/detail/CVE-2024-42322)']
  
linux-aws - ['[CVE-2024-38591](https://nvd.nist.gov/vuln/detail/CVE-2024-38591)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-aws'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-5.10.226-3.ph4.x86_64.rpm | size : 32M , sha256 : 98805914e841c62709ca5d2d5555d7723135946a5ed3a6384c8d57e9a9ec1d37 , build time : Mon, 21 Oct 2024 11:02:23 UTC
  
linux-aws-5.10.226-3.ph4.x86_64.rpm | size : 25M , sha256 : 2b1f78db86832202a2a175566ce8ef5695121d9a25e1e8a8565e32f152f5e95a , build time : Mon, 21 Oct 2024 09:51:01 UTC
  
linux-aws-devel-5.10.226-3.ph4.x86_64.rpm | size : 12M , sha256 : 3a8e93e7b82ab4f70bec22aefcabba006731fff95bfe5501d6b97ff47521b0df , build time : Mon, 21 Oct 2024 09:51:01 UTC
  
linux-aws-docs-5.10.226-3.ph4.x86_64.rpm | size : 7.8M , sha256 : 436d6b5aff299afc23476872c4e4c51b52a345aecc8827f1af70a42ec3e8e5df , build time : Mon, 21 Oct 2024 09:51:01 UTC
  
linux-aws-drivers-gpu-5.10.226-3.ph4.x86_64.rpm | size : 2.3M , sha256 : c5d25bf05525cd65067a50addf414595d702379109f8926a80df6cba1f196d75 , build time : Mon, 21 Oct 2024 09:51:01 UTC
  
linux-aws-oprofile-5.10.226-3.ph4.x86_64.rpm | size : 52K , sha256 : c5fd87ec2261efa914b654375186bed3859449745267905132d020073e4aa3db , build time : Mon, 21 Oct 2024 09:51:01 UTC
  
linux-aws-sound-5.10.226-3.ph4.x86_64.rpm | size : 276K , sha256 : 18e5d08447aa5352001e2f72f360d01b6b9e89ef2b09832bde17d0891d8e7598 , build time : Mon, 21 Oct 2024 09:51:01 UTC
  
linux-devel-5.10.226-3.ph4.x86_64.rpm | size : 12M , sha256 : b2fd7cabdb28954c73bc276a68573996e0994710d671533f10f64208b9e885e5 , build time : Mon, 21 Oct 2024 09:51:02 UTC
  
linux-docs-5.10.226-3.ph4.x86_64.rpm | size : 7.9M , sha256 : 4e21093362ad9a7b2d05a8c465835184a0d44fd4331579de721afa46388c51d6 , build time : Mon, 21 Oct 2024 09:51:02 UTC
  
linux-drivers-gpu-5.10.226-3.ph4.x86_64.rpm | size : 3.8M , sha256 : 585d6ec9631e42a6c21d43255ad7ce3ee49fb5bbf5b1d1339a3af63318d6534a , build time : Mon, 21 Oct 2024 09:51:02 UTC
  
linux-drivers-intel-sgx-5.10.226-3.ph4.x86_64.rpm | size : 68K , sha256 : fbdee4cac6575dde0725862c8baf44ada148472e618f3cb0661fd8cbc42d2f2b , build time : Mon, 21 Oct 2024 09:51:02 UTC
  
linux-drivers-sound-5.10.226-3.ph4.x86_64.rpm | size : 672K , sha256 : 05330831464d6ed6c2f76c14c910e5772a887738595126ff5ab1eed8304be56e , build time : Mon, 21 Oct 2024 09:51:02 UTC
  
linux-esx-5.10.226-3.ph4.x86_64.rpm | size : 14M , sha256 : 4fc1d7c0f105d7f5c4a67a3895c187a0e19151b0e1880c72117913ed6ed946cd , build time : Mon, 21 Oct 2024 11:02:49 UTC
  
linux-esx-devel-5.10.226-3.ph4.x86_64.rpm | size : 11M , sha256 : 0cd9ba22a26bda96cd777148ccedee02659ad31267298794a2c31653c5cbfc8e , build time : Mon, 21 Oct 2024 09:50:56 UTC
  
linux-esx-docs-5.10.226-3.ph4.x86_64.rpm | size : 7.9M , sha256 : 5a119656635229155f7f53ce667b49fe7efa13faa993a2254605989b91de9f08 , build time : Mon, 21 Oct 2024 09:50:56 UTC
  
linux-oprofile-5.10.226-3.ph4.x86_64.rpm | size : 76K , sha256 : 32a4cf6b7aed1cf471bdb5cad3bfa1a484465727588cc65bc47f0786f8bf21c7 , build time : Mon, 21 Oct 2024 09:51:02 UTC
  
linux-python3-perf-5.10.226-3.ph4.x86_64.rpm | size : 180K , sha256 : a93ca9feaa955eb9d9c30a403f1a0f8b1a78b209ee59fb63c53c53a760976be8 , build time : Mon, 21 Oct 2024 09:51:02 UTC
  
linux-secure-5.10.226-3.ph4.x86_64.rpm | size : 26M , sha256 : bfac9d9af37415813984c9610b2d47c933f035546acc728001926d23a4fccac8 , build time : Mon, 21 Oct 2024 11:02:52 UTC
  
linux-secure-devel-5.10.226-3.ph4.x86_64.rpm | size : 12M , sha256 : eb6e6c24c40939710b3e5a9e775bb16a00cdcb293b8e1a389353c507ef42d2fc , build time : Mon, 21 Oct 2024 09:50:52 UTC
  
linux-secure-docs-5.10.226-3.ph4.x86_64.rpm | size : 7.8M , sha256 : c0e2996823341ce2b40b9a0cac7f12f79483f49eb55dc356c817d37d02193256 , build time : Mon, 21 Oct 2024 09:50:52 UTC
  
linux-tools-5.10.226-3.ph4.x86_64.rpm | size : 1.7M , sha256 : dcce70e8b9f6c34f8f23c6827a905ad57d51bd73ded7640d3003b7d82ba56ad5 , build time : Mon, 21 Oct 2024 09:51:02 UTC
  
linux-aws-5.10.226-3.ph4.x86_64.rpm | size : 25M , sha256 : 2b1f78db86832202a2a175566ce8ef5695121d9a25e1e8a8565e32f152f5e95a , build time : Mon, 21 Oct 2024 09:51:01 UTC
  
linux-aws-devel-5.10.226-3.ph4.x86_64.rpm | size : 12M , sha256 : 3a8e93e7b82ab4f70bec22aefcabba006731fff95bfe5501d6b97ff47521b0df , build time : Mon, 21 Oct 2024 09:51:01 UTC
  
linux-aws-docs-5.10.226-3.ph4.x86_64.rpm | size : 7.8M , sha256 : 436d6b5aff299afc23476872c4e4c51b52a345aecc8827f1af70a42ec3e8e5df , build time : Mon, 21 Oct 2024 09:51:01 UTC
  
linux-aws-drivers-gpu-5.10.226-3.ph4.x86_64.rpm | size : 2.3M , sha256 : c5d25bf05525cd65067a50addf414595d702379109f8926a80df6cba1f196d75 , build time : Mon, 21 Oct 2024 09:51:01 UTC
  
linux-aws-oprofile-5.10.226-3.ph4.x86_64.rpm | size : 52K , sha256 : c5fd87ec2261efa914b654375186bed3859449745267905132d020073e4aa3db , build time : Mon, 21 Oct 2024 09:51:01 UTC
  
linux-aws-sound-5.10.226-3.ph4.x86_64.rpm | size : 276K , sha256 : 18e5d08447aa5352001e2f72f360d01b6b9e89ef2b09832bde17d0891d8e7598 , build time : Mon, 21 Oct 2024 09:51:01 UTC
