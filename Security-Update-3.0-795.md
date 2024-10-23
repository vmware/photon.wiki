



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-3.0-0795
  
Type            : Security
  
Severity        : ['Important']
  
Issue date      : 2024-09-16
  
Affected Release: 3.0

## Details
  
Updates of ['linux-rt', 'python3', 'linux-esx', 'linux-aws', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-rt - ['[CVE-2024-46673](https://nvd.nist.gov/vuln/detail/CVE-2024-46673)', '[CVE-2024-44998](https://nvd.nist.gov/vuln/detail/CVE-2024-44998)', '[CVE-2024-44987](https://nvd.nist.gov/vuln/detail/CVE-2024-44987)', '[CVE-2024-44999](https://nvd.nist.gov/vuln/detail/CVE-2024-44999)', '[CVE-2024-46674](https://nvd.nist.gov/vuln/detail/CVE-2024-46674)']
  
python3 - ['[CVE-2023-6597](https://nvd.nist.gov/vuln/detail/CVE-2023-6597)']
  
linux-esx - ['[CVE-2024-46673](https://nvd.nist.gov/vuln/detail/CVE-2024-46673)', '[CVE-2024-44998](https://nvd.nist.gov/vuln/detail/CVE-2024-44998)', '[CVE-2024-44987](https://nvd.nist.gov/vuln/detail/CVE-2024-44987)', '[CVE-2024-44999](https://nvd.nist.gov/vuln/detail/CVE-2024-44999)', '[CVE-2024-46674](https://nvd.nist.gov/vuln/detail/CVE-2024-46674)']
  
linux-aws - ['[CVE-2024-46673](https://nvd.nist.gov/vuln/detail/CVE-2024-46673)', '[CVE-2024-44998](https://nvd.nist.gov/vuln/detail/CVE-2024-44998)', '[CVE-2024-44987](https://nvd.nist.gov/vuln/detail/CVE-2024-44987)', '[CVE-2024-44999](https://nvd.nist.gov/vuln/detail/CVE-2024-44999)', '[CVE-2024-46674](https://nvd.nist.gov/vuln/detail/CVE-2024-46674)']
  
linux - ['[CVE-2024-46673](https://nvd.nist.gov/vuln/detail/CVE-2024-46673)', '[CVE-2024-44998](https://nvd.nist.gov/vuln/detail/CVE-2024-44998)', '[CVE-2024-44987](https://nvd.nist.gov/vuln/detail/CVE-2024-44987)', '[CVE-2024-44999](https://nvd.nist.gov/vuln/detail/CVE-2024-44999)', '[CVE-2024-46674](https://nvd.nist.gov/vuln/detail/CVE-2024-46674)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-rt', 'linux-esx', 'linux-aws', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-rt-4.19.321-1.ph3.x86_64.rpm | size : 22M , sha256 : aef9f71a32ac15dcf4ef6e545b6335cbf4fead49b5758ecf6f3e26f8733d060b , build time : Mon, 16 Sep 2024 08:00:05 UTC
  
linux-rt-devel-4.19.321-1.ph3.x86_64.rpm | size : 13M , sha256 : fbd57cb748087b73b7be7887da38c0bd096d0172a4bbf2aa7956abd15a121254 , build time : Mon, 16 Sep 2024 07:34:05 UTC
  
linux-rt-docs-4.19.321-1.ph3.x86_64.rpm | size : 8.2M , sha256 : e1bbde81dc9a4ec70f371be622a13f95e30da0bfc2cdd5f9ee7507623bac30ad , build time : Mon, 16 Sep 2024 07:34:05 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.321-1.ph3.x86_64.rpm | size : 224K , sha256 : 9e610fd8f5da4053bcb43e3b14d3d8e50e45ee04522f0a478d27afa1fc8851eb , build time : Mon, 16 Sep 2024 07:34:05 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.321-1.ph3.x86_64.rpm | size : 224K , sha256 : 6be039ab0c8af91bd9f0c75903982697cb35b07bc6ed1f8252a2d79829e12bfe , build time : Mon, 16 Sep 2024 07:34:05 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-4.19.321-1.ph3.x86_64.rpm | size : 228K , sha256 : bd142ed9d70ff8826af639168724e8fe259692047f886f7d5fe9f40e3735ce29 , build time : Mon, 16 Sep 2024 07:34:05 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-4.19.321-1.ph3.x86_64.rpm | size : 228K , sha256 : da52af95dc8b64b56c6b6ebde3afde76cb045630145e5d64236d80f9a86c01a4 , build time : Mon, 16 Sep 2024 07:34:05 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.321-1.ph3.x86_64.rpm | size : 84K , sha256 : f205437fd68403cbb3d80ee9624dc05548592f27cc4d19398162e1266fcc5033 , build time : Mon, 16 Sep 2024 07:34:05 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.321-1.ph3.x86_64.rpm | size : 96K , sha256 : 72353259ae3c0f74a4fefaa9cbd67f3cbd92362832cadac7fada0fc5fc400bd2 , build time : Mon, 16 Sep 2024 07:34:05 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.321-1.ph3.x86_64.rpm | size : 96K , sha256 : b3189c548cd06160787f3c722c0829f1d9966625bc66e8ed2f287f51da0eacde , build time : Mon, 16 Sep 2024 07:34:05 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-4.19.321-1.ph3.x86_64.rpm | size : 104K , sha256 : 75a3f140b41cf5836f9b3119d5c1d506743973d094e3186dc87f7d6ac59668e3 , build time : Mon, 16 Sep 2024 07:34:05 UTC
  
linux-rt-drivers-intel-iavf-4.9.1-4.19.321-1.ph3.x86_64.rpm | size : 108K , sha256 : ddd3bc9b7273b0de3ada7a7800c1d43ae1683520b51495084c3e1a6fe2dda517 , build time : Mon, 16 Sep 2024 07:34:05 UTC
  
linux-rt-drivers-intel-iavf-4.9.5-4.19.321-1.ph3.x86_64.rpm | size : 108K , sha256 : 9270a6a7af5dc222177d46b9edfa4854eec105fc96c386576804dc484ce8cd62 , build time : Mon, 16 Sep 2024 07:34:05 UTC
  
linux-rt-drivers-intel-ice-1.11.14-4.19.321-1.ph3.x86_64.rpm | size : 420K , sha256 : f7b968951b69835ebb39d0566bbfe6d6d19640df81882a3e0b7f1de443645a94 , build time : Mon, 16 Sep 2024 07:34:05 UTC
  
linux-rt-drivers-intel-ice-1.12.7-4.19.321-1.ph3.x86_64.rpm | size : 432K , sha256 : 1a0cdf8d2e780ec0c71283507317d0c69d4e0c3e1ee718b525ec70175e9d0312 , build time : Mon, 16 Sep 2024 07:34:05 UTC
  
linux-rt-drivers-intel-ice-1.13.7-4.19.321-1.ph3.x86_64.rpm | size : 444K , sha256 : e238619800d83f21b777b2fa156b7904243d56f1fae76f86ea8c511411a6ee6e , build time : Mon, 16 Sep 2024 07:34:05 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.321-1.ph3.x86_64.rpm | size : 352K , sha256 : 43c4b441a6b329cfc4ce35f9f1730be8f59b5a66198d54ef8efe879e7974e55f , build time : Mon, 16 Sep 2024 07:34:05 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.321-1.ph3.x86_64.rpm | size : 376K , sha256 : 314f43160abb7e79c316bdba43e71aae87a4cc19cfe359fb17e0fd55aaf69109 , build time : Mon, 16 Sep 2024 07:34:05 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.321-1.ph3.x86_64.rpm | size : 384K , sha256 : bd60289d3b3b2d44bf9908a6794b4a5910f025b163e0ad3cbf021f27585a85ca , build time : Mon, 16 Sep 2024 07:34:05 UTC
  
python3-3.7.5-34.ph3.x86_64.rpm | size : 1.2M , sha256 : 76eb66b1e92a81fc04b2aa17b1fba41d05355a216b7f009dab8c652eedf7be8c , build time : Mon, 16 Sep 2024 06:59:27 UTC
  
python3-curses-3.7.5-34.ph3.x86_64.rpm | size : 60K , sha256 : 14aecb197294cb0746156ad951a90d3d67d187881b4363a419e4555f07c1db95 , build time : Mon, 16 Sep 2024 06:59:27 UTC
  
python3-devel-3.7.5-34.ph3.x86_64.rpm | size : 192K , sha256 : 50dc186bbb11defb589c8b8d37bf2723fa3e7a9e9f0a2894c68ca47335264046 , build time : Mon, 16 Sep 2024 06:59:27 UTC
  
python3-libs-3.7.5-34.ph3.x86_64.rpm | size : 8.1M , sha256 : ece0cbe50fe2d5ce7a2a6f5b810538d2badf45650d9a43047f9e09dc20f308f2 , build time : Mon, 16 Sep 2024 06:59:27 UTC
  
python3-test-3.7.5-34.ph3.x86_64.rpm | size : 3.7M , sha256 : c006e8572946241866affe2a5ed81000373950cdee834c0cbee6d0daab21fcb4 , build time : Mon, 16 Sep 2024 06:59:27 UTC
  
python3-tools-3.7.5-34.ph3.x86_64.rpm | size : 16K , sha256 : 434725f5c0de19c2663111f2433e94e59e0cb9048e5b90c794221132967f93cf , build time : Mon, 16 Sep 2024 06:59:27 UTC
  
python3-xml-3.7.5-34.ph3.x86_64.rpm | size : 100K , sha256 : ad7c3cfef1825fcc5a70796a859844f6dcacdacadd25528cba597069d349837c , build time : Mon, 16 Sep 2024 06:59:27 UTC
  
linux-esx-4.19.321-1.ph3.x86_64.rpm | size : 12M , sha256 : ed38d141e55a46f6c4ab52f8f50ccda6e34483493c362d00c475a74ebc6093d8 , build time : Mon, 16 Sep 2024 08:00:19 UTC
  
linux-esx-devel-4.19.321-1.ph3.x86_64.rpm | size : 13M , sha256 : 2f9d3a1b2de259bd033a6697de53f8f07be2156740f3ee4a1612b1ce2ba8f5b7 , build time : Mon, 16 Sep 2024 07:30:16 UTC
  
linux-esx-docs-4.19.321-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 4153cf678f768e799d3caeb7ba37a86eb234c1e705aca3a6bb6310e6bd29b68c , build time : Mon, 16 Sep 2024 07:30:16 UTC
  
linux-esx-hmacgen-4.19.321-1.ph3.x86_64.rpm | size : 52K , sha256 : 36b9c5552b2cc6c91e9fc779cbf562896df78a3c49075cc706696c1440cbdafd , build time : Mon, 16 Sep 2024 07:30:16 UTC
  
linux-aws-4.19.321-1.ph3.x86_64.rpm | size : 17M , sha256 : 6eb3c6e54cc8f5d0f41859a76c8a75ca399fc6fdc37bab0f6850c11848a7c629 , build time : Mon, 16 Sep 2024 07:30:55 UTC
  
linux-aws-devel-4.19.321-1.ph3.x86_64.rpm | size : 13M , sha256 : 3da5ed4c85ab7c11df71b23c0f70ed92615f7e752184c443d607ce284cba6658 , build time : Mon, 16 Sep 2024 07:30:55 UTC
  
linux-aws-docs-4.19.321-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 1fb2c7f749ae11a5df1d2ff977043a58de6b89ca3bed57ae19c2b4b0de105f8e , build time : Mon, 16 Sep 2024 07:30:55 UTC
  
linux-aws-drivers-gpu-4.19.321-1.ph3.x86_64.rpm | size : 1.6M , sha256 : 7fe5f35c635505ad06ffb00f7a51731e60845a8d3c8c46f8bf97eb000f719593 , build time : Mon, 16 Sep 2024 07:30:55 UTC
  
linux-aws-hmacgen-4.19.321-1.ph3.x86_64.rpm | size : 36K , sha256 : eb4ba5eb77938f712654f417eb92f3e2c2c22bd8ee10ff535b27f35328e30877 , build time : Mon, 16 Sep 2024 07:30:55 UTC
  
linux-aws-oprofile-4.19.321-1.ph3.x86_64.rpm | size : 48K , sha256 : d5e616337c0c9a9bcc770fbdb6f1ae6f8a5a8daee6e32ec8ddb2cdc94de93258 , build time : Mon, 16 Sep 2024 07:30:55 UTC
  
linux-aws-sound-4.19.321-1.ph3.x86_64.rpm | size : 264K , sha256 : 4f9d22274b4d3eac481ebb3c79ea9326c3ae37b84c84c0a4dec26bed468ce7a8 , build time : Mon, 16 Sep 2024 07:30:55 UTC
  
linux-4.19.321-1.ph3.x86_64.rpm | size : 23M , sha256 : 582b9ed1033a65bb7bcd8e578172cb242503a51b82787f7fc74480e10dbef145 , build time : Mon, 16 Sep 2024 08:00:29 UTC
  
linux-aws-4.19.321-1.ph3.x86_64.rpm | size : 17M , sha256 : 6eb3c6e54cc8f5d0f41859a76c8a75ca399fc6fdc37bab0f6850c11848a7c629 , build time : Mon, 16 Sep 2024 07:30:55 UTC
  
linux-aws-devel-4.19.321-1.ph3.x86_64.rpm | size : 13M , sha256 : 3da5ed4c85ab7c11df71b23c0f70ed92615f7e752184c443d607ce284cba6658 , build time : Mon, 16 Sep 2024 07:30:55 UTC
  
linux-aws-docs-4.19.321-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 1fb2c7f749ae11a5df1d2ff977043a58de6b89ca3bed57ae19c2b4b0de105f8e , build time : Mon, 16 Sep 2024 07:30:55 UTC
  
linux-aws-drivers-gpu-4.19.321-1.ph3.x86_64.rpm | size : 1.6M , sha256 : 7fe5f35c635505ad06ffb00f7a51731e60845a8d3c8c46f8bf97eb000f719593 , build time : Mon, 16 Sep 2024 07:30:55 UTC
  
linux-aws-hmacgen-4.19.321-1.ph3.x86_64.rpm | size : 36K , sha256 : eb4ba5eb77938f712654f417eb92f3e2c2c22bd8ee10ff535b27f35328e30877 , build time : Mon, 16 Sep 2024 07:30:55 UTC
  
linux-aws-oprofile-4.19.321-1.ph3.x86_64.rpm | size : 48K , sha256 : d5e616337c0c9a9bcc770fbdb6f1ae6f8a5a8daee6e32ec8ddb2cdc94de93258 , build time : Mon, 16 Sep 2024 07:30:55 UTC
  
linux-aws-sound-4.19.321-1.ph3.x86_64.rpm | size : 264K , sha256 : 4f9d22274b4d3eac481ebb3c79ea9326c3ae37b84c84c0a4dec26bed468ce7a8 , build time : Mon, 16 Sep 2024 07:30:55 UTC
  
linux-devel-4.19.321-1.ph3.x86_64.rpm | size : 13M , sha256 : 3864b8035380ddf4881d83279390b76875573a3c95d48b09975756ec107bdb7e , build time : Mon, 16 Sep 2024 07:33:47 UTC
  
linux-docs-4.19.321-1.ph3.x86_64.rpm | size : 8.3M , sha256 : ba57421ad9e317ca78430178dfd2cd82ecd98d69e8bde7839f3ddcd4eb60580b , build time : Mon, 16 Sep 2024 07:33:47 UTC
  
linux-drivers-gpu-4.19.321-1.ph3.x86_64.rpm | size : 1.6M , sha256 : 5424e063ba981f31ec281e128060ddd7c0ae394030c8fc850516114d149ac52d , build time : Mon, 16 Sep 2024 07:33:47 UTC
  
linux-drivers-intel-sgx-4.19.321-1.ph3.x86_64.rpm | size : 64K , sha256 : f54b1d508b0fcd128f8675b197ad786612c8be76e7a4bdec0f491e1168d26111 , build time : Mon, 16 Sep 2024 07:33:47 UTC
  
linux-drivers-sound-4.19.321-1.ph3.x86_64.rpm | size : 576K , sha256 : a6444b208eaf4211f4434cdcfbb513f6d6aa13c058c863abcb0fd9f9a1bd7594 , build time : Mon, 16 Sep 2024 07:33:47 UTC
  
linux-esx-4.19.321-1.ph3.x86_64.rpm | size : 12M , sha256 : ed38d141e55a46f6c4ab52f8f50ccda6e34483493c362d00c475a74ebc6093d8 , build time : Mon, 16 Sep 2024 08:00:19 UTC
  
linux-esx-devel-4.19.321-1.ph3.x86_64.rpm | size : 13M , sha256 : 2f9d3a1b2de259bd033a6697de53f8f07be2156740f3ee4a1612b1ce2ba8f5b7 , build time : Mon, 16 Sep 2024 07:30:16 UTC
  
linux-esx-docs-4.19.321-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 4153cf678f768e799d3caeb7ba37a86eb234c1e705aca3a6bb6310e6bd29b68c , build time : Mon, 16 Sep 2024 07:30:16 UTC
  
linux-esx-hmacgen-4.19.321-1.ph3.x86_64.rpm | size : 52K , sha256 : 36b9c5552b2cc6c91e9fc779cbf562896df78a3c49075cc706696c1440cbdafd , build time : Mon, 16 Sep 2024 07:30:16 UTC
  
linux-hmacgen-4.19.321-1.ph3.x86_64.rpm | size : 56K , sha256 : 4a24a944387a3ed2394f92356873689c7d6dc28fa9705f577ab52abf7dd30c65 , build time : Mon, 16 Sep 2024 07:33:47 UTC
  
linux-oprofile-4.19.321-1.ph3.x86_64.rpm | size : 72K , sha256 : d62068c889a8cfb3e0bff5d6517d256292fa6c80425305eeddc33dc313d2b8b5 , build time : Mon, 16 Sep 2024 07:33:47 UTC
  
linux-python3-perf-4.19.321-1.ph3.x86_64.rpm | size : 176K , sha256 : 57ed4e89879cbf121ef7740dae23a20ce448f342386f0827be64b34ecfc635bc , build time : Mon, 16 Sep 2024 07:33:47 UTC
  
linux-rt-4.19.321-1.ph3.x86_64.rpm | size : 22M , sha256 : aef9f71a32ac15dcf4ef6e545b6335cbf4fead49b5758ecf6f3e26f8733d060b , build time : Mon, 16 Sep 2024 08:00:05 UTC
  
linux-rt-devel-4.19.321-1.ph3.x86_64.rpm | size : 13M , sha256 : fbd57cb748087b73b7be7887da38c0bd096d0172a4bbf2aa7956abd15a121254 , build time : Mon, 16 Sep 2024 07:34:05 UTC
  
linux-rt-docs-4.19.321-1.ph3.x86_64.rpm | size : 8.2M , sha256 : e1bbde81dc9a4ec70f371be622a13f95e30da0bfc2cdd5f9ee7507623bac30ad , build time : Mon, 16 Sep 2024 07:34:05 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.321-1.ph3.x86_64.rpm | size : 224K , sha256 : 9e610fd8f5da4053bcb43e3b14d3d8e50e45ee04522f0a478d27afa1fc8851eb , build time : Mon, 16 Sep 2024 07:34:05 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.321-1.ph3.x86_64.rpm | size : 224K , sha256 : 6be039ab0c8af91bd9f0c75903982697cb35b07bc6ed1f8252a2d79829e12bfe , build time : Mon, 16 Sep 2024 07:34:05 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-4.19.321-1.ph3.x86_64.rpm | size : 228K , sha256 : bd142ed9d70ff8826af639168724e8fe259692047f886f7d5fe9f40e3735ce29 , build time : Mon, 16 Sep 2024 07:34:05 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-4.19.321-1.ph3.x86_64.rpm | size : 228K , sha256 : da52af95dc8b64b56c6b6ebde3afde76cb045630145e5d64236d80f9a86c01a4 , build time : Mon, 16 Sep 2024 07:34:05 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.321-1.ph3.x86_64.rpm | size : 84K , sha256 : f205437fd68403cbb3d80ee9624dc05548592f27cc4d19398162e1266fcc5033 , build time : Mon, 16 Sep 2024 07:34:05 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.321-1.ph3.x86_64.rpm | size : 96K , sha256 : 72353259ae3c0f74a4fefaa9cbd67f3cbd92362832cadac7fada0fc5fc400bd2 , build time : Mon, 16 Sep 2024 07:34:05 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.321-1.ph3.x86_64.rpm | size : 96K , sha256 : b3189c548cd06160787f3c722c0829f1d9966625bc66e8ed2f287f51da0eacde , build time : Mon, 16 Sep 2024 07:34:05 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-4.19.321-1.ph3.x86_64.rpm | size : 104K , sha256 : 75a3f140b41cf5836f9b3119d5c1d506743973d094e3186dc87f7d6ac59668e3 , build time : Mon, 16 Sep 2024 07:34:05 UTC
  
linux-rt-drivers-intel-iavf-4.9.1-4.19.321-1.ph3.x86_64.rpm | size : 108K , sha256 : ddd3bc9b7273b0de3ada7a7800c1d43ae1683520b51495084c3e1a6fe2dda517 , build time : Mon, 16 Sep 2024 07:34:05 UTC
  
linux-rt-drivers-intel-iavf-4.9.5-4.19.321-1.ph3.x86_64.rpm | size : 108K , sha256 : 9270a6a7af5dc222177d46b9edfa4854eec105fc96c386576804dc484ce8cd62 , build time : Mon, 16 Sep 2024 07:34:05 UTC
  
linux-rt-drivers-intel-ice-1.11.14-4.19.321-1.ph3.x86_64.rpm | size : 420K , sha256 : f7b968951b69835ebb39d0566bbfe6d6d19640df81882a3e0b7f1de443645a94 , build time : Mon, 16 Sep 2024 07:34:05 UTC
  
linux-rt-drivers-intel-ice-1.12.7-4.19.321-1.ph3.x86_64.rpm | size : 432K , sha256 : 1a0cdf8d2e780ec0c71283507317d0c69d4e0c3e1ee718b525ec70175e9d0312 , build time : Mon, 16 Sep 2024 07:34:05 UTC
  
linux-rt-drivers-intel-ice-1.13.7-4.19.321-1.ph3.x86_64.rpm | size : 444K , sha256 : e238619800d83f21b777b2fa156b7904243d56f1fae76f86ea8c511411a6ee6e , build time : Mon, 16 Sep 2024 07:34:05 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.321-1.ph3.x86_64.rpm | size : 352K , sha256 : 43c4b441a6b329cfc4ce35f9f1730be8f59b5a66198d54ef8efe879e7974e55f , build time : Mon, 16 Sep 2024 07:34:05 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.321-1.ph3.x86_64.rpm | size : 376K , sha256 : 314f43160abb7e79c316bdba43e71aae87a4cc19cfe359fb17e0fd55aaf69109 , build time : Mon, 16 Sep 2024 07:34:05 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.321-1.ph3.x86_64.rpm | size : 384K , sha256 : bd60289d3b3b2d44bf9908a6794b4a5910f025b163e0ad3cbf021f27585a85ca , build time : Mon, 16 Sep 2024 07:34:05 UTC
  
linux-secure-4.19.321-1.ph3.x86_64.rpm | size : 24M , sha256 : a8009aede3efc5f6343be9448dc4b1852941b6bca673693dd8ca8a6168fa402e , build time : Mon, 16 Sep 2024 07:59:42 UTC
  
linux-secure-devel-4.19.321-1.ph3.x86_64.rpm | size : 13M , sha256 : ed178ed643ee4a47ef1814e481dacfea698e1456a7026ad6160ada47f66051e3 , build time : Mon, 16 Sep 2024 07:31:33 UTC
  
linux-secure-docs-4.19.321-1.ph3.x86_64.rpm | size : 8.3M , sha256 : a83b93cfb0b1b709ab095c62aca590c8bf16b6fe70c18abe740fabf54e411397 , build time : Mon, 16 Sep 2024 07:31:33 UTC
  
linux-secure-hmacgen-4.19.321-1.ph3.x86_64.rpm | size : 40K , sha256 : a112e9277eb21e55548df8c66fbe770d2c7e54a06b0651ba41ad1de8837e833d , build time : Mon, 16 Sep 2024 07:31:33 UTC
  
linux-secure-lkcm-4.19.321-1.ph3.x86_64.rpm | size : 44K , sha256 : 3dd963534b77f99f1d275c6d3b469144403d2c7e0ba0d906cc4be6dd7258f3f0 , build time : Mon, 16 Sep 2024 07:31:33 UTC
  
linux-tools-4.19.321-1.ph3.x86_64.rpm | size : 9.8M , sha256 : 22faaed5d5bab03fc1894a19653539de29f0ad1f1d8a4ad9b52df40c50ca2174 , build time : Mon, 16 Sep 2024 07:33:47 UTC
