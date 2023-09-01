



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-3.0-0620
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2023-07-28
  
Affected Release: 3.0

## Details
  
Updates of ['grub2', 'lua', 'wireshark'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
wireshark - ['[CVE-2023-0667](https://nvd.nist.gov/vuln/detail/CVE-2023-0667)']

### Important
  
grub2 - ['[CVE-2021-3697](https://nvd.nist.gov/vuln/detail/CVE-2021-3697)']

### Moderate
  
lua - ['[CVE-2020-24370](https://nvd.nist.gov/vuln/detail/CVE-2020-24370)', '[CVE-2021-44647](https://nvd.nist.gov/vuln/detail/CVE-2021-44647)']
  
wireshark - ['[CVE-2023-0666](https://nvd.nist.gov/vuln/detail/CVE-2023-0666)', '[CVE-2023-3648](https://nvd.nist.gov/vuln/detail/CVE-2023-3648)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
grub2-2.06-7.ph3.x86_64.rpm | size : 5.9M , sha256 : ad87d0525bc8eba9ca58436ed14deacd7a82d60e16ed81c0193ce69ec226be04 , build time : Thu, 27 Jul 2023 22:42:20 UTC
  
grub2-efi-2.06-7.ph3.x86_64.rpm | size : 1.4M , sha256 : 692cdbe90ee20ae786ff9bd17f536c19c1d82d24f77878f2fcb4085ba6ea00b4 , build time : Thu, 27 Jul 2023 22:42:20 UTC
  
grub2-lang-2.06-7.ph3.x86_64.rpm | size : 1.7M , sha256 : db68771d0d4b173dda99ad4e1422da35f062a7b4e3b96ff875d7194a5798c860 , build time : Thu, 27 Jul 2023 22:42:20 UTC
  
grub2-pc-2.06-7.ph3.x86_64.rpm | size : 1.3M , sha256 : 5d43b403d70fe3962e983493d30d6b2e345234511406d57066905d5f11880a67 , build time : Thu, 27 Jul 2023 22:42:20 UTC
  
lua-5.3.6-1.ph3.x86_64.rpm | size : 320K , sha256 : 5bd5639460e898cdc19160f6f09e984e50b1607345a100fe7b2d4155222bc57c , build time : Thu, 27 Jul 2023 22:38:54 UTC
  
lua-devel-5.3.6-1.ph3.x86_64.rpm | size : 24K , sha256 : 23476041f7c74b9ad8ea6989997a11828bd0ba73653608f52b092208109187db , build time : Thu, 27 Jul 2023 22:38:54 UTC
  
wireshark-3.6.15-1.ph3.x86_64.rpm | size : 31M , sha256 : f309b9306891557a427baea20964de4437f67eaf6dfd0ba2a0920a70d68042ed , build time : Thu, 27 Jul 2023 22:41:11 UTC
  
wireshark-devel-3.6.15-1.ph3.x86_64.rpm | size : 1.1M , sha256 : 7d6ef3d0b23feaea723bf720107eb8477476a0ea16b2a760c0f1aae139cc4695 , build time : Thu, 27 Jul 2023 22:41:11 UTC
