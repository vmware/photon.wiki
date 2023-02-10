



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-4.0-0329
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2023-02-08
  
Affected Release: 4.0

## Details
  
Updates of ['python3', 'containerd', 'u-boot', 'cups'] packages of Photon OS have been released.
## Affected Packages

### Important
  
python3 - ['[CVE-2020-10735](https://nvd.nist.gov/vuln/detail/CVE-2020-10735)']
  
u-boot - ['[CVE-2022-2347](https://nvd.nist.gov/vuln/detail/CVE-2022-2347)']

### Moderate
  
containerd - ['[CVE-2022-23471](https://nvd.nist.gov/vuln/detail/CVE-2022-23471)']
  
cups - ['[CVE-2022-26691](https://nvd.nist.gov/vuln/detail/CVE-2022-26691)', 
'[CVE-2018-4300](https://nvd.nist.gov/vuln/detail/CVE-2018-4300)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
python3-3.10.0-10.ph4.x86_64.rpm | size : 1.4M , sha256 : 
81a0e8bd210817bda4acb266e2bfcb88ee129a10dbd00018a861d70d8a4ccdc2 , build time : Tue, 07 Feb 2023 18:17:02 UTC
  
python3-curses-3.10.0-10.ph4.x86_64.rpm | size : 64K , sha256 : 
5ac04f5916668c69569822c66fe101239590668ecf66cb5358de59d2f56269ef , build time : Tue, 07 Feb 2023 18:17:02 UTC
  
python3-devel-3.10.0-10.ph4.x86_64.rpm | size : 188K , sha256 : 
07cd8c7958da6987ff0172139b96a7417815550b5f9d035ce1f45844572560fc , build time : Tue, 07 Feb 2023 18:17:02 UTC
  
python3-libs-3.10.0-10.ph4.x86_64.rpm | size : 7.3M , sha256 : 
b9ba3197bc8b0400cd3ef8681477ad655203005c9a1ff9ac52542f4ccd866ef3 , build time : Tue, 07 Feb 2023 18:17:02 UTC
  
python3-macros-3.10.0-10.ph4.noarch.rpm | size : 16K , sha256 : 
1c6dfaa429ec8829d7e83984e793db9fab101bccbfe1b709620790585ea2a57f , build time : Tue, 07 Feb 2023 18:17:02 UTC
  
python3-pip-3.10.0-10.ph4.noarch.rpm | size : 968K , sha256 : 
fad4db501cbf484ad4ffda81c8f24e86498556ee7fc0fb2534725186160416a7 , build time : Tue, 07 Feb 2023 18:17:02 UTC
  
python3-requests-toolbelt-0.10.1-1.ph4.noarch.rpm | size : 92K , sha256 : 
cc873125a8ac96528e80997af487d4b3f01e75a56c9bfe0d149c417f39cc3618 , build time : Tue, 07 Feb 2023 18:25:58 UTC
  
python3-requests-unixsocket-0.3.0-1.ph4.noarch.rpm | size : 24K , sha256 : 
8b0061b66e9e74836535dffa0f6ea11ea2c976a942e09be6cc999ef55aef40d0 , build time : Tue, 07 Feb 2023 18:25:58 UTC
  
python3-setuptools-3.10.0-10.ph4.noarch.rpm | size : 384K , sha256 : 
e212111fc88c99baad16ea19895b001183593bda0ac39396bfb43ee73cfcfc22 , build time : Tue, 07 Feb 2023 18:17:02 UTC
  
python3-test-3.10.0-10.ph4.x86_64.rpm | size : 3.1M , sha256 : 
c4e18ff3b6931519c4dd148bcafdbc801e4f89ea347a0def288a3b65d2386321 , build time : Tue, 07 Feb 2023 18:17:02 UTC
  
python3-tools-3.10.0-10.ph4.x86_64.rpm | size : 148K , sha256 : 
a6ee222e14e59ea2b4e340c2a2539b51211588b0490b102319b17b3b06aa5467 , build time : Tue, 07 Feb 2023 18:17:02 UTC
  
python3-xml-3.10.0-10.ph4.x86_64.rpm | size : 96K , sha256 : 
470a11b3a2e42a21b6e069eb83c61317f90ee17cce0758d6aa11c7c5f56a3afc , build time : Tue, 07 Feb 2023 18:17:02 UTC
  
containerd-1.6.8-3.ph4.x86_64.rpm | size : 23M , sha256 : 
547d85db78dfe251b22c899238ba46fb26d6071203da23159d1e2efe3674c741 , build time : Tue, 07 Feb 2023 18:37:32 UTC
  
containerd-doc-1.6.8-3.ph4.x86_64.rpm | size : 20K , sha256 : 
e4671444cddec2dc2f01b5a4acc6bbcdcaccb6e84293c651fb291bef6c1d16a0 , build time : Tue, 07 Feb 2023 18:37:32 UTC
  
containerd-extras-1.6.8-3.ph4.x86_64.rpm | size : 12M , sha256 : 
51968b82c7ff2de925ec94b3cf9b0591ab1c0351f96a75cf72973919e40db5e1 , build time : Tue, 07 Feb 2023 18:37:32 UTC
  
u-boot-2020.07-7.ph4.aarch64.rpm | size : 16K , sha256 : 
d6a12bb512be80279cd1dd4701f4ed270354809e65f32af5a4ec2eea8a5f6ff7 , build time : Tue, 07 Feb 2023 18:19:18 UTC
  
u-boot-rpi3-2020.07-7.ph4.aarch64.rpm | size : 232K , sha256 : 
1a1cdd8c1d94850c2fbe5fcc9ebae9882f1036ce8b157492dcd4b3c146d528b9 , build time : Tue, 07 Feb 2023 18:19:18 UTC
  
u-boot-rpi4-2020.07-7.ph4.aarch64.rpm | size : 232K , sha256 : 
4f1ec1410be8cabc035b61b34e34c9ddc2b1e06f544df2c73cc2c761f4ee89aa , build time : Tue, 07 Feb 2023 18:19:18 UTC
  
u-boot-utils-2020.07-7.ph4.aarch64.rpm | size : 28K , sha256 : 
ec2481a45dacd45c58c5762fb5048d1ea4ff947ea6334604f7ab03ece9c31914 , build time : Tue, 07 Feb 2023 18:19:18 UTC
  
cups-2.2.7-2.ph4.x86_64.rpm | size : 7.3M , sha256 : 32eabe53ff0747442949f17b8fe337cb5ef2592999bcbd95812d183cce10c5f5 , 
build time : Tue, 07 Feb 2023 18:36:50 UTC
  
cups-devel-2.2.7-2.ph4.x86_64.rpm | size : 44K , sha256 : 
0350e5e6ea2434602b39d387c885598e7fa86989fdb794089d9a994144f34a6d , build time : Tue, 07 Feb 2023 18:36:50 UTC
  
cups-2.2.7-2.ph4.x86_64.rpm | size : 7.3M , sha256 : 32eabe53ff0747442949f17b8fe337cb5ef2592999bcbd95812d183cce10c5f5 , 
build time : Tue, 07 Feb 2023 18:36:50 UTC
  
cups-devel-2.2.7-2.ph4.x86_64.rpm | size : 44K , sha256 : 
0350e5e6ea2434602b39d387c885598e7fa86989fdb794089d9a994144f34a6d , build time : Tue, 07 Feb 2023 18:36:50 UTC
