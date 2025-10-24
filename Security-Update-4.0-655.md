



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-4.0-0655
  
Type            : Security
  
Severity        : ['Important', 'Moderate', 'Low']
  
Issue date      : 2024-07-22
  
Affected Release: 4.0

## Details
  
Updates of ['linux', 'linux-aws'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2024-36978](https://nvd.nist.gov/vuln/detail/CVE-2024-36978)', '[CVE-2024-36974](https://nvd.nist.gov/vuln/detail/CVE-2024-36974)', '[CVE-2024-39469](https://nvd.nist.gov/vuln/detail/CVE-2024-39469)', '[CVE-2024-37078](https://nvd.nist.gov/vuln/detail/CVE-2024-37078)', '[CVE-2023-53680](https://nvd.nist.gov/vuln/detail/CVE-2023-53680)', '[CVE-2024-39487](https://nvd.nist.gov/vuln/detail/CVE-2024-39487)', '[CVE-2024-36889](https://nvd.nist.gov/vuln/detail/CVE-2024-36889)', '[CVE-2021-4090](https://nvd.nist.gov/vuln/detail/CVE-2021-4090)', '[CVE-2022-50410](https://nvd.nist.gov/vuln/detail/CVE-2022-50410)', '[CVE-2022-50487](https://nvd.nist.gov/vuln/detail/CVE-2022-50487)', '[CVE-2021-38202](https://nvd.nist.gov/vuln/detail/CVE-2021-38202)']

### Moderate
  
linux - ['[CVE-2023-52489](https://nvd.nist.gov/vuln/detail/CVE-2023-52489)', '[CVE-2024-39484](https://nvd.nist.gov/vuln/detail/CVE-2024-39484)', '[CVE-2024-39468](https://nvd.nist.gov/vuln/detail/CVE-2024-39468)', '[CVE-2024-39482](https://nvd.nist.gov/vuln/detail/CVE-2024-39482)', '[CVE-2023-53606](https://nvd.nist.gov/vuln/detail/CVE-2023-53606)', '[CVE-2025-39720](https://nvd.nist.gov/vuln/detail/CVE-2025-39720)', '[CVE-2024-36894](https://nvd.nist.gov/vuln/detail/CVE-2024-36894)', '[CVE-2023-53241](https://nvd.nist.gov/vuln/detail/CVE-2023-53241)', '[CVE-2024-38619](https://nvd.nist.gov/vuln/detail/CVE-2024-38619)']
  
linux-aws - ['[CVE-2024-39482](https://nvd.nist.gov/vuln/detail/CVE-2024-39482)', '[CVE-2024-39484](https://nvd.nist.gov/vuln/detail/CVE-2024-39484)']

### Low
  
linux - ['[CVE-2024-41007](https://nvd.nist.gov/vuln/detail/CVE-2024-41007)']
  
linux-aws - ['[CVE-2024-41007](https://nvd.nist.gov/vuln/detail/CVE-2024-41007)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-aws'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-5.10.222-1.ph4.x86_64.rpm | size : 32M , sha256 : bbaff9463be4d309ef1455099b4dbbd0a6404f99cfd830c94b44c6a638c249a0 , build time : Mon, 22 Jul 2024 21:11:16 UTC
  
linux-aws-5.10.222-1.ph4.x86_64.rpm | size : 25M , sha256 : 84a8955c9ecde44fbe04c5ce85427532000a751776459c62d016fbb55aa602cb , build time : Mon, 22 Jul 2024 19:49:03 UTC
  
linux-aws-devel-5.10.222-1.ph4.x86_64.rpm | size : 12M , sha256 : 33c9e43598cebc191e95723c86cb3c7560850b57ccb16d616606836c890c8d13 , build time : Mon, 22 Jul 2024 19:49:03 UTC
  
linux-aws-docs-5.10.222-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 595a8db2d21cc49d2d6669d83d028318b4e3a987a8fa63fe3999998f4d4fab2c , build time : Mon, 22 Jul 2024 19:49:03 UTC
  
linux-aws-drivers-gpu-5.10.222-1.ph4.x86_64.rpm | size : 2.3M , sha256 : c1a5d7ee5f7b82c91ffb4fa6260ffedb48c9b2f6f97820fab34fc668a9df5a73 , build time : Mon, 22 Jul 2024 19:49:03 UTC
  
linux-aws-oprofile-5.10.222-1.ph4.x86_64.rpm | size : 52K , sha256 : 33360ea53a1c96f942d91521452346a55182eb37f305af7195445e93008df0da , build time : Mon, 22 Jul 2024 19:49:03 UTC
  
linux-aws-sound-5.10.222-1.ph4.x86_64.rpm | size : 276K , sha256 : e3880b781d093f212526f3c5f2456abf0c41a69a4b8133ce3fe47db815370c19 , build time : Mon, 22 Jul 2024 19:49:03 UTC
  
linux-devel-5.10.222-1.ph4.x86_64.rpm | size : 12M , sha256 : 303044d8d6ee0aeca61bef8daafef2edcbe73638b88391bf03c81b801948621e , build time : Mon, 22 Jul 2024 19:49:03 UTC
  
linux-docs-5.10.222-1.ph4.x86_64.rpm | size : 7.9M , sha256 : ee6c6476b74400d492a418f7cdb139092776bc881731bb7bbb33a8e56c19d123 , build time : Mon, 22 Jul 2024 19:49:03 UTC
  
linux-drivers-gpu-5.10.222-1.ph4.x86_64.rpm | size : 3.8M , sha256 : 56ba469054891cbf4ac67a1c3a412eba17be3b3b4cff07f4c28b005742a77a02 , build time : Mon, 22 Jul 2024 19:49:03 UTC
  
linux-drivers-intel-sgx-5.10.222-1.ph4.x86_64.rpm | size : 68K , sha256 : de0986e69e4350de00a735e572e3d665e030385802576151761c033b0b5e7fac , build time : Mon, 22 Jul 2024 19:49:03 UTC
  
linux-drivers-sound-5.10.222-1.ph4.x86_64.rpm | size : 668K , sha256 : f155eb437ddb1ec066297ff8c4cb75e501cef0ee53ffe55ae2ea7177a786eb63 , build time : Mon, 22 Jul 2024 19:49:03 UTC
  
linux-esx-5.10.222-1.ph4.x86_64.rpm | size : 14M , sha256 : cb1da7970b666c0ccf79f23201f64183d80cd641438f4964ef024d8a7bb700eb , build time : Mon, 22 Jul 2024 21:11:40 UTC
  
linux-esx-devel-5.10.222-1.ph4.x86_64.rpm | size : 11M , sha256 : 1064f495ced9f3bcc3d0054ec91375c29bb3cb039bf1bf8b81785b9266634d61 , build time : Mon, 22 Jul 2024 19:49:01 UTC
  
linux-esx-docs-5.10.222-1.ph4.x86_64.rpm | size : 7.9M , sha256 : 11ce40424a449c15c4aa3404556ccf743e5debcb565e2c3de868b780981e7ca4 , build time : Mon, 22 Jul 2024 19:49:01 UTC
  
linux-oprofile-5.10.222-1.ph4.x86_64.rpm | size : 72K , sha256 : 32e8327bd3102215d3413265b02816ddc8a86dea7e2f6ff01ea9f513ed6a5339 , build time : Mon, 22 Jul 2024 19:49:03 UTC
  
linux-python3-perf-5.10.222-1.ph4.x86_64.rpm | size : 180K , sha256 : 9d49cc4d3e1b4ad375ae2e09a5b61b9bbd62ead4682a5862f13cc8a81d502c55 , build time : Mon, 22 Jul 2024 19:49:03 UTC
  
linux-secure-5.10.222-1.ph4.x86_64.rpm | size : 26M , sha256 : 737facf09d602ecf2f22851896f2db20f09b33f3b0613d8baaee8557fc9ff660 , build time : Mon, 22 Jul 2024 21:10:58 UTC
  
linux-secure-devel-5.10.222-1.ph4.x86_64.rpm | size : 12M , sha256 : 61deef9567b61ea15802e263dee25be8c6b8d5cb655bdf5b459045e72e789416 , build time : Mon, 22 Jul 2024 19:49:00 UTC
  
linux-secure-docs-5.10.222-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 67f40e49dc9a67cf80f8ad7fc3da14852929c9f74c4cd9e9f7fc4742d0c2ccef , build time : Mon, 22 Jul 2024 19:49:00 UTC
  
linux-tools-5.10.222-1.ph4.x86_64.rpm | size : 1.7M , sha256 : 6aec8a8a19d0995689343cc0e46762c0e5fd28c8bc9925db41c78c0f0dffd0bd , build time : Mon, 22 Jul 2024 19:49:03 UTC
  
linux-aws-5.10.222-1.ph4.x86_64.rpm | size : 25M , sha256 : 84a8955c9ecde44fbe04c5ce85427532000a751776459c62d016fbb55aa602cb , build time : Mon, 22 Jul 2024 19:49:03 UTC
  
linux-aws-devel-5.10.222-1.ph4.x86_64.rpm | size : 12M , sha256 : 33c9e43598cebc191e95723c86cb3c7560850b57ccb16d616606836c890c8d13 , build time : Mon, 22 Jul 2024 19:49:03 UTC
  
linux-aws-docs-5.10.222-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 595a8db2d21cc49d2d6669d83d028318b4e3a987a8fa63fe3999998f4d4fab2c , build time : Mon, 22 Jul 2024 19:49:03 UTC
  
linux-aws-drivers-gpu-5.10.222-1.ph4.x86_64.rpm | size : 2.3M , sha256 : c1a5d7ee5f7b82c91ffb4fa6260ffedb48c9b2f6f97820fab34fc668a9df5a73 , build time : Mon, 22 Jul 2024 19:49:03 UTC
  
linux-aws-oprofile-5.10.222-1.ph4.x86_64.rpm | size : 52K , sha256 : 33360ea53a1c96f942d91521452346a55182eb37f305af7195445e93008df0da , build time : Mon, 22 Jul 2024 19:49:03 UTC
  
linux-aws-sound-5.10.222-1.ph4.x86_64.rpm | size : 276K , sha256 : e3880b781d093f212526f3c5f2456abf0c41a69a4b8133ce3fe47db815370c19 , build time : Mon, 22 Jul 2024 19:49:03 UTC
