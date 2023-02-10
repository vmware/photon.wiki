



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2020-3.0-0093
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2020-05-20
  
Affected Release: 3.0

## Details
  
Updates of ['linux', 'linux-esx', 'glibc', 'linux-secure', 'git', 'linux-aws', 'ntp', 'json-c'] packages of Photon OS 
have been released.
## Affected Packages

### Important
  
git - ['[CVE-2020-11008](https://nvd.nist.gov/vuln/detail/CVE-2020-11008)']
  
ntp - ['[CVE-2020-11868](https://nvd.nist.gov/vuln/detail/CVE-2020-11868)']
  
json-c - ['[CVE-2020-12762](https://nvd.nist.gov/vuln/detail/CVE-2020-12762)']

### Moderate
  
linux - ['[CVE-2019-18885](https://nvd.nist.gov/vuln/detail/CVE-2019-18885)']
  
linux-esx - ['[CVE-2019-18885](https://nvd.nist.gov/vuln/detail/CVE-2019-18885)']
  
glibc - ['[CVE-2016-10739](https://nvd.nist.gov/vuln/detail/CVE-2016-10739)', 
'[CVE-2020-10029](https://nvd.nist.gov/vuln/detail/CVE-2020-10029)']
  
linux-secure - ['[CVE-2019-18885](https://nvd.nist.gov/vuln/detail/CVE-2019-18885)']
  
linux-aws - ['[CVE-2019-18885](https://nvd.nist.gov/vuln/detail/CVE-2019-18885)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx', 'glibc', 'linux-secure', 'linux-aws'] after updating, a reboot is required for
 taking effect.
## Updated Packages Information
  
linux-4.19.115-6.ph3.x86_64.rpm | size : 22M , sha256 : ed213b5f0f148783390d89bb967db5b47d3dbd8543f44c0a69a63581f31418f1
 , build time : Wed, 20 May 2020 03:36:53 UTC
  
linux-aws-4.19.115-4.ph3.x86_64.rpm | size : 17M , sha256 : 
e9843698fed8ad3613d1a8816e01bac87b622bc706b0cf06b52ce1179d1ead62 , build time : Wed, 20 May 2020 02:53:38 UTC
  
linux-aws-devel-4.19.115-4.ph3.x86_64.rpm | size : 16M , sha256 : 
337b0139febfaca57704d81991ce70468dba4d84e4390671d2c38a247a84574f , build time : Wed, 20 May 2020 02:53:38 UTC
  
linux-aws-docs-4.19.115-4.ph3.x86_64.rpm | size : 8.2M , sha256 : 
8b24964ed66df824392cfd95fa7a77ad5a102183f9014aeb6c032fbc220c3cd0 , build time : Wed, 20 May 2020 02:53:38 UTC
  
linux-aws-drivers-gpu-4.19.115-4.ph3.x86_64.rpm | size : 1.5M , sha256 : 
2bdc7b0bddb4915e37f73655f2e702e9964e530b1c0c2e0d87ce78adbc0051d1 , build time : Wed, 20 May 2020 02:53:38 UTC
  
linux-aws-hmacgen-4.19.115-4.ph3.x86_64.rpm | size : 20K , sha256 : 
c525d910e65d6938e3fe1dabbcbe823e089c51d45a7022933d29cf43c2f020da , build time : Wed, 20 May 2020 02:53:38 UTC
  
linux-aws-oprofile-4.19.115-4.ph3.x86_64.rpm | size : 36K , sha256 : 
5c9e813547f59c78b0dc412d4d5c74aaefcc112bed5062385976870af7b47e6d , build time : Wed, 20 May 2020 02:53:38 UTC
  
linux-aws-sound-4.19.115-4.ph3.x86_64.rpm | size : 240K , sha256 : 
b23eac1b9287ca3b0f78287138d3071e06a500b83a0787098900816180dc9212 , build time : Wed, 20 May 2020 02:53:38 UTC
  
linux-devel-4.19.115-6.ph3.x86_64.rpm | size : 13M , sha256 : 
c7136e9cde9ba27ff1a4a34a86816982b7f36fb818e1e0ceed04ae6a621ab0b3 , build time : Wed, 20 May 2020 02:56:10 UTC
  
linux-docs-4.19.115-6.ph3.x86_64.rpm | size : 8.2M , sha256 : 
97ef65b977b29e164fb239001c855b379f0ddd023e13e29b92586a26d597f4cd , build time : Wed, 20 May 2020 02:56:10 UTC
  
linux-drivers-gpu-4.19.115-6.ph3.x86_64.rpm | size : 1.5M , sha256 : 
64823c87f6b98a23849f497ebae1d3725543319c02f5e26ece0495a959b337c5 , build time : Wed, 20 May 2020 02:56:10 UTC
  
