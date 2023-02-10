



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2022-4.0-0168
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2022-04-01
  
Affected Release: 4.0

## Details
  
Updates of ['linux-aws', 'curl', 'linux-rt', 'linux-esx', 'bindutils', 'linux', 'vim', 'linux-secure', 'lua'] packages 
of Photon OS have been released.
## Affected Packages

### Critical
  
curl - ['[CVE-2022-22623](https://nvd.nist.gov/vuln/detail/CVE-2022-22623)']

### Important
  
bindutils - ['[CVE-2021-25220](https://nvd.nist.gov/vuln/detail/CVE-2021-25220)']
  
vim - ['[CVE-2022-0572](https://nvd.nist.gov/vuln/detail/CVE-2022-0572)', 
'[CVE-2022-0943](https://nvd.nist.gov/vuln/detail/CVE-2022-0943)', 
'[CVE-2022-0729](https://nvd.nist.gov/vuln/detail/CVE-2022-0729)']

### Moderate
  
linux-aws - ['[CVE-2022-1016](https://nvd.nist.gov/vuln/detail/CVE-2022-1016)', 
'[CVE-2022-1015](https://nvd.nist.gov/vuln/detail/CVE-2022-1015)']
  
linux-rt - ['[CVE-2022-1016](https://nvd.nist.gov/vuln/detail/CVE-2022-1016)', 
'[CVE-2022-1015](https://nvd.nist.gov/vuln/detail/CVE-2022-1015)']
  
linux-esx - ['[CVE-2022-1016](https://nvd.nist.gov/vuln/detail/CVE-2022-1016)', 
'[CVE-2022-1015](https://nvd.nist.gov/vuln/detail/CVE-2022-1015)']
  
bindutils - ['[CVE-2022-0396](https://nvd.nist.gov/vuln/detail/CVE-2022-0396)']
  
linux - ['[CVE-2022-1016](https://nvd.nist.gov/vuln/detail/CVE-2022-1016)', 
'[CVE-2022-1015](https://nvd.nist.gov/vuln/detail/CVE-2022-1015)']
  
vim - ['[CVE-2022-0714](https://nvd.nist.gov/vuln/detail/CVE-2022-0714)']
  
linux-secure - ['[CVE-2022-1016](https://nvd.nist.gov/vuln/detail/CVE-2022-1016)', 
'[CVE-2022-1015](https://nvd.nist.gov/vuln/detail/CVE-2022-1015)']
  
lua - ['[CVE-2021-44964](https://nvd.nist.gov/vuln/detail/CVE-2021-44964)', 
'[CVE-2021-44647](https://nvd.nist.gov/vuln/detail/CVE-2021-44647)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-aws', 'linux-rt', 'linux-esx', 'linux', 'linux-secure'] after updating, a reboot is required 
for taking effect.
## Updated Packages Information
  
linux-aws-5.10.103-3.ph4.x86_64.rpm | size : 23M , sha256 : 
ae1abc90c64db498b0279208a562c866563da29ed47e6a7e2f1d20d2f6dc25fb , build time : Fri, 01 Apr 2022 03:04:46 UTC
  
linux-aws-devel-5.10.103-3.ph4.x86_64.rpm | size : 12M , sha256 : 
e5cd06daa7dc9d4369c6a556b456b47e892b28092a4225f7168a2860bb362c75 , build time : Fri, 01 Apr 2022 03:04:46 UTC
  
linux-aws-docs-5.10.103-3.ph4.x86_64.rpm | size : 7.8M , sha256 : 
ba7572c2f0e027344f354c1a6afda9be9e1820b11510c738213628efd1154c93 , build time : Fri, 01 Apr 2022 03:04:46 UTC
  
linux-aws-drivers-gpu-5.10.103-3.ph4.x86_64.rpm | size : 2.2M , sha256 : 
c0277dd879c29b4d9be98733984a37007a321dbc1db6702ee7279fb54b98dde9 , build time : Fri, 01 Apr 2022 03:04:46 UTC
  
linux-aws-oprofile-5.10.103-3.ph4.x86_64.rpm | size : 40K , sha256 : 
f99036f646526caf4cf557a877fadfb2bbd60d9cc5093f5ca6d244dc23118a80 , build time : Fri, 01 Apr 2022 03:04:46 UTC
  
