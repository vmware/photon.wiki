# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2020-3.0-0103    
Type : Security   
Severity : {'Low', 'Important', 'Critical', 'Moderate'}    
Issued on : 2020-06-12   
Affected Versions : Photon OS 3.0    
   
## Details   
An update of {'glib-networking', 'glibc', 'openssh', 'kibana', 'gnutls', 'systemd'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
systemd - ['[CVE-2020-13776](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-13776)']    
### Important    
gnutls - ['[CVE-2020-13777](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-13777)']    
openssh - ['[CVE-2020-12062](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-12062)']    
kibana - ['[CVE-2020-7012](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-7012)', '[CVE-2020-7013](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-7013)']    
### Moderate    
glib-networking - ['[CVE-2020-13645](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-13645)']   
### Low   
glibc - ['[CVE-2019-19126](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19126)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['glibc', 'systemd'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
glib-networking-lang-2.59.1-3.ph3.x86_64.rpm , sha256 : 118c3398cdea37fd9d2165dcb9366bd0d5f36d4514b7c40d56c3200c13eb8732 , size : 84K , build_date : Thu, 11 Jun 2020 02:34:07 UTC    
glib-networking-2.59.1-3.ph3.x86_64.rpm , sha256 : a091e94c41c4b249e3959a9dc31ae74d3282b500974adf6257f49a5f7780ed54 , size : 54K , build_date : Thu, 11 Jun 2020 02:34:07 UTC    
glib-networking-lang-2.59.1-3.ph3.x86_64.rpm , sha256 : 118c3398cdea37fd9d2165dcb9366bd0d5f36d4514b7c40d56c3200c13eb8732 , size : 84K , build_date : Thu, 11 Jun 2020 02:34:07 UTC    
glib-networking-2.59.1-3.ph3.x86_64.rpm , sha256 : a091e94c41c4b249e3959a9dc31ae74d3282b500974adf6257f49a5f7780ed54 , size : 54K , build_date : Thu, 11 Jun 2020 02:34:07 UTC    
glib-networking-lang-2.59.1-3.ph3.x86_64.rpm , sha256 : 118c3398cdea37fd9d2165dcb9366bd0d5f36d4514b7c40d56c3200c13eb8732 , size : 84K , build_date : Thu, 11 Jun 2020 02:34:07 UTC    
glib-networking-2.59.1-3.ph3.x86_64.rpm , sha256 : a091e94c41c4b249e3959a9dc31ae74d3282b500974adf6257f49a5f7780ed54 , size : 54K , build_date : Thu, 11 Jun 2020 02:34:07 UTC    
glib-networking-lang-2.59.1-3.ph3.x86_64.rpm , sha256 : 118c3398cdea37fd9d2165dcb9366bd0d5f36d4514b7c40d56c3200c13eb8732 , size : 84K , build_date : Thu, 11 Jun 2020 02:34:07 UTC    
glib-networking-2.59.1-3.ph3.x86_64.rpm , sha256 : a091e94c41c4b249e3959a9dc31ae74d3282b500974adf6257f49a5f7780ed54 , size : 54K , build_date : Thu, 11 Jun 2020 02:34:07 UTC    
glibc-lang-2.28-7.ph3.x86_64.rpm , sha256 : 634c363ec718c7ea524d3d36a0585ae2a94577808b2bfcfc6418e99677aa1ec0 , size : 1.4M , build_date : Thu, 11 Jun 2020 02:21:30 UTC    
glibc-2.28-7.ph3.x86_64.rpm , sha256 : 3bd7fe93eab4204140cfd10586c0a0bb81935f226587ca9530afdc17cafc412e , size : 3.8M , build_date : Thu, 11 Jun 2020 02:21:30 UTC    
glibc-iconv-2.28-7.ph3.x86_64.rpm , sha256 : 7bf18fc3e25ce546253a169296478ebccef1dccefb5b3e52f9707b617a56eca4 , size : 2.8M , build_date : Thu, 11 Jun 2020 02:21:30 UTC    
glibc-nscd-2.28-7.ph3.x86_64.rpm , sha256 : 8c0e652fff5470e395c861c01325d7f343e58293d670a37b389f3a289669d4d5 , size : 78K , build_date : Thu, 11 Jun 2020 02:21:30 UTC    
glibc-tools-2.28-7.ph3.x86_64.rpm , sha256 : 8854b42841fc026bb4fba3f013d5de15f6367c9c49ce0b2bfd9aedd04d44f77d , size : 354K , build_date : Thu, 11 Jun 2020 02:21:30 UTC    
glibc-i18n-2.28-7.ph3.x86_64.rpm , sha256 : a488a07feac38e69d5447d5ca25694656960728646d54889f7f81aa98085b63e , size : 4.5M , build_date : Thu, 11 Jun 2020 02:21:30 UTC    
glibc-devel-2.28-7.ph3.x86_64.rpm , sha256 : 8cc380abd9189a5a9c5fb2dda7e3ce75d5973d461f466ecae4f1ffe48eb0c092 , size : 3.0M , build_date : Thu, 11 Jun 2020 02:21:30 UTC    
glibc-lang-2.28-7.ph3.x86_64.rpm , sha256 : 634c363ec718c7ea524d3d36a0585ae2a94577808b2bfcfc6418e99677aa1ec0 , size : 1.4M , build_date : Thu, 11 Jun 2020 02:21:30 UTC    
glibc-2.28-7.ph3.x86_64.rpm , sha256 : 3bd7fe93eab4204140cfd10586c0a0bb81935f226587ca9530afdc17cafc412e , size : 3.8M , build_date : Thu, 11 Jun 2020 02:21:30 UTC    
glibc-iconv-2.28-7.ph3.x86_64.rpm , sha256 : 7bf18fc3e25ce546253a169296478ebccef1dccefb5b3e52f9707b617a56eca4 , size : 2.8M , build_date : Thu, 11 Jun 2020 02:21:30 UTC    
glibc-nscd-2.28-7.ph3.x86_64.rpm , sha256 : 8c0e652fff5470e395c861c01325d7f343e58293d670a37b389f3a289669d4d5 , size : 78K , build_date : Thu, 11 Jun 2020 02:21:30 UTC    
glibc-tools-2.28-7.ph3.x86_64.rpm , sha256 : 8854b42841fc026bb4fba3f013d5de15f6367c9c49ce0b2bfd9aedd04d44f77d , size : 354K , build_date : Thu, 11 Jun 2020 02:21:30 UTC    
glibc-i18n-2.28-7.ph3.x86_64.rpm , sha256 : a488a07feac38e69d5447d5ca25694656960728646d54889f7f81aa98085b63e , size : 4.5M , build_date : Thu, 11 Jun 2020 02:21:30 UTC    
glibc-devel-2.28-7.ph3.x86_64.rpm , sha256 : 8cc380abd9189a5a9c5fb2dda7e3ce75d5973d461f466ecae4f1ffe48eb0c092 , size : 3.0M , build_date : Thu, 11 Jun 2020 02:21:30 UTC    
glibc-lang-2.28-7.ph3.x86_64.rpm , sha256 : 634c363ec718c7ea524d3d36a0585ae2a94577808b2bfcfc6418e99677aa1ec0 , size : 1.4M , build_date : Thu, 11 Jun 2020 02:21:30 UTC    
glibc-2.28-7.ph3.x86_64.rpm , sha256 : 3bd7fe93eab4204140cfd10586c0a0bb81935f226587ca9530afdc17cafc412e , size : 3.8M , build_date : Thu, 11 Jun 2020 02:21:30 UTC    
glibc-iconv-2.28-7.ph3.x86_64.rpm , sha256 : 7bf18fc3e25ce546253a169296478ebccef1dccefb5b3e52f9707b617a56eca4 , size : 2.8M , build_date : Thu, 11 Jun 2020 02:21:30 UTC    
glibc-nscd-2.28-7.ph3.x86_64.rpm , sha256 : 8c0e652fff5470e395c861c01325d7f343e58293d670a37b389f3a289669d4d5 , size : 78K , build_date : Thu, 11 Jun 2020 02:21:30 UTC    
glibc-tools-2.28-7.ph3.x86_64.rpm , sha256 : 8854b42841fc026bb4fba3f013d5de15f6367c9c49ce0b2bfd9aedd04d44f77d , size : 354K , build_date : Thu, 11 Jun 2020 02:21:30 UTC    
glibc-i18n-2.28-7.ph3.x86_64.rpm , sha256 : a488a07feac38e69d5447d5ca25694656960728646d54889f7f81aa98085b63e , size : 4.5M , build_date : Thu, 11 Jun 2020 02:21:30 UTC    
glibc-devel-2.28-7.ph3.x86_64.rpm , sha256 : 8cc380abd9189a5a9c5fb2dda7e3ce75d5973d461f466ecae4f1ffe48eb0c092 , size : 3.0M , build_date : Thu, 11 Jun 2020 02:21:30 UTC    
glibc-lang-2.28-7.ph3.x86_64.rpm , sha256 : 634c363ec718c7ea524d3d36a0585ae2a94577808b2bfcfc6418e99677aa1ec0 , size : 1.4M , build_date : Thu, 11 Jun 2020 02:21:30 UTC    
glibc-2.28-7.ph3.x86_64.rpm , sha256 : 3bd7fe93eab4204140cfd10586c0a0bb81935f226587ca9530afdc17cafc412e , size : 3.8M , build_date : Thu, 11 Jun 2020 02:21:30 UTC    
glibc-iconv-2.28-7.ph3.x86_64.rpm , sha256 : 7bf18fc3e25ce546253a169296478ebccef1dccefb5b3e52f9707b617a56eca4 , size : 2.8M , build_date : Thu, 11 Jun 2020 02:21:30 UTC    
glibc-nscd-2.28-7.ph3.x86_64.rpm , sha256 : 8c0e652fff5470e395c861c01325d7f343e58293d670a37b389f3a289669d4d5 , size : 78K , build_date : Thu, 11 Jun 2020 02:21:30 UTC    
glibc-tools-2.28-7.ph3.x86_64.rpm , sha256 : 8854b42841fc026bb4fba3f013d5de15f6367c9c49ce0b2bfd9aedd04d44f77d , size : 354K , build_date : Thu, 11 Jun 2020 02:21:30 UTC    
glibc-i18n-2.28-7.ph3.x86_64.rpm , sha256 : a488a07feac38e69d5447d5ca25694656960728646d54889f7f81aa98085b63e , size : 4.5M , build_date : Thu, 11 Jun 2020 02:21:30 UTC    
glibc-devel-2.28-7.ph3.x86_64.rpm , sha256 : 8cc380abd9189a5a9c5fb2dda7e3ce75d5973d461f466ecae4f1ffe48eb0c092 , size : 3.0M , build_date : Thu, 11 Jun 2020 02:21:30 UTC    
openssh-7.8p1-8.ph3.x86_64.rpm , sha256 : b40f38bf1d325f471d563f97b758a8cb5d6b580397ff1c978b9e8ab777f9805b , size : 11K , build_date : Thu, 11 Jun 2020 02:32:05 UTC    
openssh-server-7.8p1-8.ph3.x86_64.rpm , sha256 : c22ce083fe9fa28f8a7fe7c15468fd3f1432713d4138182ad21d6d0699571406 , size : 451K , build_date : Thu, 11 Jun 2020 02:32:05 UTC    
openssh-clients-7.8p1-8.ph3.x86_64.rpm , sha256 : 8a65d9e227b941103b5e339a09e3a9080997421e98991e5d3588ed388fd41048 , size : 1.5M , build_date : Thu, 11 Jun 2020 02:32:05 UTC    
openssh-7.8p1-8.ph3.x86_64.rpm , sha256 : b40f38bf1d325f471d563f97b758a8cb5d6b580397ff1c978b9e8ab777f9805b , size : 11K , build_date : Thu, 11 Jun 2020 02:32:05 UTC    
openssh-server-7.8p1-8.ph3.x86_64.rpm , sha256 : c22ce083fe9fa28f8a7fe7c15468fd3f1432713d4138182ad21d6d0699571406 , size : 451K , build_date : Thu, 11 Jun 2020 02:32:05 UTC    
openssh-clients-7.8p1-8.ph3.x86_64.rpm , sha256 : 8a65d9e227b941103b5e339a09e3a9080997421e98991e5d3588ed388fd41048 , size : 1.5M , build_date : Thu, 11 Jun 2020 02:32:05 UTC    
openssh-7.8p1-8.ph3.x86_64.rpm , sha256 : b40f38bf1d325f471d563f97b758a8cb5d6b580397ff1c978b9e8ab777f9805b , size : 11K , build_date : Thu, 11 Jun 2020 02:32:05 UTC    
openssh-server-7.8p1-8.ph3.x86_64.rpm , sha256 : c22ce083fe9fa28f8a7fe7c15468fd3f1432713d4138182ad21d6d0699571406 , size : 451K , build_date : Thu, 11 Jun 2020 02:32:05 UTC    
openssh-clients-7.8p1-8.ph3.x86_64.rpm , sha256 : 8a65d9e227b941103b5e339a09e3a9080997421e98991e5d3588ed388fd41048 , size : 1.5M , build_date : Thu, 11 Jun 2020 02:32:05 UTC    
openssh-7.8p1-8.ph3.x86_64.rpm , sha256 : b40f38bf1d325f471d563f97b758a8cb5d6b580397ff1c978b9e8ab777f9805b , size : 11K , build_date : Thu, 11 Jun 2020 02:32:05 UTC    
openssh-server-7.8p1-8.ph3.x86_64.rpm , sha256 : c22ce083fe9fa28f8a7fe7c15468fd3f1432713d4138182ad21d6d0699571406 , size : 451K , build_date : Thu, 11 Jun 2020 02:32:05 UTC    
openssh-clients-7.8p1-8.ph3.x86_64.rpm , sha256 : 8a65d9e227b941103b5e339a09e3a9080997421e98991e5d3588ed388fd41048 , size : 1.5M , build_date : Thu, 11 Jun 2020 02:32:05 UTC    
kibana-6.8.9-1.ph3.x86_64.rpm , sha256 : e00db649f18af6aab372094253252718ac5bb9137e3dd1d7ca78a149a8c0ff6d , size : 70M , build_date : Thu, 11 Jun 2020 03:09:20 UTC    
kibana-6.8.9-1.ph3.x86_64.rpm , sha256 : e00db649f18af6aab372094253252718ac5bb9137e3dd1d7ca78a149a8c0ff6d , size : 70M , build_date : Thu, 11 Jun 2020 03:09:20 UTC    
kibana-6.8.9-1.ph3.x86_64.rpm , sha256 : e00db649f18af6aab372094253252718ac5bb9137e3dd1d7ca78a149a8c0ff6d , size : 70M , build_date : Thu, 11 Jun 2020 03:09:20 UTC    
kibana-6.8.9-1.ph3.x86_64.rpm , sha256 : e00db649f18af6aab372094253252718ac5bb9137e3dd1d7ca78a149a8c0ff6d , size : 70M , build_date : Thu, 11 Jun 2020 03:09:20 UTC    
gnutls-3.6.14-1.ph3.x86_64.rpm , sha256 : b95dca0ade02466f8f92a826c975ee4e690a1cefdef857b8102ef781be4a6c81 , size : 1.6M , build_date : Thu, 11 Jun 2020 02:31:50 UTC    
gnutls-devel-3.6.14-1.ph3.x86_64.rpm , sha256 : 70674a82f9c816442dc1f7752538d7da476fab723e9062c4ce4188737054265e , size : 1.2M , build_date : Thu, 11 Jun 2020 02:31:50 UTC    
gnutls-3.6.14-1.ph3.x86_64.rpm , sha256 : b95dca0ade02466f8f92a826c975ee4e690a1cefdef857b8102ef781be4a6c81 , size : 1.6M , build_date : Thu, 11 Jun 2020 02:31:50 UTC    
gnutls-devel-3.6.14-1.ph3.x86_64.rpm , sha256 : 70674a82f9c816442dc1f7752538d7da476fab723e9062c4ce4188737054265e , size : 1.2M , build_date : Thu, 11 Jun 2020 02:31:50 UTC    
gnutls-3.6.14-1.ph3.x86_64.rpm , sha256 : b95dca0ade02466f8f92a826c975ee4e690a1cefdef857b8102ef781be4a6c81 , size : 1.6M , build_date : Thu, 11 Jun 2020 02:31:50 UTC    
gnutls-devel-3.6.14-1.ph3.x86_64.rpm , sha256 : 70674a82f9c816442dc1f7752538d7da476fab723e9062c4ce4188737054265e , size : 1.2M , build_date : Thu, 11 Jun 2020 02:31:50 UTC    
gnutls-3.6.14-1.ph3.x86_64.rpm , sha256 : b95dca0ade02466f8f92a826c975ee4e690a1cefdef857b8102ef781be4a6c81 , size : 1.6M , build_date : Thu, 11 Jun 2020 02:31:50 UTC    
gnutls-devel-3.6.14-1.ph3.x86_64.rpm , sha256 : 70674a82f9c816442dc1f7752538d7da476fab723e9062c4ce4188737054265e , size : 1.2M , build_date : Thu, 11 Jun 2020 02:31:50 UTC    
systemd-239-24.ph3.x86_64.rpm , sha256 : afcc6eea0389ab0eeba99247c394eda95dff9f38762c9ff73351f97e8b1fe153 , size : 6.6M , build_date : Thu, 11 Jun 2020 02:24:23 UTC    
systemd-lang-239-24.ph3.x86_64.rpm , sha256 : 557c99a4e722dd535d963c64f32500696f25d9f76dd7ecef3aecddd66ab1cf11 , size : 96K , build_date : Thu, 11 Jun 2020 02:24:23 UTC    
systemd-devel-239-24.ph3.x86_64.rpm , sha256 : fa1df22e858c73c6f951509a14b610ce469282723f66f87196a16f8e81e69207 , size : 294K , build_date : Thu, 11 Jun 2020 02:24:23 UTC    
systemd-239-24.ph3.x86_64.rpm , sha256 : afcc6eea0389ab0eeba99247c394eda95dff9f38762c9ff73351f97e8b1fe153 , size : 6.6M , build_date : Thu, 11 Jun 2020 02:24:23 UTC    
systemd-lang-239-24.ph3.x86_64.rpm , sha256 : 557c99a4e722dd535d963c64f32500696f25d9f76dd7ecef3aecddd66ab1cf11 , size : 96K , build_date : Thu, 11 Jun 2020 02:24:23 UTC    
systemd-devel-239-24.ph3.x86_64.rpm , sha256 : fa1df22e858c73c6f951509a14b610ce469282723f66f87196a16f8e81e69207 , size : 294K , build_date : Thu, 11 Jun 2020 02:24:23 UTC    
systemd-239-24.ph3.x86_64.rpm , sha256 : afcc6eea0389ab0eeba99247c394eda95dff9f38762c9ff73351f97e8b1fe153 , size : 6.6M , build_date : Thu, 11 Jun 2020 02:24:23 UTC    
systemd-lang-239-24.ph3.x86_64.rpm , sha256 : 557c99a4e722dd535d963c64f32500696f25d9f76dd7ecef3aecddd66ab1cf11 , size : 96K , build_date : Thu, 11 Jun 2020 02:24:23 UTC    
systemd-devel-239-24.ph3.x86_64.rpm , sha256 : fa1df22e858c73c6f951509a14b610ce469282723f66f87196a16f8e81e69207 , size : 294K , build_date : Thu, 11 Jun 2020 02:24:23 UTC    
systemd-239-24.ph3.x86_64.rpm , sha256 : afcc6eea0389ab0eeba99247c394eda95dff9f38762c9ff73351f97e8b1fe153 , size : 6.6M , build_date : Thu, 11 Jun 2020 02:24:23 UTC    
systemd-lang-239-24.ph3.x86_64.rpm , sha256 : 557c99a4e722dd535d963c64f32500696f25d9f76dd7ecef3aecddd66ab1cf11 , size : 96K , build_date : Thu, 11 Jun 2020 02:24:23 UTC    
systemd-devel-239-24.ph3.x86_64.rpm , sha256 : fa1df22e858c73c6f951509a14b610ce469282723f66f87196a16f8e81e69207 , size : 294K , build_date : Thu, 11 Jun 2020 02:24:23 UTC    
