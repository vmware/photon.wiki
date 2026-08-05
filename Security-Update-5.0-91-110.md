



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-5.0-91-0110
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2023-10-06
  
Affected Release: 5.0-91

## Details
  
Updates of ['apr-util', 'glibc'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
glibc - ['[CVE-2023-0687](https://nvd.nist.gov/vuln/detail/CVE-2023-0687)']

### Important
  
glibc - ['[CVE-2023-5156](https://nvd.nist.gov/vuln/detail/CVE-2023-5156)', '[CVE-2023-4911](https://nvd.nist.gov/vuln/detail/CVE-2023-4911)']

### Moderate
  
apr-util - ['[CVE-2022-25147](https://nvd.nist.gov/vuln/detail/CVE-2022-25147)']
  
glibc - ['[CVE-2023-4527](https://nvd.nist.gov/vuln/detail/CVE-2023-4527)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['glibc'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
apr-util-1.6.3-1.ph5.x86_64.rpm | size : 108K , sha256 : 01494c87f4875c76df2938ae9ee35319076e47d975b897a19d7889188c982cbd , build time : Fri, 06 Oct 2023 20:11:41 UTC
  
apr-util-devel-1.6.3-1.ph5.x86_64.rpm | size : 152K , sha256 : 710c87f86af05a84a58396e85bab8fb724ab03ebf85112df7cfede7dfff97eb0 , build time : Fri, 06 Oct 2023 20:11:41 UTC
  
apr-util-ldap-1.6.3-1.ph5.x86_64.rpm | size : 16K , sha256 : 2b4c2d6405cbbc37bb6966eb9686f4695c313fc07f45875fc0c83adc5d198315 , build time : Fri, 06 Oct 2023 20:11:41 UTC
  
apr-util-pgsql-1.6.3-1.ph5.x86_64.rpm | size : 24K , sha256 : cb9d102288246d9dbbe343784ecca119298b4636e261cc6a05d06d37d5324ad2 , build time : Fri, 06 Oct 2023 20:11:41 UTC
  
apr-util-sqlite-1.6.3-1.ph5.x86_64.rpm | size : 20K , sha256 : 360a999e7c79b5a6385b5bee6bacdbf2719381b9867dca828b3dfbdd74eb1d98 , build time : Fri, 06 Oct 2023 20:11:41 UTC
  
glibc-2.36-8.ph5.x86_64.rpm | size : 1.9M , sha256 : f896ba0e5ed85c9395d7934fab3723b5ff93a3b58adb2fdbb45518cc04656713 , build time : Fri, 06 Oct 2023 20:06:50 UTC
  
glibc-devel-2.36-8.ph5.x86_64.rpm | size : 2.0M , sha256 : 3aa273c9f105cb60bbd761658e6950b7f4018d43b42f9537c91455ea594e77fc , build time : Fri, 06 Oct 2023 20:06:50 UTC
  
glibc-i18n-2.36-8.ph5.x86_64.rpm | size : 3.3M , sha256 : c5f4a387391fb8047ef35289fd9a53f6266505a12e6575b2d7b433f268cfedbc , build time : Fri, 06 Oct 2023 20:06:50 UTC
  
glibc-iconv-2.36-8.ph5.x86_64.rpm | size : 1.6M , sha256 : 161403f9067bd78f5030b1c88db24cf9024e54de9310bc56b6543b5ea7db878b , build time : Fri, 06 Oct 2023 20:06:50 UTC
  
glibc-lang-2.36-8.ph5.x86_64.rpm | size : 708K , sha256 : 533fef043f061b992d18545c599cec700aa6a1e96aaff52502da14722d68775e , build time : Fri, 06 Oct 2023 20:06:50 UTC
  
glibc-libs-2.36-8.ph5.x86_64.rpm | size : 1.7M , sha256 : 1dbe6f4e83059b8f6cc603bf4e03ee6283e30c1fd16d65df47bf73132b9b8606 , build time : Fri, 06 Oct 2023 20:06:50 UTC
  
glibc-nscd-2.36-8.ph5.x86_64.rpm | size : 80K , sha256 : 3d898fd038f0fc352ba8ea7953729ae51408b864c566d89e09655a373ce233e2 , build time : Fri, 06 Oct 2023 20:06:50 UTC
  
glibc-tools-2.36-8.ph5.x86_64.rpm | size : 348K , sha256 : 30146c5e304c4191c7ca0d2feb3950751e78c92cd27536e32c8c4fdd31dd87a4 , build time : Fri, 06 Oct 2023 20:06:50 UTC
