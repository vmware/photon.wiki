



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2022-3.0-0504
  
Type            : Security
  
Severity        : ['Important', 'Moderate', 'Low']
  
Issue date      : 2022-12-17
  
Affected Release: 3.0

## Details
  
Updates of ['nodejs', 'linux-rt', 'linux-esx', 'linux', 'linux-secure', 'linux-aws'] packages of Photon OS have been 
released.
## Affected Packages

### Important
  
nodejs - ['[CVE-2022-43548](https://nvd.nist.gov/vuln/detail/CVE-2022-43548)']
  
linux-rt - ['[CVE-2022-4378](https://nvd.nist.gov/vuln/detail/CVE-2022-4378)', 
'[CVE-2022-3564](https://nvd.nist.gov/vuln/detail/CVE-2022-3564)', 
'[CVE-2022-42896](https://nvd.nist.gov/vuln/detail/CVE-2022-42896)']
  
linux-esx - ['[CVE-2022-4378](https://nvd.nist.gov/vuln/detail/CVE-2022-4378)', 
'[CVE-2022-42896](https://nvd.nist.gov/vuln/detail/CVE-2022-42896)']
  
linux - ['[CVE-2022-4378](https://nvd.nist.gov/vuln/detail/CVE-2022-4378)', 
'[CVE-2022-3564](https://nvd.nist.gov/vuln/detail/CVE-2022-3564)', 
'[CVE-2022-42896](https://nvd.nist.gov/vuln/detail/CVE-2022-42896)']
  
linux-secure - ['[CVE-2022-4378](https://nvd.nist.gov/vuln/detail/CVE-2022-4378)', 
'[CVE-2022-42896](https://nvd.nist.gov/vuln/detail/CVE-2022-42896)']
  
linux-aws - ['[CVE-2022-4378](https://nvd.nist.gov/vuln/detail/CVE-2022-4378)', 
'[CVE-2022-42896](https://nvd.nist.gov/vuln/detail/CVE-2022-42896)']

### Moderate
  
linux-rt - ['[CVE-2022-42895](https://nvd.nist.gov/vuln/detail/CVE-2022-42895)']
  
linux-esx - ['[CVE-2022-42895](https://nvd.nist.gov/vuln/detail/CVE-2022-42895)']
  
linux - ['[CVE-2022-42895](https://nvd.nist.gov/vuln/detail/CVE-2022-42895)']
  
linux-secure - ['[CVE-2022-42895](https://nvd.nist.gov/vuln/detail/CVE-2022-42895)']
  
linux-aws - ['[CVE-2022-42895](https://nvd.nist.gov/vuln/detail/CVE-2022-42895)']

### Low
  
linux - ['[CVE-2022-3521](https://nvd.nist.gov/vuln/detail/CVE-2022-3521)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-rt', 'linux-esx', 'linux', 'linux-secure', 'linux-aws'] after updating, a reboot is required 
for taking effect.
## Updated Packages Information
  
nodejs-16.18.1-1.ph3.x86_64.rpm | size : 32M , sha256 : 5992487914674486d80cf55e682a9a8c0bf201edfa31b9567c855edd158d911e
 , build time : Sat, 17 Dec 2022 03:35:55 UTC
  
nodejs-devel-16.18.1-1.ph3.x86_64.rpm | size : 648K , sha256 : 
32aab117b0cda03676f3ef18d0c338f87395d902197c497c81f06ac7379f5bf1 , build time : Sat, 17 Dec 2022 03:35:55 UTC
  
linux-rt-4.19.268-1.ph3.x86_64.rpm | size : 21M , sha256 : 
40d52a9b7dd49104fc3dac4192c6e79eee7ad10751257cd033fc66422a724e1e , build time : Sat, 17 Dec 2022 05:12:41 UTC
  
linux-rt-devel-4.19.268-1.ph3.x86_64.rpm | size : 13M , sha256 : 
e24cae5b0dbbdcf72aecc1174e02840a45492a8b5e08fdb16305689664b40694 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
07180fe85c905a8a15aafbfcf8ecb6868c9902b3bc70997a6b33ecc6ae93f4ea , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
622b00073e71c6217a46edcbb4d205bfa594d2c64d85a7c9f60ab3d1d2ea886a , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
c75f5e0dc03dd569fdba2a3ca775744151419cca0f8535892458e98e26b8fae8 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.268-1.ph3.x86_64.rpm | size : 76K , sha256 : 
62cdd55fe0734d9e60a163f81f52cd27d1a383b27e03395c91f294febd8351eb , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
d3f9e7691296a67f0f2d9ff5e115d8be48c4c63fe7c6fe6577881a96cad2a19f , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
8f2c5af319e538407794e8cc70ce65cc405150d71854eb31ef131641227f13a0 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.268-1.ph3.x86_64.rpm | size : 340K , sha256 : 
e4a9dd0e99df8c44eab84370d4c1ece4e66484468bca0bc4102e09e0ff1931c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.268-1.ph3.x86_64.rpm | size : 368K , sha256 : 
2000116445626237f1822fac6e4d41c6a8884a68868f2d58cb44306a223d32c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.268-1.ph3.x86_64.rpm | size : 376K , sha256 : 
ceffbb5d4f37566dc959a5299e27b317fe8e2bf608daa5462f3d769db11b7505 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-4.19.268-1.ph3.x86_64.rpm | size : 21M , sha256 : 
40d52a9b7dd49104fc3dac4192c6e79eee7ad10751257cd033fc66422a724e1e , build time : Sat, 17 Dec 2022 05:12:41 UTC
  
linux-rt-devel-4.19.268-1.ph3.x86_64.rpm | size : 13M , sha256 : 
e24cae5b0dbbdcf72aecc1174e02840a45492a8b5e08fdb16305689664b40694 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
07180fe85c905a8a15aafbfcf8ecb6868c9902b3bc70997a6b33ecc6ae93f4ea , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
622b00073e71c6217a46edcbb4d205bfa594d2c64d85a7c9f60ab3d1d2ea886a , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
c75f5e0dc03dd569fdba2a3ca775744151419cca0f8535892458e98e26b8fae8 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.268-1.ph3.x86_64.rpm | size : 76K , sha256 : 
62cdd55fe0734d9e60a163f81f52cd27d1a383b27e03395c91f294febd8351eb , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
d3f9e7691296a67f0f2d9ff5e115d8be48c4c63fe7c6fe6577881a96cad2a19f , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
8f2c5af319e538407794e8cc70ce65cc405150d71854eb31ef131641227f13a0 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.268-1.ph3.x86_64.rpm | size : 340K , sha256 : 
e4a9dd0e99df8c44eab84370d4c1ece4e66484468bca0bc4102e09e0ff1931c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.268-1.ph3.x86_64.rpm | size : 368K , sha256 : 
2000116445626237f1822fac6e4d41c6a8884a68868f2d58cb44306a223d32c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.268-1.ph3.x86_64.rpm | size : 376K , sha256 : 
ceffbb5d4f37566dc959a5299e27b317fe8e2bf608daa5462f3d769db11b7505 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-4.19.268-1.ph3.x86_64.rpm | size : 21M , sha256 : 
40d52a9b7dd49104fc3dac4192c6e79eee7ad10751257cd033fc66422a724e1e , build time : Sat, 17 Dec 2022 05:12:41 UTC
  
linux-rt-devel-4.19.268-1.ph3.x86_64.rpm | size : 13M , sha256 : 
e24cae5b0dbbdcf72aecc1174e02840a45492a8b5e08fdb16305689664b40694 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
07180fe85c905a8a15aafbfcf8ecb6868c9902b3bc70997a6b33ecc6ae93f4ea , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
622b00073e71c6217a46edcbb4d205bfa594d2c64d85a7c9f60ab3d1d2ea886a , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
c75f5e0dc03dd569fdba2a3ca775744151419cca0f8535892458e98e26b8fae8 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.268-1.ph3.x86_64.rpm | size : 76K , sha256 : 
62cdd55fe0734d9e60a163f81f52cd27d1a383b27e03395c91f294febd8351eb , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
d3f9e7691296a67f0f2d9ff5e115d8be48c4c63fe7c6fe6577881a96cad2a19f , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
8f2c5af319e538407794e8cc70ce65cc405150d71854eb31ef131641227f13a0 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.268-1.ph3.x86_64.rpm | size : 340K , sha256 : 
e4a9dd0e99df8c44eab84370d4c1ece4e66484468bca0bc4102e09e0ff1931c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.268-1.ph3.x86_64.rpm | size : 368K , sha256 : 
2000116445626237f1822fac6e4d41c6a8884a68868f2d58cb44306a223d32c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.268-1.ph3.x86_64.rpm | size : 376K , sha256 : 
ceffbb5d4f37566dc959a5299e27b317fe8e2bf608daa5462f3d769db11b7505 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-4.19.268-1.ph3.x86_64.rpm | size : 21M , sha256 : 
40d52a9b7dd49104fc3dac4192c6e79eee7ad10751257cd033fc66422a724e1e , build time : Sat, 17 Dec 2022 05:12:41 UTC
  
linux-rt-devel-4.19.268-1.ph3.x86_64.rpm | size : 13M , sha256 : 
e24cae5b0dbbdcf72aecc1174e02840a45492a8b5e08fdb16305689664b40694 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
07180fe85c905a8a15aafbfcf8ecb6868c9902b3bc70997a6b33ecc6ae93f4ea , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
622b00073e71c6217a46edcbb4d205bfa594d2c64d85a7c9f60ab3d1d2ea886a , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
c75f5e0dc03dd569fdba2a3ca775744151419cca0f8535892458e98e26b8fae8 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.268-1.ph3.x86_64.rpm | size : 76K , sha256 : 
62cdd55fe0734d9e60a163f81f52cd27d1a383b27e03395c91f294febd8351eb , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
d3f9e7691296a67f0f2d9ff5e115d8be48c4c63fe7c6fe6577881a96cad2a19f , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
8f2c5af319e538407794e8cc70ce65cc405150d71854eb31ef131641227f13a0 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.268-1.ph3.x86_64.rpm | size : 340K , sha256 : 
e4a9dd0e99df8c44eab84370d4c1ece4e66484468bca0bc4102e09e0ff1931c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.268-1.ph3.x86_64.rpm | size : 368K , sha256 : 
2000116445626237f1822fac6e4d41c6a8884a68868f2d58cb44306a223d32c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.268-1.ph3.x86_64.rpm | size : 376K , sha256 : 
ceffbb5d4f37566dc959a5299e27b317fe8e2bf608daa5462f3d769db11b7505 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-4.19.268-1.ph3.x86_64.rpm | size : 21M , sha256 : 
40d52a9b7dd49104fc3dac4192c6e79eee7ad10751257cd033fc66422a724e1e , build time : Sat, 17 Dec 2022 05:12:41 UTC
  
linux-rt-devel-4.19.268-1.ph3.x86_64.rpm | size : 13M , sha256 : 
e24cae5b0dbbdcf72aecc1174e02840a45492a8b5e08fdb16305689664b40694 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
07180fe85c905a8a15aafbfcf8ecb6868c9902b3bc70997a6b33ecc6ae93f4ea , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
622b00073e71c6217a46edcbb4d205bfa594d2c64d85a7c9f60ab3d1d2ea886a , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
c75f5e0dc03dd569fdba2a3ca775744151419cca0f8535892458e98e26b8fae8 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.268-1.ph3.x86_64.rpm | size : 76K , sha256 : 
62cdd55fe0734d9e60a163f81f52cd27d1a383b27e03395c91f294febd8351eb , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
d3f9e7691296a67f0f2d9ff5e115d8be48c4c63fe7c6fe6577881a96cad2a19f , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
8f2c5af319e538407794e8cc70ce65cc405150d71854eb31ef131641227f13a0 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.268-1.ph3.x86_64.rpm | size : 340K , sha256 : 
e4a9dd0e99df8c44eab84370d4c1ece4e66484468bca0bc4102e09e0ff1931c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.268-1.ph3.x86_64.rpm | size : 368K , sha256 : 
2000116445626237f1822fac6e4d41c6a8884a68868f2d58cb44306a223d32c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.268-1.ph3.x86_64.rpm | size : 376K , sha256 : 
ceffbb5d4f37566dc959a5299e27b317fe8e2bf608daa5462f3d769db11b7505 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-4.19.268-1.ph3.x86_64.rpm | size : 21M , sha256 : 
40d52a9b7dd49104fc3dac4192c6e79eee7ad10751257cd033fc66422a724e1e , build time : Sat, 17 Dec 2022 05:12:41 UTC
  
linux-rt-devel-4.19.268-1.ph3.x86_64.rpm | size : 13M , sha256 : 
e24cae5b0dbbdcf72aecc1174e02840a45492a8b5e08fdb16305689664b40694 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
07180fe85c905a8a15aafbfcf8ecb6868c9902b3bc70997a6b33ecc6ae93f4ea , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
622b00073e71c6217a46edcbb4d205bfa594d2c64d85a7c9f60ab3d1d2ea886a , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
c75f5e0dc03dd569fdba2a3ca775744151419cca0f8535892458e98e26b8fae8 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.268-1.ph3.x86_64.rpm | size : 76K , sha256 : 
62cdd55fe0734d9e60a163f81f52cd27d1a383b27e03395c91f294febd8351eb , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
d3f9e7691296a67f0f2d9ff5e115d8be48c4c63fe7c6fe6577881a96cad2a19f , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
8f2c5af319e538407794e8cc70ce65cc405150d71854eb31ef131641227f13a0 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.268-1.ph3.x86_64.rpm | size : 340K , sha256 : 
e4a9dd0e99df8c44eab84370d4c1ece4e66484468bca0bc4102e09e0ff1931c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.268-1.ph3.x86_64.rpm | size : 368K , sha256 : 
2000116445626237f1822fac6e4d41c6a8884a68868f2d58cb44306a223d32c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.268-1.ph3.x86_64.rpm | size : 376K , sha256 : 
ceffbb5d4f37566dc959a5299e27b317fe8e2bf608daa5462f3d769db11b7505 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-4.19.268-1.ph3.x86_64.rpm | size : 21M , sha256 : 
40d52a9b7dd49104fc3dac4192c6e79eee7ad10751257cd033fc66422a724e1e , build time : Sat, 17 Dec 2022 05:12:41 UTC
  
linux-rt-devel-4.19.268-1.ph3.x86_64.rpm | size : 13M , sha256 : 
e24cae5b0dbbdcf72aecc1174e02840a45492a8b5e08fdb16305689664b40694 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
07180fe85c905a8a15aafbfcf8ecb6868c9902b3bc70997a6b33ecc6ae93f4ea , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
622b00073e71c6217a46edcbb4d205bfa594d2c64d85a7c9f60ab3d1d2ea886a , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
c75f5e0dc03dd569fdba2a3ca775744151419cca0f8535892458e98e26b8fae8 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.268-1.ph3.x86_64.rpm | size : 76K , sha256 : 
62cdd55fe0734d9e60a163f81f52cd27d1a383b27e03395c91f294febd8351eb , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
d3f9e7691296a67f0f2d9ff5e115d8be48c4c63fe7c6fe6577881a96cad2a19f , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
8f2c5af319e538407794e8cc70ce65cc405150d71854eb31ef131641227f13a0 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.268-1.ph3.x86_64.rpm | size : 340K , sha256 : 
e4a9dd0e99df8c44eab84370d4c1ece4e66484468bca0bc4102e09e0ff1931c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.268-1.ph3.x86_64.rpm | size : 368K , sha256 : 
2000116445626237f1822fac6e4d41c6a8884a68868f2d58cb44306a223d32c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.268-1.ph3.x86_64.rpm | size : 376K , sha256 : 
ceffbb5d4f37566dc959a5299e27b317fe8e2bf608daa5462f3d769db11b7505 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-4.19.268-1.ph3.x86_64.rpm | size : 21M , sha256 : 
40d52a9b7dd49104fc3dac4192c6e79eee7ad10751257cd033fc66422a724e1e , build time : Sat, 17 Dec 2022 05:12:41 UTC
  
linux-rt-devel-4.19.268-1.ph3.x86_64.rpm | size : 13M , sha256 : 
e24cae5b0dbbdcf72aecc1174e02840a45492a8b5e08fdb16305689664b40694 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
07180fe85c905a8a15aafbfcf8ecb6868c9902b3bc70997a6b33ecc6ae93f4ea , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
622b00073e71c6217a46edcbb4d205bfa594d2c64d85a7c9f60ab3d1d2ea886a , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
c75f5e0dc03dd569fdba2a3ca775744151419cca0f8535892458e98e26b8fae8 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.268-1.ph3.x86_64.rpm | size : 76K , sha256 : 
62cdd55fe0734d9e60a163f81f52cd27d1a383b27e03395c91f294febd8351eb , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
d3f9e7691296a67f0f2d9ff5e115d8be48c4c63fe7c6fe6577881a96cad2a19f , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
8f2c5af319e538407794e8cc70ce65cc405150d71854eb31ef131641227f13a0 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.268-1.ph3.x86_64.rpm | size : 340K , sha256 : 
e4a9dd0e99df8c44eab84370d4c1ece4e66484468bca0bc4102e09e0ff1931c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.268-1.ph3.x86_64.rpm | size : 368K , sha256 : 
2000116445626237f1822fac6e4d41c6a8884a68868f2d58cb44306a223d32c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.268-1.ph3.x86_64.rpm | size : 376K , sha256 : 
ceffbb5d4f37566dc959a5299e27b317fe8e2bf608daa5462f3d769db11b7505 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-esx-4.19.268-2.ph3.x86_64.rpm | size : 11M , sha256 : 
d5db19c5d61e7fc4056e1b37e965559d2d31b506b36cd1b4512b79957379bc37 , build time : Sat, 17 Dec 2022 05:16:35 UTC
  
linux-esx-devel-4.19.268-2.ph3.x86_64.rpm | size : 13M , sha256 : 
82abc9616f2b3249546f1dbce09b8f27ad15a65c7d388c63d6ff17132e4bcd94 , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-docs-4.19.268-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
a88ad86c9188723aa13f55979855cd7e31fdcd9262cabc0f3370557713cbb94e , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-hmacgen-4.19.268-2.ph3.x86_64.rpm | size : 48K , sha256 : 
3824284d17a5f16adbf6dd9cb65992ffeedaf4041d6f9c818adf3bfb65caa0f4 , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-4.19.268-2.ph3.x86_64.rpm | size : 11M , sha256 : 
d5db19c5d61e7fc4056e1b37e965559d2d31b506b36cd1b4512b79957379bc37 , build time : Sat, 17 Dec 2022 05:16:35 UTC
  
