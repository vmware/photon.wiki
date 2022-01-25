



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2020-0292
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2020-10-16
  
Affected Release: 2.0

## Details
  
Updates of ['linux-aws', 'linux-secure', 'linux-esx', 'linux', 'containerd'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-aws - ['[CVE-2020-25643](https://nvd.nist.gov/vuln/detail/CVE-2020-25643)']
  
linux-secure - ['[CVE-2020-25643](https://nvd.nist.gov/vuln/detail/CVE-2020-25643)']
  
linux-esx - ['[CVE-2020-25643](https://nvd.nist.gov/vuln/detail/CVE-2020-25643)']
  
linux - ['[CVE-2020-25643](https://nvd.nist.gov/vuln/detail/CVE-2020-25643)', 
'[CVE-2020-12351](https://nvd.nist.gov/vuln/detail/CVE-2020-12351)']

### Moderate
  
linux-aws - ['[CVE-2020-28915](https://nvd.nist.gov/vuln/detail/CVE-2020-28915)']
  
linux-secure - ['[CVE-2020-28915](https://nvd.nist.gov/vuln/detail/CVE-2020-28915)']
  
linux-esx - ['[CVE-2020-28915](https://nvd.nist.gov/vuln/detail/CVE-2020-28915)']
  
linux - ['[CVE-2020-12352](https://nvd.nist.gov/vuln/detail/CVE-2020-12352)', 
'[CVE-2020-28915](https://nvd.nist.gov/vuln/detail/CVE-2020-28915)']
  
containerd - ['[CVE-2020-15157](https://nvd.nist.gov/vuln/detail/CVE-2020-15157)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-aws', 'linux-secure', 'linux-esx', 'linux'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
linux-aws-drivers-gpu-4.9.240-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
4925580d764bdf6b22c1787c1ff87ffe32643519e9925a7c9b62df5af62459ca , build time : Thu, 22 Oct 2020 17:50:48 UTC
  
linux-aws-4.9.240-1.ph2.x86_64.rpm | size : 18M , sha256 : 
7dd0da6f779d861bdcb4e4e515f8ce205102b331a0f440473d6b16fcac1c04c5 , build time : Thu, 22 Oct 2020 17:50:48 UTC
  
linux-aws-docs-4.9.240-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
b9053ee92b26432c0f78ec3df9c21b96f672ddbabff997e5155f54f1de898fea , build time : Thu, 22 Oct 2020 17:50:48 UTC
  
linux-aws-devel-4.9.240-1.ph2.x86_64.rpm | size : 11M , sha256 : 
a90cca6f3d3195abe0447d8d176a923c689d0d46300369e6fe7891c0a777a4f8 , build time : Thu, 22 Oct 2020 17:50:48 UTC
  
linux-aws-sound-4.9.240-1.ph2.x86_64.rpm | size : 268K , sha256 : 
8bbd61166755312715941a4e80c74b1be06352407bb075188d7de7c8f66321e2 , build time : Thu, 22 Oct 2020 17:50:48 UTC
  
linux-aws-oprofile-4.9.240-1.ph2.x86_64.rpm | size : 40K , sha256 : 
666d3730cdc474d5eec5461a74870f35cb619bb319c399962474c46b7383a949 , build time : Thu, 22 Oct 2020 17:50:48 UTC
  
linux-aws-drivers-gpu-4.9.240-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
4925580d764bdf6b22c1787c1ff87ffe32643519e9925a7c9b62df5af62459ca , build time : Thu, 22 Oct 2020 17:50:48 UTC
  
linux-aws-4.9.240-1.ph2.x86_64.rpm | size : 18M , sha256 : 
7dd0da6f779d861bdcb4e4e515f8ce205102b331a0f440473d6b16fcac1c04c5 , build time : Thu, 22 Oct 2020 17:50:48 UTC
  
linux-aws-docs-4.9.240-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
b9053ee92b26432c0f78ec3df9c21b96f672ddbabff997e5155f54f1de898fea , build time : Thu, 22 Oct 2020 17:50:48 UTC
  
linux-aws-devel-4.9.240-1.ph2.x86_64.rpm | size : 11M , sha256 : 
a90cca6f3d3195abe0447d8d176a923c689d0d46300369e6fe7891c0a777a4f8 , build time : Thu, 22 Oct 2020 17:50:48 UTC
  
linux-aws-sound-4.9.240-1.ph2.x86_64.rpm | size : 268K , sha256 : 
8bbd61166755312715941a4e80c74b1be06352407bb075188d7de7c8f66321e2 , build time : Thu, 22 Oct 2020 17:50:48 UTC
  
linux-aws-oprofile-4.9.240-1.ph2.x86_64.rpm | size : 40K , sha256 : 
666d3730cdc474d5eec5461a74870f35cb619bb319c399962474c46b7383a949 , build time : Thu, 22 Oct 2020 17:50:48 UTC
  
linux-secure-lkcm-4.9.240-1.ph2.x86_64.rpm | size : 28K , sha256 : 
9351adff568d12594b2fcb78e16f3a9239e6e814d1f779980b5e235bfc3f7cc1 , build time : Thu, 22 Oct 2020 17:47:58 UTC
  
linux-secure-docs-4.9.240-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
fd537e198a812566a33e76e3b45c079ac28f879374ee374869e7901ccc31f9b0 , build time : Thu, 22 Oct 2020 17:47:58 UTC
  
linux-secure-devel-4.9.240-1.ph2.x86_64.rpm | size : 11M , sha256 : 
55a95ddb20c666efcfb5aeee2b1f720bffc2b32101f1e034b2fd0628b668c71f , build time : Thu, 22 Oct 2020 17:47:58 UTC
  
linux-secure-4.9.240-1.ph2.x86_64.rpm | size : 22M , sha256 : 
aebeb20c1b95320c64d8d2dfed933655d04e54221ed81e485eaca730b825905d , build time : Thu, 22 Oct 2020 20:26:20 UTC
  
linux-secure-lkcm-4.9.240-1.ph2.x86_64.rpm | size : 28K , sha256 : 
9351adff568d12594b2fcb78e16f3a9239e6e814d1f779980b5e235bfc3f7cc1 , build time : Thu, 22 Oct 2020 17:47:58 UTC
  
linux-secure-docs-4.9.240-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
fd537e198a812566a33e76e3b45c079ac28f879374ee374869e7901ccc31f9b0 , build time : Thu, 22 Oct 2020 17:47:58 UTC
  
linux-secure-devel-4.9.240-1.ph2.x86_64.rpm | size : 11M , sha256 : 
55a95ddb20c666efcfb5aeee2b1f720bffc2b32101f1e034b2fd0628b668c71f , build time : Thu, 22 Oct 2020 17:47:58 UTC
  
linux-secure-4.9.240-1.ph2.x86_64.rpm | size : 22M , sha256 : 
aebeb20c1b95320c64d8d2dfed933655d04e54221ed81e485eaca730b825905d , build time : Thu, 22 Oct 2020 20:26:20 UTC
  
linux-esx-docs-4.9.240-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
93c17679beea8d64f2b789b9ca8ad3bb0c3afeeb7f4f60ad80bcb0c992914668 , build time : Thu, 22 Oct 2020 17:46:16 UTC
  
linux-esx-4.9.240-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
fcde1c8696e07b77e191b9aa0246a62282363d6c5158a431734ccc1ea124075e , build time : Thu, 22 Oct 2020 20:25:37 UTC
  
linux-esx-devel-4.9.240-1.ph2.x86_64.rpm | size : 11M , sha256 : 
26e87b85c0db13e080a2db277ac46e33783a9bf566fcdf6cfdd99c4e3d062da2 , build time : Thu, 22 Oct 2020 17:46:16 UTC
  
linux-esx-docs-4.9.240-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
93c17679beea8d64f2b789b9ca8ad3bb0c3afeeb7f4f60ad80bcb0c992914668 , build time : Thu, 22 Oct 2020 17:46:16 UTC
  
linux-esx-4.9.240-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
fcde1c8696e07b77e191b9aa0246a62282363d6c5158a431734ccc1ea124075e , build time : Thu, 22 Oct 2020 20:25:37 UTC
  
linux-esx-devel-4.9.240-1.ph2.x86_64.rpm | size : 11M , sha256 : 
26e87b85c0db13e080a2db277ac46e33783a9bf566fcdf6cfdd99c4e3d062da2 , build time : Thu, 22 Oct 2020 17:46:16 UTC
  
linux-api-headers-4.9.240-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
660fd0fd352ac99f51300dfc0e68507eefd79234deb6bc85ceec6d803c28b85a , build time : Thu, 22 Oct 2020 17:01:49 UTC
  
linux-aws-4.9.240-1.ph2.x86_64.rpm | size : 18M , sha256 : 
7dd0da6f779d861bdcb4e4e515f8ce205102b331a0f440473d6b16fcac1c04c5 , build time : Thu, 22 Oct 2020 17:50:48 UTC
  
linux-esx-devel-4.9.240-1.ph2.x86_64.rpm | size : 11M , sha256 : 
26e87b85c0db13e080a2db277ac46e33783a9bf566fcdf6cfdd99c4e3d062da2 , build time : Thu, 22 Oct 2020 17:46:16 UTC
  
linux-esx-docs-4.9.240-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
93c17679beea8d64f2b789b9ca8ad3bb0c3afeeb7f4f60ad80bcb0c992914668 , build time : Thu, 22 Oct 2020 17:46:16 UTC
  
linux-aws-docs-4.9.240-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
b9053ee92b26432c0f78ec3df9c21b96f672ddbabff997e5155f54f1de898fea , build time : Thu, 22 Oct 2020 17:50:48 UTC
  
linux-oprofile-4.9.240-1.ph2.x86_64.rpm | size : 52K , sha256 : 
b2960c56652f84c0c42ac1a1f47f096e2ad706e05c48570c758f7a08d225a2ea , build time : Thu, 22 Oct 2020 17:51:56 UTC
  
linux-4.9.240-1.ph2.x86_64.rpm | size : 20M , sha256 : 3998db6077a72504749aac23771ca12775c89c9a5a16061486e8c2fc7a6f67be 
, build time : Thu, 22 Oct 2020 20:25:53 UTC
  
linux-secure-docs-4.9.240-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
fd537e198a812566a33e76e3b45c079ac28f879374ee374869e7901ccc31f9b0 , build time : Thu, 22 Oct 2020 17:47:58 UTC
  
linux-aws-sound-4.9.240-1.ph2.x86_64.rpm | size : 268K , sha256 : 
8bbd61166755312715941a4e80c74b1be06352407bb075188d7de7c8f66321e2 , build time : Thu, 22 Oct 2020 17:50:48 UTC
  
linux-esx-4.9.240-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
fcde1c8696e07b77e191b9aa0246a62282363d6c5158a431734ccc1ea124075e , build time : Thu, 22 Oct 2020 20:25:37 UTC
  
linux-sound-4.9.240-1.ph2.x86_64.rpm | size : 276K , sha256 : 
1a230ab9ef09fc96fe01e1e0c43e2ed88451cc76c31922c2acd69dd58812043b , build time : Thu, 22 Oct 2020 17:51:56 UTC
  
linux-aws-drivers-gpu-4.9.240-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
4925580d764bdf6b22c1787c1ff87ffe32643519e9925a7c9b62df5af62459ca , build time : Thu, 22 Oct 2020 17:50:48 UTC
  
linux-drivers-gpu-4.9.240-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
237d7b7a196ef63ea633d1c06e44ba86d3ff9117ceb9d632eb7054940532b4ae , build time : Thu, 22 Oct 2020 17:51:56 UTC
  
linux-secure-lkcm-4.9.240-1.ph2.x86_64.rpm | size : 28K , sha256 : 
9351adff568d12594b2fcb78e16f3a9239e6e814d1f779980b5e235bfc3f7cc1 , build time : Thu, 22 Oct 2020 17:47:58 UTC
  
linux-secure-devel-4.9.240-1.ph2.x86_64.rpm | size : 11M , sha256 : 
55a95ddb20c666efcfb5aeee2b1f720bffc2b32101f1e034b2fd0628b668c71f , build time : Thu, 22 Oct 2020 17:47:58 UTC
  
linux-secure-4.9.240-1.ph2.x86_64.rpm | size : 22M , sha256 : 
aebeb20c1b95320c64d8d2dfed933655d04e54221ed81e485eaca730b825905d , build time : Thu, 22 Oct 2020 20:26:20 UTC
  
linux-aws-devel-4.9.240-1.ph2.x86_64.rpm | size : 11M , sha256 : 
a90cca6f3d3195abe0447d8d176a923c689d0d46300369e6fe7891c0a777a4f8 , build time : Thu, 22 Oct 2020 17:50:48 UTC
  
linux-tools-4.9.240-1.ph2.x86_64.rpm | size : 8.3M , sha256 : 
5fc55aeca5365d135bec18080e9d54334d4318ca48504a4d53291ef70ac27204 , build time : Thu, 22 Oct 2020 17:51:56 UTC
  
linux-docs-4.9.240-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
f46603a96683b663c76c0b9fa6edbacc2d093c19205ecb3df987a7de0b1c0014 , build time : Thu, 22 Oct 2020 17:51:56 UTC
  
linux-devel-4.9.240-1.ph2.x86_64.rpm | size : 11M , sha256 : 
fb1071e40bccfc6c050738d2ad8fdc699e8c6d83ce4da38f205dcd1196ecf265 , build time : Thu, 22 Oct 2020 17:51:56 UTC
  
linux-aws-oprofile-4.9.240-1.ph2.x86_64.rpm | size : 40K , sha256 : 
666d3730cdc474d5eec5461a74870f35cb619bb319c399962474c46b7383a949 , build time : Thu, 22 Oct 2020 17:50:48 UTC
  
linux-api-headers-4.9.240-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
660fd0fd352ac99f51300dfc0e68507eefd79234deb6bc85ceec6d803c28b85a , build time : Thu, 22 Oct 2020 17:01:49 UTC
  
linux-aws-4.9.240-1.ph2.x86_64.rpm | size : 18M , sha256 : 
7dd0da6f779d861bdcb4e4e515f8ce205102b331a0f440473d6b16fcac1c04c5 , build time : Thu, 22 Oct 2020 17:50:48 UTC
  
linux-esx-devel-4.9.240-1.ph2.x86_64.rpm | size : 11M , sha256 : 
26e87b85c0db13e080a2db277ac46e33783a9bf566fcdf6cfdd99c4e3d062da2 , build time : Thu, 22 Oct 2020 17:46:16 UTC
  
linux-esx-docs-4.9.240-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
93c17679beea8d64f2b789b9ca8ad3bb0c3afeeb7f4f60ad80bcb0c992914668 , build time : Thu, 22 Oct 2020 17:46:16 UTC
  
linux-aws-docs-4.9.240-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
b9053ee92b26432c0f78ec3df9c21b96f672ddbabff997e5155f54f1de898fea , build time : Thu, 22 Oct 2020 17:50:48 UTC
  
linux-oprofile-4.9.240-1.ph2.x86_64.rpm | size : 52K , sha256 : 
b2960c56652f84c0c42ac1a1f47f096e2ad706e05c48570c758f7a08d225a2ea , build time : Thu, 22 Oct 2020 17:51:56 UTC
  
linux-4.9.240-1.ph2.x86_64.rpm | size : 20M , sha256 : 3998db6077a72504749aac23771ca12775c89c9a5a16061486e8c2fc7a6f67be 
, build time : Thu, 22 Oct 2020 20:25:53 UTC
  
linux-secure-docs-4.9.240-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
fd537e198a812566a33e76e3b45c079ac28f879374ee374869e7901ccc31f9b0 , build time : Thu, 22 Oct 2020 17:47:58 UTC
  
linux-aws-sound-4.9.240-1.ph2.x86_64.rpm | size : 268K , sha256 : 
8bbd61166755312715941a4e80c74b1be06352407bb075188d7de7c8f66321e2 , build time : Thu, 22 Oct 2020 17:50:48 UTC
  
linux-esx-4.9.240-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
fcde1c8696e07b77e191b9aa0246a62282363d6c5158a431734ccc1ea124075e , build time : Thu, 22 Oct 2020 20:25:37 UTC
  
linux-sound-4.9.240-1.ph2.x86_64.rpm | size : 276K , sha256 : 
1a230ab9ef09fc96fe01e1e0c43e2ed88451cc76c31922c2acd69dd58812043b , build time : Thu, 22 Oct 2020 17:51:56 UTC
  
linux-aws-drivers-gpu-4.9.240-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
4925580d764bdf6b22c1787c1ff87ffe32643519e9925a7c9b62df5af62459ca , build time : Thu, 22 Oct 2020 17:50:48 UTC
  
linux-drivers-gpu-4.9.240-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
237d7b7a196ef63ea633d1c06e44ba86d3ff9117ceb9d632eb7054940532b4ae , build time : Thu, 22 Oct 2020 17:51:56 UTC
  
linux-secure-lkcm-4.9.240-1.ph2.x86_64.rpm | size : 28K , sha256 : 
9351adff568d12594b2fcb78e16f3a9239e6e814d1f779980b5e235bfc3f7cc1 , build time : Thu, 22 Oct 2020 17:47:58 UTC
  
linux-secure-devel-4.9.240-1.ph2.x86_64.rpm | size : 11M , sha256 : 
55a95ddb20c666efcfb5aeee2b1f720bffc2b32101f1e034b2fd0628b668c71f , build time : Thu, 22 Oct 2020 17:47:58 UTC
  
linux-secure-4.9.240-1.ph2.x86_64.rpm | size : 22M , sha256 : 
aebeb20c1b95320c64d8d2dfed933655d04e54221ed81e485eaca730b825905d , build time : Thu, 22 Oct 2020 20:26:20 UTC
  
linux-aws-devel-4.9.240-1.ph2.x86_64.rpm | size : 11M , sha256 : 
a90cca6f3d3195abe0447d8d176a923c689d0d46300369e6fe7891c0a777a4f8 , build time : Thu, 22 Oct 2020 17:50:48 UTC
  
linux-tools-4.9.240-1.ph2.x86_64.rpm | size : 8.3M , sha256 : 
5fc55aeca5365d135bec18080e9d54334d4318ca48504a4d53291ef70ac27204 , build time : Thu, 22 Oct 2020 17:51:56 UTC
  
linux-docs-4.9.240-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
f46603a96683b663c76c0b9fa6edbacc2d093c19205ecb3df987a7de0b1c0014 , build time : Thu, 22 Oct 2020 17:51:56 UTC
  
linux-devel-4.9.240-1.ph2.x86_64.rpm | size : 11M , sha256 : 
fb1071e40bccfc6c050738d2ad8fdc699e8c6d83ce4da38f205dcd1196ecf265 , build time : Thu, 22 Oct 2020 17:51:56 UTC
  
linux-aws-oprofile-4.9.240-1.ph2.x86_64.rpm | size : 40K , sha256 : 
666d3730cdc474d5eec5461a74870f35cb619bb319c399962474c46b7383a949 , build time : Thu, 22 Oct 2020 17:50:48 UTC
  
containerd-doc-1.2.14-1.ph2.x86_64.rpm | size : 12K , sha256 : 
0f71ae896d07983e830e1dac998ca81f21367010ffaff4aaaaaafd34fbe0fc6e , build time : Thu, 22 Oct 2020 17:23:56 UTC
  
containerd-extras-1.2.14-1.ph2.x86_64.rpm | size : 9.5M , sha256 : 
8ae7c07a34467ef9f9175249dc79db86928d4eda4f17ab106ed8cf76948b9aee , build time : Thu, 22 Oct 2020 17:23:56 UTC
  
containerd-1.2.14-1.ph2.x86_64.rpm | size : 24M , sha256 : 
a56328afd01184c09ee7b7d0b9cba7e0086cbd49877166f81b364a288076d3e8 , build time : Thu, 22 Oct 2020 17:23:56 UTC
