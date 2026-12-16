



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-91-1071

Type            : Security

Severity        : ['Critical', 'Important', 'Moderate']

Issue date      : 2026-11-11

Affected Release: 5.0-91

## Details

Updates of ['linux-esx', 'openssh', 'linux', 'python3-PyJWT', 'podman', 'python3-urllib3', 'python3-cryptography', 'mysql', 'python3-click'] packages of Photon OS have been released.
## Affected Packages

### Critical

python3-PyJWT - ['[CVE-2026-102267](https://nvd.nist.gov/vuln/detail/CVE-2026-102267)', '[CVE-2026-102266](https://nvd.nist.gov/vuln/detail/CVE-2026-102266)', '[CVE-2026-102268](https://nvd.nist.gov/vuln/detail/CVE-2026-102268)']

### Important

linux-esx - ['[CVE-2026-74534](https://nvd.nist.gov/vuln/detail/CVE-2026-74534)', '[CVE-2026-23227](https://nvd.nist.gov/vuln/detail/CVE-2026-23227)', '[BDSA-2026-36337](https://nvd.nist.gov/vuln/detail/BDSA-2026-36337)', '[CVE-2026-31613](https://nvd.nist.gov/vuln/detail/CVE-2026-31613)']

openssh - ['[BDSA-2026-36583](https://nvd.nist.gov/vuln/detail/BDSA-2026-36583)']

linux - ['[CVE-2026-31613](https://nvd.nist.gov/vuln/detail/CVE-2026-31613)', '[CVE-2026-74534](https://nvd.nist.gov/vuln/detail/CVE-2026-74534)', '[CVE-2026-23227](https://nvd.nist.gov/vuln/detail/CVE-2026-23227)', '[CVE-2026-74578](https://nvd.nist.gov/vuln/detail/CVE-2026-74578)', '[BDSA-2026-36337](https://nvd.nist.gov/vuln/detail/BDSA-2026-36337)']

python3-PyJWT - ['[CVE-2026-102271](https://nvd.nist.gov/vuln/detail/CVE-2026-102271)', '[CVE-2026-101917](https://nvd.nist.gov/vuln/detail/CVE-2026-101917)', '[CVE-2026-101918](https://nvd.nist.gov/vuln/detail/CVE-2026-101918)', '[CVE-2026-102275](https://nvd.nist.gov/vuln/detail/CVE-2026-102275)']

podman - ['[CVE-2026-57231](https://nvd.nist.gov/vuln/detail/CVE-2026-57231)']

python3-urllib3 - ['[CVE-2026-97689](https://nvd.nist.gov/vuln/detail/CVE-2026-97689)', '[CVE-2026-97687](https://nvd.nist.gov/vuln/detail/CVE-2026-97687)']

python3-cryptography - ['[CVE-2026-69249](https://nvd.nist.gov/vuln/detail/CVE-2026-69249)']

mysql - ['[CVE-2026-70724](https://nvd.nist.gov/vuln/detail/CVE-2026-70724)', '[CVE-2026-60592](https://nvd.nist.gov/vuln/detail/CVE-2026-60592)']

python3-click - ['[CVE-2026-7246](https://nvd.nist.gov/vuln/detail/CVE-2026-7246)']

### Moderate

python3-PyJWT - ['[CVE-2026-102270](https://nvd.nist.gov/vuln/detail/CVE-2026-102270)', '[CVE-2026-102269](https://nvd.nist.gov/vuln/detail/CVE-2026-102269)']

