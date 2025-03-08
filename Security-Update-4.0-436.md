



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-4.0-0436
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2023-07-25
  
Affected Release: 4.0

## Details
  
Updates of ['linux-rt', 'linux-secure', 'grub2', 'wireshark', 'linux-aws', 'openssl'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-rt - ['[CVE-2023-2124](https://nvd.nist.gov/vuln/detail/CVE-2023-2124)']
  
linux-secure - ['[CVE-2023-2124](https://nvd.nist.gov/vuln/detail/CVE-2023-2124)']
  
grub2 - ['[CVE-2022-28734](https://nvd.nist.gov/vuln/detail/CVE-2022-28734)']
  
linux-aws - ['[CVE-2023-2124](https://nvd.nist.gov/vuln/detail/CVE-2023-2124)']

### Moderate
  
linux-rt - ['[CVE-2023-3389](https://nvd.nist.gov/vuln/detail/CVE-2023-3389)']
  
linux-secure - ['[CVE-2023-3389](https://nvd.nist.gov/vuln/detail/CVE-2023-3389)']
  
grub2 - ['[CVE-2021-3695](https://nvd.nist.gov/vuln/detail/CVE-2021-3695)']
  
wireshark - ['[CVE-2023-3649](https://nvd.nist.gov/vuln/detail/CVE-2023-3649)', '[CVE-2023-3648](https://nvd.nist.gov/vuln/detail/CVE-2023-3648)']
  
linux-aws - ['[CVE-2023-3389](https://nvd.nist.gov/vuln/detail/CVE-2023-3389)']
  
openssl - ['[CVE-2023-3446](https://nvd.nist.gov/vuln/detail/CVE-2023-3446)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-rt', 'linux-secure', 'linux-aws'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-rt-5.10.186-1.ph4.x86_64.rpm | size : 31M , sha256 : 4a4f682030a1465b6dedf71bb23e806836528532e6bcf28220236532fc3c91c3 , build time : Mon, 24 Jul 2023 21:44:41 UTC
  
linux-rt-devel-5.10.186-1.ph4.x86_64.rpm | size : 12M , sha256 : 48180e495ba422a3c59d16fb9d829720056c3e88587b684855090f4ec628e09c , build time : Mon, 24 Jul 2023 20:11:12 UTC
  
linux-rt-docs-5.10.186-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 8d407dc10b38db5157458f076f5b0a63d9fc96f0e602360e5a02d413f43624ed , build time : Mon, 24 Jul 2023 20:11:12 UTC
  
linux-secure-5.10.186-1.ph4.x86_64.rpm | size : 26M , sha256 : a8911061f76cdcc34024e5ef4f8486542d32189bab81a9b1151b0c4cb8c838c3 , build time : Mon, 24 Jul 2023 21:46:33 UTC
  
linux-secure-devel-5.10.186-1.ph4.x86_64.rpm | size : 12M , sha256 : 6c7f3e983236d0c273857e8b40ba9619d92a71cfab4699f4dad9c514bf51ad34 , build time : Mon, 24 Jul 2023 20:10:54 UTC
  
linux-secure-docs-5.10.186-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 34886c3ba04055edd7525b798148198ed95aace9d9373bc82a98466a01dac400 , build time : Mon, 24 Jul 2023 20:10:54 UTC
  
grub2-2.06-7.ph4.x86_64.rpm | size : 1.7M , sha256 : b319584b4cf967aaa5f3cbe3425488b30b4e0bafb880891ac5e9ec82ddd4d810 , build time : Mon, 24 Jul 2023 20:11:01 UTC
  
grub2-efi-2.06-7.ph4.x86_64.rpm | size : 900K , sha256 : cd295c46ee93709e8c556a6df681db794712edd61a67b03ada1b995fdfd7f9e8 , build time : Mon, 24 Jul 2023 20:11:01 UTC
  
grub2-efi-image-2.06-7.ph4.x86_64.rpm | size : 308K , sha256 : ebd29a70976e6c13461f2b9b2fb4bb67aa87ae390d9dbecfbcca3e2db8ae18fc , build time : Mon, 24 Jul 2023 20:11:01 UTC
  
grub2-lang-2.06-7.ph4.x86_64.rpm | size : 764K , sha256 : dd7f7782ff1b8453e4af01e5d7350e188eb1a05becf958d24e997144c76d6a32 , build time : Mon, 24 Jul 2023 20:11:01 UTC
  
grub2-pc-2.06-7.ph4.x86_64.rpm | size : 872K , sha256 : be02e83bf196f272bc1d84fbe3e5e1a484688a9aad221231b4b4c4a59720f997 , build time : Mon, 24 Jul 2023 20:11:01 UTC
  
wireshark-4.0.7-1.ph4.x86_64.rpm | size : 26M , sha256 : 0bc09ab11f4abff22ef1f392b1d09cf55a8fb3d189b82041dc9405345aeced7e , build time : Mon, 24 Jul 2023 20:11:08 UTC
  
wireshark-devel-4.0.7-1.ph4.x86_64.rpm | size : 928K , sha256 : 07acc86fc87a17da6e084ec0e59a0be480f9cd80a0c9b15dbf22d609ffd6afe4 , build time : Mon, 24 Jul 2023 20:11:08 UTC
  
linux-aws-5.10.186-1.ph4.x86_64.rpm | size : 25M , sha256 : e2105f9ff0ba9ff240377591e5720fe4455712bc67ef2306df7bf6f0fbb2552c , build time : Mon, 24 Jul 2023 20:11:03 UTC
  
linux-aws-devel-5.10.186-1.ph4.x86_64.rpm | size : 12M , sha256 : 4624dce2edb414f9158aacb1a91cc5e73d7e645b305a49dfb9f38bde07f0987f , build time : Mon, 24 Jul 2023 20:11:03 UTC
  
linux-aws-docs-5.10.186-1.ph4.x86_64.rpm | size : 7.8M , sha256 : fdf2e6fcebaf97c034d7abb0f44cc0a4de158d07583c79ab0cdbae84e97cff32 , build time : Mon, 24 Jul 2023 20:11:03 UTC
  
linux-aws-drivers-gpu-5.10.186-1.ph4.x86_64.rpm | size : 2.3M , sha256 : 74d2ed86bdc33b6fd4d184f93ec2b6b4a1b95967d19ab4bd5e86ae8131f1c38e , build time : Mon, 24 Jul 2023 20:11:03 UTC
  
linux-aws-oprofile-5.10.186-1.ph4.x86_64.rpm | size : 48K , sha256 : f445f5909152f33a242e9738d8ebb15d231d7bf9b562250e6e6de3cfc2af912e , build time : Mon, 24 Jul 2023 20:11:03 UTC
  
linux-aws-sound-5.10.186-1.ph4.x86_64.rpm | size : 272K , sha256 : 4d1d02d3f184b9d33b9452be3956191d919ed0f7c75cd32488790b79ddf61261 , build time : Mon, 24 Jul 2023 20:11:03 UTC
  
openssl-3.0.9-3.ph4.x86_64.rpm | size : 2.3M , sha256 : cf1bf172e09124460a7bb73968e8a9994972decad5d1ae8b509712e0f47778fc , build time : Mon, 24 Jul 2023 20:06:32 UTC
  
openssl-c_rehash-3.0.9-3.ph4.x86_64.rpm | size : 16K , sha256 : afc8b322c65aa619ff4d82c94a84912faf4bcc86d511ff46e4a53065b690c878 , build time : Mon, 24 Jul 2023 20:06:32 UTC
  
openssl-devel-3.0.9-3.ph4.x86_64.rpm | size : 4.8M , sha256 : 8e128b8b378920ad7cefd41171cc1c5ee2ec2002d431707b9c84f0a45a466991 , build time : Mon, 24 Jul 2023 20:06:32 UTC
  
openssl-docs-3.0.9-3.ph4.x86_64.rpm | size : 2.0M , sha256 : d56d0073ed6853963efd5c07410fbc49f18aac085be4bf9b43882c2302ebeecf , build time : Mon, 24 Jul 2023 20:06:32 UTC
  
openssl-perl-3.0.9-3.ph4.x86_64.rpm | size : 20K , sha256 : 3482203bf25aa8112ff4a99f57d12f150ee481d020b28c27d2f0a551c888c7f5 , build time : Mon, 24 Jul 2023 20:06:32 UTC
