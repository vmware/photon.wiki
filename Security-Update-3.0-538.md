



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-3.0-0538
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2023-02-26
  
Affected Release: 3.0

## Details
  
Updates of ['kafka', 'linux-secure', 'gnutls', 'harfbuzz', 'linux', 'telegraf', 'linux-esx', 'linux-rt', 'linux-aws', 'python3', 'containerd', 'openssl', 'bindutils'] packages of Photon OS have been released.
## Affected Packages

### Important
  
kafka - ['[CVE-2023-25194](https://nvd.nist.gov/vuln/detail/CVE-2023-25194)']
  
gnutls - ['[CVE-2023-0361](https://nvd.nist.gov/vuln/detail/CVE-2023-0361)']
  
harfbuzz - ['[CVE-2023-25193](https://nvd.nist.gov/vuln/detail/CVE-2023-25193)']
  
linux - ['[CVE-2023-23559](https://nvd.nist.gov/vuln/detail/CVE-2023-23559)']
  
openssl - ['[CVE-2022-4450](https://nvd.nist.gov/vuln/detail/CVE-2022-4450)', '[CVE-2023-0215](https://nvd.nist.gov/vuln/detail/CVE-2023-0215)', '[CVE-2023-0286](https://nvd.nist.gov/vuln/detail/CVE-2023-0286)']
  
bindutils - ['[CVE-2022-3736](https://nvd.nist.gov/vuln/detail/CVE-2022-3736)']

### Moderate
  
linux-secure - ['[CVE-2022-3061](https://nvd.nist.gov/vuln/detail/CVE-2022-3061)', '[CVE-2023-23454](https://nvd.nist.gov/vuln/detail/CVE-2023-23454)', '[CVE-2022-0480](https://nvd.nist.gov/vuln/detail/CVE-2022-0480)']
  
linux - ['[CVE-2022-3303](https://nvd.nist.gov/vuln/detail/CVE-2022-3303)', '[CVE-2021-44879](https://nvd.nist.gov/vuln/detail/CVE-2021-44879)', '[CVE-2022-3061](https://nvd.nist.gov/vuln/detail/CVE-2022-3061)', '[CVE-2023-23454](https://nvd.nist.gov/vuln/detail/CVE-2023-23454)', '[CVE-2023-1073](https://nvd.nist.gov/vuln/detail/CVE-2023-1073)', '[CVE-2023-1074](https://nvd.nist.gov/vuln/detail/CVE-2023-1074)', '[CVE-2022-0480](https://nvd.nist.gov/vuln/detail/CVE-2022-0480)']
  
telegraf - ['[CVE-2022-40716](https://nvd.nist.gov/vuln/detail/CVE-2022-40716)']
  
linux-esx - ['[CVE-2022-3061](https://nvd.nist.gov/vuln/detail/CVE-2022-3061)', '[CVE-2023-23454](https://nvd.nist.gov/vuln/detail/CVE-2023-23454)', '[CVE-2022-0480](https://nvd.nist.gov/vuln/detail/CVE-2022-0480)']
  
linux-rt - ['[CVE-2022-3061](https://nvd.nist.gov/vuln/detail/CVE-2022-3061)', '[CVE-2023-23454](https://nvd.nist.gov/vuln/detail/CVE-2023-23454)', '[CVE-2022-0480](https://nvd.nist.gov/vuln/detail/CVE-2022-0480)']
  
linux-aws - ['[CVE-2022-3061](https://nvd.nist.gov/vuln/detail/CVE-2022-3061)', '[CVE-2023-23454](https://nvd.nist.gov/vuln/detail/CVE-2023-23454)', '[CVE-2022-0480](https://nvd.nist.gov/vuln/detail/CVE-2022-0480)']
  
python3 - ['[CVE-2022-40897](https://nvd.nist.gov/vuln/detail/CVE-2022-40897)']
  
containerd - ['[CVE-2022-23471](https://nvd.nist.gov/vuln/detail/CVE-2022-23471)']
  
openssl - ['[CVE-2022-4304](https://nvd.nist.gov/vuln/detail/CVE-2022-4304)']
  
