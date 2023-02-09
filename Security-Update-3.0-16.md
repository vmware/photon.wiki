



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2019-3.0-0016
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2019-05-30
  
Affected Release: 3.0

## Details
  
Updates of ['python2', 'python3', 'polkit', 'wget', 'tar', 'u-boot', 'libvirt', 'dhcp'] packages of Photon OS have been 
released.
## Affected Packages

### Critical
  
wget - ['[CVE-2019-5953](https://nvd.nist.gov/vuln/detail/CVE-2019-5953)']
  
u-boot - ['[CVE-2019-11059](https://nvd.nist.gov/vuln/detail/CVE-2019-11059)']

### Important
  
wget - ['[CVE-2018-20483](https://nvd.nist.gov/vuln/detail/CVE-2018-20483)']
  
dhcp - ['[CVE-2018-5733](https://nvd.nist.gov/vuln/detail/CVE-2018-5733)', 
'[CVE-2017-3144](https://nvd.nist.gov/vuln/detail/CVE-2017-3144)']

### Moderate
  
python2 - ['[CVE-2019-9947](https://nvd.nist.gov/vuln/detail/CVE-2019-9947)', 
'[CVE-2019-9740](https://nvd.nist.gov/vuln/detail/CVE-2019-9740)']
  
python3 - ['[CVE-2019-9947](https://nvd.nist.gov/vuln/detail/CVE-2019-9947)', 
'[CVE-2019-9740](https://nvd.nist.gov/vuln/detail/CVE-2019-9740)']
  
polkit - ['[CVE-2019-6133](https://nvd.nist.gov/vuln/detail/CVE-2019-6133)']
  
tar - ['[CVE-2018-20482](https://nvd.nist.gov/vuln/detail/CVE-2018-20482)']
  
