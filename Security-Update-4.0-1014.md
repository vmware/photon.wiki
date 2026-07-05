



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2026-4.0-1014
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate', 'Low']
  
Issue date      : 2026-05-13
  
Affected Release: 4.0

## Details
  
Updates of ['python3', 'linux', 'httpd', 'systemd'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
httpd - ['[BDSA-2026-9130](https://nvd.nist.gov/vuln/detail/BDSA-2026-9130)', '[CVE-2026-28780](https://nvd.nist.gov/vuln/detail/CVE-2026-28780)', '[CVE-2025-23048](https://nvd.nist.gov/vuln/detail/CVE-2025-23048)']

### Important
  
python3 - ['[CVE-2026-0672](https://nvd.nist.gov/vuln/detail/CVE-2026-0672)', '[CVE-2026-4786](https://nvd.nist.gov/vuln/detail/CVE-2026-4786)', '[CVE-2026-3644](https://nvd.nist.gov/vuln/detail/CVE-2026-3644)', '[CVE-2026-4224](https://nvd.nist.gov/vuln/detail/CVE-2026-4224)']
  
linux - ['[CVE-2026-43284](https://nvd.nist.gov/vuln/detail/CVE-2026-43284)']
  
httpd - ['[CVE-2026-23918](https://nvd.nist.gov/vuln/detail/CVE-2026-23918)', '[BDSA-2026-9411](https://nvd.nist.gov/vuln/detail/BDSA-2026-9411)', '[CVE-2025-59775](https://nvd.nist.gov/vuln/detail/CVE-2025-59775)', '[CVE-2026-24072](https://nvd.nist.gov/vuln/detail/CVE-2026-24072)', '[CVE-2025-49812](https://nvd.nist.gov/vuln/detail/CVE-2025-49812)', '[CVE-2024-43204](https://nvd.nist.gov/vuln/detail/CVE-2024-43204)', '[CVE-2025-55753](https://nvd.nist.gov/vuln/detail/CVE-2025-55753)', '[BDSA-2026-9071](https://nvd.nist.gov/vuln/detail/BDSA-2026-9071)', '[CVE-2024-43394](https://nvd.nist.gov/vuln/detail/CVE-2024-43394)', '[CVE-2026-29169](https://nvd.nist.gov/vuln/detail/CVE-2026-29169)', '[CVE-2026-29168](https://nvd.nist.gov/vuln/detail/CVE-2026-29168)', '[CVE-2025-49630](https://nvd.nist.gov/vuln/detail/CVE-2025-49630)', '[BDSA-2026-9417](https://nvd.nist.gov/vuln/detail/BDSA-2026-9417)', '[CVE-2025-53020](https://nvd.nist.gov/vuln/detail/CVE-2025-53020)', '[CVE-2024-47252](https://nvd.nist.gov/vuln/detail/CVE-2024-47252)', '[BDSA-2026-9418](https://nvd.nist.gov/vuln/detail/BDSA-2026-9418)', '[CVE-2025-58098](https://nvd.nist.gov/vuln/detail/CVE-2025-58098)', '[CVE-2026-34059](https://nvd.nist.gov/vuln/detail/CVE-2026-34059)']

### Moderate
  
python3 - ['[CVE-2025-8291](https://nvd.nist.gov/vuln/detail/CVE-2025-8291)', '[CVE-2025-13837](https://nvd.nist.gov/vuln/detail/CVE-2025-13837)', '[CVE-2025-12084](https://nvd.nist.gov/vuln/detail/CVE-2025-12084)', '[CVE-2025-6069](https://nvd.nist.gov/vuln/detail/CVE-2025-6069)', '[CVE-2025-6075](https://nvd.nist.gov/vuln/detail/CVE-2025-6075)']
  
httpd - ['[BDSA-2026-9420](https://nvd.nist.gov/vuln/detail/BDSA-2026-9420)']
  
systemd - ['[CVE-2026-40225](https://nvd.nist.gov/vuln/detail/CVE-2026-40225)', '[CVE-2026-40226](https://nvd.nist.gov/vuln/detail/CVE-2026-40226)']

### Low
  
python3 - ['[CVE-2024-11168](https://nvd.nist.gov/vuln/detail/CVE-2024-11168)', '[CVE-2025-1795](https://nvd.nist.gov/vuln/detail/CVE-2025-1795)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'systemd'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
python3-3.10.20-1.ph4.x86_64.rpm | size : 1.4M , sha256 : b534e5f970e3e3b631f0b82db0b461d99f6aa0679810be354c71e057f83d433d , build time : Wed, 13 May 2026 09:50:56 UTC
  
python3-curses-3.10.20-1.ph4.x86_64.rpm | size : 64K , sha256 : ee204c4330fb7f5beb23fd43bd5a424e864631955de4d47376a81d2e42c529ce , build time : Wed, 13 May 2026 09:50:56 UTC
  
python3-devel-3.10.20-1.ph4.x86_64.rpm | size : 192K , sha256 : dabfaa4fd85d5da20ff89bcea2b09f9e6e1cbd960b23229be505dcd9b6b924e4 , build time : Wed, 13 May 2026 09:50:56 UTC
  
python3-libs-3.10.20-1.ph4.x86_64.rpm | size : 8.1M , sha256 : ab122d4526ea40772fb983f32c9226a8ded03ce331f6577d60100dab461708f7 , build time : Wed, 13 May 2026 09:50:56 UTC
  
python3-macros-3.10.20-1.ph4.noarch.rpm | size : 20K , sha256 : 73f9e0211be59ae0b2d53814929a6cf3cc73cb8371ad9219789d9b715e02431b , build time : Wed, 13 May 2026 09:50:56 UTC
  
python3-test-3.10.20-1.ph4.x86_64.rpm | size : 3.2M , sha256 : 8beeabf763871322cd4004829884008c77b382c4065a7f1e3ba3411a27011d32 , build time : Wed, 13 May 2026 09:50:56 UTC
  
python3-tools-3.10.20-1.ph4.x86_64.rpm | size : 152K , sha256 : b90ce12d8fdf0e6caf517ede508890fe731b5468c76ade35aee0cd26118af2e2 , build time : Wed, 13 May 2026 09:50:56 UTC
  
python3-xml-3.10.20-1.ph4.x86_64.rpm | size : 100K , sha256 : 18b776a72cf237e1420506b2822c4bee13b2409e9024e84f307c01fdc1bf2a6d , build time : Wed, 13 May 2026 09:50:56 UTC
  
linux-5.10.255-1.ph4.x86_64.rpm | size : 32M , sha256 : e2f4ea638b8b7730c6a13dfb43d9c0ddbbab800de8329ba9748c81f6c363b41c , build time : Wed, 13 May 2026 11:00:29 UTC
  
linux-devel-5.10.255-1.ph4.x86_64.rpm | size : 12M , sha256 : d6f46c5db31fc8ad52ed08396df9071764a931c38a923300e4d85a3dce59b684 , build time : Wed, 13 May 2026 10:05:59 UTC
  
linux-docs-5.10.255-1.ph4.x86_64.rpm | size : 7.9M , sha256 : 101f463519c99639e1d614995255c751f7db58049b80fb5077aa7d47284996db , build time : Wed, 13 May 2026 10:05:59 UTC
  
linux-drivers-gpu-5.10.255-1.ph4.x86_64.rpm | size : 3.8M , sha256 : fea5773fd7fee89708b2dca9ec70363d250525d7b4aebbbe810e1be9a95e9874 , build time : Wed, 13 May 2026 10:05:59 UTC
  
linux-drivers-intel-sgx-5.10.255-1.ph4.x86_64.rpm | size : 76K , sha256 : f94a64b63220015277f817dfa89c6b075df7ff25b00dd22837ad43628729794c , build time : Wed, 13 May 2026 10:05:59 UTC
  
linux-drivers-sound-5.10.255-1.ph4.x86_64.rpm | size : 684K , sha256 : cef9a25143aabf80bd473390765c93152801209cdb1457c81c7cec223bea59de , build time : Wed, 13 May 2026 10:05:59 UTC
  
linux-esx-5.10.255-1.ph4.x86_64.rpm | size : 14M , sha256 : f8caeb4cfe6db6c70d98f7062c67669d148b913b9c0faa2b714adcdb9b44a583 , build time : Wed, 13 May 2026 11:00:22 UTC
  
linux-esx-devel-5.10.255-1.ph4.x86_64.rpm | size : 11M , sha256 : a9ffa922ae65611efef0ea18af9700a3f9e5c07f928776b23e4bb90c63e8c31a , build time : Wed, 13 May 2026 09:58:21 UTC
  
linux-esx-docs-5.10.255-1.ph4.x86_64.rpm | size : 7.9M , sha256 : 7248e66859830fb7e4d7b0966d439f4a05cb8eda234701c0198cdda2339cd42e , build time : Wed, 13 May 2026 09:58:21 UTC
  
linux-oprofile-5.10.255-1.ph4.x86_64.rpm | size : 84K , sha256 : 36a8f5c483593d7cad13e020698154b92625603dd54aad34ee2accdeb600c72c , build time : Wed, 13 May 2026 10:05:59 UTC
  
linux-python3-perf-5.10.255-1.ph4.x86_64.rpm | size : 192K , sha256 : 84ad64cca2fbccaad53a900bab22f9971389b9f051d662376e447a959648a727 , build time : Wed, 13 May 2026 10:05:59 UTC
  
linux-secure-5.10.255-1.ph4.x86_64.rpm | size : 26M , sha256 : 652dcfb8915784708ac840abcb7ec64a4c9b69462890d20dec22b3fd14ccbd30 , build time : Wed, 13 May 2026 11:01:01 UTC
  
linux-secure-devel-5.10.255-1.ph4.x86_64.rpm | size : 12M , sha256 : 68c69ac9a0dbcea11bbba20a2323461f644f01ad4f0090b3d68646a48907a96b , build time : Wed, 13 May 2026 09:58:21 UTC
  
linux-secure-docs-5.10.255-1.ph4.x86_64.rpm | size : 7.9M , sha256 : 3dcbde287c98600938e2bed371fc04b4891a3479e70f7653b14b8c4345f2f5a5 , build time : Wed, 13 May 2026 09:58:21 UTC
  
linux-tools-5.10.255-1.ph4.x86_64.rpm | size : 1.7M , sha256 : 57ad97a58d6afb1bf20741fdd3951656859ed0675ae83cb01252800118508d0b , build time : Wed, 13 May 2026 10:05:59 UTC
  
httpd-2.4.67-1.ph4.x86_64.rpm | size : 1.7M , sha256 : e174e337381b3bb58b731a60496c0cf09668840ba2c628a1dd0d4fddc34432a6 , build time : Wed, 13 May 2026 10:05:49 UTC
  
httpd-devel-2.4.67-1.ph4.x86_64.rpm | size : 180K , sha256 : cba548fac2f5e93a6da60441b2c709e19328bb3ce05e6499d476d273963461e5 , build time : Wed, 13 May 2026 10:05:49 UTC
  
httpd-docs-2.4.67-1.ph4.x86_64.rpm | size : 3.8M , sha256 : 2d68de0a14b0111e5cc11f89c9989e85d70c03770f2e0c076200e6efd8aff144 , build time : Wed, 13 May 2026 10:05:49 UTC
  
httpd-tools-2.4.67-1.ph4.x86_64.rpm | size : 24K , sha256 : d6947ed3629968bbbe7aecb95edbaef6ff40997c6b3cc6ed9039a330a9708774 , build time : Wed, 13 May 2026 10:05:49 UTC
  
systemd-247.13-20.ph4.x86_64.rpm | size : 3.6M , sha256 : 527aaddd25855bf3ce3f14cd1ba6ab7a6516593dac84beb72471a178965a0c4e , build time : Wed, 13 May 2026 09:58:20 UTC
  
systemd-container-247.13-20.ph4.x86_64.rpm | size : 216K , sha256 : f55555a96b51d0a0dfd268eb215cf7f036764a72e90d3f43ee4f460f0d5c5e70 , build time : Wed, 13 May 2026 09:58:20 UTC
  
systemd-devel-247.13-20.ph4.x86_64.rpm | size : 48K , sha256 : a3a077e3947fe4dfaca8f4a92ea27e0a842dd1ccfd84458f6b9aa04f0bf2c0bb , build time : Wed, 13 May 2026 09:58:20 UTC
  
systemd-journal-remote-247.13-20.ph4.x86_64.rpm | size : 72K , sha256 : f184ab587b51a936a61b4c9d78797be500c38c6aa1305337596f2cc846a37d00 , build time : Wed, 13 May 2026 09:58:20 UTC
  
systemd-lang-247.13-20.ph4.x86_64.rpm | size : 100K , sha256 : 320c55ac0bec74317605d3041122f6bd22aa80ffb8037c3810ea5cc791e9e419 , build time : Wed, 13 May 2026 09:58:20 UTC
  
systemd-libs-247.13-20.ph4.x86_64.rpm | size : 548K , sha256 : a2612cf0d32aaa5c9b0eea216373eaea952da7b9b1ebff7c01804d5d56847ba7 , build time : Wed, 13 May 2026 09:58:20 UTC
  
systemd-pam-247.13-20.ph4.x86_64.rpm | size : 208K , sha256 : 6369d5cc84f525596b03a8f03657cb1326504016d03b7701b7ec7ca52b8e260f , build time : Wed, 13 May 2026 09:58:20 UTC
  
systemd-rpm-macros-247.13-20.ph4.noarch.rpm | size : 24K , sha256 : 3cb8039aeb68d914ce0d0bf9015bf31c09112b3fb233f26b5e80df6878fcc673 , build time : Wed, 13 May 2026 09:58:20 UTC
  
systemd-tests-247.13-20.ph4.x86_64.rpm | size : 4.0M , sha256 : c1e85b0df4fcf4874c6addebd4b0d8f231b214f6e4c65960b30e4ee4be32b570 , build time : Wed, 13 May 2026 09:58:20 UTC
  
systemd-udev-247.13-20.ph4.x86_64.rpm | size : 1.3M , sha256 : c070f1e8ec137a655abf3f8dbc452f3f0ad170312b1f961759d55c6d2f4c99b0 , build time : Wed, 13 May 2026 09:58:20 UTC