python3-cryptography - ['[CVE-2026-69248](https://nvd.nist.gov/vuln/detail/CVE-2026-69248)', '[CVE-2026-26007](https://nvd.nist.gov/vuln/detail/CVE-2026-26007)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux-esx', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information

linux-esx-6.12.115-3.ph5.x86_64.rpm | size : 19M , sha256 : 5d03200a1a3345bf9056d9bce0022ca06c89e99ea83894957d6977215b292bf0 , build time : Tue, 10 Nov 2026 20:07:08 UTC

linux-esx-devel-6.12.115-3.ph5.x86_64.rpm | size : 13M , sha256 : a3ffc64bfbc5d86ddb6e91529bdb925bf9723155a74924e0f00c39f3f40ce469 , build time : Tue, 10 Nov 2026 20:07:08 UTC

linux-esx-docs-6.12.115-3.ph5.x86_64.rpm | size : 11M , sha256 : 6378e2c4334053ad2f62ce8e9ffb29f8ea2bc20528eb5b1e94ac3a2ef9e0b422 , build time : Tue, 10 Nov 2026 20:07:08 UTC

linux-esx-drivers-bcm-bnxt_en-238.1.138.5-1.0612115003.ph5.x86_64.rpm | size : 552K , sha256 : fd44223fcc1b52462c6754210bbda50e6ef85d76ee30cd2115b499a24c5c37c5 , build time : Tue, 10 Nov 2026 20:47:27 UTC

linux-esx-drivers-intel-i40e-2.30.18-2.0612115003.ph5.x86_64.rpm | size : 228K , sha256 : da4474f75c86196583977f5f92093ec40bfffb2fc5ee89dbcd1872b5bd8b5770 , build time : Tue, 10 Nov 2026 20:47:15 UTC

linux-esx-drivers-intel-i40e-docs-2.30.18-2.0612115003.ph5.x86_64.rpm | size : 40K , sha256 : 15468094e6c503b5007533e16b2c5cda9f2f2bea8cf2fd6480f57756d353c607 , build time : Tue, 10 Nov 2026 20:47:15 UTC

linux-esx-drivers-intel-iavf-4.13.16-2.0612115003.ph5.x86_64.rpm | size : 100K , sha256 : 99f91649f6bfc394f54ac55539c3f9cd0dd59b070b0ec72c2042b43080d163d5 , build time : Tue, 10 Nov 2026 20:47:06 UTC

linux-esx-drivers-intel-iavf-docs-4.13.16-2.0612115003.ph5.x86_64.rpm | size : 20K , sha256 : 940a3b27aeb5199f19586c87a38cbac1b7db435178d6a0b33c95cdb1915d2a02 , build time : Tue, 10 Nov 2026 20:47:06 UTC

linux-esx-drivers-intel-ice-2.6.7-2.0612115003.ph5.x86_64.rpm | size : 484K , sha256 : 9c8bf44ca32b277427cc09bf7d768a0dde14f1b971292f3f30651b84b10f7d1d , build time : Tue, 10 Nov 2026 20:46:51 UTC

linux-esx-drivers-intel-ice-docs-2.6.7-2.0612115003.ph5.x86_64.rpm | size : 52K , sha256 : ca086fc89e4620d9b2b42c90d4fe371d10327cc13b331a45a243d9ec98bce7cc , build time : Tue, 10 Nov 2026 20:46:51 UTC

openssh-10.6p1-1.1.ph5.x86_64.rpm | size : 16K , sha256 : 7ee4fb2c8ed72d2f93ac80d6693b5936abe26141fc57889c8fa183f751b86bab , build time : Tue, 10 Nov 2026 19:53:18 UTC

openssh-clients-10.6p1-1.1.ph5.x86_64.rpm | size : 1.1M , sha256 : ad496f47b5cb1192e9d1bc12319ba94403bc69124313ad70a1c0f0cb82530a21 , build time : Tue, 10 Nov 2026 19:53:18 UTC

openssh-server-10.6p1-1.1.ph5.x86_64.rpm | size : 772K , sha256 : e60ec079d37455307a3dd3b308f771ce2d48326840275cdade33e0ad7d6569d3 , build time : Tue, 10 Nov 2026 19:53:18 UTC

openssh-socket-10.6p1-1.1.ph5.x86_64.rpm | size : 16K , sha256 : afe1962aff3f94bae59fd025c124273a61eb37955f49b72d7acac48383492eb1 , build time : Tue, 10 Nov 2026 19:53:18 UTC

linux-6.12.115-3.ph5.x86_64.rpm | size : 52M , sha256 : 29eef9b9ede3a2a638ab79bf729f0ef86669d9da07ed28ee62da28fd6f2e2002 , build time : Tue, 10 Nov 2026 21:32:14 UTC

linux-devel-6.12.115-3.ph5.x86_64.rpm | size : 14M , sha256 : 2a4b0b3cc7ddc7b6b12ca577a674fe3914b587744459e28cae875c67c9557159 , build time : Tue, 10 Nov 2026 21:32:14 UTC

linux-docs-6.12.115-3.ph5.x86_64.rpm | size : 11M , sha256 : 7b6ff14f8f01741bc46de2c814985d61e94457914ba97e9cd9325ac4683dde18 , build time : Tue, 10 Nov 2026 21:32:14 UTC

linux-drivers-gpu-6.12.115-3.ph5.x86_64.rpm | size : 7.8M , sha256 : 423f3c65e86ad57deb544b7690a149ee619faf9f81895b4393718a5bb35f36e0 , build time : Tue, 10 Nov 2026 21:32:14 UTC

linux-drivers-intel-i40e-2.30.18-2.0612115003.ph5.x86_64.rpm | size : 288K , sha256 : 8d62880e42f72845cf286a87aaa3ba1c4a33c3cba87dd066926c062b6f8d10d1 , build time : Tue, 10 Nov 2026 22:16:36 UTC

linux-drivers-intel-i40e-docs-2.30.18-2.0612115003.ph5.x86_64.rpm | size : 40K , sha256 : 1ca99c051f93eb9434dff9743ec611633a1c8e7874c1b0f336f15f87201b961e , build time : Tue, 10 Nov 2026 22:16:36 UTC

linux-drivers-intel-iavf-4.13.16-2.0612115003.ph5.x86_64.rpm | size : 120K , sha256 : e66ce9dad4869508b96003d6fe55acffdc8bdb7e71a425d20d8b7eac14aecfe5 , build time : Tue, 10 Nov 2026 22:16:55 UTC

linux-drivers-intel-iavf-docs-4.13.16-2.0612115003.ph5.x86_64.rpm | size : 20K , sha256 : c0422d86f044c57bd6d46e1b6701e528d6c80ef5d2ec5f995da9f659cbf91fb5 , build time : Tue, 10 Nov 2026 22:16:55 UTC

linux-drivers-intel-ice-2.6.7-2.0612115003.ph5.x86_64.rpm | size : 604K , sha256 : b8164b1ce98c6cffd32b50780c8a4a7d36ff320d77b726323d410d44699d6818 , build time : Tue, 10 Nov 2026 22:16:45 UTC

linux-drivers-intel-ice-docs-2.6.7-2.0612115003.ph5.x86_64.rpm | size : 52K , sha256 : 3daa2f206895476d436228142cec5853716360c6f20afd25ed5ca01787c16b2b , build time : Tue, 10 Nov 2026 22:16:45 UTC

linux-drivers-sound-6.12.115-3.ph5.x86_64.rpm | size : 976K , sha256 : 0870f379bedd128c6f0c4c594bc7938fd910435052b08a53a79650990803f604 , build time : Tue, 10 Nov 2026 21:32:14 UTC

linux-esx-6.12.115-3.ph5.x86_64.rpm | size : 19M , sha256 : 5d03200a1a3345bf9056d9bce0022ca06c89e99ea83894957d6977215b292bf0 , build time : Tue, 10 Nov 2026 20:07:08 UTC

linux-esx-devel-6.12.115-3.ph5.x86_64.rpm | size : 13M , sha256 : a3ffc64bfbc5d86ddb6e91529bdb925bf9723155a74924e0f00c39f3f40ce469 , build time : Tue, 10 Nov 2026 20:07:08 UTC

linux-esx-docs-6.12.115-3.ph5.x86_64.rpm | size : 11M , sha256 : 6378e2c4334053ad2f62ce8e9ffb29f8ea2bc20528eb5b1e94ac3a2ef9e0b422 , build time : Tue, 10 Nov 2026 20:07:08 UTC

linux-esx-drivers-bcm-bnxt_en-238.1.138.5-1.0612115003.ph5.x86_64.rpm | size : 552K , sha256 : fd44223fcc1b52462c6754210bbda50e6ef85d76ee30cd2115b499a24c5c37c5 , build time : Tue, 10 Nov 2026 20:47:27 UTC

linux-esx-drivers-intel-i40e-2.30.18-2.0612115003.ph5.x86_64.rpm | size : 228K , sha256 : da4474f75c86196583977f5f92093ec40bfffb2fc5ee89dbcd1872b5bd8b5770 , build time : Tue, 10 Nov 2026 20:47:15 UTC

linux-esx-drivers-intel-i40e-docs-2.30.18-2.0612115003.ph5.x86_64.rpm | size : 40K , sha256 : 15468094e6c503b5007533e16b2c5cda9f2f2bea8cf2fd6480f57756d353c607 , build time : Tue, 10 Nov 2026 20:47:15 UTC

linux-esx-drivers-intel-iavf-4.13.16-2.0612115003.ph5.x86_64.rpm | size : 100K , sha256 : 99f91649f6bfc394f54ac55539c3f9cd0dd59b070b0ec72c2042b43080d163d5 , build time : Tue, 10 Nov 2026 20:47:06 UTC

linux-esx-drivers-intel-iavf-docs-4.13.16-2.0612115003.ph5.x86_64.rpm | size : 20K , sha256 : 940a3b27aeb5199f19586c87a38cbac1b7db435178d6a0b33c95cdb1915d2a02 , build time : Tue, 10 Nov 2026 20:47:06 UTC

linux-esx-drivers-intel-ice-2.6.7-2.0612115003.ph5.x86_64.rpm | size : 484K , sha256 : 9c8bf44ca32b277427cc09bf7d768a0dde14f1b971292f3f30651b84b10f7d1d , build time : Tue, 10 Nov 2026 20:46:51 UTC

linux-esx-drivers-intel-ice-docs-2.6.7-2.0612115003.ph5.x86_64.rpm | size : 52K , sha256 : ca086fc89e4620d9b2b42c90d4fe371d10327cc13b331a45a243d9ec98bce7cc , build time : Tue, 10 Nov 2026 20:46:51 UTC

linux-firmware-20261015-2.ph5.noarch.rpm | size : 4.6M , sha256 : 171a44588d3e49dd913779dabbe16f945cfa12c1e67112a9aedaa6a63530a0dc , build time : Tue, 10 Nov 2026 19:52:16 UTC

linux-python3-perf-6.12.115-3.ph5.x86_64.rpm | size : 1.7M , sha256 : c124bdc1adeff74ae94da1a009a3773ffbd2cf381a18ed721aba741ed2b7f955 , build time : Tue, 10 Nov 2026 21:32:14 UTC

linux-tools-6.12.115-3.ph5.x86_64.rpm | size : 2.4M , sha256 : aa18029a4c0bfd2d72cf02f0e53f6dc9b16f477f7afb6984a24fb51f09e5d9eb , build time : Tue, 10 Nov 2026 21:32:14 UTC

python3-PyJWT-2.15.1-2.ph5.noarch.rpm | size : 40K , sha256 : 6c767738b18428bba1047325dcaeb2046bff3ae3a0fdcbba5f69d866e780ae80 , build time : Tue, 10 Nov 2026 19:53:29 UTC

podman-5.8.5-3.ph5.x86_64.rpm | size : 17M , sha256 : 9486b65239e523a3201f567927cf4590aac241f60625aebfd42535cd34aeff17 , build time : Tue, 10 Nov 2026 20:08:29 UTC

podman-docs-5.8.5-3.ph5.x86_64.rpm | size : 520K , sha256 : 0a83681bc9c24a6e61cb5658332694a6c6cbed488e4b99e57f8082b0fae7b8c9 , build time : Tue, 10 Nov 2026 20:08:29 UTC

podman-gvproxy-5.8.5-3.ph5.x86_64.rpm | size : 4.0M , sha256 : 98c7d6dc36c320c68da2199e003ef0f3c8c412e11eb379b5d14d8c8e0e160d80 , build time : Tue, 10 Nov 2026 20:08:29 UTC

podman-remote-5.8.5-3.ph5.x86_64.rpm | size : 11M , sha256 : da3c6c537c3f31a8dd9431dc5cd2457858d411e18e0c075643609fe68dd041d0 , build time : Tue, 10 Nov 2026 20:08:29 UTC

podman-tests-5.8.5-3.ph5.x86_64.rpm | size : 228K , sha256 : 8d2c7fb2a1837b7188a9ca58c7a2fb9084ac22b4804a9da5c62fbb986a04a5f5 , build time : Tue, 10 Nov 2026 20:08:29 UTC

python3-urllib3-2.8.0-2.ph5.noarch.rpm | size : 120K , sha256 : 1319ce9f97592ceceba943f57321cbcbd11d017478c8c3b1e9f61a027e5a251f , build time : Tue, 10 Nov 2026 19:58:20 UTC

python3-cryptography-50.0.1-0.1.ph5.x86_64.rpm | size : 1.5M , sha256 : 3df4795b72ca052d3fe1cabd6faf36823424b8fd9056a23562dbc649da3ec456 , build time : Tue, 10 Nov 2026 19:58:14 UTC

mysql-8.4.13-2.ph5.x86_64.rpm | size : 30M , sha256 : 942b59d3583b6312dc29b20b589f1c8ca341ba75984bc0427530ab71fbdb596c , build time : Tue, 10 Nov 2026 22:15:51 UTC

mysql-devel-8.4.13-2.ph5.x86_64.rpm | size : 96K , sha256 : 285547826105df0206ae84d91a751f935429ed80f178d5853dbe8bf404b5a8a9 , build time : Tue, 10 Nov 2026 22:15:51 UTC

mysql-icu-data-files-8.4.13-2.ph5.x86_64.rpm | size : 12K , sha256 : 065162f2458b7210ad41cb98f98d2ad0a5d01033b634b710a7aeecaad46b36ac , build time : Tue, 10 Nov 2026 22:15:51 UTC

python3-click-8.3.3-2.ph5.noarch.rpm | size : 100K , sha256 : 2cb919bf639d986cdbb00697fbf21117b73c7e3e1c50119ede869a8eac731ddc , build time : Tue, 10 Nov 2026 19:54:38 UTC