linux-esx-devel-4.19.268-2.ph3.x86_64.rpm | size : 13M , sha256 : 
82abc9616f2b3249546f1dbce09b8f27ad15a65c7d388c63d6ff17132e4bcd94 , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-docs-4.19.268-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
a88ad86c9188723aa13f55979855cd7e31fdcd9262cabc0f3370557713cbb94e , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-hmacgen-4.19.268-2.ph3.x86_64.rpm | size : 48K , sha256 : 
3824284d17a5f16adbf6dd9cb65992ffeedaf4041d6f9c818adf3bfb65caa0f4 , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-4.19.268-2.ph3.x86_64.rpm | size : 11M , sha256 : 
d5db19c5d61e7fc4056e1b37e965559d2d31b506b36cd1b4512b79957379bc37 , build time : Sat, 17 Dec 2022 05:16:35 UTC
  
linux-esx-devel-4.19.268-2.ph3.x86_64.rpm | size : 13M , sha256 : 
82abc9616f2b3249546f1dbce09b8f27ad15a65c7d388c63d6ff17132e4bcd94 , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-docs-4.19.268-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
a88ad86c9188723aa13f55979855cd7e31fdcd9262cabc0f3370557713cbb94e , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-hmacgen-4.19.268-2.ph3.x86_64.rpm | size : 48K , sha256 : 
3824284d17a5f16adbf6dd9cb65992ffeedaf4041d6f9c818adf3bfb65caa0f4 , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-4.19.268-2.ph3.x86_64.rpm | size : 11M , sha256 : 
d5db19c5d61e7fc4056e1b37e965559d2d31b506b36cd1b4512b79957379bc37 , build time : Sat, 17 Dec 2022 05:16:35 UTC
  
linux-esx-devel-4.19.268-2.ph3.x86_64.rpm | size : 13M , sha256 : 
82abc9616f2b3249546f1dbce09b8f27ad15a65c7d388c63d6ff17132e4bcd94 , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-docs-4.19.268-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
a88ad86c9188723aa13f55979855cd7e31fdcd9262cabc0f3370557713cbb94e , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-hmacgen-4.19.268-2.ph3.x86_64.rpm | size : 48K , sha256 : 
3824284d17a5f16adbf6dd9cb65992ffeedaf4041d6f9c818adf3bfb65caa0f4 , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-4.19.268-2.ph3.x86_64.rpm | size : 11M , sha256 : 
d5db19c5d61e7fc4056e1b37e965559d2d31b506b36cd1b4512b79957379bc37 , build time : Sat, 17 Dec 2022 05:16:35 UTC
  
linux-esx-devel-4.19.268-2.ph3.x86_64.rpm | size : 13M , sha256 : 
82abc9616f2b3249546f1dbce09b8f27ad15a65c7d388c63d6ff17132e4bcd94 , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-docs-4.19.268-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
a88ad86c9188723aa13f55979855cd7e31fdcd9262cabc0f3370557713cbb94e , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-hmacgen-4.19.268-2.ph3.x86_64.rpm | size : 48K , sha256 : 
3824284d17a5f16adbf6dd9cb65992ffeedaf4041d6f9c818adf3bfb65caa0f4 , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-4.19.268-2.ph3.x86_64.rpm | size : 11M , sha256 : 
d5db19c5d61e7fc4056e1b37e965559d2d31b506b36cd1b4512b79957379bc37 , build time : Sat, 17 Dec 2022 05:16:35 UTC
  
linux-esx-devel-4.19.268-2.ph3.x86_64.rpm | size : 13M , sha256 : 
82abc9616f2b3249546f1dbce09b8f27ad15a65c7d388c63d6ff17132e4bcd94 , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-docs-4.19.268-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
a88ad86c9188723aa13f55979855cd7e31fdcd9262cabc0f3370557713cbb94e , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-hmacgen-4.19.268-2.ph3.x86_64.rpm | size : 48K , sha256 : 
3824284d17a5f16adbf6dd9cb65992ffeedaf4041d6f9c818adf3bfb65caa0f4 , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-4.19.268-2.ph3.x86_64.rpm | size : 23M , sha256 : f2e581cdabfd252d6465d9f6bb25579a51712b03821c2e6605bab05f97f04b2a
 , build time : Sat, 17 Dec 2022 05:12:39 UTC
  
linux-api-headers-4.19.268-1.ph3.noarch.rpm | size : 1.4M , sha256 : 
b85f0c906783a4ade9af15e29595893898e30890ee26f4f20ba836d492675929 , build time : Sat, 17 Dec 2022 02:24:18 UTC
  
linux-aws-4.19.268-1.ph3.x86_64.rpm | size : 17M , sha256 : 
012dfcacd8cb9bb506a159a84dd80f063bb03f766b99e66f40e0173952a54063 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-devel-4.19.268-1.ph3.x86_64.rpm | size : 17M , sha256 : 
868cfc37aed421e7b80b156761d59c15b3a1ea9b90bd4cf3b1ea383fdc33bd3a , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
9f9a76fa7979d98a8f37a58a908fd76180d6694801716372f69f3a623193eb97 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-drivers-gpu-4.19.268-1.ph3.x86_64.rpm | size : 1.6M , sha256 : 
b71f3e3fa93cf4cf9235ef92a4546df3eb23d5c64626c9f084e50e077abbc683 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-hmacgen-4.19.268-1.ph3.x86_64.rpm | size : 28K , sha256 : 
1dd152009c553f1f5b51c99261e515bfc8cc1ed0760719e2934c41d8d12fbba5 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-oprofile-4.19.268-1.ph3.x86_64.rpm | size : 44K , sha256 : 
3876e88e9421d8a477800f2d2ebdf72c49de4c21cc30887f772b11c923774a60 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-sound-4.19.268-1.ph3.x86_64.rpm | size : 260K , sha256 : 
4159f3cc4bff2de843b401b2ce144fa5a5aa15d66281727b5da1f2c6c251d606 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-devel-4.19.268-2.ph3.x86_64.rpm | size : 13M , sha256 : 
e123735223790f38442f9eec9ad5f9c51ea6af51efd484f9ba751276fdb20637 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-docs-4.19.268-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
3701e1cb06530623b5d8e19e30b5be8d12cfa0b601f8d29b8415c89c1f69dd23 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-drivers-gpu-4.19.268-2.ph3.x86_64.rpm | size : 1.6M , sha256 : 
1064783dc0101a5a6cc21ed636bcec3a16a8f9341d0a73916d898d1201cfa071 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-drivers-intel-sgx-4.19.268-2.ph3.x86_64.rpm | size : 56K , sha256 : 
92ad0fccb086afd18a1211c5133dc27d4ef98ee675d205249fd19762c6fdd2fb , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-drivers-sound-4.19.268-2.ph3.x86_64.rpm | size : 568K , sha256 : 
6095b638c30491fb3ca5d151f1e459ad614fe94c0b5dffc85a5b35025bded62c , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-esx-4.19.268-2.ph3.x86_64.rpm | size : 11M , sha256 : 
d5db19c5d61e7fc4056e1b37e965559d2d31b506b36cd1b4512b79957379bc37 , build time : Sat, 17 Dec 2022 05:16:35 UTC
  
linux-esx-devel-4.19.268-2.ph3.x86_64.rpm | size : 13M , sha256 : 
82abc9616f2b3249546f1dbce09b8f27ad15a65c7d388c63d6ff17132e4bcd94 , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-docs-4.19.268-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
a88ad86c9188723aa13f55979855cd7e31fdcd9262cabc0f3370557713cbb94e , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-hmacgen-4.19.268-2.ph3.x86_64.rpm | size : 48K , sha256 : 
3824284d17a5f16adbf6dd9cb65992ffeedaf4041d6f9c818adf3bfb65caa0f4 , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-hmacgen-4.19.268-2.ph3.x86_64.rpm | size : 48K , sha256 : 
3990fe201dd3513bd869cb7a98c8b50c62833abd91efcaa94f2d164fb44881a2 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-oprofile-4.19.268-2.ph3.x86_64.rpm | size : 64K , sha256 : 
fd94cf8637c1c24edd1e8485d1abb49c2b4dfdc96068ff43b2d555a565ea4d32 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-python3-perf-4.19.268-2.ph3.x86_64.rpm | size : 168K , sha256 : 
26e4634edb0b0cf4f84d6b1794027e1c08feb3781148cd1af054a33c2b920fdb , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-rt-4.19.268-1.ph3.x86_64.rpm | size : 21M , sha256 : 
40d52a9b7dd49104fc3dac4192c6e79eee7ad10751257cd033fc66422a724e1e , build time : Sat, 17 Dec 2022 05:12:41 UTC
  
linux-rt-devel-4.19.268-1.ph3.x86_64.rpm | size : 13M , sha256 : 
e24cae5b0dbbdcf72aecc1174e02840a45492a8b5e08fdb16305689664b40694 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
07180fe85c905a8a15aafbfcf8ecb6868c9902b3bc70997a6b33ecc6ae93f4ea , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
622b00073e71c6217a46edcbb4d205bfa594d2c64d85a7c9f60ab3d1d2ea886a , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
c75f5e0dc03dd569fdba2a3ca775744151419cca0f8535892458e98e26b8fae8 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.268-1.ph3.x86_64.rpm | size : 76K , sha256 : 
62cdd55fe0734d9e60a163f81f52cd27d1a383b27e03395c91f294febd8351eb , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
d3f9e7691296a67f0f2d9ff5e115d8be48c4c63fe7c6fe6577881a96cad2a19f , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
8f2c5af319e538407794e8cc70ce65cc405150d71854eb31ef131641227f13a0 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.268-1.ph3.x86_64.rpm | size : 340K , sha256 : 
e4a9dd0e99df8c44eab84370d4c1ece4e66484468bca0bc4102e09e0ff1931c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.268-1.ph3.x86_64.rpm | size : 368K , sha256 : 
2000116445626237f1822fac6e4d41c6a8884a68868f2d58cb44306a223d32c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.268-1.ph3.x86_64.rpm | size : 376K , sha256 : 
ceffbb5d4f37566dc959a5299e27b317fe8e2bf608daa5462f3d769db11b7505 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-secure-4.19.268-1.ph3.x86_64.rpm | size : 24M , sha256 : 
353d18305b5d99c511242e6d6e838f3d09bb8360d451f7a63b70f3e2ba227793 , build time : Sat, 17 Dec 2022 05:12:33 UTC
  
linux-secure-devel-4.19.268-1.ph3.x86_64.rpm | size : 13M , sha256 : 
0164b8b2645cf12f76c9f310a9b0ea5c4becf5867d6f7f6b150ef6d05abb9ee9 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
88e6d85463339679505e95fde4acd907831dbc1f2496e09cc3bb8ef493816fe4 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-hmacgen-4.19.268-1.ph3.x86_64.rpm | size : 36K , sha256 : 
71cb006ab5cf9591bcc3b296cca8e72db65f25d107b83ef22a6f3c38bac2c151 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-lkcm-4.19.268-1.ph3.x86_64.rpm | size : 36K , sha256 : 
4e273a1819623111ab98f6314900453e7354878899abe8e33c99fa3fb97297a3 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-tools-4.19.268-2.ph3.x86_64.rpm | size : 9.8M , sha256 : 
55390719a4e9836446e188ad88cc6db68594a3e6f4c9de98f09cc372a8564c1a , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-4.19.268-2.ph3.x86_64.rpm | size : 23M , sha256 : f2e581cdabfd252d6465d9f6bb25579a51712b03821c2e6605bab05f97f04b2a
 , build time : Sat, 17 Dec 2022 05:12:39 UTC
  
linux-api-headers-4.19.268-1.ph3.noarch.rpm | size : 1.4M , sha256 : 
b85f0c906783a4ade9af15e29595893898e30890ee26f4f20ba836d492675929 , build time : Sat, 17 Dec 2022 02:24:18 UTC
  
linux-aws-4.19.268-1.ph3.x86_64.rpm | size : 17M , sha256 : 
012dfcacd8cb9bb506a159a84dd80f063bb03f766b99e66f40e0173952a54063 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-devel-4.19.268-1.ph3.x86_64.rpm | size : 17M , sha256 : 
868cfc37aed421e7b80b156761d59c15b3a1ea9b90bd4cf3b1ea383fdc33bd3a , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
9f9a76fa7979d98a8f37a58a908fd76180d6694801716372f69f3a623193eb97 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-drivers-gpu-4.19.268-1.ph3.x86_64.rpm | size : 1.6M , sha256 : 
b71f3e3fa93cf4cf9235ef92a4546df3eb23d5c64626c9f084e50e077abbc683 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-hmacgen-4.19.268-1.ph3.x86_64.rpm | size : 28K , sha256 : 
1dd152009c553f1f5b51c99261e515bfc8cc1ed0760719e2934c41d8d12fbba5 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-oprofile-4.19.268-1.ph3.x86_64.rpm | size : 44K , sha256 : 
3876e88e9421d8a477800f2d2ebdf72c49de4c21cc30887f772b11c923774a60 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-sound-4.19.268-1.ph3.x86_64.rpm | size : 260K , sha256 : 
4159f3cc4bff2de843b401b2ce144fa5a5aa15d66281727b5da1f2c6c251d606 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-devel-4.19.268-2.ph3.x86_64.rpm | size : 13M , sha256 : 
e123735223790f38442f9eec9ad5f9c51ea6af51efd484f9ba751276fdb20637 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-docs-4.19.268-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
3701e1cb06530623b5d8e19e30b5be8d12cfa0b601f8d29b8415c89c1f69dd23 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-drivers-gpu-4.19.268-2.ph3.x86_64.rpm | size : 1.6M , sha256 : 
1064783dc0101a5a6cc21ed636bcec3a16a8f9341d0a73916d898d1201cfa071 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-drivers-intel-sgx-4.19.268-2.ph3.x86_64.rpm | size : 56K , sha256 : 
92ad0fccb086afd18a1211c5133dc27d4ef98ee675d205249fd19762c6fdd2fb , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-drivers-sound-4.19.268-2.ph3.x86_64.rpm | size : 568K , sha256 : 
6095b638c30491fb3ca5d151f1e459ad614fe94c0b5dffc85a5b35025bded62c , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-esx-4.19.268-2.ph3.x86_64.rpm | size : 11M , sha256 : 
d5db19c5d61e7fc4056e1b37e965559d2d31b506b36cd1b4512b79957379bc37 , build time : Sat, 17 Dec 2022 05:16:35 UTC
  
linux-esx-devel-4.19.268-2.ph3.x86_64.rpm | size : 13M , sha256 : 
82abc9616f2b3249546f1dbce09b8f27ad15a65c7d388c63d6ff17132e4bcd94 , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-docs-4.19.268-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
a88ad86c9188723aa13f55979855cd7e31fdcd9262cabc0f3370557713cbb94e , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-hmacgen-4.19.268-2.ph3.x86_64.rpm | size : 48K , sha256 : 
3824284d17a5f16adbf6dd9cb65992ffeedaf4041d6f9c818adf3bfb65caa0f4 , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-hmacgen-4.19.268-2.ph3.x86_64.rpm | size : 48K , sha256 : 
3990fe201dd3513bd869cb7a98c8b50c62833abd91efcaa94f2d164fb44881a2 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-oprofile-4.19.268-2.ph3.x86_64.rpm | size : 64K , sha256 : 
fd94cf8637c1c24edd1e8485d1abb49c2b4dfdc96068ff43b2d555a565ea4d32 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-python3-perf-4.19.268-2.ph3.x86_64.rpm | size : 168K , sha256 : 
26e4634edb0b0cf4f84d6b1794027e1c08feb3781148cd1af054a33c2b920fdb , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-rt-4.19.268-1.ph3.x86_64.rpm | size : 21M , sha256 : 
40d52a9b7dd49104fc3dac4192c6e79eee7ad10751257cd033fc66422a724e1e , build time : Sat, 17 Dec 2022 05:12:41 UTC
  
linux-rt-devel-4.19.268-1.ph3.x86_64.rpm | size : 13M , sha256 : 
e24cae5b0dbbdcf72aecc1174e02840a45492a8b5e08fdb16305689664b40694 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
07180fe85c905a8a15aafbfcf8ecb6868c9902b3bc70997a6b33ecc6ae93f4ea , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
622b00073e71c6217a46edcbb4d205bfa594d2c64d85a7c9f60ab3d1d2ea886a , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
c75f5e0dc03dd569fdba2a3ca775744151419cca0f8535892458e98e26b8fae8 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.268-1.ph3.x86_64.rpm | size : 76K , sha256 : 
62cdd55fe0734d9e60a163f81f52cd27d1a383b27e03395c91f294febd8351eb , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
d3f9e7691296a67f0f2d9ff5e115d8be48c4c63fe7c6fe6577881a96cad2a19f , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
8f2c5af319e538407794e8cc70ce65cc405150d71854eb31ef131641227f13a0 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.268-1.ph3.x86_64.rpm | size : 340K , sha256 : 
e4a9dd0e99df8c44eab84370d4c1ece4e66484468bca0bc4102e09e0ff1931c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.268-1.ph3.x86_64.rpm | size : 368K , sha256 : 
2000116445626237f1822fac6e4d41c6a8884a68868f2d58cb44306a223d32c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.268-1.ph3.x86_64.rpm | size : 376K , sha256 : 
ceffbb5d4f37566dc959a5299e27b317fe8e2bf608daa5462f3d769db11b7505 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-secure-4.19.268-1.ph3.x86_64.rpm | size : 24M , sha256 : 
353d18305b5d99c511242e6d6e838f3d09bb8360d451f7a63b70f3e2ba227793 , build time : Sat, 17 Dec 2022 05:12:33 UTC
  
