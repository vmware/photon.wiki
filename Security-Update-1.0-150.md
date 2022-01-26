



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2018-0150
  
Type            : Security
  
Severity        : ['Important', 'Moderate', 'Low']
  
Issue date      : 2018-06-21
  
Affected Release: 1.0

## Details
  
Updates of ['nghttp2', 'linux', 'linux-esx', 'gcc'] packages of Photon OS have been released.
## Affected Packages

### Important
  
nghttp2 - ['[CVE-2018-1000168](https://nvd.nist.gov/vuln/detail/CVE-2018-1000168)']
  
linux - ['[CVE-2017-8824](https://nvd.nist.gov/vuln/detail/CVE-2017-8824)', 
'[CVE-2017-17712](https://nvd.nist.gov/vuln/detail/CVE-2017-17712)', 
'[CVE-2017-17806](https://nvd.nist.gov/vuln/detail/CVE-2017-17806)', 
'[CVE-2017-17448](https://nvd.nist.gov/vuln/detail/CVE-2017-17448)', 
'[CVE-2017-17450](https://nvd.nist.gov/vuln/detail/CVE-2017-17450)', 
'[CVE-2019-18675](https://nvd.nist.gov/vuln/detail/CVE-2019-18675)', 
'[CVE-2018-5814](https://nvd.nist.gov/vuln/detail/CVE-2018-5814)', 
'[CVE-2017-17805](https://nvd.nist.gov/vuln/detail/CVE-2017-17805)', 
'[CVE-2017-18595](https://nvd.nist.gov/vuln/detail/CVE-2017-18595)']
  
linux-esx - ['[CVE-2017-8824](https://nvd.nist.gov/vuln/detail/CVE-2017-8824)', 
'[CVE-2017-17712](https://nvd.nist.gov/vuln/detail/CVE-2017-17712)', 
'[CVE-2017-17806](https://nvd.nist.gov/vuln/detail/CVE-2017-17806)', 
'[CVE-2017-17448](https://nvd.nist.gov/vuln/detail/CVE-2017-17448)', 
'[CVE-2017-17450](https://nvd.nist.gov/vuln/detail/CVE-2017-17450)', 
'[CVE-2019-18675](https://nvd.nist.gov/vuln/detail/CVE-2019-18675)', 
'[CVE-2018-5814](https://nvd.nist.gov/vuln/detail/CVE-2018-5814)', 
'[CVE-2017-17805](https://nvd.nist.gov/vuln/detail/CVE-2017-17805)', 
'[CVE-2017-18595](https://nvd.nist.gov/vuln/detail/CVE-2017-18595)']

### Moderate
  
linux - ['[CVE-2018-1000204](https://nvd.nist.gov/vuln/detail/CVE-2018-1000204)', 
'[CVE-2017-18257](https://nvd.nist.gov/vuln/detail/CVE-2017-18257)', 
'[CVE-2017-17449](https://nvd.nist.gov/vuln/detail/CVE-2017-17449)', 
'[CVE-2018-10087](https://nvd.nist.gov/vuln/detail/CVE-2018-10087)', 
'[CVE-2018-10021](https://nvd.nist.gov/vuln/detail/CVE-2018-10021)', 
'[CVE-2018-10124](https://nvd.nist.gov/vuln/detail/CVE-2018-10124)', 
'[CVE-2017-16914](https://nvd.nist.gov/vuln/detail/CVE-2017-16914)', 
'[CVE-2017-13695](https://nvd.nist.gov/vuln/detail/CVE-2017-13695)', 
'[CVE-2017-17558](https://nvd.nist.gov/vuln/detail/CVE-2017-17558)', 
'[CVE-2017-15129](https://nvd.nist.gov/vuln/detail/CVE-2017-15129)']
  