linux-aws-sound-5.10.103-3.ph4.x86_64.rpm | size : 256K , sha256 : 
e26af113db13edccccaa363083f149f8d9926106c6e8a2bade0bd4b4e4df4762 , build time : Fri, 01 Apr 2022 03:04:46 UTC
  
linux-aws-5.10.103-3.ph4.x86_64.rpm | size : 23M , sha256 : 
ae1abc90c64db498b0279208a562c866563da29ed47e6a7e2f1d20d2f6dc25fb , build time : Fri, 01 Apr 2022 03:04:46 UTC
  
linux-aws-devel-5.10.103-3.ph4.x86_64.rpm | size : 12M , sha256 : 
e5cd06daa7dc9d4369c6a556b456b47e892b28092a4225f7168a2860bb362c75 , build time : Fri, 01 Apr 2022 03:04:46 UTC
  
linux-aws-docs-5.10.103-3.ph4.x86_64.rpm | size : 7.8M , sha256 : 
ba7572c2f0e027344f354c1a6afda9be9e1820b11510c738213628efd1154c93 , build time : Fri, 01 Apr 2022 03:04:46 UTC
  
linux-aws-drivers-gpu-5.10.103-3.ph4.x86_64.rpm | size : 2.2M , sha256 : 
c0277dd879c29b4d9be98733984a37007a321dbc1db6702ee7279fb54b98dde9 , build time : Fri, 01 Apr 2022 03:04:46 UTC
  
linux-aws-oprofile-5.10.103-3.ph4.x86_64.rpm | size : 40K , sha256 : 
f99036f646526caf4cf557a877fadfb2bbd60d9cc5093f5ca6d244dc23118a80 , build time : Fri, 01 Apr 2022 03:04:46 UTC
  
linux-aws-sound-5.10.103-3.ph4.x86_64.rpm | size : 256K , sha256 : 
e26af113db13edccccaa363083f149f8d9926106c6e8a2bade0bd4b4e4df4762 , build time : Fri, 01 Apr 2022 03:04:46 UTC
  
curl-7.82.0-1.ph4.x86_64.rpm | size : 148K , sha256 : f1e3e24c1d5b04c5320f7d1d25347c992d0c4dafe2e50ca31b9fd51e141183cb ,
 build time : Fri, 01 Apr 2022 02:53:15 UTC
  
curl-devel-7.82.0-1.ph4.x86_64.rpm | size : 776K , sha256 : 
6dbc9db8ff9641b3a11e95540596ffac8e686e3a00ec9f7aa4a390920ece134c , build time : Fri, 01 Apr 2022 02:53:15 UTC
  
curl-libs-7.82.0-1.ph4.x86_64.rpm | size : 284K , sha256 : 
58a8865b6750f285180f6c17f9d7a6b2fba4d5b367599a336c888ed223ba538b , build time : Fri, 01 Apr 2022 02:53:15 UTC
  
linux-rt-5.10.103-3.ph4.x86_64.rpm | size : 28M , sha256 : 
09cc42bc89da4659e56708e0a3dfac732c63a24a0b6c0b07a0619b1936cb9a2f , build time : Fri, 01 Apr 2022 04:50:48 UTC
  
linux-rt-devel-5.10.103-3.ph4.x86_64.rpm | size : 12M , sha256 : 
d26ab9fb03cee45695d2d21bfef9d8b701d78471652d191a06af8ccf852ea0f7 , build time : Fri, 01 Apr 2022 03:04:52 UTC
  
linux-rt-docs-5.10.103-3.ph4.x86_64.rpm | size : 7.8M , sha256 : 
e6c8213a5e9b437329c538cb40ec04cbe6176f5c123e69ec341a9d16471b9af1 , build time : Fri, 01 Apr 2022 03:04:52 UTC
  
linux-rt-5.10.103-3.ph4.x86_64.rpm | size : 28M , sha256 : 
09cc42bc89da4659e56708e0a3dfac732c63a24a0b6c0b07a0619b1936cb9a2f , build time : Fri, 01 Apr 2022 04:50:48 UTC
  