linux-secure-devel-4.19.268-1.ph3.x86_64.rpm | size : 13M , sha256 : 
0164b8b2645cf12f76c9f310a9b0ea5c4becf5867d6f7f6b150ef6d05abb9ee9 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
88e6d85463339679505e95fde4acd907831dbc1f2496e09cc3bb8ef493816fe4 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-hmacgen-4.19.268-1.ph3.x86_64.rpm | size : 36K , sha256 : 
71cb006ab5cf9591bcc3b296cca8e72db65f25d107b83ef22a6f3c38bac2c151 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-lkcm-4.19.268-1.ph3.x86_64.rpm | size : 36K , sha256 : 
4e273a1819623111ab98f6314900453e7354878899abe8e33c99fa3fb97297a3 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-tools-4.19.268-2.ph3.x86_64.rpm | size : 9.8M , sha256 : 
55390719a4e9836446e188ad88cc6db68594a3e6f4c9de98f09cc372a8564c1a , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-4.19.268-2.ph3.x86_64.rpm | size : 23M , sha256 : f2e581cdabfd252d6465d9f6bb25579a51712b03821c2e6605bab05f97f04b2a
 , build time : Sat, 17 Dec 2022 05:12:39 UTC
  
linux-api-headers-4.19.268-1.ph3.noarch.rpm | size : 1.4M , sha256 : 
b85f0c906783a4ade9af15e29595893898e30890ee26f4f20ba836d492675929 , build time : Sat, 17 Dec 2022 02:24:18 UTC
  
linux-aws-4.19.268-1.ph3.x86_64.rpm | size : 17M , sha256 : 
012dfcacd8cb9bb506a159a84dd80f063bb03f766b99e66f40e0173952a54063 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-devel-4.19.268-1.ph3.x86_64.rpm | size : 17M , sha256 : 
868cfc37aed421e7b80b156761d59c15b3a1ea9b90bd4cf3b1ea383fdc33bd3a , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
9f9a76fa7979d98a8f37a58a908fd76180d6694801716372f69f3a623193eb97 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-drivers-gpu-4.19.268-1.ph3.x86_64.rpm | size : 1.6M , sha256 : 
b71f3e3fa93cf4cf9235ef92a4546df3eb23d5c64626c9f084e50e077abbc683 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-hmacgen-4.19.268-1.ph3.x86_64.rpm | size : 28K , sha256 : 
1dd152009c553f1f5b51c99261e515bfc8cc1ed0760719e2934c41d8d12fbba5 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-oprofile-4.19.268-1.ph3.x86_64.rpm | size : 44K , sha256 : 
3876e88e9421d8a477800f2d2ebdf72c49de4c21cc30887f772b11c923774a60 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-sound-4.19.268-1.ph3.x86_64.rpm | size : 260K , sha256 : 
4159f3cc4bff2de843b401b2ce144fa5a5aa15d66281727b5da1f2c6c251d606 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-devel-4.19.268-2.ph3.x86_64.rpm | size : 13M , sha256 : 
e123735223790f38442f9eec9ad5f9c51ea6af51efd484f9ba751276fdb20637 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-docs-4.19.268-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
3701e1cb06530623b5d8e19e30b5be8d12cfa0b601f8d29b8415c89c1f69dd23 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-drivers-gpu-4.19.268-2.ph3.x86_64.rpm | size : 1.6M , sha256 : 
1064783dc0101a5a6cc21ed636bcec3a16a8f9341d0a73916d898d1201cfa071 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-drivers-intel-sgx-4.19.268-2.ph3.x86_64.rpm | size : 56K , sha256 : 
92ad0fccb086afd18a1211c5133dc27d4ef98ee675d205249fd19762c6fdd2fb , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-drivers-sound-4.19.268-2.ph3.x86_64.rpm | size : 568K , sha256 : 
6095b638c30491fb3ca5d151f1e459ad614fe94c0b5dffc85a5b35025bded62c , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-esx-4.19.268-2.ph3.x86_64.rpm | size : 11M , sha256 : 
d5db19c5d61e7fc4056e1b37e965559d2d31b506b36cd1b4512b79957379bc37 , build time : Sat, 17 Dec 2022 05:16:35 UTC
  
linux-esx-devel-4.19.268-2.ph3.x86_64.rpm | size : 13M , sha256 : 
82abc9616f2b3249546f1dbce09b8f27ad15a65c7d388c63d6ff17132e4bcd94 , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-docs-4.19.268-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
a88ad86c9188723aa13f55979855cd7e31fdcd9262cabc0f3370557713cbb94e , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-hmacgen-4.19.268-2.ph3.x86_64.rpm | size : 48K , sha256 : 
3824284d17a5f16adbf6dd9cb65992ffeedaf4041d6f9c818adf3bfb65caa0f4 , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-hmacgen-4.19.268-2.ph3.x86_64.rpm | size : 48K , sha256 : 
3990fe201dd3513bd869cb7a98c8b50c62833abd91efcaa94f2d164fb44881a2 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-oprofile-4.19.268-2.ph3.x86_64.rpm | size : 64K , sha256 : 
fd94cf8637c1c24edd1e8485d1abb49c2b4dfdc96068ff43b2d555a565ea4d32 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-python3-perf-4.19.268-2.ph3.x86_64.rpm | size : 168K , sha256 : 
26e4634edb0b0cf4f84d6b1794027e1c08feb3781148cd1af054a33c2b920fdb , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-rt-4.19.268-1.ph3.x86_64.rpm | size : 21M , sha256 : 
40d52a9b7dd49104fc3dac4192c6e79eee7ad10751257cd033fc66422a724e1e , build time : Sat, 17 Dec 2022 05:12:41 UTC
  
linux-rt-devel-4.19.268-1.ph3.x86_64.rpm | size : 13M , sha256 : 
e24cae5b0dbbdcf72aecc1174e02840a45492a8b5e08fdb16305689664b40694 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
07180fe85c905a8a15aafbfcf8ecb6868c9902b3bc70997a6b33ecc6ae93f4ea , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
622b00073e71c6217a46edcbb4d205bfa594d2c64d85a7c9f60ab3d1d2ea886a , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
c75f5e0dc03dd569fdba2a3ca775744151419cca0f8535892458e98e26b8fae8 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.268-1.ph3.x86_64.rpm | size : 76K , sha256 : 
62cdd55fe0734d9e60a163f81f52cd27d1a383b27e03395c91f294febd8351eb , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
d3f9e7691296a67f0f2d9ff5e115d8be48c4c63fe7c6fe6577881a96cad2a19f , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
8f2c5af319e538407794e8cc70ce65cc405150d71854eb31ef131641227f13a0 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.268-1.ph3.x86_64.rpm | size : 340K , sha256 : 
e4a9dd0e99df8c44eab84370d4c1ece4e66484468bca0bc4102e09e0ff1931c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.268-1.ph3.x86_64.rpm | size : 368K , sha256 : 
2000116445626237f1822fac6e4d41c6a8884a68868f2d58cb44306a223d32c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.268-1.ph3.x86_64.rpm | size : 376K , sha256 : 
ceffbb5d4f37566dc959a5299e27b317fe8e2bf608daa5462f3d769db11b7505 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-secure-4.19.268-1.ph3.x86_64.rpm | size : 24M , sha256 : 
353d18305b5d99c511242e6d6e838f3d09bb8360d451f7a63b70f3e2ba227793 , build time : Sat, 17 Dec 2022 05:12:33 UTC
  
linux-secure-devel-4.19.268-1.ph3.x86_64.rpm | size : 13M , sha256 : 
0164b8b2645cf12f76c9f310a9b0ea5c4becf5867d6f7f6b150ef6d05abb9ee9 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
88e6d85463339679505e95fde4acd907831dbc1f2496e09cc3bb8ef493816fe4 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-hmacgen-4.19.268-1.ph3.x86_64.rpm | size : 36K , sha256 : 
71cb006ab5cf9591bcc3b296cca8e72db65f25d107b83ef22a6f3c38bac2c151 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-lkcm-4.19.268-1.ph3.x86_64.rpm | size : 36K , sha256 : 
4e273a1819623111ab98f6314900453e7354878899abe8e33c99fa3fb97297a3 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-tools-4.19.268-2.ph3.x86_64.rpm | size : 9.8M , sha256 : 
55390719a4e9836446e188ad88cc6db68594a3e6f4c9de98f09cc372a8564c1a , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-4.19.268-2.ph3.x86_64.rpm | size : 23M , sha256 : f2e581cdabfd252d6465d9f6bb25579a51712b03821c2e6605bab05f97f04b2a
 , build time : Sat, 17 Dec 2022 05:12:39 UTC
  
linux-api-headers-4.19.268-1.ph3.noarch.rpm | size : 1.4M , sha256 : 
b85f0c906783a4ade9af15e29595893898e30890ee26f4f20ba836d492675929 , build time : Sat, 17 Dec 2022 02:24:18 UTC
  
linux-aws-4.19.268-1.ph3.x86_64.rpm | size : 17M , sha256 : 
012dfcacd8cb9bb506a159a84dd80f063bb03f766b99e66f40e0173952a54063 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-devel-4.19.268-1.ph3.x86_64.rpm | size : 17M , sha256 : 
868cfc37aed421e7b80b156761d59c15b3a1ea9b90bd4cf3b1ea383fdc33bd3a , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
9f9a76fa7979d98a8f37a58a908fd76180d6694801716372f69f3a623193eb97 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-drivers-gpu-4.19.268-1.ph3.x86_64.rpm | size : 1.6M , sha256 : 
b71f3e3fa93cf4cf9235ef92a4546df3eb23d5c64626c9f084e50e077abbc683 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-hmacgen-4.19.268-1.ph3.x86_64.rpm | size : 28K , sha256 : 
1dd152009c553f1f5b51c99261e515bfc8cc1ed0760719e2934c41d8d12fbba5 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-oprofile-4.19.268-1.ph3.x86_64.rpm | size : 44K , sha256 : 
3876e88e9421d8a477800f2d2ebdf72c49de4c21cc30887f772b11c923774a60 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-sound-4.19.268-1.ph3.x86_64.rpm | size : 260K , sha256 : 
4159f3cc4bff2de843b401b2ce144fa5a5aa15d66281727b5da1f2c6c251d606 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-devel-4.19.268-2.ph3.x86_64.rpm | size : 13M , sha256 : 
e123735223790f38442f9eec9ad5f9c51ea6af51efd484f9ba751276fdb20637 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-docs-4.19.268-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
3701e1cb06530623b5d8e19e30b5be8d12cfa0b601f8d29b8415c89c1f69dd23 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-drivers-gpu-4.19.268-2.ph3.x86_64.rpm | size : 1.6M , sha256 : 
1064783dc0101a5a6cc21ed636bcec3a16a8f9341d0a73916d898d1201cfa071 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-drivers-intel-sgx-4.19.268-2.ph3.x86_64.rpm | size : 56K , sha256 : 
92ad0fccb086afd18a1211c5133dc27d4ef98ee675d205249fd19762c6fdd2fb , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-drivers-sound-4.19.268-2.ph3.x86_64.rpm | size : 568K , sha256 : 
6095b638c30491fb3ca5d151f1e459ad614fe94c0b5dffc85a5b35025bded62c , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-esx-4.19.268-2.ph3.x86_64.rpm | size : 11M , sha256 : 
d5db19c5d61e7fc4056e1b37e965559d2d31b506b36cd1b4512b79957379bc37 , build time : Sat, 17 Dec 2022 05:16:35 UTC
  
linux-esx-devel-4.19.268-2.ph3.x86_64.rpm | size : 13M , sha256 : 
82abc9616f2b3249546f1dbce09b8f27ad15a65c7d388c63d6ff17132e4bcd94 , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-docs-4.19.268-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
a88ad86c9188723aa13f55979855cd7e31fdcd9262cabc0f3370557713cbb94e , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-hmacgen-4.19.268-2.ph3.x86_64.rpm | size : 48K , sha256 : 
3824284d17a5f16adbf6dd9cb65992ffeedaf4041d6f9c818adf3bfb65caa0f4 , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-hmacgen-4.19.268-2.ph3.x86_64.rpm | size : 48K , sha256 : 
3990fe201dd3513bd869cb7a98c8b50c62833abd91efcaa94f2d164fb44881a2 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-oprofile-4.19.268-2.ph3.x86_64.rpm | size : 64K , sha256 : 
fd94cf8637c1c24edd1e8485d1abb49c2b4dfdc96068ff43b2d555a565ea4d32 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-python3-perf-4.19.268-2.ph3.x86_64.rpm | size : 168K , sha256 : 
26e4634edb0b0cf4f84d6b1794027e1c08feb3781148cd1af054a33c2b920fdb , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-rt-4.19.268-1.ph3.x86_64.rpm | size : 21M , sha256 : 
40d52a9b7dd49104fc3dac4192c6e79eee7ad10751257cd033fc66422a724e1e , build time : Sat, 17 Dec 2022 05:12:41 UTC
  
linux-rt-devel-4.19.268-1.ph3.x86_64.rpm | size : 13M , sha256 : 
e24cae5b0dbbdcf72aecc1174e02840a45492a8b5e08fdb16305689664b40694 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
07180fe85c905a8a15aafbfcf8ecb6868c9902b3bc70997a6b33ecc6ae93f4ea , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
622b00073e71c6217a46edcbb4d205bfa594d2c64d85a7c9f60ab3d1d2ea886a , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
c75f5e0dc03dd569fdba2a3ca775744151419cca0f8535892458e98e26b8fae8 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.268-1.ph3.x86_64.rpm | size : 76K , sha256 : 
62cdd55fe0734d9e60a163f81f52cd27d1a383b27e03395c91f294febd8351eb , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
d3f9e7691296a67f0f2d9ff5e115d8be48c4c63fe7c6fe6577881a96cad2a19f , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
8f2c5af319e538407794e8cc70ce65cc405150d71854eb31ef131641227f13a0 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.268-1.ph3.x86_64.rpm | size : 340K , sha256 : 
e4a9dd0e99df8c44eab84370d4c1ece4e66484468bca0bc4102e09e0ff1931c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.268-1.ph3.x86_64.rpm | size : 368K , sha256 : 
2000116445626237f1822fac6e4d41c6a8884a68868f2d58cb44306a223d32c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.268-1.ph3.x86_64.rpm | size : 376K , sha256 : 
ceffbb5d4f37566dc959a5299e27b317fe8e2bf608daa5462f3d769db11b7505 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-secure-4.19.268-1.ph3.x86_64.rpm | size : 24M , sha256 : 
353d18305b5d99c511242e6d6e838f3d09bb8360d451f7a63b70f3e2ba227793 , build time : Sat, 17 Dec 2022 05:12:33 UTC
  
linux-secure-devel-4.19.268-1.ph3.x86_64.rpm | size : 13M , sha256 : 
0164b8b2645cf12f76c9f310a9b0ea5c4becf5867d6f7f6b150ef6d05abb9ee9 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
88e6d85463339679505e95fde4acd907831dbc1f2496e09cc3bb8ef493816fe4 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-hmacgen-4.19.268-1.ph3.x86_64.rpm | size : 36K , sha256 : 
71cb006ab5cf9591bcc3b296cca8e72db65f25d107b83ef22a6f3c38bac2c151 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-lkcm-4.19.268-1.ph3.x86_64.rpm | size : 36K , sha256 : 
4e273a1819623111ab98f6314900453e7354878899abe8e33c99fa3fb97297a3 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-tools-4.19.268-2.ph3.x86_64.rpm | size : 9.8M , sha256 : 
55390719a4e9836446e188ad88cc6db68594a3e6f4c9de98f09cc372a8564c1a , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-4.19.268-2.ph3.x86_64.rpm | size : 23M , sha256 : f2e581cdabfd252d6465d9f6bb25579a51712b03821c2e6605bab05f97f04b2a
 , build time : Sat, 17 Dec 2022 05:12:39 UTC
  
linux-api-headers-4.19.268-1.ph3.noarch.rpm | size : 1.4M , sha256 : 
b85f0c906783a4ade9af15e29595893898e30890ee26f4f20ba836d492675929 , build time : Sat, 17 Dec 2022 02:24:18 UTC
  
linux-aws-4.19.268-1.ph3.x86_64.rpm | size : 17M , sha256 : 
012dfcacd8cb9bb506a159a84dd80f063bb03f766b99e66f40e0173952a54063 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-devel-4.19.268-1.ph3.x86_64.rpm | size : 17M , sha256 : 
868cfc37aed421e7b80b156761d59c15b3a1ea9b90bd4cf3b1ea383fdc33bd3a , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
9f9a76fa7979d98a8f37a58a908fd76180d6694801716372f69f3a623193eb97 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-drivers-gpu-4.19.268-1.ph3.x86_64.rpm | size : 1.6M , sha256 : 
b71f3e3fa93cf4cf9235ef92a4546df3eb23d5c64626c9f084e50e077abbc683 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-hmacgen-4.19.268-1.ph3.x86_64.rpm | size : 28K , sha256 : 
1dd152009c553f1f5b51c99261e515bfc8cc1ed0760719e2934c41d8d12fbba5 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-oprofile-4.19.268-1.ph3.x86_64.rpm | size : 44K , sha256 : 
3876e88e9421d8a477800f2d2ebdf72c49de4c21cc30887f772b11c923774a60 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-sound-4.19.268-1.ph3.x86_64.rpm | size : 260K , sha256 : 
4159f3cc4bff2de843b401b2ce144fa5a5aa15d66281727b5da1f2c6c251d606 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-devel-4.19.268-2.ph3.x86_64.rpm | size : 13M , sha256 : 
e123735223790f38442f9eec9ad5f9c51ea6af51efd484f9ba751276fdb20637 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-docs-4.19.268-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
3701e1cb06530623b5d8e19e30b5be8d12cfa0b601f8d29b8415c89c1f69dd23 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-drivers-gpu-4.19.268-2.ph3.x86_64.rpm | size : 1.6M , sha256 : 
1064783dc0101a5a6cc21ed636bcec3a16a8f9341d0a73916d898d1201cfa071 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-drivers-intel-sgx-4.19.268-2.ph3.x86_64.rpm | size : 56K , sha256 : 
92ad0fccb086afd18a1211c5133dc27d4ef98ee675d205249fd19762c6fdd2fb , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-drivers-sound-4.19.268-2.ph3.x86_64.rpm | size : 568K , sha256 : 
6095b638c30491fb3ca5d151f1e459ad614fe94c0b5dffc85a5b35025bded62c , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-esx-4.19.268-2.ph3.x86_64.rpm | size : 11M , sha256 : 
d5db19c5d61e7fc4056e1b37e965559d2d31b506b36cd1b4512b79957379bc37 , build time : Sat, 17 Dec 2022 05:16:35 UTC
  
