



# Important Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-90-0830

Type            : Security

Severity        : ['Important', 'Moderate']

Issue date      : 2026-04-23

Affected Release: 5.0-90

## Details

Updates of ['python3-tornado', 'linux', 'linux-esx', 'openssh', 'xz'] packages of Photon OS have been released.
## Affected Packages

### Important

python3-tornado - ['[CVE-2026-31958](https://nvd.nist.gov/vuln/detail/CVE-2026-31958)']

linux - ['[CVE-2026-23268](https://nvd.nist.gov/vuln/detail/CVE-2026-23268)']

linux-esx - ['[CVE-2026-23268](https://nvd.nist.gov/vuln/detail/CVE-2026-23268)']

openssh - ['[CVE-2026-35385](https://nvd.nist.gov/vuln/detail/CVE-2026-35385)', '[CVE-2026-35414](https://nvd.nist.gov/vuln/detail/CVE-2026-35414)']

### Moderate

xz - ['[CVE-2026-34743](https://nvd.nist.gov/vuln/detail/CVE-2026-34743)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information

python3-tornado-6.2-7.2.ph5.x86_64.rpm | size : 848K , sha256 : ec3b8a41748bb3598ea1d09de8c1d625d63a18d4158d1212cd5de82f11724612 , build time : Thu, 23 Apr 2026 13:55:27 UTC

linux-6.1.169-1.ph5.x86_64.rpm | size : 46M , sha256 : 15daf76b688ab20f70d97d8db776e60fa4174084069a92f21bca8c3358e1c271 , build time : Thu, 23 Apr 2026 13:53:40 UTC

linux-devel-6.1.169-1.ph5.x86_64.rpm | size : 13M , sha256 : 0e7c2fd8db2515dba4632a7020c7051103e774c36d521e0891ce609a2b8a334b , build time : Thu, 23 Apr 2026 13:53:40 UTC

linux-docs-6.1.169-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 94f977cb1e93d212c92fd094777cfe104e2bcfbe67d333a84326f6748281ea03 , build time : Thu, 23 Apr 2026 13:53:40 UTC

linux-drivers-gpu-6.1.169-1.ph5.x86_64.rpm | size : 5.2M , sha256 : 65ea2b08ce30646ebe952575210b015a84bc29c258446c1e7b037cb48bb634d6 , build time : Thu, 23 Apr 2026 13:53:40 UTC

linux-drivers-sound-6.1.169-1.ph5.x86_64.rpm | size : 1016K , sha256 : 106704e773cff4cde13112e30f7947b9a850972a456389cc0ccd11dc6fc1c5bc , build time : Thu, 23 Apr 2026 13:53:40 UTC

linux-esx-6.1.169-1.ph5.x86_64.rpm | size : 17M , sha256 : 4c5459374cc4e692f8b7a38ffbf9a6bc2e3a315852b5a7077c35444f8be62b09 , build time : Thu, 23 Apr 2026 13:53:57 UTC

linux-esx-devel-6.1.169-1.ph5.x86_64.rpm | size : 12M , sha256 : ddaf99497968d05790e967eeb8119da99240b19468616478c8c6162f259926ee , build time : Thu, 23 Apr 2026 13:53:57 UTC

linux-esx-docs-6.1.169-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 93343880039b89d3f724e5a39a10dda5ff6df04d625d3663e3bc598a0fffba2e , build time : Thu, 23 Apr 2026 13:53:57 UTC

linux-python3-perf-6.1.169-1.ph5.x86_64.rpm | size : 220K , sha256 : 10bb3248398673dbcfbadd9916caf10ee74a0aad6d7f5b84529bc27db029192d , build time : Thu, 23 Apr 2026 13:53:40 UTC

linux-rt-6.1.169-1.ph5.x86_64.rpm | size : 33M , sha256 : c8fe6340d12e49e93444d3ed47b07f04a10711dc63ebfaef9b3ca14b9c8d3f20 , build time : Thu, 23 Apr 2026 13:53:57 UTC

linux-rt-devel-6.1.169-1.ph5.x86_64.rpm | size : 12M , sha256 : 65d5a5c1811a9fde3218f22c896ca3ea346b677018de9a2172604b05ea25cc5c , build time : Thu, 23 Apr 2026 13:53:57 UTC

linux-rt-docs-6.1.169-1.ph5.x86_64.rpm | size : 9.3M , sha256 : d29b6a5e99f2c86b7e55deec540d882ad0c9ada41043f8c3c87baa8dd0fc1824 , build time : Thu, 23 Apr 2026 13:53:57 UTC

linux-rt-stalld-ebpf-plugin-6.1.169-1.ph5.x86_64.rpm | size : 84K , sha256 : 03d2cc76ca603e1d1b5de3d48937d60f2bc1b5fc6d9cb208a19d4ec4d5edc32f , build time : Thu, 23 Apr 2026 13:53:57 UTC

linux-tools-6.1.169-1.ph5.x86_64.rpm | size : 2.1M , sha256 : 186bab28662e13bbdc0e0d971ad59701f46d96447a2b6d37422fd621707a8a16 , build time : Thu, 23 Apr 2026 13:53:40 UTC

linux-esx-6.1.169-1.ph5.x86_64.rpm | size : 17M , sha256 : 4c5459374cc4e692f8b7a38ffbf9a6bc2e3a315852b5a7077c35444f8be62b09 , build time : Thu, 23 Apr 2026 13:53:57 UTC

linux-esx-devel-6.1.169-1.ph5.x86_64.rpm | size : 12M , sha256 : ddaf99497968d05790e967eeb8119da99240b19468616478c8c6162f259926ee , build time : Thu, 23 Apr 2026 13:53:57 UTC

linux-esx-docs-6.1.169-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 93343880039b89d3f724e5a39a10dda5ff6df04d625d3663e3bc598a0fffba2e , build time : Thu, 23 Apr 2026 13:53:57 UTC

openssh-9.3p2-21.ph5.x86_64.rpm | size : 16K , sha256 : 28196a6933c8e3012211543d68c67ac6a6ecf9427fd523e426b4b1e571189dce , build time : Thu, 23 Apr 2026 13:53:02 UTC

openssh-clients-9.3p2-21.ph5.x86_64.rpm | size : 932K , sha256 : e276a8fa6169aeca8a44358f2ca0e974c03db4dae2ee1977f5606f87642d5c63 , build time : Thu, 23 Apr 2026 13:53:02 UTC

openssh-server-9.3p2-21.ph5.x86_64.rpm | size : 500K , sha256 : 6727432a3a3b6e2fde056efa4d3a23916ac7d2baeb9fbe7c7ebc1b6e5feba043 , build time : Thu, 23 Apr 2026 13:53:02 UTC

openssh-socket-9.3p2-21.ph5.x86_64.rpm | size : 16K , sha256 : bb4bbcbaae22fd5cff385a47502cf87daa8f2a021dc138ba5dc346761cbab50e , build time : Thu, 23 Apr 2026 13:53:02 UTC

xz-5.4.0-6.ph5.x86_64.rpm | size : 92K , sha256 : 4b29c88a93022ebf2b9c6a5dcd3296ebdfda3da4b502429fa5fcf20bdb833a4b , build time : Thu, 23 Apr 2026 13:51:43 UTC

xz-devel-5.4.0-6.ph5.x86_64.rpm | size : 108K , sha256 : c9d5922132017f2662c0adee574465bab8e02eecf1921a37622b5c649ec76d2e , build time : Thu, 23 Apr 2026 13:51:43 UTC

xz-lang-5.4.0-6.ph5.x86_64.rpm | size : 112K , sha256 : e4b26a48fbe187cc15b7e65a02019a1d30cb0a200426756ae957f5aaadb74223 , build time : Thu, 23 Apr 2026 13:51:43 UTC

xz-libs-5.4.0-6.ph5.x86_64.rpm | size : 104K , sha256 : 0aebba170c777cc30ec611f842c630bbf3f0f217c163366ce4d3dd4cd57cf038 , build time : Thu, 23 Apr 2026 13:51:43 UTC