bindutils - ['[CVE-2022-3094](https://nvd.nist.gov/vuln/detail/CVE-2022-3094)', '[CVE-2022-3924](https://nvd.nist.gov/vuln/detail/CVE-2022-3924)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-secure', 'linux', 'linux-esx', 'linux-rt', 'linux-aws'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
kafka-3.4.0-1.ph3.x86_64.rpm | size : 106M , sha256 : 282f273cdc8dff601c864ae4683079bb8993d7e1a0a95a540e5ae502401ba419 , build time : Sun, 26 Feb 2023 02:46:42 UTC
  
linux-secure-4.19.272-1.ph3.x86_64.rpm | size : 24M , sha256 : 36f05f93be47fc28614e38bb2bcc44ca7b5ed138748d99d9facb550699d68cce , build time : Sun, 26 Feb 2023 04:00:31 UTC
  
linux-secure-devel-4.19.272-1.ph3.x86_64.rpm | size : 13M , sha256 : 71ec62200e3f67f1c859017325b63417a519d3cdbf3508f4bea56891aae5c6a8 , build time : Sun, 26 Feb 2023 03:09:16 UTC
  
linux-secure-docs-4.19.272-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 802e4626f1c789a228bce214da026bdd2b62745963c0fafd4617f4f1dd6a376f , build time : Sun, 26 Feb 2023 03:09:16 UTC
  
linux-secure-hmacgen-4.19.272-1.ph3.x86_64.rpm | size : 36K , sha256 : f268847d53b954a44ce1ea858df67d627cab72473436759913d5301cacc3c3da , build time : Sun, 26 Feb 2023 03:09:16 UTC
  
linux-secure-lkcm-4.19.272-1.ph3.x86_64.rpm | size : 36K , sha256 : 69ac8edec6d917ea69b5ab510b530e79ea0ebe9c7472944649518a52de6b6c39 , build time : Sun, 26 Feb 2023 03:09:16 UTC
  
gnutls-3.6.16-4.ph3.x86_64.rpm | size : 1.5M , sha256 : e2feb8025f85efd32161ec37916a4a514c6fec72b84686776fa05b29d2e46ae5 , build time : Sun, 26 Feb 2023 02:43:37 UTC
  
gnutls-debuginfo-3.6.16-4.ph3.x86_64.rpm | size : 5.8M , sha256 : 1b46dd955ea67501e6f8c6a5224a42e18ce25ea02c88337fc44402bc0e3c6d08 , build time : Sun, 26 Feb 2023 02:43:37 UTC
  
gnutls-devel-3.6.16-4.ph3.x86_64.rpm | size : 1.2M , sha256 : d4757440673433bb6758017d3078005ae08a87aac91ac82915645b9662242421 , build time : Sun, 26 Feb 2023 02:43:37 UTC
  
harfbuzz-7.0.1-1.ph3.x86_64.rpm | size : 1.3M , sha256 : cc78216392b5af0f9fee5dc3f6800cd589096ce380434a1ed43cee66958fece4 , build time : Sun, 26 Feb 2023 02:36:40 UTC
  
harfbuzz-devel-7.0.1-1.ph3.x86_64.rpm | size : 400K , sha256 : f26f3d0b39bb118bd763c5e201db6ba6f84e718e8a2c47ae979362ede5d5000e , build time : Sun, 26 Feb 2023 02:36:40 UTC
  
linux-4.19.272-1.ph3.x86_64.rpm | size : 23M , sha256 : 0ec17cddb157ff349ca37079e1f77a5d5279ed586043b72e33eea92b640b5203 , build time : Sun, 26 Feb 2023 04:02:08 UTC
  
linux-api-headers-4.19.272-1.ph3.noarch.rpm | size : 1.4M , sha256 : 051c79e5da500a805970147289c871a66f5fb1f658b36caec5de62e86f037b00 , build time : Sun, 26 Feb 2023 02:22:51 UTC
  
linux-aws-4.19.272-1.ph3.x86_64.rpm | size : 17M , sha256 : 3748e95bc0ff8bfdcd85358165f0f1caf4f82b41b7323cc5f8b108bee88cc1f7 , build time : Sun, 26 Feb 2023 03:13:03 UTC
  
linux-aws-devel-4.19.272-1.ph3.x86_64.rpm | size : 17M , sha256 : d849495a797809266422795607404137b40e277b6311b67a1a76399703ccaa72 , build time : Sun, 26 Feb 2023 03:13:03 UTC
  
linux-aws-docs-4.19.272-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 14973f066deede48f7e794f0ebc487c00b4c7a0dc0e490c0e7d3b1e7825c3484 , build time : Sun, 26 Feb 2023 03:13:03 UTC
  
linux-aws-drivers-gpu-4.19.272-1.ph3.x86_64.rpm | size : 1.6M , sha256 : 8b562d3eec8db1e6cf1b480e4917081decf572ecaa3539c325575fa8c21b675b , build time : Sun, 26 Feb 2023 03:13:03 UTC
  
linux-aws-hmacgen-4.19.272-1.ph3.x86_64.rpm | size : 28K , sha256 : c210085ea8bf7bd2ff8cae93177c79343130690ed1ccebab7a5504b3726c8fd6 , build time : Sun, 26 Feb 2023 03:13:03 UTC
  
linux-aws-oprofile-4.19.272-1.ph3.x86_64.rpm | size : 44K , sha256 : 71d5e85dac834066d77b9b94541d9257400aab8762d997cde7d0c612cd8980f3 , build time : Sun, 26 Feb 2023 03:13:03 UTC
  
linux-aws-sound-4.19.272-1.ph3.x86_64.rpm | size : 260K , sha256 : eacb32e8aa7f3ce8777c0357c60a175fb12efff428a4fbacb8bbf135ac1c79f2 , build time : Sun, 26 Feb 2023 03:13:03 UTC
  
linux-devel-4.19.272-1.ph3.x86_64.rpm | size : 13M , sha256 : 265595c78d5118663efc9716dee1b2fea4dfc13bd378c3fe5cbf1ef0f189c551 , build time : Sun, 26 Feb 2023 03:16:27 UTC
  
linux-docs-4.19.272-1.ph3.x86_64.rpm | size : 8.3M , sha256 : c659d3006aad3b02e55649b04496aef5fa1a6e241fcf8422a4dd3009d89f557a , build time : Sun, 26 Feb 2023 03:16:27 UTC
  
linux-drivers-gpu-4.19.272-1.ph3.x86_64.rpm | size : 1.6M , sha256 : b506a5a8dfa12f203d0a2fc0c523c54b56d2b73d5a8faff1a1811a72ae4dc90d , build time : Sun, 26 Feb 2023 03:16:27 UTC
  
linux-drivers-intel-sgx-4.19.272-1.ph3.x86_64.rpm | size : 60K , sha256 : 52508741224944aa923c0656976b87be288398edf0f5cbd823a3dee2c256409f , build time : Sun, 26 Feb 2023 03:16:27 UTC
  
linux-drivers-sound-4.19.272-1.ph3.x86_64.rpm | size : 568K , sha256 : da686bb1045e71c24d0ef737f60169ec97ab22c93ab1fd34053a0cb9f226f4df , build time : Sun, 26 Feb 2023 03:16:27 UTC
  
linux-esx-4.19.272-1.ph3.x86_64.rpm | size : 11M , sha256 : 6cfa7d58564004e68352756d3d0679ee990695ea1b68baac1d1b09be6d9885d0 , build time : Sun, 26 Feb 2023 04:01:02 UTC
  
linux-esx-devel-4.19.272-1.ph3.x86_64.rpm | size : 13M , sha256 : ab29fe050da1aa02f6b5aaba207b8e81dbcfede38034a08b182aa3eb9c4d1a71 , build time : Sun, 26 Feb 2023 03:06:28 UTC
  
linux-esx-docs-4.19.272-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 41d7576f99f4d19eb93cd3c766e2cfbfb37154c9419ff20e637d3907af75fef6 , build time : Sun, 26 Feb 2023 03:06:28 UTC
  
linux-esx-hmacgen-4.19.272-1.ph3.x86_64.rpm | size : 48K , sha256 : dd96db8cc73b46149a454f56735a3654c45b93c57b53ef0d45036bb89ff78710 , build time : Sun, 26 Feb 2023 03:06:28 UTC
  
linux-hmacgen-4.19.272-1.ph3.x86_64.rpm | size : 48K , sha256 : 4f6fdd760ab0ba963c7e1463e78b823d06472b1ca868ab465090e1f6dad32422 , build time : Sun, 26 Feb 2023 03:16:27 UTC
  
linux-oprofile-4.19.272-1.ph3.x86_64.rpm | size : 64K , sha256 : 721ef86b104226c527715d9ff9536c396ebde64c8b3857c8e1991387da3932f1 , build time : Sun, 26 Feb 2023 03:16:27 UTC
  
linux-python3-perf-4.19.272-1.ph3.x86_64.rpm | size : 172K , sha256 : 6c5daefa6f38318d7563c8b67e4a6c66150beb6769750e972b71cc8205134cbe , build time : Sun, 26 Feb 2023 03:16:27 UTC
  
linux-rt-4.19.272-1.ph3.x86_64.rpm | size : 21M , sha256 : 25efbb9e29caf1a9103f34fb42679995f61665184bdb73c0bb2615d02a62dee6 , build time : Sun, 26 Feb 2023 04:00:25 UTC
  
linux-rt-devel-4.19.272-1.ph3.x86_64.rpm | size : 13M , sha256 : 6a76e62ec213a6d38b45383a3312ee6b3157f10d8c0ad4e6488b19e41ea67fdb , build time : Sun, 26 Feb 2023 03:15:08 UTC
  
linux-rt-docs-4.19.272-1.ph3.x86_64.rpm | size : 8.2M , sha256 : d478ca20e334054028b16826fe70b4de58b9acdae46d4210762bf1ddadc2f507 , build time : Sun, 26 Feb 2023 03:15:08 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.272-1.ph3.x86_64.rpm | size : 216K , sha256 : 9a010235e9c577559f5e673b522dec6085248fee8fb4cd200ac66e807120a563 , build time : Sun, 26 Feb 2023 03:15:08 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.272-1.ph3.x86_64.rpm | size : 220K , sha256 : b813cbca44c44eea68dccd1923cdb8abdb7825269941a1455d4c471840dd2bec , build time : Sun, 26 Feb 2023 03:15:08 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.272-1.ph3.x86_64.rpm | size : 80K , sha256 : 0b7ff55f5a036c4cb67b10692b6e9e653654efc7944328f7e4508765f7af2012 , build time : Sun, 26 Feb 2023 03:15:08 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.272-1.ph3.x86_64.rpm | size : 88K , sha256 : b0df491fb2e638bf2168b0740944efca9ae782c803c9e4e33b66aedcfe36cbf3 , build time : Sun, 26 Feb 2023 03:15:08 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.272-1.ph3.x86_64.rpm | size : 88K , sha256 : d1054fdb7347ee7a9ad584e2a4bdcb1d66b3065d5f29e0361739283c137cec50 , build time : Sun, 26 Feb 2023 03:15:08 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.272-1.ph3.x86_64.rpm | size : 344K , sha256 : 4a6df64ab0315f123fcff4377d9426bb18e16e08b6d0aa595263a15a1e8e4c65 , build time : Sun, 26 Feb 2023 03:15:08 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.272-1.ph3.x86_64.rpm | size : 368K , sha256 : 74f503a006ab1a0a1530cbfbc0378b51465c1937d4730e7ac495f1abe3d0b329 , build time : Sun, 26 Feb 2023 03:15:08 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.272-1.ph3.x86_64.rpm | size : 376K , sha256 : ce5321081fb5ee970d85a2bad32883f427667daf81537758788a1e1c9ac26f2a , build time : Sun, 26 Feb 2023 03:15:08 UTC
  
linux-secure-4.19.272-1.ph3.x86_64.rpm | size : 24M , sha256 : 36f05f93be47fc28614e38bb2bcc44ca7b5ed138748d99d9facb550699d68cce , build time : Sun, 26 Feb 2023 04:00:31 UTC
  
linux-secure-devel-4.19.272-1.ph3.x86_64.rpm | size : 13M , sha256 : 71ec62200e3f67f1c859017325b63417a519d3cdbf3508f4bea56891aae5c6a8 , build time : Sun, 26 Feb 2023 03:09:16 UTC
  
linux-secure-docs-4.19.272-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 802e4626f1c789a228bce214da026bdd2b62745963c0fafd4617f4f1dd6a376f , build time : Sun, 26 Feb 2023 03:09:16 UTC
  
linux-secure-hmacgen-4.19.272-1.ph3.x86_64.rpm | size : 36K , sha256 : f268847d53b954a44ce1ea858df67d627cab72473436759913d5301cacc3c3da , build time : Sun, 26 Feb 2023 03:09:16 UTC
  
linux-secure-lkcm-4.19.272-1.ph3.x86_64.rpm | size : 36K , sha256 : 69ac8edec6d917ea69b5ab510b530e79ea0ebe9c7472944649518a52de6b6c39 , build time : Sun, 26 Feb 2023 03:09:16 UTC
  
linux-tools-4.19.272-1.ph3.x86_64.rpm | size : 9.8M , sha256 : 26a1868a71518f71d924de9cb955979b1604a7e6be4f925ae8cc9f745492c7d0 , build time : Sun, 26 Feb 2023 03:16:27 UTC
  
telegraf-1.25.2-1.ph3.x86_64.rpm | size : 43M , sha256 : 8089ce56d8c4a7470013244cf703eb7e3c771ceb3acde04e71504041460cb456 , build time : Sun, 26 Feb 2023 03:00:49 UTC
  
linux-esx-4.19.272-1.ph3.x86_64.rpm | size : 11M , sha256 : 6cfa7d58564004e68352756d3d0679ee990695ea1b68baac1d1b09be6d9885d0 , build time : Sun, 26 Feb 2023 04:01:02 UTC
  
linux-esx-devel-4.19.272-1.ph3.x86_64.rpm | size : 13M , sha256 : ab29fe050da1aa02f6b5aaba207b8e81dbcfede38034a08b182aa3eb9c4d1a71 , build time : Sun, 26 Feb 2023 03:06:28 UTC
  
linux-esx-docs-4.19.272-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 41d7576f99f4d19eb93cd3c766e2cfbfb37154c9419ff20e637d3907af75fef6 , build time : Sun, 26 Feb 2023 03:06:28 UTC
  
linux-esx-hmacgen-4.19.272-1.ph3.x86_64.rpm | size : 48K , sha256 : dd96db8cc73b46149a454f56735a3654c45b93c57b53ef0d45036bb89ff78710 , build time : Sun, 26 Feb 2023 03:06:28 UTC
  
linux-rt-4.19.272-1.ph3.x86_64.rpm | size : 21M , sha256 : 25efbb9e29caf1a9103f34fb42679995f61665184bdb73c0bb2615d02a62dee6 , build time : Sun, 26 Feb 2023 04:00:25 UTC
  
linux-rt-devel-4.19.272-1.ph3.x86_64.rpm | size : 13M , sha256 : 6a76e62ec213a6d38b45383a3312ee6b3157f10d8c0ad4e6488b19e41ea67fdb , build time : Sun, 26 Feb 2023 03:15:08 UTC
  
linux-rt-docs-4.19.272-1.ph3.x86_64.rpm | size : 8.2M , sha256 : d478ca20e334054028b16826fe70b4de58b9acdae46d4210762bf1ddadc2f507 , build time : Sun, 26 Feb 2023 03:15:08 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.272-1.ph3.x86_64.rpm | size : 216K , sha256 : 9a010235e9c577559f5e673b522dec6085248fee8fb4cd200ac66e807120a563 , build time : Sun, 26 Feb 2023 03:15:08 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.272-1.ph3.x86_64.rpm | size : 220K , sha256 : b813cbca44c44eea68dccd1923cdb8abdb7825269941a1455d4c471840dd2bec , build time : Sun, 26 Feb 2023 03:15:08 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.272-1.ph3.x86_64.rpm | size : 80K , sha256 : 0b7ff55f5a036c4cb67b10692b6e9e653654efc7944328f7e4508765f7af2012 , build time : Sun, 26 Feb 2023 03:15:08 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.272-1.ph3.x86_64.rpm | size : 88K , sha256 : b0df491fb2e638bf2168b0740944efca9ae782c803c9e4e33b66aedcfe36cbf3 , build time : Sun, 26 Feb 2023 03:15:08 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.272-1.ph3.x86_64.rpm | size : 88K , sha256 : d1054fdb7347ee7a9ad584e2a4bdcb1d66b3065d5f29e0361739283c137cec50 , build time : Sun, 26 Feb 2023 03:15:08 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.272-1.ph3.x86_64.rpm | size : 344K , sha256 : 4a6df64ab0315f123fcff4377d9426bb18e16e08b6d0aa595263a15a1e8e4c65 , build time : Sun, 26 Feb 2023 03:15:08 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.272-1.ph3.x86_64.rpm | size : 368K , sha256 : 74f503a006ab1a0a1530cbfbc0378b51465c1937d4730e7ac495f1abe3d0b329 , build time : Sun, 26 Feb 2023 03:15:08 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.272-1.ph3.x86_64.rpm | size : 376K , sha256 : ce5321081fb5ee970d85a2bad32883f427667daf81537758788a1e1c9ac26f2a , build time : Sun, 26 Feb 2023 03:15:08 UTC
  
linux-aws-4.19.272-1.ph3.x86_64.rpm | size : 17M , sha256 : 3748e95bc0ff8bfdcd85358165f0f1caf4f82b41b7323cc5f8b108bee88cc1f7 , build time : Sun, 26 Feb 2023 03:13:03 UTC
  
linux-aws-devel-4.19.272-1.ph3.x86_64.rpm | size : 17M , sha256 : d849495a797809266422795607404137b40e277b6311b67a1a76399703ccaa72 , build time : Sun, 26 Feb 2023 03:13:03 UTC
  
linux-aws-docs-4.19.272-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 14973f066deede48f7e794f0ebc487c00b4c7a0dc0e490c0e7d3b1e7825c3484 , build time : Sun, 26 Feb 2023 03:13:03 UTC
  
linux-aws-drivers-gpu-4.19.272-1.ph3.x86_64.rpm | size : 1.6M , sha256 : 8b562d3eec8db1e6cf1b480e4917081decf572ecaa3539c325575fa8c21b675b , build time : Sun, 26 Feb 2023 03:13:03 UTC
  
linux-aws-hmacgen-4.19.272-1.ph3.x86_64.rpm | size : 28K , sha256 : c210085ea8bf7bd2ff8cae93177c79343130690ed1ccebab7a5504b3726c8fd6 , build time : Sun, 26 Feb 2023 03:13:03 UTC
  
linux-aws-oprofile-4.19.272-1.ph3.x86_64.rpm | size : 44K , sha256 : 71d5e85dac834066d77b9b94541d9257400aab8762d997cde7d0c612cd8980f3 , build time : Sun, 26 Feb 2023 03:13:03 UTC
  
linux-aws-sound-4.19.272-1.ph3.x86_64.rpm | size : 260K , sha256 : eacb32e8aa7f3ce8777c0357c60a175fb12efff428a4fbacb8bbf135ac1c79f2 , build time : Sun, 26 Feb 2023 03:13:03 UTC
  
python3-3.7.5-25.ph3.x86_64.rpm | size : 1.2M , sha256 : 5ee51f880c6a4c8ab5c9f8b3776a01362b66a7d58c86d10b5e9655549aa87192 , build time : Sun, 26 Feb 2023 02:32:11 UTC
  
python3-curses-3.7.5-25.ph3.x86_64.rpm | size : 60K , sha256 : d541cbf2295a2777290f310e1146440f24525330d0714a2c42b5683cb6a08e9a , build time : Sun, 26 Feb 2023 02:32:11 UTC
  
python3-devel-3.7.5-25.ph3.x86_64.rpm | size : 192K , sha256 : 0ffe06ff0e6ec8f782a5b7bb519165b92f4b966d059d650ffc11f3b1994c0236 , build time : Sun, 26 Feb 2023 02:32:11 UTC
  
python3-libs-3.7.5-25.ph3.x86_64.rpm | size : 8.1M , sha256 : 4f0e9d9a9762c03c90b417c84480868cd030cf8880b331214802bfad4afdbd81 , build time : Sun, 26 Feb 2023 02:32:11 UTC
  
python3-rpm-4.14.3-7.ph3.x86_64.rpm | size : 140K , sha256 : 363f78195ed56bf81ba8e7b1a36ac18201e531f5228afaaeced1f343069b0cb5 , build time : Sun, 26 Feb 2023 02:33:53 UTC
  
python3-setuptools-57.4.0-1.ph3.noarch.rpm | size : 1.5M , sha256 : a949d762d4f36cb160bcc88f78bf76656e76f02d00e65f570ef19bbacee6f08d , build time : Sun, 26 Feb 2023 02:34:23 UTC
  
python3-test-3.7.5-25.ph3.x86_64.rpm | size : 3.7M , sha256 : ce9b6dd2c455dfeb1ca4592e3a717d010b4ee4c387abb71c8323e842eb250d81 , build time : Sun, 26 Feb 2023 02:32:11 UTC
  
python3-tools-3.7.5-25.ph3.x86_64.rpm | size : 16K , sha256 : 0ed1f8395df9c133fe49d2fb815c6804de6a28dd258a03e8eba9af51060f6f3d , build time : Sun, 26 Feb 2023 02:32:11 UTC
  
python3-xml-3.7.5-25.ph3.x86_64.rpm | size : 100K , sha256 : c7412084c6720b793af2aaace8497fdb625415131d90cc0e6528eac1fd9642b4 , build time : Sun, 26 Feb 2023 02:32:11 UTC
  
containerd-1.6.8-2.ph3.x86_64.rpm | size : 28M , sha256 : 46f9987f1c85b6c5036519bbb851b90df16dbc0772960970779b6fb5139e2e03 , build time : Sun, 26 Feb 2023 02:46:50 UTC
  
containerd-doc-1.6.8-2.ph3.x86_64.rpm | size : 20K , sha256 : ab140f7ec9e52d08ffbffbe446c92efce51242089a21c8667c670d13786b0856 , build time : Sun, 26 Feb 2023 02:46:50 UTC
  
containerd-extras-1.6.8-2.ph3.x86_64.rpm | size : 14M , sha256 : 43c33c856b6b635a78b46c7d5ef8a67d4b87e7b41a71f11dd6376be7faa8bc5e , build time : Sun, 26 Feb 2023 02:46:50 UTC
  
openssl-1.0.2zg-1.ph3.x86_64.rpm | size : 2.1M , sha256 : 6afa71870212e3a11049bc772966d7aa5b8443e803f00dff62ab78a178d31b7a , build time : Sun, 26 Feb 2023 02:27:39 UTC
  
openssl-c_rehash-1.0.2zg-1.ph3.x86_64.rpm | size : 16K , sha256 : 79e3221a6fa544d2bc84742a2991878783da3b339b430fb63fd7bf9feaabe943 , build time : Sun, 26 Feb 2023 02:27:39 UTC
  
openssl-devel-1.0.2zg-1.ph3.x86_64.rpm | size : 3.2M , sha256 : d4404af754dc3f543bdf2545b63d7ad3b02debf0cd861792b64087218db9eb2c , build time : Sun, 26 Feb 2023 02:27:39 UTC
  
openssl-perl-1.0.2zg-1.ph3.x86_64.rpm | size : 16K , sha256 : 81a0133ffc102c4a6c8105ea226a8da69fe68abdf3d15c8dfe689a50118e5d06 , build time : Sun, 26 Feb 2023 02:27:39 UTC
  
bindutils-9.16.38-1.ph3.x86_64.rpm | size : 4.8M , sha256 : 78a77ffe2acf63d0a239a12aa90effca34e59c052a9553bb484fac1536bcf7b0 , build time : Sun, 26 Feb 2023 02:38:32 UTC