linux-esx-devel-4.19.268-2.ph3.x86_64.rpm | size : 13M , sha256 : 
82abc9616f2b3249546f1dbce09b8f27ad15a65c7d388c63d6ff17132e4bcd94 , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-docs-4.19.268-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
a88ad86c9188723aa13f55979855cd7e31fdcd9262cabc0f3370557713cbb94e , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-hmacgen-4.19.268-2.ph3.x86_64.rpm | size : 48K , sha256 : 
3824284d17a5f16adbf6dd9cb65992ffeedaf4041d6f9c818adf3bfb65caa0f4 , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-hmacgen-4.19.268-2.ph3.x86_64.rpm | size : 48K , sha256 : 
3990fe201dd3513bd869cb7a98c8b50c62833abd91efcaa94f2d164fb44881a2 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-oprofile-4.19.268-2.ph3.x86_64.rpm | size : 64K , sha256 : 
fd94cf8637c1c24edd1e8485d1abb49c2b4dfdc96068ff43b2d555a565ea4d32 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-python3-perf-4.19.268-2.ph3.x86_64.rpm | size : 168K , sha256 : 
26e4634edb0b0cf4f84d6b1794027e1c08feb3781148cd1af054a33c2b920fdb , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-rt-4.19.268-1.ph3.x86_64.rpm | size : 21M , sha256 : 
40d52a9b7dd49104fc3dac4192c6e79eee7ad10751257cd033fc66422a724e1e , build time : Sat, 17 Dec 2022 05:12:41 UTC
  
linux-rt-devel-4.19.268-1.ph3.x86_64.rpm | size : 13M , sha256 : 
e24cae5b0dbbdcf72aecc1174e02840a45492a8b5e08fdb16305689664b40694 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
07180fe85c905a8a15aafbfcf8ecb6868c9902b3bc70997a6b33ecc6ae93f4ea , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
622b00073e71c6217a46edcbb4d205bfa594d2c64d85a7c9f60ab3d1d2ea886a , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
c75f5e0dc03dd569fdba2a3ca775744151419cca0f8535892458e98e26b8fae8 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.268-1.ph3.x86_64.rpm | size : 76K , sha256 : 
62cdd55fe0734d9e60a163f81f52cd27d1a383b27e03395c91f294febd8351eb , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
d3f9e7691296a67f0f2d9ff5e115d8be48c4c63fe7c6fe6577881a96cad2a19f , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
8f2c5af319e538407794e8cc70ce65cc405150d71854eb31ef131641227f13a0 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.268-1.ph3.x86_64.rpm | size : 340K , sha256 : 
e4a9dd0e99df8c44eab84370d4c1ece4e66484468bca0bc4102e09e0ff1931c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.268-1.ph3.x86_64.rpm | size : 368K , sha256 : 
2000116445626237f1822fac6e4d41c6a8884a68868f2d58cb44306a223d32c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.268-1.ph3.x86_64.rpm | size : 376K , sha256 : 
ceffbb5d4f37566dc959a5299e27b317fe8e2bf608daa5462f3d769db11b7505 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-secure-4.19.268-1.ph3.x86_64.rpm | size : 24M , sha256 : 
353d18305b5d99c511242e6d6e838f3d09bb8360d451f7a63b70f3e2ba227793 , build time : Sat, 17 Dec 2022 05:12:33 UTC
  
linux-secure-devel-4.19.268-1.ph3.x86_64.rpm | size : 13M , sha256 : 
0164b8b2645cf12f76c9f310a9b0ea5c4becf5867d6f7f6b150ef6d05abb9ee9 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
88e6d85463339679505e95fde4acd907831dbc1f2496e09cc3bb8ef493816fe4 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-hmacgen-4.19.268-1.ph3.x86_64.rpm | size : 36K , sha256 : 
71cb006ab5cf9591bcc3b296cca8e72db65f25d107b83ef22a6f3c38bac2c151 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-lkcm-4.19.268-1.ph3.x86_64.rpm | size : 36K , sha256 : 
4e273a1819623111ab98f6314900453e7354878899abe8e33c99fa3fb97297a3 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-tools-4.19.268-2.ph3.x86_64.rpm | size : 9.8M , sha256 : 
55390719a4e9836446e188ad88cc6db68594a3e6f4c9de98f09cc372a8564c1a , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-4.19.268-2.ph3.x86_64.rpm | size : 23M , sha256 : f2e581cdabfd252d6465d9f6bb25579a51712b03821c2e6605bab05f97f04b2a
 , build time : Sat, 17 Dec 2022 05:12:39 UTC
  
linux-api-headers-4.19.268-1.ph3.noarch.rpm | size : 1.4M , sha256 : 
b85f0c906783a4ade9af15e29595893898e30890ee26f4f20ba836d492675929 , build time : Sat, 17 Dec 2022 02:24:18 UTC
  
linux-aws-4.19.268-1.ph3.x86_64.rpm | size : 17M , sha256 : 
012dfcacd8cb9bb506a159a84dd80f063bb03f766b99e66f40e0173952a54063 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-devel-4.19.268-1.ph3.x86_64.rpm | size : 17M , sha256 : 
868cfc37aed421e7b80b156761d59c15b3a1ea9b90bd4cf3b1ea383fdc33bd3a , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
9f9a76fa7979d98a8f37a58a908fd76180d6694801716372f69f3a623193eb97 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-drivers-gpu-4.19.268-1.ph3.x86_64.rpm | size : 1.6M , sha256 : 
b71f3e3fa93cf4cf9235ef92a4546df3eb23d5c64626c9f084e50e077abbc683 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-hmacgen-4.19.268-1.ph3.x86_64.rpm | size : 28K , sha256 : 
1dd152009c553f1f5b51c99261e515bfc8cc1ed0760719e2934c41d8d12fbba5 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-oprofile-4.19.268-1.ph3.x86_64.rpm | size : 44K , sha256 : 
3876e88e9421d8a477800f2d2ebdf72c49de4c21cc30887f772b11c923774a60 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-sound-4.19.268-1.ph3.x86_64.rpm | size : 260K , sha256 : 
4159f3cc4bff2de843b401b2ce144fa5a5aa15d66281727b5da1f2c6c251d606 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-devel-4.19.268-2.ph3.x86_64.rpm | size : 13M , sha256 : 
e123735223790f38442f9eec9ad5f9c51ea6af51efd484f9ba751276fdb20637 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-docs-4.19.268-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
3701e1cb06530623b5d8e19e30b5be8d12cfa0b601f8d29b8415c89c1f69dd23 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-drivers-gpu-4.19.268-2.ph3.x86_64.rpm | size : 1.6M , sha256 : 
1064783dc0101a5a6cc21ed636bcec3a16a8f9341d0a73916d898d1201cfa071 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-drivers-intel-sgx-4.19.268-2.ph3.x86_64.rpm | size : 56K , sha256 : 
92ad0fccb086afd18a1211c5133dc27d4ef98ee675d205249fd19762c6fdd2fb , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-drivers-sound-4.19.268-2.ph3.x86_64.rpm | size : 568K , sha256 : 
6095b638c30491fb3ca5d151f1e459ad614fe94c0b5dffc85a5b35025bded62c , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-esx-4.19.268-2.ph3.x86_64.rpm | size : 11M , sha256 : 
d5db19c5d61e7fc4056e1b37e965559d2d31b506b36cd1b4512b79957379bc37 , build time : Sat, 17 Dec 2022 05:16:35 UTC
  
linux-esx-devel-4.19.268-2.ph3.x86_64.rpm | size : 13M , sha256 : 
82abc9616f2b3249546f1dbce09b8f27ad15a65c7d388c63d6ff17132e4bcd94 , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-docs-4.19.268-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
a88ad86c9188723aa13f55979855cd7e31fdcd9262cabc0f3370557713cbb94e , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-hmacgen-4.19.268-2.ph3.x86_64.rpm | size : 48K , sha256 : 
3824284d17a5f16adbf6dd9cb65992ffeedaf4041d6f9c818adf3bfb65caa0f4 , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-hmacgen-4.19.268-2.ph3.x86_64.rpm | size : 48K , sha256 : 
3990fe201dd3513bd869cb7a98c8b50c62833abd91efcaa94f2d164fb44881a2 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-oprofile-4.19.268-2.ph3.x86_64.rpm | size : 64K , sha256 : 
fd94cf8637c1c24edd1e8485d1abb49c2b4dfdc96068ff43b2d555a565ea4d32 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-python3-perf-4.19.268-2.ph3.x86_64.rpm | size : 168K , sha256 : 
26e4634edb0b0cf4f84d6b1794027e1c08feb3781148cd1af054a33c2b920fdb , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-rt-4.19.268-1.ph3.x86_64.rpm | size : 21M , sha256 : 
40d52a9b7dd49104fc3dac4192c6e79eee7ad10751257cd033fc66422a724e1e , build time : Sat, 17 Dec 2022 05:12:41 UTC
  
linux-rt-devel-4.19.268-1.ph3.x86_64.rpm | size : 13M , sha256 : 
e24cae5b0dbbdcf72aecc1174e02840a45492a8b5e08fdb16305689664b40694 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
07180fe85c905a8a15aafbfcf8ecb6868c9902b3bc70997a6b33ecc6ae93f4ea , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
622b00073e71c6217a46edcbb4d205bfa594d2c64d85a7c9f60ab3d1d2ea886a , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
c75f5e0dc03dd569fdba2a3ca775744151419cca0f8535892458e98e26b8fae8 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.268-1.ph3.x86_64.rpm | size : 76K , sha256 : 
62cdd55fe0734d9e60a163f81f52cd27d1a383b27e03395c91f294febd8351eb , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
d3f9e7691296a67f0f2d9ff5e115d8be48c4c63fe7c6fe6577881a96cad2a19f , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
8f2c5af319e538407794e8cc70ce65cc405150d71854eb31ef131641227f13a0 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.268-1.ph3.x86_64.rpm | size : 340K , sha256 : 
e4a9dd0e99df8c44eab84370d4c1ece4e66484468bca0bc4102e09e0ff1931c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.268-1.ph3.x86_64.rpm | size : 368K , sha256 : 
2000116445626237f1822fac6e4d41c6a8884a68868f2d58cb44306a223d32c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.268-1.ph3.x86_64.rpm | size : 376K , sha256 : 
ceffbb5d4f37566dc959a5299e27b317fe8e2bf608daa5462f3d769db11b7505 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-secure-4.19.268-1.ph3.x86_64.rpm | size : 24M , sha256 : 
353d18305b5d99c511242e6d6e838f3d09bb8360d451f7a63b70f3e2ba227793 , build time : Sat, 17 Dec 2022 05:12:33 UTC
  
linux-secure-devel-4.19.268-1.ph3.x86_64.rpm | size : 13M , sha256 : 
0164b8b2645cf12f76c9f310a9b0ea5c4becf5867d6f7f6b150ef6d05abb9ee9 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
88e6d85463339679505e95fde4acd907831dbc1f2496e09cc3bb8ef493816fe4 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-hmacgen-4.19.268-1.ph3.x86_64.rpm | size : 36K , sha256 : 
71cb006ab5cf9591bcc3b296cca8e72db65f25d107b83ef22a6f3c38bac2c151 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-lkcm-4.19.268-1.ph3.x86_64.rpm | size : 36K , sha256 : 
4e273a1819623111ab98f6314900453e7354878899abe8e33c99fa3fb97297a3 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-tools-4.19.268-2.ph3.x86_64.rpm | size : 9.8M , sha256 : 
55390719a4e9836446e188ad88cc6db68594a3e6f4c9de98f09cc372a8564c1a , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-4.19.268-2.ph3.x86_64.rpm | size : 23M , sha256 : f2e581cdabfd252d6465d9f6bb25579a51712b03821c2e6605bab05f97f04b2a
 , build time : Sat, 17 Dec 2022 05:12:39 UTC
  
linux-api-headers-4.19.268-1.ph3.noarch.rpm | size : 1.4M , sha256 : 
b85f0c906783a4ade9af15e29595893898e30890ee26f4f20ba836d492675929 , build time : Sat, 17 Dec 2022 02:24:18 UTC
  
linux-aws-4.19.268-1.ph3.x86_64.rpm | size : 17M , sha256 : 
012dfcacd8cb9bb506a159a84dd80f063bb03f766b99e66f40e0173952a54063 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-devel-4.19.268-1.ph3.x86_64.rpm | size : 17M , sha256 : 
868cfc37aed421e7b80b156761d59c15b3a1ea9b90bd4cf3b1ea383fdc33bd3a , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
9f9a76fa7979d98a8f37a58a908fd76180d6694801716372f69f3a623193eb97 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-drivers-gpu-4.19.268-1.ph3.x86_64.rpm | size : 1.6M , sha256 : 
b71f3e3fa93cf4cf9235ef92a4546df3eb23d5c64626c9f084e50e077abbc683 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-hmacgen-4.19.268-1.ph3.x86_64.rpm | size : 28K , sha256 : 
1dd152009c553f1f5b51c99261e515bfc8cc1ed0760719e2934c41d8d12fbba5 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-oprofile-4.19.268-1.ph3.x86_64.rpm | size : 44K , sha256 : 
3876e88e9421d8a477800f2d2ebdf72c49de4c21cc30887f772b11c923774a60 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-sound-4.19.268-1.ph3.x86_64.rpm | size : 260K , sha256 : 
4159f3cc4bff2de843b401b2ce144fa5a5aa15d66281727b5da1f2c6c251d606 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-devel-4.19.268-2.ph3.x86_64.rpm | size : 13M , sha256 : 
e123735223790f38442f9eec9ad5f9c51ea6af51efd484f9ba751276fdb20637 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-docs-4.19.268-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
3701e1cb06530623b5d8e19e30b5be8d12cfa0b601f8d29b8415c89c1f69dd23 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-drivers-gpu-4.19.268-2.ph3.x86_64.rpm | size : 1.6M , sha256 : 
1064783dc0101a5a6cc21ed636bcec3a16a8f9341d0a73916d898d1201cfa071 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-drivers-intel-sgx-4.19.268-2.ph3.x86_64.rpm | size : 56K , sha256 : 
92ad0fccb086afd18a1211c5133dc27d4ef98ee675d205249fd19762c6fdd2fb , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-drivers-sound-4.19.268-2.ph3.x86_64.rpm | size : 568K , sha256 : 
6095b638c30491fb3ca5d151f1e459ad614fe94c0b5dffc85a5b35025bded62c , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-esx-4.19.268-2.ph3.x86_64.rpm | size : 11M , sha256 : 
d5db19c5d61e7fc4056e1b37e965559d2d31b506b36cd1b4512b79957379bc37 , build time : Sat, 17 Dec 2022 05:16:35 UTC
  
linux-esx-devel-4.19.268-2.ph3.x86_64.rpm | size : 13M , sha256 : 
82abc9616f2b3249546f1dbce09b8f27ad15a65c7d388c63d6ff17132e4bcd94 , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-docs-4.19.268-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
a88ad86c9188723aa13f55979855cd7e31fdcd9262cabc0f3370557713cbb94e , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-hmacgen-4.19.268-2.ph3.x86_64.rpm | size : 48K , sha256 : 
3824284d17a5f16adbf6dd9cb65992ffeedaf4041d6f9c818adf3bfb65caa0f4 , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-hmacgen-4.19.268-2.ph3.x86_64.rpm | size : 48K , sha256 : 
3990fe201dd3513bd869cb7a98c8b50c62833abd91efcaa94f2d164fb44881a2 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-oprofile-4.19.268-2.ph3.x86_64.rpm | size : 64K , sha256 : 
fd94cf8637c1c24edd1e8485d1abb49c2b4dfdc96068ff43b2d555a565ea4d32 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-python3-perf-4.19.268-2.ph3.x86_64.rpm | size : 168K , sha256 : 
26e4634edb0b0cf4f84d6b1794027e1c08feb3781148cd1af054a33c2b920fdb , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-rt-4.19.268-1.ph3.x86_64.rpm | size : 21M , sha256 : 
40d52a9b7dd49104fc3dac4192c6e79eee7ad10751257cd033fc66422a724e1e , build time : Sat, 17 Dec 2022 05:12:41 UTC
  
linux-rt-devel-4.19.268-1.ph3.x86_64.rpm | size : 13M , sha256 : 
e24cae5b0dbbdcf72aecc1174e02840a45492a8b5e08fdb16305689664b40694 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
07180fe85c905a8a15aafbfcf8ecb6868c9902b3bc70997a6b33ecc6ae93f4ea , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
622b00073e71c6217a46edcbb4d205bfa594d2c64d85a7c9f60ab3d1d2ea886a , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
c75f5e0dc03dd569fdba2a3ca775744151419cca0f8535892458e98e26b8fae8 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.268-1.ph3.x86_64.rpm | size : 76K , sha256 : 
62cdd55fe0734d9e60a163f81f52cd27d1a383b27e03395c91f294febd8351eb , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
d3f9e7691296a67f0f2d9ff5e115d8be48c4c63fe7c6fe6577881a96cad2a19f , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
8f2c5af319e538407794e8cc70ce65cc405150d71854eb31ef131641227f13a0 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.268-1.ph3.x86_64.rpm | size : 340K , sha256 : 
e4a9dd0e99df8c44eab84370d4c1ece4e66484468bca0bc4102e09e0ff1931c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.268-1.ph3.x86_64.rpm | size : 368K , sha256 : 
2000116445626237f1822fac6e4d41c6a8884a68868f2d58cb44306a223d32c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.268-1.ph3.x86_64.rpm | size : 376K , sha256 : 
ceffbb5d4f37566dc959a5299e27b317fe8e2bf608daa5462f3d769db11b7505 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-secure-4.19.268-1.ph3.x86_64.rpm | size : 24M , sha256 : 
353d18305b5d99c511242e6d6e838f3d09bb8360d451f7a63b70f3e2ba227793 , build time : Sat, 17 Dec 2022 05:12:33 UTC
  
linux-secure-devel-4.19.268-1.ph3.x86_64.rpm | size : 13M , sha256 : 
0164b8b2645cf12f76c9f310a9b0ea5c4becf5867d6f7f6b150ef6d05abb9ee9 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
88e6d85463339679505e95fde4acd907831dbc1f2496e09cc3bb8ef493816fe4 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-hmacgen-4.19.268-1.ph3.x86_64.rpm | size : 36K , sha256 : 
71cb006ab5cf9591bcc3b296cca8e72db65f25d107b83ef22a6f3c38bac2c151 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-lkcm-4.19.268-1.ph3.x86_64.rpm | size : 36K , sha256 : 
4e273a1819623111ab98f6314900453e7354878899abe8e33c99fa3fb97297a3 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-tools-4.19.268-2.ph3.x86_64.rpm | size : 9.8M , sha256 : 
55390719a4e9836446e188ad88cc6db68594a3e6f4c9de98f09cc372a8564c1a , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-4.19.268-2.ph3.x86_64.rpm | size : 23M , sha256 : f2e581cdabfd252d6465d9f6bb25579a51712b03821c2e6605bab05f97f04b2a
 , build time : Sat, 17 Dec 2022 05:12:39 UTC
  