linux-rt-devel-5.10.103-3.ph4.x86_64.rpm | size : 12M , sha256 : 
d26ab9fb03cee45695d2d21bfef9d8b701d78471652d191a06af8ccf852ea0f7 , build time : Fri, 01 Apr 2022 03:04:52 UTC
  
linux-rt-docs-5.10.103-3.ph4.x86_64.rpm | size : 7.8M , sha256 : 
e6c8213a5e9b437329c538cb40ec04cbe6176f5c123e69ec341a9d16471b9af1 , build time : Fri, 01 Apr 2022 03:04:52 UTC
  
linux-esx-5.10.103-3.ph4.x86_64.rpm | size : 12M , sha256 : 
c1049665fe671fe1bdfd1a56bed45356851deb8b68f19eaa12b1d7566cd2d6b6 , build time : Fri, 01 Apr 2022 04:51:51 UTC
  
linux-esx-devel-5.10.103-3.ph4.x86_64.rpm | size : 11M , sha256 : 
21ba096e86c480fd1eb66381dfc2bcefb7beab8444eaed3b54a45d884b099432 , build time : Fri, 01 Apr 2022 03:04:43 UTC
  
linux-esx-docs-5.10.103-3.ph4.x86_64.rpm | size : 7.8M , sha256 : 
f2c0633e5bc0f7f30ecf0b3b83bf944121cac3a757c861b763ca098fc5aff632 , build time : Fri, 01 Apr 2022 03:04:43 UTC
  
linux-esx-5.10.103-3.ph4.x86_64.rpm | size : 12M , sha256 : 
c1049665fe671fe1bdfd1a56bed45356851deb8b68f19eaa12b1d7566cd2d6b6 , build time : Fri, 01 Apr 2022 04:51:51 UTC
  
linux-esx-devel-5.10.103-3.ph4.x86_64.rpm | size : 11M , sha256 : 
21ba096e86c480fd1eb66381dfc2bcefb7beab8444eaed3b54a45d884b099432 , build time : Fri, 01 Apr 2022 03:04:43 UTC
  
linux-esx-docs-5.10.103-3.ph4.x86_64.rpm | size : 7.8M , sha256 : 
f2c0633e5bc0f7f30ecf0b3b83bf944121cac3a757c861b763ca098fc5aff632 , build time : Fri, 01 Apr 2022 03:04:43 UTC
  
bindutils-9.16.27-1.ph4.x86_64.rpm | size : 1.6M , sha256 : 
232cf90466e8fc99bbe092fc3ee675b339d922f1339171f90027d91a99215116 , build time : Fri, 01 Apr 2022 03:04:13 UTC
  
bindutils-9.16.27-1.ph4.x86_64.rpm | size : 1.6M , sha256 : 
232cf90466e8fc99bbe092fc3ee675b339d922f1339171f90027d91a99215116 , build time : Fri, 01 Apr 2022 03:04:13 UTC
  
bindutils-9.16.27-1.ph4.x86_64.rpm | size : 1.6M , sha256 : 
232cf90466e8fc99bbe092fc3ee675b339d922f1339171f90027d91a99215116 , build time : Fri, 01 Apr 2022 03:04:13 UTC
  
bindutils-9.16.27-1.ph4.x86_64.rpm | size : 1.6M , sha256 : 
232cf90466e8fc99bbe092fc3ee675b339d922f1339171f90027d91a99215116 , build time : Fri, 01 Apr 2022 03:04:13 UTC
  
linux-5.10.103-3.ph4.x86_64.rpm | size : 29M , sha256 : e984b16d60a0ebeaa5570315a37a1634da9377693ec9ddb28a690718364a719a
 , build time : Fri, 01 Apr 2022 04:49:15 UTC
  
linux-aws-5.10.103-3.ph4.x86_64.rpm | size : 23M , sha256 : 
ae1abc90c64db498b0279208a562c866563da29ed47e6a7e2f1d20d2f6dc25fb , build time : Fri, 01 Apr 2022 03:04:46 UTC
  
