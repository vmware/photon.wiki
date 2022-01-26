



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2019-0250
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate', 'Low']
  
Issue date      : 2019-09-03
  
Affected Release: 1.0

## Details
  
Updates of ['sysdig', 'linux', 'linux-esx', 'go', 'openjdk'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
linux - ['[CVE-2019-15926](https://nvd.nist.gov/vuln/detail/CVE-2019-15926)']
  
linux-esx - ['[CVE-2019-15926](https://nvd.nist.gov/vuln/detail/CVE-2019-15926)']
  
go - ['[CVE-2019-14809](https://nvd.nist.gov/vuln/detail/CVE-2019-14809)']

### Important
  
linux - ['[CVE-2019-15239](https://nvd.nist.gov/vuln/detail/CVE-2019-15239)', 
'[CVE-2018-20856](https://nvd.nist.gov/vuln/detail/CVE-2018-20856)', 
'[CVE-2017-18509](https://nvd.nist.gov/vuln/detail/CVE-2017-18509)', 
'[CVE-2019-11487](https://nvd.nist.gov/vuln/detail/CVE-2019-11487)']
  
linux-esx - ['[CVE-2019-15239](https://nvd.nist.gov/vuln/detail/CVE-2019-15239)', 
'[CVE-2018-20856](https://nvd.nist.gov/vuln/detail/CVE-2018-20856)', 
'[CVE-2017-18509](https://nvd.nist.gov/vuln/detail/CVE-2017-18509)', 
'[CVE-2019-11487](https://nvd.nist.gov/vuln/detail/CVE-2019-11487)']

### Moderate
  
sysdig - ['[CVE-2019-8339](https://nvd.nist.gov/vuln/detail/CVE-2019-8339)']
  
linux - ['[CVE-2019-1125](https://nvd.nist.gov/vuln/detail/CVE-2019-1125)', 
'[CVE-2019-14283](https://nvd.nist.gov/vuln/detail/CVE-2019-14283)', 
'[CVE-2019-14284](https://nvd.nist.gov/vuln/detail/CVE-2019-14284)', 
'[CVE-2019-20934](https://nvd.nist.gov/vuln/detail/CVE-2019-20934)']
  
linux-esx - ['[CVE-2019-1125](https://nvd.nist.gov/vuln/detail/CVE-2019-1125)', 
'[CVE-2019-14283](https://nvd.nist.gov/vuln/detail/CVE-2019-14283)', 
'[CVE-2019-14284](https://nvd.nist.gov/vuln/detail/CVE-2019-14284)', 
'[CVE-2019-20934](https://nvd.nist.gov/vuln/detail/CVE-2019-20934)']
  
openjdk - ['[CVE-2019-2816](https://nvd.nist.gov/vuln/detail/CVE-2019-2816)', 
'[CVE-2019-2762](https://nvd.nist.gov/vuln/detail/CVE-2019-2762)', 
'[CVE-2019-2745](https://nvd.nist.gov/vuln/detail/CVE-2019-2745)', 
'[CVE-2019-2769](https://nvd.nist.gov/vuln/detail/CVE-2019-2769)', 
'[CVE-2019-2821](https://nvd.nist.gov/vuln/detail/CVE-2019-2821)']

### Low
  
openjdk - ['[CVE-2019-2818](https://nvd.nist.gov/vuln/detail/CVE-2019-2818)', 
'[CVE-2019-2766](https://nvd.nist.gov/vuln/detail/CVE-2019-2766)', 
'[CVE-2019-2786](https://nvd.nist.gov/vuln/detail/CVE-2019-2786)', 
'[CVE-2019-2842](https://nvd.nist.gov/vuln/detail/CVE-2019-2842)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
sysdig-debuginfo-0.26.0-1.113123842.ph1.x86_64.rpm | size : 48M , sha256 : 
5d4aaeb0d0041c38c8bab623171b0d6457c225d0936f6affbd609372105ee1f4 , build time : Thu, 05 Sep 2019 05:23:07 UTC
  
sysdig-0.26.0-1.113123842.ph1.x86_64.rpm | size : 5.9M , sha256 : 
b5c79aa19de5421b3dec02a69dc62d9185905ce66a4bfa81724fe4c6f2a5b6e6 , build time : Thu, 05 Sep 2019 05:23:07 UTC
  
linux-oprofile-4.4.189-2.ph1.x86_64.rpm | size : 48K , sha256 : 
07cdd261daba3681e9b24ad48d1bfcac8fad823d7514c748cbf78f4b18dc4451 , build time : Thu, 05 Sep 2019 04:44:36 UTC
  
linux-drivers-gpu-4.4.189-2.ph1.x86_64.rpm | size : 1.5M , sha256 : 
0dbc9ab89cd365efd7636f556d5b4653c049b52a503ff4fd67a23327480a96f5 , build time : Thu, 05 Sep 2019 04:44:36 UTC
  
linux-4.4.189-2.ph1.x86_64.rpm | size : 19M , sha256 : 961459b1049ad51312d612cdccbafb89878f052ba93bec200d6baa1f30f5123d 
, build time : Thu, 05 Sep 2019 04:44:36 UTC
  
linux-docs-4.4.189-2.ph1.x86_64.rpm | size : 6.6M , sha256 : 
e97f3afce447dbfd9ea386c1dcc69584c64771ebc30e722cf4b752d6b2909aa0 , build time : Thu, 05 Sep 2019 04:44:36 UTC
  
linux-sound-4.4.189-2.ph1.x86_64.rpm | size : 264K , sha256 : 
1e95adbbb9e43b4a93fd659a497ad939e5bdedc76d8b3a2e73008f2c8aa5bf31 , build time : Thu, 05 Sep 2019 04:44:36 UTC
  
linux-esx-4.4.189-2.ph1.x86_64.rpm | size : 7.7M , sha256 : 
d82e5a3d6dfbee4e39613d9256076536f173f1981a23e20f93542d08ab3163a0 , build time : Thu, 05 Sep 2019 04:16:17 UTC
  
linux-dev-4.4.189-2.ph1.x86_64.rpm | size : 10M , sha256 : 
14d2449e4a5b11291bf236f40264b85887fc57742ad19429e59cdf0bac9cb1f2 , build time : Thu, 05 Sep 2019 04:44:36 UTC
  
linux-debuginfo-4.4.189-2.ph1.x86_64.rpm | size : 427M , sha256 : 
2c811089f78e963eb348dc29289c0916e136457c80788f771aa85954cc7a76a5 , build time : Thu, 05 Sep 2019 04:44:36 UTC
  
linux-esx-docs-4.4.189-2.ph1.x86_64.rpm | size : 6.6M , sha256 : 
3c4f23b5dfdbb483fba8b3c30ead6ac0eb9b4623570c9034ee074c48fa87ba88 , build time : Thu, 05 Sep 2019 04:16:17 UTC
  
linux-esx-devel-4.4.189-2.ph1.x86_64.rpm | size : 9.8M , sha256 : 
9f88c14eedc7fc9bf525cc7c15f368a3b98294d609dbd4c19894f80d442e93bf , build time : Thu, 05 Sep 2019 04:16:17 UTC
  
linux-tools-4.4.189-2.ph1.x86_64.rpm | size : 832K , sha256 : 
064b0d168437c0b180b9a8822f7f1a351168bc17f64bb393b97525dcba4872a0 , build time : Thu, 05 Sep 2019 04:44:36 UTC
  
linux-esx-debuginfo-4.4.189-2.ph1.x86_64.rpm | size : 192M , sha256 : 
464a6f7826ed65ccf91e4177e758eb5491fa97759fe46bc8a3a661ef2a321bd6 , build time : Thu, 05 Sep 2019 04:16:17 UTC
  
linux-oprofile-4.4.189-2.ph1.x86_64.rpm | size : 48K , sha256 : 
07cdd261daba3681e9b24ad48d1bfcac8fad823d7514c748cbf78f4b18dc4451 , build time : Thu, 05 Sep 2019 04:44:36 UTC
  
linux-drivers-gpu-4.4.189-2.ph1.x86_64.rpm | size : 1.5M , sha256 : 
0dbc9ab89cd365efd7636f556d5b4653c049b52a503ff4fd67a23327480a96f5 , build time : Thu, 05 Sep 2019 04:44:36 UTC
  
linux-4.4.189-2.ph1.x86_64.rpm | size : 19M , sha256 : 961459b1049ad51312d612cdccbafb89878f052ba93bec200d6baa1f30f5123d 
, build time : Thu, 05 Sep 2019 04:44:36 UTC
  
linux-docs-4.4.189-2.ph1.x86_64.rpm | size : 6.6M , sha256 : 
e97f3afce447dbfd9ea386c1dcc69584c64771ebc30e722cf4b752d6b2909aa0 , build time : Thu, 05 Sep 2019 04:44:36 UTC
  
linux-sound-4.4.189-2.ph1.x86_64.rpm | size : 264K , sha256 : 
1e95adbbb9e43b4a93fd659a497ad939e5bdedc76d8b3a2e73008f2c8aa5bf31 , build time : Thu, 05 Sep 2019 04:44:36 UTC
  
linux-esx-4.4.189-2.ph1.x86_64.rpm | size : 7.7M , sha256 : 
d82e5a3d6dfbee4e39613d9256076536f173f1981a23e20f93542d08ab3163a0 , build time : Thu, 05 Sep 2019 04:16:17 UTC
  
linux-dev-4.4.189-2.ph1.x86_64.rpm | size : 10M , sha256 : 
14d2449e4a5b11291bf236f40264b85887fc57742ad19429e59cdf0bac9cb1f2 , build time : Thu, 05 Sep 2019 04:44:36 UTC
  
linux-debuginfo-4.4.189-2.ph1.x86_64.rpm | size : 427M , sha256 : 
2c811089f78e963eb348dc29289c0916e136457c80788f771aa85954cc7a76a5 , build time : Thu, 05 Sep 2019 04:44:36 UTC
  
linux-esx-docs-4.4.189-2.ph1.x86_64.rpm | size : 6.6M , sha256 : 
3c4f23b5dfdbb483fba8b3c30ead6ac0eb9b4623570c9034ee074c48fa87ba88 , build time : Thu, 05 Sep 2019 04:16:17 UTC
  
linux-esx-devel-4.4.189-2.ph1.x86_64.rpm | size : 9.8M , sha256 : 
9f88c14eedc7fc9bf525cc7c15f368a3b98294d609dbd4c19894f80d442e93bf , build time : Thu, 05 Sep 2019 04:16:17 UTC
  
linux-tools-4.4.189-2.ph1.x86_64.rpm | size : 832K , sha256 : 
064b0d168437c0b180b9a8822f7f1a351168bc17f64bb393b97525dcba4872a0 , build time : Thu, 05 Sep 2019 04:44:36 UTC
  
linux-esx-debuginfo-4.4.189-2.ph1.x86_64.rpm | size : 192M , sha256 : 
464a6f7826ed65ccf91e4177e758eb5491fa97759fe46bc8a3a661ef2a321bd6 , build time : Thu, 05 Sep 2019 04:16:17 UTC
  
linux-oprofile-4.4.189-2.ph1.x86_64.rpm | size : 48K , sha256 : 
07cdd261daba3681e9b24ad48d1bfcac8fad823d7514c748cbf78f4b18dc4451 , build time : Thu, 05 Sep 2019 04:44:36 UTC
  
linux-drivers-gpu-4.4.189-2.ph1.x86_64.rpm | size : 1.5M , sha256 : 
0dbc9ab89cd365efd7636f556d5b4653c049b52a503ff4fd67a23327480a96f5 , build time : Thu, 05 Sep 2019 04:44:36 UTC
  
linux-4.4.189-2.ph1.x86_64.rpm | size : 19M , sha256 : 961459b1049ad51312d612cdccbafb89878f052ba93bec200d6baa1f30f5123d 
, build time : Thu, 05 Sep 2019 04:44:36 UTC
  
linux-docs-4.4.189-2.ph1.x86_64.rpm | size : 6.6M , sha256 : 
e97f3afce447dbfd9ea386c1dcc69584c64771ebc30e722cf4b752d6b2909aa0 , build time : Thu, 05 Sep 2019 04:44:36 UTC
  
linux-sound-4.4.189-2.ph1.x86_64.rpm | size : 264K , sha256 : 
1e95adbbb9e43b4a93fd659a497ad939e5bdedc76d8b3a2e73008f2c8aa5bf31 , build time : Thu, 05 Sep 2019 04:44:36 UTC
  
linux-esx-4.4.189-2.ph1.x86_64.rpm | size : 7.7M , sha256 : 
d82e5a3d6dfbee4e39613d9256076536f173f1981a23e20f93542d08ab3163a0 , build time : Thu, 05 Sep 2019 04:16:17 UTC
  
linux-dev-4.4.189-2.ph1.x86_64.rpm | size : 10M , sha256 : 
14d2449e4a5b11291bf236f40264b85887fc57742ad19429e59cdf0bac9cb1f2 , build time : Thu, 05 Sep 2019 04:44:36 UTC
  
linux-debuginfo-4.4.189-2.ph1.x86_64.rpm | size : 427M , sha256 : 
2c811089f78e963eb348dc29289c0916e136457c80788f771aa85954cc7a76a5 , build time : Thu, 05 Sep 2019 04:44:36 UTC
  
linux-esx-docs-4.4.189-2.ph1.x86_64.rpm | size : 6.6M , sha256 : 
3c4f23b5dfdbb483fba8b3c30ead6ac0eb9b4623570c9034ee074c48fa87ba88 , build time : Thu, 05 Sep 2019 04:16:17 UTC
  
linux-esx-devel-4.4.189-2.ph1.x86_64.rpm | size : 9.8M , sha256 : 
9f88c14eedc7fc9bf525cc7c15f368a3b98294d609dbd4c19894f80d442e93bf , build time : Thu, 05 Sep 2019 04:16:17 UTC
  
linux-tools-4.4.189-2.ph1.x86_64.rpm | size : 832K , sha256 : 
064b0d168437c0b180b9a8822f7f1a351168bc17f64bb393b97525dcba4872a0 , build time : Thu, 05 Sep 2019 04:44:36 UTC
  
linux-esx-debuginfo-4.4.189-2.ph1.x86_64.rpm | size : 192M , sha256 : 
464a6f7826ed65ccf91e4177e758eb5491fa97759fe46bc8a3a661ef2a321bd6 , build time : Thu, 05 Sep 2019 04:16:17 UTC
  
linux-esx-debuginfo-4.4.189-2.ph1.x86_64.rpm | size : 192M , sha256 : 
464a6f7826ed65ccf91e4177e758eb5491fa97759fe46bc8a3a661ef2a321bd6 , build time : Thu, 05 Sep 2019 04:16:17 UTC
  
linux-esx-docs-4.4.189-2.ph1.x86_64.rpm | size : 6.6M , sha256 : 
3c4f23b5dfdbb483fba8b3c30ead6ac0eb9b4623570c9034ee074c48fa87ba88 , build time : Thu, 05 Sep 2019 04:16:17 UTC
  
linux-esx-devel-4.4.189-2.ph1.x86_64.rpm | size : 9.8M , sha256 : 
9f88c14eedc7fc9bf525cc7c15f368a3b98294d609dbd4c19894f80d442e93bf , build time : Thu, 05 Sep 2019 04:16:17 UTC
  
linux-esx-4.4.189-2.ph1.x86_64.rpm | size : 7.7M , sha256 : 
d82e5a3d6dfbee4e39613d9256076536f173f1981a23e20f93542d08ab3163a0 , build time : Thu, 05 Sep 2019 04:16:17 UTC
  
linux-esx-debuginfo-4.4.189-2.ph1.x86_64.rpm | size : 192M , sha256 : 
464a6f7826ed65ccf91e4177e758eb5491fa97759fe46bc8a3a661ef2a321bd6 , build time : Thu, 05 Sep 2019 04:16:17 UTC
  
linux-esx-docs-4.4.189-2.ph1.x86_64.rpm | size : 6.6M , sha256 : 
3c4f23b5dfdbb483fba8b3c30ead6ac0eb9b4623570c9034ee074c48fa87ba88 , build time : Thu, 05 Sep 2019 04:16:17 UTC
  
linux-esx-devel-4.4.189-2.ph1.x86_64.rpm | size : 9.8M , sha256 : 
9f88c14eedc7fc9bf525cc7c15f368a3b98294d609dbd4c19894f80d442e93bf , build time : Thu, 05 Sep 2019 04:16:17 UTC
  
linux-esx-4.4.189-2.ph1.x86_64.rpm | size : 7.7M , sha256 : 
d82e5a3d6dfbee4e39613d9256076536f173f1981a23e20f93542d08ab3163a0 , build time : Thu, 05 Sep 2019 04:16:17 UTC
  
linux-esx-debuginfo-4.4.189-2.ph1.x86_64.rpm | size : 192M , sha256 : 
464a6f7826ed65ccf91e4177e758eb5491fa97759fe46bc8a3a661ef2a321bd6 , build time : Thu, 05 Sep 2019 04:16:17 UTC
  
linux-esx-docs-4.4.189-2.ph1.x86_64.rpm | size : 6.6M , sha256 : 
3c4f23b5dfdbb483fba8b3c30ead6ac0eb9b4623570c9034ee074c48fa87ba88 , build time : Thu, 05 Sep 2019 04:16:17 UTC
  
linux-esx-devel-4.4.189-2.ph1.x86_64.rpm | size : 9.8M , sha256 : 
9f88c14eedc7fc9bf525cc7c15f368a3b98294d609dbd4c19894f80d442e93bf , build time : Thu, 05 Sep 2019 04:16:17 UTC
  
linux-esx-4.4.189-2.ph1.x86_64.rpm | size : 7.7M , sha256 : 
d82e5a3d6dfbee4e39613d9256076536f173f1981a23e20f93542d08ab3163a0 , build time : Thu, 05 Sep 2019 04:16:17 UTC
  
go-1.11.13-1.ph1.x86_64.rpm | size : 149M , sha256 : 93f2c02b4ccf232f8f63d0ffe5c636df7e81437cb1025ebf3bfaff182c8d922d , 
build time : Thu, 05 Sep 2019 04:11:34 UTC
  
openjdk-debuginfo-1.8.0.222-1.ph1.x86_64.rpm | size : 9.5M , sha256 : 
a105e34ab08d3c781dc44a09246ed01ec384d9ba069a7ac13bdd35e7938d43a2 , build time : Thu, 05 Sep 2019 04:12:20 UTC
  
openjdk-src-1.8.0.222-1.ph1.x86_64.rpm | size : 47M , sha256 : 
f6cd71f82cf8701072fea34760f877b782753a41ae6d1d6bcd4ce346a62455b2 , build time : Thu, 05 Sep 2019 04:12:20 UTC
  
openjdk-sample-1.8.0.222-1.ph1.x86_64.rpm | size : 460K , sha256 : 
d53fdfc1ef6c5f66588b189d3bc730fad26d96af12e1ed57874423bb77990519 , build time : Thu, 05 Sep 2019 04:12:20 UTC
  
openjdk-doc-1.8.0.222-1.ph1.x86_64.rpm | size : 2.4M , sha256 : 
7e800f225c590fd33038cdfed893d2e6c165c3ebfb82592e8c50f02112433a5e , build time : Thu, 05 Sep 2019 04:12:20 UTC
  
openjdk-1.8.0.222-1.ph1.x86_64.rpm | size : 12M , sha256 : 
40d56f87ef21a2fcf4f8fd55b6bfd201095087f2726d1183afc9ea7640eb4036 , build time : Thu, 05 Sep 2019 04:12:20 UTC
  
openjdk-debuginfo-1.8.0.222-1.ph1.x86_64.rpm | size : 9.5M , sha256 : 
a105e34ab08d3c781dc44a09246ed01ec384d9ba069a7ac13bdd35e7938d43a2 , build time : Thu, 05 Sep 2019 04:12:20 UTC
  
openjdk-src-1.8.0.222-1.ph1.x86_64.rpm | size : 47M , sha256 : 
f6cd71f82cf8701072fea34760f877b782753a41ae6d1d6bcd4ce346a62455b2 , build time : Thu, 05 Sep 2019 04:12:20 UTC
  
openjdk-sample-1.8.0.222-1.ph1.x86_64.rpm | size : 460K , sha256 : 
d53fdfc1ef6c5f66588b189d3bc730fad26d96af12e1ed57874423bb77990519 , build time : Thu, 05 Sep 2019 04:12:20 UTC
  
openjdk-doc-1.8.0.222-1.ph1.x86_64.rpm | size : 2.4M , sha256 : 
7e800f225c590fd33038cdfed893d2e6c165c3ebfb82592e8c50f02112433a5e , build time : Thu, 05 Sep 2019 04:12:20 UTC
  
openjdk-1.8.0.222-1.ph1.x86_64.rpm | size : 12M , sha256 : 
40d56f87ef21a2fcf4f8fd55b6bfd201095087f2726d1183afc9ea7640eb4036 , build time : Thu, 05 Sep 2019 04:12:20 UTC
