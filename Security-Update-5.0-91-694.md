



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2025-5.0-91-0694
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2025-11-28
  
Affected Release: 5.0-91

## Details
  
Updates of ['libpng', 'linux', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Important
  
libpng - ['[CVE-2025-64720](https://nvd.nist.gov/vuln/detail/CVE-2025-64720)', '[CVE-2025-65018](https://nvd.nist.gov/vuln/detail/CVE-2025-65018)']
  
linux - ['[CVE-2025-38636](https://nvd.nist.gov/vuln/detail/CVE-2025-38636)', '[CVE-2025-38361](https://nvd.nist.gov/vuln/detail/CVE-2025-38361)', '[CVE-2025-38081](https://nvd.nist.gov/vuln/detail/CVE-2025-38081)', '[CVE-2025-38201](https://nvd.nist.gov/vuln/detail/CVE-2025-38201)']
  
linux-esx - ['[CVE-2025-38636](https://nvd.nist.gov/vuln/detail/CVE-2025-38636)', '[CVE-2025-38361](https://nvd.nist.gov/vuln/detail/CVE-2025-38361)', '[CVE-2025-38081](https://nvd.nist.gov/vuln/detail/CVE-2025-38081)', '[CVE-2025-38201](https://nvd.nist.gov/vuln/detail/CVE-2025-38201)']

### Moderate
  
libpng - ['[CVE-2025-64505](https://nvd.nist.gov/vuln/detail/CVE-2025-64505)', '[CVE-2025-64506](https://nvd.nist.gov/vuln/detail/CVE-2025-64506)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
libpng-1.6.51-1.ph5.x86_64.rpm | size : 140K , sha256 : 97cd2110a2a6d85360e4cfe2f71d41f00e03e7f73e62669652e8ba063d6e0203 , build time : Fri, 28 Nov 2025 07:40:09 UTC
  
libpng-devel-1.6.51-1.ph5.x86_64.rpm | size : 240K , sha256 : 39cc5b7d771c04ff8c4edf4d4179d6972376d0f4d3c3f6965af865b800692d62 , build time : Fri, 28 Nov 2025 07:40:09 UTC
  
linux-6.1.158-8.ph5.x86_64.rpm | size : 46M , sha256 : 5531f128ab917c2bad2dfdef4f6736ac88cbfdd3a1febf0c2e4921de6b10eb80 , build time : Fri, 28 Nov 2025 07:40:44 UTC
  
linux-devel-6.1.158-8.ph5.x86_64.rpm | size : 13M , sha256 : 8b81c096e027fbadbeedfe029d7df2f250d8f9e413a7b786e1b4997e8b592dce , build time : Fri, 28 Nov 2025 07:40:44 UTC
  
linux-docs-6.1.158-8.ph5.x86_64.rpm | size : 9.3M , sha256 : 3ebeef09ad2660104a60fa3037e95072b5cc3b9ec2926b3e73202613cb53ea6a , build time : Fri, 28 Nov 2025 07:40:44 UTC
  
linux-drivers-gpu-6.1.158-8.ph5.x86_64.rpm | size : 5.2M , sha256 : f0bf8b5e13295ff37cfa9c81f112219d6231fafea9f589f2c8fac99ecdd1391e , build time : Fri, 28 Nov 2025 07:40:44 UTC
  
linux-drivers-intel-i40e-2.22.18-9.0601158008.ph5.x86_64.rpm | size : 268K , sha256 : d86d18cbeeffa80ec56e614efa39728e0fab064b054c02f05f7ab9d9903e091b , build time : Fri, 28 Nov 2025 08:41:14 UTC
  
linux-drivers-intel-i40e-docs-2.22.18-9.0601158008.ph5.x86_64.rpm | size : 12K , sha256 : 2d68c293be604257d6e7851bf4fde20a8e76e693a3424ea305d98d94e48d4a08 , build time : Fri, 28 Nov 2025 08:41:14 UTC
  
linux-drivers-intel-iavf-4.9.5-8.0601158008.ph5.x86_64.rpm | size : 108K , sha256 : 57da093c4178030a2fda0c9ff7f966a0b11a00011eea664c9a01079441f07405 , build time : Fri, 28 Nov 2025 08:41:13 UTC
  
linux-drivers-intel-iavf-docs-4.9.5-8.0601158008.ph5.x86_64.rpm | size : 12K , sha256 : 083accee5ba8e872b3e1fc2a5db79e71ea4e744eaff4bebe395e853952c835ff , build time : Fri, 28 Nov 2025 08:41:13 UTC
  
linux-drivers-intel-ice-1.13.7-8.0601158008.ph5.x86_64.rpm | size : 528K , sha256 : 3a282c7c6aecef8c883d020b62bdc57b199b404dfbf10b5e72ec18258fa034e7 , build time : Fri, 28 Nov 2025 08:41:13 UTC
  
linux-drivers-intel-ice-docs-1.13.7-8.0601158008.ph5.x86_64.rpm | size : 12K , sha256 : 6f33b25b134eb64184203dea78cf31f4a76e3f413259a55bda13825ee69db3f6 , build time : Fri, 28 Nov 2025 08:41:13 UTC
  
linux-drivers-sound-6.1.158-8.ph5.x86_64.rpm | size : 1012K , sha256 : 1ee22bd8bc72b99877bcb85642f5aa67de96815bcf631f21a7f3174f7749ed87 , build time : Fri, 28 Nov 2025 07:40:44 UTC
  
linux-esx-6.1.158-8.ph5.x86_64.rpm | size : 17M , sha256 : 0e307b6fdfa494bd960880e971589bb71a363c4488b2cdf16b5d66d18e75d90b , build time : Fri, 28 Nov 2025 07:40:42 UTC
  
linux-esx-devel-6.1.158-8.ph5.x86_64.rpm | size : 12M , sha256 : e1b918cafd364c4d1533745f56aa15bd42c85f77a7b09283978696236be31f81 , build time : Fri, 28 Nov 2025 07:40:42 UTC
  
linux-esx-docs-6.1.158-8.ph5.x86_64.rpm | size : 9.3M , sha256 : cd547d3d6d76a63e5be0a51f96d2ebe0bedfc8523a49bdea57fa05581dd83853 , build time : Fri, 28 Nov 2025 07:40:42 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-9.0601158008.ph5.x86_64.rpm | size : 232K , sha256 : b87c7e73cf8e01f3597cbac03b1ecd40e4082f0b2e172461c1d81001dbffb923 , build time : Fri, 28 Nov 2025 08:13:33 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-9.0601158008.ph5.x86_64.rpm | size : 12K , sha256 : a9c39ea1dfda389effd4c1993d5000ef90c428924c3d780e35da0bf5089d742e , build time : Fri, 28 Nov 2025 08:13:33 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-8.0601158008.ph5.x86_64.rpm | size : 96K , sha256 : 2ccdad63ba6135041545d7589cd0d8e823a9c0a5052620ee220d004a57dc1b01 , build time : Fri, 28 Nov 2025 08:13:33 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-8.0601158008.ph5.x86_64.rpm | size : 12K , sha256 : f705874e73b796f00213e8a9df8742b9e2ae4a9b026576a1762c4ee3ec20e0e1 , build time : Fri, 28 Nov 2025 08:13:33 UTC
  
linux-esx-drivers-intel-ice-1.13.7-8.0601158008.ph5.x86_64.rpm | size : 456K , sha256 : 4896395d438872078550fa036ae174346f19a05fc7837dfab4e3068ca8e01cca , build time : Fri, 28 Nov 2025 08:14:31 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-8.0601158008.ph5.x86_64.rpm | size : 12K , sha256 : 52bebbd98cab71d734c79cc11d4ce942645a399145c5eb4d2a5c585ec586b5a9 , build time : Fri, 28 Nov 2025 08:14:31 UTC
  
linux-python3-perf-6.1.158-8.ph5.x86_64.rpm | size : 216K , sha256 : 3236179a4b98f77dad2cdf1a0e6ccf77ce575f1301fc38b5f9483fe810da5b2c , build time : Fri, 28 Nov 2025 07:40:44 UTC
  
linux-rt-6.1.158-8.ph5.x86_64.rpm | size : 33M , sha256 : e73d3286dd9997ec49032ebf509f3acb449535a7d45ba8ade70b2a8899618ea6 , build time : Fri, 28 Nov 2025 07:40:46 UTC
  
linux-rt-devel-6.1.158-8.ph5.x86_64.rpm | size : 12M , sha256 : 5aa4a9b5fc20f4685cb83d15ae30e240470b97cac14910ef52f51d7435919d27 , build time : Fri, 28 Nov 2025 07:40:46 UTC
  
linux-rt-docs-6.1.158-8.ph5.x86_64.rpm | size : 9.3M , sha256 : b0da02e9b3066c71d6539f1f568ff1eb894ff8ff2dbb745c96412fc7096cd191 , build time : Fri, 28 Nov 2025 07:40:46 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-9.0601158008.ph5.x86_64.rpm | size : 252K , sha256 : fe9a898f43794af816f5cfc09bb940d80bc5d2d89be6299788ce1001a46a7d2a , build time : Fri, 28 Nov 2025 08:27:15 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-9.0601158008.ph5.x86_64.rpm | size : 256K , sha256 : 74add017a1cab20c96b81caf66f1f81ba0ad22c1d22f8eee6661307eb7269488 , build time : Fri, 28 Nov 2025 08:27:16 UTC
  
linux-rt-drivers-intel-i40e-2.25.7-7.0601158008.ph5.x86_64.rpm | size : 260K , sha256 : b20276c604256b65673f440ef9d42588b58f8a0f26b1f10a8833936912cd3a46 , build time : Fri, 28 Nov 2025 08:27:16 UTC
  
linux-rt-drivers-intel-i40e-docs-2.22.18-9.0601158008.ph5.x86_64.rpm | size : 12K , sha256 : b8ce1a25f99072981de160f7f211488d6c83ef16577ffd8cbaa77750df41915b , build time : Fri, 28 Nov 2025 08:27:15 UTC
  
linux-rt-drivers-intel-i40e-docs-2.23.17-9.0601158008.ph5.x86_64.rpm | size : 12K , sha256 : 3d78bd9add7d3cdfd5e5743a0a2afa234bbc4269eebc83c672fe5f867fca72d9 , build time : Fri, 28 Nov 2025 08:27:16 UTC
  
linux-rt-drivers-intel-i40e-docs-2.25.7-7.0601158008.ph5.x86_64.rpm | size : 12K , sha256 : b0ead9196fc38e4a41b08279aa6033a7d92578c647c9d1b0a7dd16bc18deee09 , build time : Fri, 28 Nov 2025 08:27:16 UTC
  
linux-rt-drivers-intel-iavf-4.11.1-6.0601158008.ph5.x86_64.rpm | size : 108K , sha256 : 5fa9ddb5e0ae1a129757b15c7fa0bf7a5b4e3acbc55086e8d7b01e371295925c , build time : Fri, 28 Nov 2025 08:28:31 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-8.0601158008.ph5.x86_64.rpm | size : 88K , sha256 : 4d1de4ba84fffcb7d384d82404d84c67de513d577291c3d03bb04df91cf141c9 , build time : Fri, 28 Nov 2025 08:28:31 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-8.0601158008.ph5.x86_64.rpm | size : 96K , sha256 : f958d8948e3c80886aa080bd06aee638b25f064808aece06f13081319fc2032b , build time : Fri, 28 Nov 2025 08:28:30 UTC
  
linux-rt-drivers-intel-iavf-4.9.5-8.0601158008.ph5.x86_64.rpm | size : 104K , sha256 : ad20f5eeeb8379f64055fead641c057ff588f9a197d5b1af3f2d7d7766173f77 , build time : Fri, 28 Nov 2025 08:29:24 UTC
  
linux-rt-drivers-intel-iavf-docs-4.11.1-6.0601158008.ph5.x86_64.rpm | size : 12K , sha256 : ac39cf9d61d5021700174de1963277cbc7d0c1d48df243978d1bdb2d63be14fc , build time : Fri, 28 Nov 2025 08:28:31 UTC
  
linux-rt-drivers-intel-iavf-docs-4.5.3-8.0601158008.ph5.x86_64.rpm | size : 12K , sha256 : 0d7c7f7b9718679fdf435a1dbc53445962bad5a8b1c15354d5cc41b7705afb44 , build time : Fri, 28 Nov 2025 08:28:31 UTC
  
linux-rt-drivers-intel-iavf-docs-4.8.2-8.0601158008.ph5.x86_64.rpm | size : 12K , sha256 : 099bfd82bf11c0975597383e2a8a09ec30b98c3508e743e4bf6c1a72e73436d3 , build time : Fri, 28 Nov 2025 08:28:30 UTC
  
linux-rt-drivers-intel-iavf-docs-4.9.5-8.0601158008.ph5.x86_64.rpm | size : 12K , sha256 : 0afbe7120fe229c179daf0411fc3f67e5f4ea9d09f9e1ec11ea09a561394d219 , build time : Fri, 28 Nov 2025 08:29:24 UTC
  
linux-rt-drivers-intel-ice-1.11.14-8.0601158008.ph5.x86_64.rpm | size : 464K , sha256 : 2856a1cabdb6614a83543b5295cb247fa435fd0205b2c326de040c42da4d439a , build time : Fri, 28 Nov 2025 08:29:31 UTC
  
linux-rt-drivers-intel-ice-1.12.7-8.0601158008.ph5.x86_64.rpm | size : 480K , sha256 : 58da0e7d311060b4b5e021203a963a209548525bdfe6225c486e95a0fe3d552a , build time : Fri, 28 Nov 2025 08:29:39 UTC
  
linux-rt-drivers-intel-ice-1.13.7-8.0601158008.ph5.x86_64.rpm | size : 492K , sha256 : 4bff352a3a7e3cecbfc144ad6e9a2a2e092a05459ccfb33b6e5ba52d001abc60 , build time : Fri, 28 Nov 2025 08:30:26 UTC
  
linux-rt-drivers-intel-ice-1.14.9-6.0601158008.ph5.x86_64.rpm | size : 500K , sha256 : 979ceac27376415738d8ebc9957795c13d952021e12a131f3e7cb77b83738dd3 , build time : Fri, 28 Nov 2025 08:30:52 UTC
  
linux-rt-drivers-intel-ice-1.9.11-8.0601158008.ph5.x86_64.rpm | size : 420K , sha256 : 3425b3687fc8a77124287dc09bbbca0a3c6ffedebff7d6063f3a5327a401b01d , build time : Fri, 28 Nov 2025 08:31:13 UTC
  
linux-rt-drivers-intel-ice-docs-1.11.14-8.0601158008.ph5.x86_64.rpm | size : 12K , sha256 : 2060ad8061c8803b40c55ee87b78a11afa554fdcefcb6b6b432e305a25a27ac6 , build time : Fri, 28 Nov 2025 08:29:31 UTC
  
linux-rt-drivers-intel-ice-docs-1.12.7-8.0601158008.ph5.x86_64.rpm | size : 12K , sha256 : ae5bdc83f0d22cffab6fa18fa17cd8ce52782b5c087417f499f364290c632f9d , build time : Fri, 28 Nov 2025 08:29:39 UTC
  
linux-rt-drivers-intel-ice-docs-1.13.7-8.0601158008.ph5.x86_64.rpm | size : 12K , sha256 : ce72a334de2f90f666fe13408b79d5060a1f3283e4ed16cdf0737383a0c94079 , build time : Fri, 28 Nov 2025 08:30:26 UTC
  
linux-rt-drivers-intel-ice-docs-1.14.9-6.0601158008.ph5.x86_64.rpm | size : 52K , sha256 : e8fed6ce5c6ff12bbd30ec004b68123f44ece3f03620f5a5955b1489425d119f , build time : Fri, 28 Nov 2025 08:30:52 UTC
  
linux-rt-drivers-intel-ice-docs-1.9.11-8.0601158008.ph5.x86_64.rpm | size : 12K , sha256 : 25fe346b1f0c1da06b4f90f4dd9debb9c9eafb1d21f2dc596bb97d35c338d6de , build time : Fri, 28 Nov 2025 08:31:13 UTC
  
linux-rt-stalld-ebpf-plugin-6.1.158-8.ph5.x86_64.rpm | size : 80K , sha256 : 5f6163b957325d0d0b2fe4e7176ede09ea21bae7e1fe24107b6e29a8d4775d2f , build time : Fri, 28 Nov 2025 07:40:46 UTC
  
linux-tools-6.1.158-8.ph5.x86_64.rpm | size : 2.1M , sha256 : eea623edf0361045d13f037e0af50e9de98f470e331f00a81498ab594595143c , build time : Fri, 28 Nov 2025 07:40:44 UTC
  
linux-esx-6.1.158-8.ph5.x86_64.rpm | size : 17M , sha256 : 0e307b6fdfa494bd960880e971589bb71a363c4488b2cdf16b5d66d18e75d90b , build time : Fri, 28 Nov 2025 07:40:42 UTC
  
linux-esx-devel-6.1.158-8.ph5.x86_64.rpm | size : 12M , sha256 : e1b918cafd364c4d1533745f56aa15bd42c85f77a7b09283978696236be31f81 , build time : Fri, 28 Nov 2025 07:40:42 UTC
  
linux-esx-docs-6.1.158-8.ph5.x86_64.rpm | size : 9.3M , sha256 : cd547d3d6d76a63e5be0a51f96d2ebe0bedfc8523a49bdea57fa05581dd83853 , build time : Fri, 28 Nov 2025 07:40:42 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-9.0601158008.ph5.x86_64.rpm | size : 232K , sha256 : b87c7e73cf8e01f3597cbac03b1ecd40e4082f0b2e172461c1d81001dbffb923 , build time : Fri, 28 Nov 2025 08:13:33 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-9.0601158008.ph5.x86_64.rpm | size : 12K , sha256 : a9c39ea1dfda389effd4c1993d5000ef90c428924c3d780e35da0bf5089d742e , build time : Fri, 28 Nov 2025 08:13:33 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-8.0601158008.ph5.x86_64.rpm | size : 96K , sha256 : 2ccdad63ba6135041545d7589cd0d8e823a9c0a5052620ee220d004a57dc1b01 , build time : Fri, 28 Nov 2025 08:13:33 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-8.0601158008.ph5.x86_64.rpm | size : 12K , sha256 : f705874e73b796f00213e8a9df8742b9e2ae4a9b026576a1762c4ee3ec20e0e1 , build time : Fri, 28 Nov 2025 08:13:33 UTC
  
linux-esx-drivers-intel-ice-1.13.7-8.0601158008.ph5.x86_64.rpm | size : 456K , sha256 : 4896395d438872078550fa036ae174346f19a05fc7837dfab4e3068ca8e01cca , build time : Fri, 28 Nov 2025 08:14:31 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-8.0601158008.ph5.x86_64.rpm | size : 12K , sha256 : 52bebbd98cab71d734c79cc11d4ce942645a399145c5eb4d2a5c585ec586b5a9 , build time : Fri, 28 Nov 2025 08:14:31 UTC