linux-drivers-sound-4.19.115-6.ph3.x86_64.rpm | size : 536K , sha256 : 
a13082137d2a52e2c52c2ac81f96c8089984baf7217e43c727dcd44af1940476 , build time : Wed, 20 May 2020 02:56:10 UTC
  
linux-esx-4.19.115-6.ph3.x86_64.rpm | size : 9.9M , sha256 : 
0f309ab2e1e4cd8ed2ace46468215b7dd1421193224faa43853d59e3b06c69ed , build time : Wed, 20 May 2020 03:37:02 UTC
  
linux-esx-devel-4.19.115-6.ph3.x86_64.rpm | size : 12M , sha256 : 
d5fa5f22633ddd25bbc84d0dabafe2f1969b15a34f6682fec1419bbffe180ac9 , build time : Wed, 20 May 2020 02:49:25 UTC
  
linux-esx-docs-4.19.115-6.ph3.x86_64.rpm | size : 8.2M , sha256 : 
36bc4c6f188853ebfb5d21aa02a5f44e34a9a77fe6d2396f9a46ca3b4534c65d , build time : Wed, 20 May 2020 02:49:25 UTC
  
linux-esx-hmacgen-4.19.115-6.ph3.x86_64.rpm | size : 32K , sha256 : 
e7a512edce9cb9cfca0571f3364a1ff28a158098d15819da5a9c516cb27dc7e2 , build time : Wed, 20 May 2020 02:49:25 UTC
  
linux-hmacgen-4.19.115-6.ph3.x86_64.rpm | size : 36K , sha256 : 
106a496c89c7dcae873c42e26551ea682fa83383022d032540f9825f5c2b5f00 , build time : Wed, 20 May 2020 02:56:10 UTC
  
linux-oprofile-4.19.115-6.ph3.x86_64.rpm | size : 52K , sha256 : 
1c98413ab03506b390f6c1b69fbcd0405f7d43d5f1c52eca2df4343c55ebea7c , build time : Wed, 20 May 2020 02:56:10 UTC
  
linux-secure-4.19.115-4.ph3.x86_64.rpm | size : 23M , sha256 : 
ebce405e7822b8592a4849b5b91f7eb79f52041b35d68eaf27745c81d0bf5ae0 , build time : Wed, 20 May 2020 03:38:24 UTC
  
linux-secure-devel-4.19.115-4.ph3.x86_64.rpm | size : 13M , sha256 : 
c1ab039f2727cc9805c40b9bde71489c403d09815fd020ec4b679900389eaf6f , build time : Wed, 20 May 2020 02:52:38 UTC
  
linux-secure-docs-4.19.115-4.ph3.x86_64.rpm | size : 8.2M , sha256 : 
b8cfa14b4f1ee46b733dd0e66af0f808d1667af386e273b372c5ef10d65d474c , build time : Wed, 20 May 2020 02:52:38 UTC
  
linux-secure-hmacgen-4.19.115-4.ph3.x86_64.rpm | size : 28K , sha256 : 
ce2dd22123940d5e6929d533700221f48bdbb345b8fa7d48c878a8879ddd8df8 , build time : Wed, 20 May 2020 02:52:38 UTC
  
linux-secure-lkcm-4.19.115-4.ph3.x86_64.rpm | size : 28K , sha256 : 
e58f9baaf0bd9a2a469f997f55137717019abb9a7f5212d91be863187e324804 , build time : Wed, 20 May 2020 02:52:38 UTC
  
linux-tools-4.19.115-6.ph3.x86_64.rpm | size : 9.7M , sha256 : 
9b7060563e0a337f65ea12673ea080306a2ac1750f9ee8893f51f97608b42dc3 , build time : Wed, 20 May 2020 02:56:10 UTC
  
linux-esx-4.19.115-6.ph3.x86_64.rpm | size : 9.9M , sha256 : 
0f309ab2e1e4cd8ed2ace46468215b7dd1421193224faa43853d59e3b06c69ed , build time : Wed, 20 May 2020 03:37:02 UTC
  
linux-esx-devel-4.19.115-6.ph3.x86_64.rpm | size : 12M , sha256 : 
d5fa5f22633ddd25bbc84d0dabafe2f1969b15a34f6682fec1419bbffe180ac9 , build time : Wed, 20 May 2020 02:49:25 UTC
  
linux-esx-docs-4.19.115-6.ph3.x86_64.rpm | size : 8.2M , sha256 : 
36bc4c6f188853ebfb5d21aa02a5f44e34a9a77fe6d2396f9a46ca3b4534c65d , build time : Wed, 20 May 2020 02:49:25 UTC
  
