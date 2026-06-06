



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2026-5.0-0861
  
Type            : Security
  
Severity        : ['Critical', 'Important']
  
Issue date      : 2026-06-02
  
Affected Release: 5.0

## Details
  
Updates of ['rsync', 'linux', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
linux - ['[CVE-2026-43083](https://nvd.nist.gov/vuln/detail/CVE-2026-43083)', '[BDSA-2026-9376](https://nvd.nist.gov/vuln/detail/BDSA-2026-9376)']
  
linux-esx - ['[CVE-2026-43083](https://nvd.nist.gov/vuln/detail/CVE-2026-43083)', '[BDSA-2026-9376](https://nvd.nist.gov/vuln/detail/BDSA-2026-9376)']

### Important
  
rsync - ['[CVE-2026-41035](https://nvd.nist.gov/vuln/detail/CVE-2026-41035)']
  
linux - ['[CVE-2026-31613](https://nvd.nist.gov/vuln/detail/CVE-2026-31613)', '[CVE-2026-31648](https://nvd.nist.gov/vuln/detail/CVE-2026-31648)', '[CVE-2026-31663](https://nvd.nist.gov/vuln/detail/CVE-2026-31663)', '[CVE-2026-23447](https://nvd.nist.gov/vuln/detail/CVE-2026-23447)']
  
linux-esx - ['[CVE-2026-31613](https://nvd.nist.gov/vuln/detail/CVE-2026-31613)', '[CVE-2026-31648](https://nvd.nist.gov/vuln/detail/CVE-2026-31648)', '[CVE-2026-31663](https://nvd.nist.gov/vuln/detail/CVE-2026-31663)', '[CVE-2026-23447](https://nvd.nist.gov/vuln/detail/CVE-2026-23447)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
rsync-3.4.1-3.ph5.x86_64.rpm | size : 340K , sha256 : 72230b912a1ab009c6c4f8c73ee967e930feb7a6e120fb26b2ff0ca2e5d655a9 , build time : Tue, 02 Jun 2026 07:52:18 UTC
  
linux-6.12.87-2.ph5.x86_64.rpm | size : 52M , sha256 : f3ecda142881d75dc482b071f88ea7d312b36d20e55157d957646ab13ae016f0 , build time : Tue, 02 Jun 2026 10:29:34 UTC
  
linux-devel-6.12.87-2.ph5.x86_64.rpm | size : 14M , sha256 : ce3ae9a5c8916d78886bf73eef08d3eb3dc4f44f756879314a73a8339262bbf3 , build time : Tue, 02 Jun 2026 10:29:34 UTC
  
linux-docs-6.12.87-2.ph5.x86_64.rpm | size : 11M , sha256 : 06397753cd2f32e9e251471b87385c1dbe22f5fab5182a5144627cbc0ae0a685 , build time : Tue, 02 Jun 2026 10:29:34 UTC
  
linux-drivers-gpu-6.12.87-2.ph5.x86_64.rpm | size : 7.8M , sha256 : 456054c9c71de29bcea7ba7d5e8f84f5fcd3eb1c625bd3a9699eedfbde24cb2a , build time : Tue, 02 Jun 2026 10:29:34 UTC
  
linux-drivers-intel-i40e-2.28.10-1.0612087002.ph5.x86_64.rpm | size : 288K , sha256 : 81e73e25fb0f3380d9955404eca60dcdca19850eac847e04ed5d64634819546a , build time : Tue, 02 Jun 2026 11:25:53 UTC
  
linux-drivers-intel-i40e-docs-2.28.10-1.0612087002.ph5.x86_64.rpm | size : 40K , sha256 : 09856a97e50ca74eea50b81a8f3004d1cda88b2cfd8ef4d83331635378dfa74c , build time : Tue, 02 Jun 2026 11:25:53 UTC
  
linux-drivers-intel-iavf-4.13.16-1.0612087002.ph5.x86_64.rpm | size : 120K , sha256 : ab8161a1cfa7f68c47ce929376d70515ddce2287ea700a65fbe304422fefef27 , build time : Tue, 02 Jun 2026 11:25:40 UTC
  
linux-drivers-intel-iavf-docs-4.13.16-1.0612087002.ph5.x86_64.rpm | size : 20K , sha256 : d05c738fe076bce43fe5173ce7e468ab5db6d1aee564601613f366c5304e1cfd , build time : Tue, 02 Jun 2026 11:25:40 UTC
  
linux-drivers-intel-ice-2.3.10-1.0612087002.ph5.x86_64.rpm | size : 592K , sha256 : bc9630c518af59c64bf53f712fda30b5e335b70d193aa64d5b570e6880fdbcb1 , build time : Tue, 02 Jun 2026 11:25:20 UTC
  
linux-drivers-intel-ice-docs-2.3.10-1.0612087002.ph5.x86_64.rpm | size : 52K , sha256 : b11c1213213f6f96f777bea2b96f575ad5d37d6e10a41bf63faefdfa296823c1 , build time : Tue, 02 Jun 2026 11:25:20 UTC
  
linux-drivers-sound-6.12.87-2.ph5.x86_64.rpm | size : 972K , sha256 : 6bc2db6df3aafb7ef68db447fc93f38191a6aa1380a3c1fa5aa47e9204ec3b58 , build time : Tue, 02 Jun 2026 10:29:34 UTC
  
linux-esx-6.12.87-5.ph5.x86_64.rpm | size : 19M , sha256 : 0a7e0b7f246dc4a599d0f78defd95c81d27256379a32b0338434e7ecd50c3914 , build time : Tue, 02 Jun 2026 10:29:24 UTC
  
linux-esx-devel-6.12.87-5.ph5.x86_64.rpm | size : 13M , sha256 : 34f72186d1ee7cfe20834bf467ff914cd02262f25ebe0e17acb955e89cb3a108 , build time : Tue, 02 Jun 2026 10:29:24 UTC
  
linux-esx-docs-6.12.87-5.ph5.x86_64.rpm | size : 11M , sha256 : 4c515724fcb7a11c51ea5fe12545bd04ac01020d97c2004e4c543b7580018250 , build time : Tue, 02 Jun 2026 10:29:24 UTC
  
linux-esx-drivers-intel-i40e-2.28.10-1.0612087005.ph5.x86_64.rpm | size : 228K , sha256 : 652842002adb02014eb732cf96ac701e2cff2f8d55cf036cea9708d7dccd4fd3 , build time : Tue, 02 Jun 2026 11:00:11 UTC
  
linux-esx-drivers-intel-i40e-docs-2.28.10-1.0612087005.ph5.x86_64.rpm | size : 40K , sha256 : 60e88444e00cadbe3233fdc90ec2bf1222016ae001440c7924e1d0777c8c3417 , build time : Tue, 02 Jun 2026 11:00:11 UTC
  
linux-esx-drivers-intel-iavf-4.13.16-1.0612087005.ph5.x86_64.rpm | size : 104K , sha256 : 4928d3a529e08bf608d1389d102e1a08bf2f677fb3fc5487ef419bcc70fba019 , build time : Tue, 02 Jun 2026 11:00:16 UTC
  
linux-esx-drivers-intel-iavf-docs-4.13.16-1.0612087005.ph5.x86_64.rpm | size : 20K , sha256 : db3271966d3afaff4e95d63d32b50df7492acf8737e7810f5dae602ef7ff0dca , build time : Tue, 02 Jun 2026 11:00:16 UTC
  
linux-esx-drivers-intel-ice-2.3.10-1.0612087005.ph5.x86_64.rpm | size : 476K , sha256 : d3bd64a234eea381869e4c696410c78c740e737339b0b6cdbe7c1eeb1eca448f , build time : Tue, 02 Jun 2026 11:00:22 UTC
  
linux-esx-drivers-intel-ice-docs-2.3.10-1.0612087005.ph5.x86_64.rpm | size : 52K , sha256 : 37128558e99f50a490413a9c0cfb5d9d285dc8275c88beb68b588562ee4ff3d8 , build time : Tue, 02 Jun 2026 11:00:22 UTC
  
linux-python3-perf-6.12.87-2.ph5.x86_64.rpm | size : 1.7M , sha256 : 42d9b2bf38424c4545a069f07a4633943c95288b16a247026dbcdf53e6ce81bf , build time : Tue, 02 Jun 2026 10:29:34 UTC
  
linux-tools-6.12.87-2.ph5.x86_64.rpm | size : 2.4M , sha256 : 381af254f222dd66c56af6c1e4558523a56da4503d697261f6a739ed8910b0fd , build time : Tue, 02 Jun 2026 10:29:34 UTC
  
linux-6.1.174-2.ph5.x86_64.rpm | size : 46M , sha256 : 15dde40d444f95d0aa9a1adfc197db16db2d689234b594c56552988669a0c7ed , build time : Tue, 02 Jun 2026 07:52:19 UTC
  
linux-devel-6.1.174-2.ph5.x86_64.rpm | size : 13M , sha256 : 2064ce04b1a7ce9cab18c8789bb7e12f26364e20eadfbf60d9d3d750f54a95f8 , build time : Tue, 02 Jun 2026 07:52:19 UTC
  
linux-docs-6.1.174-2.ph5.x86_64.rpm | size : 9.3M , sha256 : 1f15146b9db9ea96634e4a5690e0a71ebe61fbb0ce21048315dc21d9a8487c07 , build time : Tue, 02 Jun 2026 07:52:19 UTC
  
linux-drivers-gpu-6.1.174-2.ph5.x86_64.rpm | size : 5.2M , sha256 : f68c7afbd921d2047f229a8dbbe04a8b2fc9cc1decfbc7ef5b81064b1a0adbfa , build time : Tue, 02 Jun 2026 07:52:19 UTC
  
linux-drivers-intel-i40e-2.22.18-10.0601174002.ph5.x86_64.rpm | size : 264K , sha256 : e91b0d36456db749f26d73e6c40e60b9325cdedf607ca6c3dfdd06bb5707965b , build time : Tue, 02 Jun 2026 08:58:10 UTC
  
linux-drivers-intel-i40e-docs-2.22.18-10.0601174002.ph5.x86_64.rpm | size : 12K , sha256 : 55d09538c960f538839ba09f7118d2558512d03ae9f763e5f7060cf4e2dbee8d , build time : Tue, 02 Jun 2026 08:58:10 UTC
  
linux-drivers-intel-iavf-4.9.5-9.0601174002.ph5.x86_64.rpm | size : 108K , sha256 : 19a885113c493249da92542d51afd14a6121a92658cfa7d25ac6622548c5c35c , build time : Tue, 02 Jun 2026 08:58:20 UTC
  
linux-drivers-intel-iavf-docs-4.9.5-9.0601174002.ph5.x86_64.rpm | size : 12K , sha256 : f9f6e31b76ab0569e8fb8e7e143c2f3f69aeb10607996b28e5190ed4b56b6d95 , build time : Tue, 02 Jun 2026 08:58:20 UTC
  
linux-drivers-intel-ice-1.13.7-9.0601174002.ph5.x86_64.rpm | size : 524K , sha256 : 7f8d4a536137bc75482772c45cb89e475c21c62bd5c786abd4b42493404809f8 , build time : Tue, 02 Jun 2026 08:58:27 UTC
  
linux-drivers-intel-ice-docs-1.13.7-9.0601174002.ph5.x86_64.rpm | size : 12K , sha256 : f151e679faf219cd8afa53d5482a07849294017798824cce5c390525806a413e , build time : Tue, 02 Jun 2026 08:58:27 UTC
  
linux-drivers-sound-6.1.174-2.ph5.x86_64.rpm | size : 1016K , sha256 : 3693ad55a8d183ed8c28257ecb15a8f49dc42e5f7fe7f5b9f0fb9f3fb3fb4297 , build time : Tue, 02 Jun 2026 07:52:19 UTC
  
linux-esx-6.1.174-2.ph5.x86_64.rpm | size : 17M , sha256 : 9d16d48a167b2874b69c206366a224cea5f31c2bfc949710ecee77efc639c660 , build time : Tue, 02 Jun 2026 07:52:43 UTC
  
linux-esx-devel-6.1.174-2.ph5.x86_64.rpm | size : 12M , sha256 : 551e78c15f04d12dfc302d3cb95711b9bd1b84b7b93773ba38e241a060ab1a8a , build time : Tue, 02 Jun 2026 07:52:43 UTC
  
linux-esx-docs-6.1.174-2.ph5.x86_64.rpm | size : 9.3M , sha256 : f9e8c8a304018b2f4018d794e72cdfea6eb4f245a0bf8a60d7ec1b012c62b860 , build time : Tue, 02 Jun 2026 07:52:43 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-10.0601174002.ph5.x86_64.rpm | size : 228K , sha256 : e0259dadca3396ed782357954bf674ff33a1f856aeefecf019ce00ae9bb6f85c , build time : Tue, 02 Jun 2026 08:24:14 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-10.0601174002.ph5.x86_64.rpm | size : 12K , sha256 : 23fcabc10c3d0fc8686003d540da0fc5e6f7a80a6449ae23e99121c31325b315 , build time : Tue, 02 Jun 2026 08:24:14 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-9.0601174002.ph5.x86_64.rpm | size : 96K , sha256 : ef471efd9758908ec095cfd0a5e367baf496b347a08716268a22c33bd2abf90e , build time : Tue, 02 Jun 2026 08:24:25 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-9.0601174002.ph5.x86_64.rpm | size : 12K , sha256 : 0e04149394710ad39c71bb9bed2aa487fd9fbb336fd16a3d296a7b6960d6bacb , build time : Tue, 02 Jun 2026 08:24:25 UTC
  
linux-esx-drivers-intel-ice-1.13.7-9.0601174002.ph5.x86_64.rpm | size : 456K , sha256 : cd45a484a8969cd8039dfcdced28d8b6e85995998f3291170a4e34a031897427 , build time : Tue, 02 Jun 2026 08:24:19 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-9.0601174002.ph5.x86_64.rpm | size : 12K , sha256 : 08d624890c3d0e46cf411f316ea41c5d8d82b8f4945d451f36043c5064ca2725 , build time : Tue, 02 Jun 2026 08:24:19 UTC
  
linux-python3-perf-6.1.174-2.ph5.x86_64.rpm | size : 164K , sha256 : a244f2ba50fa9d3f72f8a7d04ac6c7ce8e8f54af89fcca542363de43b9aae02f , build time : Tue, 02 Jun 2026 09:56:22 UTC
  
linux-tools-6.1.174-2.ph5.x86_64.rpm | size : 2.1M , sha256 : 217b2ebc55d907471e9d18cf4c1e82f09483a230a4dbc68b907d53b33d0c97aa , build time : Tue, 02 Jun 2026 09:56:22 UTC
  
linux-esx-6.12.87-5.ph5.x86_64.rpm | size : 19M , sha256 : 0a7e0b7f246dc4a599d0f78defd95c81d27256379a32b0338434e7ecd50c3914 , build time : Tue, 02 Jun 2026 10:29:24 UTC
  
linux-esx-devel-6.12.87-5.ph5.x86_64.rpm | size : 13M , sha256 : 34f72186d1ee7cfe20834bf467ff914cd02262f25ebe0e17acb955e89cb3a108 , build time : Tue, 02 Jun 2026 10:29:24 UTC
  
linux-esx-docs-6.12.87-5.ph5.x86_64.rpm | size : 11M , sha256 : 4c515724fcb7a11c51ea5fe12545bd04ac01020d97c2004e4c543b7580018250 , build time : Tue, 02 Jun 2026 10:29:24 UTC
  
linux-esx-drivers-intel-i40e-2.28.10-1.0612087005.ph5.x86_64.rpm | size : 228K , sha256 : 652842002adb02014eb732cf96ac701e2cff2f8d55cf036cea9708d7dccd4fd3 , build time : Tue, 02 Jun 2026 11:00:11 UTC
  
linux-esx-drivers-intel-i40e-docs-2.28.10-1.0612087005.ph5.x86_64.rpm | size : 40K , sha256 : 60e88444e00cadbe3233fdc90ec2bf1222016ae001440c7924e1d0777c8c3417 , build time : Tue, 02 Jun 2026 11:00:11 UTC
  
linux-esx-drivers-intel-iavf-4.13.16-1.0612087005.ph5.x86_64.rpm | size : 104K , sha256 : 4928d3a529e08bf608d1389d102e1a08bf2f677fb3fc5487ef419bcc70fba019 , build time : Tue, 02 Jun 2026 11:00:16 UTC
  
linux-esx-drivers-intel-iavf-docs-4.13.16-1.0612087005.ph5.x86_64.rpm | size : 20K , sha256 : db3271966d3afaff4e95d63d32b50df7492acf8737e7810f5dae602ef7ff0dca , build time : Tue, 02 Jun 2026 11:00:16 UTC
  
linux-esx-drivers-intel-ice-2.3.10-1.0612087005.ph5.x86_64.rpm | size : 476K , sha256 : d3bd64a234eea381869e4c696410c78c740e737339b0b6cdbe7c1eeb1eca448f , build time : Tue, 02 Jun 2026 11:00:22 UTC
  
linux-esx-drivers-intel-ice-docs-2.3.10-1.0612087005.ph5.x86_64.rpm | size : 52K , sha256 : 37128558e99f50a490413a9c0cfb5d9d285dc8275c88beb68b588562ee4ff3d8 , build time : Tue, 02 Jun 2026 11:00:22 UTC
  
linux-esx-6.1.174-2.ph5.x86_64.rpm | size : 17M , sha256 : 9d16d48a167b2874b69c206366a224cea5f31c2bfc949710ecee77efc639c660 , build time : Tue, 02 Jun 2026 07:52:43 UTC
  
linux-esx-devel-6.1.174-2.ph5.x86_64.rpm | size : 12M , sha256 : 551e78c15f04d12dfc302d3cb95711b9bd1b84b7b93773ba38e241a060ab1a8a , build time : Tue, 02 Jun 2026 07:52:43 UTC
  
linux-esx-docs-6.1.174-2.ph5.x86_64.rpm | size : 9.3M , sha256 : f9e8c8a304018b2f4018d794e72cdfea6eb4f245a0bf8a60d7ec1b012c62b860 , build time : Tue, 02 Jun 2026 07:52:43 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-10.0601174002.ph5.x86_64.rpm | size : 228K , sha256 : e0259dadca3396ed782357954bf674ff33a1f856aeefecf019ce00ae9bb6f85c , build time : Tue, 02 Jun 2026 08:24:14 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-10.0601174002.ph5.x86_64.rpm | size : 12K , sha256 : 23fcabc10c3d0fc8686003d540da0fc5e6f7a80a6449ae23e99121c31325b315 , build time : Tue, 02 Jun 2026 08:24:14 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-9.0601174002.ph5.x86_64.rpm | size : 96K , sha256 : ef471efd9758908ec095cfd0a5e367baf496b347a08716268a22c33bd2abf90e , build time : Tue, 02 Jun 2026 08:24:25 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-9.0601174002.ph5.x86_64.rpm | size : 12K , sha256 : 0e04149394710ad39c71bb9bed2aa487fd9fbb336fd16a3d296a7b6960d6bacb , build time : Tue, 02 Jun 2026 08:24:25 UTC
  
linux-esx-drivers-intel-ice-1.13.7-9.0601174002.ph5.x86_64.rpm | size : 456K , sha256 : cd45a484a8969cd8039dfcdced28d8b6e85995998f3291170a4e34a031897427 , build time : Tue, 02 Jun 2026 08:24:19 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-9.0601174002.ph5.x86_64.rpm | size : 12K , sha256 : 08d624890c3d0e46cf411f316ea41c5d8d82b8f4945d451f36043c5064ca2725 , build time : Tue, 02 Jun 2026 08:24:19 UTC