linux-api-headers-4.19.268-1.ph3.noarch.rpm | size : 1.4M , sha256 : 
b85f0c906783a4ade9af15e29595893898e30890ee26f4f20ba836d492675929 , build time : Sat, 17 Dec 2022 02:24:18 UTC
  
linux-aws-4.19.268-1.ph3.x86_64.rpm | size : 17M , sha256 : 
012dfcacd8cb9bb506a159a84dd80f063bb03f766b99e66f40e0173952a54063 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-devel-4.19.268-1.ph3.x86_64.rpm | size : 17M , sha256 : 
868cfc37aed421e7b80b156761d59c15b3a1ea9b90bd4cf3b1ea383fdc33bd3a , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
9f9a76fa7979d98a8f37a58a908fd76180d6694801716372f69f3a623193eb97 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-drivers-gpu-4.19.268-1.ph3.x86_64.rpm | size : 1.6M , sha256 : 
b71f3e3fa93cf4cf9235ef92a4546df3eb23d5c64626c9f084e50e077abbc683 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-hmacgen-4.19.268-1.ph3.x86_64.rpm | size : 28K , sha256 : 
1dd152009c553f1f5b51c99261e515bfc8cc1ed0760719e2934c41d8d12fbba5 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-oprofile-4.19.268-1.ph3.x86_64.rpm | size : 44K , sha256 : 
3876e88e9421d8a477800f2d2ebdf72c49de4c21cc30887f772b11c923774a60 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-sound-4.19.268-1.ph3.x86_64.rpm | size : 260K , sha256 : 
4159f3cc4bff2de843b401b2ce144fa5a5aa15d66281727b5da1f2c6c251d606 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-devel-4.19.268-2.ph3.x86_64.rpm | size : 13M , sha256 : 
e123735223790f38442f9eec9ad5f9c51ea6af51efd484f9ba751276fdb20637 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-docs-4.19.268-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
3701e1cb06530623b5d8e19e30b5be8d12cfa0b601f8d29b8415c89c1f69dd23 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-drivers-gpu-4.19.268-2.ph3.x86_64.rpm | size : 1.6M , sha256 : 
1064783dc0101a5a6cc21ed636bcec3a16a8f9341d0a73916d898d1201cfa071 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-drivers-intel-sgx-4.19.268-2.ph3.x86_64.rpm | size : 56K , sha256 : 
92ad0fccb086afd18a1211c5133dc27d4ef98ee675d205249fd19762c6fdd2fb , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-drivers-sound-4.19.268-2.ph3.x86_64.rpm | size : 568K , sha256 : 
6095b638c30491fb3ca5d151f1e459ad614fe94c0b5dffc85a5b35025bded62c , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-esx-4.19.268-2.ph3.x86_64.rpm | size : 11M , sha256 : 
d5db19c5d61e7fc4056e1b37e965559d2d31b506b36cd1b4512b79957379bc37 , build time : Sat, 17 Dec 2022 05:16:35 UTC
  
linux-esx-devel-4.19.268-2.ph3.x86_64.rpm | size : 13M , sha256 : 
82abc9616f2b3249546f1dbce09b8f27ad15a65c7d388c63d6ff17132e4bcd94 , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-docs-4.19.268-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
a88ad86c9188723aa13f55979855cd7e31fdcd9262cabc0f3370557713cbb94e , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-hmacgen-4.19.268-2.ph3.x86_64.rpm | size : 48K , sha256 : 
3824284d17a5f16adbf6dd9cb65992ffeedaf4041d6f9c818adf3bfb65caa0f4 , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-hmacgen-4.19.268-2.ph3.x86_64.rpm | size : 48K , sha256 : 
3990fe201dd3513bd869cb7a98c8b50c62833abd91efcaa94f2d164fb44881a2 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-oprofile-4.19.268-2.ph3.x86_64.rpm | size : 64K , sha256 : 
fd94cf8637c1c24edd1e8485d1abb49c2b4dfdc96068ff43b2d555a565ea4d32 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-python3-perf-4.19.268-2.ph3.x86_64.rpm | size : 168K , sha256 : 
26e4634edb0b0cf4f84d6b1794027e1c08feb3781148cd1af054a33c2b920fdb , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-rt-4.19.268-1.ph3.x86_64.rpm | size : 21M , sha256 : 
40d52a9b7dd49104fc3dac4192c6e79eee7ad10751257cd033fc66422a724e1e , build time : Sat, 17 Dec 2022 05:12:41 UTC
  
linux-rt-devel-4.19.268-1.ph3.x86_64.rpm | size : 13M , sha256 : 
e24cae5b0dbbdcf72aecc1174e02840a45492a8b5e08fdb16305689664b40694 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
07180fe85c905a8a15aafbfcf8ecb6868c9902b3bc70997a6b33ecc6ae93f4ea , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
622b00073e71c6217a46edcbb4d205bfa594d2c64d85a7c9f60ab3d1d2ea886a , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
c75f5e0dc03dd569fdba2a3ca775744151419cca0f8535892458e98e26b8fae8 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.268-1.ph3.x86_64.rpm | size : 76K , sha256 : 
62cdd55fe0734d9e60a163f81f52cd27d1a383b27e03395c91f294febd8351eb , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
d3f9e7691296a67f0f2d9ff5e115d8be48c4c63fe7c6fe6577881a96cad2a19f , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
8f2c5af319e538407794e8cc70ce65cc405150d71854eb31ef131641227f13a0 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.268-1.ph3.x86_64.rpm | size : 340K , sha256 : 
e4a9dd0e99df8c44eab84370d4c1ece4e66484468bca0bc4102e09e0ff1931c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.268-1.ph3.x86_64.rpm | size : 368K , sha256 : 
2000116445626237f1822fac6e4d41c6a8884a68868f2d58cb44306a223d32c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.268-1.ph3.x86_64.rpm | size : 376K , sha256 : 
ceffbb5d4f37566dc959a5299e27b317fe8e2bf608daa5462f3d769db11b7505 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-secure-4.19.268-1.ph3.x86_64.rpm | size : 24M , sha256 : 
353d18305b5d99c511242e6d6e838f3d09bb8360d451f7a63b70f3e2ba227793 , build time : Sat, 17 Dec 2022 05:12:33 UTC
  
linux-secure-devel-4.19.268-1.ph3.x86_64.rpm | size : 13M , sha256 : 
0164b8b2645cf12f76c9f310a9b0ea5c4becf5867d6f7f6b150ef6d05abb9ee9 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
88e6d85463339679505e95fde4acd907831dbc1f2496e09cc3bb8ef493816fe4 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-hmacgen-4.19.268-1.ph3.x86_64.rpm | size : 36K , sha256 : 
71cb006ab5cf9591bcc3b296cca8e72db65f25d107b83ef22a6f3c38bac2c151 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-lkcm-4.19.268-1.ph3.x86_64.rpm | size : 36K , sha256 : 
4e273a1819623111ab98f6314900453e7354878899abe8e33c99fa3fb97297a3 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-tools-4.19.268-2.ph3.x86_64.rpm | size : 9.8M , sha256 : 
55390719a4e9836446e188ad88cc6db68594a3e6f4c9de98f09cc372a8564c1a , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-4.19.268-2.ph3.x86_64.rpm | size : 23M , sha256 : f2e581cdabfd252d6465d9f6bb25579a51712b03821c2e6605bab05f97f04b2a
 , build time : Sat, 17 Dec 2022 05:12:39 UTC
  
linux-api-headers-4.19.268-1.ph3.noarch.rpm | size : 1.4M , sha256 : 
b85f0c906783a4ade9af15e29595893898e30890ee26f4f20ba836d492675929 , build time : Sat, 17 Dec 2022 02:24:18 UTC
  
linux-aws-4.19.268-1.ph3.x86_64.rpm | size : 17M , sha256 : 
012dfcacd8cb9bb506a159a84dd80f063bb03f766b99e66f40e0173952a54063 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-devel-4.19.268-1.ph3.x86_64.rpm | size : 17M , sha256 : 
868cfc37aed421e7b80b156761d59c15b3a1ea9b90bd4cf3b1ea383fdc33bd3a , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
9f9a76fa7979d98a8f37a58a908fd76180d6694801716372f69f3a623193eb97 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-drivers-gpu-4.19.268-1.ph3.x86_64.rpm | size : 1.6M , sha256 : 
b71f3e3fa93cf4cf9235ef92a4546df3eb23d5c64626c9f084e50e077abbc683 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-hmacgen-4.19.268-1.ph3.x86_64.rpm | size : 28K , sha256 : 
1dd152009c553f1f5b51c99261e515bfc8cc1ed0760719e2934c41d8d12fbba5 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-oprofile-4.19.268-1.ph3.x86_64.rpm | size : 44K , sha256 : 
3876e88e9421d8a477800f2d2ebdf72c49de4c21cc30887f772b11c923774a60 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-sound-4.19.268-1.ph3.x86_64.rpm | size : 260K , sha256 : 
4159f3cc4bff2de843b401b2ce144fa5a5aa15d66281727b5da1f2c6c251d606 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-devel-4.19.268-2.ph3.x86_64.rpm | size : 13M , sha256 : 
e123735223790f38442f9eec9ad5f9c51ea6af51efd484f9ba751276fdb20637 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-docs-4.19.268-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
3701e1cb06530623b5d8e19e30b5be8d12cfa0b601f8d29b8415c89c1f69dd23 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-drivers-gpu-4.19.268-2.ph3.x86_64.rpm | size : 1.6M , sha256 : 
1064783dc0101a5a6cc21ed636bcec3a16a8f9341d0a73916d898d1201cfa071 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-drivers-intel-sgx-4.19.268-2.ph3.x86_64.rpm | size : 56K , sha256 : 
92ad0fccb086afd18a1211c5133dc27d4ef98ee675d205249fd19762c6fdd2fb , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-drivers-sound-4.19.268-2.ph3.x86_64.rpm | size : 568K , sha256 : 
6095b638c30491fb3ca5d151f1e459ad614fe94c0b5dffc85a5b35025bded62c , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-esx-4.19.268-2.ph3.x86_64.rpm | size : 11M , sha256 : 
d5db19c5d61e7fc4056e1b37e965559d2d31b506b36cd1b4512b79957379bc37 , build time : Sat, 17 Dec 2022 05:16:35 UTC
  
linux-esx-devel-4.19.268-2.ph3.x86_64.rpm | size : 13M , sha256 : 
82abc9616f2b3249546f1dbce09b8f27ad15a65c7d388c63d6ff17132e4bcd94 , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-docs-4.19.268-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
a88ad86c9188723aa13f55979855cd7e31fdcd9262cabc0f3370557713cbb94e , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-hmacgen-4.19.268-2.ph3.x86_64.rpm | size : 48K , sha256 : 
3824284d17a5f16adbf6dd9cb65992ffeedaf4041d6f9c818adf3bfb65caa0f4 , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-hmacgen-4.19.268-2.ph3.x86_64.rpm | size : 48K , sha256 : 
3990fe201dd3513bd869cb7a98c8b50c62833abd91efcaa94f2d164fb44881a2 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-oprofile-4.19.268-2.ph3.x86_64.rpm | size : 64K , sha256 : 
fd94cf8637c1c24edd1e8485d1abb49c2b4dfdc96068ff43b2d555a565ea4d32 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-python3-perf-4.19.268-2.ph3.x86_64.rpm | size : 168K , sha256 : 
26e4634edb0b0cf4f84d6b1794027e1c08feb3781148cd1af054a33c2b920fdb , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-rt-4.19.268-1.ph3.x86_64.rpm | size : 21M , sha256 : 
40d52a9b7dd49104fc3dac4192c6e79eee7ad10751257cd033fc66422a724e1e , build time : Sat, 17 Dec 2022 05:12:41 UTC
  
linux-rt-devel-4.19.268-1.ph3.x86_64.rpm | size : 13M , sha256 : 
e24cae5b0dbbdcf72aecc1174e02840a45492a8b5e08fdb16305689664b40694 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
07180fe85c905a8a15aafbfcf8ecb6868c9902b3bc70997a6b33ecc6ae93f4ea , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
622b00073e71c6217a46edcbb4d205bfa594d2c64d85a7c9f60ab3d1d2ea886a , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
c75f5e0dc03dd569fdba2a3ca775744151419cca0f8535892458e98e26b8fae8 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.268-1.ph3.x86_64.rpm | size : 76K , sha256 : 
62cdd55fe0734d9e60a163f81f52cd27d1a383b27e03395c91f294febd8351eb , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
d3f9e7691296a67f0f2d9ff5e115d8be48c4c63fe7c6fe6577881a96cad2a19f , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
8f2c5af319e538407794e8cc70ce65cc405150d71854eb31ef131641227f13a0 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.268-1.ph3.x86_64.rpm | size : 340K , sha256 : 
e4a9dd0e99df8c44eab84370d4c1ece4e66484468bca0bc4102e09e0ff1931c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.268-1.ph3.x86_64.rpm | size : 368K , sha256 : 
2000116445626237f1822fac6e4d41c6a8884a68868f2d58cb44306a223d32c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.268-1.ph3.x86_64.rpm | size : 376K , sha256 : 
ceffbb5d4f37566dc959a5299e27b317fe8e2bf608daa5462f3d769db11b7505 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-secure-4.19.268-1.ph3.x86_64.rpm | size : 24M , sha256 : 
353d18305b5d99c511242e6d6e838f3d09bb8360d451f7a63b70f3e2ba227793 , build time : Sat, 17 Dec 2022 05:12:33 UTC
  
linux-secure-devel-4.19.268-1.ph3.x86_64.rpm | size : 13M , sha256 : 
0164b8b2645cf12f76c9f310a9b0ea5c4becf5867d6f7f6b150ef6d05abb9ee9 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
88e6d85463339679505e95fde4acd907831dbc1f2496e09cc3bb8ef493816fe4 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-hmacgen-4.19.268-1.ph3.x86_64.rpm | size : 36K , sha256 : 
71cb006ab5cf9591bcc3b296cca8e72db65f25d107b83ef22a6f3c38bac2c151 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-lkcm-4.19.268-1.ph3.x86_64.rpm | size : 36K , sha256 : 
4e273a1819623111ab98f6314900453e7354878899abe8e33c99fa3fb97297a3 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-tools-4.19.268-2.ph3.x86_64.rpm | size : 9.8M , sha256 : 
55390719a4e9836446e188ad88cc6db68594a3e6f4c9de98f09cc372a8564c1a , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-4.19.268-2.ph3.x86_64.rpm | size : 23M , sha256 : f2e581cdabfd252d6465d9f6bb25579a51712b03821c2e6605bab05f97f04b2a
 , build time : Sat, 17 Dec 2022 05:12:39 UTC
  
linux-api-headers-4.19.268-1.ph3.noarch.rpm | size : 1.4M , sha256 : 
b85f0c906783a4ade9af15e29595893898e30890ee26f4f20ba836d492675929 , build time : Sat, 17 Dec 2022 02:24:18 UTC
  
linux-aws-4.19.268-1.ph3.x86_64.rpm | size : 17M , sha256 : 
012dfcacd8cb9bb506a159a84dd80f063bb03f766b99e66f40e0173952a54063 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-devel-4.19.268-1.ph3.x86_64.rpm | size : 17M , sha256 : 
868cfc37aed421e7b80b156761d59c15b3a1ea9b90bd4cf3b1ea383fdc33bd3a , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
9f9a76fa7979d98a8f37a58a908fd76180d6694801716372f69f3a623193eb97 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-drivers-gpu-4.19.268-1.ph3.x86_64.rpm | size : 1.6M , sha256 : 
b71f3e3fa93cf4cf9235ef92a4546df3eb23d5c64626c9f084e50e077abbc683 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-hmacgen-4.19.268-1.ph3.x86_64.rpm | size : 28K , sha256 : 
1dd152009c553f1f5b51c99261e515bfc8cc1ed0760719e2934c41d8d12fbba5 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-oprofile-4.19.268-1.ph3.x86_64.rpm | size : 44K , sha256 : 
3876e88e9421d8a477800f2d2ebdf72c49de4c21cc30887f772b11c923774a60 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-sound-4.19.268-1.ph3.x86_64.rpm | size : 260K , sha256 : 
4159f3cc4bff2de843b401b2ce144fa5a5aa15d66281727b5da1f2c6c251d606 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-devel-4.19.268-2.ph3.x86_64.rpm | size : 13M , sha256 : 
e123735223790f38442f9eec9ad5f9c51ea6af51efd484f9ba751276fdb20637 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-docs-4.19.268-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
3701e1cb06530623b5d8e19e30b5be8d12cfa0b601f8d29b8415c89c1f69dd23 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-drivers-gpu-4.19.268-2.ph3.x86_64.rpm | size : 1.6M , sha256 : 
1064783dc0101a5a6cc21ed636bcec3a16a8f9341d0a73916d898d1201cfa071 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-drivers-intel-sgx-4.19.268-2.ph3.x86_64.rpm | size : 56K , sha256 : 
92ad0fccb086afd18a1211c5133dc27d4ef98ee675d205249fd19762c6fdd2fb , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-drivers-sound-4.19.268-2.ph3.x86_64.rpm | size : 568K , sha256 : 
6095b638c30491fb3ca5d151f1e459ad614fe94c0b5dffc85a5b35025bded62c , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-esx-4.19.268-2.ph3.x86_64.rpm | size : 11M , sha256 : 
d5db19c5d61e7fc4056e1b37e965559d2d31b506b36cd1b4512b79957379bc37 , build time : Sat, 17 Dec 2022 05:16:35 UTC
  
