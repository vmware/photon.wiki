



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2020-0345
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2020-12-09
  
Affected Release: 1.0

## Details
  
Updates of ['linux', 'linux-esx', 'openssl'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2020-14351](https://nvd.nist.gov/vuln/detail/CVE-2020-14351)']
  
linux-esx - ['[CVE-2020-14351](https://nvd.nist.gov/vuln/detail/CVE-2020-14351)']

### Moderate
  
linux - ['[CVE-2020-27675](https://nvd.nist.gov/vuln/detail/CVE-2020-27675)', 
'[CVE-2020-0427](https://nvd.nist.gov/vuln/detail/CVE-2020-0427)', 
'[CVE-2020-27673](https://nvd.nist.gov/vuln/detail/CVE-2020-27673)']
  
linux-esx - ['[CVE-2020-27675](https://nvd.nist.gov/vuln/detail/CVE-2020-27675)', 
'[CVE-2020-0427](https://nvd.nist.gov/vuln/detail/CVE-2020-0427)', 
'[CVE-2020-27673](https://nvd.nist.gov/vuln/detail/CVE-2020-27673)']
  
openssl - ['[CVE-2020-1971](https://nvd.nist.gov/vuln/detail/CVE-2020-1971)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-4.4.246-1.ph1.x86_64.rpm | size : 19M , sha256 : 78e31a3539cae9e6401cae20500dfc7c4c790cb52a47f5430d2a90b9e70fd198 
, build time : Wed, 09 Dec 2020 05:01:16 UTC
  
linux-api-headers-4.4.246-1.ph1.noarch.rpm | size : 1.1M , sha256 : 
073ed90fb9a05181d2d13f816ae0fd648083a1859dd1b22c1cfaa4db66e8aa63 , build time : Wed, 09 Dec 2020 03:50:08 UTC
  
linux-esx-4.4.246-1.ph1.x86_64.rpm | size : 7.7M , sha256 : 
4fb2e1332f6aa7565177db0d3ef562fbec857787f31698fa662d1083b20d262c , build time : Wed, 09 Dec 2020 05:00:46 UTC
  
linux-esx-devel-4.4.246-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
684656d1b4c655e3e44ee2b42c4b394d71f0f4727173e2c47440d583fd9a3179 , build time : Wed, 09 Dec 2020 04:11:39 UTC
  
linux-docs-4.4.246-1.ph1.x86_64.rpm | size : 6.7M , sha256 : 
4a3fce4eddc95ab22e3d898cbe474afcf6798e664907db72269c8314eb5edf04 , build time : Wed, 09 Dec 2020 04:16:52 UTC
  
linux-drivers-gpu-4.4.246-1.ph1.x86_64.rpm | size : 1.5M , sha256 : 
a920a9181eb77a8c61f879160c01f56fae02d8f0daf265758014d9f4922f800e , build time : Wed, 09 Dec 2020 04:16:52 UTC
  
linux-dev-4.4.246-1.ph1.x86_64.rpm | size : 10M , sha256 : 
c06f73eb97fdb5da46911b03f53991ad8bb51b9bf1b8399b574ce33769f8e4b5 , build time : Wed, 09 Dec 2020 04:16:52 UTC
  
linux-tools-4.4.246-1.ph1.x86_64.rpm | size : 836K , sha256 : 
301cd9c1b7a8c8854b3b2086b85780cbaccac2b8a43cd02318803bfe2c880ee4 , build time : Wed, 09 Dec 2020 04:16:52 UTC
  
linux-sound-4.4.246-1.ph1.x86_64.rpm | size : 268K , sha256 : 
cd7502a79aa6698452d56d91edb37e0d46870dd5974066cb2b63e99eba07632a , build time : Wed, 09 Dec 2020 04:16:52 UTC
  
linux-esx-docs-4.4.246-1.ph1.x86_64.rpm | size : 6.7M , sha256 : 
f206753e3dcf8bea61abc5e8d2a9f798633f6858b4c9babfd204b6ed4c365fae , build time : Wed, 09 Dec 2020 04:11:39 UTC
  
linux-oprofile-4.4.246-1.ph1.x86_64.rpm | size : 52K , sha256 : 
05e5049f4fd5787b4e947f3ee1faed5b0ff4668f022741378fcd58d502ec6efc , build time : Wed, 09 Dec 2020 04:16:52 UTC
  
linux-4.4.246-1.ph1.x86_64.rpm | size : 19M , sha256 : 78e31a3539cae9e6401cae20500dfc7c4c790cb52a47f5430d2a90b9e70fd198 
, build time : Wed, 09 Dec 2020 05:01:16 UTC
  
linux-api-headers-4.4.246-1.ph1.noarch.rpm | size : 1.1M , sha256 : 
073ed90fb9a05181d2d13f816ae0fd648083a1859dd1b22c1cfaa4db66e8aa63 , build time : Wed, 09 Dec 2020 03:50:08 UTC
  
linux-esx-4.4.246-1.ph1.x86_64.rpm | size : 7.7M , sha256 : 
4fb2e1332f6aa7565177db0d3ef562fbec857787f31698fa662d1083b20d262c , build time : Wed, 09 Dec 2020 05:00:46 UTC
  
linux-esx-devel-4.4.246-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
684656d1b4c655e3e44ee2b42c4b394d71f0f4727173e2c47440d583fd9a3179 , build time : Wed, 09 Dec 2020 04:11:39 UTC
  
linux-docs-4.4.246-1.ph1.x86_64.rpm | size : 6.7M , sha256 : 
4a3fce4eddc95ab22e3d898cbe474afcf6798e664907db72269c8314eb5edf04 , build time : Wed, 09 Dec 2020 04:16:52 UTC
  
linux-drivers-gpu-4.4.246-1.ph1.x86_64.rpm | size : 1.5M , sha256 : 
a920a9181eb77a8c61f879160c01f56fae02d8f0daf265758014d9f4922f800e , build time : Wed, 09 Dec 2020 04:16:52 UTC
  
linux-dev-4.4.246-1.ph1.x86_64.rpm | size : 10M , sha256 : 
c06f73eb97fdb5da46911b03f53991ad8bb51b9bf1b8399b574ce33769f8e4b5 , build time : Wed, 09 Dec 2020 04:16:52 UTC
  
linux-tools-4.4.246-1.ph1.x86_64.rpm | size : 836K , sha256 : 
301cd9c1b7a8c8854b3b2086b85780cbaccac2b8a43cd02318803bfe2c880ee4 , build time : Wed, 09 Dec 2020 04:16:52 UTC
  
linux-sound-4.4.246-1.ph1.x86_64.rpm | size : 268K , sha256 : 
cd7502a79aa6698452d56d91edb37e0d46870dd5974066cb2b63e99eba07632a , build time : Wed, 09 Dec 2020 04:16:52 UTC
  
linux-esx-docs-4.4.246-1.ph1.x86_64.rpm | size : 6.7M , sha256 : 
f206753e3dcf8bea61abc5e8d2a9f798633f6858b4c9babfd204b6ed4c365fae , build time : Wed, 09 Dec 2020 04:11:39 UTC
  
linux-oprofile-4.4.246-1.ph1.x86_64.rpm | size : 52K , sha256 : 
05e5049f4fd5787b4e947f3ee1faed5b0ff4668f022741378fcd58d502ec6efc , build time : Wed, 09 Dec 2020 04:16:52 UTC
  
linux-esx-devel-4.4.246-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
684656d1b4c655e3e44ee2b42c4b394d71f0f4727173e2c47440d583fd9a3179 , build time : Wed, 09 Dec 2020 04:11:39 UTC
  
linux-esx-docs-4.4.246-1.ph1.x86_64.rpm | size : 6.7M , sha256 : 
f206753e3dcf8bea61abc5e8d2a9f798633f6858b4c9babfd204b6ed4c365fae , build time : Wed, 09 Dec 2020 04:11:39 UTC
  
linux-esx-4.4.246-1.ph1.x86_64.rpm | size : 7.7M , sha256 : 
4fb2e1332f6aa7565177db0d3ef562fbec857787f31698fa662d1083b20d262c , build time : Wed, 09 Dec 2020 05:00:46 UTC
  
linux-esx-devel-4.4.246-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
684656d1b4c655e3e44ee2b42c4b394d71f0f4727173e2c47440d583fd9a3179 , build time : Wed, 09 Dec 2020 04:11:39 UTC
  
linux-esx-docs-4.4.246-1.ph1.x86_64.rpm | size : 6.7M , sha256 : 
f206753e3dcf8bea61abc5e8d2a9f798633f6858b4c9babfd204b6ed4c365fae , build time : Wed, 09 Dec 2020 04:11:39 UTC
  
linux-esx-4.4.246-1.ph1.x86_64.rpm | size : 7.7M , sha256 : 
4fb2e1332f6aa7565177db0d3ef562fbec857787f31698fa662d1083b20d262c , build time : Wed, 09 Dec 2020 05:00:46 UTC
  
openssl-devel-1.0.2w-2.ph1.x86_64.rpm | size : 3.2M , sha256 : 
2b83ae4f627d279e4405711e78d26f2784a056787b3a442eb55dd2ffafd128da , build time : Wed, 09 Dec 2020 03:54:36 UTC
  
openssl-perl-1.0.2w-2.ph1.x86_64.rpm | size : 16K , sha256 : 
28cc44ef86568d4871a579b5b32a435e877920d3e6c522862c9803b745d4a834 , build time : Wed, 09 Dec 2020 03:54:36 UTC
  
openssl-c_rehash-1.0.2w-2.ph1.x86_64.rpm | size : 12K , sha256 : 
522c95a935183f119c59df5a28e7cf38a2ff29cede3d307e82a05516e9ced3a1 , build time : Wed, 09 Dec 2020 03:54:36 UTC
  
openssl-1.0.2w-2.ph1.x86_64.rpm | size : 3.2M , sha256 : 
5ce588d5b01a119cc7e264b0183922e43900ef921c21275e2f869fa71939a703 , build time : Wed, 09 Dec 2020 03:54:36 UTC
