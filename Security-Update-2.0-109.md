



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2018-0109
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2018-11-16
  
Affected Release: 2.0

## Details
  
Updates of ['linux', 'linux-esx', 'linux-aws', 'linux-secure'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2018-14633](https://nvd.nist.gov/vuln/detail/CVE-2018-14633)', 
'[CVE-2018-10879](https://nvd.nist.gov/vuln/detail/CVE-2018-10879)', 
'[CVE-2018-15471](https://nvd.nist.gov/vuln/detail/CVE-2018-15471)', 
'[CVE-2018-5391](https://nvd.nist.gov/vuln/detail/CVE-2018-5391)']
  
linux-esx - ['[CVE-2018-14633](https://nvd.nist.gov/vuln/detail/CVE-2018-14633)', 
'[CVE-2018-10879](https://nvd.nist.gov/vuln/detail/CVE-2018-10879)', 
'[CVE-2018-15471](https://nvd.nist.gov/vuln/detail/CVE-2018-15471)', 
'[CVE-2018-5391](https://nvd.nist.gov/vuln/detail/CVE-2018-5391)']
  
linux-aws - ['[CVE-2018-14633](https://nvd.nist.gov/vuln/detail/CVE-2018-14633)', 
'[CVE-2018-10879](https://nvd.nist.gov/vuln/detail/CVE-2018-10879)', 
'[CVE-2018-15471](https://nvd.nist.gov/vuln/detail/CVE-2018-15471)', 
'[CVE-2018-5391](https://nvd.nist.gov/vuln/detail/CVE-2018-5391)']
  
linux-secure - ['[CVE-2018-14633](https://nvd.nist.gov/vuln/detail/CVE-2018-14633)', 
'[CVE-2018-10879](https://nvd.nist.gov/vuln/detail/CVE-2018-10879)', 
'[CVE-2018-15471](https://nvd.nist.gov/vuln/detail/CVE-2018-15471)', 
'[CVE-2018-5391](https://nvd.nist.gov/vuln/detail/CVE-2018-5391)']

### Moderate
  
linux - ['[CVE-2018-12896](https://nvd.nist.gov/vuln/detail/CVE-2018-12896)', 
'[CVE-2018-10880](https://nvd.nist.gov/vuln/detail/CVE-2018-10880)', 
'[CVE-2018-14641](https://nvd.nist.gov/vuln/detail/CVE-2018-14641)', 
'[CVE-2018-10938](https://nvd.nist.gov/vuln/detail/CVE-2018-10938)', 
'[CVE-2018-15594](https://nvd.nist.gov/vuln/detail/CVE-2018-15594)', 
'[CVE-2018-17972](https://nvd.nist.gov/vuln/detail/CVE-2018-17972)']
  
linux-esx - ['[CVE-2018-12896](https://nvd.nist.gov/vuln/detail/CVE-2018-12896)', 
'[CVE-2018-10880](https://nvd.nist.gov/vuln/detail/CVE-2018-10880)', 
'[CVE-2018-14641](https://nvd.nist.gov/vuln/detail/CVE-2018-14641)', 
'[CVE-2018-10938](https://nvd.nist.gov/vuln/detail/CVE-2018-10938)', 
'[CVE-2018-15594](https://nvd.nist.gov/vuln/detail/CVE-2018-15594)', 
'[CVE-2018-17972](https://nvd.nist.gov/vuln/detail/CVE-2018-17972)']
  
linux-aws - ['[CVE-2018-12896](https://nvd.nist.gov/vuln/detail/CVE-2018-12896)', 
'[CVE-2018-10880](https://nvd.nist.gov/vuln/detail/CVE-2018-10880)', 
'[CVE-2018-14641](https://nvd.nist.gov/vuln/detail/CVE-2018-14641)', 
'[CVE-2018-10938](https://nvd.nist.gov/vuln/detail/CVE-2018-10938)', 
'[CVE-2018-15594](https://nvd.nist.gov/vuln/detail/CVE-2018-15594)', 
'[CVE-2018-17972](https://nvd.nist.gov/vuln/detail/CVE-2018-17972)']
  
