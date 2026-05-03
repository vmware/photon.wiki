



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2022-4.0-0304
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2022-12-21
  
Affected Release: 4.0

## Details
  
Updates of ['curl', 'linux-rt', 'systemd', 'linux-aws', 'linux-secure'] packages of Photon OS have been released.
## Affected Packages

### Important
  
curl - ['[CVE-2022-43551](https://nvd.nist.gov/vuln/detail/CVE-2022-43551)']
  
linux-rt - ['[CVE-2022-3566](https://nvd.nist.gov/vuln/detail/CVE-2022-3566)', '[CVE-2022-4378](https://nvd.nist.gov/vuln/detail/CVE-2022-4378)', '[CVE-2022-20568](https://nvd.nist.gov/vuln/detail/CVE-2022-20568)']
  
linux-aws - ['[CVE-2022-3566](https://nvd.nist.gov/vuln/detail/CVE-2022-3566)', '[CVE-2022-4378](https://nvd.nist.gov/vuln/detail/CVE-2022-4378)', '[CVE-2022-20568](https://nvd.nist.gov/vuln/detail/CVE-2022-20568)']
  
linux-secure - ['[CVE-2022-3566](https://nvd.nist.gov/vuln/detail/CVE-2022-3566)', '[CVE-2022-4378](https://nvd.nist.gov/vuln/detail/CVE-2022-4378)', '[CVE-2022-20568](https://nvd.nist.gov/vuln/detail/CVE-2022-20568)']

### Moderate
  
curl - ['[CVE-2022-43552](https://nvd.nist.gov/vuln/detail/CVE-2022-43552)']
  
linux-rt - ['[CVE-2022-3643](https://nvd.nist.gov/vuln/detail/CVE-2022-3643)']
  
systemd - ['[CVE-2022-4415](https://nvd.nist.gov/vuln/detail/CVE-2022-4415)']
  
linux-aws - ['[CVE-2022-3643](https://nvd.nist.gov/vuln/detail/CVE-2022-3643)']
  
