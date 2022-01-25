



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2017-0004
  
Type            : Security
  
Severity        : ['Critical', 'Moderate']
  
Issue date      : 2017-12-06
  
Affected Release: 2.0

## Details
  
Updates of ['linux-aws', 'linux-secure', 'linux-esx', 'linux', 'libtiff', 'curl'] packages of Photon OS have been 
released.
## Affected Packages

### Critical
  
curl - ['[CVE-2017-1000257](https://nvd.nist.gov/vuln/detail/CVE-2017-1000257)']

### Moderate
  
linux-aws - ['[CVE-2017-16528](https://nvd.nist.gov/vuln/detail/CVE-2017-16528)', 
'[CVE-2017-16646](https://nvd.nist.gov/vuln/detail/CVE-2017-16646)', 
'[CVE-2017-16532](https://nvd.nist.gov/vuln/detail/CVE-2017-16532)', 
'[CVE-2017-16537](https://nvd.nist.gov/vuln/detail/CVE-2017-16537)']
  
linux-secure - ['[CVE-2017-16528](https://nvd.nist.gov/vuln/detail/CVE-2017-16528)', 
'[CVE-2017-16646](https://nvd.nist.gov/vuln/detail/CVE-2017-16646)', 
'[CVE-2017-16532](https://nvd.nist.gov/vuln/detail/CVE-2017-16532)', 
'[CVE-2017-16537](https://nvd.nist.gov/vuln/detail/CVE-2017-16537)']
  
linux-esx - ['[CVE-2017-16528](https://nvd.nist.gov/vuln/detail/CVE-2017-16528)', 
'[CVE-2017-16646](https://nvd.nist.gov/vuln/detail/CVE-2017-16646)', 
'[CVE-2017-16532](https://nvd.nist.gov/vuln/detail/CVE-2017-16532)', 
'[CVE-2017-16537](https://nvd.nist.gov/vuln/detail/CVE-2017-16537)']
  
linux - ['[CVE-2017-16528](https://nvd.nist.gov/vuln/detail/CVE-2017-16528)', 
'[CVE-2017-16646](https://nvd.nist.gov/vuln/detail/CVE-2017-16646)', 
'[CVE-2017-16532](https://nvd.nist.gov/vuln/detail/CVE-2017-16532)', 
'[CVE-2017-16537](https://nvd.nist.gov/vuln/detail/CVE-2017-16537)']
  