libvirt - ['[CVE-2019-3840](https://nvd.nist.gov/vuln/detail/CVE-2019-3840)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
python2-2.7.15-6.ph3.x86_64.rpm | size : 764K , sha256 : 
c93c39ef111e491df4dc2a73641915645f53e0ad1f56a1d33781f4f1a7bf485a , build time : Wed, 29 May 2019 20:00:35 UTC
  
python2-debuginfo-2.7.15-6.ph3.x86_64.rpm | size : 6.0M , sha256 : 
bb188cefee9b17c35ee945efcd2c361e1d8e57f58e4b43b655aa6ca314bc4d9f , build time : Wed, 29 May 2019 20:00:35 UTC
  
python2-devel-2.7.15-6.ph3.x86_64.rpm | size : 1.1M , sha256 : 
64c582036e84e380680e9e8558711ec260654d7ce2792e88c8ef82ca80c7d9a0 , build time : Wed, 29 May 2019 20:00:35 UTC
  
python2-libs-2.7.15-6.ph3.x86_64.rpm | size : 5.7M , sha256 : 
565ed4813ec3a0ecca11e52277e1bdd45507e0944adcbbf3e913dafca4f98040 , build time : Wed, 29 May 2019 20:00:35 UTC
  
python2-test-2.7.15-6.ph3.x86_64.rpm | size : 2.6M , sha256 : 
2a6cf6b9447d58b2306e3baa38f1655b6befd5f00cfb85b5d71a3798e9278df5 , build time : Wed, 29 May 2019 20:00:35 UTC
  
python2-tools-2.7.15-6.ph3.x86_64.rpm | size : 12K , sha256 : 
447751081377f7a109dcb0a0f166ec45ee7bf965cfe1ddaa47ad9927434f5f28 , build time : Wed, 29 May 2019 20:00:35 UTC
  
python2-2.7.15-6.ph3.x86_64.rpm | size : 764K , sha256 : 
c93c39ef111e491df4dc2a73641915645f53e0ad1f56a1d33781f4f1a7bf485a , build time : Wed, 29 May 2019 20:00:35 UTC
  
python2-debuginfo-2.7.15-6.ph3.x86_64.rpm | size : 6.0M , sha256 : 
bb188cefee9b17c35ee945efcd2c361e1d8e57f58e4b43b655aa6ca314bc4d9f , build time : Wed, 29 May 2019 20:00:35 UTC
  
python2-devel-2.7.15-6.ph3.x86_64.rpm | size : 1.1M , sha256 : 
64c582036e84e380680e9e8558711ec260654d7ce2792e88c8ef82ca80c7d9a0 , build time : Wed, 29 May 2019 20:00:35 UTC
  
python2-libs-2.7.15-6.ph3.x86_64.rpm | size : 5.7M , sha256 : 
565ed4813ec3a0ecca11e52277e1bdd45507e0944adcbbf3e913dafca4f98040 , build time : Wed, 29 May 2019 20:00:35 UTC
  
python2-test-2.7.15-6.ph3.x86_64.rpm | size : 2.6M , sha256 : 
2a6cf6b9447d58b2306e3baa38f1655b6befd5f00cfb85b5d71a3798e9278df5 , build time : Wed, 29 May 2019 20:00:35 UTC
  
python2-tools-2.7.15-6.ph3.x86_64.rpm | size : 12K , sha256 : 
447751081377f7a109dcb0a0f166ec45ee7bf965cfe1ddaa47ad9927434f5f28 , build time : Wed, 29 May 2019 20:00:35 UTC
  
python3-3.7.0-6.ph3.x86_64.rpm | size : 1.1M , sha256 : 4e1fff748df170f6e874340420a882c5847c07219a4cb3a84aac12f27458bae3
 , build time : Wed, 29 May 2019 20:03:47 UTC
  
python3-curses-3.7.0-6.ph3.x86_64.rpm | size : 52K , sha256 : 
a886ed3f121f5b122b1d6f3059bc9b4515c3fcf351d383e874154c231eaef8ca , build time : Wed, 29 May 2019 20:03:47 UTC
  
python3-debuginfo-3.7.0-6.ph3.x86_64.rpm | size : 8.7M , sha256 : 
2ed46e325a85e94a130a0d01fdfb09a352f654b660f450e78b19dc95b8664c0b , build time : Wed, 29 May 2019 20:03:47 UTC
  
python3-devel-3.7.0-6.ph3.x86_64.rpm | size : 180K , sha256 : 
28002c0d191f63ac3fc3f721365212a453887f9540f706e7ebfde65e73463824 , build time : Wed, 29 May 2019 20:03:47 UTC
  
python3-libs-3.7.0-6.ph3.x86_64.rpm | size : 7.5M , sha256 : 
6241ea5b78b63cb52f2a64fbcda0c5466fa66025b2493dca426b6673f1d06b63 , build time : Wed, 29 May 2019 20:03:47 UTC
  
python3-pip-3.7.0-6.ph3.noarch.rpm | size : 1.2M , sha256 : 
a415304d44e13ca18bf9d29639c0219f1a687454edc455392fde9013b70451d7 , build time : Wed, 29 May 2019 20:03:47 UTC
  
python3-setuptools-3.7.0-6.ph3.noarch.rpm | size : 552K , sha256 : 
875ad436537530b7f5cf0452fe323e3f8657591e64cd279c2ae0e80b93e841c3 , build time : Wed, 29 May 2019 20:03:47 UTC
  
python3-test-3.7.0-6.ph3.x86_64.rpm | size : 3.6M , sha256 : 
35dc1a69eee5391efe4bf79a1fe823f36992b3d2e939aacec30e6b40ca8de00c , build time : Wed, 29 May 2019 20:03:47 UTC
  
python3-tools-3.7.0-6.ph3.x86_64.rpm | size : 172K , sha256 : 
f8adce1be51a4fb664342d1a0f62a1af20c333d755813392643dd5d6f359ad99 , build time : Wed, 29 May 2019 20:03:47 UTC
  
python3-xml-3.7.0-6.ph3.x86_64.rpm | size : 96K , sha256 : 
5bd0e58c13bf9836c87d5f01a18a56ac5b68bc5bc40906fde73628fc33bd8a8d , build time : Wed, 29 May 2019 20:03:47 UTC
  
python3-3.7.0-6.ph3.x86_64.rpm | size : 1.1M , sha256 : 4e1fff748df170f6e874340420a882c5847c07219a4cb3a84aac12f27458bae3
 , build time : Wed, 29 May 2019 20:03:47 UTC
  
python3-curses-3.7.0-6.ph3.x86_64.rpm | size : 52K , sha256 : 
a886ed3f121f5b122b1d6f3059bc9b4515c3fcf351d383e874154c231eaef8ca , build time : Wed, 29 May 2019 20:03:47 UTC
  
python3-debuginfo-3.7.0-6.ph3.x86_64.rpm | size : 8.7M , sha256 : 
2ed46e325a85e94a130a0d01fdfb09a352f654b660f450e78b19dc95b8664c0b , build time : Wed, 29 May 2019 20:03:47 UTC
  
python3-devel-3.7.0-6.ph3.x86_64.rpm | size : 180K , sha256 : 
28002c0d191f63ac3fc3f721365212a453887f9540f706e7ebfde65e73463824 , build time : Wed, 29 May 2019 20:03:47 UTC
  
python3-libs-3.7.0-6.ph3.x86_64.rpm | size : 7.5M , sha256 : 
6241ea5b78b63cb52f2a64fbcda0c5466fa66025b2493dca426b6673f1d06b63 , build time : Wed, 29 May 2019 20:03:47 UTC
  
python3-pip-3.7.0-6.ph3.noarch.rpm | size : 1.2M , sha256 : 
a415304d44e13ca18bf9d29639c0219f1a687454edc455392fde9013b70451d7 , build time : Wed, 29 May 2019 20:03:47 UTC
  
python3-setuptools-3.7.0-6.ph3.noarch.rpm | size : 552K , sha256 : 
875ad436537530b7f5cf0452fe323e3f8657591e64cd279c2ae0e80b93e841c3 , build time : Wed, 29 May 2019 20:03:47 UTC
  
python3-test-3.7.0-6.ph3.x86_64.rpm | size : 3.6M , sha256 : 
35dc1a69eee5391efe4bf79a1fe823f36992b3d2e939aacec30e6b40ca8de00c , build time : Wed, 29 May 2019 20:03:47 UTC
  
python3-tools-3.7.0-6.ph3.x86_64.rpm | size : 172K , sha256 : 
f8adce1be51a4fb664342d1a0f62a1af20c333d755813392643dd5d6f359ad99 , build time : Wed, 29 May 2019 20:03:47 UTC
  
python3-xml-3.7.0-6.ph3.x86_64.rpm | size : 96K , sha256 : 
5bd0e58c13bf9836c87d5f01a18a56ac5b68bc5bc40906fde73628fc33bd8a8d , build time : Wed, 29 May 2019 20:03:47 UTC
  
polkit-0.113-5.ph3.x86_64.rpm | size : 148K , sha256 : 647a356ce2ec4128225c3af1c092c86424d7abc52b07c239ecd65246cc0ddf02 
, build time : Wed, 29 May 2019 20:05:16 UTC
  
polkit-debuginfo-0.113-5.ph3.x86_64.rpm | size : 516K , sha256 : 
165ebc98989cb4245509b965045a43b3767b5ca29dedbd5743dd381e01b3d632 , build time : Wed, 29 May 2019 20:05:16 UTC
  
polkit-devel-0.113-5.ph3.x86_64.rpm | size : 92K , sha256 : 
7b42cbb462f7f02689b91fc09f3328732ddf049419f399bd49dc81d368f5990f , build time : Wed, 29 May 2019 20:05:16 UTC
  
wget-1.20.3-1.ph3.x86_64.rpm | size : 1.1M , sha256 : 783d35142e1c83a7eec820fe1585c7881c5c41bc463662409ff1c8490bf49d31 ,
 build time : Wed, 29 May 2019 20:01:36 UTC
  
wget-debuginfo-1.20.3-1.ph3.x86_64.rpm | size : 1.2M , sha256 : 
2cee820bc0b98d0bd7f036244ab9e64fcdbc2443e6b8a2f107c502d3c708e4f1 , build time : Wed, 29 May 2019 20:01:36 UTC
  
wget-1.20.3-1.ph3.x86_64.rpm | size : 1.1M , sha256 : 783d35142e1c83a7eec820fe1585c7881c5c41bc463662409ff1c8490bf49d31 ,
 build time : Wed, 29 May 2019 20:01:36 UTC
  
wget-debuginfo-1.20.3-1.ph3.x86_64.rpm | size : 1.2M , sha256 : 
2cee820bc0b98d0bd7f036244ab9e64fcdbc2443e6b8a2f107c502d3c708e4f1 , build time : Wed, 29 May 2019 20:01:36 UTC
  
wget-1.20.3-1.ph3.x86_64.rpm | size : 1.1M , sha256 : 783d35142e1c83a7eec820fe1585c7881c5c41bc463662409ff1c8490bf49d31 ,
 build time : Wed, 29 May 2019 20:01:36 UTC
  
wget-debuginfo-1.20.3-1.ph3.x86_64.rpm | size : 1.2M , sha256 : 
2cee820bc0b98d0bd7f036244ab9e64fcdbc2443e6b8a2f107c502d3c708e4f1 , build time : Wed, 29 May 2019 20:01:36 UTC
  
wget-1.20.3-1.ph3.x86_64.rpm | size : 1.1M , sha256 : 783d35142e1c83a7eec820fe1585c7881c5c41bc463662409ff1c8490bf49d31 ,
 build time : Wed, 29 May 2019 20:01:36 UTC
  
wget-debuginfo-1.20.3-1.ph3.x86_64.rpm | size : 1.2M , sha256 : 
2cee820bc0b98d0bd7f036244ab9e64fcdbc2443e6b8a2f107c502d3c708e4f1 , build time : Wed, 29 May 2019 20:01:36 UTC
  
tar-1.30-3.ph3.x86_64.rpm | size : 1.4M , sha256 : 4e0f1936a31c186509c03cc87e5c8bb1d98924c2319a8da6164f187d514601ad , 
build time : Wed, 29 May 2019 19:59:51 UTC
  
tar-debuginfo-1.30-3.ph3.x86_64.rpm | size : 1.1M , sha256 : 
a2b73c57dd1e75455fa3717084ff710612320f568776620331d4770b628c4404 , build time : Wed, 29 May 2019 19:59:51 UTC
  
libvirt-4.7.0-3.ph3.x86_64.rpm | size : 4.8M , sha256 : 20d34d7a7fce0e5e9a1bff022670c251019971a51e7ae602ee80e0675895be7f
 , build time : Wed, 29 May 2019 20:10:52 UTC
  
libvirt-debuginfo-4.7.0-3.ph3.x86_64.rpm | size : 18M , sha256 : 
bb437966068908d2a734c057f85ca01e21d4c7d93c3cb09f3b7af3c3541f6a52 , build time : Wed, 29 May 2019 20:10:52 UTC
  
libvirt-devel-4.7.0-3.ph3.x86_64.rpm | size : 216K , sha256 : 
001206c34ac42b8304fa51c07082cef5d03064d92db32d2b0a4655c4e95c06e9 , build time : Wed, 29 May 2019 20:10:52 UTC
  
libvirt-docs-4.7.0-3.ph3.x86_64.rpm | size : 6.8M , sha256 : 
acc0e34eb1b73dfdaae5e2e8d87076cb036483886eef3093bad8c408cf3e23a1 , build time : Wed, 29 May 2019 20:10:52 UTC
  
dhcp-client-4.3.5-5.ph3.x86_64.rpm | size : 860K , sha256 : 
5b1398f0b3624d3c2aeb15d60218ab4f8e7bea4c7e58662e38793afbe430c6f3 , build time : Wed, 29 May 2019 20:06:26 UTC
  
dhcp-debuginfo-4.3.5-5.ph3.x86_64.rpm | size : 292K , sha256 : 
8490a09f4fa6699daea92f65c5b2b3cccd31dd9362aad7dc62103ccea639da59 , build time : Wed, 29 May 2019 20:06:26 UTC
  
dhcp-devel-4.3.5-5.ph3.x86_64.rpm | size : 24K , sha256 : 
034933170fbe8625ca3803aa2d61ee39f2cde0da6fd130bfe95e151e633e9b31 , build time : Wed, 29 May 2019 20:06:26 UTC
  
dhcp-libs-4.3.5-5.ph3.x86_64.rpm | size : 68K , sha256 : 
2825023d7d2191310579a357ac95734d242992a645e7b3fc5a8a755e1602b8df , build time : Wed, 29 May 2019 20:06:26 UTC
  
dhcp-server-4.3.5-5.ph3.x86_64.rpm | size : 2.6M , sha256 : 
cf226706d956414c78baefb0ca8ecfbadd2311c51a5e3392f62c1fd9857ef4b7 , build time : Wed, 29 May 2019 20:06:26 UTC
  
dhcp-client-4.3.5-5.ph3.x86_64.rpm | size : 860K , sha256 : 
5b1398f0b3624d3c2aeb15d60218ab4f8e7bea4c7e58662e38793afbe430c6f3 , build time : Wed, 29 May 2019 20:06:26 UTC
  
dhcp-debuginfo-4.3.5-5.ph3.x86_64.rpm | size : 292K , sha256 : 
8490a09f4fa6699daea92f65c5b2b3cccd31dd9362aad7dc62103ccea639da59 , build time : Wed, 29 May 2019 20:06:26 UTC
  
dhcp-devel-4.3.5-5.ph3.x86_64.rpm | size : 24K , sha256 : 
034933170fbe8625ca3803aa2d61ee39f2cde0da6fd130bfe95e151e633e9b31 , build time : Wed, 29 May 2019 20:06:26 UTC
  
dhcp-libs-4.3.5-5.ph3.x86_64.rpm | size : 68K , sha256 : 
2825023d7d2191310579a357ac95734d242992a645e7b3fc5a8a755e1602b8df , build time : Wed, 29 May 2019 20:06:26 UTC
  
dhcp-server-4.3.5-5.ph3.x86_64.rpm | size : 2.6M , sha256 : 
cf226706d956414c78baefb0ca8ecfbadd2311c51a5e3392f62c1fd9857ef4b7 , build time : Wed, 29 May 2019 20:06:26 UTC