linux-aws-devel-5.10.103-3.ph4.x86_64.rpm | size : 12M , sha256 : 
e5cd06daa7dc9d4369c6a556b456b47e892b28092a4225f7168a2860bb362c75 , build time : Fri, 01 Apr 2022 03:04:46 UTC
  
linux-aws-docs-5.10.103-3.ph4.x86_64.rpm | size : 7.8M , sha256 : 
ba7572c2f0e027344f354c1a6afda9be9e1820b11510c738213628efd1154c93 , build time : Fri, 01 Apr 2022 03:04:46 UTC
  
linux-aws-drivers-gpu-5.10.103-3.ph4.x86_64.rpm | size : 2.2M , sha256 : 
c0277dd879c29b4d9be98733984a37007a321dbc1db6702ee7279fb54b98dde9 , build time : Fri, 01 Apr 2022 03:04:46 UTC
  
linux-aws-oprofile-5.10.103-3.ph4.x86_64.rpm | size : 40K , sha256 : 
f99036f646526caf4cf557a877fadfb2bbd60d9cc5093f5ca6d244dc23118a80 , build time : Fri, 01 Apr 2022 03:04:46 UTC
  
linux-aws-sound-5.10.103-3.ph4.x86_64.rpm | size : 256K , sha256 : 
e26af113db13edccccaa363083f149f8d9926106c6e8a2bade0bd4b4e4df4762 , build time : Fri, 01 Apr 2022 03:04:46 UTC
  
linux-devel-5.10.103-3.ph4.x86_64.rpm | size : 12M , sha256 : 
1a9148aab118351b7ca1a460a60d9c36fc6c594eaf0845aa824f812520950af9 , build time : Fri, 01 Apr 2022 03:04:46 UTC
  
linux-docs-5.10.103-3.ph4.x86_64.rpm | size : 7.9M , sha256 : 
3191f16ba6856f8ea86706745a0df98ac83913ce66d70c7425690124ab2f38bc , build time : Fri, 01 Apr 2022 03:04:46 UTC
  
linux-drivers-gpu-5.10.103-3.ph4.x86_64.rpm | size : 3.5M , sha256 : 
4d8cfded00582017632b00295881ae1d73cf72ce663c8a5538ced7e89a56762d , build time : Fri, 01 Apr 2022 03:04:46 UTC
  
linux-drivers-intel-sgx-5.10.103-3.ph4.x86_64.rpm | size : 56K , sha256 : 
e770d408260f267ef8bb01b4503513dd27b494ef9853abc683d5259b5d60df60 , build time : Fri, 01 Apr 2022 03:04:46 UTC
  
linux-drivers-sound-5.10.103-3.ph4.x86_64.rpm | size : 616K , sha256 : 
187f0cf42f4d11365d26f960def1bc7c1f260d408a3cdda078b5dbbe6845d263 , build time : Fri, 01 Apr 2022 03:04:46 UTC
  
linux-esx-5.10.103-3.ph4.x86_64.rpm | size : 12M , sha256 : 
c1049665fe671fe1bdfd1a56bed45356851deb8b68f19eaa12b1d7566cd2d6b6 , build time : Fri, 01 Apr 2022 04:51:51 UTC
  
linux-esx-devel-5.10.103-3.ph4.x86_64.rpm | size : 11M , sha256 : 
21ba096e86c480fd1eb66381dfc2bcefb7beab8444eaed3b54a45d884b099432 , build time : Fri, 01 Apr 2022 03:04:43 UTC
  
linux-esx-docs-5.10.103-3.ph4.x86_64.rpm | size : 7.8M , sha256 : 
f2c0633e5bc0f7f30ecf0b3b83bf944121cac3a757c861b763ca098fc5aff632 , build time : Fri, 01 Apr 2022 03:04:43 UTC
  
linux-oprofile-5.10.103-3.ph4.x86_64.rpm | size : 60K , sha256 : 
0e2c25c27a6152cf5a18cfb16dede86fef92fdc7863591d9ddaaeb96b6788bd3 , build time : Fri, 01 Apr 2022 03:04:46 UTC
  
linux-python3-perf-5.10.103-3.ph4.x86_64.rpm | size : 172K , sha256 : 
46206b47f99a96e2e16434a0258015324f6de15900112f35959a58c98d5f4cd0 , build time : Fri, 01 Apr 2022 03:04:46 UTC
  
