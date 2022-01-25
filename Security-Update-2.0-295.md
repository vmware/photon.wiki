



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2020-0295
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2020-11-12
  
Affected Release: 2.0

## Details
  
Updates of ['linux-aws', 'linux-secure', 'ruby', 'python3', 'linux-esx', 'linux', 'apache-tomcat', 'pam_tacplus'] 
packages of Photon OS have been released.
## Affected Packages

### Critical
  
python3 - ['[CVE-2020-27619](https://nvd.nist.gov/vuln/detail/CVE-2020-27619)']
  
pam_tacplus - ['[CVE-2020-27743](https://nvd.nist.gov/vuln/detail/CVE-2020-27743)']

### Important
  
linux-aws - ['[CVE-2020-25645](https://nvd.nist.gov/vuln/detail/CVE-2020-25645)']
  
linux-secure - ['[CVE-2020-25645](https://nvd.nist.gov/vuln/detail/CVE-2020-25645)']
  
ruby - ['[CVE-2020-25613](https://nvd.nist.gov/vuln/detail/CVE-2020-25613)']
  
linux-esx - ['[CVE-2020-25645](https://nvd.nist.gov/vuln/detail/CVE-2020-25645)']
  
linux - ['[CVE-2020-25645](https://nvd.nist.gov/vuln/detail/CVE-2020-25645)']

### Moderate
  
linux-aws - ['[CVE-2020-25704](https://nvd.nist.gov/vuln/detail/CVE-2020-25704)', 
'[CVE-2020-8694](https://nvd.nist.gov/vuln/detail/CVE-2020-8694)']
  
linux-secure - ['[CVE-2020-25704](https://nvd.nist.gov/vuln/detail/CVE-2020-25704)', 
'[CVE-2020-8694](https://nvd.nist.gov/vuln/detail/CVE-2020-8694)']
  
linux-esx - ['[CVE-2020-25704](https://nvd.nist.gov/vuln/detail/CVE-2020-25704)', 
'[CVE-2020-8694](https://nvd.nist.gov/vuln/detail/CVE-2020-8694)']
  
linux - ['[CVE-2020-25704](https://nvd.nist.gov/vuln/detail/CVE-2020-25704)', 
'[CVE-2020-8694](https://nvd.nist.gov/vuln/detail/CVE-2020-8694)']
  