linux-secure - ['[CVE-2022-3643](https://nvd.nist.gov/vuln/detail/CVE-2022-3643)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-rt', 'systemd', 'linux-aws', 'linux-secure'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
curl-7.86.0-3.ph4.x86_64.rpm | size : 152K , sha256 : 94fd7e0f4c09924af5460a6023420906977e3b415347dd58e96e55813c399847 , build time : Wed, 21 Dec 2022 07:46:35 UTC
  
curl-devel-7.86.0-3.ph4.x86_64.rpm | size : 812K , sha256 : 922ad3e8f005d13d21a32f3fb908575e686e10535382fc4452a3d6f3a91bac06 , build time : Wed, 21 Dec 2022 07:46:35 UTC
  
curl-libs-7.86.0-3.ph4.x86_64.rpm | size : 288K , sha256 : 30e73bdd99b54da83d0f89882c203020f6c2644ae221a4b597bf72569b2282c6 , build time : Wed, 21 Dec 2022 07:46:35 UTC
  
linux-rt-5.10.159-1.ph4.x86_64.rpm | size : 30M , sha256 : c7f84b9bb940d2d687cf469620c89af30d0fc5eb6c115925e47ed55d0af61e8f , build time : Wed, 21 Dec 2022 15:53:31 UTC
  
linux-rt-devel-5.10.159-1.ph4.x86_64.rpm | size : 12M , sha256 : f33b46396dc137a12cf55739af183b4409947cb50bc09fb809719add9714c8cf , build time : Wed, 21 Dec 2022 14:13:43 UTC
  
linux-rt-docs-5.10.159-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 0ea89fc5637a0d359fea412da0cdefebe2492d9ef3857851e50d482c91273239 , build time : Wed, 21 Dec 2022 14:13:43 UTC
  
systemd-247.11-6.ph4.x86_64.rpm | size : 7.3M , sha256 : 29f655a78deadfa8c11305fa5fe4b85ea969a952e9d9b0f30e766d1bef86e0f6 , build time : Wed, 21 Dec 2022 07:48:44 UTC
  
systemd-container-247.11-6.ph4.x86_64.rpm | size : 212K , sha256 : a202922c102564901317762e328ccf4accbe928f476b58b57a9a1ba8dbbf2b19 , build time : Wed, 21 Dec 2022 07:48:44 UTC
  
systemd-devel-247.11-6.ph4.x86_64.rpm | size : 44K , sha256 : 6e4422b5628e2c0f46de7b74764792b120b959adc73a5c4f9a5f6b79fe009bb4 , build time : Wed, 21 Dec 2022 07:48:44 UTC
  
systemd-journal-remote-247.11-6.ph4.x86_64.rpm | size : 72K , sha256 : 64e3a6b964d0a01cf42618b11837ad3dc2d547ef8077f3afe6998a1f22de2e7d , build time : Wed, 21 Dec 2022 07:48:44 UTC
  
systemd-lang-247.11-6.ph4.x86_64.rpm | size : 96K , sha256 : 517770bbc17ef76ee26f9de14e1f6fb56a899a9ad45747dd35bdefc91fa7d575 , build time : Wed, 21 Dec 2022 07:48:44 UTC
  
systemd-libs-247.11-6.ph4.x86_64.rpm | size : 548K , sha256 : 9f8dd304849dfe3dd7730a3d4ed92d444b0aa188e3cfcf80917d9fd36ec8076f , build time : Wed, 21 Dec 2022 07:48:44 UTC
  
systemd-pam-247.11-6.ph4.x86_64.rpm | size : 208K , sha256 : 8e2627364f26c84dbd860e8b327273572f5b712f75d90687519f2af706a01857 , build time : Wed, 21 Dec 2022 07:48:44 UTC
  
systemd-rpm-macros-247.11-6.ph4.noarch.rpm | size : 20K , sha256 : 8807942411061cb39bddc86ff6e90af0f2c58cb6f9b6b86f2b27e75038a490fb , build time : Wed, 21 Dec 2022 07:48:44 UTC
  
systemd-tests-247.11-6.ph4.x86_64.rpm | size : 4.0M , sha256 : 251b652c07e7a0912328a34f27c2053939164276d8c213738bbf15550d29f295 , build time : Wed, 21 Dec 2022 07:48:44 UTC
  
systemd-udev-247.11-6.ph4.x86_64.rpm | size : 1.3M , sha256 : 5718f9bcceda151049c151ac6b6e96b16787b1ba5434692057af3a9509a20676 , build time : Wed, 21 Dec 2022 07:48:44 UTC
  
linux-aws-5.10.159-1.ph4.x86_64.rpm | size : 24M , sha256 : b3e4d98b37c43d81f5d806b52068405377a3e104624968eb313af798dc356622 , build time : Wed, 21 Dec 2022 14:12:34 UTC
  
linux-aws-devel-5.10.159-1.ph4.x86_64.rpm | size : 12M , sha256 : 192f33d9097c505dc927d10492927384e34515b491a081bb3077c11112ff2ec4 , build time : Wed, 21 Dec 2022 14:12:34 UTC
  
linux-aws-docs-5.10.159-1.ph4.x86_64.rpm | size : 7.8M , sha256 : ac386669c4c293042b36d76356586daaa516498be962b92cb299982e21a2c987 , build time : Wed, 21 Dec 2022 14:12:34 UTC
  
linux-aws-drivers-gpu-5.10.159-1.ph4.x86_64.rpm | size : 2.3M , sha256 : 6c0afed811a5af67bd5355638018e658a2c8350447f73620b0453cee2865b84d , build time : Wed, 21 Dec 2022 14:12:34 UTC
  
linux-aws-oprofile-5.10.159-1.ph4.x86_64.rpm | size : 44K , sha256 : 6d3627d9afea19df8ed5cd73020d8a7bee83ce15bc4203b8f7c492836f5b7bfc , build time : Wed, 21 Dec 2022 14:12:34 UTC
  
linux-aws-sound-5.10.159-1.ph4.x86_64.rpm | size : 268K , sha256 : 826775a1941266a94353f3fef643ff5f0bc7a2f90747e4f05ffc788c622b0e1c , build time : Wed, 21 Dec 2022 14:12:34 UTC
  
linux-secure-5.10.159-1.ph4.x86_64.rpm | size : 26M , sha256 : e26cfe38c57c59579e60d5ae45e02776877189db2faee59bc6e9d415b01a671f , build time : Wed, 21 Dec 2022 15:59:13 UTC
  
linux-secure-devel-5.10.159-1.ph4.x86_64.rpm | size : 12M , sha256 : 71f5231216f358b66069dbd900ea88e3af67f2b076f2ea5e82447384ca7e80ed , build time : Wed, 21 Dec 2022 13:54:23 UTC
  
linux-secure-docs-5.10.159-1.ph4.x86_64.rpm | size : 7.8M , sha256 : d38b75dae514ada4f9339a77d098b015638eef28fd8d36788d4d2c1ef2b81543 , build time : Wed, 21 Dec 2022 13:54:23 UTC
