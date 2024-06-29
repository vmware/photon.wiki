



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-3.0-0661
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2023-10-05
  
Affected Release: 3.0

## Details
  
Updates of ['linux-rt', 'bindutils', 'linux-esx', 'linux-secure', 'linux-aws', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Important
  
bindutils - ['[CVE-2023-3341](https://nvd.nist.gov/vuln/detail/CVE-2023-3341)']

### Moderate
  
linux-rt - ['[CVE-2023-42754](https://nvd.nist.gov/vuln/detail/CVE-2023-42754)']
  
linux-esx - ['[CVE-2023-42754](https://nvd.nist.gov/vuln/detail/CVE-2023-42754)']
  
linux-secure - ['[CVE-2023-42754](https://nvd.nist.gov/vuln/detail/CVE-2023-42754)']
  
linux-aws - ['[CVE-2023-42754](https://nvd.nist.gov/vuln/detail/CVE-2023-42754)']
  
linux - ['[CVE-2023-42754](https://nvd.nist.gov/vuln/detail/CVE-2023-42754)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-rt', 'linux-esx', 'linux-secure', 'linux-aws', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-rt-4.19.295-3.ph3.x86_64.rpm | size : 21M , sha256 : 5ce9743ab75cb2af86affb8444157351bda692e8a0b0f9dc020d599564677831 , build time : Wed, 04 Oct 2023 18:46:37 UTC
  
linux-rt-devel-4.19.295-3.ph3.x86_64.rpm | size : 13M , sha256 : 2dcb41606176c38d7ec1f4b2cce99bedbdd438b5d864ef420731d69609d031f5 , build time : Wed, 04 Oct 2023 18:01:56 UTC
  
linux-rt-docs-4.19.295-3.ph3.x86_64.rpm | size : 8.2M , sha256 : 3329f27bc6c454614ef7e9d0557705f30d12d8769140238dae83a48542984462 , build time : Wed, 04 Oct 2023 18:01:56 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.295-3.ph3.x86_64.rpm | size : 220K , sha256 : 017f82dcee4eec49039b3f430f842623f4a858e49a21ef6c411bda92db5dc984 , build time : Wed, 04 Oct 2023 18:01:56 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.295-3.ph3.x86_64.rpm | size : 224K , sha256 : d41a674c29fd1a17467a3cd74521bcc5de1aed290b9dd0b0f8cb98e150e35489 , build time : Wed, 04 Oct 2023 18:01:56 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-4.19.295-3.ph3.x86_64.rpm | size : 224K , sha256 : 6ea5b8ab6f76d295fd1d83457d9cb21e2575815a35f37b9c92c924efd6037234 , build time : Wed, 04 Oct 2023 18:01:56 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-4.19.295-3.ph3.x86_64.rpm | size : 228K , sha256 : 5901e8e4596b7357e05957287e042c40884a32f3dc9172a78a239e11906d41ba , build time : Wed, 04 Oct 2023 18:01:56 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.295-3.ph3.x86_64.rpm | size : 80K , sha256 : 5f92a2948428cb7406f4e9d56bcb9972d329916a3fe24083d749857891b15c6d , build time : Wed, 04 Oct 2023 18:01:56 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.295-3.ph3.x86_64.rpm | size : 92K , sha256 : 8ba07d72f7980345b24e18d477975f773f6c36a3490080a452994087fdb4609b , build time : Wed, 04 Oct 2023 18:01:56 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.295-3.ph3.x86_64.rpm | size : 92K , sha256 : a6456e53412d63e0059957748b0d67accd143fdd3a347a3e5971aa87298fe6ce , build time : Wed, 04 Oct 2023 18:01:56 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-4.19.295-3.ph3.x86_64.rpm | size : 100K , sha256 : b9de2f356840436fd893eaca458ab0eff9c27ea1a2d72aeca26cec7c78439551 , build time : Wed, 04 Oct 2023 18:01:56 UTC
  
linux-rt-drivers-intel-iavf-4.9.1-4.19.295-3.ph3.x86_64.rpm | size : 104K , sha256 : 0ce2db1b006ea87054b9a4009add5f2f285d41786788356920c206b25e66bf57 , build time : Wed, 04 Oct 2023 18:01:56 UTC
  
linux-rt-drivers-intel-ice-1.11.14-4.19.295-3.ph3.x86_64.rpm | size : 420K , sha256 : dfc8c0f7ce43146debe2071d4067a23745754d6713def4d294a7f19014e1f629 , build time : Wed, 04 Oct 2023 18:01:56 UTC
  
linux-rt-drivers-intel-ice-1.12.6-4.19.295-3.ph3.x86_64.rpm | size : 428K , sha256 : da50b80bb9aaae3866c9c29d3eec68aac416107bfae6ef9c78b67c967866a86e , build time : Wed, 04 Oct 2023 18:01:56 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.295-3.ph3.x86_64.rpm | size : 348K , sha256 : 7e1230c6c9aed0c628020831fe94bdf481259de8e026e04ef78e0fe33a51c96f , build time : Wed, 04 Oct 2023 18:01:56 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.295-3.ph3.x86_64.rpm | size : 372K , sha256 : 5880b5ab5474979a34ec40f4fd10001686498308303715589d75b8eaed7c605d , build time : Wed, 04 Oct 2023 18:01:56 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.295-3.ph3.x86_64.rpm | size : 380K , sha256 : 2c87cc21480071d8084324f4d86ecf36d07688be0dcbab4288d295e88a95e2ec , build time : Wed, 04 Oct 2023 18:01:56 UTC
  
bindutils-9.16.42-2.ph3.x86_64.rpm | size : 4.8M , sha256 : d318c0a10d3fab61dbeed196152927188146717b70743c1dc94384c879f69aac , build time : Wed, 04 Oct 2023 17:29:43 UTC
  
linux-esx-4.19.295-3.ph3.x86_64.rpm | size : 12M , sha256 : df0033fde614e87ef84b5b4573ea6f5040af1f0e3b4b7d2a459b06c4057b510e , build time : Wed, 04 Oct 2023 18:44:49 UTC
  
linux-esx-devel-4.19.295-3.ph3.x86_64.rpm | size : 13M , sha256 : 1488e2f38be642652d6693163556691e2e3a7da5695e494234ef36691839ca74 , build time : Wed, 04 Oct 2023 17:56:13 UTC
  
linux-esx-docs-4.19.295-3.ph3.x86_64.rpm | size : 8.3M , sha256 : 120f0d2b7c488c20c461399e061b44f2c864ed16093e7be90ebdf7f1efdb7553 , build time : Wed, 04 Oct 2023 17:56:13 UTC
  
linux-esx-hmacgen-4.19.295-3.ph3.x86_64.rpm | size : 52K , sha256 : 064b7ee9cdbf1b7bf361b1c99d10e7b004233e6ea2b41eaa2e69abad50ace531 , build time : Wed, 04 Oct 2023 17:56:13 UTC
  
linux-secure-4.19.295-3.ph3.x86_64.rpm | size : 24M , sha256 : 24c90af7b2c660abaefcfc0c6255282c8c2a6845495a560adfd5aa46b2cad335 , build time : Wed, 04 Oct 2023 18:46:12 UTC
  
linux-secure-devel-4.19.295-3.ph3.x86_64.rpm | size : 13M , sha256 : cd3339002a8a1cabdc0904b16576a43ed18e880a13dd3f15aa441e960edb0fcc , build time : Wed, 04 Oct 2023 17:57:49 UTC
  
linux-secure-docs-4.19.295-3.ph3.x86_64.rpm | size : 8.2M , sha256 : dba6cccc1d87daac47a377de9fb4072cb0152497f7546effb7ef0f3b62449179 , build time : Wed, 04 Oct 2023 17:57:49 UTC
  
linux-secure-hmacgen-4.19.295-3.ph3.x86_64.rpm | size : 40K , sha256 : 2e7f00764e83a0014ab31c5927f542d529842d386c9e56702644b113138fc1fa , build time : Wed, 04 Oct 2023 17:57:49 UTC
  
linux-secure-lkcm-4.19.295-3.ph3.x86_64.rpm | size : 40K , sha256 : 36b4364339a5d3acd6fe2701259779c7513e8d84733e76fc528c8e3eefce6e1f , build time : Wed, 04 Oct 2023 17:57:49 UTC
  
linux-aws-4.19.295-3.ph3.x86_64.rpm | size : 17M , sha256 : 49b448b0c1f11672908bbda53ba2391e81a0a449820d648a035db9c67e94d839 , build time : Wed, 04 Oct 2023 17:57:32 UTC
  
linux-aws-devel-4.19.295-3.ph3.x86_64.rpm | size : 13M , sha256 : 318ec1cef83e6f1e678d667a270702f0d0680f261cc75bef6c93af0f9a5f7c71 , build time : Wed, 04 Oct 2023 17:57:32 UTC
  
linux-aws-docs-4.19.295-3.ph3.x86_64.rpm | size : 8.2M , sha256 : e74e9e66fa2f4b287e511cd38e5f286c6528da8e5e49919df33b02211dba7be7 , build time : Wed, 04 Oct 2023 17:57:32 UTC
  
linux-aws-drivers-gpu-4.19.295-3.ph3.x86_64.rpm | size : 1.6M , sha256 : 989684934bc2b061b7319ea339cb260d4c56c4388dcdef3dd733affec71e4564 , build time : Wed, 04 Oct 2023 17:57:32 UTC
  
linux-aws-hmacgen-4.19.295-3.ph3.x86_64.rpm | size : 32K , sha256 : 0aef77a926d48a47e2323fa2f98c10fec5396bd01deb02b17098a471b3786a43 , build time : Wed, 04 Oct 2023 17:57:32 UTC
  
linux-aws-oprofile-4.19.295-3.ph3.x86_64.rpm | size : 48K , sha256 : 63db518f6886422286b830b644ab6add4b73491862f4b8c943bbadee251fd6f6 , build time : Wed, 04 Oct 2023 17:57:32 UTC
  
linux-aws-sound-4.19.295-3.ph3.x86_64.rpm | size : 260K , sha256 : 77c623e4951251bc268a116bd44118bf6462fdf2907633634dc4dbe819798552 , build time : Wed, 04 Oct 2023 17:57:32 UTC
  
linux-4.19.295-3.ph3.x86_64.rpm | size : 23M , sha256 : 3491507b04b59c80dd624140c7e98227c1eaa6f077b5c37fa09200e9e3e5977c , build time : Wed, 04 Oct 2023 18:46:17 UTC
  
linux-aws-4.19.295-3.ph3.x86_64.rpm | size : 17M , sha256 : 49b448b0c1f11672908bbda53ba2391e81a0a449820d648a035db9c67e94d839 , build time : Wed, 04 Oct 2023 17:57:32 UTC
  
linux-aws-devel-4.19.295-3.ph3.x86_64.rpm | size : 13M , sha256 : 318ec1cef83e6f1e678d667a270702f0d0680f261cc75bef6c93af0f9a5f7c71 , build time : Wed, 04 Oct 2023 17:57:32 UTC
  
linux-aws-docs-4.19.295-3.ph3.x86_64.rpm | size : 8.2M , sha256 : e74e9e66fa2f4b287e511cd38e5f286c6528da8e5e49919df33b02211dba7be7 , build time : Wed, 04 Oct 2023 17:57:32 UTC
  
linux-aws-drivers-gpu-4.19.295-3.ph3.x86_64.rpm | size : 1.6M , sha256 : 989684934bc2b061b7319ea339cb260d4c56c4388dcdef3dd733affec71e4564 , build time : Wed, 04 Oct 2023 17:57:32 UTC
  
linux-aws-hmacgen-4.19.295-3.ph3.x86_64.rpm | size : 32K , sha256 : 0aef77a926d48a47e2323fa2f98c10fec5396bd01deb02b17098a471b3786a43 , build time : Wed, 04 Oct 2023 17:57:32 UTC
  
linux-aws-oprofile-4.19.295-3.ph3.x86_64.rpm | size : 48K , sha256 : 63db518f6886422286b830b644ab6add4b73491862f4b8c943bbadee251fd6f6 , build time : Wed, 04 Oct 2023 17:57:32 UTC
  
linux-aws-sound-4.19.295-3.ph3.x86_64.rpm | size : 260K , sha256 : 77c623e4951251bc268a116bd44118bf6462fdf2907633634dc4dbe819798552 , build time : Wed, 04 Oct 2023 17:57:32 UTC
  
linux-devel-4.19.295-3.ph3.x86_64.rpm | size : 13M , sha256 : ff9aa54b3e65e325bddcd26d89253c932a554ea4d3266e1831fb9e70b4661e00 , build time : Wed, 04 Oct 2023 18:01:16 UTC
  
linux-docs-4.19.295-3.ph3.x86_64.rpm | size : 8.3M , sha256 : 1bf1400f9858691efd2c43a6c61bc528243f7bd7b466b2bd7df3c0a226ec8521 , build time : Wed, 04 Oct 2023 18:01:16 UTC
  
linux-drivers-gpu-4.19.295-3.ph3.x86_64.rpm | size : 1.6M , sha256 : fe1132abbb0651b24effdba3ea3cc494385b357ce1c6744b0fdcb1e2687d754e , build time : Wed, 04 Oct 2023 18:01:16 UTC
  
linux-drivers-intel-sgx-4.19.295-3.ph3.x86_64.rpm | size : 60K , sha256 : 01f54f6bafbf8607cd3f6ac2580821e275f6e118394979c2f0e4eea1401c348e , build time : Wed, 04 Oct 2023 18:01:16 UTC
  
linux-drivers-sound-4.19.295-3.ph3.x86_64.rpm | size : 572K , sha256 : cd910b6eb07aa0cff216825069bf1e5e4d27940b31114db598e5328318fa3b0d , build time : Wed, 04 Oct 2023 18:01:16 UTC
  
linux-esx-4.19.295-3.ph3.x86_64.rpm | size : 12M , sha256 : df0033fde614e87ef84b5b4573ea6f5040af1f0e3b4b7d2a459b06c4057b510e , build time : Wed, 04 Oct 2023 18:44:49 UTC
  
linux-esx-devel-4.19.295-3.ph3.x86_64.rpm | size : 13M , sha256 : 1488e2f38be642652d6693163556691e2e3a7da5695e494234ef36691839ca74 , build time : Wed, 04 Oct 2023 17:56:13 UTC
  
linux-esx-docs-4.19.295-3.ph3.x86_64.rpm | size : 8.3M , sha256 : 120f0d2b7c488c20c461399e061b44f2c864ed16093e7be90ebdf7f1efdb7553 , build time : Wed, 04 Oct 2023 17:56:13 UTC
  
linux-esx-hmacgen-4.19.295-3.ph3.x86_64.rpm | size : 52K , sha256 : 064b7ee9cdbf1b7bf361b1c99d10e7b004233e6ea2b41eaa2e69abad50ace531 , build time : Wed, 04 Oct 2023 17:56:13 UTC
  
linux-hmacgen-4.19.295-3.ph3.x86_64.rpm | size : 52K , sha256 : 0a82e3110de423368f9be6444af791729495d7f2de0503c4bd589c5b9d9bd375 , build time : Wed, 04 Oct 2023 18:01:16 UTC
  
linux-oprofile-4.19.295-3.ph3.x86_64.rpm | size : 68K , sha256 : ae5450aece77137962a3812894b11595f0ae113caadee6b4a987b4e3771a1e1f , build time : Wed, 04 Oct 2023 18:01:16 UTC
  
linux-python3-perf-4.19.295-3.ph3.x86_64.rpm | size : 172K , sha256 : c7312b98656704dd1499f282f0673a05ef338996afe73aaf858468a07153a861 , build time : Wed, 04 Oct 2023 18:01:16 UTC
  
linux-rt-4.19.295-3.ph3.x86_64.rpm | size : 21M , sha256 : 5ce9743ab75cb2af86affb8444157351bda692e8a0b0f9dc020d599564677831 , build time : Wed, 04 Oct 2023 18:46:37 UTC
  
linux-rt-devel-4.19.295-3.ph3.x86_64.rpm | size : 13M , sha256 : 2dcb41606176c38d7ec1f4b2cce99bedbdd438b5d864ef420731d69609d031f5 , build time : Wed, 04 Oct 2023 18:01:56 UTC
  
linux-rt-docs-4.19.295-3.ph3.x86_64.rpm | size : 8.2M , sha256 : 3329f27bc6c454614ef7e9d0557705f30d12d8769140238dae83a48542984462 , build time : Wed, 04 Oct 2023 18:01:56 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.295-3.ph3.x86_64.rpm | size : 220K , sha256 : 017f82dcee4eec49039b3f430f842623f4a858e49a21ef6c411bda92db5dc984 , build time : Wed, 04 Oct 2023 18:01:56 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.295-3.ph3.x86_64.rpm | size : 224K , sha256 : d41a674c29fd1a17467a3cd74521bcc5de1aed290b9dd0b0f8cb98e150e35489 , build time : Wed, 04 Oct 2023 18:01:56 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-4.19.295-3.ph3.x86_64.rpm | size : 224K , sha256 : 6ea5b8ab6f76d295fd1d83457d9cb21e2575815a35f37b9c92c924efd6037234 , build time : Wed, 04 Oct 2023 18:01:56 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-4.19.295-3.ph3.x86_64.rpm | size : 228K , sha256 : 5901e8e4596b7357e05957287e042c40884a32f3dc9172a78a239e11906d41ba , build time : Wed, 04 Oct 2023 18:01:56 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.295-3.ph3.x86_64.rpm | size : 80K , sha256 : 5f92a2948428cb7406f4e9d56bcb9972d329916a3fe24083d749857891b15c6d , build time : Wed, 04 Oct 2023 18:01:56 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.295-3.ph3.x86_64.rpm | size : 92K , sha256 : 8ba07d72f7980345b24e18d477975f773f6c36a3490080a452994087fdb4609b , build time : Wed, 04 Oct 2023 18:01:56 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.295-3.ph3.x86_64.rpm | size : 92K , sha256 : a6456e53412d63e0059957748b0d67accd143fdd3a347a3e5971aa87298fe6ce , build time : Wed, 04 Oct 2023 18:01:56 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-4.19.295-3.ph3.x86_64.rpm | size : 100K , sha256 : b9de2f356840436fd893eaca458ab0eff9c27ea1a2d72aeca26cec7c78439551 , build time : Wed, 04 Oct 2023 18:01:56 UTC
  
linux-rt-drivers-intel-iavf-4.9.1-4.19.295-3.ph3.x86_64.rpm | size : 104K , sha256 : 0ce2db1b006ea87054b9a4009add5f2f285d41786788356920c206b25e66bf57 , build time : Wed, 04 Oct 2023 18:01:56 UTC
  
linux-rt-drivers-intel-ice-1.11.14-4.19.295-3.ph3.x86_64.rpm | size : 420K , sha256 : dfc8c0f7ce43146debe2071d4067a23745754d6713def4d294a7f19014e1f629 , build time : Wed, 04 Oct 2023 18:01:56 UTC
  
linux-rt-drivers-intel-ice-1.12.6-4.19.295-3.ph3.x86_64.rpm | size : 428K , sha256 : da50b80bb9aaae3866c9c29d3eec68aac416107bfae6ef9c78b67c967866a86e , build time : Wed, 04 Oct 2023 18:01:56 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.295-3.ph3.x86_64.rpm | size : 348K , sha256 : 7e1230c6c9aed0c628020831fe94bdf481259de8e026e04ef78e0fe33a51c96f , build time : Wed, 04 Oct 2023 18:01:56 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.295-3.ph3.x86_64.rpm | size : 372K , sha256 : 5880b5ab5474979a34ec40f4fd10001686498308303715589d75b8eaed7c605d , build time : Wed, 04 Oct 2023 18:01:56 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.295-3.ph3.x86_64.rpm | size : 380K , sha256 : 2c87cc21480071d8084324f4d86ecf36d07688be0dcbab4288d295e88a95e2ec , build time : Wed, 04 Oct 2023 18:01:56 UTC
  
linux-secure-4.19.295-3.ph3.x86_64.rpm | size : 24M , sha256 : 24c90af7b2c660abaefcfc0c6255282c8c2a6845495a560adfd5aa46b2cad335 , build time : Wed, 04 Oct 2023 18:46:12 UTC
  
linux-secure-devel-4.19.295-3.ph3.x86_64.rpm | size : 13M , sha256 : cd3339002a8a1cabdc0904b16576a43ed18e880a13dd3f15aa441e960edb0fcc , build time : Wed, 04 Oct 2023 17:57:49 UTC
  
linux-secure-docs-4.19.295-3.ph3.x86_64.rpm | size : 8.2M , sha256 : dba6cccc1d87daac47a377de9fb4072cb0152497f7546effb7ef0f3b62449179 , build time : Wed, 04 Oct 2023 17:57:49 UTC
  
linux-secure-hmacgen-4.19.295-3.ph3.x86_64.rpm | size : 40K , sha256 : 2e7f00764e83a0014ab31c5927f542d529842d386c9e56702644b113138fc1fa , build time : Wed, 04 Oct 2023 17:57:49 UTC
  
linux-secure-lkcm-4.19.295-3.ph3.x86_64.rpm | size : 40K , sha256 : 36b4364339a5d3acd6fe2701259779c7513e8d84733e76fc528c8e3eefce6e1f , build time : Wed, 04 Oct 2023 17:57:49 UTC
  
linux-tools-4.19.295-3.ph3.x86_64.rpm | size : 9.8M , sha256 : 2d0db3a59f9cbd7876a6c10f69cede79ec581e8df5fdd7c9142baa3c3c5079b1 , build time : Wed, 04 Oct 2023 18:01:16 UTC
