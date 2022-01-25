



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2020-0246
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2020-05-29
  
Affected Release: 2.0

## Details
  
Updates of ['linux-aws', 'linux-secure', 'linux-esx', 'linux', 'unbound'] packages of Photon OS have been released.
## Affected Packages

### Important
  
unbound - ['[CVE-2020-12663](https://nvd.nist.gov/vuln/detail/CVE-2020-12663)', 
'[CVE-2020-12662](https://nvd.nist.gov/vuln/detail/CVE-2020-12662)']

### Moderate
  
linux-aws - ['[CVE-2020-12769](https://nvd.nist.gov/vuln/detail/CVE-2020-12769)', 
'[CVE-2020-10751](https://nvd.nist.gov/vuln/detail/CVE-2020-10751)', 
'[CVE-2020-13143](https://nvd.nist.gov/vuln/detail/CVE-2020-13143)', 
'[CVE-2020-10690](https://nvd.nist.gov/vuln/detail/CVE-2020-10690)', 
'[CVE-2020-8992](https://nvd.nist.gov/vuln/detail/CVE-2020-8992)', 
'[CVE-2020-12770](https://nvd.nist.gov/vuln/detail/CVE-2020-12770)']
  
linux-secure - ['[CVE-2020-12769](https://nvd.nist.gov/vuln/detail/CVE-2020-12769)', 
'[CVE-2020-10751](https://nvd.nist.gov/vuln/detail/CVE-2020-10751)', 
'[CVE-2020-13143](https://nvd.nist.gov/vuln/detail/CVE-2020-13143)', 
'[CVE-2020-10690](https://nvd.nist.gov/vuln/detail/CVE-2020-10690)', 
'[CVE-2020-8992](https://nvd.nist.gov/vuln/detail/CVE-2020-8992)', 
'[CVE-2020-12770](https://nvd.nist.gov/vuln/detail/CVE-2020-12770)']
  
linux-esx - ['[CVE-2020-12769](https://nvd.nist.gov/vuln/detail/CVE-2020-12769)', 
'[CVE-2020-10751](https://nvd.nist.gov/vuln/detail/CVE-2020-10751)', 
'[CVE-2020-13143](https://nvd.nist.gov/vuln/detail/CVE-2020-13143)', 
'[CVE-2020-10690](https://nvd.nist.gov/vuln/detail/CVE-2020-10690)', 
'[CVE-2020-8992](https://nvd.nist.gov/vuln/detail/CVE-2020-8992)', 
'[CVE-2020-12770](https://nvd.nist.gov/vuln/detail/CVE-2020-12770)']
  
