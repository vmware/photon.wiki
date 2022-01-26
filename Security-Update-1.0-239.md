



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2019-0239
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2019-06-17
  
Affected Release: 1.0

## Details
  
Updates of ['elfutils', 'binutils', 'krb5', 'nss', 'go', 'kubernetes', 'mesos'] packages of Photon OS have been 
released.
## Affected Packages

### Important
  
go - ['[CVE-2018-16873](https://nvd.nist.gov/vuln/detail/CVE-2018-16873)', 
'[CVE-2018-16874](https://nvd.nist.gov/vuln/detail/CVE-2018-16874)']
  
kubernetes - ['[CVE-2019-9946](https://nvd.nist.gov/vuln/detail/CVE-2019-9946)']
  
mesos - ['[CVE-2019-0204](https://nvd.nist.gov/vuln/detail/CVE-2019-0204)', 
'[CVE-2019-5736](https://nvd.nist.gov/vuln/detail/CVE-2019-5736)']

### Moderate
  
elfutils - ['[CVE-2019-7148](https://nvd.nist.gov/vuln/detail/CVE-2019-7148)', 
'[CVE-2019-7150](https://nvd.nist.gov/vuln/detail/CVE-2019-7150)', 
'[CVE-2019-7149](https://nvd.nist.gov/vuln/detail/CVE-2019-7149)']
  
binutils - ['[CVE-2018-17360](https://nvd.nist.gov/vuln/detail/CVE-2018-17360)', 
'[CVE-2018-17358](https://nvd.nist.gov/vuln/detail/CVE-2018-17358)', 
'[CVE-2019-9074](https://nvd.nist.gov/vuln/detail/CVE-2019-9074)']
  
krb5 - ['[CVE-2018-5729](https://nvd.nist.gov/vuln/detail/CVE-2018-5729)', 
'[CVE-2018-20217](https://nvd.nist.gov/vuln/detail/CVE-2018-20217)']
  
nss - ['[CVE-2018-12384](https://nvd.nist.gov/vuln/detail/CVE-2018-12384)', 
'[CVE-2018-12404](https://nvd.nist.gov/vuln/detail/CVE-2018-12404)']
  
