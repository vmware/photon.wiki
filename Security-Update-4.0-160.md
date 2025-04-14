



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2022-4.0-0160
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2022-03-10
  
Affected Release: 4.0

## Details
  
Updates of ['tcpdump', 'expat', 'linux-secure', 'linux-rt', 'vim', 'linux-aws', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Important
  
tcpdump - ['[CVE-2018-16301](https://nvd.nist.gov/vuln/detail/CVE-2018-16301)']
  
linux-secure - ['[CVE-2022-1055](https://nvd.nist.gov/vuln/detail/CVE-2022-1055)', '[CVE-2022-1998](https://nvd.nist.gov/vuln/detail/CVE-2022-1998)', '[CVE-2022-0847](https://nvd.nist.gov/vuln/detail/CVE-2022-0847)']
  
linux-rt - ['[CVE-2022-1055](https://nvd.nist.gov/vuln/detail/CVE-2022-1055)', '[CVE-2022-1998](https://nvd.nist.gov/vuln/detail/CVE-2022-1998)', '[CVE-2022-0847](https://nvd.nist.gov/vuln/detail/CVE-2022-0847)']
  
vim - ['[CVE-2022-0629](https://nvd.nist.gov/vuln/detail/CVE-2022-0629)', '[CVE-2022-0685](https://nvd.nist.gov/vuln/detail/CVE-2022-0685)']
  
linux-aws - ['[CVE-2022-1055](https://nvd.nist.gov/vuln/detail/CVE-2022-1055)', '[CVE-2022-1998](https://nvd.nist.gov/vuln/detail/CVE-2022-1998)', '[CVE-2022-0847](https://nvd.nist.gov/vuln/detail/CVE-2022-0847)']
  
linux-esx - ['[CVE-2022-0847](https://nvd.nist.gov/vuln/detail/CVE-2022-0847)']

### Moderate
  
expat - ['[CVE-2022-25313](https://nvd.nist.gov/vuln/detail/CVE-2022-25313)']
  
linux-secure - ['[CVE-2022-0617](https://nvd.nist.gov/vuln/detail/CVE-2022-0617)', '[CVE-2020-36516](https://nvd.nist.gov/vuln/detail/CVE-2020-36516)']
  
linux-rt - ['[CVE-2022-0617](https://nvd.nist.gov/vuln/detail/CVE-2022-0617)', '[CVE-2020-36516](https://nvd.nist.gov/vuln/detail/CVE-2020-36516)']
  
linux-aws - ['[CVE-2022-0617](https://nvd.nist.gov/vuln/detail/CVE-2022-0617)', '[CVE-2020-36516](https://nvd.nist.gov/vuln/detail/CVE-2020-36516)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-secure', 'linux-rt', 'linux-aws', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
tcpdump-4.9.3-5.ph4.x86_64.rpm | size : 396K , sha256 : 3820d30c3fd14763c7b85890d8212fb99ef7e0fd83948d8684c46f1a85e07ff7 , build time : Thu, 10 Mar 2022 05:09:05 UTC
  
expat-2.2.9-9.ph4.x86_64.rpm | size : 24K , sha256 : 6aff2a9e5f08675b915d6e10ecdb9aa7bb38a421436dd0f1ba0599f1f876d2b7 , build time : Thu, 10 Mar 2022 05:04:35 UTC
  
expat-devel-2.2.9-9.ph4.x86_64.rpm | size : 24K , sha256 : 9f4c4490590f21dc67b30448fbd6a009c2e4ea3d674d707124db5f4a5b7b7f9e , build time : Thu, 10 Mar 2022 05:04:35 UTC
  
expat-docs-2.2.9-9.ph4.x86_64.rpm | size : 24K , sha256 : f1fe0790b36c15d78b9e308b1bf49b3d69189f619f95a4d181906abcbab01004 , build time : Thu, 10 Mar 2022 05:04:35 UTC
  
expat-libs-2.2.9-9.ph4.x86_64.rpm | size : 76K , sha256 : d4b8e5842f3501260b8ac621d038f39b807b9935df2f039de1ff06ddb50a4de1 , build time : Thu, 10 Mar 2022 05:04:35 UTC
  
linux-secure-5.10.103-1.ph4.x86_64.rpm | size : 26M , sha256 : f79d8a5a9582489a208ba63eaf39736ba08c37fc7824743e0ba43a0c0bc78f92 , build time : Thu, 10 Mar 2022 06:36:21 UTC
  
linux-secure-devel-5.10.103-1.ph4.x86_64.rpm | size : 12M , sha256 : 52161c231e7673fdfa8df4973a0890283e8f628c45a82793c25dcfde223760f6 , build time : Thu, 10 Mar 2022 05:05:35 UTC
  
linux-secure-docs-5.10.103-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 1c3645cda113bd54c982d339db582364b3b9951b5020b02d6e2cbbcab6e659db , build time : Thu, 10 Mar 2022 05:05:35 UTC
  
linux-rt-5.10.103-1.ph4.x86_64.rpm | size : 28M , sha256 : c53ea806ff327da0f1cde795e276f09f0da1d72f8fbd5843868f347d2becae5d , build time : Thu, 10 Mar 2022 06:36:06 UTC
  
linux-rt-devel-5.10.103-1.ph4.x86_64.rpm | size : 12M , sha256 : a35b68793d68d45d02b4e56a07791eaa38d9a685e8b4e97ccd2f61679b4d2764 , build time : Thu, 10 Mar 2022 05:06:19 UTC
  
linux-rt-docs-5.10.103-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 74c08931239ac87bcb772e3498f91a2f148131c96b6bac82d663ae2bb9e73041 , build time : Thu, 10 Mar 2022 05:06:19 UTC
  
vim-8.2.3428-11.ph4.x86_64.rpm | size : 1.5M , sha256 : 0bae6022e6f83bb92b6cf35f963c679acdd6619a9fbece5847d0d82e08066421 , build time : Thu, 10 Mar 2022 05:05:25 UTC
  
vim-extra-8.2.3428-11.ph4.x86_64.rpm | size : 6.9M , sha256 : 3dbfc885c715ed6fa89bac6f12e444479c82432e2e0ca1ee5bfab68b5a2a6195 , build time : Thu, 10 Mar 2022 05:05:25 UTC
  
linux-aws-5.10.103-1.ph4.x86_64.rpm | size : 23M , sha256 : cb4d8d6c5a7140267294c6ad84b9c5a49edd89e0c6a017b73ee4389b7985d592 , build time : Thu, 10 Mar 2022 05:06:07 UTC
  
linux-aws-devel-5.10.103-1.ph4.x86_64.rpm | size : 12M , sha256 : 7ac927994b2694c52091047a60c6c3668b80c122fb961cff9440cfe93a6294bd , build time : Thu, 10 Mar 2022 05:06:07 UTC
  
linux-aws-docs-5.10.103-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 78eb34e6570d2a3be95e359f81cc7396d4d35c691d3fc20963c8ce65a83dc6e5 , build time : Thu, 10 Mar 2022 05:06:07 UTC
  
linux-aws-drivers-gpu-5.10.103-1.ph4.x86_64.rpm | size : 2.2M , sha256 : ba6f03b21688bd76c9a9648aa1335412df0245442aaca6ea420e8b9c2df27c93 , build time : Thu, 10 Mar 2022 05:06:07 UTC
  
linux-aws-oprofile-5.10.103-1.ph4.x86_64.rpm | size : 40K , sha256 : 91835aec21aa5af3a9f79d6817123640fb7ea907bd904093c053c1866ec06793 , build time : Thu, 10 Mar 2022 05:06:07 UTC
  
linux-aws-sound-5.10.103-1.ph4.x86_64.rpm | size : 256K , sha256 : 9f302248450a1b3bf3b35b3fb38a91e576fe651691e162315873408756e45ac2 , build time : Thu, 10 Mar 2022 05:06:07 UTC
  
linux-esx-5.10.103-1.ph4.x86_64.rpm | size : 12M , sha256 : a61e14fdd831a32300d8ff9f4c25e26a004372593b46d8a2599b7c8a9bc3bcaf , build time : Thu, 10 Mar 2022 06:37:28 UTC
  
linux-esx-devel-5.10.103-1.ph4.x86_64.rpm | size : 11M , sha256 : 7d480c8313d19a7780cb5fec7486e1d156057c99180c7ccf53079b6ca7403b8a , build time : Thu, 10 Mar 2022 05:05:36 UTC
  
linux-esx-docs-5.10.103-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 28ab1899e199bfdd6ae0cd2028c9a3946ae69127582c822f9e4d1009b5f9cea9 , build time : Thu, 10 Mar 2022 05:05:36 UTC