linux - ['[CVE-2020-12769](https://nvd.nist.gov/vuln/detail/CVE-2020-12769)', 
'[CVE-2020-10751](https://nvd.nist.gov/vuln/detail/CVE-2020-10751)', 
'[CVE-2020-13143](https://nvd.nist.gov/vuln/detail/CVE-2020-13143)', 
'[CVE-2020-10690](https://nvd.nist.gov/vuln/detail/CVE-2020-10690)', 
'[CVE-2020-8992](https://nvd.nist.gov/vuln/detail/CVE-2020-8992)', 
'[CVE-2020-12770](https://nvd.nist.gov/vuln/detail/CVE-2020-12770)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-aws', 'linux-secure', 'linux-esx', 'linux'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
linux-aws-docs-4.9.224-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
0f61860d94afe29caf5926c51d047db6c73009a10e4463fd64b0fc4a4b38fb23 , build time : Thu, 28 May 2020 21:32:24 UTC
  
linux-aws-sound-4.9.224-1.ph2.x86_64.rpm | size : 268K , sha256 : 
1838d24b8cfafc349699c7f7b25e1cfb43166bef070ef9b9473f39a517fc6964 , build time : Thu, 28 May 2020 21:32:24 UTC
  
linux-aws-devel-4.9.224-1.ph2.x86_64.rpm | size : 11M , sha256 : 
454929e34ec00676a4e1893756e9a01d3519500780714b3f905465e2dfbd0d69 , build time : Thu, 28 May 2020 21:32:24 UTC
  
linux-aws-drivers-gpu-4.9.224-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
a7172359c05a28ffe16ca96cee982503dda4a080c04aa816f3e528d215d4daeb , build time : Thu, 28 May 2020 21:32:24 UTC
  
linux-aws-4.9.224-1.ph2.x86_64.rpm | size : 17M , sha256 : 
d78575097818e209029a6073618b0a1d48d072731ca051bb00562ed1e8f9f3a1 , build time : Thu, 28 May 2020 21:32:24 UTC
  
linux-aws-oprofile-4.9.224-1.ph2.x86_64.rpm | size : 40K , sha256 : 
8226e64d042a458311fa9cfe56b7ee69d31bf94ee116749814972dd3379a1df3 , build time : Thu, 28 May 2020 21:32:24 UTC
  
linux-secure-4.9.224-1.ph2.x86_64.rpm | size : 22M , sha256 : 
06cb0306a43c3d750eac3ca7a8b8cf293acfcd4cddf133289527eefe8b6f67b3 , build time : Thu, 28 May 2020 22:36:13 UTC
  
linux-secure-devel-4.9.224-1.ph2.x86_64.rpm | size : 11M , sha256 : 
5b48b5dc62cafc5a0f467a671cfa63a9f437c239a9c659b8e2aecb17434620d3 , build time : Thu, 28 May 2020 21:27:31 UTC
  
linux-secure-docs-4.9.224-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
6fd7775f8477f3f7219c8eeda18070f0ee33ab7be0dc7dc891ceaaca4a2ff32b , build time : Thu, 28 May 2020 21:27:31 UTC
  
linux-secure-lkcm-4.9.224-1.ph2.x86_64.rpm | size : 28K , sha256 : 
e5b3f1c02dcf54471f9783f778663540aab8eb1568c78803ae6fc605457f2ae9 , build time : Thu, 28 May 2020 21:27:31 UTC
  
linux-esx-docs-4.9.224-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
99990bccd5a6dc05554a0ba295549426d9e829f17bd7d5dd78651c4a4d9b329d , build time : Thu, 28 May 2020 21:25:54 UTC
  
linux-esx-4.9.224-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
04662099c997decfc0e748ececcfd0932db88e0c4c5a51de076beb3aa9f1b759 , build time : Thu, 28 May 2020 22:35:24 UTC
  
linux-esx-devel-4.9.224-1.ph2.x86_64.rpm | size : 11M , sha256 : 
e9e1de41f1706210415b19198fc3f681242560b4a798a1247fa77efc9443f712 , build time : Thu, 28 May 2020 21:25:54 UTC
  
linux-secure-4.9.224-1.ph2.x86_64.rpm | size : 22M , sha256 : 
06cb0306a43c3d750eac3ca7a8b8cf293acfcd4cddf133289527eefe8b6f67b3 , build time : Thu, 28 May 2020 22:36:13 UTC
  
linux-secure-docs-4.9.224-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
6fd7775f8477f3f7219c8eeda18070f0ee33ab7be0dc7dc891ceaaca4a2ff32b , build time : Thu, 28 May 2020 21:27:31 UTC
  
linux-secure-devel-4.9.224-1.ph2.x86_64.rpm | size : 11M , sha256 : 
5b48b5dc62cafc5a0f467a671cfa63a9f437c239a9c659b8e2aecb17434620d3 , build time : Thu, 28 May 2020 21:27:31 UTC
  
linux-aws-4.9.224-1.ph2.x86_64.rpm | size : 17M , sha256 : 
d78575097818e209029a6073618b0a1d48d072731ca051bb00562ed1e8f9f3a1 , build time : Thu, 28 May 2020 21:32:24 UTC
  
linux-secure-lkcm-4.9.224-1.ph2.x86_64.rpm | size : 28K , sha256 : 
e5b3f1c02dcf54471f9783f778663540aab8eb1568c78803ae6fc605457f2ae9 , build time : Thu, 28 May 2020 21:27:31 UTC
  
linux-esx-devel-4.9.224-1.ph2.x86_64.rpm | size : 11M , sha256 : 
e9e1de41f1706210415b19198fc3f681242560b4a798a1247fa77efc9443f712 , build time : Thu, 28 May 2020 21:25:54 UTC
  
linux-oprofile-4.9.224-1.ph2.x86_64.rpm | size : 52K , sha256 : 
9218c7d8a15ffe5971c1214408d1dc3f741cb84afe2eadb441a186361b1b37c1 , build time : Thu, 28 May 2020 21:33:38 UTC
  
linux-4.9.224-1.ph2.x86_64.rpm | size : 20M , sha256 : 51b6fe6deb947d71c940d58732d14688df6bf0896e72f44f93d15aba4c2b298b 
, build time : Thu, 28 May 2020 22:35:17 UTC
  
linux-aws-sound-4.9.224-1.ph2.x86_64.rpm | size : 268K , sha256 : 
1838d24b8cfafc349699c7f7b25e1cfb43166bef070ef9b9473f39a517fc6964 , build time : Thu, 28 May 2020 21:32:24 UTC
  
linux-sound-4.9.224-1.ph2.x86_64.rpm | size : 272K , sha256 : 
fc805c2a7f97869afd2e81a177adef0ca0b64bcb6add9b0e02080a8881e42fb7 , build time : Thu, 28 May 2020 21:33:38 UTC
  
linux-tools-4.9.224-1.ph2.x86_64.rpm | size : 8.3M , sha256 : 
9d238d2f9a0c8430d65d86f102d0a1d7f44df0dee55e75d076edd81e4bd4eba7 , build time : Thu, 28 May 2020 21:33:38 UTC
  
linux-drivers-gpu-4.9.224-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
af352dc2d6e85e743af89baf8244c7c94132e2f0034e08b6b5c367ab7ae2bfd1 , build time : Thu, 28 May 2020 21:33:38 UTC
  
linux-esx-docs-4.9.224-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
99990bccd5a6dc05554a0ba295549426d9e829f17bd7d5dd78651c4a4d9b329d , build time : Thu, 28 May 2020 21:25:54 UTC
  
linux-aws-oprofile-4.9.224-1.ph2.x86_64.rpm | size : 40K , sha256 : 
8226e64d042a458311fa9cfe56b7ee69d31bf94ee116749814972dd3379a1df3 , build time : Thu, 28 May 2020 21:32:24 UTC
  
linux-docs-4.9.224-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
5d5eae39e30ec6a9f0c5c0fb3afae650bec9b33cc7d75965ea5f0238788cf64c , build time : Thu, 28 May 2020 21:33:38 UTC
  
linux-esx-4.9.224-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
04662099c997decfc0e748ececcfd0932db88e0c4c5a51de076beb3aa9f1b759 , build time : Thu, 28 May 2020 22:35:24 UTC
  
linux-aws-docs-4.9.224-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
0f61860d94afe29caf5926c51d047db6c73009a10e4463fd64b0fc4a4b38fb23 , build time : Thu, 28 May 2020 21:32:24 UTC
  
linux-aws-devel-4.9.224-1.ph2.x86_64.rpm | size : 11M , sha256 : 
454929e34ec00676a4e1893756e9a01d3519500780714b3f905465e2dfbd0d69 , build time : Thu, 28 May 2020 21:32:24 UTC
  
linux-aws-drivers-gpu-4.9.224-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
a7172359c05a28ffe16ca96cee982503dda4a080c04aa816f3e528d215d4daeb , build time : Thu, 28 May 2020 21:32:24 UTC
  
linux-api-headers-4.9.224-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
18fc9bb8c4356965bd8f6c9eb206ad47e4cac082b7361fea522b35c1576290e3 , build time : Thu, 28 May 2020 20:55:49 UTC
  
linux-devel-4.9.224-1.ph2.x86_64.rpm | size : 11M , sha256 : 
71ea43670055306bdd043e2ef950a5e3855b658af3fa7605cfd197e890f5321f , build time : Thu, 28 May 2020 21:33:38 UTC
  
unbound-1.6.8-2.ph2.x86_64.rpm | size : 1.1M , sha256 : 1787c54d1e4ee90f4e5adbbd36e2100bb9e70141d9307b036fe8ba7767b6ecdb
 , build time : Thu, 28 May 2020 21:08:37 UTC
  
unbound-devel-1.6.8-2.ph2.x86_64.rpm | size : 16K , sha256 : 
27a37e47fc8061f811994ca0c8cfea31ce7c751ef893973de945052b4329cd61 , build time : Thu, 28 May 2020 21:08:37 UTC
  
unbound-docs-1.6.8-2.ph2.x86_64.rpm | size : 56K , sha256 : 
66fb6967dc1efc491598aee91ce53223c9661d9f9b8ff6a8e97623e18a2a1b21 , build time : Thu, 28 May 2020 21:08:37 UTC