linux-secure - ['[CVE-2018-12896](https://nvd.nist.gov/vuln/detail/CVE-2018-12896)', 
'[CVE-2018-10880](https://nvd.nist.gov/vuln/detail/CVE-2018-10880)', 
'[CVE-2018-14641](https://nvd.nist.gov/vuln/detail/CVE-2018-14641)', 
'[CVE-2018-10938](https://nvd.nist.gov/vuln/detail/CVE-2018-10938)', 
'[CVE-2018-15594](https://nvd.nist.gov/vuln/detail/CVE-2018-15594)', 
'[CVE-2018-17972](https://nvd.nist.gov/vuln/detail/CVE-2018-17972)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx', 'linux-aws', 'linux-secure'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
linux-secure-debuginfo-4.9.137-1.ph2.x86_64.rpm | size : 179M , sha256 : 
af31e97ac052cb0670ea98ac9d15f973051187155204ace4ea037dcbd3fba25d , build time : Tue, 20 Nov 2018 15:24:52 UTC
  
linux-aws-oprofile-4.9.137-1.ph2.x86_64.rpm | size : 36K , sha256 : 
5a0ff27c1a5ca0a8b7ff9cd53e0245f4e0aa07e10b5a92f3215734b2853992ea , build time : Tue, 20 Nov 2018 15:27:11 UTC
  
linux-aws-tools-4.9.137-1.ph2.x86_64.rpm | size : 8.2M , sha256 : 
797df732e75f1bfde2707460eb3d03ff7412d9bf562b0a71a8489903fb9de925 , build time : Tue, 20 Nov 2018 15:27:11 UTC
  
linux-docs-4.9.137-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
83d34a354acc10895ba2799a79a739de6c93ec3abf8cc9fab20587ed7d7a39f1 , build time : Tue, 20 Nov 2018 15:52:00 UTC
  
linux-esx-debuginfo-4.9.137-1.ph2.x86_64.rpm | size : 204M , sha256 : 
96227cd8310ff69f2a60a3a6e79351cdb171979e58a909f6095a2d8c35830a8b , build time : Tue, 20 Nov 2018 14:52:50 UTC
  
linux-4.9.137-1.ph2.x86_64.rpm | size : 20M , sha256 : d4d8248b514cb5cc37fdb3c3769b4b8e61625149bccd4418927972ec0df0411c 
, build time : Thu, 29 Nov 2018 23:45:24 UTC
  
linux-secure-lkcm-4.9.137-1.ph2.x86_64.rpm | size : 24K , sha256 : 
5d91d0e079dab1090f098224489ce738f85aa6253f581135ad8204ca51cfc771 , build time : Tue, 20 Nov 2018 15:24:52 UTC
  
linux-drivers-gpu-4.9.137-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
06be3945e62494ab9736acfe5b5cca39ecb0b6f813bf94e67189880fd7d5713f , build time : Tue, 20 Nov 2018 15:52:00 UTC
  
linux-api-headers-4.9.137-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
956366a031b9ae41532f1358c179bbcc05e08c0920eb8275d6ffc40100270aea , build time : Tue, 20 Nov 2018 14:19:18 UTC
  
linux-aws-devel-4.9.137-1.ph2.x86_64.rpm | size : 11M , sha256 : 
78ca4af0de790c86b87a45d6896108f436ad6f14438730db58bec8c996977ef7 , build time : Tue, 20 Nov 2018 15:27:11 UTC
  
linux-secure-docs-4.9.137-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
0d8842d6a0a07d3c1dce6a09abd6e8feb1acb44f07b78cd2c24a92f81d1a44f3 , build time : Tue, 20 Nov 2018 15:24:52 UTC
  
linux-aws-docs-4.9.137-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
d4cdfc1ec7d506425cfddf2dc4e58c6f9267c43862bf011c9d3e0e2891ddb8db , build time : Tue, 20 Nov 2018 15:27:11 UTC
  
linux-aws-sound-4.9.137-1.ph2.x86_64.rpm | size : 264K , sha256 : 
2d7f29582b76e9003a0f85607e029736b9e0e76df473db29359c40af35bf070c , build time : Tue, 20 Nov 2018 15:27:11 UTC
  
linux-aws-4.9.137-1.ph2.x86_64.rpm | size : 17M , sha256 : 
a9009ff68fcd2bebff0453e59c8cbd794bbcea7d1e63bbaa45d65edd82b812b4 , build time : Tue, 20 Nov 2018 15:27:11 UTC
  
linux-esx-4.9.137-1.ph2.x86_64.rpm | size : 8.8M , sha256 : 
b856feff401f4246aede26eabc151d16f2bc715fa7173870949140a4cb74956f , build time : Thu, 29 Nov 2018 23:45:33 UTC
  
linux-aws-drivers-gpu-4.9.137-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
1ead20ba840b0a7c07520295eaa8eb1fb4082795ac0a42bbc61474c6ee55f134 , build time : Tue, 20 Nov 2018 15:27:11 UTC
  
linux-aws-debuginfo-4.9.137-1.ph2.x86_64.rpm | size : 465M , sha256 : 
6a50d141b81b1099844f3b26f907321de3bed3044fb00b1b13d13af7b98bb2a6 , build time : Tue, 20 Nov 2018 15:27:11 UTC
  
linux-tools-4.9.137-1.ph2.x86_64.rpm | size : 8.2M , sha256 : 
bffe4ad7d91b17e58ec741963a0add5ac5d52dcc8b4a0473a56012600fe94d85 , build time : Tue, 20 Nov 2018 15:52:00 UTC
  
linux-oprofile-4.9.137-1.ph2.x86_64.rpm | size : 48K , sha256 : 
ceea8582641816134ce91fe59b1d6a6e4292590961082f8592c989a287a3ae5d , build time : Tue, 20 Nov 2018 15:52:00 UTC
  
linux-esx-devel-4.9.137-1.ph2.x86_64.rpm | size : 11M , sha256 : 
e7b1c66e8ff7f4feb186deb4ab10413cd1ee26ea75a8473213e245ed1dbb01eb , build time : Tue, 20 Nov 2018 14:52:50 UTC
  
linux-secure-4.9.137-1.ph2.x86_64.rpm | size : 21M , sha256 : 
e1cbe84bef29558aea2e58681079592a125833983b60e49c7d224f1f50a9580e , build time : Thu, 29 Nov 2018 23:45:41 UTC
  
linux-debuginfo-4.9.137-1.ph2.x86_64.rpm | size : 473M , sha256 : 
85b728e7eb1f7a938b44d0be7fe61c92366d343792fbee1f3daa0a16679d72c9 , build time : Tue, 20 Nov 2018 15:52:00 UTC
  
linux-sound-4.9.137-1.ph2.x86_64.rpm | size : 268K , sha256 : 
f0a7f11bbccb93007011fd53c74147186503f1655cc6999eb35ad05f51ffee36 , build time : Tue, 20 Nov 2018 15:52:00 UTC
  
linux-secure-devel-4.9.137-1.ph2.x86_64.rpm | size : 11M , sha256 : 
f3cb5f1bd20b901f3b5e85f1e9a7d97ed99001dcbf86b47cea0a31dded1764bd , build time : Tue, 20 Nov 2018 15:24:52 UTC
  
linux-esx-docs-4.9.137-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
02579f14fd241a574bb86cb9086f5a78dccea5b7738aaac2601e931a92b69d62 , build time : Tue, 20 Nov 2018 14:52:50 UTC
  
linux-devel-4.9.137-1.ph2.x86_64.rpm | size : 11M , sha256 : 
390c929132fbcc8988847eca0164ba15f0abb7789356d1d1a000cf0533fe84bb , build time : Tue, 20 Nov 2018 15:52:00 UTC
  
linux-secure-debuginfo-4.9.137-1.ph2.x86_64.rpm | size : 179M , sha256 : 
af31e97ac052cb0670ea98ac9d15f973051187155204ace4ea037dcbd3fba25d , build time : Tue, 20 Nov 2018 15:24:52 UTC
  
linux-aws-oprofile-4.9.137-1.ph2.x86_64.rpm | size : 36K , sha256 : 
5a0ff27c1a5ca0a8b7ff9cd53e0245f4e0aa07e10b5a92f3215734b2853992ea , build time : Tue, 20 Nov 2018 15:27:11 UTC
  
linux-aws-tools-4.9.137-1.ph2.x86_64.rpm | size : 8.2M , sha256 : 
797df732e75f1bfde2707460eb3d03ff7412d9bf562b0a71a8489903fb9de925 , build time : Tue, 20 Nov 2018 15:27:11 UTC
  
linux-docs-4.9.137-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
83d34a354acc10895ba2799a79a739de6c93ec3abf8cc9fab20587ed7d7a39f1 , build time : Tue, 20 Nov 2018 15:52:00 UTC
  
linux-esx-debuginfo-4.9.137-1.ph2.x86_64.rpm | size : 204M , sha256 : 
96227cd8310ff69f2a60a3a6e79351cdb171979e58a909f6095a2d8c35830a8b , build time : Tue, 20 Nov 2018 14:52:50 UTC
  
linux-4.9.137-1.ph2.x86_64.rpm | size : 20M , sha256 : d4d8248b514cb5cc37fdb3c3769b4b8e61625149bccd4418927972ec0df0411c 
, build time : Thu, 29 Nov 2018 23:45:24 UTC
  
linux-secure-lkcm-4.9.137-1.ph2.x86_64.rpm | size : 24K , sha256 : 
5d91d0e079dab1090f098224489ce738f85aa6253f581135ad8204ca51cfc771 , build time : Tue, 20 Nov 2018 15:24:52 UTC
  
linux-drivers-gpu-4.9.137-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
06be3945e62494ab9736acfe5b5cca39ecb0b6f813bf94e67189880fd7d5713f , build time : Tue, 20 Nov 2018 15:52:00 UTC
  
linux-api-headers-4.9.137-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
956366a031b9ae41532f1358c179bbcc05e08c0920eb8275d6ffc40100270aea , build time : Tue, 20 Nov 2018 14:19:18 UTC
  
linux-aws-devel-4.9.137-1.ph2.x86_64.rpm | size : 11M , sha256 : 
78ca4af0de790c86b87a45d6896108f436ad6f14438730db58bec8c996977ef7 , build time : Tue, 20 Nov 2018 15:27:11 UTC
  
linux-secure-docs-4.9.137-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
0d8842d6a0a07d3c1dce6a09abd6e8feb1acb44f07b78cd2c24a92f81d1a44f3 , build time : Tue, 20 Nov 2018 15:24:52 UTC
  
linux-aws-docs-4.9.137-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
d4cdfc1ec7d506425cfddf2dc4e58c6f9267c43862bf011c9d3e0e2891ddb8db , build time : Tue, 20 Nov 2018 15:27:11 UTC
  
linux-aws-sound-4.9.137-1.ph2.x86_64.rpm | size : 264K , sha256 : 
2d7f29582b76e9003a0f85607e029736b9e0e76df473db29359c40af35bf070c , build time : Tue, 20 Nov 2018 15:27:11 UTC
  
linux-aws-4.9.137-1.ph2.x86_64.rpm | size : 17M , sha256 : 
a9009ff68fcd2bebff0453e59c8cbd794bbcea7d1e63bbaa45d65edd82b812b4 , build time : Tue, 20 Nov 2018 15:27:11 UTC
  
linux-esx-4.9.137-1.ph2.x86_64.rpm | size : 8.8M , sha256 : 
b856feff401f4246aede26eabc151d16f2bc715fa7173870949140a4cb74956f , build time : Thu, 29 Nov 2018 23:45:33 UTC
  
linux-aws-drivers-gpu-4.9.137-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
1ead20ba840b0a7c07520295eaa8eb1fb4082795ac0a42bbc61474c6ee55f134 , build time : Tue, 20 Nov 2018 15:27:11 UTC
  
linux-aws-debuginfo-4.9.137-1.ph2.x86_64.rpm | size : 465M , sha256 : 
6a50d141b81b1099844f3b26f907321de3bed3044fb00b1b13d13af7b98bb2a6 , build time : Tue, 20 Nov 2018 15:27:11 UTC
  
linux-tools-4.9.137-1.ph2.x86_64.rpm | size : 8.2M , sha256 : 
bffe4ad7d91b17e58ec741963a0add5ac5d52dcc8b4a0473a56012600fe94d85 , build time : Tue, 20 Nov 2018 15:52:00 UTC
  
linux-oprofile-4.9.137-1.ph2.x86_64.rpm | size : 48K , sha256 : 
ceea8582641816134ce91fe59b1d6a6e4292590961082f8592c989a287a3ae5d , build time : Tue, 20 Nov 2018 15:52:00 UTC
  
linux-esx-devel-4.9.137-1.ph2.x86_64.rpm | size : 11M , sha256 : 
e7b1c66e8ff7f4feb186deb4ab10413cd1ee26ea75a8473213e245ed1dbb01eb , build time : Tue, 20 Nov 2018 14:52:50 UTC
  
linux-secure-4.9.137-1.ph2.x86_64.rpm | size : 21M , sha256 : 
e1cbe84bef29558aea2e58681079592a125833983b60e49c7d224f1f50a9580e , build time : Thu, 29 Nov 2018 23:45:41 UTC
  
linux-debuginfo-4.9.137-1.ph2.x86_64.rpm | size : 473M , sha256 : 
85b728e7eb1f7a938b44d0be7fe61c92366d343792fbee1f3daa0a16679d72c9 , build time : Tue, 20 Nov 2018 15:52:00 UTC
  
linux-sound-4.9.137-1.ph2.x86_64.rpm | size : 268K , sha256 : 
f0a7f11bbccb93007011fd53c74147186503f1655cc6999eb35ad05f51ffee36 , build time : Tue, 20 Nov 2018 15:52:00 UTC
  
linux-secure-devel-4.9.137-1.ph2.x86_64.rpm | size : 11M , sha256 : 
f3cb5f1bd20b901f3b5e85f1e9a7d97ed99001dcbf86b47cea0a31dded1764bd , build time : Tue, 20 Nov 2018 15:24:52 UTC
  
linux-esx-docs-4.9.137-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
02579f14fd241a574bb86cb9086f5a78dccea5b7738aaac2601e931a92b69d62 , build time : Tue, 20 Nov 2018 14:52:50 UTC
  
linux-devel-4.9.137-1.ph2.x86_64.rpm | size : 11M , sha256 : 
390c929132fbcc8988847eca0164ba15f0abb7789356d1d1a000cf0533fe84bb , build time : Tue, 20 Nov 2018 15:52:00 UTC
  
linux-esx-devel-4.9.137-1.ph2.x86_64.rpm | size : 11M , sha256 : 
e7b1c66e8ff7f4feb186deb4ab10413cd1ee26ea75a8473213e245ed1dbb01eb , build time : Tue, 20 Nov 2018 14:52:50 UTC
  
linux-esx-debuginfo-4.9.137-1.ph2.x86_64.rpm | size : 204M , sha256 : 
96227cd8310ff69f2a60a3a6e79351cdb171979e58a909f6095a2d8c35830a8b , build time : Tue, 20 Nov 2018 14:52:50 UTC
  
linux-esx-docs-4.9.137-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
02579f14fd241a574bb86cb9086f5a78dccea5b7738aaac2601e931a92b69d62 , build time : Tue, 20 Nov 2018 14:52:50 UTC
  
linux-esx-4.9.137-1.ph2.x86_64.rpm | size : 8.8M , sha256 : 
b856feff401f4246aede26eabc151d16f2bc715fa7173870949140a4cb74956f , build time : Thu, 29 Nov 2018 23:45:33 UTC
  
linux-esx-devel-4.9.137-1.ph2.x86_64.rpm | size : 11M , sha256 : 
e7b1c66e8ff7f4feb186deb4ab10413cd1ee26ea75a8473213e245ed1dbb01eb , build time : Tue, 20 Nov 2018 14:52:50 UTC
  
linux-esx-debuginfo-4.9.137-1.ph2.x86_64.rpm | size : 204M , sha256 : 
96227cd8310ff69f2a60a3a6e79351cdb171979e58a909f6095a2d8c35830a8b , build time : Tue, 20 Nov 2018 14:52:50 UTC
  
linux-esx-docs-4.9.137-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
02579f14fd241a574bb86cb9086f5a78dccea5b7738aaac2601e931a92b69d62 , build time : Tue, 20 Nov 2018 14:52:50 UTC
  
linux-esx-4.9.137-1.ph2.x86_64.rpm | size : 8.8M , sha256 : 
b856feff401f4246aede26eabc151d16f2bc715fa7173870949140a4cb74956f , build time : Thu, 29 Nov 2018 23:45:33 UTC
  
linux-aws-oprofile-4.9.137-1.ph2.x86_64.rpm | size : 36K , sha256 : 
5a0ff27c1a5ca0a8b7ff9cd53e0245f4e0aa07e10b5a92f3215734b2853992ea , build time : Tue, 20 Nov 2018 15:27:11 UTC
  
linux-aws-docs-4.9.137-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
d4cdfc1ec7d506425cfddf2dc4e58c6f9267c43862bf011c9d3e0e2891ddb8db , build time : Tue, 20 Nov 2018 15:27:11 UTC
  
linux-aws-sound-4.9.137-1.ph2.x86_64.rpm | size : 264K , sha256 : 
2d7f29582b76e9003a0f85607e029736b9e0e76df473db29359c40af35bf070c , build time : Tue, 20 Nov 2018 15:27:11 UTC
  
linux-aws-4.9.137-1.ph2.x86_64.rpm | size : 17M , sha256 : 
a9009ff68fcd2bebff0453e59c8cbd794bbcea7d1e63bbaa45d65edd82b812b4 , build time : Tue, 20 Nov 2018 15:27:11 UTC
  
linux-aws-tools-4.9.137-1.ph2.x86_64.rpm | size : 8.2M , sha256 : 
797df732e75f1bfde2707460eb3d03ff7412d9bf562b0a71a8489903fb9de925 , build time : Tue, 20 Nov 2018 15:27:11 UTC
  
linux-aws-drivers-gpu-4.9.137-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
1ead20ba840b0a7c07520295eaa8eb1fb4082795ac0a42bbc61474c6ee55f134 , build time : Tue, 20 Nov 2018 15:27:11 UTC
  
linux-aws-debuginfo-4.9.137-1.ph2.x86_64.rpm | size : 465M , sha256 : 
6a50d141b81b1099844f3b26f907321de3bed3044fb00b1b13d13af7b98bb2a6 , build time : Tue, 20 Nov 2018 15:27:11 UTC
  
linux-aws-devel-4.9.137-1.ph2.x86_64.rpm | size : 11M , sha256 : 
78ca4af0de790c86b87a45d6896108f436ad6f14438730db58bec8c996977ef7 , build time : Tue, 20 Nov 2018 15:27:11 UTC
  
linux-aws-oprofile-4.9.137-1.ph2.x86_64.rpm | size : 36K , sha256 : 
5a0ff27c1a5ca0a8b7ff9cd53e0245f4e0aa07e10b5a92f3215734b2853992ea , build time : Tue, 20 Nov 2018 15:27:11 UTC
  
linux-aws-docs-4.9.137-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
d4cdfc1ec7d506425cfddf2dc4e58c6f9267c43862bf011c9d3e0e2891ddb8db , build time : Tue, 20 Nov 2018 15:27:11 UTC
  
linux-aws-sound-4.9.137-1.ph2.x86_64.rpm | size : 264K , sha256 : 
2d7f29582b76e9003a0f85607e029736b9e0e76df473db29359c40af35bf070c , build time : Tue, 20 Nov 2018 15:27:11 UTC
  
linux-aws-4.9.137-1.ph2.x86_64.rpm | size : 17M , sha256 : 
a9009ff68fcd2bebff0453e59c8cbd794bbcea7d1e63bbaa45d65edd82b812b4 , build time : Tue, 20 Nov 2018 15:27:11 UTC
  
linux-aws-tools-4.9.137-1.ph2.x86_64.rpm | size : 8.2M , sha256 : 
797df732e75f1bfde2707460eb3d03ff7412d9bf562b0a71a8489903fb9de925 , build time : Tue, 20 Nov 2018 15:27:11 UTC
  
linux-aws-drivers-gpu-4.9.137-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
1ead20ba840b0a7c07520295eaa8eb1fb4082795ac0a42bbc61474c6ee55f134 , build time : Tue, 20 Nov 2018 15:27:11 UTC
  
linux-aws-debuginfo-4.9.137-1.ph2.x86_64.rpm | size : 465M , sha256 : 
6a50d141b81b1099844f3b26f907321de3bed3044fb00b1b13d13af7b98bb2a6 , build time : Tue, 20 Nov 2018 15:27:11 UTC
  
linux-aws-devel-4.9.137-1.ph2.x86_64.rpm | size : 11M , sha256 : 
78ca4af0de790c86b87a45d6896108f436ad6f14438730db58bec8c996977ef7 , build time : Tue, 20 Nov 2018 15:27:11 UTC
  
linux-secure-debuginfo-4.9.137-1.ph2.x86_64.rpm | size : 179M , sha256 : 
af31e97ac052cb0670ea98ac9d15f973051187155204ace4ea037dcbd3fba25d , build time : Tue, 20 Nov 2018 15:24:52 UTC
  
linux-secure-4.9.137-1.ph2.x86_64.rpm | size : 21M , sha256 : 
e1cbe84bef29558aea2e58681079592a125833983b60e49c7d224f1f50a9580e , build time : Thu, 29 Nov 2018 23:45:41 UTC
  
linux-secure-docs-4.9.137-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
0d8842d6a0a07d3c1dce6a09abd6e8feb1acb44f07b78cd2c24a92f81d1a44f3 , build time : Tue, 20 Nov 2018 15:24:52 UTC
  
linux-secure-lkcm-4.9.137-1.ph2.x86_64.rpm | size : 24K , sha256 : 
5d91d0e079dab1090f098224489ce738f85aa6253f581135ad8204ca51cfc771 , build time : Tue, 20 Nov 2018 15:24:52 UTC
  
linux-secure-devel-4.9.137-1.ph2.x86_64.rpm | size : 11M , sha256 : 
f3cb5f1bd20b901f3b5e85f1e9a7d97ed99001dcbf86b47cea0a31dded1764bd , build time : Tue, 20 Nov 2018 15:24:52 UTC
  
linux-secure-debuginfo-4.9.137-1.ph2.x86_64.rpm | size : 179M , sha256 : 
af31e97ac052cb0670ea98ac9d15f973051187155204ace4ea037dcbd3fba25d , build time : Tue, 20 Nov 2018 15:24:52 UTC
  
linux-secure-4.9.137-1.ph2.x86_64.rpm | size : 21M , sha256 : 
e1cbe84bef29558aea2e58681079592a125833983b60e49c7d224f1f50a9580e , build time : Thu, 29 Nov 2018 23:45:41 UTC
  
linux-secure-docs-4.9.137-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
0d8842d6a0a07d3c1dce6a09abd6e8feb1acb44f07b78cd2c24a92f81d1a44f3 , build time : Tue, 20 Nov 2018 15:24:52 UTC
  
linux-secure-lkcm-4.9.137-1.ph2.x86_64.rpm | size : 24K , sha256 : 
5d91d0e079dab1090f098224489ce738f85aa6253f581135ad8204ca51cfc771 , build time : Tue, 20 Nov 2018 15:24:52 UTC
  
linux-secure-devel-4.9.137-1.ph2.x86_64.rpm | size : 11M , sha256 : 
f3cb5f1bd20b901f3b5e85f1e9a7d97ed99001dcbf86b47cea0a31dded1764bd , build time : Tue, 20 Nov 2018 15:24:52 UTC
