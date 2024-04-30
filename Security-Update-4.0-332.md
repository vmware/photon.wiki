



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-4.0-0332
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2023-02-14
  
Affected Release: 4.0

## Details
  
Updates of ['linux-rt', 'linux', 'linux-aws', 'linux-secure'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2022-3424](https://nvd.nist.gov/vuln/detail/CVE-2022-3424)', '[CVE-2023-0266](https://nvd.nist.gov/vuln/detail/CVE-2023-0266)', '[CVE-2023-0179](https://nvd.nist.gov/vuln/detail/CVE-2023-0179)']

### Moderate
  
linux-rt - ['[CVE-2022-36280](https://nvd.nist.gov/vuln/detail/CVE-2022-36280)', '[CVE-2023-23455](https://nvd.nist.gov/vuln/detail/CVE-2023-23455)', '[CVE-2023-0394](https://nvd.nist.gov/vuln/detail/CVE-2023-0394)', '[CVE-2023-23454](https://nvd.nist.gov/vuln/detail/CVE-2023-23454)']
  
linux - ['[CVE-2022-47929](https://nvd.nist.gov/vuln/detail/CVE-2022-47929)', '[CVE-2023-23455](https://nvd.nist.gov/vuln/detail/CVE-2023-23455)', '[CVE-2022-41218](https://nvd.nist.gov/vuln/detail/CVE-2022-41218)', '[CVE-2023-0394](https://nvd.nist.gov/vuln/detail/CVE-2023-0394)', '[CVE-2023-28328](https://nvd.nist.gov/vuln/detail/CVE-2023-28328)', '[CVE-2022-36280](https://nvd.nist.gov/vuln/detail/CVE-2022-36280)', '[CVE-2022-4382](https://nvd.nist.gov/vuln/detail/CVE-2022-4382)', '[CVE-2023-23454](https://nvd.nist.gov/vuln/detail/CVE-2023-23454)', '[CVE-2023-0458](https://nvd.nist.gov/vuln/detail/CVE-2023-0458)']
  
linux-aws - ['[CVE-2022-36280](https://nvd.nist.gov/vuln/detail/CVE-2022-36280)', '[CVE-2023-23455](https://nvd.nist.gov/vuln/detail/CVE-2023-23455)', '[CVE-2023-0394](https://nvd.nist.gov/vuln/detail/CVE-2023-0394)', '[CVE-2023-23454](https://nvd.nist.gov/vuln/detail/CVE-2023-23454)']
  
linux-secure - ['[CVE-2022-36280](https://nvd.nist.gov/vuln/detail/CVE-2022-36280)', '[CVE-2023-23455](https://nvd.nist.gov/vuln/detail/CVE-2023-23455)', '[CVE-2023-0394](https://nvd.nist.gov/vuln/detail/CVE-2023-0394)', '[CVE-2023-23454](https://nvd.nist.gov/vuln/detail/CVE-2023-23454)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-rt', 'linux', 'linux-aws', 'linux-secure'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-rt-5.10.165-1.ph4.x86_64.rpm | size : 30M , sha256 : 26bf80befdd5c88b465b1907bec770c91943ff3dab7de02e7059dba6d3a0c86d , build time : Mon, 13 Feb 2023 22:31:27 UTC
  
linux-rt-devel-5.10.165-1.ph4.x86_64.rpm | size : 12M , sha256 : 67221cf7fd2e83fbea84f070c0e69fbc9a6e9c5d06e2f517531a1603a915a171 , build time : Mon, 13 Feb 2023 21:02:18 UTC
  
linux-rt-docs-5.10.165-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 225d88e3050d93cbebfe1c23af39f42f92e85cd0394e73d55154bf62cf259026 , build time : Mon, 13 Feb 2023 21:02:18 UTC
  
linux-5.10.165-1.ph4.x86_64.rpm | size : 31M , sha256 : 1242b40d67f9f70d848600abd11e8823989963f60f2d75ff76f7f7ad9c299e6a , build time : Mon, 13 Feb 2023 22:29:22 UTC
  
linux-api-headers-5.10.165-1.ph4.noarch.rpm | size : 1.3M , sha256 : 45b67ba84e70733c6d9099346f0ca87d7a96efb5b53973f3e55109cca33ecc8d , build time : Mon, 13 Feb 2023 21:00:21 UTC
  
linux-aws-5.10.165-1.ph4.x86_64.rpm | size : 24M , sha256 : 1f7a31114e4ae66510b6330b0e56c4a26ec3160651275bf7557e9449a20761c5 , build time : Mon, 13 Feb 2023 21:02:10 UTC
  
linux-aws-devel-5.10.165-1.ph4.x86_64.rpm | size : 12M , sha256 : c35d33d057b4c0145a1b94fe7dd5672972683435c65d7e7883b829c104d97ae0 , build time : Mon, 13 Feb 2023 21:02:10 UTC
  
linux-aws-docs-5.10.165-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 198891eb1e2cfcedab9fe31eb13fd4ddab154730654a866c0cee5d0e0a425665 , build time : Mon, 13 Feb 2023 21:02:10 UTC
  
linux-aws-drivers-gpu-5.10.165-1.ph4.x86_64.rpm | size : 2.3M , sha256 : af73c621c7a9d14ac6692eb356eabd1fbe0dd95053edb78faf41008da4d8d5bf , build time : Mon, 13 Feb 2023 21:02:10 UTC
  
linux-aws-oprofile-5.10.165-1.ph4.x86_64.rpm | size : 44K , sha256 : d71c64bea2594c0854f54461a285aedc30dd912aa8d6e685bb4e22bac15923f9 , build time : Mon, 13 Feb 2023 21:02:10 UTC
  
linux-aws-sound-5.10.165-1.ph4.x86_64.rpm | size : 268K , sha256 : c1c1ff16f3a63a9b45c6449493dac93874a691d2ba8b10b892b3b631bd32d870 , build time : Mon, 13 Feb 2023 21:02:10 UTC
  
linux-devel-5.10.165-1.ph4.x86_64.rpm | size : 12M , sha256 : 8c6844c2e83e9706d3da94c0c0cdbbc2c05b626531942fb5aaafaa92a301a820 , build time : Mon, 13 Feb 2023 21:02:11 UTC
  
linux-docs-5.10.165-1.ph4.x86_64.rpm | size : 7.9M , sha256 : a76293b782001e7a83b4a007c34dcbbc298683afad88ddfeb80a9951eae0bd18 , build time : Mon, 13 Feb 2023 21:02:11 UTC
  
linux-drivers-gpu-5.10.165-1.ph4.x86_64.rpm | size : 3.8M , sha256 : 4a56a13aeb11ab9b37f6b943e19362dcfd10f019c318fe10c1b8165e51e0cd1d , build time : Mon, 13 Feb 2023 21:02:11 UTC
  
linux-drivers-intel-sgx-5.10.165-1.ph4.x86_64.rpm | size : 60K , sha256 : 06144966c6bdcee1cf5119ab5d82e3d2b5c0c7a57af7550355b24d7ed965bcde , build time : Mon, 13 Feb 2023 21:02:11 UTC
  
linux-drivers-sound-5.10.165-1.ph4.x86_64.rpm | size : 660K , sha256 : acf8a32e1aa959ffa217f83266731f1dfd891435fb03efd4a93cde60818a5785 , build time : Mon, 13 Feb 2023 21:02:11 UTC
  
linux-esx-5.10.165-1.ph4.x86_64.rpm | size : 14M , sha256 : c9cbbd584397fb8bcb81dff389bc023a87082941899f2197a475a8bd7080cd33 , build time : Mon, 13 Feb 2023 22:28:48 UTC
  
linux-esx-devel-5.10.165-1.ph4.x86_64.rpm | size : 11M , sha256 : faac4a124d948b04c209758913d14cbd48134ceb626e8f44c910d3e0e635627e , build time : Mon, 13 Feb 2023 21:02:01 UTC
  
linux-esx-docs-5.10.165-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 30d28f78930f32e22e94571c886f1dbc8db970adc89d3344207c97102af009b6 , build time : Mon, 13 Feb 2023 21:02:01 UTC
  
linux-oprofile-5.10.165-1.ph4.x86_64.rpm | size : 68K , sha256 : 68bada96f326ba0eea6d7e8e40b2d3bb99467540ea1db276969b279c41a03328 , build time : Mon, 13 Feb 2023 21:02:11 UTC
  
linux-python3-perf-5.10.165-1.ph4.x86_64.rpm | size : 172K , sha256 : d262ca02fbb621ec3e266612d5147f577793953fe96e778320902c4c604ff5c4 , build time : Mon, 13 Feb 2023 21:02:11 UTC
  
linux-rt-5.10.165-1.ph4.x86_64.rpm | size : 30M , sha256 : 26bf80befdd5c88b465b1907bec770c91943ff3dab7de02e7059dba6d3a0c86d , build time : Mon, 13 Feb 2023 22:31:27 UTC
  
linux-rt-devel-5.10.165-1.ph4.x86_64.rpm | size : 12M , sha256 : 67221cf7fd2e83fbea84f070c0e69fbc9a6e9c5d06e2f517531a1603a915a171 , build time : Mon, 13 Feb 2023 21:02:18 UTC
  
linux-rt-docs-5.10.165-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 225d88e3050d93cbebfe1c23af39f42f92e85cd0394e73d55154bf62cf259026 , build time : Mon, 13 Feb 2023 21:02:18 UTC
  
linux-secure-5.10.165-1.ph4.x86_64.rpm | size : 26M , sha256 : cec33cd4211566110ca6eaee236bdd645756c42521d020109231dbbebcb5cf57 , build time : Mon, 13 Feb 2023 22:29:01 UTC
  
linux-secure-devel-5.10.165-1.ph4.x86_64.rpm | size : 12M , sha256 : 142bb2bd1a30aec0c839ec605ea622855d53b13ffb76d67a838e4e051ec12883 , build time : Mon, 13 Feb 2023 21:02:00 UTC
  
linux-secure-docs-5.10.165-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 799c0196b937b0186103a3425517c162676dba1c9bacecf3e9a7f9b5f8d0d497 , build time : Mon, 13 Feb 2023 21:02:00 UTC
  
linux-tools-5.10.165-1.ph4.x86_64.rpm | size : 1.7M , sha256 : 0d0548e843b89e80af809262fc7a29c0ff22952b4fa07a173762e03a4f9bff63 , build time : Mon, 13 Feb 2023 21:02:11 UTC
  
linux-aws-5.10.165-1.ph4.x86_64.rpm | size : 24M , sha256 : 1f7a31114e4ae66510b6330b0e56c4a26ec3160651275bf7557e9449a20761c5 , build time : Mon, 13 Feb 2023 21:02:10 UTC
  
linux-aws-devel-5.10.165-1.ph4.x86_64.rpm | size : 12M , sha256 : c35d33d057b4c0145a1b94fe7dd5672972683435c65d7e7883b829c104d97ae0 , build time : Mon, 13 Feb 2023 21:02:10 UTC
  
linux-aws-docs-5.10.165-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 198891eb1e2cfcedab9fe31eb13fd4ddab154730654a866c0cee5d0e0a425665 , build time : Mon, 13 Feb 2023 21:02:10 UTC
  
linux-aws-drivers-gpu-5.10.165-1.ph4.x86_64.rpm | size : 2.3M , sha256 : af73c621c7a9d14ac6692eb356eabd1fbe0dd95053edb78faf41008da4d8d5bf , build time : Mon, 13 Feb 2023 21:02:10 UTC
  
linux-aws-oprofile-5.10.165-1.ph4.x86_64.rpm | size : 44K , sha256 : d71c64bea2594c0854f54461a285aedc30dd912aa8d6e685bb4e22bac15923f9 , build time : Mon, 13 Feb 2023 21:02:10 UTC
  
linux-aws-sound-5.10.165-1.ph4.x86_64.rpm | size : 268K , sha256 : c1c1ff16f3a63a9b45c6449493dac93874a691d2ba8b10b892b3b631bd32d870 , build time : Mon, 13 Feb 2023 21:02:10 UTC
  
linux-secure-5.10.165-1.ph4.x86_64.rpm | size : 26M , sha256 : cec33cd4211566110ca6eaee236bdd645756c42521d020109231dbbebcb5cf57 , build time : Mon, 13 Feb 2023 22:29:01 UTC
  
linux-secure-devel-5.10.165-1.ph4.x86_64.rpm | size : 12M , sha256 : 142bb2bd1a30aec0c839ec605ea622855d53b13ffb76d67a838e4e051ec12883 , build time : Mon, 13 Feb 2023 21:02:00 UTC
  
linux-secure-docs-5.10.165-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 799c0196b937b0186103a3425517c162676dba1c9bacecf3e9a7f9b5f8d0d497 , build time : Mon, 13 Feb 2023 21:02:00 UTC