linux-esx-devel-4.19.268-2.ph3.x86_64.rpm | size : 13M , sha256 : 
82abc9616f2b3249546f1dbce09b8f27ad15a65c7d388c63d6ff17132e4bcd94 , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-docs-4.19.268-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
a88ad86c9188723aa13f55979855cd7e31fdcd9262cabc0f3370557713cbb94e , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-hmacgen-4.19.268-2.ph3.x86_64.rpm | size : 48K , sha256 : 
3824284d17a5f16adbf6dd9cb65992ffeedaf4041d6f9c818adf3bfb65caa0f4 , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-hmacgen-4.19.268-2.ph3.x86_64.rpm | size : 48K , sha256 : 
3990fe201dd3513bd869cb7a98c8b50c62833abd91efcaa94f2d164fb44881a2 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-oprofile-4.19.268-2.ph3.x86_64.rpm | size : 64K , sha256 : 
fd94cf8637c1c24edd1e8485d1abb49c2b4dfdc96068ff43b2d555a565ea4d32 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-python3-perf-4.19.268-2.ph3.x86_64.rpm | size : 168K , sha256 : 
26e4634edb0b0cf4f84d6b1794027e1c08feb3781148cd1af054a33c2b920fdb , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-rt-4.19.268-1.ph3.x86_64.rpm | size : 21M , sha256 : 
40d52a9b7dd49104fc3dac4192c6e79eee7ad10751257cd033fc66422a724e1e , build time : Sat, 17 Dec 2022 05:12:41 UTC
  
linux-rt-devel-4.19.268-1.ph3.x86_64.rpm | size : 13M , sha256 : 
e24cae5b0dbbdcf72aecc1174e02840a45492a8b5e08fdb16305689664b40694 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
07180fe85c905a8a15aafbfcf8ecb6868c9902b3bc70997a6b33ecc6ae93f4ea , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
622b00073e71c6217a46edcbb4d205bfa594d2c64d85a7c9f60ab3d1d2ea886a , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
c75f5e0dc03dd569fdba2a3ca775744151419cca0f8535892458e98e26b8fae8 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.268-1.ph3.x86_64.rpm | size : 76K , sha256 : 
62cdd55fe0734d9e60a163f81f52cd27d1a383b27e03395c91f294febd8351eb , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
d3f9e7691296a67f0f2d9ff5e115d8be48c4c63fe7c6fe6577881a96cad2a19f , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
8f2c5af319e538407794e8cc70ce65cc405150d71854eb31ef131641227f13a0 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.268-1.ph3.x86_64.rpm | size : 340K , sha256 : 
e4a9dd0e99df8c44eab84370d4c1ece4e66484468bca0bc4102e09e0ff1931c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.268-1.ph3.x86_64.rpm | size : 368K , sha256 : 
2000116445626237f1822fac6e4d41c6a8884a68868f2d58cb44306a223d32c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.268-1.ph3.x86_64.rpm | size : 376K , sha256 : 
ceffbb5d4f37566dc959a5299e27b317fe8e2bf608daa5462f3d769db11b7505 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-secure-4.19.268-1.ph3.x86_64.rpm | size : 24M , sha256 : 
353d18305b5d99c511242e6d6e838f3d09bb8360d451f7a63b70f3e2ba227793 , build time : Sat, 17 Dec 2022 05:12:33 UTC
  
linux-secure-devel-4.19.268-1.ph3.x86_64.rpm | size : 13M , sha256 : 
0164b8b2645cf12f76c9f310a9b0ea5c4becf5867d6f7f6b150ef6d05abb9ee9 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
88e6d85463339679505e95fde4acd907831dbc1f2496e09cc3bb8ef493816fe4 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-hmacgen-4.19.268-1.ph3.x86_64.rpm | size : 36K , sha256 : 
71cb006ab5cf9591bcc3b296cca8e72db65f25d107b83ef22a6f3c38bac2c151 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-lkcm-4.19.268-1.ph3.x86_64.rpm | size : 36K , sha256 : 
4e273a1819623111ab98f6314900453e7354878899abe8e33c99fa3fb97297a3 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-tools-4.19.268-2.ph3.x86_64.rpm | size : 9.8M , sha256 : 
55390719a4e9836446e188ad88cc6db68594a3e6f4c9de98f09cc372a8564c1a , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-4.19.268-2.ph3.x86_64.rpm | size : 23M , sha256 : f2e581cdabfd252d6465d9f6bb25579a51712b03821c2e6605bab05f97f04b2a
 , build time : Sat, 17 Dec 2022 05:12:39 UTC
  
linux-api-headers-4.19.268-1.ph3.noarch.rpm | size : 1.4M , sha256 : 
b85f0c906783a4ade9af15e29595893898e30890ee26f4f20ba836d492675929 , build time : Sat, 17 Dec 2022 02:24:18 UTC
  
linux-aws-4.19.268-1.ph3.x86_64.rpm | size : 17M , sha256 : 
012dfcacd8cb9bb506a159a84dd80f063bb03f766b99e66f40e0173952a54063 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-devel-4.19.268-1.ph3.x86_64.rpm | size : 17M , sha256 : 
868cfc37aed421e7b80b156761d59c15b3a1ea9b90bd4cf3b1ea383fdc33bd3a , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
9f9a76fa7979d98a8f37a58a908fd76180d6694801716372f69f3a623193eb97 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-drivers-gpu-4.19.268-1.ph3.x86_64.rpm | size : 1.6M , sha256 : 
b71f3e3fa93cf4cf9235ef92a4546df3eb23d5c64626c9f084e50e077abbc683 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-hmacgen-4.19.268-1.ph3.x86_64.rpm | size : 28K , sha256 : 
1dd152009c553f1f5b51c99261e515bfc8cc1ed0760719e2934c41d8d12fbba5 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-oprofile-4.19.268-1.ph3.x86_64.rpm | size : 44K , sha256 : 
3876e88e9421d8a477800f2d2ebdf72c49de4c21cc30887f772b11c923774a60 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-sound-4.19.268-1.ph3.x86_64.rpm | size : 260K , sha256 : 
4159f3cc4bff2de843b401b2ce144fa5a5aa15d66281727b5da1f2c6c251d606 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-devel-4.19.268-2.ph3.x86_64.rpm | size : 13M , sha256 : 
e123735223790f38442f9eec9ad5f9c51ea6af51efd484f9ba751276fdb20637 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-docs-4.19.268-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
3701e1cb06530623b5d8e19e30b5be8d12cfa0b601f8d29b8415c89c1f69dd23 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-drivers-gpu-4.19.268-2.ph3.x86_64.rpm | size : 1.6M , sha256 : 
1064783dc0101a5a6cc21ed636bcec3a16a8f9341d0a73916d898d1201cfa071 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-drivers-intel-sgx-4.19.268-2.ph3.x86_64.rpm | size : 56K , sha256 : 
92ad0fccb086afd18a1211c5133dc27d4ef98ee675d205249fd19762c6fdd2fb , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-drivers-sound-4.19.268-2.ph3.x86_64.rpm | size : 568K , sha256 : 
6095b638c30491fb3ca5d151f1e459ad614fe94c0b5dffc85a5b35025bded62c , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-esx-4.19.268-2.ph3.x86_64.rpm | size : 11M , sha256 : 
d5db19c5d61e7fc4056e1b37e965559d2d31b506b36cd1b4512b79957379bc37 , build time : Sat, 17 Dec 2022 05:16:35 UTC
  
linux-esx-devel-4.19.268-2.ph3.x86_64.rpm | size : 13M , sha256 : 
82abc9616f2b3249546f1dbce09b8f27ad15a65c7d388c63d6ff17132e4bcd94 , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-docs-4.19.268-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
a88ad86c9188723aa13f55979855cd7e31fdcd9262cabc0f3370557713cbb94e , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-hmacgen-4.19.268-2.ph3.x86_64.rpm | size : 48K , sha256 : 
3824284d17a5f16adbf6dd9cb65992ffeedaf4041d6f9c818adf3bfb65caa0f4 , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-hmacgen-4.19.268-2.ph3.x86_64.rpm | size : 48K , sha256 : 
3990fe201dd3513bd869cb7a98c8b50c62833abd91efcaa94f2d164fb44881a2 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-oprofile-4.19.268-2.ph3.x86_64.rpm | size : 64K , sha256 : 
fd94cf8637c1c24edd1e8485d1abb49c2b4dfdc96068ff43b2d555a565ea4d32 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-python3-perf-4.19.268-2.ph3.x86_64.rpm | size : 168K , sha256 : 
26e4634edb0b0cf4f84d6b1794027e1c08feb3781148cd1af054a33c2b920fdb , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-rt-4.19.268-1.ph3.x86_64.rpm | size : 21M , sha256 : 
40d52a9b7dd49104fc3dac4192c6e79eee7ad10751257cd033fc66422a724e1e , build time : Sat, 17 Dec 2022 05:12:41 UTC
  
linux-rt-devel-4.19.268-1.ph3.x86_64.rpm | size : 13M , sha256 : 
e24cae5b0dbbdcf72aecc1174e02840a45492a8b5e08fdb16305689664b40694 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
07180fe85c905a8a15aafbfcf8ecb6868c9902b3bc70997a6b33ecc6ae93f4ea , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
622b00073e71c6217a46edcbb4d205bfa594d2c64d85a7c9f60ab3d1d2ea886a , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
c75f5e0dc03dd569fdba2a3ca775744151419cca0f8535892458e98e26b8fae8 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.268-1.ph3.x86_64.rpm | size : 76K , sha256 : 
62cdd55fe0734d9e60a163f81f52cd27d1a383b27e03395c91f294febd8351eb , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
d3f9e7691296a67f0f2d9ff5e115d8be48c4c63fe7c6fe6577881a96cad2a19f , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
8f2c5af319e538407794e8cc70ce65cc405150d71854eb31ef131641227f13a0 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.268-1.ph3.x86_64.rpm | size : 340K , sha256 : 
e4a9dd0e99df8c44eab84370d4c1ece4e66484468bca0bc4102e09e0ff1931c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.268-1.ph3.x86_64.rpm | size : 368K , sha256 : 
2000116445626237f1822fac6e4d41c6a8884a68868f2d58cb44306a223d32c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.268-1.ph3.x86_64.rpm | size : 376K , sha256 : 
ceffbb5d4f37566dc959a5299e27b317fe8e2bf608daa5462f3d769db11b7505 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-secure-4.19.268-1.ph3.x86_64.rpm | size : 24M , sha256 : 
353d18305b5d99c511242e6d6e838f3d09bb8360d451f7a63b70f3e2ba227793 , build time : Sat, 17 Dec 2022 05:12:33 UTC
  
linux-secure-devel-4.19.268-1.ph3.x86_64.rpm | size : 13M , sha256 : 
0164b8b2645cf12f76c9f310a9b0ea5c4becf5867d6f7f6b150ef6d05abb9ee9 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
88e6d85463339679505e95fde4acd907831dbc1f2496e09cc3bb8ef493816fe4 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-hmacgen-4.19.268-1.ph3.x86_64.rpm | size : 36K , sha256 : 
71cb006ab5cf9591bcc3b296cca8e72db65f25d107b83ef22a6f3c38bac2c151 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-lkcm-4.19.268-1.ph3.x86_64.rpm | size : 36K , sha256 : 
4e273a1819623111ab98f6314900453e7354878899abe8e33c99fa3fb97297a3 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-tools-4.19.268-2.ph3.x86_64.rpm | size : 9.8M , sha256 : 
55390719a4e9836446e188ad88cc6db68594a3e6f4c9de98f09cc372a8564c1a , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-4.19.268-2.ph3.x86_64.rpm | size : 23M , sha256 : f2e581cdabfd252d6465d9f6bb25579a51712b03821c2e6605bab05f97f04b2a
 , build time : Sat, 17 Dec 2022 05:12:39 UTC
  
linux-api-headers-4.19.268-1.ph3.noarch.rpm | size : 1.4M , sha256 : 
b85f0c906783a4ade9af15e29595893898e30890ee26f4f20ba836d492675929 , build time : Sat, 17 Dec 2022 02:24:18 UTC
  
linux-aws-4.19.268-1.ph3.x86_64.rpm | size : 17M , sha256 : 
012dfcacd8cb9bb506a159a84dd80f063bb03f766b99e66f40e0173952a54063 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-devel-4.19.268-1.ph3.x86_64.rpm | size : 17M , sha256 : 
868cfc37aed421e7b80b156761d59c15b3a1ea9b90bd4cf3b1ea383fdc33bd3a , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
9f9a76fa7979d98a8f37a58a908fd76180d6694801716372f69f3a623193eb97 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-drivers-gpu-4.19.268-1.ph3.x86_64.rpm | size : 1.6M , sha256 : 
b71f3e3fa93cf4cf9235ef92a4546df3eb23d5c64626c9f084e50e077abbc683 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-hmacgen-4.19.268-1.ph3.x86_64.rpm | size : 28K , sha256 : 
1dd152009c553f1f5b51c99261e515bfc8cc1ed0760719e2934c41d8d12fbba5 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-oprofile-4.19.268-1.ph3.x86_64.rpm | size : 44K , sha256 : 
3876e88e9421d8a477800f2d2ebdf72c49de4c21cc30887f772b11c923774a60 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-sound-4.19.268-1.ph3.x86_64.rpm | size : 260K , sha256 : 
4159f3cc4bff2de843b401b2ce144fa5a5aa15d66281727b5da1f2c6c251d606 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-devel-4.19.268-2.ph3.x86_64.rpm | size : 13M , sha256 : 
e123735223790f38442f9eec9ad5f9c51ea6af51efd484f9ba751276fdb20637 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-docs-4.19.268-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
3701e1cb06530623b5d8e19e30b5be8d12cfa0b601f8d29b8415c89c1f69dd23 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-drivers-gpu-4.19.268-2.ph3.x86_64.rpm | size : 1.6M , sha256 : 
1064783dc0101a5a6cc21ed636bcec3a16a8f9341d0a73916d898d1201cfa071 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-drivers-intel-sgx-4.19.268-2.ph3.x86_64.rpm | size : 56K , sha256 : 
92ad0fccb086afd18a1211c5133dc27d4ef98ee675d205249fd19762c6fdd2fb , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-drivers-sound-4.19.268-2.ph3.x86_64.rpm | size : 568K , sha256 : 
6095b638c30491fb3ca5d151f1e459ad614fe94c0b5dffc85a5b35025bded62c , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-esx-4.19.268-2.ph3.x86_64.rpm | size : 11M , sha256 : 
d5db19c5d61e7fc4056e1b37e965559d2d31b506b36cd1b4512b79957379bc37 , build time : Sat, 17 Dec 2022 05:16:35 UTC
  
linux-esx-devel-4.19.268-2.ph3.x86_64.rpm | size : 13M , sha256 : 
82abc9616f2b3249546f1dbce09b8f27ad15a65c7d388c63d6ff17132e4bcd94 , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-docs-4.19.268-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
a88ad86c9188723aa13f55979855cd7e31fdcd9262cabc0f3370557713cbb94e , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-hmacgen-4.19.268-2.ph3.x86_64.rpm | size : 48K , sha256 : 
3824284d17a5f16adbf6dd9cb65992ffeedaf4041d6f9c818adf3bfb65caa0f4 , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-hmacgen-4.19.268-2.ph3.x86_64.rpm | size : 48K , sha256 : 
3990fe201dd3513bd869cb7a98c8b50c62833abd91efcaa94f2d164fb44881a2 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-oprofile-4.19.268-2.ph3.x86_64.rpm | size : 64K , sha256 : 
fd94cf8637c1c24edd1e8485d1abb49c2b4dfdc96068ff43b2d555a565ea4d32 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-python3-perf-4.19.268-2.ph3.x86_64.rpm | size : 168K , sha256 : 
26e4634edb0b0cf4f84d6b1794027e1c08feb3781148cd1af054a33c2b920fdb , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-rt-4.19.268-1.ph3.x86_64.rpm | size : 21M , sha256 : 
40d52a9b7dd49104fc3dac4192c6e79eee7ad10751257cd033fc66422a724e1e , build time : Sat, 17 Dec 2022 05:12:41 UTC
  
linux-rt-devel-4.19.268-1.ph3.x86_64.rpm | size : 13M , sha256 : 
e24cae5b0dbbdcf72aecc1174e02840a45492a8b5e08fdb16305689664b40694 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
07180fe85c905a8a15aafbfcf8ecb6868c9902b3bc70997a6b33ecc6ae93f4ea , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
622b00073e71c6217a46edcbb4d205bfa594d2c64d85a7c9f60ab3d1d2ea886a , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
c75f5e0dc03dd569fdba2a3ca775744151419cca0f8535892458e98e26b8fae8 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.268-1.ph3.x86_64.rpm | size : 76K , sha256 : 
62cdd55fe0734d9e60a163f81f52cd27d1a383b27e03395c91f294febd8351eb , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
d3f9e7691296a67f0f2d9ff5e115d8be48c4c63fe7c6fe6577881a96cad2a19f , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
8f2c5af319e538407794e8cc70ce65cc405150d71854eb31ef131641227f13a0 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.268-1.ph3.x86_64.rpm | size : 340K , sha256 : 
e4a9dd0e99df8c44eab84370d4c1ece4e66484468bca0bc4102e09e0ff1931c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.268-1.ph3.x86_64.rpm | size : 368K , sha256 : 
2000116445626237f1822fac6e4d41c6a8884a68868f2d58cb44306a223d32c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.268-1.ph3.x86_64.rpm | size : 376K , sha256 : 
ceffbb5d4f37566dc959a5299e27b317fe8e2bf608daa5462f3d769db11b7505 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-secure-4.19.268-1.ph3.x86_64.rpm | size : 24M , sha256 : 
353d18305b5d99c511242e6d6e838f3d09bb8360d451f7a63b70f3e2ba227793 , build time : Sat, 17 Dec 2022 05:12:33 UTC
  
linux-secure-devel-4.19.268-1.ph3.x86_64.rpm | size : 13M , sha256 : 
0164b8b2645cf12f76c9f310a9b0ea5c4becf5867d6f7f6b150ef6d05abb9ee9 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
88e6d85463339679505e95fde4acd907831dbc1f2496e09cc3bb8ef493816fe4 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-hmacgen-4.19.268-1.ph3.x86_64.rpm | size : 36K , sha256 : 
71cb006ab5cf9591bcc3b296cca8e72db65f25d107b83ef22a6f3c38bac2c151 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-lkcm-4.19.268-1.ph3.x86_64.rpm | size : 36K , sha256 : 
4e273a1819623111ab98f6314900453e7354878899abe8e33c99fa3fb97297a3 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-tools-4.19.268-2.ph3.x86_64.rpm | size : 9.8M , sha256 : 
55390719a4e9836446e188ad88cc6db68594a3e6f4c9de98f09cc372a8564c1a , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-4.19.268-2.ph3.x86_64.rpm | size : 23M , sha256 : f2e581cdabfd252d6465d9f6bb25579a51712b03821c2e6605bab05f97f04b2a
 , build time : Sat, 17 Dec 2022 05:12:39 UTC
  