linux-esx - ['[CVE-2018-1000204](https://nvd.nist.gov/vuln/detail/CVE-2018-1000204)', 
'[CVE-2017-18257](https://nvd.nist.gov/vuln/detail/CVE-2017-18257)', 
'[CVE-2017-17449](https://nvd.nist.gov/vuln/detail/CVE-2017-17449)', 
'[CVE-2018-10087](https://nvd.nist.gov/vuln/detail/CVE-2018-10087)', 
'[CVE-2018-10021](https://nvd.nist.gov/vuln/detail/CVE-2018-10021)', 
'[CVE-2018-10124](https://nvd.nist.gov/vuln/detail/CVE-2018-10124)', 
'[CVE-2017-16914](https://nvd.nist.gov/vuln/detail/CVE-2017-16914)', 
'[CVE-2017-13695](https://nvd.nist.gov/vuln/detail/CVE-2017-13695)', 
'[CVE-2017-17558](https://nvd.nist.gov/vuln/detail/CVE-2017-17558)', 
'[CVE-2017-15129](https://nvd.nist.gov/vuln/detail/CVE-2017-15129)']
  
gcc - ['[CVE-2017-11671](https://nvd.nist.gov/vuln/detail/CVE-2017-11671)']

### Low
  
linux - ['[CVE-2018-18386](https://nvd.nist.gov/vuln/detail/CVE-2018-18386)']
  