linux-rt-5.10.103-3.ph4.x86_64.rpm | size : 28M , sha256 : 
09cc42bc89da4659e56708e0a3dfac732c63a24a0b6c0b07a0619b1936cb9a2f , build time : Fri, 01 Apr 2022 04:50:48 UTC
  
linux-rt-devel-5.10.103-3.ph4.x86_64.rpm | size : 12M , sha256 : 
d26ab9fb03cee45695d2d21bfef9d8b701d78471652d191a06af8ccf852ea0f7 , build time : Fri, 01 Apr 2022 03:04:52 UTC
  
linux-rt-docs-5.10.103-3.ph4.x86_64.rpm | size : 7.8M , sha256 : 
e6c8213a5e9b437329c538cb40ec04cbe6176f5c123e69ec341a9d16471b9af1 , build time : Fri, 01 Apr 2022 03:04:52 UTC
  
linux-secure-5.10.103-3.ph4.x86_64.rpm | size : 26M , sha256 : 
8cdb579215562f381cddfb53089e486a42980ed5e7ea9b8a5500a68d19d4f2f7 , build time : Fri, 01 Apr 2022 04:48:33 UTC
  
linux-secure-devel-5.10.103-3.ph4.x86_64.rpm | size : 12M , sha256 : 
fc14e69f3ea454bf7d07ea317c72e7aae36c05221badb922319ccacbf2968e33 , build time : Fri, 01 Apr 2022 03:04:41 UTC
  
linux-secure-docs-5.10.103-3.ph4.x86_64.rpm | size : 7.8M , sha256 : 
96f95886a55effd28981da0cec774f64f2bc4e62da52390cd672268cdbc5fd58 , build time : Fri, 01 Apr 2022 03:04:41 UTC
  
linux-tools-5.10.103-3.ph4.x86_64.rpm | size : 1.7M , sha256 : 
e2e59a8835d8cd5f349f117eb034458f84a3e8a94a7863b88287740f911b2b4e , build time : Fri, 01 Apr 2022 03:04:46 UTC
  
linux-5.10.103-3.ph4.x86_64.rpm | size : 29M , sha256 : e984b16d60a0ebeaa5570315a37a1634da9377693ec9ddb28a690718364a719a
 , build time : Fri, 01 Apr 2022 04:49:15 UTC
  
linux-aws-5.10.103-3.ph4.x86_64.rpm | size : 23M , sha256 : 
ae1abc90c64db498b0279208a562c866563da29ed47e6a7e2f1d20d2f6dc25fb , build time : Fri, 01 Apr 2022 03:04:46 UTC
  
linux-aws-devel-5.10.103-3.ph4.x86_64.rpm | size : 12M , sha256 : 
e5cd06daa7dc9d4369c6a556b456b47e892b28092a4225f7168a2860bb362c75 , build time : Fri, 01 Apr 2022 03:04:46 UTC
  
linux-aws-docs-5.10.103-3.ph4.x86_64.rpm | size : 7.8M , sha256 : 
ba7572c2f0e027344f354c1a6afda9be9e1820b11510c738213628efd1154c93 , build time : Fri, 01 Apr 2022 03:04:46 UTC
  
linux-aws-drivers-gpu-5.10.103-3.ph4.x86_64.rpm | size : 2.2M , sha256 : 
c0277dd879c29b4d9be98733984a37007a321dbc1db6702ee7279fb54b98dde9 , build time : Fri, 01 Apr 2022 03:04:46 UTC
  
linux-aws-oprofile-5.10.103-3.ph4.x86_64.rpm | size : 40K , sha256 : 
f99036f646526caf4cf557a877fadfb2bbd60d9cc5093f5ca6d244dc23118a80 , build time : Fri, 01 Apr 2022 03:04:46 UTC
  
linux-aws-sound-5.10.103-3.ph4.x86_64.rpm | size : 256K , sha256 : 
e26af113db13edccccaa363083f149f8d9926106c6e8a2bade0bd4b4e4df4762 , build time : Fri, 01 Apr 2022 03:04:46 UTC
  
