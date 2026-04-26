



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-4.0-0693
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2024-09-13
  
Affected Release: 4.0

## Details
  
Updates of ['linux-aws', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-aws - ['[CVE-2024-44999](https://nvd.nist.gov/vuln/detail/CVE-2024-44999)', '[CVE-2024-44998](https://nvd.nist.gov/vuln/detail/CVE-2024-44998)', '[CVE-2024-41011](https://nvd.nist.gov/vuln/detail/CVE-2024-41011)', '[CVE-2024-44987](https://nvd.nist.gov/vuln/detail/CVE-2024-44987)']
  
linux - ['[CVE-2024-44999](https://nvd.nist.gov/vuln/detail/CVE-2024-44999)', '[CVE-2024-46674](https://nvd.nist.gov/vuln/detail/CVE-2024-46674)', '[CVE-2024-44998](https://nvd.nist.gov/vuln/detail/CVE-2024-44998)', '[CVE-2024-44987](https://nvd.nist.gov/vuln/detail/CVE-2024-44987)', '[CVE-2024-45026](https://nvd.nist.gov/vuln/detail/CVE-2024-45026)', '[CVE-2024-41011](https://nvd.nist.gov/vuln/detail/CVE-2024-41011)', '[CVE-2024-46673](https://nvd.nist.gov/vuln/detail/CVE-2024-46673)']

### Moderate
  
linux-aws - ['[CVE-2024-43884](https://nvd.nist.gov/vuln/detail/CVE-2024-43884)', '[CVE-2024-45006](https://nvd.nist.gov/vuln/detail/CVE-2024-45006)', '[CVE-2024-41098](https://nvd.nist.gov/vuln/detail/CVE-2024-41098)', '[CVE-2024-44990](https://nvd.nist.gov/vuln/detail/CVE-2024-44990)', '[CVE-2024-44946](https://nvd.nist.gov/vuln/detail/CVE-2024-44946)', '[CVE-2024-44995](https://nvd.nist.gov/vuln/detail/CVE-2024-44995)', '[CVE-2024-44989](https://nvd.nist.gov/vuln/detail/CVE-2024-44989)']
  
linux - ['[CVE-2023-31083](https://nvd.nist.gov/vuln/detail/CVE-2023-31083)', '[CVE-2024-45018](https://nvd.nist.gov/vuln/detail/CVE-2024-45018)', '[CVE-2024-46707](https://nvd.nist.gov/vuln/detail/CVE-2024-46707)', '[CVE-2024-45006](https://nvd.nist.gov/vuln/detail/CVE-2024-45006)', '[CVE-2024-45008](https://nvd.nist.gov/vuln/detail/CVE-2024-45008)', '[CVE-2024-46679](https://nvd.nist.gov/vuln/detail/CVE-2024-46679)', '[CVE-2022-48875](https://nvd.nist.gov/vuln/detail/CVE-2022-48875)', '[CVE-2024-45021](https://nvd.nist.gov/vuln/detail/CVE-2024-45021)', '[CVE-2024-44947](https://nvd.nist.gov/vuln/detail/CVE-2024-44947)', '[CVE-2024-44995](https://nvd.nist.gov/vuln/detail/CVE-2024-44995)', '[CVE-2024-45028](https://nvd.nist.gov/vuln/detail/CVE-2024-45028)', '[CVE-2024-43884](https://nvd.nist.gov/vuln/detail/CVE-2024-43884)', '[CVE-2024-46685](https://nvd.nist.gov/vuln/detail/CVE-2024-46685)', '[CVE-2024-46702](https://nvd.nist.gov/vuln/detail/CVE-2024-46702)', '[CVE-2024-45003](https://nvd.nist.gov/vuln/detail/CVE-2024-45003)', '[CVE-2024-45025](https://nvd.nist.gov/vuln/detail/CVE-2024-45025)', '[CVE-2024-41098](https://nvd.nist.gov/vuln/detail/CVE-2024-41098)', '[CVE-2024-46689](https://nvd.nist.gov/vuln/detail/CVE-2024-46689)', '[CVE-2024-46676](https://nvd.nist.gov/vuln/detail/CVE-2024-46676)', '[CVE-2024-44946](https://nvd.nist.gov/vuln/detail/CVE-2024-44946)', '[CVE-2024-44988](https://nvd.nist.gov/vuln/detail/CVE-2024-44988)', '[CVE-2023-52918](https://nvd.nist.gov/vuln/detail/CVE-2023-52918)', '[CVE-2024-38618](https://nvd.nist.gov/vuln/detail/CVE-2024-38618)', '[CVE-2022-48850](https://nvd.nist.gov/vuln/detail/CVE-2022-48850)', '[CVE-2024-45016](https://nvd.nist.gov/vuln/detail/CVE-2024-45016)', '[CVE-2024-44990](https://nvd.nist.gov/vuln/detail/CVE-2024-44990)', '[CVE-2024-44989](https://nvd.nist.gov/vuln/detail/CVE-2024-44989)', '[CVE-2024-46675](https://nvd.nist.gov/vuln/detail/CVE-2024-46675)', '[CVE-2020-16120](https://nvd.nist.gov/vuln/detail/CVE-2020-16120)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-aws', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-aws-5.10.225-1.ph4.x86_64.rpm | size : 25M , sha256 : 092b8e900adeac6ee988407ee3414e74bff65de963605788420502077005e20c , build time : Fri, 13 Sep 2024 14:48:40 UTC
  
linux-aws-devel-5.10.225-1.ph4.x86_64.rpm | size : 12M , sha256 : 4306821fa10975cfa9228c8ab21a9c247a8b964b2a9d7d9d1eb5b4a359662e9e , build time : Fri, 13 Sep 2024 14:48:40 UTC
  
linux-aws-docs-5.10.225-1.ph4.x86_64.rpm | size : 7.8M , sha256 : d2e150bd24e81555277a38336faedd484e27dc80de75d3a41ef4ec383eb89dfe , build time : Fri, 13 Sep 2024 14:48:40 UTC
  
linux-aws-drivers-gpu-5.10.225-1.ph4.x86_64.rpm | size : 2.3M , sha256 : 9342258e508dc4a8b989e96dc1d2ba6964b9cca2d351ec2a9a50e8bf74b68b35 , build time : Fri, 13 Sep 2024 14:48:40 UTC
  
linux-aws-oprofile-5.10.225-1.ph4.x86_64.rpm | size : 52K , sha256 : 56a94d292bbee1088301269d1961d3f9e739c10f58bcacfda9ee7cb34ea13102 , build time : Fri, 13 Sep 2024 14:48:40 UTC
  
linux-aws-sound-5.10.225-1.ph4.x86_64.rpm | size : 276K , sha256 : 72191213bd05f201438e5f0127a9a0d5c3fc9bdb21420685af5e6e3a9eb919fe , build time : Fri, 13 Sep 2024 14:48:40 UTC
  
linux-5.10.225-1.ph4.x86_64.rpm | size : 32M , sha256 : 484334b106e0e70ae7b261090acb309f31fbbc8fe2494bd3c17b3206a12c2550 , build time : Fri, 13 Sep 2024 16:08:00 UTC
  
linux-aws-5.10.225-1.ph4.x86_64.rpm | size : 25M , sha256 : 092b8e900adeac6ee988407ee3414e74bff65de963605788420502077005e20c , build time : Fri, 13 Sep 2024 14:48:40 UTC
  
linux-aws-devel-5.10.225-1.ph4.x86_64.rpm | size : 12M , sha256 : 4306821fa10975cfa9228c8ab21a9c247a8b964b2a9d7d9d1eb5b4a359662e9e , build time : Fri, 13 Sep 2024 14:48:40 UTC
  
linux-aws-docs-5.10.225-1.ph4.x86_64.rpm | size : 7.8M , sha256 : d2e150bd24e81555277a38336faedd484e27dc80de75d3a41ef4ec383eb89dfe , build time : Fri, 13 Sep 2024 14:48:40 UTC
  
linux-aws-drivers-gpu-5.10.225-1.ph4.x86_64.rpm | size : 2.3M , sha256 : 9342258e508dc4a8b989e96dc1d2ba6964b9cca2d351ec2a9a50e8bf74b68b35 , build time : Fri, 13 Sep 2024 14:48:40 UTC
  
linux-aws-oprofile-5.10.225-1.ph4.x86_64.rpm | size : 52K , sha256 : 56a94d292bbee1088301269d1961d3f9e739c10f58bcacfda9ee7cb34ea13102 , build time : Fri, 13 Sep 2024 14:48:40 UTC
  
linux-aws-sound-5.10.225-1.ph4.x86_64.rpm | size : 276K , sha256 : 72191213bd05f201438e5f0127a9a0d5c3fc9bdb21420685af5e6e3a9eb919fe , build time : Fri, 13 Sep 2024 14:48:40 UTC
  
linux-devel-5.10.225-1.ph4.x86_64.rpm | size : 12M , sha256 : 2358bce158d8eae5275d9f8bae19cf169153a4a8f8406dbdc13f69b354e98599 , build time : Fri, 13 Sep 2024 14:48:40 UTC
  
linux-docs-5.10.225-1.ph4.x86_64.rpm | size : 7.9M , sha256 : ab985deae4d478b96b9aca9f3162caa2b129c6b70a126e2232ef30c6fe68f332 , build time : Fri, 13 Sep 2024 14:48:40 UTC
  
linux-drivers-gpu-5.10.225-1.ph4.x86_64.rpm | size : 3.8M , sha256 : 76647184334cae1448a39c61daa4ef681d33da2d9ea91bd5d109040429f0cbea , build time : Fri, 13 Sep 2024 14:48:40 UTC
  
linux-drivers-intel-sgx-5.10.225-1.ph4.x86_64.rpm | size : 68K , sha256 : 57e93afe57f5579381b5e63765e0580d87e04647942c793a39e181a7ab2e0fa2 , build time : Fri, 13 Sep 2024 14:48:40 UTC
  
linux-drivers-sound-5.10.225-1.ph4.x86_64.rpm | size : 668K , sha256 : a34f57c5562312f1d82ca97c5cbb8efbc3600725125ab840f233667feed1918d , build time : Fri, 13 Sep 2024 14:48:40 UTC
  
linux-esx-5.10.225-1.ph4.x86_64.rpm | size : 14M , sha256 : a354f14d6d7e54d2f0e80168bee8d2eec95648e364051c8d729bc590c9606115 , build time : Fri, 13 Sep 2024 16:06:42 UTC
  
linux-esx-devel-5.10.225-1.ph4.x86_64.rpm | size : 11M , sha256 : 410abfdef8aeef77134bda771f59902f602a5cadc95d4497fe166fd95b1254d0 , build time : Fri, 13 Sep 2024 14:48:37 UTC
  
linux-esx-docs-5.10.225-1.ph4.x86_64.rpm | size : 7.9M , sha256 : a45863c217674c03a6d72c2f0d6ca573696868720c5d3b02f6f4a5123ecdf7a9 , build time : Fri, 13 Sep 2024 14:48:37 UTC
  
linux-oprofile-5.10.225-1.ph4.x86_64.rpm | size : 76K , sha256 : 3ebffcefdaeec349319e2577197a0d09762094f26ead9099c1533c3698b406d0 , build time : Fri, 13 Sep 2024 14:48:40 UTC
  
linux-python3-perf-5.10.225-1.ph4.x86_64.rpm | size : 180K , sha256 : 7fa8cf7701af59ce7dd68b1a85b62e9ff01924ecfce081e93bc9508e08fd473c , build time : Fri, 13 Sep 2024 14:48:40 UTC
  
linux-secure-5.10.225-1.ph4.x86_64.rpm | size : 26M , sha256 : d4f0e47c5a411fdc263767cdfa8ae9b70a48ac6288b52fcc1e350bacffa9d6e4 , build time : Fri, 13 Sep 2024 16:07:27 UTC
  
linux-secure-devel-5.10.225-1.ph4.x86_64.rpm | size : 12M , sha256 : 4548a9b348390cb2f2bf0ab6bc7cd5548d2366cc8f5cdbc5f13116cab3cb923d , build time : Fri, 13 Sep 2024 14:48:36 UTC
  
linux-secure-docs-5.10.225-1.ph4.x86_64.rpm | size : 7.8M , sha256 : d3e321a39d764374f6edb8e06a66fab70e62cf7206930b23c2676faca86da062 , build time : Fri, 13 Sep 2024 14:48:36 UTC
  
linux-tools-5.10.225-1.ph4.x86_64.rpm | size : 1.7M , sha256 : 40c189112c17ff5d676496546eaeb51371b1d2fe7cfbdfdab7cc7fd812b72ea7 , build time : Fri, 13 Sep 2024 14:48:40 UTC