linux-api-headers-4.19.268-1.ph3.noarch.rpm | size : 1.4M , sha256 : 
b85f0c906783a4ade9af15e29595893898e30890ee26f4f20ba836d492675929 , build time : Sat, 17 Dec 2022 02:24:18 UTC
  
linux-aws-4.19.268-1.ph3.x86_64.rpm | size : 17M , sha256 : 
012dfcacd8cb9bb506a159a84dd80f063bb03f766b99e66f40e0173952a54063 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-devel-4.19.268-1.ph3.x86_64.rpm | size : 17M , sha256 : 
868cfc37aed421e7b80b156761d59c15b3a1ea9b90bd4cf3b1ea383fdc33bd3a , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
9f9a76fa7979d98a8f37a58a908fd76180d6694801716372f69f3a623193eb97 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-drivers-gpu-4.19.268-1.ph3.x86_64.rpm | size : 1.6M , sha256 : 
b71f3e3fa93cf4cf9235ef92a4546df3eb23d5c64626c9f084e50e077abbc683 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-hmacgen-4.19.268-1.ph3.x86_64.rpm | size : 28K , sha256 : 
1dd152009c553f1f5b51c99261e515bfc8cc1ed0760719e2934c41d8d12fbba5 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-oprofile-4.19.268-1.ph3.x86_64.rpm | size : 44K , sha256 : 
3876e88e9421d8a477800f2d2ebdf72c49de4c21cc30887f772b11c923774a60 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-sound-4.19.268-1.ph3.x86_64.rpm | size : 260K , sha256 : 
4159f3cc4bff2de843b401b2ce144fa5a5aa15d66281727b5da1f2c6c251d606 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-devel-4.19.268-2.ph3.x86_64.rpm | size : 13M , sha256 : 
e123735223790f38442f9eec9ad5f9c51ea6af51efd484f9ba751276fdb20637 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-docs-4.19.268-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
3701e1cb06530623b5d8e19e30b5be8d12cfa0b601f8d29b8415c89c1f69dd23 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-drivers-gpu-4.19.268-2.ph3.x86_64.rpm | size : 1.6M , sha256 : 
1064783dc0101a5a6cc21ed636bcec3a16a8f9341d0a73916d898d1201cfa071 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-drivers-intel-sgx-4.19.268-2.ph3.x86_64.rpm | size : 56K , sha256 : 
92ad0fccb086afd18a1211c5133dc27d4ef98ee675d205249fd19762c6fdd2fb , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-drivers-sound-4.19.268-2.ph3.x86_64.rpm | size : 568K , sha256 : 
6095b638c30491fb3ca5d151f1e459ad614fe94c0b5dffc85a5b35025bded62c , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-esx-4.19.268-2.ph3.x86_64.rpm | size : 11M , sha256 : 
d5db19c5d61e7fc4056e1b37e965559d2d31b506b36cd1b4512b79957379bc37 , build time : Sat, 17 Dec 2022 05:16:35 UTC
  
linux-esx-devel-4.19.268-2.ph3.x86_64.rpm | size : 13M , sha256 : 
82abc9616f2b3249546f1dbce09b8f27ad15a65c7d388c63d6ff17132e4bcd94 , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-docs-4.19.268-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
a88ad86c9188723aa13f55979855cd7e31fdcd9262cabc0f3370557713cbb94e , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-hmacgen-4.19.268-2.ph3.x86_64.rpm | size : 48K , sha256 : 
3824284d17a5f16adbf6dd9cb65992ffeedaf4041d6f9c818adf3bfb65caa0f4 , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-hmacgen-4.19.268-2.ph3.x86_64.rpm | size : 48K , sha256 : 
3990fe201dd3513bd869cb7a98c8b50c62833abd91efcaa94f2d164fb44881a2 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-oprofile-4.19.268-2.ph3.x86_64.rpm | size : 64K , sha256 : 
fd94cf8637c1c24edd1e8485d1abb49c2b4dfdc96068ff43b2d555a565ea4d32 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-python3-perf-4.19.268-2.ph3.x86_64.rpm | size : 168K , sha256 : 
26e4634edb0b0cf4f84d6b1794027e1c08feb3781148cd1af054a33c2b920fdb , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-rt-4.19.268-1.ph3.x86_64.rpm | size : 21M , sha256 : 
40d52a9b7dd49104fc3dac4192c6e79eee7ad10751257cd033fc66422a724e1e , build time : Sat, 17 Dec 2022 05:12:41 UTC
  
linux-rt-devel-4.19.268-1.ph3.x86_64.rpm | size : 13M , sha256 : 
e24cae5b0dbbdcf72aecc1174e02840a45492a8b5e08fdb16305689664b40694 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
07180fe85c905a8a15aafbfcf8ecb6868c9902b3bc70997a6b33ecc6ae93f4ea , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
622b00073e71c6217a46edcbb4d205bfa594d2c64d85a7c9f60ab3d1d2ea886a , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
c75f5e0dc03dd569fdba2a3ca775744151419cca0f8535892458e98e26b8fae8 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.268-1.ph3.x86_64.rpm | size : 76K , sha256 : 
62cdd55fe0734d9e60a163f81f52cd27d1a383b27e03395c91f294febd8351eb , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
d3f9e7691296a67f0f2d9ff5e115d8be48c4c63fe7c6fe6577881a96cad2a19f , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
8f2c5af319e538407794e8cc70ce65cc405150d71854eb31ef131641227f13a0 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.268-1.ph3.x86_64.rpm | size : 340K , sha256 : 
e4a9dd0e99df8c44eab84370d4c1ece4e66484468bca0bc4102e09e0ff1931c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.268-1.ph3.x86_64.rpm | size : 368K , sha256 : 
2000116445626237f1822fac6e4d41c6a8884a68868f2d58cb44306a223d32c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.268-1.ph3.x86_64.rpm | size : 376K , sha256 : 
ceffbb5d4f37566dc959a5299e27b317fe8e2bf608daa5462f3d769db11b7505 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-secure-4.19.268-1.ph3.x86_64.rpm | size : 24M , sha256 : 
353d18305b5d99c511242e6d6e838f3d09bb8360d451f7a63b70f3e2ba227793 , build time : Sat, 17 Dec 2022 05:12:33 UTC
  
linux-secure-devel-4.19.268-1.ph3.x86_64.rpm | size : 13M , sha256 : 
0164b8b2645cf12f76c9f310a9b0ea5c4becf5867d6f7f6b150ef6d05abb9ee9 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
88e6d85463339679505e95fde4acd907831dbc1f2496e09cc3bb8ef493816fe4 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-hmacgen-4.19.268-1.ph3.x86_64.rpm | size : 36K , sha256 : 
71cb006ab5cf9591bcc3b296cca8e72db65f25d107b83ef22a6f3c38bac2c151 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-lkcm-4.19.268-1.ph3.x86_64.rpm | size : 36K , sha256 : 
4e273a1819623111ab98f6314900453e7354878899abe8e33c99fa3fb97297a3 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-tools-4.19.268-2.ph3.x86_64.rpm | size : 9.8M , sha256 : 
55390719a4e9836446e188ad88cc6db68594a3e6f4c9de98f09cc372a8564c1a , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-4.19.268-2.ph3.x86_64.rpm | size : 23M , sha256 : f2e581cdabfd252d6465d9f6bb25579a51712b03821c2e6605bab05f97f04b2a
 , build time : Sat, 17 Dec 2022 05:12:39 UTC
  
linux-api-headers-4.19.268-1.ph3.noarch.rpm | size : 1.4M , sha256 : 
b85f0c906783a4ade9af15e29595893898e30890ee26f4f20ba836d492675929 , build time : Sat, 17 Dec 2022 02:24:18 UTC
  
linux-aws-4.19.268-1.ph3.x86_64.rpm | size : 17M , sha256 : 
012dfcacd8cb9bb506a159a84dd80f063bb03f766b99e66f40e0173952a54063 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-devel-4.19.268-1.ph3.x86_64.rpm | size : 17M , sha256 : 
868cfc37aed421e7b80b156761d59c15b3a1ea9b90bd4cf3b1ea383fdc33bd3a , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
9f9a76fa7979d98a8f37a58a908fd76180d6694801716372f69f3a623193eb97 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-drivers-gpu-4.19.268-1.ph3.x86_64.rpm | size : 1.6M , sha256 : 
b71f3e3fa93cf4cf9235ef92a4546df3eb23d5c64626c9f084e50e077abbc683 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-hmacgen-4.19.268-1.ph3.x86_64.rpm | size : 28K , sha256 : 
1dd152009c553f1f5b51c99261e515bfc8cc1ed0760719e2934c41d8d12fbba5 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-oprofile-4.19.268-1.ph3.x86_64.rpm | size : 44K , sha256 : 
3876e88e9421d8a477800f2d2ebdf72c49de4c21cc30887f772b11c923774a60 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-sound-4.19.268-1.ph3.x86_64.rpm | size : 260K , sha256 : 
4159f3cc4bff2de843b401b2ce144fa5a5aa15d66281727b5da1f2c6c251d606 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-devel-4.19.268-2.ph3.x86_64.rpm | size : 13M , sha256 : 
e123735223790f38442f9eec9ad5f9c51ea6af51efd484f9ba751276fdb20637 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-docs-4.19.268-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
3701e1cb06530623b5d8e19e30b5be8d12cfa0b601f8d29b8415c89c1f69dd23 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-drivers-gpu-4.19.268-2.ph3.x86_64.rpm | size : 1.6M , sha256 : 
1064783dc0101a5a6cc21ed636bcec3a16a8f9341d0a73916d898d1201cfa071 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-drivers-intel-sgx-4.19.268-2.ph3.x86_64.rpm | size : 56K , sha256 : 
92ad0fccb086afd18a1211c5133dc27d4ef98ee675d205249fd19762c6fdd2fb , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-drivers-sound-4.19.268-2.ph3.x86_64.rpm | size : 568K , sha256 : 
6095b638c30491fb3ca5d151f1e459ad614fe94c0b5dffc85a5b35025bded62c , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-esx-4.19.268-2.ph3.x86_64.rpm | size : 11M , sha256 : 
d5db19c5d61e7fc4056e1b37e965559d2d31b506b36cd1b4512b79957379bc37 , build time : Sat, 17 Dec 2022 05:16:35 UTC
  
linux-esx-devel-4.19.268-2.ph3.x86_64.rpm | size : 13M , sha256 : 
82abc9616f2b3249546f1dbce09b8f27ad15a65c7d388c63d6ff17132e4bcd94 , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-docs-4.19.268-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
a88ad86c9188723aa13f55979855cd7e31fdcd9262cabc0f3370557713cbb94e , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-hmacgen-4.19.268-2.ph3.x86_64.rpm | size : 48K , sha256 : 
3824284d17a5f16adbf6dd9cb65992ffeedaf4041d6f9c818adf3bfb65caa0f4 , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-hmacgen-4.19.268-2.ph3.x86_64.rpm | size : 48K , sha256 : 
3990fe201dd3513bd869cb7a98c8b50c62833abd91efcaa94f2d164fb44881a2 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-oprofile-4.19.268-2.ph3.x86_64.rpm | size : 64K , sha256 : 
fd94cf8637c1c24edd1e8485d1abb49c2b4dfdc96068ff43b2d555a565ea4d32 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-python3-perf-4.19.268-2.ph3.x86_64.rpm | size : 168K , sha256 : 
26e4634edb0b0cf4f84d6b1794027e1c08feb3781148cd1af054a33c2b920fdb , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-rt-4.19.268-1.ph3.x86_64.rpm | size : 21M , sha256 : 
40d52a9b7dd49104fc3dac4192c6e79eee7ad10751257cd033fc66422a724e1e , build time : Sat, 17 Dec 2022 05:12:41 UTC
  
linux-rt-devel-4.19.268-1.ph3.x86_64.rpm | size : 13M , sha256 : 
e24cae5b0dbbdcf72aecc1174e02840a45492a8b5e08fdb16305689664b40694 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
07180fe85c905a8a15aafbfcf8ecb6868c9902b3bc70997a6b33ecc6ae93f4ea , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
622b00073e71c6217a46edcbb4d205bfa594d2c64d85a7c9f60ab3d1d2ea886a , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
c75f5e0dc03dd569fdba2a3ca775744151419cca0f8535892458e98e26b8fae8 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.268-1.ph3.x86_64.rpm | size : 76K , sha256 : 
62cdd55fe0734d9e60a163f81f52cd27d1a383b27e03395c91f294febd8351eb , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
d3f9e7691296a67f0f2d9ff5e115d8be48c4c63fe7c6fe6577881a96cad2a19f , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
8f2c5af319e538407794e8cc70ce65cc405150d71854eb31ef131641227f13a0 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.268-1.ph3.x86_64.rpm | size : 340K , sha256 : 
e4a9dd0e99df8c44eab84370d4c1ece4e66484468bca0bc4102e09e0ff1931c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.268-1.ph3.x86_64.rpm | size : 368K , sha256 : 
2000116445626237f1822fac6e4d41c6a8884a68868f2d58cb44306a223d32c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.268-1.ph3.x86_64.rpm | size : 376K , sha256 : 
ceffbb5d4f37566dc959a5299e27b317fe8e2bf608daa5462f3d769db11b7505 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-secure-4.19.268-1.ph3.x86_64.rpm | size : 24M , sha256 : 
353d18305b5d99c511242e6d6e838f3d09bb8360d451f7a63b70f3e2ba227793 , build time : Sat, 17 Dec 2022 05:12:33 UTC
  
linux-secure-devel-4.19.268-1.ph3.x86_64.rpm | size : 13M , sha256 : 
0164b8b2645cf12f76c9f310a9b0ea5c4becf5867d6f7f6b150ef6d05abb9ee9 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
88e6d85463339679505e95fde4acd907831dbc1f2496e09cc3bb8ef493816fe4 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-hmacgen-4.19.268-1.ph3.x86_64.rpm | size : 36K , sha256 : 
71cb006ab5cf9591bcc3b296cca8e72db65f25d107b83ef22a6f3c38bac2c151 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-lkcm-4.19.268-1.ph3.x86_64.rpm | size : 36K , sha256 : 
4e273a1819623111ab98f6314900453e7354878899abe8e33c99fa3fb97297a3 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-tools-4.19.268-2.ph3.x86_64.rpm | size : 9.8M , sha256 : 
55390719a4e9836446e188ad88cc6db68594a3e6f4c9de98f09cc372a8564c1a , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-4.19.268-2.ph3.x86_64.rpm | size : 23M , sha256 : f2e581cdabfd252d6465d9f6bb25579a51712b03821c2e6605bab05f97f04b2a
 , build time : Sat, 17 Dec 2022 05:12:39 UTC
  
linux-api-headers-4.19.268-1.ph3.noarch.rpm | size : 1.4M , sha256 : 
b85f0c906783a4ade9af15e29595893898e30890ee26f4f20ba836d492675929 , build time : Sat, 17 Dec 2022 02:24:18 UTC
  
linux-aws-4.19.268-1.ph3.x86_64.rpm | size : 17M , sha256 : 
012dfcacd8cb9bb506a159a84dd80f063bb03f766b99e66f40e0173952a54063 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-devel-4.19.268-1.ph3.x86_64.rpm | size : 17M , sha256 : 
868cfc37aed421e7b80b156761d59c15b3a1ea9b90bd4cf3b1ea383fdc33bd3a , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
9f9a76fa7979d98a8f37a58a908fd76180d6694801716372f69f3a623193eb97 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-drivers-gpu-4.19.268-1.ph3.x86_64.rpm | size : 1.6M , sha256 : 
b71f3e3fa93cf4cf9235ef92a4546df3eb23d5c64626c9f084e50e077abbc683 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-hmacgen-4.19.268-1.ph3.x86_64.rpm | size : 28K , sha256 : 
1dd152009c553f1f5b51c99261e515bfc8cc1ed0760719e2934c41d8d12fbba5 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-oprofile-4.19.268-1.ph3.x86_64.rpm | size : 44K , sha256 : 
3876e88e9421d8a477800f2d2ebdf72c49de4c21cc30887f772b11c923774a60 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-sound-4.19.268-1.ph3.x86_64.rpm | size : 260K , sha256 : 
4159f3cc4bff2de843b401b2ce144fa5a5aa15d66281727b5da1f2c6c251d606 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-devel-4.19.268-2.ph3.x86_64.rpm | size : 13M , sha256 : 
e123735223790f38442f9eec9ad5f9c51ea6af51efd484f9ba751276fdb20637 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-docs-4.19.268-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
3701e1cb06530623b5d8e19e30b5be8d12cfa0b601f8d29b8415c89c1f69dd23 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-drivers-gpu-4.19.268-2.ph3.x86_64.rpm | size : 1.6M , sha256 : 
1064783dc0101a5a6cc21ed636bcec3a16a8f9341d0a73916d898d1201cfa071 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-drivers-intel-sgx-4.19.268-2.ph3.x86_64.rpm | size : 56K , sha256 : 
92ad0fccb086afd18a1211c5133dc27d4ef98ee675d205249fd19762c6fdd2fb , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-drivers-sound-4.19.268-2.ph3.x86_64.rpm | size : 568K , sha256 : 
6095b638c30491fb3ca5d151f1e459ad614fe94c0b5dffc85a5b35025bded62c , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-esx-4.19.268-2.ph3.x86_64.rpm | size : 11M , sha256 : 
d5db19c5d61e7fc4056e1b37e965559d2d31b506b36cd1b4512b79957379bc37 , build time : Sat, 17 Dec 2022 05:16:35 UTC
  
linux-esx-devel-4.19.268-2.ph3.x86_64.rpm | size : 13M , sha256 : 
82abc9616f2b3249546f1dbce09b8f27ad15a65c7d388c63d6ff17132e4bcd94 , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-docs-4.19.268-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
a88ad86c9188723aa13f55979855cd7e31fdcd9262cabc0f3370557713cbb94e , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-esx-hmacgen-4.19.268-2.ph3.x86_64.rpm | size : 48K , sha256 : 
3824284d17a5f16adbf6dd9cb65992ffeedaf4041d6f9c818adf3bfb65caa0f4 , build time : Sat, 17 Dec 2022 03:30:29 UTC
  