linux-devel-5.10.103-3.ph4.x86_64.rpm | size : 12M , sha256 : 
1a9148aab118351b7ca1a460a60d9c36fc6c594eaf0845aa824f812520950af9 , build time : Fri, 01 Apr 2022 03:04:46 UTC
  
linux-docs-5.10.103-3.ph4.x86_64.rpm | size : 7.9M , sha256 : 
3191f16ba6856f8ea86706745a0df98ac83913ce66d70c7425690124ab2f38bc , build time : Fri, 01 Apr 2022 03:04:46 UTC
  
linux-drivers-gpu-5.10.103-3.ph4.x86_64.rpm | size : 3.5M , sha256 : 
4d8cfded00582017632b00295881ae1d73cf72ce663c8a5538ced7e89a56762d , build time : Fri, 01 Apr 2022 03:04:46 UTC
  
linux-drivers-intel-sgx-5.10.103-3.ph4.x86_64.rpm | size : 56K , sha256 : 
e770d408260f267ef8bb01b4503513dd27b494ef9853abc683d5259b5d60df60 , build time : Fri, 01 Apr 2022 03:04:46 UTC
  
linux-drivers-sound-5.10.103-3.ph4.x86_64.rpm | size : 616K , sha256 : 
187f0cf42f4d11365d26f960def1bc7c1f260d408a3cdda078b5dbbe6845d263 , build time : Fri, 01 Apr 2022 03:04:46 UTC
  
linux-esx-5.10.103-3.ph4.x86_64.rpm | size : 12M , sha256 : 
c1049665fe671fe1bdfd1a56bed45356851deb8b68f19eaa12b1d7566cd2d6b6 , build time : Fri, 01 Apr 2022 04:51:51 UTC
  
linux-esx-devel-5.10.103-3.ph4.x86_64.rpm | size : 11M , sha256 : 
21ba096e86c480fd1eb66381dfc2bcefb7beab8444eaed3b54a45d884b099432 , build time : Fri, 01 Apr 2022 03:04:43 UTC
  
linux-esx-docs-5.10.103-3.ph4.x86_64.rpm | size : 7.8M , sha256 : 
f2c0633e5bc0f7f30ecf0b3b83bf944121cac3a757c861b763ca098fc5aff632 , build time : Fri, 01 Apr 2022 03:04:43 UTC
  
linux-oprofile-5.10.103-3.ph4.x86_64.rpm | size : 60K , sha256 : 
0e2c25c27a6152cf5a18cfb16dede86fef92fdc7863591d9ddaaeb96b6788bd3 , build time : Fri, 01 Apr 2022 03:04:46 UTC
  
linux-python3-perf-5.10.103-3.ph4.x86_64.rpm | size : 172K , sha256 : 
46206b47f99a96e2e16434a0258015324f6de15900112f35959a58c98d5f4cd0 , build time : Fri, 01 Apr 2022 03:04:46 UTC
  
linux-rt-5.10.103-3.ph4.x86_64.rpm | size : 28M , sha256 : 
09cc42bc89da4659e56708e0a3dfac732c63a24a0b6c0b07a0619b1936cb9a2f , build time : Fri, 01 Apr 2022 04:50:48 UTC
  
linux-rt-devel-5.10.103-3.ph4.x86_64.rpm | size : 12M , sha256 : 
d26ab9fb03cee45695d2d21bfef9d8b701d78471652d191a06af8ccf852ea0f7 , build time : Fri, 01 Apr 2022 03:04:52 UTC
  
linux-rt-docs-5.10.103-3.ph4.x86_64.rpm | size : 7.8M , sha256 : 
e6c8213a5e9b437329c538cb40ec04cbe6176f5c123e69ec341a9d16471b9af1 , build time : Fri, 01 Apr 2022 03:04:52 UTC
  
linux-secure-5.10.103-3.ph4.x86_64.rpm | size : 26M , sha256 : 
8cdb579215562f381cddfb53089e486a42980ed5e7ea9b8a5500a68d19d4f2f7 , build time : Fri, 01 Apr 2022 04:48:33 UTC
  
