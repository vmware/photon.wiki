



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2019-3.0-0039
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2019-11-14
  
Affected Release: 3.0

## Details
  
Updates of ['linux', 'linux-esx', 'wpa_supplicant', 'linux-secure', 'linux-aws', 'python2', 'python3'] packages of 
Photon OS have been released.
## Affected Packages

### Important
  
python2 - ['[CVE-2019-17514](https://nvd.nist.gov/vuln/detail/CVE-2019-17514)']
  
python3 - ['[CVE-2019-17514](https://nvd.nist.gov/vuln/detail/CVE-2019-17514)']

### Moderate
  
linux - ['[CVE-2019-19526](https://nvd.nist.gov/vuln/detail/CVE-2019-19526)', 
'[CVE-2019-19528](https://nvd.nist.gov/vuln/detail/CVE-2019-19528)', 
'[CVE-2019-19523](https://nvd.nist.gov/vuln/detail/CVE-2019-19523)']
  
linux-esx - ['[CVE-2019-19526](https://nvd.nist.gov/vuln/detail/CVE-2019-19526)', 
'[CVE-2019-19528](https://nvd.nist.gov/vuln/detail/CVE-2019-19528)', 
'[CVE-2019-19523](https://nvd.nist.gov/vuln/detail/CVE-2019-19523)']
  
wpa_supplicant - ['[CVE-2019-16275](https://nvd.nist.gov/vuln/detail/CVE-2019-16275)']
  
linux-secure - ['[CVE-2019-19526](https://nvd.nist.gov/vuln/detail/CVE-2019-19526)', 
'[CVE-2019-19528](https://nvd.nist.gov/vuln/detail/CVE-2019-19528)', 
'[CVE-2019-19523](https://nvd.nist.gov/vuln/detail/CVE-2019-19523)']
  
