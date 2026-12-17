



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-92-0973

Type            : Security

Severity        : ['Critical', 'Important', 'Moderate']

Issue date      : 2026-08-25

Affected Release: 5.0-92

## Details

Updates of ['linux', 'podman', 'python3-cryptography', 'linux-esx', 'python3-pyOpenSSL'] packages of Photon OS have been released.
## Affected Packages

### Critical

linux - ['[CVE-2026-63979](https://nvd.nist.gov/vuln/detail/CVE-2026-63979)', '[CVE-2026-64067](https://nvd.nist.gov/vuln/detail/CVE-2026-64067)', '[CVE-2026-64068](https://nvd.nist.gov/vuln/detail/CVE-2026-64068)', '[CVE-2026-64066](https://nvd.nist.gov/vuln/detail/CVE-2026-64066)', '[CVE-2026-64024](https://nvd.nist.gov/vuln/detail/CVE-2026-64024)']

linux-esx - ['[CVE-2026-63979](https://nvd.nist.gov/vuln/detail/CVE-2026-63979)', '[CVE-2026-64067](https://nvd.nist.gov/vuln/detail/CVE-2026-64067)', '[CVE-2026-64068](https://nvd.nist.gov/vuln/detail/CVE-2026-64068)', '[CVE-2026-64066](https://nvd.nist.gov/vuln/detail/CVE-2026-64066)', '[CVE-2026-64024](https://nvd.nist.gov/vuln/detail/CVE-2026-64024)']

### Important

podman - ['[CVE-2025-4953](https://nvd.nist.gov/vuln/detail/CVE-2025-4953)', '[CVE-2026-57231](https://nvd.nist.gov/vuln/detail/CVE-2026-57231)', '[CVE-2025-9566](https://nvd.nist.gov/vuln/detail/CVE-2025-9566)', '[CVE-2024-1753](https://nvd.nist.gov/vuln/detail/CVE-2024-1753)']

python3-cryptography - ['[CVE-2026-34180](https://nvd.nist.gov/vuln/detail/CVE-2026-34180)']

### Moderate

podman - ['[CVE-2024-9676](https://nvd.nist.gov/vuln/detail/CVE-2024-9676)', '[CVE-2026-55686](https://nvd.nist.gov/vuln/detail/CVE-2026-55686)', '[CVE-2024-9407](https://nvd.nist.gov/vuln/detail/CVE-2024-9407)']

python3-cryptography - ['[CVE-2026-26007](https://nvd.nist.gov/vuln/detail/CVE-2026-26007)', '[CVE-2026-69248](https://nvd.nist.gov/vuln/detail/CVE-2026-69248)', '[CVE-2026-34073](https://nvd.nist.gov/vuln/detail/CVE-2026-34073)']