linux-secure-devel-5.10.103-3.ph4.x86_64.rpm | size : 12M , sha256 : 
fc14e69f3ea454bf7d07ea317c72e7aae36c05221badb922319ccacbf2968e33 , build time : Fri, 01 Apr 2022 03:04:41 UTC
  
linux-secure-docs-5.10.103-3.ph4.x86_64.rpm | size : 7.8M , sha256 : 
96f95886a55effd28981da0cec774f64f2bc4e62da52390cd672268cdbc5fd58 , build time : Fri, 01 Apr 2022 03:04:41 UTC
  
linux-tools-5.10.103-3.ph4.x86_64.rpm | size : 1.7M , sha256 : 
e2e59a8835d8cd5f349f117eb034458f84a3e8a94a7863b88287740f911b2b4e , build time : Fri, 01 Apr 2022 03:04:46 UTC
  
vim-8.2.4564-1.ph4.x86_64.rpm | size : 1.6M , sha256 : fa1ec689b735e0c0f1d2ce69aa494e409341c1ea24508c9300024b7c1b2488ad 
, build time : Fri, 01 Apr 2022 03:04:09 UTC
  
vim-extra-8.2.4564-1.ph4.x86_64.rpm | size : 7.1M , sha256 : 
67562fcbac1b1a2b9a6d2ad967e12be0aa0236ad7dcc847f6b085c3fd113a6b5 , build time : Fri, 01 Apr 2022 03:04:09 UTC
  
vim-8.2.4564-1.ph4.x86_64.rpm | size : 1.6M , sha256 : fa1ec689b735e0c0f1d2ce69aa494e409341c1ea24508c9300024b7c1b2488ad 
, build time : Fri, 01 Apr 2022 03:04:09 UTC
  
vim-extra-8.2.4564-1.ph4.x86_64.rpm | size : 7.1M , sha256 : 
67562fcbac1b1a2b9a6d2ad967e12be0aa0236ad7dcc847f6b085c3fd113a6b5 , build time : Fri, 01 Apr 2022 03:04:09 UTC
  
vim-8.2.4564-1.ph4.x86_64.rpm | size : 1.6M , sha256 : fa1ec689b735e0c0f1d2ce69aa494e409341c1ea24508c9300024b7c1b2488ad 
, build time : Fri, 01 Apr 2022 03:04:09 UTC
  
vim-extra-8.2.4564-1.ph4.x86_64.rpm | size : 7.1M , sha256 : 
67562fcbac1b1a2b9a6d2ad967e12be0aa0236ad7dcc847f6b085c3fd113a6b5 , build time : Fri, 01 Apr 2022 03:04:09 UTC
  
vim-8.2.4564-1.ph4.x86_64.rpm | size : 1.6M , sha256 : fa1ec689b735e0c0f1d2ce69aa494e409341c1ea24508c9300024b7c1b2488ad 
, build time : Fri, 01 Apr 2022 03:04:09 UTC
  
vim-extra-8.2.4564-1.ph4.x86_64.rpm | size : 7.1M , sha256 : 
67562fcbac1b1a2b9a6d2ad967e12be0aa0236ad7dcc847f6b085c3fd113a6b5 , build time : Fri, 01 Apr 2022 03:04:09 UTC
  
vim-8.2.4564-1.ph4.x86_64.rpm | size : 1.6M , sha256 : fa1ec689b735e0c0f1d2ce69aa494e409341c1ea24508c9300024b7c1b2488ad 
, build time : Fri, 01 Apr 2022 03:04:09 UTC
  
vim-extra-8.2.4564-1.ph4.x86_64.rpm | size : 7.1M , sha256 : 
67562fcbac1b1a2b9a6d2ad967e12be0aa0236ad7dcc847f6b085c3fd113a6b5 , build time : Fri, 01 Apr 2022 03:04:09 UTC
  
vim-8.2.4564-1.ph4.x86_64.rpm | size : 1.6M , sha256 : fa1ec689b735e0c0f1d2ce69aa494e409341c1ea24508c9300024b7c1b2488ad 
, build time : Fri, 01 Apr 2022 03:04:09 UTC
  
vim-extra-8.2.4564-1.ph4.x86_64.rpm | size : 7.1M , sha256 : 
67562fcbac1b1a2b9a6d2ad967e12be0aa0236ad7dcc847f6b085c3fd113a6b5 , build time : Fri, 01 Apr 2022 03:04:09 UTC
  
