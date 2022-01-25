



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2018-0113
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2018-12-11
  
Affected Release: 2.0

## Details
  
Updates of ['linux-aws', 'linux-secure', 'linux-esx', 'libtirpc', 'linux', 'openssl'] packages of Photon OS have been 
released.
## Affected Packages

### Important
  
libtirpc - ['[CVE-2018-14621](https://nvd.nist.gov/vuln/detail/CVE-2018-14621)']

### Moderate
  
linux-aws - ['[CVE-2018-18710](https://nvd.nist.gov/vuln/detail/CVE-2018-18710)']
  
linux-secure - ['[CVE-2018-18710](https://nvd.nist.gov/vuln/detail/CVE-2018-18710)']
  
linux-esx - ['[CVE-2018-18710](https://nvd.nist.gov/vuln/detail/CVE-2018-18710)']
  
linux - ['[CVE-2018-18710](https://nvd.nist.gov/vuln/detail/CVE-2018-18710)']
  
openssl - ['[CVE-2018-0735](https://nvd.nist.gov/vuln/detail/CVE-2018-0735)', 
'[CVE-2018-5407](https://nvd.nist.gov/vuln/detail/CVE-2018-5407)', 
'[CVE-2018-0734](https://nvd.nist.gov/vuln/detail/CVE-2018-0734)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-aws', 'linux-secure', 'linux-esx', 'linux'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
linux-aws-drivers-gpu-4.9.140-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
2d048eb7a7768cdf8ee1563b9bc0a241b4d0c589844724cf582ca117b1397fa4 , build time : Tue, 11 Dec 2018 09:13:16 UTC
  
linux-aws-sound-4.9.140-1.ph2.x86_64.rpm | size : 264K , sha256 : 
58eaa57a3f8463a35b9ebd91ede2fa63fa42811014ebd4f1769f70f616736169 , build time : Tue, 11 Dec 2018 09:13:16 UTC
  
linux-aws-oprofile-4.9.140-1.ph2.x86_64.rpm | size : 36K , sha256 : 
d95f0cef5ab9d13a1f27eb98570fb78125a22003a0106f01daeb0d3bcd5cc648 , build time : Tue, 11 Dec 2018 09:13:16 UTC
  
linux-aws-debuginfo-4.9.140-1.ph2.x86_64.rpm | size : 465M , sha256 : 
e3f42a979060f5d48ac0be05d97a464a7e9fed4e9bed29f305455a9f4b63557d , build time : Tue, 11 Dec 2018 09:13:16 UTC
  
linux-aws-4.9.140-1.ph2.x86_64.rpm | size : 17M , sha256 : 
00d5ff832ad6a5ebedaae8e44538cfcda07b6e5ab502ea49c20a96f36ce01cf8 , build time : Tue, 11 Dec 2018 09:13:16 UTC
  
linux-aws-devel-4.9.140-1.ph2.x86_64.rpm | size : 11M , sha256 : 
a9440e41fec5575ba68c26b18fa8df2f4b0ea58b689b293fa70e131365110e12 , build time : Tue, 11 Dec 2018 09:13:16 UTC
  
linux-aws-tools-4.9.140-1.ph2.x86_64.rpm | size : 8.2M , sha256 : 
a5f6000ba089f8974181af4737420e9f603cc537a513a1932c97fdcd43bba487 , build time : Tue, 11 Dec 2018 09:13:16 UTC
  
linux-aws-docs-4.9.140-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
66e10a3cdd240ed137ddbf9eb4519ff33005864ab81fb7e99a1cebaccc83f125 , build time : Tue, 11 Dec 2018 09:13:16 UTC
  
linux-secure-debuginfo-4.9.140-1.ph2.x86_64.rpm | size : 179M , sha256 : 
c6bc56b8d14e27865dca5a4e46566a6fce99a17bda5010988696d68145eaaa45 , build time : Tue, 11 Dec 2018 09:08:36 UTC
  
linux-secure-lkcm-4.9.140-1.ph2.x86_64.rpm | size : 24K , sha256 : 
829feddecaeb3fdf7561131f4554ecd609a5c135d969dc794e8db17c45d34a67 , build time : Tue, 11 Dec 2018 09:08:36 UTC
  
linux-secure-4.9.140-1.ph2.x86_64.rpm | size : 21M , sha256 : 
9aab456e2830fff0cdcf175e56f7016bb0430660252a2070899f9b77cc23b04d , build time : Tue, 11 Dec 2018 16:12:17 UTC
  
linux-secure-devel-4.9.140-1.ph2.x86_64.rpm | size : 11M , sha256 : 
ceba8fc3e577a54d4f3139ac329a06ab734e105aeda40fd6473f85e0f8190a77 , build time : Tue, 11 Dec 2018 09:08:36 UTC
  
linux-secure-docs-4.9.140-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
e031e01a555e1fc6db4de3b225da01953e35d8511927747b2c0ae88c0fdfa100 , build time : Tue, 11 Dec 2018 09:08:36 UTC
  
linux-esx-docs-4.9.140-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
b12362ef9272e4be3cf0bc7a2abf9c020e0542707c49dc6859dcacfa39aab5b3 , build time : Tue, 11 Dec 2018 09:04:27 UTC
  
linux-esx-devel-4.9.140-2.ph2.x86_64.rpm | size : 11M , sha256 : 
ba3469a2cbd508f93cb306dc9a35b3dc11bb536ac1180543b3e8cfe96eabbb65 , build time : Tue, 11 Dec 2018 09:04:27 UTC
  
linux-esx-4.9.140-2.ph2.x86_64.rpm | size : 8.8M , sha256 : 
34a120796719f85cfc320c3c87442a2e14f4fb4e0c5e59ee0c7854248f4d2ead , build time : Tue, 11 Dec 2018 16:12:09 UTC
  
linux-esx-debuginfo-4.9.140-2.ph2.x86_64.rpm | size : 204M , sha256 : 
ccce12467983f7f80260e375dec2bd614e897aabc37c984eb1a8efeb20098974 , build time : Tue, 11 Dec 2018 09:04:27 UTC
  
libtirpc-1.0.1-8.ph2.x86_64.rpm | size : 104K , sha256 : 
802c1967c56f7301c8ad78e51f3787078ed41c0362cb7a414f752e260c56a2b4 , build time : Tue, 11 Dec 2018 08:26:11 UTC
  
libtirpc-debuginfo-1.0.1-8.ph2.x86_64.rpm | size : 496K , sha256 : 
124d4775ff409f07564058d5614c8419c8fbd910626783cc5a8b9568fc1464d0 , build time : Tue, 11 Dec 2018 08:26:11 UTC
  
libtirpc-devel-1.0.1-8.ph2.x86_64.rpm | size : 228K , sha256 : 
29ebf01cae0ca46713f08ca7c5b3da4d723cef5cb7bf68126b9c30d9d835c8ba , build time : Tue, 11 Dec 2018 08:26:11 UTC
  
linux-secure-debuginfo-4.9.140-1.ph2.x86_64.rpm | size : 179M , sha256 : 
c6bc56b8d14e27865dca5a4e46566a6fce99a17bda5010988696d68145eaaa45 , build time : Tue, 11 Dec 2018 09:08:36 UTC
  
linux-drivers-gpu-4.9.140-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
8e6fda8aa0479495e69288a0e76bb3fed70e0524557514c8d40b2945c0d172b7 , build time : Tue, 11 Dec 2018 09:13:39 UTC
  
linux-aws-oprofile-4.9.140-1.ph2.x86_64.rpm | size : 36K , sha256 : 
d95f0cef5ab9d13a1f27eb98570fb78125a22003a0106f01daeb0d3bcd5cc648 , build time : Tue, 11 Dec 2018 09:13:16 UTC
  
linux-secure-docs-4.9.140-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
e031e01a555e1fc6db4de3b225da01953e35d8511927747b2c0ae88c0fdfa100 , build time : Tue, 11 Dec 2018 09:08:36 UTC
  
linux-tools-4.9.140-1.ph2.x86_64.rpm | size : 8.2M , sha256 : 
748ce1c10b0ab911f30eab934e0ee75b4199a3ba7cc71273bcd329948e56efbb , build time : Tue, 11 Dec 2018 09:13:39 UTC
  
linux-debuginfo-4.9.140-1.ph2.x86_64.rpm | size : 473M , sha256 : 
2b76ff4e46b05195aacdf52b2b49c8381d9a356653fb08d65e5aeabb67f75053 , build time : Tue, 11 Dec 2018 09:13:39 UTC
  
linux-oprofile-4.9.140-1.ph2.x86_64.rpm | size : 48K , sha256 : 
480395f3beb0dab32ec9fa12318d7d6d24bc071f07e55ea25e9f10020ff77c07 , build time : Tue, 11 Dec 2018 09:13:39 UTC
  
linux-aws-sound-4.9.140-1.ph2.x86_64.rpm | size : 264K , sha256 : 
58eaa57a3f8463a35b9ebd91ede2fa63fa42811014ebd4f1769f70f616736169 , build time : Tue, 11 Dec 2018 09:13:16 UTC
  
linux-aws-4.9.140-1.ph2.x86_64.rpm | size : 17M , sha256 : 
00d5ff832ad6a5ebedaae8e44538cfcda07b6e5ab502ea49c20a96f36ce01cf8 , build time : Tue, 11 Dec 2018 09:13:16 UTC
  
linux-aws-devel-4.9.140-1.ph2.x86_64.rpm | size : 11M , sha256 : 
a9440e41fec5575ba68c26b18fa8df2f4b0ea58b689b293fa70e131365110e12 , build time : Tue, 11 Dec 2018 09:13:16 UTC
  
linux-aws-docs-4.9.140-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
66e10a3cdd240ed137ddbf9eb4519ff33005864ab81fb7e99a1cebaccc83f125 , build time : Tue, 11 Dec 2018 09:13:16 UTC
  
linux-devel-4.9.140-1.ph2.x86_64.rpm | size : 11M , sha256 : 
e057c40792d1070004a8653e826a88c5f03e2a0aa9c99c096b7f9cabf5f08c02 , build time : Tue, 11 Dec 2018 09:13:39 UTC
  
linux-sound-4.9.140-1.ph2.x86_64.rpm | size : 268K , sha256 : 
bb418e9137ba25b0c8cb8a357c475dd79e940cfe3bb842aaece83a04a29090f9 , build time : Tue, 11 Dec 2018 09:13:39 UTC
  
linux-aws-debuginfo-4.9.140-1.ph2.x86_64.rpm | size : 465M , sha256 : 
e3f42a979060f5d48ac0be05d97a464a7e9fed4e9bed29f305455a9f4b63557d , build time : Tue, 11 Dec 2018 09:13:16 UTC
  
linux-docs-4.9.140-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
371235017acb55a3af11a9b2ecf357dc3a7c05a3e88389eb15b1efbcbd84da46 , build time : Tue, 11 Dec 2018 09:13:39 UTC
  
linux-aws-drivers-gpu-4.9.140-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
2d048eb7a7768cdf8ee1563b9bc0a241b4d0c589844724cf582ca117b1397fa4 , build time : Tue, 11 Dec 2018 09:13:16 UTC
  
linux-secure-lkcm-4.9.140-1.ph2.x86_64.rpm | size : 24K , sha256 : 
829feddecaeb3fdf7561131f4554ecd609a5c135d969dc794e8db17c45d34a67 , build time : Tue, 11 Dec 2018 09:08:36 UTC
  
linux-api-headers-4.9.140-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
540c509f89d7568061ec5f502341915bfb64a613ce73c941b165e410e6ea5e81 , build time : Tue, 11 Dec 2018 08:05:49 UTC
  
linux-secure-4.9.140-1.ph2.x86_64.rpm | size : 21M , sha256 : 
9aab456e2830fff0cdcf175e56f7016bb0430660252a2070899f9b77cc23b04d , build time : Tue, 11 Dec 2018 16:12:17 UTC
  
linux-aws-tools-4.9.140-1.ph2.x86_64.rpm | size : 8.2M , sha256 : 
a5f6000ba089f8974181af4737420e9f603cc537a513a1932c97fdcd43bba487 , build time : Tue, 11 Dec 2018 09:13:16 UTC
  
linux-secure-devel-4.9.140-1.ph2.x86_64.rpm | size : 11M , sha256 : 
ceba8fc3e577a54d4f3139ac329a06ab734e105aeda40fd6473f85e0f8190a77 , build time : Tue, 11 Dec 2018 09:08:36 UTC
  
linux-4.9.140-1.ph2.x86_64.rpm | size : 20M , sha256 : 6890ff72eb7ed912bdcdaf997e44a0d84f3e0e84d2f535b4825b520259becce3 
, build time : Tue, 11 Dec 2018 16:11:59 UTC
  
openssl-perl-1.0.2q-1.ph2.x86_64.rpm | size : 16K , sha256 : 
596ad40c3c5dc837e82d5943ed67092e91200436290523e8a67b9ecc50569823 , build time : Tue, 11 Dec 2018 08:16:26 UTC
  
openssl-debuginfo-1.0.2q-1.ph2.x86_64.rpm | size : 6.4M , sha256 : 
b14fc8af705c665ea7046cb2cfdadaf173ce45405a2880305ef322a2f6ef8f5e , build time : Tue, 11 Dec 2018 08:16:26 UTC
  
openssl-1.0.2q-1.ph2.x86_64.rpm | size : 2.1M , sha256 : 
cfe39cb9ae175ac0695d866b485608abd4074263cab45fa81e64681295f9c9e5 , build time : Tue, 11 Dec 2018 08:16:26 UTC
  
openssl-c_rehash-1.0.2q-1.ph2.x86_64.rpm | size : 12K , sha256 : 
8ef9bfe59dc51ab9a21679ab314374f8e962534abeb74ecddf1cc88f3646aaf2 , build time : Tue, 11 Dec 2018 08:16:26 UTC
  
openssl-devel-1.0.2q-1.ph2.x86_64.rpm | size : 3.2M , sha256 : 
cbd89f9042630e57e70b547c89d280c3bd95c87c28837dcd9497595abff1a28c , build time : Tue, 11 Dec 2018 08:16:26 UTC