python3-pyOpenSSL - ['[BDSA-2026-8479](https://nvd.nist.gov/vuln/detail/BDSA-2026-8479)', '[CVE-2026-27448](https://nvd.nist.gov/vuln/detail/CVE-2026-27448)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information

linux-6.12.103-8.ph5.x86_64.rpm | size : 52M , sha256 : 5dd075bdbc362433c2a6c2d1d5fd95886a3f6d2b7096fcd72197cfd9eeb0b9c9 , build time : Tue, 25 Aug 2026 18:13:46 UTC

linux-devel-6.12.103-8.ph5.x86_64.rpm | size : 14M , sha256 : ec9e8e9760834ba979bc3eee5c27291aa5fbbb3e7177e68e7f31148bea8a8318 , build time : Tue, 25 Aug 2026 18:13:46 UTC

linux-docs-6.12.103-8.ph5.x86_64.rpm | size : 11M , sha256 : a8495d1c55e74a5849b1dd90ef390f82b13ec26bf611193cc43aa93c1bcb5c54 , build time : Tue, 25 Aug 2026 18:13:46 UTC

linux-drivers-gpu-6.12.103-8.ph5.x86_64.rpm | size : 7.8M , sha256 : 07f08f31515de752d2e4bb9daa077b7e0f2cb71c8a705036b3e229f7a49d837b , build time : Tue, 25 Aug 2026 18:13:46 UTC

linux-drivers-intel-i40e-2.30.18-1.0612103008.ph5.x86_64.rpm | size : 288K , sha256 : 0d439cde0f4860e5cbefe6c80a3aa906e3bd8d6a39bc9811bb350340af401d99 , build time : Tue, 25 Aug 2026 19:27:56 UTC

linux-drivers-intel-i40e-docs-2.30.18-1.0612103008.ph5.x86_64.rpm | size : 40K , sha256 : 74bcb06bf82820610767ab9a543dfcedf107e5f753d700f78d8a3f26d2e4d7cc , build time : Tue, 25 Aug 2026 19:27:56 UTC

linux-drivers-intel-iavf-4.13.16-1.0612103008.ph5.x86_64.rpm | size : 120K , sha256 : 70e1e5024ca905453197f022325489b574482a10f684a3b72ffcb7acee2e3ed5 , build time : Tue, 25 Aug 2026 19:27:13 UTC

linux-drivers-intel-iavf-docs-4.13.16-1.0612103008.ph5.x86_64.rpm | size : 20K , sha256 : 4b64c3925fe88226c79415c774b12f8cfe660291b27770b4189fa20b04ba6480 , build time : Tue, 25 Aug 2026 19:27:13 UTC

linux-drivers-intel-ice-2.3.10-1.0612103008.ph5.x86_64.rpm | size : 588K , sha256 : d54f8950d59a253c97e2cd6375c1e0f66a3cce7794bc960e7cab4cbbc2bff956 , build time : Tue, 25 Aug 2026 19:27:48 UTC

linux-drivers-intel-ice-docs-2.3.10-1.0612103008.ph5.x86_64.rpm | size : 52K , sha256 : 95f1b497d1589dc271a970f5382476ad75005900595cd6aa5b0906a571cce9bf , build time : Tue, 25 Aug 2026 19:27:48 UTC

linux-drivers-sound-6.12.103-8.ph5.x86_64.rpm | size : 972K , sha256 : 329dab0c314f781ff4f2a7e5ff55389bc808516b82c2b4cce106445d934dfb54 , build time : Tue, 25 Aug 2026 18:13:46 UTC

linux-esx-6.12.103-8.ph5.x86_64.rpm | size : 19M , sha256 : be5744d1bc88f14005e9457eab4e5112961f67e4fcc795fe74aaf040fbdec80a , build time : Tue, 25 Aug 2026 18:13:48 UTC

linux-esx-devel-6.12.103-8.ph5.x86_64.rpm | size : 13M , sha256 : ed52bddff79d5acc38a117e8e4fe3ab12685730a9603f07547afc0772eab23c1 , build time : Tue, 25 Aug 2026 18:13:48 UTC

linux-esx-docs-6.12.103-8.ph5.x86_64.rpm | size : 11M , sha256 : de41cc201d57f0cc368b844f9bae00ece986d8beba9504f79e3bc453249fcdff , build time : Tue, 25 Aug 2026 18:13:48 UTC

linux-esx-drivers-intel-i40e-2.30.18-1.0612103008.ph5.x86_64.rpm | size : 228K , sha256 : 695530e7d4eb2a7666218dd4594e9bd9f1442ea40b4c80cd89773256e45bc964 , build time : Tue, 25 Aug 2026 19:27:39 UTC

linux-esx-drivers-intel-i40e-docs-2.30.18-1.0612103008.ph5.x86_64.rpm | size : 40K , sha256 : 5c0dc123ba3713abb45b6780f84358bca35df6d97d882f6eeecd6293e58f6146 , build time : Tue, 25 Aug 2026 19:27:39 UTC

linux-esx-drivers-intel-iavf-4.13.16-1.0612103008.ph5.x86_64.rpm | size : 104K , sha256 : af8d08276464ee9ecbbfe47814d897b900ed78eebde16c182449631645082110 , build time : Tue, 25 Aug 2026 19:27:29 UTC

linux-esx-drivers-intel-iavf-docs-4.13.16-1.0612103008.ph5.x86_64.rpm | size : 20K , sha256 : 73f7f2ee2e1ce7c95a237aefc0b38c2ebfc306a616e691403fb08cc18b046da0 , build time : Tue, 25 Aug 2026 19:27:29 UTC

linux-esx-drivers-intel-ice-2.3.10-1.0612103008.ph5.x86_64.rpm | size : 476K , sha256 : 0d2154de9398cc0ee6851228e77abdb2e8fb0d0e5d0792141edceebd046a1a05 , build time : Tue, 25 Aug 2026 19:28:24 UTC

linux-esx-drivers-intel-ice-docs-2.3.10-1.0612103008.ph5.x86_64.rpm | size : 52K , sha256 : 625f9159c2732e5c74631dacb3d018e26aa678a253220be27829eb3e4be2c462 , build time : Tue, 25 Aug 2026 19:28:24 UTC

linux-python3-perf-6.12.103-8.ph5.x86_64.rpm | size : 1.7M , sha256 : 37faadd1120280c66f108908a65cb0e908f0ca59e2d85f2e535791c9450eb7fe , build time : Tue, 25 Aug 2026 18:13:46 UTC

linux-tools-6.12.103-8.ph5.x86_64.rpm | size : 2.4M , sha256 : 1a78c42e27c44596168ac19665a03a65d4c7cb96b509e80f4a204eb53c93beab , build time : Tue, 25 Aug 2026 18:13:46 UTC

podman-5.8.5-1.ph5.x86_64.rpm | size : 17M , sha256 : 1712347780f020bfc5812e56e04d48c5f1b180a3c12bda6af97e98b4419c458f , build time : Tue, 25 Aug 2026 19:22:39 UTC

podman-docs-5.8.5-1.ph5.x86_64.rpm | size : 524K , sha256 : 8314d69b21eed8ce3b1a6902603c85c9f527ccd76024d7f04394539abfc84ee3 , build time : Tue, 25 Aug 2026 19:22:39 UTC

podman-gvproxy-5.8.5-1.ph5.x86_64.rpm | size : 4.0M , sha256 : 434f9f5e6882dcfbcde6be5192532dd923052567c7fb61357c1d43d339b66cfa , build time : Tue, 25 Aug 2026 19:22:39 UTC

podman-remote-5.8.5-1.ph5.x86_64.rpm | size : 11M , sha256 : f4ba4f14f2be96fa67f7306a4e345b8b80f235b930bd63a685343b23a703c276 , build time : Tue, 25 Aug 2026 19:22:39 UTC

podman-tests-5.8.5-1.ph5.x86_64.rpm | size : 228K , sha256 : c078366a4cfe64564334221c768a0fe51f244d76b4df226194ef527880fdd6f2 , build time : Tue, 25 Aug 2026 19:22:39 UTC

python3-cryptography-49.0.0-1.ph5.x86_64.rpm | size : 1.5M , sha256 : aa652feade99e0aab922ad7afddfabc0e5dba2fc24411f491216500a87cf0dcb , build time : Tue, 25 Aug 2026 19:22:07 UTC

linux-esx-6.12.103-8.ph5.x86_64.rpm | size : 19M , sha256 : be5744d1bc88f14005e9457eab4e5112961f67e4fcc795fe74aaf040fbdec80a , build time : Tue, 25 Aug 2026 18:13:48 UTC

linux-esx-devel-6.12.103-8.ph5.x86_64.rpm | size : 13M , sha256 : ed52bddff79d5acc38a117e8e4fe3ab12685730a9603f07547afc0772eab23c1 , build time : Tue, 25 Aug 2026 18:13:48 UTC

linux-esx-docs-6.12.103-8.ph5.x86_64.rpm | size : 11M , sha256 : de41cc201d57f0cc368b844f9bae00ece986d8beba9504f79e3bc453249fcdff , build time : Tue, 25 Aug 2026 18:13:48 UTC

linux-esx-drivers-intel-i40e-2.30.18-1.0612103008.ph5.x86_64.rpm | size : 228K , sha256 : 695530e7d4eb2a7666218dd4594e9bd9f1442ea40b4c80cd89773256e45bc964 , build time : Tue, 25 Aug 2026 19:27:39 UTC

linux-esx-drivers-intel-i40e-docs-2.30.18-1.0612103008.ph5.x86_64.rpm | size : 40K , sha256 : 5c0dc123ba3713abb45b6780f84358bca35df6d97d882f6eeecd6293e58f6146 , build time : Tue, 25 Aug 2026 19:27:39 UTC

linux-esx-drivers-intel-iavf-4.13.16-1.0612103008.ph5.x86_64.rpm | size : 104K , sha256 : af8d08276464ee9ecbbfe47814d897b900ed78eebde16c182449631645082110 , build time : Tue, 25 Aug 2026 19:27:29 UTC

linux-esx-drivers-intel-iavf-docs-4.13.16-1.0612103008.ph5.x86_64.rpm | size : 20K , sha256 : 73f7f2ee2e1ce7c95a237aefc0b38c2ebfc306a616e691403fb08cc18b046da0 , build time : Tue, 25 Aug 2026 19:27:29 UTC

linux-esx-drivers-intel-ice-2.3.10-1.0612103008.ph5.x86_64.rpm | size : 476K , sha256 : 0d2154de9398cc0ee6851228e77abdb2e8fb0d0e5d0792141edceebd046a1a05 , build time : Tue, 25 Aug 2026 19:28:24 UTC

linux-esx-drivers-intel-ice-docs-2.3.10-1.0612103008.ph5.x86_64.rpm | size : 52K , sha256 : 625f9159c2732e5c74631dacb3d018e26aa678a253220be27829eb3e4be2c462 , build time : Tue, 25 Aug 2026 19:28:24 UTC

python3-pyOpenSSL-26.3.0-1.ph5.noarch.rpm | size : 60K , sha256 : 5f31e96b6cf6ba512307345fdb3fbeb16fc29560b24f385a885516694148a35a , build time : Tue, 25 Aug 2026 19:24:33 UTC
