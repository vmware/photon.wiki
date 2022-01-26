



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2020-0310
  
Type            : Security
  
Severity        : ['Important', 'Moderate', 'Low']
  
Issue date      : 2020-07-29
  
Affected Release: 1.0

## Details
  
Updates of ['linux', 'linux-esx', 'openjdk11', 'openjdk'] packages of Photon OS have been released.
## Affected Packages

### Important
  
openjdk11 - ['[CVE-2020-14583](https://nvd.nist.gov/vuln/detail/CVE-2020-14583)', 
'[CVE-2020-14593](https://nvd.nist.gov/vuln/detail/CVE-2020-14593)']
  
openjdk - ['[CVE-2020-14583](https://nvd.nist.gov/vuln/detail/CVE-2020-14583)', 
'[CVE-2020-14593](https://nvd.nist.gov/vuln/detail/CVE-2020-14593)']

### Moderate
  
linux - ['[CVE-2020-14331](https://nvd.nist.gov/vuln/detail/CVE-2020-14331)']
  
linux-esx - ['[CVE-2020-14331](https://nvd.nist.gov/vuln/detail/CVE-2020-14331)']
  
openjdk11 - ['[CVE-2020-14562](https://nvd.nist.gov/vuln/detail/CVE-2020-14562)', 
'[CVE-2020-14621](https://nvd.nist.gov/vuln/detail/CVE-2020-14621)', 
'[CVE-2020-14556](https://nvd.nist.gov/vuln/detail/CVE-2020-14556)']
  
openjdk - ['[CVE-2020-14562](https://nvd.nist.gov/vuln/detail/CVE-2020-14562)', 
'[CVE-2020-14621](https://nvd.nist.gov/vuln/detail/CVE-2020-14621)', 
'[CVE-2020-14556](https://nvd.nist.gov/vuln/detail/CVE-2020-14556)']

### Low
  
openjdk11 - ['[CVE-2020-14577](https://nvd.nist.gov/vuln/detail/CVE-2020-14577)', 
'[CVE-2020-14573](https://nvd.nist.gov/vuln/detail/CVE-2020-14573)', 
'[CVE-2020-14581](https://nvd.nist.gov/vuln/detail/CVE-2020-14581)']
  