linux-aws - ['[CVE-2019-19526](https://nvd.nist.gov/vuln/detail/CVE-2019-19526)', 
'[CVE-2019-19528](https://nvd.nist.gov/vuln/detail/CVE-2019-19528)', 
'[CVE-2019-19523](https://nvd.nist.gov/vuln/detail/CVE-2019-19523)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx', 'linux-secure', 'linux-aws'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
linux-4.19.82-1.ph3.x86_64.rpm | size : 21M , sha256 : 51fd505434bf7739dab9639252d1d9bcfd9720aa472398c88c31d6fa58a2d152 
, build time : Thu, 14 Nov 2019 04:15:39 UTC
  
linux-api-headers-4.19.82-1.ph3.noarch.rpm | size : 1.4M , sha256 : 
462f0d7d5576108a2d60aa29d3df7de664bed412ca7e446c26b996f67e374be4 , build time : Thu, 14 Nov 2019 00:39:24 UTC
  
linux-aws-4.19.82-1.ph3.x86_64.rpm | size : 17M , sha256 : 
c54abac2e89950c718966cdecc207f9ba50a8e1a8d23e008db5933e7ad4d97dc , build time : Thu, 14 Nov 2019 04:16:14 UTC
  
linux-aws-debuginfo-4.19.82-1.ph3.x86_64.rpm | size : 467M , sha256 : 
2364a7d6d37aef281ee1ff5f4f97576a9fbd2ef642a162ff89157551973059b8 , build time : Thu, 14 Nov 2019 01:22:27 UTC
  
linux-aws-devel-4.19.82-1.ph3.x86_64.rpm | size : 16M , sha256 : 
aab695a3027978a323a55f268f1f4192a9d3cf4d7085ba34a1a5b103773b2a96 , build time : Thu, 14 Nov 2019 01:22:27 UTC
  
linux-aws-docs-4.19.82-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
ea0a08dd9594681eb0f61a5353c30fe9cfdaec3c0c4dc57d66d94c52aa19a36b , build time : Thu, 14 Nov 2019 01:22:27 UTC
  
linux-aws-drivers-gpu-4.19.82-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
a523198bc1a59553043e7883af71f32a4fda8495b3019062e4f6bed1e04d1dcb , build time : Thu, 14 Nov 2019 01:22:27 UTC
  
linux-aws-oprofile-4.19.82-1.ph3.x86_64.rpm | size : 32K , sha256 : 
9b52f09955707a6043453dc23a460e045b6fa940f3e51ea0cd6e0cce9f2c87ef , build time : Thu, 14 Nov 2019 01:22:27 UTC
  
linux-aws-sound-4.19.82-1.ph3.x86_64.rpm | size : 240K , sha256 : 
dafa00e2c0b631df5f16deca1c84e2c4c3c5ec063ac6f90b9ff5bf9bd5acab11 , build time : Thu, 14 Nov 2019 01:22:27 UTC
  
linux-debuginfo-4.19.82-1.ph3.x86_64.rpm | size : 561M , sha256 : 
c28aeaa83de3206261f9491a88abe191567b1f1deb38061f8e02ab216f00651e , build time : Thu, 14 Nov 2019 01:24:56 UTC
  
linux-devel-4.19.82-1.ph3.x86_64.rpm | size : 13M , sha256 : 
af10612e4b65bdf02c9fa3e618103bba9644a962e25e9f46d4ebabb853f9495b , build time : Thu, 14 Nov 2019 01:24:56 UTC
  
linux-docs-4.19.82-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
5d0a4d42933ee8f1f035be2244890f7764ef92bfc70ede619234fd30bbe95f1e , build time : Thu, 14 Nov 2019 01:24:56 UTC
  
linux-drivers-gpu-4.19.82-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
7cf50e503380facefd4fcf489bb93a7701666d254e2ffc257192171b440ee2da , build time : Thu, 14 Nov 2019 01:24:56 UTC
  
linux-drivers-sound-4.19.82-1.ph3.x86_64.rpm | size : 532K , sha256 : 
60f6301f96c577ea09e535deee11cb776d8948b394d75fb41d45411a82f13cad , build time : Thu, 14 Nov 2019 01:24:56 UTC
  
linux-esx-4.19.82-1.ph3.x86_64.rpm | size : 9.7M , sha256 : 
4266105478cd3cc398d1413741393b04b4842346387ec8630f2b2003e542330f , build time : Thu, 14 Nov 2019 04:15:50 UTC
  
linux-esx-debuginfo-4.19.82-1.ph3.x86_64.rpm | size : 247M , sha256 : 
904c0b74c645591eb4ee089c4e19121967945b3e098b8709d69c7a43435f8afb , build time : Thu, 14 Nov 2019 01:17:23 UTC
  
linux-esx-devel-4.19.82-1.ph3.x86_64.rpm | size : 12M , sha256 : 
a7f284153fde5f06e903736bdb1d4cad6cc582017db49bc3e35e60d87a3be6ca , build time : Thu, 14 Nov 2019 01:17:23 UTC
  
linux-esx-docs-4.19.82-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
df6d3103bb38e2c305dc116841049e1185cf97c898d243f318535c6020d26148 , build time : Thu, 14 Nov 2019 01:17:23 UTC
  
linux-oprofile-4.19.82-1.ph3.x86_64.rpm | size : 48K , sha256 : 
fc541fc32946d78d426369fbf4360e6d2c3e9be5aac3f6e69c4676137bb6c8ed , build time : Thu, 14 Nov 2019 01:24:56 UTC
  
linux-secure-4.19.82-1.ph3.x86_64.rpm | size : 23M , sha256 : 
f4bf1626e107664be76a18e04eae48faf1cf0323d0cf4c37e1eb59b7f9517236 , build time : Thu, 14 Nov 2019 04:16:03 UTC
  
linux-secure-debuginfo-4.19.82-1.ph3.x86_64.rpm | size : 204M , sha256 : 
a57ce2143c1eb7ae1ef3251201b4d8b6a4b68dff56904ee14bc6cf1cf9948fac , build time : Thu, 14 Nov 2019 01:21:20 UTC
  
linux-secure-devel-4.19.82-1.ph3.x86_64.rpm | size : 13M , sha256 : 
1c673cd6f37e1257dede3462358f546797a10f1dce3c58a1395cde7be24a4716 , build time : Thu, 14 Nov 2019 01:21:20 UTC
  
linux-secure-docs-4.19.82-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
1a298ad101cc69df73eff2db48dc5963f44b84f3eb9b2b7930d73c7bad73de7c , build time : Thu, 14 Nov 2019 01:21:20 UTC
  
linux-secure-lkcm-4.19.82-1.ph3.x86_64.rpm | size : 24K , sha256 : 
6dac70c36ddbf0936e808358c512dbaefc07ac23ce241a62a8d7f4a26433f589 , build time : Thu, 14 Nov 2019 01:21:20 UTC
  
linux-tools-4.19.82-1.ph3.x86_64.rpm | size : 9.7M , sha256 : 
e28dc7137176ec8778eb838b4aafc591fc6f1cd7b7cd3830bf7de3282adfa1f6 , build time : Thu, 14 Nov 2019 01:24:56 UTC
  
linux-4.19.82-1.ph3.x86_64.rpm | size : 21M , sha256 : 51fd505434bf7739dab9639252d1d9bcfd9720aa472398c88c31d6fa58a2d152 
, build time : Thu, 14 Nov 2019 04:15:39 UTC
  
linux-api-headers-4.19.82-1.ph3.noarch.rpm | size : 1.4M , sha256 : 
462f0d7d5576108a2d60aa29d3df7de664bed412ca7e446c26b996f67e374be4 , build time : Thu, 14 Nov 2019 00:39:24 UTC
  
linux-aws-4.19.82-1.ph3.x86_64.rpm | size : 17M , sha256 : 
c54abac2e89950c718966cdecc207f9ba50a8e1a8d23e008db5933e7ad4d97dc , build time : Thu, 14 Nov 2019 04:16:14 UTC
  
linux-aws-debuginfo-4.19.82-1.ph3.x86_64.rpm | size : 467M , sha256 : 
2364a7d6d37aef281ee1ff5f4f97576a9fbd2ef642a162ff89157551973059b8 , build time : Thu, 14 Nov 2019 01:22:27 UTC
  
linux-aws-devel-4.19.82-1.ph3.x86_64.rpm | size : 16M , sha256 : 
aab695a3027978a323a55f268f1f4192a9d3cf4d7085ba34a1a5b103773b2a96 , build time : Thu, 14 Nov 2019 01:22:27 UTC
  
linux-aws-docs-4.19.82-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
ea0a08dd9594681eb0f61a5353c30fe9cfdaec3c0c4dc57d66d94c52aa19a36b , build time : Thu, 14 Nov 2019 01:22:27 UTC
  
linux-aws-drivers-gpu-4.19.82-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
a523198bc1a59553043e7883af71f32a4fda8495b3019062e4f6bed1e04d1dcb , build time : Thu, 14 Nov 2019 01:22:27 UTC
  
linux-aws-oprofile-4.19.82-1.ph3.x86_64.rpm | size : 32K , sha256 : 
9b52f09955707a6043453dc23a460e045b6fa940f3e51ea0cd6e0cce9f2c87ef , build time : Thu, 14 Nov 2019 01:22:27 UTC
  
linux-aws-sound-4.19.82-1.ph3.x86_64.rpm | size : 240K , sha256 : 
dafa00e2c0b631df5f16deca1c84e2c4c3c5ec063ac6f90b9ff5bf9bd5acab11 , build time : Thu, 14 Nov 2019 01:22:27 UTC
  
linux-debuginfo-4.19.82-1.ph3.x86_64.rpm | size : 561M , sha256 : 
c28aeaa83de3206261f9491a88abe191567b1f1deb38061f8e02ab216f00651e , build time : Thu, 14 Nov 2019 01:24:56 UTC
  
linux-devel-4.19.82-1.ph3.x86_64.rpm | size : 13M , sha256 : 
af10612e4b65bdf02c9fa3e618103bba9644a962e25e9f46d4ebabb853f9495b , build time : Thu, 14 Nov 2019 01:24:56 UTC
  
linux-docs-4.19.82-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
5d0a4d42933ee8f1f035be2244890f7764ef92bfc70ede619234fd30bbe95f1e , build time : Thu, 14 Nov 2019 01:24:56 UTC
  
linux-drivers-gpu-4.19.82-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
7cf50e503380facefd4fcf489bb93a7701666d254e2ffc257192171b440ee2da , build time : Thu, 14 Nov 2019 01:24:56 UTC
  
linux-drivers-sound-4.19.82-1.ph3.x86_64.rpm | size : 532K , sha256 : 
60f6301f96c577ea09e535deee11cb776d8948b394d75fb41d45411a82f13cad , build time : Thu, 14 Nov 2019 01:24:56 UTC
  
linux-esx-4.19.82-1.ph3.x86_64.rpm | size : 9.7M , sha256 : 
4266105478cd3cc398d1413741393b04b4842346387ec8630f2b2003e542330f , build time : Thu, 14 Nov 2019 04:15:50 UTC
  
linux-esx-debuginfo-4.19.82-1.ph3.x86_64.rpm | size : 247M , sha256 : 
904c0b74c645591eb4ee089c4e19121967945b3e098b8709d69c7a43435f8afb , build time : Thu, 14 Nov 2019 01:17:23 UTC
  
linux-esx-devel-4.19.82-1.ph3.x86_64.rpm | size : 12M , sha256 : 
a7f284153fde5f06e903736bdb1d4cad6cc582017db49bc3e35e60d87a3be6ca , build time : Thu, 14 Nov 2019 01:17:23 UTC
  
linux-esx-docs-4.19.82-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
df6d3103bb38e2c305dc116841049e1185cf97c898d243f318535c6020d26148 , build time : Thu, 14 Nov 2019 01:17:23 UTC
  
linux-oprofile-4.19.82-1.ph3.x86_64.rpm | size : 48K , sha256 : 
fc541fc32946d78d426369fbf4360e6d2c3e9be5aac3f6e69c4676137bb6c8ed , build time : Thu, 14 Nov 2019 01:24:56 UTC
  
linux-secure-4.19.82-1.ph3.x86_64.rpm | size : 23M , sha256 : 
f4bf1626e107664be76a18e04eae48faf1cf0323d0cf4c37e1eb59b7f9517236 , build time : Thu, 14 Nov 2019 04:16:03 UTC
  
linux-secure-debuginfo-4.19.82-1.ph3.x86_64.rpm | size : 204M , sha256 : 
a57ce2143c1eb7ae1ef3251201b4d8b6a4b68dff56904ee14bc6cf1cf9948fac , build time : Thu, 14 Nov 2019 01:21:20 UTC
  
linux-secure-devel-4.19.82-1.ph3.x86_64.rpm | size : 13M , sha256 : 
1c673cd6f37e1257dede3462358f546797a10f1dce3c58a1395cde7be24a4716 , build time : Thu, 14 Nov 2019 01:21:20 UTC
  
linux-secure-docs-4.19.82-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
1a298ad101cc69df73eff2db48dc5963f44b84f3eb9b2b7930d73c7bad73de7c , build time : Thu, 14 Nov 2019 01:21:20 UTC
  
linux-secure-lkcm-4.19.82-1.ph3.x86_64.rpm | size : 24K , sha256 : 
6dac70c36ddbf0936e808358c512dbaefc07ac23ce241a62a8d7f4a26433f589 , build time : Thu, 14 Nov 2019 01:21:20 UTC
  
linux-tools-4.19.82-1.ph3.x86_64.rpm | size : 9.7M , sha256 : 
e28dc7137176ec8778eb838b4aafc591fc6f1cd7b7cd3830bf7de3282adfa1f6 , build time : Thu, 14 Nov 2019 01:24:56 UTC
  
linux-4.19.82-1.ph3.x86_64.rpm | size : 21M , sha256 : 51fd505434bf7739dab9639252d1d9bcfd9720aa472398c88c31d6fa58a2d152 
, build time : Thu, 14 Nov 2019 04:15:39 UTC
  
linux-api-headers-4.19.82-1.ph3.noarch.rpm | size : 1.4M , sha256 : 
462f0d7d5576108a2d60aa29d3df7de664bed412ca7e446c26b996f67e374be4 , build time : Thu, 14 Nov 2019 00:39:24 UTC
  
linux-aws-4.19.82-1.ph3.x86_64.rpm | size : 17M , sha256 : 
c54abac2e89950c718966cdecc207f9ba50a8e1a8d23e008db5933e7ad4d97dc , build time : Thu, 14 Nov 2019 04:16:14 UTC
  
linux-aws-debuginfo-4.19.82-1.ph3.x86_64.rpm | size : 467M , sha256 : 
2364a7d6d37aef281ee1ff5f4f97576a9fbd2ef642a162ff89157551973059b8 , build time : Thu, 14 Nov 2019 01:22:27 UTC
  
linux-aws-devel-4.19.82-1.ph3.x86_64.rpm | size : 16M , sha256 : 
aab695a3027978a323a55f268f1f4192a9d3cf4d7085ba34a1a5b103773b2a96 , build time : Thu, 14 Nov 2019 01:22:27 UTC
  
linux-aws-docs-4.19.82-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
ea0a08dd9594681eb0f61a5353c30fe9cfdaec3c0c4dc57d66d94c52aa19a36b , build time : Thu, 14 Nov 2019 01:22:27 UTC
  
linux-aws-drivers-gpu-4.19.82-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
a523198bc1a59553043e7883af71f32a4fda8495b3019062e4f6bed1e04d1dcb , build time : Thu, 14 Nov 2019 01:22:27 UTC
  
linux-aws-oprofile-4.19.82-1.ph3.x86_64.rpm | size : 32K , sha256 : 
9b52f09955707a6043453dc23a460e045b6fa940f3e51ea0cd6e0cce9f2c87ef , build time : Thu, 14 Nov 2019 01:22:27 UTC
  
linux-aws-sound-4.19.82-1.ph3.x86_64.rpm | size : 240K , sha256 : 
dafa00e2c0b631df5f16deca1c84e2c4c3c5ec063ac6f90b9ff5bf9bd5acab11 , build time : Thu, 14 Nov 2019 01:22:27 UTC
  
linux-debuginfo-4.19.82-1.ph3.x86_64.rpm | size : 561M , sha256 : 
c28aeaa83de3206261f9491a88abe191567b1f1deb38061f8e02ab216f00651e , build time : Thu, 14 Nov 2019 01:24:56 UTC
  
linux-devel-4.19.82-1.ph3.x86_64.rpm | size : 13M , sha256 : 
af10612e4b65bdf02c9fa3e618103bba9644a962e25e9f46d4ebabb853f9495b , build time : Thu, 14 Nov 2019 01:24:56 UTC
  
linux-docs-4.19.82-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
5d0a4d42933ee8f1f035be2244890f7764ef92bfc70ede619234fd30bbe95f1e , build time : Thu, 14 Nov 2019 01:24:56 UTC
  
linux-drivers-gpu-4.19.82-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
7cf50e503380facefd4fcf489bb93a7701666d254e2ffc257192171b440ee2da , build time : Thu, 14 Nov 2019 01:24:56 UTC
  
linux-drivers-sound-4.19.82-1.ph3.x86_64.rpm | size : 532K , sha256 : 
60f6301f96c577ea09e535deee11cb776d8948b394d75fb41d45411a82f13cad , build time : Thu, 14 Nov 2019 01:24:56 UTC
  
linux-esx-4.19.82-1.ph3.x86_64.rpm | size : 9.7M , sha256 : 
4266105478cd3cc398d1413741393b04b4842346387ec8630f2b2003e542330f , build time : Thu, 14 Nov 2019 04:15:50 UTC
  
linux-esx-debuginfo-4.19.82-1.ph3.x86_64.rpm | size : 247M , sha256 : 
904c0b74c645591eb4ee089c4e19121967945b3e098b8709d69c7a43435f8afb , build time : Thu, 14 Nov 2019 01:17:23 UTC
  
linux-esx-devel-4.19.82-1.ph3.x86_64.rpm | size : 12M , sha256 : 
a7f284153fde5f06e903736bdb1d4cad6cc582017db49bc3e35e60d87a3be6ca , build time : Thu, 14 Nov 2019 01:17:23 UTC
  
linux-esx-docs-4.19.82-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
df6d3103bb38e2c305dc116841049e1185cf97c898d243f318535c6020d26148 , build time : Thu, 14 Nov 2019 01:17:23 UTC
  
linux-oprofile-4.19.82-1.ph3.x86_64.rpm | size : 48K , sha256 : 
fc541fc32946d78d426369fbf4360e6d2c3e9be5aac3f6e69c4676137bb6c8ed , build time : Thu, 14 Nov 2019 01:24:56 UTC
  
linux-secure-4.19.82-1.ph3.x86_64.rpm | size : 23M , sha256 : 
f4bf1626e107664be76a18e04eae48faf1cf0323d0cf4c37e1eb59b7f9517236 , build time : Thu, 14 Nov 2019 04:16:03 UTC
  
linux-secure-debuginfo-4.19.82-1.ph3.x86_64.rpm | size : 204M , sha256 : 
a57ce2143c1eb7ae1ef3251201b4d8b6a4b68dff56904ee14bc6cf1cf9948fac , build time : Thu, 14 Nov 2019 01:21:20 UTC
  
linux-secure-devel-4.19.82-1.ph3.x86_64.rpm | size : 13M , sha256 : 
1c673cd6f37e1257dede3462358f546797a10f1dce3c58a1395cde7be24a4716 , build time : Thu, 14 Nov 2019 01:21:20 UTC
  
linux-secure-docs-4.19.82-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
1a298ad101cc69df73eff2db48dc5963f44b84f3eb9b2b7930d73c7bad73de7c , build time : Thu, 14 Nov 2019 01:21:20 UTC
  
linux-secure-lkcm-4.19.82-1.ph3.x86_64.rpm | size : 24K , sha256 : 
6dac70c36ddbf0936e808358c512dbaefc07ac23ce241a62a8d7f4a26433f589 , build time : Thu, 14 Nov 2019 01:21:20 UTC
  
linux-tools-4.19.82-1.ph3.x86_64.rpm | size : 9.7M , sha256 : 
e28dc7137176ec8778eb838b4aafc591fc6f1cd7b7cd3830bf7de3282adfa1f6 , build time : Thu, 14 Nov 2019 01:24:56 UTC
  
linux-esx-4.19.82-1.ph3.x86_64.rpm | size : 9.7M , sha256 : 
4266105478cd3cc398d1413741393b04b4842346387ec8630f2b2003e542330f , build time : Thu, 14 Nov 2019 04:15:50 UTC
  
linux-esx-debuginfo-4.19.82-1.ph3.x86_64.rpm | size : 247M , sha256 : 
904c0b74c645591eb4ee089c4e19121967945b3e098b8709d69c7a43435f8afb , build time : Thu, 14 Nov 2019 01:17:23 UTC
  
linux-esx-devel-4.19.82-1.ph3.x86_64.rpm | size : 12M , sha256 : 
a7f284153fde5f06e903736bdb1d4cad6cc582017db49bc3e35e60d87a3be6ca , build time : Thu, 14 Nov 2019 01:17:23 UTC
  
linux-esx-docs-4.19.82-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
df6d3103bb38e2c305dc116841049e1185cf97c898d243f318535c6020d26148 , build time : Thu, 14 Nov 2019 01:17:23 UTC
  
linux-esx-4.19.82-1.ph3.x86_64.rpm | size : 9.7M , sha256 : 
4266105478cd3cc398d1413741393b04b4842346387ec8630f2b2003e542330f , build time : Thu, 14 Nov 2019 04:15:50 UTC
  
linux-esx-debuginfo-4.19.82-1.ph3.x86_64.rpm | size : 247M , sha256 : 
904c0b74c645591eb4ee089c4e19121967945b3e098b8709d69c7a43435f8afb , build time : Thu, 14 Nov 2019 01:17:23 UTC
  
linux-esx-devel-4.19.82-1.ph3.x86_64.rpm | size : 12M , sha256 : 
a7f284153fde5f06e903736bdb1d4cad6cc582017db49bc3e35e60d87a3be6ca , build time : Thu, 14 Nov 2019 01:17:23 UTC
  
linux-esx-docs-4.19.82-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
df6d3103bb38e2c305dc116841049e1185cf97c898d243f318535c6020d26148 , build time : Thu, 14 Nov 2019 01:17:23 UTC
  
linux-esx-4.19.82-1.ph3.x86_64.rpm | size : 9.7M , sha256 : 
4266105478cd3cc398d1413741393b04b4842346387ec8630f2b2003e542330f , build time : Thu, 14 Nov 2019 04:15:50 UTC
  
linux-esx-debuginfo-4.19.82-1.ph3.x86_64.rpm | size : 247M , sha256 : 
904c0b74c645591eb4ee089c4e19121967945b3e098b8709d69c7a43435f8afb , build time : Thu, 14 Nov 2019 01:17:23 UTC
  
linux-esx-devel-4.19.82-1.ph3.x86_64.rpm | size : 12M , sha256 : 
a7f284153fde5f06e903736bdb1d4cad6cc582017db49bc3e35e60d87a3be6ca , build time : Thu, 14 Nov 2019 01:17:23 UTC
  
linux-esx-docs-4.19.82-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
df6d3103bb38e2c305dc116841049e1185cf97c898d243f318535c6020d26148 , build time : Thu, 14 Nov 2019 01:17:23 UTC
  
wpa_supplicant-2.7-5.ph3.x86_64.rpm | size : 456K , sha256 : 
21d090e5277a9ca2b002a95479d33825d7848df87dbd27feddafbebe18541072 , build time : Thu, 14 Nov 2019 01:01:57 UTC
  
wpa_supplicant-debuginfo-2.7-5.ph3.x86_64.rpm | size : 2.3M , sha256 : 
5b0cc0d565204f3cb31bb2e48457a0599107df1ea8489ed0199f0d801debbc7d , build time : Thu, 14 Nov 2019 01:01:57 UTC
  
linux-secure-4.19.82-1.ph3.x86_64.rpm | size : 23M , sha256 : 
f4bf1626e107664be76a18e04eae48faf1cf0323d0cf4c37e1eb59b7f9517236 , build time : Thu, 14 Nov 2019 04:16:03 UTC
  
linux-secure-debuginfo-4.19.82-1.ph3.x86_64.rpm | size : 204M , sha256 : 
a57ce2143c1eb7ae1ef3251201b4d8b6a4b68dff56904ee14bc6cf1cf9948fac , build time : Thu, 14 Nov 2019 01:21:20 UTC
  
linux-secure-devel-4.19.82-1.ph3.x86_64.rpm | size : 13M , sha256 : 
1c673cd6f37e1257dede3462358f546797a10f1dce3c58a1395cde7be24a4716 , build time : Thu, 14 Nov 2019 01:21:20 UTC
  
linux-secure-docs-4.19.82-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
1a298ad101cc69df73eff2db48dc5963f44b84f3eb9b2b7930d73c7bad73de7c , build time : Thu, 14 Nov 2019 01:21:20 UTC
  
linux-secure-lkcm-4.19.82-1.ph3.x86_64.rpm | size : 24K , sha256 : 
6dac70c36ddbf0936e808358c512dbaefc07ac23ce241a62a8d7f4a26433f589 , build time : Thu, 14 Nov 2019 01:21:20 UTC
  
linux-secure-4.19.82-1.ph3.x86_64.rpm | size : 23M , sha256 : 
f4bf1626e107664be76a18e04eae48faf1cf0323d0cf4c37e1eb59b7f9517236 , build time : Thu, 14 Nov 2019 04:16:03 UTC
  
linux-secure-debuginfo-4.19.82-1.ph3.x86_64.rpm | size : 204M , sha256 : 
a57ce2143c1eb7ae1ef3251201b4d8b6a4b68dff56904ee14bc6cf1cf9948fac , build time : Thu, 14 Nov 2019 01:21:20 UTC
  
linux-secure-devel-4.19.82-1.ph3.x86_64.rpm | size : 13M , sha256 : 
1c673cd6f37e1257dede3462358f546797a10f1dce3c58a1395cde7be24a4716 , build time : Thu, 14 Nov 2019 01:21:20 UTC
  
linux-secure-docs-4.19.82-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
1a298ad101cc69df73eff2db48dc5963f44b84f3eb9b2b7930d73c7bad73de7c , build time : Thu, 14 Nov 2019 01:21:20 UTC
  
linux-secure-lkcm-4.19.82-1.ph3.x86_64.rpm | size : 24K , sha256 : 
6dac70c36ddbf0936e808358c512dbaefc07ac23ce241a62a8d7f4a26433f589 , build time : Thu, 14 Nov 2019 01:21:20 UTC
  
linux-secure-4.19.82-1.ph3.x86_64.rpm | size : 23M , sha256 : 
f4bf1626e107664be76a18e04eae48faf1cf0323d0cf4c37e1eb59b7f9517236 , build time : Thu, 14 Nov 2019 04:16:03 UTC
  
linux-secure-debuginfo-4.19.82-1.ph3.x86_64.rpm | size : 204M , sha256 : 
a57ce2143c1eb7ae1ef3251201b4d8b6a4b68dff56904ee14bc6cf1cf9948fac , build time : Thu, 14 Nov 2019 01:21:20 UTC
  
linux-secure-devel-4.19.82-1.ph3.x86_64.rpm | size : 13M , sha256 : 
1c673cd6f37e1257dede3462358f546797a10f1dce3c58a1395cde7be24a4716 , build time : Thu, 14 Nov 2019 01:21:20 UTC
  
linux-secure-docs-4.19.82-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
1a298ad101cc69df73eff2db48dc5963f44b84f3eb9b2b7930d73c7bad73de7c , build time : Thu, 14 Nov 2019 01:21:20 UTC
  
linux-secure-lkcm-4.19.82-1.ph3.x86_64.rpm | size : 24K , sha256 : 
6dac70c36ddbf0936e808358c512dbaefc07ac23ce241a62a8d7f4a26433f589 , build time : Thu, 14 Nov 2019 01:21:20 UTC
  
linux-aws-4.19.82-1.ph3.x86_64.rpm | size : 17M , sha256 : 
c54abac2e89950c718966cdecc207f9ba50a8e1a8d23e008db5933e7ad4d97dc , build time : Thu, 14 Nov 2019 04:16:14 UTC
  
linux-aws-debuginfo-4.19.82-1.ph3.x86_64.rpm | size : 467M , sha256 : 
2364a7d6d37aef281ee1ff5f4f97576a9fbd2ef642a162ff89157551973059b8 , build time : Thu, 14 Nov 2019 01:22:27 UTC
  
linux-aws-devel-4.19.82-1.ph3.x86_64.rpm | size : 16M , sha256 : 
aab695a3027978a323a55f268f1f4192a9d3cf4d7085ba34a1a5b103773b2a96 , build time : Thu, 14 Nov 2019 01:22:27 UTC
  
linux-aws-docs-4.19.82-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
ea0a08dd9594681eb0f61a5353c30fe9cfdaec3c0c4dc57d66d94c52aa19a36b , build time : Thu, 14 Nov 2019 01:22:27 UTC
  
linux-aws-drivers-gpu-4.19.82-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
a523198bc1a59553043e7883af71f32a4fda8495b3019062e4f6bed1e04d1dcb , build time : Thu, 14 Nov 2019 01:22:27 UTC
  
linux-aws-oprofile-4.19.82-1.ph3.x86_64.rpm | size : 32K , sha256 : 
9b52f09955707a6043453dc23a460e045b6fa940f3e51ea0cd6e0cce9f2c87ef , build time : Thu, 14 Nov 2019 01:22:27 UTC
  
linux-aws-sound-4.19.82-1.ph3.x86_64.rpm | size : 240K , sha256 : 
dafa00e2c0b631df5f16deca1c84e2c4c3c5ec063ac6f90b9ff5bf9bd5acab11 , build time : Thu, 14 Nov 2019 01:22:27 UTC
  
linux-aws-4.19.82-1.ph3.x86_64.rpm | size : 17M , sha256 : 
c54abac2e89950c718966cdecc207f9ba50a8e1a8d23e008db5933e7ad4d97dc , build time : Thu, 14 Nov 2019 04:16:14 UTC
  
linux-aws-debuginfo-4.19.82-1.ph3.x86_64.rpm | size : 467M , sha256 : 
2364a7d6d37aef281ee1ff5f4f97576a9fbd2ef642a162ff89157551973059b8 , build time : Thu, 14 Nov 2019 01:22:27 UTC
  
linux-aws-devel-4.19.82-1.ph3.x86_64.rpm | size : 16M , sha256 : 
aab695a3027978a323a55f268f1f4192a9d3cf4d7085ba34a1a5b103773b2a96 , build time : Thu, 14 Nov 2019 01:22:27 UTC
  
linux-aws-docs-4.19.82-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
ea0a08dd9594681eb0f61a5353c30fe9cfdaec3c0c4dc57d66d94c52aa19a36b , build time : Thu, 14 Nov 2019 01:22:27 UTC
  
linux-aws-drivers-gpu-4.19.82-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
a523198bc1a59553043e7883af71f32a4fda8495b3019062e4f6bed1e04d1dcb , build time : Thu, 14 Nov 2019 01:22:27 UTC
  
linux-aws-oprofile-4.19.82-1.ph3.x86_64.rpm | size : 32K , sha256 : 
9b52f09955707a6043453dc23a460e045b6fa940f3e51ea0cd6e0cce9f2c87ef , build time : Thu, 14 Nov 2019 01:22:27 UTC
  
linux-aws-sound-4.19.82-1.ph3.x86_64.rpm | size : 240K , sha256 : 
dafa00e2c0b631df5f16deca1c84e2c4c3c5ec063ac6f90b9ff5bf9bd5acab11 , build time : Thu, 14 Nov 2019 01:22:27 UTC
  
linux-aws-4.19.82-1.ph3.x86_64.rpm | size : 17M , sha256 : 
c54abac2e89950c718966cdecc207f9ba50a8e1a8d23e008db5933e7ad4d97dc , build time : Thu, 14 Nov 2019 04:16:14 UTC
  
linux-aws-debuginfo-4.19.82-1.ph3.x86_64.rpm | size : 467M , sha256 : 
2364a7d6d37aef281ee1ff5f4f97576a9fbd2ef642a162ff89157551973059b8 , build time : Thu, 14 Nov 2019 01:22:27 UTC
  
linux-aws-devel-4.19.82-1.ph3.x86_64.rpm | size : 16M , sha256 : 
aab695a3027978a323a55f268f1f4192a9d3cf4d7085ba34a1a5b103773b2a96 , build time : Thu, 14 Nov 2019 01:22:27 UTC
  
linux-aws-docs-4.19.82-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
ea0a08dd9594681eb0f61a5353c30fe9cfdaec3c0c4dc57d66d94c52aa19a36b , build time : Thu, 14 Nov 2019 01:22:27 UTC
  
linux-aws-drivers-gpu-4.19.82-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
a523198bc1a59553043e7883af71f32a4fda8495b3019062e4f6bed1e04d1dcb , build time : Thu, 14 Nov 2019 01:22:27 UTC
  
linux-aws-oprofile-4.19.82-1.ph3.x86_64.rpm | size : 32K , sha256 : 
9b52f09955707a6043453dc23a460e045b6fa940f3e51ea0cd6e0cce9f2c87ef , build time : Thu, 14 Nov 2019 01:22:27 UTC
  
linux-aws-sound-4.19.82-1.ph3.x86_64.rpm | size : 240K , sha256 : 
dafa00e2c0b631df5f16deca1c84e2c4c3c5ec063ac6f90b9ff5bf9bd5acab11 , build time : Thu, 14 Nov 2019 01:22:27 UTC
  
python2-2.7.16-3.ph3.x86_64.rpm | size : 764K , sha256 : 
ebe896db53785aa2fb53204f62e25555e7e5397f5a38271878e86be23035a95a , build time : Thu, 14 Nov 2019 00:42:13 UTC
  
python2-debuginfo-2.7.16-3.ph3.x86_64.rpm | size : 6.0M , sha256 : 
ced1c64ec15961d17bb8b7afd4710c82a7ef68668c9c5d5b584a6680c97136e4 , build time : Thu, 14 Nov 2019 00:42:13 UTC
  
python2-devel-2.7.16-3.ph3.x86_64.rpm | size : 1.1M , sha256 : 
3fd8c63a01d374638134e3970276d4b2283cfc5936214e1120e760454a236397 , build time : Thu, 14 Nov 2019 00:42:13 UTC
  
python2-libs-2.7.16-3.ph3.x86_64.rpm | size : 5.6M , sha256 : 
f6027c65baf58a357f429b1a3b9f34131630d6e88ea023bdc49334508cbaf1d0 , build time : Thu, 14 Nov 2019 00:42:13 UTC
  
python2-test-2.7.16-3.ph3.x86_64.rpm | size : 2.7M , sha256 : 
e67f08d4a868aafa35c045f865fbc1f8468b99cfebce7918798d4eb7c6ce5cf6 , build time : Thu, 14 Nov 2019 00:42:13 UTC
  
python2-tools-2.7.16-3.ph3.x86_64.rpm | size : 12K , sha256 : 
de23e2fdd1d3c53da2369e37a8bb0f0bcd32b09719bba80ac310261ca17ee0dd , build time : Thu, 14 Nov 2019 00:42:13 UTC
  
python3-3.7.5-1.ph3.x86_64.rpm | size : 1.1M , sha256 : 872516691567604e00cb2b3f150ab3122d4e6df75ff69459703e7723ceed6365
 , build time : Thu, 14 Nov 2019 00:46:32 UTC
  
python3-curses-3.7.5-1.ph3.x86_64.rpm | size : 52K , sha256 : 
bc92f139106229b41d11503829fc1cb3bc326a35e5e1e12765c5bf7da7af11b9 , build time : Thu, 14 Nov 2019 00:46:32 UTC
  
python3-debuginfo-3.7.5-1.ph3.x86_64.rpm | size : 8.7M , sha256 : 
0921fb9569cb78844a273efc7d420dcdd88c6d565debad21e96a1fec6e0a49bf , build time : Thu, 14 Nov 2019 00:46:32 UTC
  
python3-devel-3.7.5-1.ph3.x86_64.rpm | size : 188K , sha256 : 
3234517d0523716edcdec118e838dbc26dbdcdb4c4ad62d0ff81519aa133ad47 , build time : Thu, 14 Nov 2019 00:46:32 UTC
  
python3-libs-3.7.5-1.ph3.x86_64.rpm | size : 7.7M , sha256 : 
04dc0819617ae54f82f3b016e16deb5c51cb6dc7abf483e432150778e974fd66 , build time : Thu, 14 Nov 2019 00:46:32 UTC
  
python3-pip-3.7.5-1.ph3.noarch.rpm | size : 1.3M , sha256 : 
ed3a1ea66ff0b8bac914b459995ff6675af8e83b47dbc556cfb4470956f15663 , build time : Thu, 14 Nov 2019 00:46:32 UTC
  
python3-setuptools-3.7.5-1.ph3.noarch.rpm | size : 556K , sha256 : 
7a244200ff85d320a1423b1ec1f2ae07957e807a15e618dcac37dc3a69e321e0 , build time : Thu, 14 Nov 2019 00:46:32 UTC
  
python3-test-3.7.5-1.ph3.x86_64.rpm | size : 3.7M , sha256 : 
35ee6a180a154640d69c2f4db98926aa3424da0b755bfa7a700bffcef2c5bf60 , build time : Thu, 14 Nov 2019 00:46:32 UTC
  
python3-tools-3.7.5-1.ph3.x86_64.rpm | size : 172K , sha256 : 
9b4d83e6167c4d9b7b5cb605dfdd73c61950d0ff28c7d8d09995dcaaaeca5f6c , build time : Thu, 14 Nov 2019 00:46:32 UTC
  
python3-xml-3.7.5-1.ph3.x86_64.rpm | size : 96K , sha256 : 
e43f0650481278d5ef76f3d9f3a286c46465aafa3439270d059dca87e15ef3e5 , build time : Thu, 14 Nov 2019 00:46:32 UTC
