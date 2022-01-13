



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-0001
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2021-03-02
  
Affected Release: 4.0

## Details
  
Updates of ['openvswitch', 'glib', 'grub2'] packages of Photon OS have been released.
## Affected Packages

### Important
  
openvswitch - ['[CVE-2020-35498](https://nvd.nist.gov/vuln/detail/CVE-2020-35498)']
  
glib - ['[CVE-2021-27219](https://nvd.nist.gov/vuln/detail/CVE-2021-27219)', 
'[CVE-2021-27218](https://nvd.nist.gov/vuln/detail/CVE-2021-27218)']
  
grub2 - ['[CVE-2020-25647](https://nvd.nist.gov/vuln/detail/CVE-2020-25647)', 
'[CVE-2020-14372](https://nvd.nist.gov/vuln/detail/CVE-2020-14372)', 
'[CVE-2020-25632](https://nvd.nist.gov/vuln/detail/CVE-2020-25632)', 
'[CVE-2020-27779](https://nvd.nist.gov/vuln/detail/CVE-2020-27779)', 
'[CVE-2021-20233](https://nvd.nist.gov/vuln/detail/CVE-2021-20233)']

### Moderate
  
grub2 - ['[CVE-2021-3418](https://nvd.nist.gov/vuln/detail/CVE-2021-3418)', 
'[CVE-2020-27749](https://nvd.nist.gov/vuln/detail/CVE-2020-27749)', 
'[CVE-2021-20225](https://nvd.nist.gov/vuln/detail/CVE-2021-20225)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
openvswitch-devel-2.14.0-4.ph4.aarch64.rpm | size : 128K , sha256 : 
83f9627788758ad76c00642007f729729074b7d674e594f4cd8f440645b4e202 , build time : Tue, 02 Mar 2021 18:38:13 UTC
  
python3-openvswitch-2.14.0-4.ph4.x86_64.rpm | size : 96K , sha256 : 
bfa6cff3ea6f77a999f14df93be1ab1efc2726018821a5edbe25f0bd5b3465b8 , build time : Tue, 02 Mar 2021 18:27:24 UTC
  
openvswitch-devel-2.14.0-4.ph4.x86_64.rpm | size : 128K , sha256 : 
771c0e55401810940402ed458449aab10f3a0d7d3c28dd354f43a6e413415b31 , build time : Tue, 02 Mar 2021 18:27:24 UTC
  
openvswitch-devel-static-2.14.0-4.ph4.x86_64.rpm | size : 1.5M , sha256 : 
19ceae29f713c1f574691459800fabd5b5bda994d81fd819fa532ccfd29bf799 , build time : Tue, 02 Mar 2021 18:27:24 UTC
  
openvswitch-doc-2.14.0-4.ph4.x86_64.rpm | size : 292K , sha256 : 
345b41a8330315044180c27b7bac79f112f4a0b0298c4616c1c37b063fe00e57 , build time : Tue, 02 Mar 2021 18:27:24 UTC
  
glib-schemas-2.66.7-1.ph4.aarch64.rpm | size : 40K , sha256 : 
336cc2b8cb71751406a35187e18f42f861ddbe820258c9950cc3115b6e329267 , build time : Tue, 02 Mar 2021 18:25:22 UTC
  
glib-devel-2.66.7-1.ph4.x86_64.rpm | size : 1.7M , sha256 : 
bc9637f5624db10fd4bd8ad8463386c983bf660d34ea17c76c21bf40a604f5d4 , build time : Tue, 02 Mar 2021 18:21:14 UTC
  
glib-schemas-2.66.7-1.ph4.aarch64.rpm | size : 40K , sha256 : 
336cc2b8cb71751406a35187e18f42f861ddbe820258c9950cc3115b6e329267 , build time : Tue, 02 Mar 2021 18:25:22 UTC
  
glib-doc-2.66.7-1.ph4.noarch.rpm | size : 1.4M , sha256 : 
5985eeb4705c2132e338619b0af867429b627a324f93f279a3e7be8e513a6d46 , build time : Tue, 02 Mar 2021 18:21:14 UTC
  
grub2-lang-2.04-3.ph4.aarch64.rpm | size : 732K , sha256 : 
3820351d49d34b3f2285b71cfb4e0538835211b29002bf9e9e7d6dd3373a5ab3 , build time : Tue, 02 Mar 2021 18:38:13 UTC
  
grub2-lang-2.04-3.ph4.x86_64.rpm | size : 732K , sha256 : 
22cf57f6d32dfad3c0d7c6113930f8b9650675f79421227546df402f86ebd01b , build time : Tue, 02 Mar 2021 18:27:24 UTC
  
grub2-pc-2.04-3.ph4.x86_64.rpm | size : 3.5M , sha256 : cba3acaf1697fce6938e6247425dfa52868cf23ad0b453a7d37cd8ee4f2b9232
 , build time : Tue, 02 Mar 2021 18:27:24 UTC
  
grub2-efi-image-2.04-3.ph4.aarch64.rpm | size : 304K , sha256 : 
c77872c80b94e61b3b13607685b484169af20f87c0e455f095131449bb97aa60 , build time : Tue, 02 Mar 2021 18:38:13 UTC
  
grub2-efi-image-2.04-3.ph4.x86_64.rpm | size : 304K , sha256 : 
f95aee4a95e3c717e180db532367ff52d986869b81b0cb013660442ba79369a3 , build time : Tue, 02 Mar 2021 18:27:24 UTC
  
grub2-lang-2.04-3.ph4.aarch64.rpm | size : 732K , sha256 : 
3820351d49d34b3f2285b71cfb4e0538835211b29002bf9e9e7d6dd3373a5ab3 , build time : Tue, 02 Mar 2021 18:38:13 UTC
  
grub2-lang-2.04-3.ph4.x86_64.rpm | size : 732K , sha256 : 
22cf57f6d32dfad3c0d7c6113930f8b9650675f79421227546df402f86ebd01b , build time : Tue, 02 Mar 2021 18:27:24 UTC
  
grub2-pc-2.04-3.ph4.x86_64.rpm | size : 3.5M , sha256 : cba3acaf1697fce6938e6247425dfa52868cf23ad0b453a7d37cd8ee4f2b9232
 , build time : Tue, 02 Mar 2021 18:27:24 UTC
  
grub2-efi-image-2.04-3.ph4.aarch64.rpm | size : 304K , sha256 : 
c77872c80b94e61b3b13607685b484169af20f87c0e455f095131449bb97aa60 , build time : Tue, 02 Mar 2021 18:38:13 UTC
  
grub2-efi-image-2.04-3.ph4.x86_64.rpm | size : 304K , sha256 : 
f95aee4a95e3c717e180db532367ff52d986869b81b0cb013660442ba79369a3 , build time : Tue, 02 Mar 2021 18:27:24 UTC