openjdk - ['[CVE-2020-14577](https://nvd.nist.gov/vuln/detail/CVE-2020-14577)', 
'[CVE-2020-14573](https://nvd.nist.gov/vuln/detail/CVE-2020-14573)', 
'[CVE-2020-14581](https://nvd.nist.gov/vuln/detail/CVE-2020-14581)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-esx-4.4.230-2.ph1.x86_64.rpm | size : 7.7M , sha256 : 
769b58473c7e018c75459cc6ce1940234dc11cfc64918c4e58873d5e99334892 , build time : Wed, 29 Jul 2020 03:57:59 UTC
  
linux-4.4.230-2.ph1.x86_64.rpm | size : 19M , sha256 : 735715b7d5c9eeb3c33808eef66d0495b46093c88ce37504592bf25fa8d66ac5 
, build time : Wed, 29 Jul 2020 03:58:36 UTC
  
linux-tools-4.4.230-2.ph1.x86_64.rpm | size : 832K , sha256 : 
0f44a2b8fa7685594a31385c48d9f5264434c1aa73f1e8d1bffb6b01f3f10051 , build time : Wed, 29 Jul 2020 03:21:47 UTC
  
linux-drivers-gpu-4.4.230-2.ph1.x86_64.rpm | size : 1.5M , sha256 : 
2cdd60422b9f0af62198ef410ca44607823ec90254d3bee4ea9ba5a3b6c40f32 , build time : Wed, 29 Jul 2020 03:21:47 UTC
  
linux-esx-docs-4.4.230-2.ph1.x86_64.rpm | size : 6.7M , sha256 : 
83d624c7d33de1585f409bcb785124564e2c816182c307144b170a5d244da330 , build time : Wed, 29 Jul 2020 03:18:35 UTC
  
linux-sound-4.4.230-2.ph1.x86_64.rpm | size : 264K , sha256 : 
de90ba5822633bf565aea3f5069b6524d4f03e196741dfcbd7e7f4d7a398b1e9 , build time : Wed, 29 Jul 2020 03:21:47 UTC
  
linux-docs-4.4.230-2.ph1.x86_64.rpm | size : 6.7M , sha256 : 
9d23d33e4a8d77ca8eecacdb9ac86e44a8deaec59decd96c45f2c637d6a10052 , build time : Wed, 29 Jul 2020 03:21:47 UTC
  
linux-esx-devel-4.4.230-2.ph1.x86_64.rpm | size : 9.8M , sha256 : 
f5c384a2abce419ed7b05069aa5a2457a9981be13d7b5ce8f387a4981625f965 , build time : Wed, 29 Jul 2020 03:18:35 UTC
  
linux-oprofile-4.4.230-2.ph1.x86_64.rpm | size : 52K , sha256 : 
f5987894bd376a1d1103e41404695901f7a46a6f6b77af6da04c0b8a7f80ff89 , build time : Wed, 29 Jul 2020 03:21:47 UTC
  
linux-dev-4.4.230-2.ph1.x86_64.rpm | size : 10M , sha256 : 
983d5e35b0649976c3ffc53036a683c3e861f6e68da5e1c012e3c4ea11b3bbad , build time : Wed, 29 Jul 2020 03:21:47 UTC
  
linux-esx-4.4.230-2.ph1.x86_64.rpm | size : 7.7M , sha256 : 
769b58473c7e018c75459cc6ce1940234dc11cfc64918c4e58873d5e99334892 , build time : Wed, 29 Jul 2020 03:57:59 UTC
  
linux-esx-docs-4.4.230-2.ph1.x86_64.rpm | size : 6.7M , sha256 : 
83d624c7d33de1585f409bcb785124564e2c816182c307144b170a5d244da330 , build time : Wed, 29 Jul 2020 03:18:35 UTC
  
linux-esx-devel-4.4.230-2.ph1.x86_64.rpm | size : 9.8M , sha256 : 
f5c384a2abce419ed7b05069aa5a2457a9981be13d7b5ce8f387a4981625f965 , build time : Wed, 29 Jul 2020 03:18:35 UTC
  
openjdk11-src-11.0.8-1.ph1.x86_64.rpm | size : 52M , sha256 : 
306a3b7133ecb9d55448a8a4d6d6613b034a2e458542099f525b4793c9e5e2d4 , build time : Wed, 29 Jul 2020 03:15:28 UTC
  
openjdk11-doc-11.0.8-1.ph1.x86_64.rpm | size : 5.6M , sha256 : 
de1b47deae6abde6861802a8aaddd12dbb137436800f3552ad10e1aaad183289 , build time : Wed, 29 Jul 2020 03:15:28 UTC
  
openjdk11-11.0.8-1.ph1.x86_64.rpm | size : 182M , sha256 : 
baaab946324ed8e5c65156cc240c04ce2d7e2034ebf4c775aadeadfd7003cb02 , build time : Wed, 29 Jul 2020 03:15:28 UTC
  
openjdk11-src-11.0.8-1.ph1.x86_64.rpm | size : 52M , sha256 : 
306a3b7133ecb9d55448a8a4d6d6613b034a2e458542099f525b4793c9e5e2d4 , build time : Wed, 29 Jul 2020 03:15:28 UTC
  
openjdk11-doc-11.0.8-1.ph1.x86_64.rpm | size : 5.6M , sha256 : 
de1b47deae6abde6861802a8aaddd12dbb137436800f3552ad10e1aaad183289 , build time : Wed, 29 Jul 2020 03:15:28 UTC
  
openjdk11-11.0.8-1.ph1.x86_64.rpm | size : 182M , sha256 : 
baaab946324ed8e5c65156cc240c04ce2d7e2034ebf4c775aadeadfd7003cb02 , build time : Wed, 29 Jul 2020 03:15:28 UTC
  
openjdk11-src-11.0.8-1.ph1.x86_64.rpm | size : 52M , sha256 : 
306a3b7133ecb9d55448a8a4d6d6613b034a2e458542099f525b4793c9e5e2d4 , build time : Wed, 29 Jul 2020 03:15:28 UTC
  
openjdk11-doc-11.0.8-1.ph1.x86_64.rpm | size : 5.6M , sha256 : 
de1b47deae6abde6861802a8aaddd12dbb137436800f3552ad10e1aaad183289 , build time : Wed, 29 Jul 2020 03:15:28 UTC
  
openjdk11-11.0.8-1.ph1.x86_64.rpm | size : 182M , sha256 : 
baaab946324ed8e5c65156cc240c04ce2d7e2034ebf4c775aadeadfd7003cb02 , build time : Wed, 29 Jul 2020 03:15:28 UTC
  
openjdk-1.8.0.262-1.ph1.x86_64.rpm | size : 12M , sha256 : 
c20afca198a96a43003dfd8e45758355bc75c1132a9ab12746fa0755fa8380ec , build time : Wed, 29 Jul 2020 03:11:36 UTC
  
openjdk-doc-1.8.0.262-1.ph1.x86_64.rpm | size : 2.4M , sha256 : 
90310a3c408bb2d24b463b5297ba52e4db172196a8ddd77d712df4b911b99166 , build time : Wed, 29 Jul 2020 03:11:36 UTC
  
openjdk-sample-1.8.0.262-1.ph1.x86_64.rpm | size : 460K , sha256 : 
ca19318ab0985821ce11f5fbe7d1096dd36370204c17f5731d31fff8fb8a4899 , build time : Wed, 29 Jul 2020 03:11:36 UTC
  
openjdk-src-1.8.0.262-1.ph1.x86_64.rpm | size : 47M , sha256 : 
8bd305a1080fa79ade881aca464e40f083a405cea7afd9d47d998a21b04cfcbc , build time : Wed, 29 Jul 2020 03:11:36 UTC
  
openjdk-1.8.0.262-1.ph1.x86_64.rpm | size : 12M , sha256 : 
c20afca198a96a43003dfd8e45758355bc75c1132a9ab12746fa0755fa8380ec , build time : Wed, 29 Jul 2020 03:11:36 UTC
  
openjdk-doc-1.8.0.262-1.ph1.x86_64.rpm | size : 2.4M , sha256 : 
90310a3c408bb2d24b463b5297ba52e4db172196a8ddd77d712df4b911b99166 , build time : Wed, 29 Jul 2020 03:11:36 UTC
  
openjdk-sample-1.8.0.262-1.ph1.x86_64.rpm | size : 460K , sha256 : 
ca19318ab0985821ce11f5fbe7d1096dd36370204c17f5731d31fff8fb8a4899 , build time : Wed, 29 Jul 2020 03:11:36 UTC
  
openjdk-src-1.8.0.262-1.ph1.x86_64.rpm | size : 47M , sha256 : 
8bd305a1080fa79ade881aca464e40f083a405cea7afd9d47d998a21b04cfcbc , build time : Wed, 29 Jul 2020 03:11:36 UTC
  
openjdk-1.8.0.262-1.ph1.x86_64.rpm | size : 12M , sha256 : 
c20afca198a96a43003dfd8e45758355bc75c1132a9ab12746fa0755fa8380ec , build time : Wed, 29 Jul 2020 03:11:36 UTC
  
openjdk-doc-1.8.0.262-1.ph1.x86_64.rpm | size : 2.4M , sha256 : 
90310a3c408bb2d24b463b5297ba52e4db172196a8ddd77d712df4b911b99166 , build time : Wed, 29 Jul 2020 03:11:36 UTC
  
openjdk-sample-1.8.0.262-1.ph1.x86_64.rpm | size : 460K , sha256 : 
ca19318ab0985821ce11f5fbe7d1096dd36370204c17f5731d31fff8fb8a4899 , build time : Wed, 29 Jul 2020 03:11:36 UTC
  
openjdk-src-1.8.0.262-1.ph1.x86_64.rpm | size : 47M , sha256 : 
8bd305a1080fa79ade881aca464e40f083a405cea7afd9d47d998a21b04cfcbc , build time : Wed, 29 Jul 2020 03:11:36 UTC
