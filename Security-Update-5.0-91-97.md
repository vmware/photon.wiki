



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-5.0-91-0097
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2023-09-21
  
Affected Release: 5.0-91

## Details
  
Updates of ['libwebp', 'openldap', 'linux-rt', 'linux-secure'] packages of Photon OS have been released.
## Affected Packages

### Important
  
libwebp - ['[CVE-2023-4863](https://nvd.nist.gov/vuln/detail/CVE-2023-4863)']
  
openldap - ['[CVE-2023-2953](https://nvd.nist.gov/vuln/detail/CVE-2023-2953)']

### Moderate
  
linux-rt - ['[CVE-2023-42752](https://nvd.nist.gov/vuln/detail/CVE-2023-42752)']
  
linux-secure - ['[CVE-2023-42752](https://nvd.nist.gov/vuln/detail/CVE-2023-42752)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-rt', 'linux-secure'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
libwebp-1.3.2-1.ph5.x86_64.rpm | size : 344K , sha256 : 66a61a4df1b9f1ca14e37b80ff58038432d4cf96da132302af2eef25c1e2dbb4 , build time : Thu, 21 Sep 2023 15:17:59 UTC
  
libwebp-devel-1.3.2-1.ph5.x86_64.rpm | size : 36K , sha256 : 6a43fb703672ed61f193df9cfc4d51b9eb4b0e23e46ac9843301f71cc43c2a6b , build time : Thu, 21 Sep 2023 15:17:59 UTC
  
openldap-2.6.4-1.ph5.x86_64.rpm | size : 284K , sha256 : 0f72ded87d7f4fb1ef7e1e86a02e329d13d17c4bbd5f061bb823d6f603ec13c7 , build time : Thu, 21 Sep 2023 15:18:12 UTC
  
openldap-devel-2.6.4-1.ph5.x86_64.rpm | size : 404K , sha256 : de8a8044abfe5d30e786509901cf5609aaa69d312f290e226eeec6634e46cf77 , build time : Thu, 21 Sep 2023 15:18:12 UTC
  
linux-rt-6.1.45-9.ph5.x86_64.rpm | size : 34M , sha256 : 5dbaa423320112d313256ada4533612fabc4b5a6025f1dd77de242272c6a83c1 , build time : Thu, 21 Sep 2023 16:21:56 UTC
  
linux-rt-devel-6.1.45-9.ph5.x86_64.rpm | size : 12M , sha256 : 04e143c254f359cf1fcc821e5584f747c238b1c4d77035f0339b620fe8db6523 , build time : Thu, 21 Sep 2023 15:23:58 UTC
  
linux-rt-docs-6.1.45-9.ph5.x86_64.rpm | size : 9.2M , sha256 : c1f43473532ac66b3cd220143ba2c0af8a12f43ec7c4f90f1c5d9379f3de204c , build time : Thu, 21 Sep 2023 15:23:58 UTC
  
linux-secure-6.1.45-10.ph5.x86_64.rpm | size : 30M , sha256 : f83f3bf5789408a7896d0f0799806160ec3d12f423c75b843f9f0d63835e996a , build time : Thu, 21 Sep 2023 16:22:47 UTC
  
linux-secure-devel-6.1.45-10.ph5.x86_64.rpm | size : 12M , sha256 : dd7d7a6605e40c95033b190227f8183143cc4e3309bb18db7d525a54eaad6388 , build time : Thu, 21 Sep 2023 15:18:06 UTC
  
linux-secure-docs-6.1.45-10.ph5.x86_64.rpm | size : 9.3M , sha256 : ad7b2e2af2967a2bc56c3445e3890e72a7e08ae8cb54ff39f7022790c74c8e11 , build time : Thu, 21 Sep 2023 15:18:06 UTC
