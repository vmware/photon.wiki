



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-4.0-0533
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2023-12-23
  
Affected Release: 4.0

## Details
  
Updates of ['glibc', 'python3-cryptography'] packages of Photon OS have been released.
## Affected Packages

### Important
  
python3-cryptography - ['[CVE-2023-49083](https://nvd.nist.gov/vuln/detail/CVE-2023-49083)']

### Moderate
  
glibc - ['[CVE-2023-4813](https://nvd.nist.gov/vuln/detail/CVE-2023-4813)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['glibc'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
glibc-2.32-13.ph4.x86_64.rpm | size : 2.7M , sha256 : 07572c66bf925565ca2dd84dea950c582752ac8ac45820079991816ca3579693 , build time : Sat, 23 Dec 2023 02:51:58 UTC
  
glibc-devel-2.32-13.ph4.x86_64.rpm | size : 1.9M , sha256 : e62a64278088e842d96a8c044f661d508e45214eacd452e577a93e578af8ecd8 , build time : Sat, 23 Dec 2023 02:51:58 UTC
  
glibc-i18n-2.32-13.ph4.x86_64.rpm | size : 3.7M , sha256 : a7d7c19838a4c78b19f882116aa1b2e1f76d312b4b444bf9b5185e17f5452dee , build time : Sat, 23 Dec 2023 02:51:58 UTC
  
glibc-iconv-2.32-13.ph4.x86_64.rpm | size : 1.6M , sha256 : fd5b6cfdaf2e0b1061f26464088db7f113558555d1cbc2c02581170da060f73e , build time : Sat, 23 Dec 2023 02:51:58 UTC
  
glibc-lang-2.32-13.ph4.x86_64.rpm | size : 720K , sha256 : ebef69c14c954bba84e06437555730dbbf9ed918bafe6cc8b6925f550ff1684a , build time : Sat, 23 Dec 2023 02:51:58 UTC
  
glibc-nscd-2.32-13.ph4.x86_64.rpm | size : 80K , sha256 : 7f2c42037aa1093aa1f89a8ac31ff5743b843b8fb57a1d3e3d85718ddd6476b6 , build time : Sat, 23 Dec 2023 02:51:58 UTC
  
glibc-tools-2.32-13.ph4.x86_64.rpm | size : 332K , sha256 : 4d9d5b6572d419a09edf28e70bc9d26374a2108f712cb9ef499803e19fc76447 , build time : Sat, 23 Dec 2023 02:51:58 UTC
  
python3-cryptography-41.0.7-1.ph4.x86_64.rpm | size : 1.1M , sha256 : 029687c2b4490a96efd3d0407b95de3c69241a40b1315f02a8e27d30484657bc , build time : Sat, 23 Dec 2023 02:55:43 UTC