libtiff - ['[CVE-2017-13726](https://nvd.nist.gov/vuln/detail/CVE-2017-13726)', 
'[CVE-2017-13727](https://nvd.nist.gov/vuln/detail/CVE-2017-13727)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-aws', 'linux-secure', 'linux-esx', 'linux'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
linux-secure-debuginfo-4.9.64-1.ph2.x86_64.rpm | size : 179M , sha256 : 
6478878a6d35250d13850bf81931b6381ad9ebafcb5b6e4cf32d703d6c49d60c , build time : Tue, 05 Dec 2017 00:07:26 UTC
  
linux-secure-docs-4.9.64-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
eae5419626308fd9901a08cc8e934a2eddfb2e5cf19a9f38ede79f2a4f57f5bc , build time : Tue, 05 Dec 2017 00:07:26 UTC
  
linux-secure-4.9.64-1.ph2.x86_64.rpm | size : 21M , sha256 : 
2921e3312acfe9f9f69c0cc2042134f4de0612e6abe65d0005717ada20f14f8e , build time : Tue, 05 Dec 2017 01:08:37 UTC
  
linux-secure-devel-4.9.64-1.ph2.x86_64.rpm | size : 11M , sha256 : 
47e180a1e941b78194dbd061515b211c1a44547e09be9faf0facd3ca311717e7 , build time : Tue, 05 Dec 2017 00:07:26 UTC
  
linux-secure-lkcm-4.9.64-1.ph2.x86_64.rpm | size : 20K , sha256 : 
f4b9d20506b1198eb7c2f900425951d89510f2dfd92d6fad0894e28f94e83e27 , build time : Tue, 05 Dec 2017 00:07:26 UTC
  
linux-esx-debuginfo-4.9.64-2.ph2.x86_64.rpm | size : 201M , sha256 : 
f148048da03e4914db5c4b839dffdc76c459cdd82d2348339cbfdfdd3f1dd39d , build time : Tue, 05 Dec 2017 00:03:48 UTC
  
linux-esx-4.9.64-2.ph2.x86_64.rpm | size : 7.8M , sha256 : 
a0b4a7a5a514709120312138f1795f72a29829a786ec774e4ade04d1d7706ce4 , build time : Tue, 05 Dec 2017 01:08:13 UTC
  
linux-esx-docs-4.9.64-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
509ddf7cc0ad98b455a60888421521df5179be9d551682ca204b2aaa48c71fdd , build time : Tue, 05 Dec 2017 00:03:48 UTC
  
linux-esx-devel-4.9.64-2.ph2.x86_64.rpm | size : 11M , sha256 : 
cbc351277f8152cd9e22fd925c7139385b27c0fe11d40d9b57e5f680af996db8 , build time : Tue, 05 Dec 2017 00:03:48 UTC
  
linux-devel-4.9.64-1.ph2.x86_64.rpm | size : 11M , sha256 : 
ed87343da7a07f9f1fc69e5dcd161bdfe0292bc346d4a1b312c090c8a73ce777 , build time : Tue, 05 Dec 2017 00:11:45 UTC
  
linux-debuginfo-4.9.64-1.ph2.x86_64.rpm | size : 453M , sha256 : 
c729e241b4bec1ce4fd90ef0efaedf976e13ab9fabb66e7f39728f4688395b60 , build time : Tue, 05 Dec 2017 00:11:45 UTC
  
linux-api-headers-4.9.64-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
48a45218a5d16b7b9d52672dc5c4f998837aa4f7f44dd6bd6c60724c48ee1fab , build time : Mon, 04 Dec 2017 23:23:55 UTC
  
linux-secure-debuginfo-4.9.64-1.ph2.x86_64.rpm | size : 179M , sha256 : 
6478878a6d35250d13850bf81931b6381ad9ebafcb5b6e4cf32d703d6c49d60c , build time : Tue, 05 Dec 2017 00:07:26 UTC
  
linux-secure-docs-4.9.64-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
eae5419626308fd9901a08cc8e934a2eddfb2e5cf19a9f38ede79f2a4f57f5bc , build time : Tue, 05 Dec 2017 00:07:26 UTC
  
linux-secure-devel-4.9.64-1.ph2.x86_64.rpm | size : 11M , sha256 : 
47e180a1e941b78194dbd061515b211c1a44547e09be9faf0facd3ca311717e7 , build time : Tue, 05 Dec 2017 00:07:26 UTC
  
linux-secure-4.9.64-1.ph2.x86_64.rpm | size : 21M , sha256 : 
2921e3312acfe9f9f69c0cc2042134f4de0612e6abe65d0005717ada20f14f8e , build time : Tue, 05 Dec 2017 01:08:37 UTC
  
linux-oprofile-4.9.64-1.ph2.x86_64.rpm | size : 40K , sha256 : 
3419c71809f9c37bbfb56c153c680440af2a3c093290c351954d268a0fd23cfd , build time : Tue, 05 Dec 2017 00:11:45 UTC
  
linux-drivers-gpu-4.9.64-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
36975a3221e516d29fcf3e09114ce65df72ac57ed6ef26428d84eacd41c1bbef , build time : Tue, 05 Dec 2017 00:11:45 UTC
  
linux-sound-4.9.64-1.ph2.x86_64.rpm | size : 256K , sha256 : 
5a611dedb14896de38c2e5c27d8311f29c707dedd549f804734f94675962e4e2 , build time : Tue, 05 Dec 2017 00:11:45 UTC
  
linux-4.9.64-1.ph2.x86_64.rpm | size : 19M , sha256 : 0be004881ff7bec4eb9977b1a2e5d344162350191a3eaae3378786631bdfe424 ,
 build time : Tue, 05 Dec 2017 01:07:48 UTC
  
linux-tools-4.9.64-1.ph2.x86_64.rpm | size : 8.2M , sha256 : 
98a62b83f94982ec12a26e0bbf0f4d9865f54b61b0799e738fc4827e6e39dc46 , build time : Tue, 05 Dec 2017 00:11:45 UTC
  
linux-secure-lkcm-4.9.64-1.ph2.x86_64.rpm | size : 20K , sha256 : 
f4b9d20506b1198eb7c2f900425951d89510f2dfd92d6fad0894e28f94e83e27 , build time : Tue, 05 Dec 2017 00:07:26 UTC
  
linux-docs-4.9.64-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
50aa89e34ca5a8091e8629a026768ee8ad1e9b362f3b39f0533c2482cb1b977f , build time : Tue, 05 Dec 2017 00:11:45 UTC
  
libtiff-4.0.8-6.ph2.x86_64.rpm | size : 448K , sha256 : 3ecb2d7bc378a8a03e3f50d5577b9039462c63acf808d655bc6d7a5639f10166
 , build time : Mon, 04 Dec 2017 23:30:08 UTC
  
libtiff-devel-4.0.8-6.ph2.x86_64.rpm | size : 540K , sha256 : 
89a2457ba383b13e1861960ac989bfb6799afcd81525e0400f15b0f55e6c64b8 , build time : Mon, 04 Dec 2017 23:30:08 UTC
  
libtiff-debuginfo-4.0.8-6.ph2.x86_64.rpm | size : 1.2M , sha256 : 
20f6e2284594125352326b1d86b177f388748a8333a0cf331d64f8f360eaeaef , build time : Mon, 04 Dec 2017 23:30:08 UTC
  
curl-7.54.1-4.ph2.x86_64.rpm | size : 172K , sha256 : d5254ae2ceafe623d6d76fff322d572b1cd22387825e4ad708fcd0019eebd863 ,
 build time : Mon, 04 Dec 2017 23:30:25 UTC
  
curl-devel-7.54.1-4.ph2.x86_64.rpm | size : 612K , sha256 : 
288290fc426f8082fb8d9542f0229cdb7e0882661d2d72e73f255d31966b48d8 , build time : Mon, 04 Dec 2017 23:30:25 UTC
  
curl-libs-7.54.1-4.ph2.x86_64.rpm | size : 244K , sha256 : 
d60fdacd02a60661c1db98459ddc05da71614a9816c8b8420ddaf53ac5b30ae1 , build time : Mon, 04 Dec 2017 23:30:25 UTC
  
curl-debuginfo-7.54.1-4.ph2.x86_64.rpm | size : 36K , sha256 : 
892b5ca02183754977307c4cdc499f9b28ac10838e650e2a20b441e44f0a8bde , build time : Mon, 04 Dec 2017 23:30:25 UTC
