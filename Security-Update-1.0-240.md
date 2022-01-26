



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2019-0240
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2019-06-20
  
Affected Release: 1.0

## Details
  
Updates of ['python3', 'linux', 'linux-esx', 'python2'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
python3 - ['[CVE-2019-10160](https://nvd.nist.gov/vuln/detail/CVE-2019-10160)']
  
python2 - ['[CVE-2019-10160](https://nvd.nist.gov/vuln/detail/CVE-2019-10160)']

### Important
  
linux - ['[CVE-2019-10639](https://nvd.nist.gov/vuln/detail/CVE-2019-10639)', 
'[CVE-2019-11477](https://nvd.nist.gov/vuln/detail/CVE-2019-11477)', 
'[CVE-2019-12456](https://nvd.nist.gov/vuln/detail/CVE-2019-12456)', 
'[CVE-2019-11478](https://nvd.nist.gov/vuln/detail/CVE-2019-11478)', 
'[CVE-2019-11479](https://nvd.nist.gov/vuln/detail/CVE-2019-11479)']
  
linux-esx - ['[CVE-2019-10639](https://nvd.nist.gov/vuln/detail/CVE-2019-10639)', 
'[CVE-2019-11477](https://nvd.nist.gov/vuln/detail/CVE-2019-11477)', 
'[CVE-2019-12456](https://nvd.nist.gov/vuln/detail/CVE-2019-12456)', 
'[CVE-2019-11478](https://nvd.nist.gov/vuln/detail/CVE-2019-11478)', 
'[CVE-2019-11479](https://nvd.nist.gov/vuln/detail/CVE-2019-11479)']

### Moderate
  
linux - ['[CVE-2019-12378](https://nvd.nist.gov/vuln/detail/CVE-2019-12378)', 
'[CVE-2019-12379](https://nvd.nist.gov/vuln/detail/CVE-2019-12379)', 
'[CVE-2019-12382](https://nvd.nist.gov/vuln/detail/CVE-2019-12382)', 
'[CVE-2019-12381](https://nvd.nist.gov/vuln/detail/CVE-2019-12381)', 
'[CVE-2018-19407](https://nvd.nist.gov/vuln/detail/CVE-2018-19407)', 
'[CVE-2018-16597](https://nvd.nist.gov/vuln/detail/CVE-2018-16597)']
  
linux-esx - ['[CVE-2019-12378](https://nvd.nist.gov/vuln/detail/CVE-2019-12378)', 
'[CVE-2019-12379](https://nvd.nist.gov/vuln/detail/CVE-2019-12379)', 
'[CVE-2019-12382](https://nvd.nist.gov/vuln/detail/CVE-2019-12382)', 
'[CVE-2019-12381](https://nvd.nist.gov/vuln/detail/CVE-2019-12381)', 
'[CVE-2018-19407](https://nvd.nist.gov/vuln/detail/CVE-2018-19407)', 
'[CVE-2018-16597](https://nvd.nist.gov/vuln/detail/CVE-2018-16597)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
python3-devel-3.5.6-7.ph1.x86_64.rpm | size : 160K , sha256 : 
91fa0a4ededdb8932b9c514a9b5ca408e9a5f61e123f9dc94baef208e0f5c6be , build time : Wed, 19 Jun 2019 19:52:16 UTC
  
python3-3.5.6-7.ph1.x86_64.rpm | size : 1.1M , sha256 : f135ca28eade8d43a1a98361b4b3175f632aa5c9201a56f5036858edee195514
 , build time : Wed, 19 Jun 2019 19:52:16 UTC
  
python3-tools-3.5.6-7.ph1.x86_64.rpm | size : 168K , sha256 : 
40f8014097d65f6b1ac0f7045c3c7cb470aa3447c2365e94b1f1c431355c96d5 , build time : Wed, 19 Jun 2019 19:52:16 UTC
  
python3-libs-3.5.6-7.ph1.x86_64.rpm | size : 9.8M , sha256 : 
f654ba37e04d6022a2cbcf66cd0982f3b2d8e4328a7f68bfc75827219e858648 , build time : Wed, 19 Jun 2019 19:52:16 UTC
  
python3-debuginfo-3.5.6-7.ph1.x86_64.rpm | size : 7.2M , sha256 : 
3311be617b3ed43b0479ff9c0d022b7481779177ad8e0fb027afdbf4b91c6e57 , build time : Wed, 19 Jun 2019 19:52:16 UTC
  
linux-debuginfo-4.4.182-1.ph1.x86_64.rpm | size : 427M , sha256 : 
450073a8e41b21e4b7056a735d52ff08cb84be144af8602f0934035c2d91e349 , build time : Wed, 19 Jun 2019 20:12:48 UTC
  
linux-dev-4.4.182-1.ph1.x86_64.rpm | size : 10M , sha256 : 
01d125095bb60e7b1b6adf9c31750d2e8472e8baccad0f5ed45b69fcf7f04edf , build time : Wed, 19 Jun 2019 20:12:48 UTC
  
linux-sound-4.4.182-1.ph1.x86_64.rpm | size : 260K , sha256 : 
3c26cd71682bddcdf655b3d71fa1ad836ebdc8cc18a72e99e8afbfa4caa3f6d3 , build time : Wed, 19 Jun 2019 20:12:48 UTC
  
linux-docs-4.4.182-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
cf9004c63e11aae85d54723082866eff54e68cf4073048a5f3454c31b0e5626b , build time : Wed, 19 Jun 2019 20:12:48 UTC
  
linux-api-headers-4.4.182-1.ph1.noarch.rpm | size : 1.1M , sha256 : 
de11671a464fbddf5bc136093331ccf81a4152b3e7b4c56f2dc248bcdb31a474 , build time : Wed, 19 Jun 2019 19:47:34 UTC
  
linux-4.4.182-1.ph1.x86_64.rpm | size : 19M , sha256 : a676120af09f658ef20ecc84cc93c7baafc94359a21eb4a01d82949adce94bb0 
, build time : Wed, 19 Jun 2019 20:12:48 UTC
  
linux-esx-devel-4.4.182-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
8b359dc9d2b73de22dccfad17826602682aa07794019b07b82584396c4047f47 , build time : Wed, 19 Jun 2019 20:08:43 UTC
  
linux-drivers-gpu-4.4.182-1.ph1.x86_64.rpm | size : 1.5M , sha256 : 
4ef1e847fc6413c08f9eebd352747271645229faf63f71fae0b6b8631f632cce , build time : Wed, 19 Jun 2019 20:12:48 UTC
  
linux-esx-debuginfo-4.4.182-1.ph1.x86_64.rpm | size : 192M , sha256 : 
7615331447cf2e889411fc85064beb3c837dce89eb932cba592dd9a72680ed40 , build time : Wed, 19 Jun 2019 20:08:43 UTC
  
linux-esx-4.4.182-1.ph1.x86_64.rpm | size : 7.7M , sha256 : 
b1e07001e4978191fec21b883024f98211a64ec24789b9278b40050b56f89664 , build time : Wed, 19 Jun 2019 20:08:43 UTC
  
linux-oprofile-4.4.182-1.ph1.x86_64.rpm | size : 48K , sha256 : 
2bda3189ff1a1f3f04cd251cbf9a723dc8ac0302e9b9524400def47e056e2547 , build time : Wed, 19 Jun 2019 20:12:48 UTC
  
linux-esx-docs-4.4.182-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
772c4f00b02068db9d736c3dacad09bcf149684dc43816f01893b0fcc8b91ec4 , build time : Wed, 19 Jun 2019 20:08:43 UTC
  
linux-tools-4.4.182-1.ph1.x86_64.rpm | size : 828K , sha256 : 
a0a04157ab8b2f3a15371b397972b737ac5a92f6275927e3a0ce2d12d0ceaeb6 , build time : Wed, 19 Jun 2019 20:12:48 UTC
  
linux-debuginfo-4.4.182-1.ph1.x86_64.rpm | size : 427M , sha256 : 
450073a8e41b21e4b7056a735d52ff08cb84be144af8602f0934035c2d91e349 , build time : Wed, 19 Jun 2019 20:12:48 UTC
  
linux-dev-4.4.182-1.ph1.x86_64.rpm | size : 10M , sha256 : 
01d125095bb60e7b1b6adf9c31750d2e8472e8baccad0f5ed45b69fcf7f04edf , build time : Wed, 19 Jun 2019 20:12:48 UTC
  
linux-sound-4.4.182-1.ph1.x86_64.rpm | size : 260K , sha256 : 
3c26cd71682bddcdf655b3d71fa1ad836ebdc8cc18a72e99e8afbfa4caa3f6d3 , build time : Wed, 19 Jun 2019 20:12:48 UTC
  
linux-docs-4.4.182-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
cf9004c63e11aae85d54723082866eff54e68cf4073048a5f3454c31b0e5626b , build time : Wed, 19 Jun 2019 20:12:48 UTC
  
linux-api-headers-4.4.182-1.ph1.noarch.rpm | size : 1.1M , sha256 : 
de11671a464fbddf5bc136093331ccf81a4152b3e7b4c56f2dc248bcdb31a474 , build time : Wed, 19 Jun 2019 19:47:34 UTC
  
linux-4.4.182-1.ph1.x86_64.rpm | size : 19M , sha256 : a676120af09f658ef20ecc84cc93c7baafc94359a21eb4a01d82949adce94bb0 
, build time : Wed, 19 Jun 2019 20:12:48 UTC
  
linux-esx-devel-4.4.182-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
8b359dc9d2b73de22dccfad17826602682aa07794019b07b82584396c4047f47 , build time : Wed, 19 Jun 2019 20:08:43 UTC
  
linux-drivers-gpu-4.4.182-1.ph1.x86_64.rpm | size : 1.5M , sha256 : 
4ef1e847fc6413c08f9eebd352747271645229faf63f71fae0b6b8631f632cce , build time : Wed, 19 Jun 2019 20:12:48 UTC
  
linux-esx-debuginfo-4.4.182-1.ph1.x86_64.rpm | size : 192M , sha256 : 
7615331447cf2e889411fc85064beb3c837dce89eb932cba592dd9a72680ed40 , build time : Wed, 19 Jun 2019 20:08:43 UTC
  
linux-esx-4.4.182-1.ph1.x86_64.rpm | size : 7.7M , sha256 : 
b1e07001e4978191fec21b883024f98211a64ec24789b9278b40050b56f89664 , build time : Wed, 19 Jun 2019 20:08:43 UTC
  
linux-oprofile-4.4.182-1.ph1.x86_64.rpm | size : 48K , sha256 : 
2bda3189ff1a1f3f04cd251cbf9a723dc8ac0302e9b9524400def47e056e2547 , build time : Wed, 19 Jun 2019 20:12:48 UTC
  
linux-esx-docs-4.4.182-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
772c4f00b02068db9d736c3dacad09bcf149684dc43816f01893b0fcc8b91ec4 , build time : Wed, 19 Jun 2019 20:08:43 UTC
  
linux-tools-4.4.182-1.ph1.x86_64.rpm | size : 828K , sha256 : 
a0a04157ab8b2f3a15371b397972b737ac5a92f6275927e3a0ce2d12d0ceaeb6 , build time : Wed, 19 Jun 2019 20:12:48 UTC
  
linux-esx-4.4.182-1.ph1.x86_64.rpm | size : 7.7M , sha256 : 
b1e07001e4978191fec21b883024f98211a64ec24789b9278b40050b56f89664 , build time : Wed, 19 Jun 2019 20:08:43 UTC
  
linux-esx-devel-4.4.182-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
8b359dc9d2b73de22dccfad17826602682aa07794019b07b82584396c4047f47 , build time : Wed, 19 Jun 2019 20:08:43 UTC
  
linux-esx-docs-4.4.182-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
772c4f00b02068db9d736c3dacad09bcf149684dc43816f01893b0fcc8b91ec4 , build time : Wed, 19 Jun 2019 20:08:43 UTC
  
linux-esx-debuginfo-4.4.182-1.ph1.x86_64.rpm | size : 192M , sha256 : 
7615331447cf2e889411fc85064beb3c837dce89eb932cba592dd9a72680ed40 , build time : Wed, 19 Jun 2019 20:08:43 UTC
  
linux-esx-4.4.182-1.ph1.x86_64.rpm | size : 7.7M , sha256 : 
b1e07001e4978191fec21b883024f98211a64ec24789b9278b40050b56f89664 , build time : Wed, 19 Jun 2019 20:08:43 UTC
  
linux-esx-devel-4.4.182-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
8b359dc9d2b73de22dccfad17826602682aa07794019b07b82584396c4047f47 , build time : Wed, 19 Jun 2019 20:08:43 UTC
  
linux-esx-docs-4.4.182-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
772c4f00b02068db9d736c3dacad09bcf149684dc43816f01893b0fcc8b91ec4 , build time : Wed, 19 Jun 2019 20:08:43 UTC
  
linux-esx-debuginfo-4.4.182-1.ph1.x86_64.rpm | size : 192M , sha256 : 
7615331447cf2e889411fc85064beb3c837dce89eb932cba592dd9a72680ed40 , build time : Wed, 19 Jun 2019 20:08:43 UTC
  
python2-debuginfo-2.7.15-8.ph1.x86_64.rpm | size : 5.4M , sha256 : 
f87009b31793b28892684d8506dc001599e57a5166646cb59aac8317e99c60ab , build time : Wed, 19 Jun 2019 19:51:58 UTC
  
python2-libs-2.7.15-8.ph1.x86_64.rpm | size : 5.6M , sha256 : 
530910f7a988e06b5115b3038fca34e0016b81bd6e13cda528d2566efd40ae23 , build time : Wed, 19 Jun 2019 19:51:58 UTC
  
python2-tools-2.7.15-8.ph1.x86_64.rpm | size : 16K , sha256 : 
b1798731bf09f389212fdb1c96472ab81879f30cb54bccc0c369afd0b4f2448c , build time : Wed, 19 Jun 2019 19:51:58 UTC
  
python2-devel-2.7.15-8.ph1.x86_64.rpm | size : 1.1M , sha256 : 
53238479d9ed913804f7f4335f1a25f4ffbb9745195048df095dd9340b5be5ab , build time : Wed, 19 Jun 2019 19:51:58 UTC
  
python2-2.7.15-8.ph1.x86_64.rpm | size : 776K , sha256 : 
9ff74aeada29e19a09276dc0aaa53c67c9d8c2bdd9a283dff52edec45c11a40a , build time : Wed, 19 Jun 2019 19:51:58 UTC
