



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2026-5.0-91-0761
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2026-02-12
  
Affected Release: 5.0-91

## Details
  
Updates of ['linux-esx', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-esx - ['[CVE-2023-54271](https://nvd.nist.gov/vuln/detail/CVE-2023-54271)']
  
linux - ['[CVE-2023-54271](https://nvd.nist.gov/vuln/detail/CVE-2023-54271)']

### Moderate
  
linux-esx - ['[CVE-2026-22999](https://nvd.nist.gov/vuln/detail/CVE-2026-22999)']
  
linux - ['[CVE-2026-22999](https://nvd.nist.gov/vuln/detail/CVE-2026-22999)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-esx', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-esx-6.1.161-6.ph5.x86_64.rpm | size : 17M , sha256 : dba52db264627c085cfa45bdbe0a93c0f67a863853b6d293afae3a4c9bcbe67e , build time : Thu, 12 Feb 2026 12:19:19 UTC
  
linux-esx-devel-6.1.161-6.ph5.x86_64.rpm | size : 12M , sha256 : 6c3ea0962f4859e0dbd05e1e53d75460a3ba6c24fd2c8c5b50d9de0450ba2e74 , build time : Thu, 12 Feb 2026 12:19:19 UTC
  
linux-esx-docs-6.1.161-6.ph5.x86_64.rpm | size : 9.3M , sha256 : e0802b60de70c9cb3db82ad0e575b6d7c444fcd36598ce901ab65d5eff4bde8b , build time : Thu, 12 Feb 2026 12:19:19 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-10.0601161006.ph5.x86_64.rpm | size : 228K , sha256 : ef27ab04ffbad583efafd3117bf956bb0f12b0e60c603020c9986a8eeac25dda , build time : Thu, 12 Feb 2026 12:52:48 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-10.0601161006.ph5.x86_64.rpm | size : 12K , sha256 : 9cfe937d97bd144329c6650e8f7ebf7f2648c34a4394e040deeb015d532e62e0 , build time : Thu, 12 Feb 2026 12:52:48 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-9.0601161006.ph5.x86_64.rpm | size : 96K , sha256 : a08d153f4a5966ce190cd454d5b94a39b98bb4971cd131610ea02612505a295e , build time : Thu, 12 Feb 2026 12:52:48 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-9.0601161006.ph5.x86_64.rpm | size : 12K , sha256 : 7da013ce8530c50162e7197ce69b03501224a9df432944d492017e6594ce88af , build time : Thu, 12 Feb 2026 12:52:48 UTC
  
linux-esx-drivers-intel-ice-1.13.7-9.0601161006.ph5.x86_64.rpm | size : 456K , sha256 : f3baff8be915f17a55db6df1ee07056dd9c538362f7cb404377860cfa96523c1 , build time : Thu, 12 Feb 2026 12:54:07 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-9.0601161006.ph5.x86_64.rpm | size : 12K , sha256 : 242602c5d2361042e96a732898fae93bc00a253241e633b2851a3e4cdb8bbda9 , build time : Thu, 12 Feb 2026 12:54:07 UTC
  
linux-6.1.161-7.ph5.x86_64.rpm | size : 46M , sha256 : 0c9f50b257037e89f34809905a274b2451cd26898de18ef7ead3960ed7307990 , build time : Thu, 12 Feb 2026 12:19:19 UTC
  
linux-devel-6.1.161-7.ph5.x86_64.rpm | size : 13M , sha256 : a7f33ea3f8a22ddda3898cbb31857e9169e281cb91cf886015c1bb716be13845 , build time : Thu, 12 Feb 2026 12:19:19 UTC
  
linux-docs-6.1.161-7.ph5.x86_64.rpm | size : 9.3M , sha256 : 8387203822587588320c8986177dd7c5b1e61239bf50aecf6e941103cee3ca74 , build time : Thu, 12 Feb 2026 12:19:19 UTC
  
linux-drivers-gpu-6.1.161-7.ph5.x86_64.rpm | size : 5.2M , sha256 : 83217da0b1e7ef634de49f250ef736240d284a5cc80206bdec0c093365293b98 , build time : Thu, 12 Feb 2026 12:19:19 UTC
  
linux-drivers-intel-i40e-2.22.18-10.0601161007.ph5.x86_64.rpm | size : 268K , sha256 : 2bc93a4be9e8dde8a0e7e28c217c52d901a07761028a685bcbd33df3b606841c , build time : Thu, 12 Feb 2026 13:18:54 UTC
  
linux-drivers-intel-i40e-docs-2.22.18-10.0601161007.ph5.x86_64.rpm | size : 12K , sha256 : e7b61d0c26152892be5739aefe87812d3e6315d80f4a95e2ef2606b7622310b3 , build time : Thu, 12 Feb 2026 13:18:54 UTC
  
linux-drivers-intel-iavf-4.9.5-9.0601161007.ph5.x86_64.rpm | size : 108K , sha256 : f58d7a2c97211ea82941c1e5e329c05117a5dc6877c853bd104f649880ca9cdb , build time : Thu, 12 Feb 2026 13:18:53 UTC
  
linux-drivers-intel-iavf-docs-4.9.5-9.0601161007.ph5.x86_64.rpm | size : 12K , sha256 : c5454504077ca7394283995c9b91439c5d6316f7907468dc31e66567b457c15c , build time : Thu, 12 Feb 2026 13:18:53 UTC
  
linux-drivers-intel-ice-1.13.7-9.0601161007.ph5.x86_64.rpm | size : 524K , sha256 : 1abb79d3d6fbc2d4008400f2d708acdda4a678779d63c68f2041e407e53c0232 , build time : Thu, 12 Feb 2026 13:18:53 UTC
  
linux-drivers-intel-ice-docs-1.13.7-9.0601161007.ph5.x86_64.rpm | size : 12K , sha256 : dd05b4ffe9bb0246392cc9fd63c1cb0cab6e2c6cfdfa208c164dc9cbd24530d2 , build time : Thu, 12 Feb 2026 13:18:53 UTC
  
linux-drivers-sound-6.1.161-7.ph5.x86_64.rpm | size : 1012K , sha256 : e4703e1d10dd7e797a232f799d33d872b5b2e06ca4d9efb439862c3cd421a045 , build time : Thu, 12 Feb 2026 12:19:19 UTC
  
linux-esx-6.1.161-6.ph5.x86_64.rpm | size : 17M , sha256 : dba52db264627c085cfa45bdbe0a93c0f67a863853b6d293afae3a4c9bcbe67e , build time : Thu, 12 Feb 2026 12:19:19 UTC
  
linux-esx-devel-6.1.161-6.ph5.x86_64.rpm | size : 12M , sha256 : 6c3ea0962f4859e0dbd05e1e53d75460a3ba6c24fd2c8c5b50d9de0450ba2e74 , build time : Thu, 12 Feb 2026 12:19:19 UTC
  
linux-esx-docs-6.1.161-6.ph5.x86_64.rpm | size : 9.3M , sha256 : e0802b60de70c9cb3db82ad0e575b6d7c444fcd36598ce901ab65d5eff4bde8b , build time : Thu, 12 Feb 2026 12:19:19 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-10.0601161006.ph5.x86_64.rpm | size : 228K , sha256 : ef27ab04ffbad583efafd3117bf956bb0f12b0e60c603020c9986a8eeac25dda , build time : Thu, 12 Feb 2026 12:52:48 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-10.0601161006.ph5.x86_64.rpm | size : 12K , sha256 : 9cfe937d97bd144329c6650e8f7ebf7f2648c34a4394e040deeb015d532e62e0 , build time : Thu, 12 Feb 2026 12:52:48 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-9.0601161006.ph5.x86_64.rpm | size : 96K , sha256 : a08d153f4a5966ce190cd454d5b94a39b98bb4971cd131610ea02612505a295e , build time : Thu, 12 Feb 2026 12:52:48 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-9.0601161006.ph5.x86_64.rpm | size : 12K , sha256 : 7da013ce8530c50162e7197ce69b03501224a9df432944d492017e6594ce88af , build time : Thu, 12 Feb 2026 12:52:48 UTC
  
linux-esx-drivers-intel-ice-1.13.7-9.0601161006.ph5.x86_64.rpm | size : 456K , sha256 : f3baff8be915f17a55db6df1ee07056dd9c538362f7cb404377860cfa96523c1 , build time : Thu, 12 Feb 2026 12:54:07 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-9.0601161006.ph5.x86_64.rpm | size : 12K , sha256 : 242602c5d2361042e96a732898fae93bc00a253241e633b2851a3e4cdb8bbda9 , build time : Thu, 12 Feb 2026 12:54:07 UTC
  
linux-python3-perf-6.1.161-7.ph5.x86_64.rpm | size : 220K , sha256 : 0e045681867d47f10c81a90ca285a2284e692bccc1d8d6494d05c0d268edf32e , build time : Thu, 12 Feb 2026 12:19:19 UTC
  
linux-rt-6.1.161-6.ph5.x86_64.rpm | size : 33M , sha256 : 272d1d8cbda2d86d843ee97b384618882c727d2500bb51cf8e8052510ef21071 , build time : Thu, 12 Feb 2026 12:19:21 UTC
  
linux-rt-devel-6.1.161-6.ph5.x86_64.rpm | size : 12M , sha256 : 50d19de3ec311fd2aea3419a8e128ca35d06d69378f6ca7b52412c896f841829 , build time : Thu, 12 Feb 2026 12:19:21 UTC
  
linux-rt-docs-6.1.161-6.ph5.x86_64.rpm | size : 9.3M , sha256 : 1c18faa32c32134aa80fc4aa18ac2d8f73764cc93e1b9ec678b34db6b513235c , build time : Thu, 12 Feb 2026 12:19:21 UTC
  
linux-rt-drivers-intel-i40e-2.25.7-8.0601161006.ph5.x86_64.rpm | size : 260K , sha256 : 32aa2d6c03d7c3dbfd8224adbd8406913a0c048795c77d9725bba5e6221c5bb7 , build time : Thu, 12 Feb 2026 13:07:04 UTC
  
linux-rt-drivers-intel-i40e-docs-2.25.7-8.0601161006.ph5.x86_64.rpm | size : 12K , sha256 : 1a5ece560c3b01436305c5fe69619dc343a8ee6a47c3586c3b8de6328be8ca37 , build time : Thu, 12 Feb 2026 13:07:04 UTC
  
linux-rt-drivers-intel-iavf-4.11.1-7.0601161006.ph5.x86_64.rpm | size : 108K , sha256 : f468a2d5f8606656bd20d705b87c91adfe759c0a543dcdee99d1cf177d60bd95 , build time : Thu, 12 Feb 2026 13:07:03 UTC
  
linux-rt-drivers-intel-iavf-docs-4.11.1-7.0601161006.ph5.x86_64.rpm | size : 12K , sha256 : e5c577c2d3ba5ca6f3a0b5a51adc48259949cba753ba48ec6fa553ae94e23ea5 , build time : Thu, 12 Feb 2026 13:07:03 UTC
  
linux-rt-drivers-intel-ice-1.14.9-7.0601161006.ph5.x86_64.rpm | size : 500K , sha256 : ab628e9fc39a869d1089a915574c5dd3122cca273f2d0ff82c2bd296d17a99cb , build time : Thu, 12 Feb 2026 13:07:04 UTC
  
linux-rt-drivers-intel-ice-docs-1.14.9-7.0601161006.ph5.x86_64.rpm | size : 48K , sha256 : f27af0c87001f01d42c40110fce523f53451acd143f9d8fb70d8190ef57e27ad , build time : Thu, 12 Feb 2026 13:07:04 UTC
  
linux-rt-stalld-ebpf-plugin-6.1.161-6.ph5.x86_64.rpm | size : 80K , sha256 : d024dfd719b90259b47907fcf162c6cd679b450ea5669fb52676baf98ea6b3bb , build time : Thu, 12 Feb 2026 12:19:21 UTC
  
linux-tools-6.1.161-7.ph5.x86_64.rpm | size : 2.1M , sha256 : d445ab3fac2c787ce01b0707818c9735ebb488e2dcf4a09afa3af3b076b13fe0 , build time : Thu, 12 Feb 2026 12:19:19 UTC
