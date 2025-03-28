



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2022-4.0-0248
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2022-09-20
  
Affected Release: 4.0

## Details
  
Updates of ['linux-rt', 'linux-aws', 'linux-secure'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-rt - ['[CVE-2022-3176](https://nvd.nist.gov/vuln/detail/CVE-2022-3176)', '[CVE-2022-36946](https://nvd.nist.gov/vuln/detail/CVE-2022-36946)', '[CVE-2022-3028](https://nvd.nist.gov/vuln/detail/CVE-2022-3028)']
  
linux-aws - ['[CVE-2022-3176](https://nvd.nist.gov/vuln/detail/CVE-2022-3176)', '[CVE-2022-36946](https://nvd.nist.gov/vuln/detail/CVE-2022-36946)', '[CVE-2022-3028](https://nvd.nist.gov/vuln/detail/CVE-2022-3028)']
  
linux-secure - ['[CVE-2022-3176](https://nvd.nist.gov/vuln/detail/CVE-2022-3176)', '[CVE-2022-36946](https://nvd.nist.gov/vuln/detail/CVE-2022-36946)', '[CVE-2022-3028](https://nvd.nist.gov/vuln/detail/CVE-2022-3028)']

### Moderate
  
linux-rt - ['[CVE-2022-2153](https://nvd.nist.gov/vuln/detail/CVE-2022-2153)', '[CVE-2022-20409](https://nvd.nist.gov/vuln/detail/CVE-2022-20409)', '[CVE-2022-36879](https://nvd.nist.gov/vuln/detail/CVE-2022-36879)', '[CVE-2022-2905](https://nvd.nist.gov/vuln/detail/CVE-2022-2905)', '[CVE-2022-29900](https://nvd.nist.gov/vuln/detail/CVE-2022-29900)', '[CVE-2022-39188](https://nvd.nist.gov/vuln/detail/CVE-2022-39188)', '[CVE-2022-26373](https://nvd.nist.gov/vuln/detail/CVE-2022-26373)', '[CVE-2022-29901](https://nvd.nist.gov/vuln/detail/CVE-2022-29901)', '[CVE-2022-39190](https://nvd.nist.gov/vuln/detail/CVE-2022-39190)']
  
linux-aws - ['[CVE-2022-2153](https://nvd.nist.gov/vuln/detail/CVE-2022-2153)', '[CVE-2022-20409](https://nvd.nist.gov/vuln/detail/CVE-2022-20409)', '[CVE-2022-36879](https://nvd.nist.gov/vuln/detail/CVE-2022-36879)', '[CVE-2022-2905](https://nvd.nist.gov/vuln/detail/CVE-2022-2905)', '[CVE-2022-29900](https://nvd.nist.gov/vuln/detail/CVE-2022-29900)', '[CVE-2022-39188](https://nvd.nist.gov/vuln/detail/CVE-2022-39188)', '[CVE-2022-26373](https://nvd.nist.gov/vuln/detail/CVE-2022-26373)', '[CVE-2022-29901](https://nvd.nist.gov/vuln/detail/CVE-2022-29901)', '[CVE-2022-39190](https://nvd.nist.gov/vuln/detail/CVE-2022-39190)']
  
linux-secure - ['[CVE-2022-2153](https://nvd.nist.gov/vuln/detail/CVE-2022-2153)', '[CVE-2022-20409](https://nvd.nist.gov/vuln/detail/CVE-2022-20409)', '[CVE-2022-36879](https://nvd.nist.gov/vuln/detail/CVE-2022-36879)', '[CVE-2022-2905](https://nvd.nist.gov/vuln/detail/CVE-2022-2905)', '[CVE-2022-29900](https://nvd.nist.gov/vuln/detail/CVE-2022-29900)', '[CVE-2022-39188](https://nvd.nist.gov/vuln/detail/CVE-2022-39188)', '[CVE-2022-26373](https://nvd.nist.gov/vuln/detail/CVE-2022-26373)', '[CVE-2022-29901](https://nvd.nist.gov/vuln/detail/CVE-2022-29901)', '[CVE-2022-39190](https://nvd.nist.gov/vuln/detail/CVE-2022-39190)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-rt', 'linux-aws', 'linux-secure'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-rt-5.10.142-1.ph4.x86_64.rpm | size : 30M , sha256 : a42335dea286c8b36b8e8ecc27aacdb745a5a09c9f5307491239597ebe15d97a , build time : Tue, 20 Sep 2022 00:26:34 UTC
  
linux-rt-devel-5.10.142-1.ph4.x86_64.rpm | size : 12M , sha256 : 52b6b831df15a2debec90011dd18459df32e1c66a901490a3aa06169673ca4ee , build time : Mon, 19 Sep 2022 22:30:05 UTC
  
linux-rt-docs-5.10.142-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 9316f51d20d9a6af946826e5b2634d5e7acdeec1f7d59854ef58949ee4d6af70 , build time : Mon, 19 Sep 2022 22:30:05 UTC
  
linux-aws-5.10.142-1.ph4.x86_64.rpm | size : 24M , sha256 : fbf8668680bf51f8763bae846bf8baca25836228be27ac3ee541a95609fddccd , build time : Mon, 19 Sep 2022 22:29:30 UTC
  
linux-aws-devel-5.10.142-1.ph4.x86_64.rpm | size : 12M , sha256 : a4c2536ae3173082796d4cf3407add5ae6afadd6ea496bee7eaa3634f519f207 , build time : Mon, 19 Sep 2022 22:29:30 UTC
  
linux-aws-docs-5.10.142-1.ph4.x86_64.rpm | size : 7.8M , sha256 : cedb57e1a7486105b3f2076ba995381bc45f1930109f5820eeaaeefae849a061 , build time : Mon, 19 Sep 2022 22:29:30 UTC
  
linux-aws-drivers-gpu-5.10.142-1.ph4.x86_64.rpm | size : 2.3M , sha256 : 3ad982d2ab41b32a0938ed60369ec2d169430f396a749dc0b0ad86bbed3d0028 , build time : Mon, 19 Sep 2022 22:29:30 UTC
  
linux-aws-oprofile-5.10.142-1.ph4.x86_64.rpm | size : 44K , sha256 : 705350cfe5361baff963b39bcd71a7cb03fcc4c4965f07aafb479e1a66efe3fb , build time : Mon, 19 Sep 2022 22:29:30 UTC
  
linux-aws-sound-5.10.142-1.ph4.x86_64.rpm | size : 268K , sha256 : 4311a1f1722d91d64e99eb1c4b32564d3adfdda11162087d32db13a8f190bc1e , build time : Mon, 19 Sep 2022 22:29:30 UTC
  
linux-secure-5.10.142-1.ph4.x86_64.rpm | size : 26M , sha256 : 027b16e4692783d7f8704c75ddf6d2717bfb98ddeedf3b5558b96cdb7c02e6d9 , build time : Tue, 20 Sep 2022 00:26:31 UTC
  
linux-secure-devel-5.10.142-1.ph4.x86_64.rpm | size : 12M , sha256 : 16972b5777850b6354924c427903ec25ab4dc1675da27cfb54e9d0be44e72987 , build time : Mon, 19 Sep 2022 22:26:27 UTC
  
linux-secure-docs-5.10.142-1.ph4.x86_64.rpm | size : 7.8M , sha256 : c599ef99449354451930904ebb63d6fc5e9bc0574cc4ffe5692477c25dcf5766 , build time : Mon, 19 Sep 2022 22:26:27 UTC