linux-esx-hmacgen-4.19.115-6.ph3.x86_64.rpm | size : 32K , sha256 : 
e7a512edce9cb9cfca0571f3364a1ff28a158098d15819da5a9c516cb27dc7e2 , build time : Wed, 20 May 2020 02:49:25 UTC
  
glibc-2.28-5.ph3.x86_64.rpm | size : 3.9M , sha256 : 02e8ef0f59eae3ecd06d8a377f225f64980d1fcb8a19c04c678fca379626e3ea , 
build time : Wed, 20 May 2020 02:21:41 UTC
  
glibc-devel-2.28-5.ph3.x86_64.rpm | size : 3.0M , sha256 : 
731299584e19a3b8f195cef3e0ed744f60f2b46ae18de6d61461106c27e63ab4 , build time : Wed, 20 May 2020 02:21:41 UTC
  
glibc-i18n-2.28-5.ph3.x86_64.rpm | size : 4.5M , sha256 : 
d095fd849277b97944368f1a921adc780eabf85f1248e0cdd03e1378fc556332 , build time : Wed, 20 May 2020 02:21:41 UTC
  
glibc-iconv-2.28-5.ph3.x86_64.rpm | size : 2.8M , sha256 : 
89e390ed3e22ba79e682e571762e72cc5bf203dbe5b1a5fe2e6df273997e6fe1 , build time : Wed, 20 May 2020 02:21:41 UTC
  
glibc-lang-2.28-5.ph3.x86_64.rpm | size : 1.4M , sha256 : 
cb277ac61d2a65ef0eab646d5e09c06b733d35b07ef51fb177e358c9ec2b8526 , build time : Wed, 20 May 2020 02:21:41 UTC
  
glibc-nscd-2.28-5.ph3.x86_64.rpm | size : 80K , sha256 : 
4b4929edb1733215c4fd85662067df7fe6b5c0afd8d0294f380cf658dfa051d4 , build time : Wed, 20 May 2020 02:21:41 UTC
  
glibc-tools-2.28-5.ph3.x86_64.rpm | size : 356K , sha256 : 
8d6fc3cc65bcd94e6e1d628aa6f16d1a3279f9df65ef672337ebd848c6f9af72 , build time : Wed, 20 May 2020 02:21:41 UTC
  
glibc-2.28-5.ph3.x86_64.rpm | size : 3.9M , sha256 : 02e8ef0f59eae3ecd06d8a377f225f64980d1fcb8a19c04c678fca379626e3ea , 
build time : Wed, 20 May 2020 02:21:41 UTC
  
glibc-devel-2.28-5.ph3.x86_64.rpm | size : 3.0M , sha256 : 
731299584e19a3b8f195cef3e0ed744f60f2b46ae18de6d61461106c27e63ab4 , build time : Wed, 20 May 2020 02:21:41 UTC
  
glibc-i18n-2.28-5.ph3.x86_64.rpm | size : 4.5M , sha256 : 
d095fd849277b97944368f1a921adc780eabf85f1248e0cdd03e1378fc556332 , build time : Wed, 20 May 2020 02:21:41 UTC
  
glibc-iconv-2.28-5.ph3.x86_64.rpm | size : 2.8M , sha256 : 
89e390ed3e22ba79e682e571762e72cc5bf203dbe5b1a5fe2e6df273997e6fe1 , build time : Wed, 20 May 2020 02:21:41 UTC
  
glibc-lang-2.28-5.ph3.x86_64.rpm | size : 1.4M , sha256 : 
cb277ac61d2a65ef0eab646d5e09c06b733d35b07ef51fb177e358c9ec2b8526 , build time : Wed, 20 May 2020 02:21:41 UTC
  
glibc-nscd-2.28-5.ph3.x86_64.rpm | size : 80K , sha256 : 
4b4929edb1733215c4fd85662067df7fe6b5c0afd8d0294f380cf658dfa051d4 , build time : Wed, 20 May 2020 02:21:41 UTC
  
glibc-tools-2.28-5.ph3.x86_64.rpm | size : 356K , sha256 : 
8d6fc3cc65bcd94e6e1d628aa6f16d1a3279f9df65ef672337ebd848c6f9af72 , build time : Wed, 20 May 2020 02:21:41 UTC
  
linux-secure-4.19.115-4.ph3.x86_64.rpm | size : 23M , sha256 : 
ebce405e7822b8592a4849b5b91f7eb79f52041b35d68eaf27745c81d0bf5ae0 , build time : Wed, 20 May 2020 03:38:24 UTC
  