apache-tomcat - ['[CVE-2020-13943](https://nvd.nist.gov/vuln/detail/CVE-2020-13943)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-aws', 'linux-secure', 'linux-esx', 'linux'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
linux-aws-devel-4.9.241-4.ph2.x86_64.rpm | size : 11M , sha256 : 
a0db16b98e806d7d3871c49db881b1d3a67c809ae306e2dfcf026263e3b122b5 , build time : Wed, 11 Nov 2020 05:50:39 UTC
  
linux-aws-docs-4.9.241-4.ph2.x86_64.rpm | size : 7.3M , sha256 : 
c4ef99ab04a2c9ee9b92924ce86dfcf42a5cd80222772022dcf7aefc36731fa9 , build time : Wed, 11 Nov 2020 05:50:39 UTC
  
linux-aws-4.9.241-4.ph2.x86_64.rpm | size : 18M , sha256 : 
145268b50137b53c76d55405b80d415293a364866a1d4164d127b1de0d20a201 , build time : Wed, 11 Nov 2020 05:50:39 UTC
  
linux-aws-sound-4.9.241-4.ph2.x86_64.rpm | size : 268K , sha256 : 
62b5060d5a9851cc33aecd3b7a38b35727b6c260db4be5ff22380ceaf979ad18 , build time : Wed, 11 Nov 2020 05:50:39 UTC
  
linux-aws-drivers-gpu-4.9.241-4.ph2.x86_64.rpm | size : 1.5M , sha256 : 
b80c23cfa6baafb1cb9d98731e2acbdace4369d28a9b8a9ff62402d31552d57b , build time : Wed, 11 Nov 2020 05:50:39 UTC
  
linux-aws-oprofile-4.9.241-4.ph2.x86_64.rpm | size : 40K , sha256 : 
a56c3c684870399c14f3f02dfcb62272d88647738f613a70e3b7c269434e4234 , build time : Wed, 11 Nov 2020 05:50:39 UTC
  
linux-aws-devel-4.9.241-4.ph2.x86_64.rpm | size : 11M , sha256 : 
a0db16b98e806d7d3871c49db881b1d3a67c809ae306e2dfcf026263e3b122b5 , build time : Wed, 11 Nov 2020 05:50:39 UTC
  
linux-aws-docs-4.9.241-4.ph2.x86_64.rpm | size : 7.3M , sha256 : 
c4ef99ab04a2c9ee9b92924ce86dfcf42a5cd80222772022dcf7aefc36731fa9 , build time : Wed, 11 Nov 2020 05:50:39 UTC
  
linux-aws-4.9.241-4.ph2.x86_64.rpm | size : 18M , sha256 : 
145268b50137b53c76d55405b80d415293a364866a1d4164d127b1de0d20a201 , build time : Wed, 11 Nov 2020 05:50:39 UTC
  
linux-aws-sound-4.9.241-4.ph2.x86_64.rpm | size : 268K , sha256 : 
62b5060d5a9851cc33aecd3b7a38b35727b6c260db4be5ff22380ceaf979ad18 , build time : Wed, 11 Nov 2020 05:50:39 UTC
  
linux-aws-drivers-gpu-4.9.241-4.ph2.x86_64.rpm | size : 1.5M , sha256 : 
b80c23cfa6baafb1cb9d98731e2acbdace4369d28a9b8a9ff62402d31552d57b , build time : Wed, 11 Nov 2020 05:50:39 UTC
  
linux-aws-oprofile-4.9.241-4.ph2.x86_64.rpm | size : 40K , sha256 : 
a56c3c684870399c14f3f02dfcb62272d88647738f613a70e3b7c269434e4234 , build time : Wed, 11 Nov 2020 05:50:39 UTC
  
linux-secure-devel-4.9.241-4.ph2.x86_64.rpm | size : 11M , sha256 : 
6559320112e2b1e8944b9a2d64ac038474a04291b816ce6724a3239ed5a32730 , build time : Wed, 11 Nov 2020 05:48:30 UTC
  
linux-secure-lkcm-4.9.241-4.ph2.x86_64.rpm | size : 32K , sha256 : 
7202f478b68992785c89465563e401ffbbbfe518e80b40ececbd26363ec6105f , build time : Wed, 11 Nov 2020 05:48:30 UTC
  
linux-secure-4.9.241-4.ph2.x86_64.rpm | size : 22M , sha256 : 
724d23f7690fa9887b1b33aacba79570d9d92b679ff80d7ce6d692df1dd2ed5a , build time : Wed, 11 Nov 2020 11:55:25 UTC
  
linux-secure-docs-4.9.241-4.ph2.x86_64.rpm | size : 7.3M , sha256 : 
c4556a79328687ba345d4a20fd1ab4d86eff7fe752be5bfc6ed212de295d8c81 , build time : Wed, 11 Nov 2020 05:48:30 UTC
  
linux-secure-devel-4.9.241-4.ph2.x86_64.rpm | size : 11M , sha256 : 
6559320112e2b1e8944b9a2d64ac038474a04291b816ce6724a3239ed5a32730 , build time : Wed, 11 Nov 2020 05:48:30 UTC
  
linux-secure-lkcm-4.9.241-4.ph2.x86_64.rpm | size : 32K , sha256 : 
7202f478b68992785c89465563e401ffbbbfe518e80b40ececbd26363ec6105f , build time : Wed, 11 Nov 2020 05:48:30 UTC
  
linux-secure-4.9.241-4.ph2.x86_64.rpm | size : 22M , sha256 : 
724d23f7690fa9887b1b33aacba79570d9d92b679ff80d7ce6d692df1dd2ed5a , build time : Wed, 11 Nov 2020 11:55:25 UTC
  
linux-secure-docs-4.9.241-4.ph2.x86_64.rpm | size : 7.3M , sha256 : 
c4556a79328687ba345d4a20fd1ab4d86eff7fe752be5bfc6ed212de295d8c81 , build time : Wed, 11 Nov 2020 05:48:30 UTC
  
ruby-2.5.8-2.ph2.x86_64.rpm | size : 9.4M , sha256 : b390557187e31ad95803f18afbd7633751e5c4402e0726c124564514387eca08 , 
build time : Wed, 11 Nov 2020 05:39:03 UTC
  
python3-curses-3.6.9-5.ph2.x86_64.rpm | size : 60K , sha256 : 
9543463320dfa7da85c09d7e5ffb859f712eb80a2c4e78f3c97817900a0f55f5 , build time : Wed, 11 Nov 2020 02:55:29 UTC
  
python3-pip-3.6.9-5.ph2.noarch.rpm | size : 1.2M , sha256 : 
bb739d09d191cdcea21a6b34784c3291ad689cf738e7a7c0054b235cf398a60f , build time : Wed, 11 Nov 2020 02:55:29 UTC
  
python3-xml-3.6.9-5.ph2.x86_64.rpm | size : 96K , sha256 : 
84617b4ce960dc929d154d8616ae08ba3e6603c8cfa563fd663e26d136729858 , build time : Wed, 11 Nov 2020 02:55:29 UTC
  
python3-test-3.6.9-5.ph2.x86_64.rpm | size : 3.5M , sha256 : 
584e9b10026b1c90d60ff069324df27b28c6905c2df526a141429a3948184435 , build time : Wed, 11 Nov 2020 02:55:29 UTC
  
python3-tools-3.6.9-5.ph2.x86_64.rpm | size : 172K , sha256 : 
46a23a9d738f9d144f49e298110c0bd2c3aff02d4bb287ce87f712dce2981d86 , build time : Wed, 11 Nov 2020 02:55:29 UTC
  
python3-3.6.9-5.ph2.x86_64.rpm | size : 1.1M , sha256 : 5144fb677a9d986a03d02e29471a3d6a46158e7f0644ea1de3c6aafcb397f9e1
 , build time : Wed, 11 Nov 2020 02:55:29 UTC
  
python3-setuptools-3.6.9-5.ph2.noarch.rpm | size : 552K , sha256 : 
37539c70323754913d41530aae31556004749d87674d1bd311323ca11c62efb2 , build time : Wed, 11 Nov 2020 02:55:29 UTC
  
python3-devel-3.6.9-5.ph2.x86_64.rpm | size : 172K , sha256 : 
bd29f913c2b028e0ba59372f2aab1f801c77f6508b717c37e746b88a99b2d826 , build time : Wed, 11 Nov 2020 02:55:29 UTC
  
python3-libs-3.6.9-5.ph2.x86_64.rpm | size : 7.5M , sha256 : 
5ad1264cb0bfaeb51c23ca94ef2a1a5e2d515d1ffff331728b5d9c34b9eaae43 , build time : Wed, 11 Nov 2020 02:55:29 UTC
  
linux-esx-docs-4.9.241-4.ph2.x86_64.rpm | size : 7.3M , sha256 : 
679576ba222863505d61bc849c90927bcf72969b70a3c97164ed9df73867288f , build time : Wed, 11 Nov 2020 05:46:06 UTC
  
linux-esx-4.9.241-4.ph2.x86_64.rpm | size : 8.9M , sha256 : 
e6ee5f3b4b34da1f9c2abd020a1d92a648b3055669a4d40b79f92393ed0c4b10 , build time : Wed, 11 Nov 2020 11:54:10 UTC
  
linux-esx-devel-4.9.241-4.ph2.x86_64.rpm | size : 11M , sha256 : 
b1573897c62a774c180d9b1ed0f5ef069eca5825da042f4f0be3faa08fcde448 , build time : Wed, 11 Nov 2020 05:46:06 UTC
  
linux-esx-docs-4.9.241-4.ph2.x86_64.rpm | size : 7.3M , sha256 : 
679576ba222863505d61bc849c90927bcf72969b70a3c97164ed9df73867288f , build time : Wed, 11 Nov 2020 05:46:06 UTC
  
linux-esx-4.9.241-4.ph2.x86_64.rpm | size : 8.9M , sha256 : 
e6ee5f3b4b34da1f9c2abd020a1d92a648b3055669a4d40b79f92393ed0c4b10 , build time : Wed, 11 Nov 2020 11:54:10 UTC
  
linux-esx-devel-4.9.241-4.ph2.x86_64.rpm | size : 11M , sha256 : 
b1573897c62a774c180d9b1ed0f5ef069eca5825da042f4f0be3faa08fcde448 , build time : Wed, 11 Nov 2020 05:46:06 UTC
  
linux-4.9.241-4.ph2.x86_64.rpm | size : 20M , sha256 : 1c8a0e3aee0cb2b80b4b2190d9148be5a994fdc4e037aeb16462fefdee3753d2 
, build time : Wed, 11 Nov 2020 11:54:52 UTC
  
linux-esx-4.9.241-4.ph2.x86_64.rpm | size : 8.9M , sha256 : 
e6ee5f3b4b34da1f9c2abd020a1d92a648b3055669a4d40b79f92393ed0c4b10 , build time : Wed, 11 Nov 2020 11:54:10 UTC
  
linux-secure-4.9.241-4.ph2.x86_64.rpm | size : 22M , sha256 : 
724d23f7690fa9887b1b33aacba79570d9d92b679ff80d7ce6d692df1dd2ed5a , build time : Wed, 11 Nov 2020 11:55:25 UTC
  
linux-aws-4.9.241-4.ph2.x86_64.rpm | size : 18M , sha256 : 
145268b50137b53c76d55405b80d415293a364866a1d4164d127b1de0d20a201 , build time : Wed, 11 Nov 2020 05:50:39 UTC
  
linux-esx-docs-4.9.241-4.ph2.x86_64.rpm | size : 7.3M , sha256 : 
679576ba222863505d61bc849c90927bcf72969b70a3c97164ed9df73867288f , build time : Wed, 11 Nov 2020 05:46:06 UTC
  
linux-aws-sound-4.9.241-4.ph2.x86_64.rpm | size : 268K , sha256 : 
62b5060d5a9851cc33aecd3b7a38b35727b6c260db4be5ff22380ceaf979ad18 , build time : Wed, 11 Nov 2020 05:50:39 UTC
  
linux-devel-4.9.241-4.ph2.x86_64.rpm | size : 11M , sha256 : 
a55c154994186b253015ec53813543893040657b2065088186ec503010654b66 , build time : Wed, 11 Nov 2020 05:51:36 UTC
  
linux-aws-oprofile-4.9.241-4.ph2.x86_64.rpm | size : 40K , sha256 : 
a56c3c684870399c14f3f02dfcb62272d88647738f613a70e3b7c269434e4234 , build time : Wed, 11 Nov 2020 05:50:39 UTC
  
linux-secure-lkcm-4.9.241-4.ph2.x86_64.rpm | size : 32K , sha256 : 
7202f478b68992785c89465563e401ffbbbfe518e80b40ececbd26363ec6105f , build time : Wed, 11 Nov 2020 05:48:30 UTC
  
linux-tools-4.9.241-4.ph2.x86_64.rpm | size : 8.3M , sha256 : 
24f6e25c08242f2718cb9939a73f65a2b2758fc6115741df2cab783b6506590e , build time : Wed, 11 Nov 2020 05:51:36 UTC
  
linux-drivers-gpu-4.9.241-4.ph2.x86_64.rpm | size : 1.5M , sha256 : 
b126c36560a764ff5509feb4d1e70de6ed508f45a78af43a964e83d476a3665c , build time : Wed, 11 Nov 2020 05:51:36 UTC
  
linux-aws-docs-4.9.241-4.ph2.x86_64.rpm | size : 7.3M , sha256 : 
c4ef99ab04a2c9ee9b92924ce86dfcf42a5cd80222772022dcf7aefc36731fa9 , build time : Wed, 11 Nov 2020 05:50:39 UTC
  
linux-oprofile-4.9.241-4.ph2.x86_64.rpm | size : 52K , sha256 : 
94cdb0e804b46a0f0936ba4399a990a237f06059318810cad4d10a90ce85a697 , build time : Wed, 11 Nov 2020 05:51:36 UTC
  
linux-docs-4.9.241-4.ph2.x86_64.rpm | size : 7.3M , sha256 : 
78432c763e169634a7999ce38de089161d0c9e93beef304cfa8fa415c81fa925 , build time : Wed, 11 Nov 2020 05:51:36 UTC
  
linux-sound-4.9.241-4.ph2.x86_64.rpm | size : 276K , sha256 : 
0ac8f860c9e25febf5d7edc0f4359f405a46f30b4a4c763d5e4fe8690de2fe35 , build time : Wed, 11 Nov 2020 05:51:36 UTC
  
linux-secure-docs-4.9.241-4.ph2.x86_64.rpm | size : 7.3M , sha256 : 
c4556a79328687ba345d4a20fd1ab4d86eff7fe752be5bfc6ed212de295d8c81 , build time : Wed, 11 Nov 2020 05:48:30 UTC
  
linux-esx-devel-4.9.241-4.ph2.x86_64.rpm | size : 11M , sha256 : 
b1573897c62a774c180d9b1ed0f5ef069eca5825da042f4f0be3faa08fcde448 , build time : Wed, 11 Nov 2020 05:46:06 UTC
  
linux-aws-devel-4.9.241-4.ph2.x86_64.rpm | size : 11M , sha256 : 
a0db16b98e806d7d3871c49db881b1d3a67c809ae306e2dfcf026263e3b122b5 , build time : Wed, 11 Nov 2020 05:50:39 UTC
  
linux-secure-devel-4.9.241-4.ph2.x86_64.rpm | size : 11M , sha256 : 
6559320112e2b1e8944b9a2d64ac038474a04291b816ce6724a3239ed5a32730 , build time : Wed, 11 Nov 2020 05:48:30 UTC
  
linux-aws-drivers-gpu-4.9.241-4.ph2.x86_64.rpm | size : 1.5M , sha256 : 
b80c23cfa6baafb1cb9d98731e2acbdace4369d28a9b8a9ff62402d31552d57b , build time : Wed, 11 Nov 2020 05:50:39 UTC
  
linux-4.9.241-4.ph2.x86_64.rpm | size : 20M , sha256 : 1c8a0e3aee0cb2b80b4b2190d9148be5a994fdc4e037aeb16462fefdee3753d2 
, build time : Wed, 11 Nov 2020 11:54:52 UTC
  
linux-esx-4.9.241-4.ph2.x86_64.rpm | size : 8.9M , sha256 : 
e6ee5f3b4b34da1f9c2abd020a1d92a648b3055669a4d40b79f92393ed0c4b10 , build time : Wed, 11 Nov 2020 11:54:10 UTC
  
linux-secure-4.9.241-4.ph2.x86_64.rpm | size : 22M , sha256 : 
724d23f7690fa9887b1b33aacba79570d9d92b679ff80d7ce6d692df1dd2ed5a , build time : Wed, 11 Nov 2020 11:55:25 UTC
  
linux-aws-4.9.241-4.ph2.x86_64.rpm | size : 18M , sha256 : 
145268b50137b53c76d55405b80d415293a364866a1d4164d127b1de0d20a201 , build time : Wed, 11 Nov 2020 05:50:39 UTC
  
linux-esx-docs-4.9.241-4.ph2.x86_64.rpm | size : 7.3M , sha256 : 
679576ba222863505d61bc849c90927bcf72969b70a3c97164ed9df73867288f , build time : Wed, 11 Nov 2020 05:46:06 UTC
  
linux-aws-sound-4.9.241-4.ph2.x86_64.rpm | size : 268K , sha256 : 
62b5060d5a9851cc33aecd3b7a38b35727b6c260db4be5ff22380ceaf979ad18 , build time : Wed, 11 Nov 2020 05:50:39 UTC
  
linux-devel-4.9.241-4.ph2.x86_64.rpm | size : 11M , sha256 : 
a55c154994186b253015ec53813543893040657b2065088186ec503010654b66 , build time : Wed, 11 Nov 2020 05:51:36 UTC
  
linux-aws-oprofile-4.9.241-4.ph2.x86_64.rpm | size : 40K , sha256 : 
a56c3c684870399c14f3f02dfcb62272d88647738f613a70e3b7c269434e4234 , build time : Wed, 11 Nov 2020 05:50:39 UTC
  
linux-secure-lkcm-4.9.241-4.ph2.x86_64.rpm | size : 32K , sha256 : 
7202f478b68992785c89465563e401ffbbbfe518e80b40ececbd26363ec6105f , build time : Wed, 11 Nov 2020 05:48:30 UTC
  
linux-tools-4.9.241-4.ph2.x86_64.rpm | size : 8.3M , sha256 : 
24f6e25c08242f2718cb9939a73f65a2b2758fc6115741df2cab783b6506590e , build time : Wed, 11 Nov 2020 05:51:36 UTC
  
linux-drivers-gpu-4.9.241-4.ph2.x86_64.rpm | size : 1.5M , sha256 : 
b126c36560a764ff5509feb4d1e70de6ed508f45a78af43a964e83d476a3665c , build time : Wed, 11 Nov 2020 05:51:36 UTC
  
linux-aws-docs-4.9.241-4.ph2.x86_64.rpm | size : 7.3M , sha256 : 
c4ef99ab04a2c9ee9b92924ce86dfcf42a5cd80222772022dcf7aefc36731fa9 , build time : Wed, 11 Nov 2020 05:50:39 UTC
  
linux-oprofile-4.9.241-4.ph2.x86_64.rpm | size : 52K , sha256 : 
94cdb0e804b46a0f0936ba4399a990a237f06059318810cad4d10a90ce85a697 , build time : Wed, 11 Nov 2020 05:51:36 UTC
  
linux-docs-4.9.241-4.ph2.x86_64.rpm | size : 7.3M , sha256 : 
78432c763e169634a7999ce38de089161d0c9e93beef304cfa8fa415c81fa925 , build time : Wed, 11 Nov 2020 05:51:36 UTC
  
linux-sound-4.9.241-4.ph2.x86_64.rpm | size : 276K , sha256 : 
0ac8f860c9e25febf5d7edc0f4359f405a46f30b4a4c763d5e4fe8690de2fe35 , build time : Wed, 11 Nov 2020 05:51:36 UTC
  
linux-secure-docs-4.9.241-4.ph2.x86_64.rpm | size : 7.3M , sha256 : 
c4556a79328687ba345d4a20fd1ab4d86eff7fe752be5bfc6ed212de295d8c81 , build time : Wed, 11 Nov 2020 05:48:30 UTC
  
linux-esx-devel-4.9.241-4.ph2.x86_64.rpm | size : 11M , sha256 : 
b1573897c62a774c180d9b1ed0f5ef069eca5825da042f4f0be3faa08fcde448 , build time : Wed, 11 Nov 2020 05:46:06 UTC
  
linux-aws-devel-4.9.241-4.ph2.x86_64.rpm | size : 11M , sha256 : 
a0db16b98e806d7d3871c49db881b1d3a67c809ae306e2dfcf026263e3b122b5 , build time : Wed, 11 Nov 2020 05:50:39 UTC
  
linux-secure-devel-4.9.241-4.ph2.x86_64.rpm | size : 11M , sha256 : 
6559320112e2b1e8944b9a2d64ac038474a04291b816ce6724a3239ed5a32730 , build time : Wed, 11 Nov 2020 05:48:30 UTC
  
linux-aws-drivers-gpu-4.9.241-4.ph2.x86_64.rpm | size : 1.5M , sha256 : 
b80c23cfa6baafb1cb9d98731e2acbdace4369d28a9b8a9ff62402d31552d57b , build time : Wed, 11 Nov 2020 05:50:39 UTC
  
apache-tomcat-8.5.51-5.ph2.noarch.rpm | size : 8.1M , sha256 : 
466f561d5fb58c68382fa47c36ff2ab671d14a94c2ba47517abe462fe73c2217 , build time : Wed, 11 Nov 2020 05:23:09 UTC
  
pam_tacplus-1.6.1-1.ph2.x86_64.rpm | size : 60K , sha256 : 
6ada146c31dcf9ff249ed9de10284dc8e6c87f9745cb936a301d3cda3aaad6bc , build time : Wed, 11 Nov 2020 05:20:50 UTC
  
pam_tacplus-devel-1.6.1-1.ph2.x86_64.rpm | size : 28K , sha256 : 
646b43f6650a9a772fb8edb3f89a1ca93d7bc890519b49be596c231466fc8ac9 , build time : Wed, 11 Nov 2020 05:20:50 UTC
