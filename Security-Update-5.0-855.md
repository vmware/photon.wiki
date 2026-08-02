



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2026-5.0-0855
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2026-05-22
  
Affected Release: 5.0

## Details
  
Updates of ['libxml2', 'rubygem-addressable', 'glibc', 'python3-Pygments', 'libvirt', 'glib', 'ansible-community-general', 'docker', 'go', 'containerd', 'kafka', 'gtk3', 'python3-idna'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
libxml2 - ['[CVE-2025-49796](https://nvd.nist.gov/vuln/detail/CVE-2025-49796)', '[CVE-2025-49794](https://nvd.nist.gov/vuln/detail/CVE-2025-49794)']
  
glib - ['[CVE-2024-52533](https://nvd.nist.gov/vuln/detail/CVE-2024-52533)', '[CVE-2025-14087](https://nvd.nist.gov/vuln/detail/CVE-2025-14087)']
  
go - ['[CVE-2026-27143](https://nvd.nist.gov/vuln/detail/CVE-2026-27143)']

### Important
  
libxml2 - ['[CVE-2025-49795](https://nvd.nist.gov/vuln/detail/CVE-2025-49795)', '[CVE-2025-32414](https://nvd.nist.gov/vuln/detail/CVE-2025-32414)', '[CVE-2025-32415](https://nvd.nist.gov/vuln/detail/CVE-2025-32415)', '[CVE-2025-6021](https://nvd.nist.gov/vuln/detail/CVE-2025-6021)']
  
rubygem-addressable - ['[CVE-2026-35611](https://nvd.nist.gov/vuln/detail/CVE-2026-35611)']
  
glibc - ['[CVE-2026-0915](https://nvd.nist.gov/vuln/detail/CVE-2026-0915)', '[CVE-2025-15281](https://nvd.nist.gov/vuln/detail/CVE-2025-15281)', '[CVE-2024-33602](https://nvd.nist.gov/vuln/detail/CVE-2024-33602)', '[CVE-2023-5156](https://nvd.nist.gov/vuln/detail/CVE-2023-5156)', '[CVE-2024-2961](https://nvd.nist.gov/vuln/detail/CVE-2024-2961)', '[CVE-2026-4046](https://nvd.nist.gov/vuln/detail/CVE-2026-4046)', '[CVE-2023-6779](https://nvd.nist.gov/vuln/detail/CVE-2023-6779)', '[CVE-2024-33601](https://nvd.nist.gov/vuln/detail/CVE-2024-33601)', '[CVE-2024-33599](https://nvd.nist.gov/vuln/detail/CVE-2024-33599)', '[CVE-2023-4911](https://nvd.nist.gov/vuln/detail/CVE-2023-4911)', '[CVE-2026-4437](https://nvd.nist.gov/vuln/detail/CVE-2026-4437)', '[CVE-2023-6246](https://nvd.nist.gov/vuln/detail/CVE-2023-6246)', '[CVE-2025-8058](https://nvd.nist.gov/vuln/detail/CVE-2025-8058)', '[CVE-2025-4802](https://nvd.nist.gov/vuln/detail/CVE-2025-4802)', '[CVE-2026-0861](https://nvd.nist.gov/vuln/detail/CVE-2026-0861)']
  
glib - ['[CVE-2025-13601](https://nvd.nist.gov/vuln/detail/CVE-2025-13601)']
  
docker - ['[CVE-2026-34040](https://nvd.nist.gov/vuln/detail/CVE-2026-34040)', '[CVE-2026-33997](https://nvd.nist.gov/vuln/detail/CVE-2026-33997)']
  
go - ['[CVE-2026-27144](https://nvd.nist.gov/vuln/detail/CVE-2026-27144)']
  
containerd - ['[CVE-2024-40635](https://nvd.nist.gov/vuln/detail/CVE-2024-40635)']
  
kafka - ['[CVE-2026-35554](https://nvd.nist.gov/vuln/detail/CVE-2026-35554)']
  
gtk3 - ['[CVE-2024-6655](https://nvd.nist.gov/vuln/detail/CVE-2024-6655)']
  
python3-idna - ['[CVE-2024-3651](https://nvd.nist.gov/vuln/detail/CVE-2024-3651)']

### Moderate
  
python3-Pygments - ['[CVE-2022-40896](https://nvd.nist.gov/vuln/detail/CVE-2022-40896)']
  
libvirt - ['[CVE-2023-3750](https://nvd.nist.gov/vuln/detail/CVE-2023-3750)']
  
ansible-community-general - ['[CVE-2025-14010](https://nvd.nist.gov/vuln/detail/CVE-2025-14010)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['glibc'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
libxml2-2.12.10-8.1.1.ph5.x86_64.rpm | size : 612K , sha256 : d08dd15de08ce4638196f2b6e37e9ceee24a93731fb28a81eadd3996c8d20dd7 , build time : Thu, 21 May 2026 06:18:04 UTC
  
libxml2-devel-2.12.10-8.1.1.ph5.x86_64.rpm | size : 372K , sha256 : aef742c2b5e2ed9f065c0a707718824e3c978515bd1e726a1eb2ad1331934148 , build time : Thu, 21 May 2026 06:18:04 UTC
  
rubygem-addressable-2.8.7-1.2.1.ph5.noarch.rpm | size : 200K , sha256 : e30aff983c0a4dd28207585b0b8358fd41182b0c175c67ef60dec371735efb03 , build time : Thu, 21 May 2026 08:22:27 UTC
  
glibc-2.36-23.1.1.ph5.x86_64.rpm | size : 1.9M , sha256 : 2216aaecc54540a2bf3613bef9ac0d21b89185e4d8691fc25b5ab9a97df449c7 , build time : Thu, 21 May 2026 05:19:13 UTC
  
glibc-devel-2.36-23.1.1.ph5.x86_64.rpm | size : 2.0M , sha256 : 42b7f2813d28af163dd0955d99e636ae0241d4aaed8f447d0448868590fb413e , build time : Thu, 21 May 2026 05:19:13 UTC
  
glibc-i18n-2.36-23.1.1.ph5.x86_64.rpm | size : 3.3M , sha256 : 7c8a4a79d3f820ab1707f7d9ea8d004bfd93ff1378fe4e7f3518713e8e5b2aaa , build time : Thu, 21 May 2026 05:19:13 UTC
  
glibc-iconv-2.36-23.1.1.ph5.x86_64.rpm | size : 1.5M , sha256 : 7e54407a3c976002cf45420c1bf8adcd792d2ecc409ed0a71e470b2627a8472a , build time : Thu, 21 May 2026 05:19:13 UTC
  
glibc-lang-2.36-23.1.1.ph5.x86_64.rpm | size : 708K , sha256 : 814b3e2352740990b83525ecd232a7c58f3d4abf63ee0bc235d5a6c6d191cbbd , build time : Thu, 21 May 2026 05:19:13 UTC
  
glibc-libs-2.36-23.1.1.ph5.x86_64.rpm | size : 1.7M , sha256 : 174f6ceea0f649a4327e8b4d22f1c4f1696ab97d1cb611b6a64f097f78a3fda7 , build time : Thu, 21 May 2026 05:19:13 UTC
  
glibc-nscd-2.36-23.1.1.ph5.x86_64.rpm | size : 84K , sha256 : cd042d58060365fc22f720cbd4d472c7491d9f8ffbafd12c55b140bf756223ef , build time : Thu, 21 May 2026 05:19:13 UTC
  
glibc-tools-2.36-23.1.1.ph5.x86_64.rpm | size : 344K , sha256 : 3535c9cfa7977e87972c6fcb02837fcd41b565278eb0dabed8d5b52f7cee2e7c , build time : Thu, 21 May 2026 05:19:13 UTC
  
python3-Pygments-2.19.2-2.ph5.noarch.rpm | size : 976K , sha256 : 15da7766a98b520884887624a65b8dfc13744de97b84f5f1384a0ce277cb3553 , build time : Thu, 21 May 2026 20:53:01 UTC
  
libvirt-9.3.0-12.1.1.ph5.x86_64.rpm | size : 2.8M , sha256 : 7e9cf21b793809ec852af990d6a0660aeab58ff640e9ed48842995dcaee602f8 , build time : Thu, 21 May 2026 08:14:23 UTC
  
libvirt-devel-9.3.0-12.1.1.ph5.x86_64.rpm | size : 76K , sha256 : f4e85a7da434ba28f1059cccc1815a4511c37592fe9c0a1b5127706574206cc2 , build time : Thu, 21 May 2026 08:14:23 UTC
  
libvirt-docs-9.3.0-12.1.1.ph5.x86_64.rpm | size : 3.3M , sha256 : 2af1763e330b96a46445277f6c6500fa5e22d83796c141e2afe0b944af2f6153 , build time : Thu, 21 May 2026 08:14:23 UTC
  
glib-2.75.2-15.1.1.ph5.x86_64.rpm | size : 1.3M , sha256 : dd0910c6b804b895e6dea3f96d868265729bded42be5d8d916d4d4d3b9807a2d , build time : Thu, 21 May 2026 06:30:17 UTC
  
glib-devel-2.75.2-15.1.1.ph5.x86_64.rpm | size : 3.2M , sha256 : 7368af3e05d1c9174b55ff0b9eef17ab694e0863d140c915d306b8890e978ab9 , build time : Thu, 21 May 2026 06:30:17 UTC
  
glib-schemas-2.75.2-15.1.1.ph5.x86_64.rpm | size : 44K , sha256 : b21da3d0d9fde866cdddc57b524fc60aebcb33cee90bb59001470db0b9dc6ee0 , build time : Thu, 21 May 2026 06:30:17 UTC
  
ansible-community-general-12.2.0-2.ph5.noarch.rpm | size : 1.5M , sha256 : bc0a62258e3b7c6df24be187dbdc4c76f002c01aa0476b2a60294353d7ea1980 , build time : Fri, 22 May 2026 04:01:13 UTC
  
docker-28.2.2-7.4.1.ph5.x86_64.rpm | size : 12K , sha256 : 4494b23676774e12204c3a4d3b6ee3a789c792639e3068fe99ef3cf6c31217ff , build time : Thu, 21 May 2026 13:49:45 UTC
  
docker-buildx-0.17.1-5.1.1.ph5.x86_64.rpm | size : 14M , sha256 : fc6218cebf8b837d56d91c8a5e76ab19ba6094d02c0a928f6442bcf274c18228 , build time : Thu, 21 May 2026 13:54:05 UTC
  
docker-cli-28.2.2-7.4.1.ph5.x86_64.rpm | size : 17M , sha256 : 70c8a6d4aa0d9fb29ebe2fe0d7e6f477d81239d2864976de9ba9d580977aa5eb , build time : Thu, 21 May 2026 13:49:45 UTC
  
docker-doc-28.2.2-7.4.1.ph5.x86_64.rpm | size : 160K , sha256 : 7e98ed40674c67d8cf89c8076b0ca4aaa69d2ef13187b6f8b9a5dcedc1e79dec , build time : Thu, 21 May 2026 13:49:45 UTC
  
docker-engine-28.2.2-7.4.1.ph5.x86_64.rpm | size : 21M , sha256 : 6ca588107a5fdcd7942becbfd95a4b3c5de0c5d0fea7bf02d7380e56514a5d2d , build time : Thu, 21 May 2026 13:49:45 UTC
  
docker-py3-6.0.0-6.1.1.ph5.noarch.rpm | size : 260K , sha256 : 9cf4a8a5e98b52a182f915b70e15fb53bf50f26704e398bcf629673924a4b47b , build time : Thu, 21 May 2026 11:58:06 UTC
  
docker-pycreds3-0.4.0-3.1.1.ph5.noarch.rpm | size : 20K , sha256 : c49eb7a4295093e7845321b437d65338b279efe2de3d37d3b9ebdda9b98f5cff , build time : Thu, 21 May 2026 07:22:37 UTC
  
docker-rootless-28.2.2-7.4.1.ph5.x86_64.rpm | size : 20K , sha256 : c1889b6b2a68cecba9d87d74d7e7e75329346da2250c9b3135bdcb74842be8b7 , build time : Thu, 21 May 2026 13:49:45 UTC
  
go-1.24.13-2.2.1.ph5.x86_64.rpm | size : 46M , sha256 : ff165cdecffc0646696f7e713bbbebcbb8e2a304982311697ada078c561524b0 , build time : Thu, 21 May 2026 06:48:06 UTC
  
containerd-2.1.5-2.1.1.ph5.x86_64.rpm | size : 18M , sha256 : b976434d069248a1646e122fa748b21c2b67488d74e9eaba06661d9c94f0b543 , build time : Thu, 21 May 2026 08:49:09 UTC
  
containerd-doc-2.1.5-2.1.1.ph5.x86_64.rpm | size : 24K , sha256 : 374dfe74f9139893833fb331c5921562d158e3712d2a09958c1730ea454c9cdf , build time : Thu, 21 May 2026 08:49:09 UTC
  
containerd-extras-2.1.5-2.1.1.ph5.x86_64.rpm | size : 8.5M , sha256 : ee0c81bcad04a1eff0f6869978a6bc03acfd01f2094ab4071745c36f54034700 , build time : Thu, 21 May 2026 08:49:09 UTC
  
kafka-4.1.2-2.ph5.x86_64.rpm | size : 123M , sha256 : f86d44b0046036a4e12b560c2955066fb25559a32738ed634b00e4a08c91adb4 , build time : Fri, 22 May 2026 00:03:19 UTC
  
gtk3-3.23.3-17.1.ph5.x86_64.rpm | size : 6.9M , sha256 : 185f305133fe4212d53f17cb8c9f114530042dff5bcc37cfe6ef09cce45cb181 , build time : Thu, 21 May 2026 09:26:33 UTC
  
gtk3-devel-3.23.3-17.1.ph5.x86_64.rpm | size : 1.2M , sha256 : 5d670b6a2e2e5505af59f80f0a30285371f153e6b69e47a619402854e2aeb9f0 , build time : Thu, 21 May 2026 09:26:33 UTC
  
python3-idna-3.3-4.1.1.ph5.noarch.rpm | size : 116K , sha256 : 4e2fc1a9c8c95370482b9a745f07a6e8e6cd9dad71f76319b01b76014596f332 , build time : Thu, 21 May 2026 06:44:57 UTC