linux-secure-devel-4.19.115-4.ph3.x86_64.rpm | size : 13M , sha256 : 
c1ab039f2727cc9805c40b9bde71489c403d09815fd020ec4b679900389eaf6f , build time : Wed, 20 May 2020 02:52:38 UTC
  
linux-secure-docs-4.19.115-4.ph3.x86_64.rpm | size : 8.2M , sha256 : 
b8cfa14b4f1ee46b733dd0e66af0f808d1667af386e273b372c5ef10d65d474c , build time : Wed, 20 May 2020 02:52:38 UTC
  
linux-secure-hmacgen-4.19.115-4.ph3.x86_64.rpm | size : 28K , sha256 : 
ce2dd22123940d5e6929d533700221f48bdbb345b8fa7d48c878a8879ddd8df8 , build time : Wed, 20 May 2020 02:52:38 UTC
  
linux-secure-lkcm-4.19.115-4.ph3.x86_64.rpm | size : 28K , sha256 : 
e58f9baaf0bd9a2a469f997f55137717019abb9a7f5212d91be863187e324804 , build time : Wed, 20 May 2020 02:52:38 UTC
  
git-2.23.3-1.ph3.x86_64.rpm | size : 12M , sha256 : bbad23ccbefd27d74171e5f17b3aec475886caa551b830de14942beb7725ba06 , 
build time : Wed, 20 May 2020 02:25:00 UTC
  
git-lang-2.23.3-1.ph3.x86_64.rpm | size : 2.0M , sha256 : 
9a4e148dd61c76fabd501e88292334eb08d82facd30f7e67a0e7826751772c98 , build time : Wed, 20 May 2020 02:25:00 UTC
  
linux-aws-4.19.115-4.ph3.x86_64.rpm | size : 17M , sha256 : 
e9843698fed8ad3613d1a8816e01bac87b622bc706b0cf06b52ce1179d1ead62 , build time : Wed, 20 May 2020 02:53:38 UTC
  
linux-aws-devel-4.19.115-4.ph3.x86_64.rpm | size : 16M , sha256 : 
337b0139febfaca57704d81991ce70468dba4d84e4390671d2c38a247a84574f , build time : Wed, 20 May 2020 02:53:38 UTC
  
linux-aws-docs-4.19.115-4.ph3.x86_64.rpm | size : 8.2M , sha256 : 
8b24964ed66df824392cfd95fa7a77ad5a102183f9014aeb6c032fbc220c3cd0 , build time : Wed, 20 May 2020 02:53:38 UTC
  
linux-aws-drivers-gpu-4.19.115-4.ph3.x86_64.rpm | size : 1.5M , sha256 : 
2bdc7b0bddb4915e37f73655f2e702e9964e530b1c0c2e0d87ce78adbc0051d1 , build time : Wed, 20 May 2020 02:53:38 UTC
  
linux-aws-hmacgen-4.19.115-4.ph3.x86_64.rpm | size : 20K , sha256 : 
c525d910e65d6938e3fe1dabbcbe823e089c51d45a7022933d29cf43c2f020da , build time : Wed, 20 May 2020 02:53:38 UTC
  
linux-aws-oprofile-4.19.115-4.ph3.x86_64.rpm | size : 36K , sha256 : 
5c9e813547f59c78b0dc412d4d5c74aaefcc112bed5062385976870af7b47e6d , build time : Wed, 20 May 2020 02:53:38 UTC
  
linux-aws-sound-4.19.115-4.ph3.x86_64.rpm | size : 240K , sha256 : 
b23eac1b9287ca3b0f78287138d3071e06a500b83a0787098900816180dc9212 , build time : Wed, 20 May 2020 02:53:38 UTC
  
ntp-4.2.8p14-1.ph3.x86_64.rpm | size : 3.6M , sha256 : 8986b1498df993384c15e755646d20ba9e4d86ecf9c46f25eadd54edf3e326c5 
, build time : Wed, 20 May 2020 02:33:05 UTC
  
ntp-perl-4.2.8p14-1.ph3.x86_64.rpm | size : 28K , sha256 : 
eb1f637ed3fac02592977c7f8d2e38b038b77df8df2b8f499ae3f09dcd46421d , build time : Wed, 20 May 2020 02:33:05 UTC
  
json-c-0.13.1-2.ph3.x86_64.rpm | size : 72K , sha256 : 5819029e37c219ac8212faa757f73537ed87c31360b4e4dd4ecca5bd61968a53 
, build time : Wed, 20 May 2020 02:26:25 UTC
  
json-c-devel-0.13.1-2.ph3.x86_64.rpm | size : 32K , sha256 : 
400077990fca2b4ea4ec703614c906cd8969605b3225354caac4a6d011042b36 , build time : Wed, 20 May 2020 02:26:25 UTC