linux-hmacgen-4.19.268-2.ph3.x86_64.rpm | size : 48K , sha256 : 
3990fe201dd3513bd869cb7a98c8b50c62833abd91efcaa94f2d164fb44881a2 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-oprofile-4.19.268-2.ph3.x86_64.rpm | size : 64K , sha256 : 
fd94cf8637c1c24edd1e8485d1abb49c2b4dfdc96068ff43b2d555a565ea4d32 , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-python3-perf-4.19.268-2.ph3.x86_64.rpm | size : 168K , sha256 : 
26e4634edb0b0cf4f84d6b1794027e1c08feb3781148cd1af054a33c2b920fdb , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-rt-4.19.268-1.ph3.x86_64.rpm | size : 21M , sha256 : 
40d52a9b7dd49104fc3dac4192c6e79eee7ad10751257cd033fc66422a724e1e , build time : Sat, 17 Dec 2022 05:12:41 UTC
  
linux-rt-devel-4.19.268-1.ph3.x86_64.rpm | size : 13M , sha256 : 
e24cae5b0dbbdcf72aecc1174e02840a45492a8b5e08fdb16305689664b40694 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
07180fe85c905a8a15aafbfcf8ecb6868c9902b3bc70997a6b33ecc6ae93f4ea , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
622b00073e71c6217a46edcbb4d205bfa594d2c64d85a7c9f60ab3d1d2ea886a , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.268-1.ph3.x86_64.rpm | size : 216K , sha256 : 
c75f5e0dc03dd569fdba2a3ca775744151419cca0f8535892458e98e26b8fae8 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.268-1.ph3.x86_64.rpm | size : 76K , sha256 : 
62cdd55fe0734d9e60a163f81f52cd27d1a383b27e03395c91f294febd8351eb , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
d3f9e7691296a67f0f2d9ff5e115d8be48c4c63fe7c6fe6577881a96cad2a19f , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.268-1.ph3.x86_64.rpm | size : 88K , sha256 : 
8f2c5af319e538407794e8cc70ce65cc405150d71854eb31ef131641227f13a0 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.268-1.ph3.x86_64.rpm | size : 340K , sha256 : 
e4a9dd0e99df8c44eab84370d4c1ece4e66484468bca0bc4102e09e0ff1931c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.268-1.ph3.x86_64.rpm | size : 368K , sha256 : 
2000116445626237f1822fac6e4d41c6a8884a68868f2d58cb44306a223d32c5 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.268-1.ph3.x86_64.rpm | size : 376K , sha256 : 
ceffbb5d4f37566dc959a5299e27b317fe8e2bf608daa5462f3d769db11b7505 , build time : Sat, 17 Dec 2022 03:47:34 UTC
  
linux-secure-4.19.268-1.ph3.x86_64.rpm | size : 24M , sha256 : 
353d18305b5d99c511242e6d6e838f3d09bb8360d451f7a63b70f3e2ba227793 , build time : Sat, 17 Dec 2022 05:12:33 UTC
  
linux-secure-devel-4.19.268-1.ph3.x86_64.rpm | size : 13M , sha256 : 
0164b8b2645cf12f76c9f310a9b0ea5c4becf5867d6f7f6b150ef6d05abb9ee9 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
88e6d85463339679505e95fde4acd907831dbc1f2496e09cc3bb8ef493816fe4 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-hmacgen-4.19.268-1.ph3.x86_64.rpm | size : 36K , sha256 : 
71cb006ab5cf9591bcc3b296cca8e72db65f25d107b83ef22a6f3c38bac2c151 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-lkcm-4.19.268-1.ph3.x86_64.rpm | size : 36K , sha256 : 
4e273a1819623111ab98f6314900453e7354878899abe8e33c99fa3fb97297a3 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-tools-4.19.268-2.ph3.x86_64.rpm | size : 9.8M , sha256 : 
55390719a4e9836446e188ad88cc6db68594a3e6f4c9de98f09cc372a8564c1a , build time : Sat, 17 Dec 2022 03:48:34 UTC
  
linux-secure-4.19.268-1.ph3.x86_64.rpm | size : 24M , sha256 : 
353d18305b5d99c511242e6d6e838f3d09bb8360d451f7a63b70f3e2ba227793 , build time : Sat, 17 Dec 2022 05:12:33 UTC
  
linux-secure-devel-4.19.268-1.ph3.x86_64.rpm | size : 13M , sha256 : 
0164b8b2645cf12f76c9f310a9b0ea5c4becf5867d6f7f6b150ef6d05abb9ee9 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
88e6d85463339679505e95fde4acd907831dbc1f2496e09cc3bb8ef493816fe4 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-hmacgen-4.19.268-1.ph3.x86_64.rpm | size : 36K , sha256 : 
71cb006ab5cf9591bcc3b296cca8e72db65f25d107b83ef22a6f3c38bac2c151 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-lkcm-4.19.268-1.ph3.x86_64.rpm | size : 36K , sha256 : 
4e273a1819623111ab98f6314900453e7354878899abe8e33c99fa3fb97297a3 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-4.19.268-1.ph3.x86_64.rpm | size : 24M , sha256 : 
353d18305b5d99c511242e6d6e838f3d09bb8360d451f7a63b70f3e2ba227793 , build time : Sat, 17 Dec 2022 05:12:33 UTC
  
linux-secure-devel-4.19.268-1.ph3.x86_64.rpm | size : 13M , sha256 : 
0164b8b2645cf12f76c9f310a9b0ea5c4becf5867d6f7f6b150ef6d05abb9ee9 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
88e6d85463339679505e95fde4acd907831dbc1f2496e09cc3bb8ef493816fe4 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-hmacgen-4.19.268-1.ph3.x86_64.rpm | size : 36K , sha256 : 
71cb006ab5cf9591bcc3b296cca8e72db65f25d107b83ef22a6f3c38bac2c151 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-lkcm-4.19.268-1.ph3.x86_64.rpm | size : 36K , sha256 : 
4e273a1819623111ab98f6314900453e7354878899abe8e33c99fa3fb97297a3 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-4.19.268-1.ph3.x86_64.rpm | size : 24M , sha256 : 
353d18305b5d99c511242e6d6e838f3d09bb8360d451f7a63b70f3e2ba227793 , build time : Sat, 17 Dec 2022 05:12:33 UTC
  
linux-secure-devel-4.19.268-1.ph3.x86_64.rpm | size : 13M , sha256 : 
0164b8b2645cf12f76c9f310a9b0ea5c4becf5867d6f7f6b150ef6d05abb9ee9 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
88e6d85463339679505e95fde4acd907831dbc1f2496e09cc3bb8ef493816fe4 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-hmacgen-4.19.268-1.ph3.x86_64.rpm | size : 36K , sha256 : 
71cb006ab5cf9591bcc3b296cca8e72db65f25d107b83ef22a6f3c38bac2c151 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-lkcm-4.19.268-1.ph3.x86_64.rpm | size : 36K , sha256 : 
4e273a1819623111ab98f6314900453e7354878899abe8e33c99fa3fb97297a3 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-4.19.268-1.ph3.x86_64.rpm | size : 24M , sha256 : 
353d18305b5d99c511242e6d6e838f3d09bb8360d451f7a63b70f3e2ba227793 , build time : Sat, 17 Dec 2022 05:12:33 UTC
  
linux-secure-devel-4.19.268-1.ph3.x86_64.rpm | size : 13M , sha256 : 
0164b8b2645cf12f76c9f310a9b0ea5c4becf5867d6f7f6b150ef6d05abb9ee9 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
88e6d85463339679505e95fde4acd907831dbc1f2496e09cc3bb8ef493816fe4 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-hmacgen-4.19.268-1.ph3.x86_64.rpm | size : 36K , sha256 : 
71cb006ab5cf9591bcc3b296cca8e72db65f25d107b83ef22a6f3c38bac2c151 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-lkcm-4.19.268-1.ph3.x86_64.rpm | size : 36K , sha256 : 
4e273a1819623111ab98f6314900453e7354878899abe8e33c99fa3fb97297a3 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-4.19.268-1.ph3.x86_64.rpm | size : 24M , sha256 : 
353d18305b5d99c511242e6d6e838f3d09bb8360d451f7a63b70f3e2ba227793 , build time : Sat, 17 Dec 2022 05:12:33 UTC
  
linux-secure-devel-4.19.268-1.ph3.x86_64.rpm | size : 13M , sha256 : 
0164b8b2645cf12f76c9f310a9b0ea5c4becf5867d6f7f6b150ef6d05abb9ee9 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
88e6d85463339679505e95fde4acd907831dbc1f2496e09cc3bb8ef493816fe4 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-hmacgen-4.19.268-1.ph3.x86_64.rpm | size : 36K , sha256 : 
71cb006ab5cf9591bcc3b296cca8e72db65f25d107b83ef22a6f3c38bac2c151 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-lkcm-4.19.268-1.ph3.x86_64.rpm | size : 36K , sha256 : 
4e273a1819623111ab98f6314900453e7354878899abe8e33c99fa3fb97297a3 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-4.19.268-1.ph3.x86_64.rpm | size : 24M , sha256 : 
353d18305b5d99c511242e6d6e838f3d09bb8360d451f7a63b70f3e2ba227793 , build time : Sat, 17 Dec 2022 05:12:33 UTC
  
linux-secure-devel-4.19.268-1.ph3.x86_64.rpm | size : 13M , sha256 : 
0164b8b2645cf12f76c9f310a9b0ea5c4becf5867d6f7f6b150ef6d05abb9ee9 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
88e6d85463339679505e95fde4acd907831dbc1f2496e09cc3bb8ef493816fe4 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-hmacgen-4.19.268-1.ph3.x86_64.rpm | size : 36K , sha256 : 
71cb006ab5cf9591bcc3b296cca8e72db65f25d107b83ef22a6f3c38bac2c151 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-secure-lkcm-4.19.268-1.ph3.x86_64.rpm | size : 36K , sha256 : 
4e273a1819623111ab98f6314900453e7354878899abe8e33c99fa3fb97297a3 , build time : Sat, 17 Dec 2022 03:38:57 UTC
  
linux-aws-4.19.268-1.ph3.x86_64.rpm | size : 17M , sha256 : 
012dfcacd8cb9bb506a159a84dd80f063bb03f766b99e66f40e0173952a54063 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-devel-4.19.268-1.ph3.x86_64.rpm | size : 17M , sha256 : 
868cfc37aed421e7b80b156761d59c15b3a1ea9b90bd4cf3b1ea383fdc33bd3a , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
9f9a76fa7979d98a8f37a58a908fd76180d6694801716372f69f3a623193eb97 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-drivers-gpu-4.19.268-1.ph3.x86_64.rpm | size : 1.6M , sha256 : 
b71f3e3fa93cf4cf9235ef92a4546df3eb23d5c64626c9f084e50e077abbc683 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-hmacgen-4.19.268-1.ph3.x86_64.rpm | size : 28K , sha256 : 
1dd152009c553f1f5b51c99261e515bfc8cc1ed0760719e2934c41d8d12fbba5 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-oprofile-4.19.268-1.ph3.x86_64.rpm | size : 44K , sha256 : 
3876e88e9421d8a477800f2d2ebdf72c49de4c21cc30887f772b11c923774a60 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-sound-4.19.268-1.ph3.x86_64.rpm | size : 260K , sha256 : 
4159f3cc4bff2de843b401b2ce144fa5a5aa15d66281727b5da1f2c6c251d606 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-4.19.268-1.ph3.x86_64.rpm | size : 17M , sha256 : 
012dfcacd8cb9bb506a159a84dd80f063bb03f766b99e66f40e0173952a54063 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-devel-4.19.268-1.ph3.x86_64.rpm | size : 17M , sha256 : 
868cfc37aed421e7b80b156761d59c15b3a1ea9b90bd4cf3b1ea383fdc33bd3a , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
9f9a76fa7979d98a8f37a58a908fd76180d6694801716372f69f3a623193eb97 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-drivers-gpu-4.19.268-1.ph3.x86_64.rpm | size : 1.6M , sha256 : 
b71f3e3fa93cf4cf9235ef92a4546df3eb23d5c64626c9f084e50e077abbc683 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-hmacgen-4.19.268-1.ph3.x86_64.rpm | size : 28K , sha256 : 
1dd152009c553f1f5b51c99261e515bfc8cc1ed0760719e2934c41d8d12fbba5 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-oprofile-4.19.268-1.ph3.x86_64.rpm | size : 44K , sha256 : 
3876e88e9421d8a477800f2d2ebdf72c49de4c21cc30887f772b11c923774a60 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-sound-4.19.268-1.ph3.x86_64.rpm | size : 260K , sha256 : 
4159f3cc4bff2de843b401b2ce144fa5a5aa15d66281727b5da1f2c6c251d606 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-4.19.268-1.ph3.x86_64.rpm | size : 17M , sha256 : 
012dfcacd8cb9bb506a159a84dd80f063bb03f766b99e66f40e0173952a54063 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-devel-4.19.268-1.ph3.x86_64.rpm | size : 17M , sha256 : 
868cfc37aed421e7b80b156761d59c15b3a1ea9b90bd4cf3b1ea383fdc33bd3a , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
9f9a76fa7979d98a8f37a58a908fd76180d6694801716372f69f3a623193eb97 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-drivers-gpu-4.19.268-1.ph3.x86_64.rpm | size : 1.6M , sha256 : 
b71f3e3fa93cf4cf9235ef92a4546df3eb23d5c64626c9f084e50e077abbc683 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-hmacgen-4.19.268-1.ph3.x86_64.rpm | size : 28K , sha256 : 
1dd152009c553f1f5b51c99261e515bfc8cc1ed0760719e2934c41d8d12fbba5 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-oprofile-4.19.268-1.ph3.x86_64.rpm | size : 44K , sha256 : 
3876e88e9421d8a477800f2d2ebdf72c49de4c21cc30887f772b11c923774a60 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-sound-4.19.268-1.ph3.x86_64.rpm | size : 260K , sha256 : 
4159f3cc4bff2de843b401b2ce144fa5a5aa15d66281727b5da1f2c6c251d606 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-4.19.268-1.ph3.x86_64.rpm | size : 17M , sha256 : 
012dfcacd8cb9bb506a159a84dd80f063bb03f766b99e66f40e0173952a54063 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-devel-4.19.268-1.ph3.x86_64.rpm | size : 17M , sha256 : 
868cfc37aed421e7b80b156761d59c15b3a1ea9b90bd4cf3b1ea383fdc33bd3a , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
9f9a76fa7979d98a8f37a58a908fd76180d6694801716372f69f3a623193eb97 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-drivers-gpu-4.19.268-1.ph3.x86_64.rpm | size : 1.6M , sha256 : 
b71f3e3fa93cf4cf9235ef92a4546df3eb23d5c64626c9f084e50e077abbc683 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-hmacgen-4.19.268-1.ph3.x86_64.rpm | size : 28K , sha256 : 
1dd152009c553f1f5b51c99261e515bfc8cc1ed0760719e2934c41d8d12fbba5 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-oprofile-4.19.268-1.ph3.x86_64.rpm | size : 44K , sha256 : 
3876e88e9421d8a477800f2d2ebdf72c49de4c21cc30887f772b11c923774a60 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-sound-4.19.268-1.ph3.x86_64.rpm | size : 260K , sha256 : 
4159f3cc4bff2de843b401b2ce144fa5a5aa15d66281727b5da1f2c6c251d606 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-4.19.268-1.ph3.x86_64.rpm | size : 17M , sha256 : 
012dfcacd8cb9bb506a159a84dd80f063bb03f766b99e66f40e0173952a54063 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-devel-4.19.268-1.ph3.x86_64.rpm | size : 17M , sha256 : 
868cfc37aed421e7b80b156761d59c15b3a1ea9b90bd4cf3b1ea383fdc33bd3a , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
9f9a76fa7979d98a8f37a58a908fd76180d6694801716372f69f3a623193eb97 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-drivers-gpu-4.19.268-1.ph3.x86_64.rpm | size : 1.6M , sha256 : 
b71f3e3fa93cf4cf9235ef92a4546df3eb23d5c64626c9f084e50e077abbc683 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-hmacgen-4.19.268-1.ph3.x86_64.rpm | size : 28K , sha256 : 
1dd152009c553f1f5b51c99261e515bfc8cc1ed0760719e2934c41d8d12fbba5 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-oprofile-4.19.268-1.ph3.x86_64.rpm | size : 44K , sha256 : 
3876e88e9421d8a477800f2d2ebdf72c49de4c21cc30887f772b11c923774a60 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-sound-4.19.268-1.ph3.x86_64.rpm | size : 260K , sha256 : 
4159f3cc4bff2de843b401b2ce144fa5a5aa15d66281727b5da1f2c6c251d606 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-4.19.268-1.ph3.x86_64.rpm | size : 17M , sha256 : 
012dfcacd8cb9bb506a159a84dd80f063bb03f766b99e66f40e0173952a54063 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-devel-4.19.268-1.ph3.x86_64.rpm | size : 17M , sha256 : 
868cfc37aed421e7b80b156761d59c15b3a1ea9b90bd4cf3b1ea383fdc33bd3a , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-docs-4.19.268-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
9f9a76fa7979d98a8f37a58a908fd76180d6694801716372f69f3a623193eb97 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-drivers-gpu-4.19.268-1.ph3.x86_64.rpm | size : 1.6M , sha256 : 
b71f3e3fa93cf4cf9235ef92a4546df3eb23d5c64626c9f084e50e077abbc683 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-hmacgen-4.19.268-1.ph3.x86_64.rpm | size : 28K , sha256 : 
1dd152009c553f1f5b51c99261e515bfc8cc1ed0760719e2934c41d8d12fbba5 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-oprofile-4.19.268-1.ph3.x86_64.rpm | size : 44K , sha256 : 
3876e88e9421d8a477800f2d2ebdf72c49de4c21cc30887f772b11c923774a60 , build time : Sat, 17 Dec 2022 03:40:24 UTC
  
linux-aws-sound-4.19.268-1.ph3.x86_64.rpm | size : 260K , sha256 : 
4159f3cc4bff2de843b401b2ce144fa5a5aa15d66281727b5da1f2c6c251d606 , build time : Sat, 17 Dec 2022 03:40:24 UTC