vim-8.2.4564-1.ph4.x86_64.rpm | size : 1.6M , sha256 : fa1ec689b735e0c0f1d2ce69aa494e409341c1ea24508c9300024b7c1b2488ad 
, build time : Fri, 01 Apr 2022 03:04:09 UTC
  
vim-extra-8.2.4564-1.ph4.x86_64.rpm | size : 7.1M , sha256 : 
67562fcbac1b1a2b9a6d2ad967e12be0aa0236ad7dcc847f6b085c3fd113a6b5 , build time : Fri, 01 Apr 2022 03:04:09 UTC
  
vim-8.2.4564-1.ph4.x86_64.rpm | size : 1.6M , sha256 : fa1ec689b735e0c0f1d2ce69aa494e409341c1ea24508c9300024b7c1b2488ad 
, build time : Fri, 01 Apr 2022 03:04:09 UTC
  
vim-extra-8.2.4564-1.ph4.x86_64.rpm | size : 7.1M , sha256 : 
67562fcbac1b1a2b9a6d2ad967e12be0aa0236ad7dcc847f6b085c3fd113a6b5 , build time : Fri, 01 Apr 2022 03:04:09 UTC
  
linux-secure-5.10.103-3.ph4.x86_64.rpm | size : 26M , sha256 : 
8cdb579215562f381cddfb53089e486a42980ed5e7ea9b8a5500a68d19d4f2f7 , build time : Fri, 01 Apr 2022 04:48:33 UTC
  
linux-secure-devel-5.10.103-3.ph4.x86_64.rpm | size : 12M , sha256 : 
fc14e69f3ea454bf7d07ea317c72e7aae36c05221badb922319ccacbf2968e33 , build time : Fri, 01 Apr 2022 03:04:41 UTC
  
linux-secure-docs-5.10.103-3.ph4.x86_64.rpm | size : 7.8M , sha256 : 
96f95886a55effd28981da0cec774f64f2bc4e62da52390cd672268cdbc5fd58 , build time : Fri, 01 Apr 2022 03:04:41 UTC
  
linux-secure-5.10.103-3.ph4.x86_64.rpm | size : 26M , sha256 : 
8cdb579215562f381cddfb53089e486a42980ed5e7ea9b8a5500a68d19d4f2f7 , build time : Fri, 01 Apr 2022 04:48:33 UTC
  
linux-secure-devel-5.10.103-3.ph4.x86_64.rpm | size : 12M , sha256 : 
fc14e69f3ea454bf7d07ea317c72e7aae36c05221badb922319ccacbf2968e33 , build time : Fri, 01 Apr 2022 03:04:41 UTC
  
linux-secure-docs-5.10.103-3.ph4.x86_64.rpm | size : 7.8M , sha256 : 
96f95886a55effd28981da0cec774f64f2bc4e62da52390cd672268cdbc5fd58 , build time : Fri, 01 Apr 2022 03:04:41 UTC
  
lua-5.4.4-1.ph4.x86_64.rpm | size : 200K , sha256 : 37064dc85140145dfe88a917b647eee137c5d1d93b7c9fd46647c8bcff054c83 , 
build time : Fri, 01 Apr 2022 02:53:13 UTC
  
lua-devel-5.4.4-1.ph4.x86_64.rpm | size : 24K , sha256 : 
ad05abfa41d935189e30b918845ed0411ec40fb123cae4023dbeb6a30087b748 , build time : Fri, 01 Apr 2022 02:53:13 UTC
  
lua-5.4.4-1.ph4.x86_64.rpm | size : 200K , sha256 : 37064dc85140145dfe88a917b647eee137c5d1d93b7c9fd46647c8bcff054c83 , 
build time : Fri, 01 Apr 2022 02:53:13 UTC
  
lua-devel-5.4.4-1.ph4.x86_64.rpm | size : 24K , sha256 : 
ad05abfa41d935189e30b918845ed0411ec40fb123cae4023dbeb6a30087b748 , build time : Fri, 01 Apr 2022 02:53:13 UTC