linux-esx - ['[CVE-2018-18386](https://nvd.nist.gov/vuln/detail/CVE-2018-18386)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
nghttp2-debuginfo-1.23.1-2.ph1.x86_64.rpm | size : 328K , sha256 : 
c6a324c349d5d20aa28a3872df1cbd020cfa687a54e76cf5a28af1ddacd68a9d , build time : Thu, 21 Jun 2018 13:32:25 UTC
  
nghttp2-devel-1.23.1-2.ph1.x86_64.rpm | size : 44K , sha256 : 
8f6a822ef5c601b61ac9306095b93b15e21ec57cf15f74df1d70d9d94d44d1b0 , build time : Thu, 21 Jun 2018 13:32:25 UTC
  
nghttp2-1.23.1-2.ph1.x86_64.rpm | size : 132K , sha256 : 
9d9f2938cf255ff157d8499ba7268b4f85308e85950e6de30f7437fcabff65c6 , build time : Thu, 21 Jun 2018 13:32:25 UTC
  
linux-4.4.137-1.ph1.x86_64.rpm | size : 19M , sha256 : 28d059c5f6d79bb25843eba38ba76acfe629df3186007fdf92b665423803dd39 
, build time : Thu, 21 Jun 2018 14:07:18 UTC
  
linux-esx-4.4.137-1.ph1.x86_64.rpm | size : 7.5M , sha256 : 
af185582b2fc1a4951454c9269704445ae95e3160d7238b1e67347155ab51bae , build time : Thu, 21 Jun 2018 13:59:47 UTC
  
linux-esx-debuginfo-4.4.137-1.ph1.x86_64.rpm | size : 189M , sha256 : 
8380bb3af415e7dd7395d93c4e8a8dcdb02f744b806d1854472b28777b2a691e , build time : Thu, 21 Jun 2018 13:59:47 UTC
  
linux-docs-4.4.137-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
074254ddeef02ca867a2f4932993c8e691c66c82227fbbad157f123e0c8e5655 , build time : Thu, 21 Jun 2018 14:07:18 UTC
  
linux-api-headers-4.4.137-1.ph1.noarch.rpm | size : 1.1M , sha256 : 
9531704fc3e36eb7e604d7769e510012b9678af498044be90edad61b76131d28 , build time : Thu, 21 Jun 2018 12:41:50 UTC
  
linux-drivers-gpu-4.4.137-1.ph1.x86_64.rpm | size : 1.5M , sha256 : 
b6935c9f99b8a281dd0099e3a1977199563fa5bf683274a4503286ab7f048a6e , build time : Thu, 21 Jun 2018 14:07:18 UTC
  
linux-sound-4.4.137-1.ph1.x86_64.rpm | size : 256K , sha256 : 
5dfe0194e1bed271f62f44e559092c1cbeddf434f412d41db0592c612065b2c5 , build time : Thu, 21 Jun 2018 14:07:18 UTC
  
linux-debuginfo-4.4.137-1.ph1.x86_64.rpm | size : 424M , sha256 : 
6f2dd337885f1a33f0b5b2a96cb932de32e760fdfa0dac07520789cc69108ad2 , build time : Thu, 21 Jun 2018 14:07:18 UTC
  
linux-esx-devel-4.4.137-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
2e2179b92f773858304c0969895ee3cc2c6ebcc251e620cacb401682a45ea679 , build time : Thu, 21 Jun 2018 13:59:47 UTC
  
linux-oprofile-4.4.137-1.ph1.x86_64.rpm | size : 44K , sha256 : 
d18624d4834522c4f93ab47bf9c409ec3603000a4a322b59f6b4130249508027 , build time : Thu, 21 Jun 2018 14:07:18 UTC
  
linux-esx-docs-4.4.137-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
d7e43d1155b63d1d9de1b96cb46e97469d3850d3e55a7d0a0ba0513c6c01c5df , build time : Thu, 21 Jun 2018 13:59:47 UTC
  
linux-dev-4.4.137-1.ph1.x86_64.rpm | size : 10M , sha256 : 
0708889da10b7e70dcca256ca8ce502f5a6ded283702e412cbfb2920f0b16311 , build time : Thu, 21 Jun 2018 14:07:18 UTC
  
linux-tools-4.4.137-1.ph1.x86_64.rpm | size : 824K , sha256 : 
8af7bb49a28967150345c7406db46bc172629af943c554efb9bcfb3b1e444588 , build time : Thu, 21 Jun 2018 14:07:18 UTC
  
linux-4.4.137-1.ph1.x86_64.rpm | size : 19M , sha256 : 28d059c5f6d79bb25843eba38ba76acfe629df3186007fdf92b665423803dd39 
, build time : Thu, 21 Jun 2018 14:07:18 UTC
  
linux-esx-4.4.137-1.ph1.x86_64.rpm | size : 7.5M , sha256 : 
af185582b2fc1a4951454c9269704445ae95e3160d7238b1e67347155ab51bae , build time : Thu, 21 Jun 2018 13:59:47 UTC
  
linux-esx-debuginfo-4.4.137-1.ph1.x86_64.rpm | size : 189M , sha256 : 
8380bb3af415e7dd7395d93c4e8a8dcdb02f744b806d1854472b28777b2a691e , build time : Thu, 21 Jun 2018 13:59:47 UTC
  
linux-docs-4.4.137-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
074254ddeef02ca867a2f4932993c8e691c66c82227fbbad157f123e0c8e5655 , build time : Thu, 21 Jun 2018 14:07:18 UTC
  
linux-api-headers-4.4.137-1.ph1.noarch.rpm | size : 1.1M , sha256 : 
9531704fc3e36eb7e604d7769e510012b9678af498044be90edad61b76131d28 , build time : Thu, 21 Jun 2018 12:41:50 UTC
  
linux-drivers-gpu-4.4.137-1.ph1.x86_64.rpm | size : 1.5M , sha256 : 
b6935c9f99b8a281dd0099e3a1977199563fa5bf683274a4503286ab7f048a6e , build time : Thu, 21 Jun 2018 14:07:18 UTC
  
linux-sound-4.4.137-1.ph1.x86_64.rpm | size : 256K , sha256 : 
5dfe0194e1bed271f62f44e559092c1cbeddf434f412d41db0592c612065b2c5 , build time : Thu, 21 Jun 2018 14:07:18 UTC
  
linux-debuginfo-4.4.137-1.ph1.x86_64.rpm | size : 424M , sha256 : 
6f2dd337885f1a33f0b5b2a96cb932de32e760fdfa0dac07520789cc69108ad2 , build time : Thu, 21 Jun 2018 14:07:18 UTC
  
linux-esx-devel-4.4.137-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
2e2179b92f773858304c0969895ee3cc2c6ebcc251e620cacb401682a45ea679 , build time : Thu, 21 Jun 2018 13:59:47 UTC
  
linux-oprofile-4.4.137-1.ph1.x86_64.rpm | size : 44K , sha256 : 
d18624d4834522c4f93ab47bf9c409ec3603000a4a322b59f6b4130249508027 , build time : Thu, 21 Jun 2018 14:07:18 UTC
  
linux-esx-docs-4.4.137-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
d7e43d1155b63d1d9de1b96cb46e97469d3850d3e55a7d0a0ba0513c6c01c5df , build time : Thu, 21 Jun 2018 13:59:47 UTC
  
linux-dev-4.4.137-1.ph1.x86_64.rpm | size : 10M , sha256 : 
0708889da10b7e70dcca256ca8ce502f5a6ded283702e412cbfb2920f0b16311 , build time : Thu, 21 Jun 2018 14:07:18 UTC
  
linux-tools-4.4.137-1.ph1.x86_64.rpm | size : 824K , sha256 : 
8af7bb49a28967150345c7406db46bc172629af943c554efb9bcfb3b1e444588 , build time : Thu, 21 Jun 2018 14:07:18 UTC
  
linux-4.4.137-1.ph1.x86_64.rpm | size : 19M , sha256 : 28d059c5f6d79bb25843eba38ba76acfe629df3186007fdf92b665423803dd39 
, build time : Thu, 21 Jun 2018 14:07:18 UTC
  
linux-esx-4.4.137-1.ph1.x86_64.rpm | size : 7.5M , sha256 : 
af185582b2fc1a4951454c9269704445ae95e3160d7238b1e67347155ab51bae , build time : Thu, 21 Jun 2018 13:59:47 UTC
  
linux-esx-debuginfo-4.4.137-1.ph1.x86_64.rpm | size : 189M , sha256 : 
8380bb3af415e7dd7395d93c4e8a8dcdb02f744b806d1854472b28777b2a691e , build time : Thu, 21 Jun 2018 13:59:47 UTC
  
linux-docs-4.4.137-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
074254ddeef02ca867a2f4932993c8e691c66c82227fbbad157f123e0c8e5655 , build time : Thu, 21 Jun 2018 14:07:18 UTC
  
linux-api-headers-4.4.137-1.ph1.noarch.rpm | size : 1.1M , sha256 : 
9531704fc3e36eb7e604d7769e510012b9678af498044be90edad61b76131d28 , build time : Thu, 21 Jun 2018 12:41:50 UTC
  
linux-drivers-gpu-4.4.137-1.ph1.x86_64.rpm | size : 1.5M , sha256 : 
b6935c9f99b8a281dd0099e3a1977199563fa5bf683274a4503286ab7f048a6e , build time : Thu, 21 Jun 2018 14:07:18 UTC
  
linux-sound-4.4.137-1.ph1.x86_64.rpm | size : 256K , sha256 : 
5dfe0194e1bed271f62f44e559092c1cbeddf434f412d41db0592c612065b2c5 , build time : Thu, 21 Jun 2018 14:07:18 UTC
  
linux-debuginfo-4.4.137-1.ph1.x86_64.rpm | size : 424M , sha256 : 
6f2dd337885f1a33f0b5b2a96cb932de32e760fdfa0dac07520789cc69108ad2 , build time : Thu, 21 Jun 2018 14:07:18 UTC
  
linux-esx-devel-4.4.137-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
2e2179b92f773858304c0969895ee3cc2c6ebcc251e620cacb401682a45ea679 , build time : Thu, 21 Jun 2018 13:59:47 UTC
  
linux-oprofile-4.4.137-1.ph1.x86_64.rpm | size : 44K , sha256 : 
d18624d4834522c4f93ab47bf9c409ec3603000a4a322b59f6b4130249508027 , build time : Thu, 21 Jun 2018 14:07:18 UTC
  
linux-esx-docs-4.4.137-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
d7e43d1155b63d1d9de1b96cb46e97469d3850d3e55a7d0a0ba0513c6c01c5df , build time : Thu, 21 Jun 2018 13:59:47 UTC
  
linux-dev-4.4.137-1.ph1.x86_64.rpm | size : 10M , sha256 : 
0708889da10b7e70dcca256ca8ce502f5a6ded283702e412cbfb2920f0b16311 , build time : Thu, 21 Jun 2018 14:07:18 UTC
  
linux-tools-4.4.137-1.ph1.x86_64.rpm | size : 824K , sha256 : 
8af7bb49a28967150345c7406db46bc172629af943c554efb9bcfb3b1e444588 , build time : Thu, 21 Jun 2018 14:07:18 UTC
  
linux-esx-debuginfo-4.4.137-1.ph1.x86_64.rpm | size : 189M , sha256 : 
8380bb3af415e7dd7395d93c4e8a8dcdb02f744b806d1854472b28777b2a691e , build time : Thu, 21 Jun 2018 13:59:47 UTC
  
linux-esx-docs-4.4.137-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
d7e43d1155b63d1d9de1b96cb46e97469d3850d3e55a7d0a0ba0513c6c01c5df , build time : Thu, 21 Jun 2018 13:59:47 UTC
  
linux-esx-4.4.137-1.ph1.x86_64.rpm | size : 7.5M , sha256 : 
af185582b2fc1a4951454c9269704445ae95e3160d7238b1e67347155ab51bae , build time : Thu, 21 Jun 2018 13:59:47 UTC
  
linux-esx-devel-4.4.137-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
2e2179b92f773858304c0969895ee3cc2c6ebcc251e620cacb401682a45ea679 , build time : Thu, 21 Jun 2018 13:59:47 UTC
  
linux-esx-debuginfo-4.4.137-1.ph1.x86_64.rpm | size : 189M , sha256 : 
8380bb3af415e7dd7395d93c4e8a8dcdb02f744b806d1854472b28777b2a691e , build time : Thu, 21 Jun 2018 13:59:47 UTC
  
linux-esx-docs-4.4.137-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
d7e43d1155b63d1d9de1b96cb46e97469d3850d3e55a7d0a0ba0513c6c01c5df , build time : Thu, 21 Jun 2018 13:59:47 UTC
  
linux-esx-4.4.137-1.ph1.x86_64.rpm | size : 7.5M , sha256 : 
af185582b2fc1a4951454c9269704445ae95e3160d7238b1e67347155ab51bae , build time : Thu, 21 Jun 2018 13:59:47 UTC
  
linux-esx-devel-4.4.137-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
2e2179b92f773858304c0969895ee3cc2c6ebcc251e620cacb401682a45ea679 , build time : Thu, 21 Jun 2018 13:59:47 UTC
  
linux-esx-debuginfo-4.4.137-1.ph1.x86_64.rpm | size : 189M , sha256 : 
8380bb3af415e7dd7395d93c4e8a8dcdb02f744b806d1854472b28777b2a691e , build time : Thu, 21 Jun 2018 13:59:47 UTC
  
linux-esx-docs-4.4.137-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
d7e43d1155b63d1d9de1b96cb46e97469d3850d3e55a7d0a0ba0513c6c01c5df , build time : Thu, 21 Jun 2018 13:59:47 UTC
  
linux-esx-4.4.137-1.ph1.x86_64.rpm | size : 7.5M , sha256 : 
af185582b2fc1a4951454c9269704445ae95e3160d7238b1e67347155ab51bae , build time : Thu, 21 Jun 2018 13:59:47 UTC
  
linux-esx-devel-4.4.137-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
2e2179b92f773858304c0969895ee3cc2c6ebcc251e620cacb401682a45ea679 , build time : Thu, 21 Jun 2018 13:59:47 UTC
  
gcc-5.3.0-5.ph1.x86_64.rpm | size : 34M , sha256 : abf1dd08ac51b4d5a03676204e14134b272aad79e0a11bb5766d3f8a189c8077 , 
build time : Thu, 21 Jun 2018 13:28:12 UTC
  
gcc-debuginfo-5.3.0-5.ph1.x86_64.rpm | size : 136M , sha256 : 
f59793e4510ffe0ce3112fa2b487080984a45a596bab61fa80335d1ef7d01019 , build time : Thu, 21 Jun 2018 13:28:12 UTC
