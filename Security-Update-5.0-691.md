



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2025-5.0-0691
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2025-11-27
  
Affected Release: 5.0

## Details
  
Updates of ['cifs-utils', 'linux-esx', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-esx - ['[CVE-2025-40149](https://nvd.nist.gov/vuln/detail/CVE-2025-40149)', '[CVE-2025-37750](https://nvd.nist.gov/vuln/detail/CVE-2025-37750)']
  
linux - ['[CVE-2025-40149](https://nvd.nist.gov/vuln/detail/CVE-2025-40149)', '[CVE-2025-37750](https://nvd.nist.gov/vuln/detail/CVE-2025-37750)']

### Moderate
  
cifs-utils - ['[CVE-2025-2312](https://nvd.nist.gov/vuln/detail/CVE-2025-2312)']
  
linux-esx - ['[CVE-2025-38556](https://nvd.nist.gov/vuln/detail/CVE-2025-38556)']
  
linux - ['[CVE-2025-38556](https://nvd.nist.gov/vuln/detail/CVE-2025-38556)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-esx', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
cifs-utils-7.4-1.ph5.x86_64.rpm | size : 40K , sha256 : c32716799e7eabdbaff04a4037ff6447a5b27cf72296e76c575b9048d9208085 , build time : Thu, 27 Nov 2025 12:40:31 UTC
  
cifs-utils-devel-7.4-1.ph5.x86_64.rpm | size : 12K , sha256 : 8c860f154d8b87400238c5ab5c508a19a2c19f3c8011a4ea96ddb4b2ffb8624d , build time : Thu, 27 Nov 2025 12:40:31 UTC
  
linux-esx-6.1.158-7.ph5.x86_64.rpm | size : 17M , sha256 : 793d5f83fa20e7c7b9e07e16a8c91897d86ef4c0e84d707772970b43294326a7 , build time : Thu, 27 Nov 2025 12:41:05 UTC
  
linux-esx-devel-6.1.158-7.ph5.x86_64.rpm | size : 12M , sha256 : b784c2d866bbd93a78e03850c557f914cf26e948c88665d23e3f57fb0eb4835e , build time : Thu, 27 Nov 2025 12:41:05 UTC
  
linux-esx-docs-6.1.158-7.ph5.x86_64.rpm | size : 9.3M , sha256 : 2b25206ed0f675d92a2273f51202f069219e1de0879d39204d7b56bd6a89c867 , build time : Thu, 27 Nov 2025 12:41:05 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-9.0601158007.ph5.x86_64.rpm | size : 232K , sha256 : f9e787f806b29e177624ba2d24f3c77a380c6701e6044d591887060906be266d , build time : Thu, 27 Nov 2025 13:14:21 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-9.0601158007.ph5.x86_64.rpm | size : 12K , sha256 : e362eb54d35b5324fa842f88a84129256dd69467d90a4bbca0324b36d0dd395b , build time : Thu, 27 Nov 2025 13:14:21 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-8.0601158007.ph5.x86_64.rpm | size : 96K , sha256 : b242e0145bf76bd0287b8acd77fc6c55f1d36f610ad15a5be3da2f12d3fcd92d , build time : Thu, 27 Nov 2025 13:14:21 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-8.0601158007.ph5.x86_64.rpm | size : 12K , sha256 : e6cd653f781313f2f20974b86323335625fc907ee35911cf027c2e178b735a57 , build time : Thu, 27 Nov 2025 13:14:21 UTC
  
linux-esx-drivers-intel-ice-1.13.7-8.0601158007.ph5.x86_64.rpm | size : 456K , sha256 : 50eee1faa1db67afb2ebb91d936a032565b9ccdc3983c6d6bdedfcd614b0b731 , build time : Thu, 27 Nov 2025 13:15:18 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-8.0601158007.ph5.x86_64.rpm | size : 12K , sha256 : b33291f4f96d51f9bc67627147666eab737a36672ceef593a9053e8a07ae52c4 , build time : Thu, 27 Nov 2025 13:15:18 UTC
  
linux-6.1.158-7.ph5.x86_64.rpm | size : 46M , sha256 : d545ec2507d1c0eafc5b325b663106a4c6707d7ed16f066b8515dbce89794eaa , build time : Thu, 27 Nov 2025 12:41:04 UTC
  
linux-devel-6.1.158-7.ph5.x86_64.rpm | size : 13M , sha256 : 52b5a49a907a45987c621071731825f3ab62055de9c031c5fd8a95fe604e759a , build time : Thu, 27 Nov 2025 12:41:04 UTC
  
linux-docs-6.1.158-7.ph5.x86_64.rpm | size : 9.3M , sha256 : 09eb37929810e0958361ea2be4e900f31a04d1b0ffd0a9d7e32cb6cfdfab38a3 , build time : Thu, 27 Nov 2025 12:41:04 UTC
  
linux-drivers-gpu-6.1.158-7.ph5.x86_64.rpm | size : 5.2M , sha256 : 31382d07383c5a1243f7680143b1239d06e74d62e66cbfe4b86c082342896fd4 , build time : Thu, 27 Nov 2025 12:41:04 UTC
  
linux-drivers-intel-i40e-2.22.18-9.0601158007.ph5.x86_64.rpm | size : 268K , sha256 : a917e56856c886621d73916b02a8a775e60241321fd26a12f2d8143dbf29d584 , build time : Thu, 27 Nov 2025 13:38:39 UTC
  
linux-drivers-intel-i40e-docs-2.22.18-9.0601158007.ph5.x86_64.rpm | size : 12K , sha256 : 1936eb16ee960c0ed3cde746e0887c9069d212e754fac89bd7e678f7a6ddd968 , build time : Thu, 27 Nov 2025 13:38:39 UTC
  
linux-drivers-intel-iavf-4.9.5-8.0601158007.ph5.x86_64.rpm | size : 108K , sha256 : 91d84153a28baa04137a908052a8a34918199503d5e8a274ef631499cc4dba9a , build time : Thu, 27 Nov 2025 13:38:39 UTC
  
linux-drivers-intel-iavf-docs-4.9.5-8.0601158007.ph5.x86_64.rpm | size : 12K , sha256 : 1bc2f7c86243f97986cc1da646a7dd996afdf86d5238168a6f09418e75807e22 , build time : Thu, 27 Nov 2025 13:38:39 UTC
  
linux-drivers-intel-ice-1.13.7-8.0601158007.ph5.x86_64.rpm | size : 528K , sha256 : 9fef76ddd375ce140bdcbf88d4172703943ae29c6ee2b535dc60dded4b59dbaf , build time : Thu, 27 Nov 2025 13:38:39 UTC
  
linux-drivers-intel-ice-docs-1.13.7-8.0601158007.ph5.x86_64.rpm | size : 12K , sha256 : b6ef7a2781bca08d4fc3c9101528f75700bc35b66aa405977fff7c92852e8f62 , build time : Thu, 27 Nov 2025 13:38:39 UTC
  
linux-drivers-sound-6.1.158-7.ph5.x86_64.rpm | size : 1012K , sha256 : 927ae6d9809a12e35ddf44a29562fbe1056def83f95d5852879dc1a5b0a79d1c , build time : Thu, 27 Nov 2025 12:41:04 UTC
  
linux-esx-6.1.158-7.ph5.x86_64.rpm | size : 17M , sha256 : 793d5f83fa20e7c7b9e07e16a8c91897d86ef4c0e84d707772970b43294326a7 , build time : Thu, 27 Nov 2025 12:41:05 UTC
  
linux-esx-devel-6.1.158-7.ph5.x86_64.rpm | size : 12M , sha256 : b784c2d866bbd93a78e03850c557f914cf26e948c88665d23e3f57fb0eb4835e , build time : Thu, 27 Nov 2025 12:41:05 UTC
  
linux-esx-docs-6.1.158-7.ph5.x86_64.rpm | size : 9.3M , sha256 : 2b25206ed0f675d92a2273f51202f069219e1de0879d39204d7b56bd6a89c867 , build time : Thu, 27 Nov 2025 12:41:05 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-9.0601158007.ph5.x86_64.rpm | size : 232K , sha256 : f9e787f806b29e177624ba2d24f3c77a380c6701e6044d591887060906be266d , build time : Thu, 27 Nov 2025 13:14:21 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-9.0601158007.ph5.x86_64.rpm | size : 12K , sha256 : e362eb54d35b5324fa842f88a84129256dd69467d90a4bbca0324b36d0dd395b , build time : Thu, 27 Nov 2025 13:14:21 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-8.0601158007.ph5.x86_64.rpm | size : 96K , sha256 : b242e0145bf76bd0287b8acd77fc6c55f1d36f610ad15a5be3da2f12d3fcd92d , build time : Thu, 27 Nov 2025 13:14:21 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-8.0601158007.ph5.x86_64.rpm | size : 12K , sha256 : e6cd653f781313f2f20974b86323335625fc907ee35911cf027c2e178b735a57 , build time : Thu, 27 Nov 2025 13:14:21 UTC
  
linux-esx-drivers-intel-ice-1.13.7-8.0601158007.ph5.x86_64.rpm | size : 456K , sha256 : 50eee1faa1db67afb2ebb91d936a032565b9ccdc3983c6d6bdedfcd614b0b731 , build time : Thu, 27 Nov 2025 13:15:18 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-8.0601158007.ph5.x86_64.rpm | size : 12K , sha256 : b33291f4f96d51f9bc67627147666eab737a36672ceef593a9053e8a07ae52c4 , build time : Thu, 27 Nov 2025 13:15:18 UTC
  
linux-python3-perf-6.1.158-7.ph5.x86_64.rpm | size : 216K , sha256 : f18d8a1f5423799a4b883c137d75f18d993fa3d67e5d33f1f9f606ae0b230f7c , build time : Thu, 27 Nov 2025 12:41:04 UTC
  
linux-rt-6.1.158-7.ph5.x86_64.rpm | size : 33M , sha256 : 22725edc7a8c0c3762efc5d0996f2a38c91ee3ab50808c5138a74152057924d5 , build time : Thu, 27 Nov 2025 12:41:06 UTC
  
linux-rt-devel-6.1.158-7.ph5.x86_64.rpm | size : 12M , sha256 : 6b484c9555eadc9e80b10f26e6dbf91e746453064a6095764ec94db7a410fdcd , build time : Thu, 27 Nov 2025 12:41:06 UTC
  
linux-rt-docs-6.1.158-7.ph5.x86_64.rpm | size : 9.3M , sha256 : a8e73cff195e406104036591303963a9f9f464940b2a6b0f655bba309c711475 , build time : Thu, 27 Nov 2025 12:41:06 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-9.0601158007.ph5.x86_64.rpm | size : 252K , sha256 : 034646e675662568235599c31e0bf0717a20cd94ecf15cd1c3004173cd6df6c6 , build time : Thu, 27 Nov 2025 13:29:58 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-9.0601158007.ph5.x86_64.rpm | size : 256K , sha256 : c2d74b278d8a9ea92016c4ba127ff0daa06437b4020229e144e2b66097ec921b , build time : Thu, 27 Nov 2025 13:29:58 UTC
  
linux-rt-drivers-intel-i40e-2.25.7-7.0601158007.ph5.x86_64.rpm | size : 260K , sha256 : f8d7d65c2bb178ea96600cb2fb31eac809ae8d281267693cab75e09f02afc3a4 , build time : Thu, 27 Nov 2025 13:29:58 UTC
  
linux-rt-drivers-intel-i40e-docs-2.22.18-9.0601158007.ph5.x86_64.rpm | size : 12K , sha256 : 9ffbc4fe505514c0c1ba06c3b1e99eb4441c1e74aca4f03ede9655b75835a58c , build time : Thu, 27 Nov 2025 13:29:58 UTC
  
linux-rt-drivers-intel-i40e-docs-2.23.17-9.0601158007.ph5.x86_64.rpm | size : 12K , sha256 : 2fb58999c9ddc9c173ccea2bd3861b0193fdc401260dded7f81260470bd7d743 , build time : Thu, 27 Nov 2025 13:29:58 UTC
  
linux-rt-drivers-intel-i40e-docs-2.25.7-7.0601158007.ph5.x86_64.rpm | size : 12K , sha256 : 5b39b14e236a5eb216d9a3563eeac329fef1260175d367632c1a164f32282602 , build time : Thu, 27 Nov 2025 13:29:58 UTC
  
linux-rt-drivers-intel-iavf-4.11.1-6.0601158007.ph5.x86_64.rpm | size : 108K , sha256 : c3d79496615528105439203e1a2360bdefe8a5fef604daae29d20437e49c33f7 , build time : Thu, 27 Nov 2025 13:31:05 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-8.0601158007.ph5.x86_64.rpm | size : 88K , sha256 : dbf0acc94a1642c02aca8354baa4b18da1f4d97346e5ed0bd8aa581a4fb032b6 , build time : Thu, 27 Nov 2025 13:31:09 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-8.0601158007.ph5.x86_64.rpm | size : 96K , sha256 : e44a1b26d697933719818e0c567837959a4bd406d0c6c0e0e7f3ffaf4f02eac2 , build time : Thu, 27 Nov 2025 13:31:13 UTC
  
linux-rt-drivers-intel-iavf-4.9.5-8.0601158007.ph5.x86_64.rpm | size : 104K , sha256 : ec5b8b5db592359d435ccf71c7e4cf9222622d0b98e58ec555033194fd8db5eb , build time : Thu, 27 Nov 2025 13:31:56 UTC
  
linux-rt-drivers-intel-iavf-docs-4.11.1-6.0601158007.ph5.x86_64.rpm | size : 12K , sha256 : 815d34dfe01212a8a57cf5e719ac47f1697c9bd153439b7c61b90d3dbdd0181e , build time : Thu, 27 Nov 2025 13:31:05 UTC
  
linux-rt-drivers-intel-iavf-docs-4.5.3-8.0601158007.ph5.x86_64.rpm | size : 12K , sha256 : 3e85c879d56551eccb3b21f636b715986b5ed612999a53872e3284cd3f8df3b4 , build time : Thu, 27 Nov 2025 13:31:09 UTC
  
linux-rt-drivers-intel-iavf-docs-4.8.2-8.0601158007.ph5.x86_64.rpm | size : 12K , sha256 : 4e8c235a74f858275ff1d723452e6caceafd4093d57548790151725150da508f , build time : Thu, 27 Nov 2025 13:31:13 UTC
  
linux-rt-drivers-intel-iavf-docs-4.9.5-8.0601158007.ph5.x86_64.rpm | size : 12K , sha256 : bf6e0fba08f6551f7c908c9a810b03c36ceb8951f4f195ae0b3da316b00531ed , build time : Thu, 27 Nov 2025 13:31:56 UTC
  
linux-rt-drivers-intel-ice-1.11.14-8.0601158007.ph5.x86_64.rpm | size : 464K , sha256 : 70fc8af3dcd5140cfc050091b308a070a736a9439df8040c17c3dc279087cbaf , build time : Thu, 27 Nov 2025 13:32:02 UTC
  
linux-rt-drivers-intel-ice-1.12.7-8.0601158007.ph5.x86_64.rpm | size : 480K , sha256 : db0433d7d68e5209456af010d320f0f0f80d07b4fe930b969f62f151810bccd4 , build time : Thu, 27 Nov 2025 13:32:10 UTC
  
linux-rt-drivers-intel-ice-1.13.7-8.0601158007.ph5.x86_64.rpm | size : 492K , sha256 : c4259b8ef936e3286ec1e6b3ca09d22e9f3f4828e9f6840179cb2e8db8ce5116 , build time : Thu, 27 Nov 2025 13:32:57 UTC
  
linux-rt-drivers-intel-ice-1.14.9-6.0601158007.ph5.x86_64.rpm | size : 500K , sha256 : a2610232fe5745aee3a0dd16594acf79f6dcfb3579ca775078f507aaa09191dc , build time : Thu, 27 Nov 2025 13:33:29 UTC
  
linux-rt-drivers-intel-ice-1.9.11-8.0601158007.ph5.x86_64.rpm | size : 420K , sha256 : ec1977b4a76293bf604aea07fd5689daa3af9507aa7f92413c5641e2071e2a19 , build time : Thu, 27 Nov 2025 13:33:44 UTC
  
linux-rt-drivers-intel-ice-docs-1.11.14-8.0601158007.ph5.x86_64.rpm | size : 12K , sha256 : 0c8e362dd7ce70998cc0aac2ec954502b1de359d0ca9d2486f6cf0e6ee13de26 , build time : Thu, 27 Nov 2025 13:32:02 UTC
  
linux-rt-drivers-intel-ice-docs-1.12.7-8.0601158007.ph5.x86_64.rpm | size : 12K , sha256 : a2d2636e8dd2c915cefeb93aabaa34b487794ca10c52242969c7b7acf4912d1e , build time : Thu, 27 Nov 2025 13:32:10 UTC
  
linux-rt-drivers-intel-ice-docs-1.13.7-8.0601158007.ph5.x86_64.rpm | size : 12K , sha256 : b1acdf6771cc87fb4b96d1767cf0d95300a8cb07b28fb48e87c849142baa219b , build time : Thu, 27 Nov 2025 13:32:57 UTC
  
linux-rt-drivers-intel-ice-docs-1.14.9-6.0601158007.ph5.x86_64.rpm | size : 52K , sha256 : 90371244f639831f7dd26f1f8890431c4202b33fce9dff0fdab06b54fa062c51 , build time : Thu, 27 Nov 2025 13:33:29 UTC
  
linux-rt-drivers-intel-ice-docs-1.9.11-8.0601158007.ph5.x86_64.rpm | size : 12K , sha256 : 49f19bdff2c8dce1c632156a04fb92c8cbfa1a7d536cfa062226332d02ada913 , build time : Thu, 27 Nov 2025 13:33:44 UTC
  
linux-rt-stalld-ebpf-plugin-6.1.158-7.ph5.x86_64.rpm | size : 80K , sha256 : a602763f5e55c3d24be0d27d824a51128baf42f642ea3da41988f0f440367735 , build time : Thu, 27 Nov 2025 12:41:06 UTC
  
linux-tools-6.1.158-7.ph5.x86_64.rpm | size : 2.1M , sha256 : 034e9cd9820c642f93136166096f3d856b9a73d540aa9afbcc4d5d7eff5b32bb , build time : Thu, 27 Nov 2025 12:41:04 UTC