kubernetes - ['[CVE-2019-1002101](https://nvd.nist.gov/vuln/detail/CVE-2019-1002101)', 
'[CVE-2019-1002100](https://nvd.nist.gov/vuln/detail/CVE-2019-1002100)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
elfutils-debuginfo-0.176-1.ph1.x86_64.rpm | size : 3.0M , sha256 : 
1743bd0588e0e37aab665b4d5fe88b50c35a5320cbba227897345d3505ae7a05 , build time : Sat, 15 Jun 2019 04:03:59 UTC
  
elfutils-devel-0.176-1.ph1.x86_64.rpm | size : 100K , sha256 : 
6407b672e7e47dbafa0d816e5efb952c37c183835635ac113b13301adc5a75c5 , build time : Sat, 15 Jun 2019 04:03:59 UTC
  
elfutils-libelf-0.176-1.ph1.x86_64.rpm | size : 308K , sha256 : 
fdddd690674e2e1c40895a77cec28eac055023f5b262579ac0188ce836924f36 , build time : Sat, 15 Jun 2019 04:03:59 UTC
  
elfutils-libelf-devel-static-0.176-1.ph1.x86_64.rpm | size : 92K , sha256 : 
749be879feff81bd90049f7975e8f5d752796e406dc6f48eada67629cab2f63e , build time : Sat, 15 Jun 2019 04:03:59 UTC
  
elfutils-devel-static-0.176-1.ph1.x86_64.rpm | size : 224K , sha256 : 
75054600c9d80900716a620e45276d471b0b8593900b3608f76fa0b289bebd5e , build time : Sat, 15 Jun 2019 04:03:59 UTC
  
elfutils-0.176-1.ph1.x86_64.rpm | size : 716K , sha256 : 
4c6b17ab7d9cae052d7a9b811346c512d37a51ea50c7d83a3f0b67d8b9d9a231 , build time : Sat, 15 Jun 2019 04:03:59 UTC
  
elfutils-libelf-devel-0.176-1.ph1.x86_64.rpm | size : 40K , sha256 : 
188b1698a29387ecdc8c20c5250c5bd891d48942ac4ff538a55872bf4033b0cd , build time : Sat, 15 Jun 2019 04:03:59 UTC
  
binutils-devel-2.31-7.ph1.x86_64.rpm | size : 756K , sha256 : 
91086892c23e53d12a803b7e775ec51642bece1d21ae7718f297df73e340f459 , build time : Sat, 15 Jun 2019 04:01:59 UTC
  
binutils-debuginfo-2.31-7.ph1.x86_64.rpm | size : 44M , sha256 : 
08825a709afdb30bb5aa8af55be285016d58d430863c1bd207f261d2a6570791 , build time : Sat, 15 Jun 2019 04:01:59 UTC
  
binutils-2.31-7.ph1.x86_64.rpm | size : 8.2M , sha256 : bcb02cfc726cb5da559136c9f19d0c10195b46dfd62594674b4bb8fabf431bda
 , build time : Sat, 15 Jun 2019 04:01:59 UTC
  
krb5-1.17-1.ph1.x86_64.rpm | size : 1.7M , sha256 : 1d25520aca9587f76439887fba53f630a29d74046695f936c84566ee3db32e97 , 
build time : Sat, 15 Jun 2019 04:14:22 UTC
  
krb5-debuginfo-1.17-1.ph1.x86_64.rpm | size : 4.8M , sha256 : 
c036da54fc2a6590bddb9835e716c466f14d8e38fbc08202598e11b9957ecc9e , build time : Sat, 15 Jun 2019 04:14:22 UTC
  
nss-debuginfo-3.44-1.ph1.x86_64.rpm | size : 212K , sha256 : 
1977a193d5329bc0c93306be17af2044c39eadd29007c7be807aebfda1103f7e , build time : Sat, 15 Jun 2019 04:11:40 UTC
  
nss-devel-3.44-1.ph1.x86_64.rpm | size : 496K , sha256 : 
8c75813fcda2a77aa343818820e16bd013c09ba937a110ad6b5cb127cf2c45ab , build time : Sat, 15 Jun 2019 04:11:40 UTC
  
nss-3.44-1.ph1.x86_64.rpm | size : 1.8M , sha256 : 847172a548a0dcc2bc013184ca5a89a96225371746eae0d6463a9e49c615f27d , 
build time : Sat, 15 Jun 2019 04:11:40 UTC
  
go-1.11.9-1.ph1.x86_64.rpm | size : 149M , sha256 : fa771f9106075259dcfcd01ee1d18331c9f188bb832272737455402c2995f596 , 
build time : Sat, 15 Jun 2019 04:18:57 UTC
  
kubernetes-kubeadm-1.12.7-1.ph1.x86_64.rpm | size : 11M , sha256 : 
a24e61517727334a89f8efab5e24a31cbf7c0251c195a410839f5cb43530be2a , build time : Sat, 15 Jun 2019 04:30:43 UTC
  
kubernetes-pause-1.12.7-1.ph1.x86_64.rpm | size : 316K , sha256 : 
cb755a6b8400d7004651f5433919355b14a9482ceaf4061db2c987f2c7da84a6 , build time : Sat, 15 Jun 2019 04:30:43 UTC
  
kubernetes-debuginfo-1.12.7-1.ph1.x86_64.rpm | size : 122M , sha256 : 
87bc837d6d9cdd5d19ccddab4b1d01fcfb1168efe413857f3af51e6eda262657 , build time : Sat, 15 Jun 2019 04:30:43 UTC
  
kubernetes-kubectl-extras-1.12.7-1.ph1.x86_64.rpm | size : 50M , sha256 : 
f1a1d4553ca935c67c24ba2802b617d9cd9552e70ea0c89f637948d13efe4586 , build time : Sat, 15 Jun 2019 04:30:43 UTC
  
kubernetes-1.12.7-1.ph1.x86_64.rpm | size : 188M , sha256 : 
7b446dfac4604f0a46021dd9b67180f495221b07aaa4e4bdd91bc36f4df42a6b , build time : Sat, 15 Jun 2019 04:30:43 UTC
  
kubernetes-kubeadm-1.12.7-1.ph1.x86_64.rpm | size : 11M , sha256 : 
a24e61517727334a89f8efab5e24a31cbf7c0251c195a410839f5cb43530be2a , build time : Sat, 15 Jun 2019 04:30:43 UTC
  
kubernetes-pause-1.12.7-1.ph1.x86_64.rpm | size : 316K , sha256 : 
cb755a6b8400d7004651f5433919355b14a9482ceaf4061db2c987f2c7da84a6 , build time : Sat, 15 Jun 2019 04:30:43 UTC
  
kubernetes-debuginfo-1.12.7-1.ph1.x86_64.rpm | size : 122M , sha256 : 
87bc837d6d9cdd5d19ccddab4b1d01fcfb1168efe413857f3af51e6eda262657 , build time : Sat, 15 Jun 2019 04:30:43 UTC
  
kubernetes-kubectl-extras-1.12.7-1.ph1.x86_64.rpm | size : 50M , sha256 : 
f1a1d4553ca935c67c24ba2802b617d9cd9552e70ea0c89f637948d13efe4586 , build time : Sat, 15 Jun 2019 04:30:43 UTC
  
kubernetes-1.12.7-1.ph1.x86_64.rpm | size : 188M , sha256 : 
7b446dfac4604f0a46021dd9b67180f495221b07aaa4e4bdd91bc36f4df42a6b , build time : Sat, 15 Jun 2019 04:30:43 UTC
  
mesos-devel-1.5.3-1.ph1.x86_64.rpm | size : 1.3M , sha256 : 
eacf45e5caaa3ea1b6ff8ab958e77c0e17fd9b7be4ac9724ac334982f9d72008 , build time : Sat, 15 Jun 2019 06:31:10 UTC
  
mesos-1.5.3-1.ph1.x86_64.rpm | size : 16M , sha256 : 6e7eb18a059a5e462a9e6440550d8f337f059071b94f9f05974cc7c78c97ff14 , 
build time : Sat, 15 Jun 2019 06:31:10 UTC
  
mesos-python-1.5.3-1.ph1.x86_64.rpm | size : 16M , sha256 : 
9fd2f87c9e457f99f8524a9c916f7e6c262e69770121b218d63740d15750dc74 , build time : Sat, 15 Jun 2019 06:31:10 UTC
  
mesos-debuginfo-1.5.3-1.ph1.x86_64.rpm | size : 470M , sha256 : 
06d653b8abc70639e2eeb5b9c939e337b75856492af0aaca914ebce867c19cd5 , build time : Sat, 15 Jun 2019 06:31:10 UTC
