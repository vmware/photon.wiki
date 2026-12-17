



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-92-0862

Type            : Security

Severity        : ['Critical', 'Important', 'Moderate', 'Low']

Issue date      : 2026-06-03

Affected Release: 5.0-92

## Details

Updates of ['linux', 'unbound', 'wireshark', 'python3', 'linux-esx', 'python3-pip'] packages of Photon OS have been released.
## Affected Packages

### Critical

linux - ['[CVE-2026-46119](https://nvd.nist.gov/vuln/detail/CVE-2026-46119)']

unbound - ['[CVE-2026-42960](https://nvd.nist.gov/vuln/detail/CVE-2026-42960)', '[CVE-2026-33278](https://nvd.nist.gov/vuln/detail/CVE-2026-33278)']

linux-esx - ['[CVE-2026-43117](https://nvd.nist.gov/vuln/detail/CVE-2026-43117)', '[CVE-2026-31705](https://nvd.nist.gov/vuln/detail/CVE-2026-31705)', '[CVE-2026-43114](https://nvd.nist.gov/vuln/detail/CVE-2026-43114)', '[CVE-2026-43071](https://nvd.nist.gov/vuln/detail/CVE-2026-43071)']

### Important

linux - ['[CVE-2026-46133](https://nvd.nist.gov/vuln/detail/CVE-2026-46133)', '[CVE-2026-46024](https://nvd.nist.gov/vuln/detail/CVE-2026-46024)', '[CVE-2026-46123](https://nvd.nist.gov/vuln/detail/CVE-2026-46123)', '[CVE-2026-46113](https://nvd.nist.gov/vuln/detail/CVE-2026-46113)']

wireshark - ['[CVE-2026-6868](https://nvd.nist.gov/vuln/detail/CVE-2026-6868)', '[CVE-2026-6519](https://nvd.nist.gov/vuln/detail/CVE-2026-6519)', '[CVE-2026-5657](https://nvd.nist.gov/vuln/detail/CVE-2026-5657)', '[CVE-2026-5654](https://nvd.nist.gov/vuln/detail/CVE-2026-5654)', '[CVE-2026-7375](https://nvd.nist.gov/vuln/detail/CVE-2026-7375)']

python3 - ['[CVE-2026-3087](https://nvd.nist.gov/vuln/detail/CVE-2026-3087)']

linux-esx - ['[CVE-2026-43111](https://nvd.nist.gov/vuln/detail/CVE-2026-43111)', '[CVE-2026-43099](https://nvd.nist.gov/vuln/detail/CVE-2026-43099)', '[CVE-2026-31698](https://nvd.nist.gov/vuln/detail/CVE-2026-31698)', '[CVE-2026-43113](https://nvd.nist.gov/vuln/detail/CVE-2026-43113)', '[CVE-2026-31696](https://nvd.nist.gov/vuln/detail/CVE-2026-31696)', '[CVE-2026-43075](https://nvd.nist.gov/vuln/detail/CVE-2026-43075)', '[CVE-2026-31694](https://nvd.nist.gov/vuln/detail/CVE-2026-31694)', '[CVE-2026-43110](https://nvd.nist.gov/vuln/detail/CVE-2026-43110)', '[CVE-2026-31697](https://nvd.nist.gov/vuln/detail/CVE-2026-31697)', '[CVE-2026-43093](https://nvd.nist.gov/vuln/detail/CVE-2026-43093)', '[CVE-2026-43076](https://nvd.nist.gov/vuln/detail/CVE-2026-43076)', '[CVE-2026-43052](https://nvd.nist.gov/vuln/detail/CVE-2026-43052)', '[CVE-2026-43112](https://nvd.nist.gov/vuln/detail/CVE-2026-43112)', '[CVE-2026-31716](https://nvd.nist.gov/vuln/detail/CVE-2026-31716)', '[CVE-2026-31708](https://nvd.nist.gov/vuln/detail/CVE-2026-31708)', '[CVE-2026-31699](https://nvd.nist.gov/vuln/detail/CVE-2026-31699)', '[CVE-2026-31711](https://nvd.nist.gov/vuln/detail/CVE-2026-31711)', '[CVE-2026-31702](https://nvd.nist.gov/vuln/detail/CVE-2026-31702)']

### Moderate

wireshark - ['[CVE-2026-6867](https://nvd.nist.gov/vuln/detail/CVE-2026-6867)', '[CVE-2026-6870](https://nvd.nist.gov/vuln/detail/CVE-2026-6870)', '[CVE-2026-5401](https://nvd.nist.gov/vuln/detail/CVE-2026-5401)', '[CVE-2026-6526](https://nvd.nist.gov/vuln/detail/CVE-2026-6526)', '[CVE-2026-6523](https://nvd.nist.gov/vuln/detail/CVE-2026-6523)', '[CVE-2026-6530](https://nvd.nist.gov/vuln/detail/CVE-2026-6530)', '[CVE-2026-6533](https://nvd.nist.gov/vuln/detail/CVE-2026-6533)', '[CVE-2026-6521](https://nvd.nist.gov/vuln/detail/CVE-2026-6521)', '[CVE-2026-6522](https://nvd.nist.gov/vuln/detail/CVE-2026-6522)', '[CVE-2026-6524](https://nvd.nist.gov/vuln/detail/CVE-2026-6524)']

python3 - ['[CVE-2026-6019](https://nvd.nist.gov/vuln/detail/CVE-2026-6019)', '[CVE-2026-6357](https://nvd.nist.gov/vuln/detail/CVE-2026-6357)']

linux-esx - ['[CVE-2026-43080](https://nvd.nist.gov/vuln/detail/CVE-2026-43080)']

python3-pip - ['[CVE-2026-6357](https://nvd.nist.gov/vuln/detail/CVE-2026-6357)']

### Low

python3-pip - ['[CVE-2026-3219](https://nvd.nist.gov/vuln/detail/CVE-2026-3219)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information

linux-6.1.175-1.ph5.x86_64.rpm | size : 46M , sha256 : 7ae2334cc61134706cb3611617561ce40c94f0127584d3bbb4a29203b2694012 , build time : Wed, 03 Jun 2026 08:33:00 UTC

linux-devel-6.1.175-1.ph5.x86_64.rpm | size : 13M , sha256 : ff00c6b1f5f06e7d326826a7d51184de3f7a70588d1b4807014f2a097338cfb6 , build time : Wed, 03 Jun 2026 08:33:00 UTC

linux-docs-6.1.175-1.ph5.x86_64.rpm | size : 9.3M , sha256 : cc3e1d73400819223b28ec80a4ba72c713267a6cedba461271f71ef2cd5dc8dd , build time : Wed, 03 Jun 2026 08:33:00 UTC

linux-drivers-gpu-6.1.175-1.ph5.x86_64.rpm | size : 5.2M , sha256 : 15f418cd979c048c9d7062ddf9be8c17756ceddf3e8694861c91d82eea4838d4 , build time : Wed, 03 Jun 2026 08:33:00 UTC

linux-drivers-intel-i40e-2.22.18-10.0601175001.ph5.x86_64.rpm | size : 264K , sha256 : 99739d7fd63c93377a59e99d31838735f69e7df329b4f90bf692cba2ce38ba99 , build time : Wed, 03 Jun 2026 09:34:52 UTC

linux-drivers-intel-i40e-docs-2.22.18-10.0601175001.ph5.x86_64.rpm | size : 12K , sha256 : bf01b6ae4c6e65c4ef0b2aa99ae79725a389427ade77aaf1c72fcbab0d6906e7 , build time : Wed, 03 Jun 2026 09:34:52 UTC

linux-drivers-intel-iavf-4.9.5-9.0601175001.ph5.x86_64.rpm | size : 108K , sha256 : 2015eb814baa276e360093d0a546f380fdf1c47a9a5708939f5b889957fba7f0 , build time : Wed, 03 Jun 2026 09:35:19 UTC

linux-drivers-intel-iavf-docs-4.9.5-9.0601175001.ph5.x86_64.rpm | size : 12K , sha256 : 9673c66e9f4a78c1fc990f086280fec4f649e84c974cdbce0440fd992908861e , build time : Wed, 03 Jun 2026 09:35:19 UTC

linux-drivers-intel-ice-1.13.7-9.0601175001.ph5.x86_64.rpm | size : 528K , sha256 : 53a59273ae8337dbaa8771f6a2778b08fb4e6aab05afa56d6053d6e10a5d7b08 , build time : Wed, 03 Jun 2026 09:35:31 UTC

linux-drivers-intel-ice-docs-1.13.7-9.0601175001.ph5.x86_64.rpm | size : 12K , sha256 : 95d3bc69bc2e0dda54c7caca5553de316ba965a1de2b9f3cfeee8f3696050489 , build time : Wed, 03 Jun 2026 09:35:31 UTC

linux-drivers-sound-6.1.175-1.ph5.x86_64.rpm | size : 1016K , sha256 : bb1e42807f004c5365c99867fe962d20a0210fdf6f0b633c11644c53e7312f5c , build time : Wed, 03 Jun 2026 08:33:00 UTC

linux-esx-6.1.175-1.ph5.x86_64.rpm | size : 17M , sha256 : 8a098f01ccf39e7a361dfd4ca333cb7d87366eb9cf25accd282d27f6ef2a3fbd , build time : Wed, 03 Jun 2026 08:32:53 UTC

linux-esx-devel-6.1.175-1.ph5.x86_64.rpm | size : 12M , sha256 : 93962d6a6399e6369d8da983932e200e74d8b3c94bd77bc58c24ec6c0e1e5061 , build time : Wed, 03 Jun 2026 08:32:53 UTC

linux-esx-docs-6.1.175-1.ph5.x86_64.rpm | size : 9.3M , sha256 : f2fc5e18b91cbacf084033ba0758d6bcd33b153d14ec2375a8c4748177b70a5f , build time : Wed, 03 Jun 2026 08:32:53 UTC

linux-esx-drivers-intel-i40e-2.22.18-10.0601175001.ph5.x86_64.rpm | size : 232K , sha256 : 2f6b81127dc457e6583c750ca56542f52a5012398c9c434962399f0b3b6d509b , build time : Wed, 03 Jun 2026 09:09:02 UTC

linux-esx-drivers-intel-i40e-docs-2.22.18-10.0601175001.ph5.x86_64.rpm | size : 12K , sha256 : 5947e08d9438227d6f44312cfc12a8039fa07cdb630cbf04faa623f443282601 , build time : Wed, 03 Jun 2026 09:09:02 UTC

linux-esx-drivers-intel-iavf-4.9.5-9.0601175001.ph5.x86_64.rpm | size : 96K , sha256 : 5d115d3972edffd04c8046a9bd382935a2e49077d0cecf31931aa787c2667c76 , build time : Wed, 03 Jun 2026 09:08:56 UTC

linux-esx-drivers-intel-iavf-docs-4.9.5-9.0601175001.ph5.x86_64.rpm | size : 12K , sha256 : b29a0d26a57c2ddae07df9547d71ccf6092bcbbc19a5b65e39ec299580fad1d0 , build time : Wed, 03 Jun 2026 09:08:56 UTC

linux-esx-drivers-intel-ice-1.13.7-9.0601175001.ph5.x86_64.rpm | size : 456K , sha256 : cb4ef9cb29016e9a6fffd843c0c9305637e4f3a51e869e05a00d706a232f3d98 , build time : Wed, 03 Jun 2026 09:09:08 UTC

linux-esx-drivers-intel-ice-docs-1.13.7-9.0601175001.ph5.x86_64.rpm | size : 12K , sha256 : 5df66a9bcb20c1b41359e52c717036843724b79b7eb77ce8ad03aac5257a6c7f , build time : Wed, 03 Jun 2026 09:09:08 UTC

linux-python3-perf-6.1.175-1.ph5.x86_64.rpm | size : 164K , sha256 : 89bab7310d4e09b88c2079cfaec08ae03bca6021f0e4580a4ccd6a3b2beacc31 , build time : Wed, 03 Jun 2026 10:44:03 UTC

linux-tools-6.1.175-1.ph5.x86_64.rpm | size : 2.1M , sha256 : b06a32709e24d76e36a487dad57fdc1bc1999d3aa4bbb3bbaf4561d85b6079a1 , build time : Wed, 03 Jun 2026 10:44:03 UTC

linux-python3-perf-6.1.175-0.1.ph5.x86_64.rpm | size : 164K , sha256 : 5665e52c0654bb5dc849c8f6dc546d35ce973804e332306a367260c44d785c86 , build time : Wed, 03 Jun 2026 08:32:23 UTC

linux-rt-6.1.175-1.ph5.x86_64.rpm | size : 33M , sha256 : 7b93fd65fd8278da1ba214e9ed06665c04c501dfdae706254f753324e2c0e544 , build time : Wed, 03 Jun 2026 08:32:44 UTC

linux-rt-devel-6.1.175-1.ph5.x86_64.rpm | size : 12M , sha256 : d726b071150adea4e31b9adcda224af57c8fa1afbfcf636da52d51b156240941 , build time : Wed, 03 Jun 2026 08:32:44 UTC

linux-rt-docs-6.1.175-1.ph5.x86_64.rpm | size : 9.3M , sha256 : e7a61576ae71546c8a187cccc371c3e4e12282e77c9dce7cb9a380cc15af829e , build time : Wed, 03 Jun 2026 08:32:44 UTC

linux-rt-drivers-intel-i40e-2.25.7-8.0601175001.ph5.x86_64.rpm | size : 260K , sha256 : c3e0a04696d6522253c33377b66e0118ac514a60d7aa5d5af5e97cfe78427854 , build time : Wed, 03 Jun 2026 09:23:43 UTC

linux-rt-drivers-intel-i40e-docs-2.25.7-8.0601175001.ph5.x86_64.rpm | size : 12K , sha256 : 79771e95bee0bd1c501f20b90f41f1a5f64a268e56f4111b275ddccd41d8f280 , build time : Wed, 03 Jun 2026 09:23:43 UTC

linux-rt-drivers-intel-iavf-4.11.1-7.0601175001.ph5.x86_64.rpm | size : 108K , sha256 : 264a1e8993ebed010456fdc4eed09146ab28e631ba1815b0e6dcaa30174bb932 , build time : Wed, 03 Jun 2026 09:23:50 UTC

linux-rt-drivers-intel-iavf-docs-4.11.1-7.0601175001.ph5.x86_64.rpm | size : 12K , sha256 : 04bf65bde57979879e5390418eb2175d788516d4745336b6a6e72fe5b823140d , build time : Wed, 03 Jun 2026 09:23:50 UTC

linux-rt-drivers-intel-ice-1.14.9-7.0601175001.ph5.x86_64.rpm | size : 500K , sha256 : ad8187b3ef38951967a68c952bc794bf481ebb057088ce472cf2a96b879afbc6 , build time : Wed, 03 Jun 2026 09:23:57 UTC

linux-rt-drivers-intel-ice-docs-1.14.9-7.0601175001.ph5.x86_64.rpm | size : 48K , sha256 : 698f2dacfa065e8347796de27f8901e7bb09ea657612d06976a38b519373142e , build time : Wed, 03 Jun 2026 09:23:57 UTC

linux-rt-stalld-ebpf-plugin-6.1.175-1.ph5.x86_64.rpm | size : 84K , sha256 : 62db5a8379eab9c3109d00c816234cffb56453bdb842414e07b1c77edcb811ca , build time : Wed, 03 Jun 2026 08:32:44 UTC

linux-tools-6.1.175-0.1.ph5.x86_64.rpm | size : 2.1M , sha256 : 89a6e051160dbe22d87997af8f89fb82053240143abe23808fd500a7f0b8942c , build time : Wed, 03 Jun 2026 08:32:23 UTC

unbound-1.25.1-1.ph5.x86_64.rpm | size : 932K , sha256 : 1c798335858f53666844f3bfdd9ef5cd056ad422869ad505ee814f15f8cdf38f , build time : Wed, 03 Jun 2026 08:32:39 UTC

unbound-devel-1.25.1-1.ph5.x86_64.rpm | size : 20K , sha256 : 8c090fb56b626897e75d272b45f6d1a2d90fc481032147d11b0946741f3489e6 , build time : Wed, 03 Jun 2026 08:32:39 UTC

unbound-docs-1.25.1-1.ph5.x86_64.rpm | size : 92K , sha256 : c09fce2e021a92269e57e58103c0281b319f00f7f7c28adf6b7609b19b0677b2 , build time : Wed, 03 Jun 2026 08:32:39 UTC

wireshark-4.6.6-1.ph5.x86_64.rpm | size : 30M , sha256 : 8c37d36eb46c89b2f7dbd36ceeea4e96db7164d91cea0a5010f4b81cf55c8cb2 , build time : Wed, 03 Jun 2026 08:32:23 UTC

wireshark-devel-4.6.6-1.ph5.x86_64.rpm | size : 120K , sha256 : 57d3004093b6bebf765fe58ad9ee477eb67dc90ce4e7a2a3f5d52f8c201b6965 , build time : Wed, 03 Jun 2026 08:32:23 UTC

python3-3.14.5-1.ph5.x86_64.rpm | size : 1.9M , sha256 : 398d63f236feff0464ab83cc550dc8ab97e9d089ab59fa3381c9b87a3bb598ff , build time : Wed, 03 Jun 2026 10:03:48 UTC

python3-curses-3.14.5-1.ph5.x86_64.rpm | size : 72K , sha256 : 84516090058e0aa9af74c6e0bb4417ec98bab6006be564d522d83eb67dc33e5a , build time : Wed, 03 Jun 2026 10:03:48 UTC

python3-devel-3.14.5-1.ph5.x86_64.rpm | size : 376K , sha256 : a6aab62f63fcad91ffd7dc657f2f421b03b7a21202f40386daffb13c4e7dab97 , build time : Wed, 03 Jun 2026 10:03:48 UTC

python3-libs-3.14.5-1.ph5.x86_64.rpm | size : 38M , sha256 : df249eef3c24cfbddc1028e6b7d4ed4e32dbf0d6ba3eddfc14b5aeb7364f6c42 , build time : Wed, 03 Jun 2026 10:03:48 UTC

python3-macros-3.14.5-1.ph5.noarch.rpm | size : 24K , sha256 : 920164c504c60dea0dafa00e825ee66a3954fcd9e0593a363fd66df5e662ab3d , build time : Wed, 03 Jun 2026 10:03:48 UTC

python3-pip-26.1.1-1.ph5.noarch.rpm | size : 2.6M , sha256 : eef7db5bbd4f9c0c6b19d5c4921ac44126f983a21e06ea2af2e057e424e1b547 , build time : Wed, 03 Jun 2026 10:44:04 UTC

python3-pip-wheel-26.1.1-1.ph5.noarch.rpm | size : 1.7M , sha256 : 6466c872d2068b7d05f611c233ffd8b0f4546d3473a588150cc55810a5cc4ea0 , build time : Wed, 03 Jun 2026 10:44:04 UTC

python3-test-3.14.5-1.ph5.x86_64.rpm | size : 4.5M , sha256 : 83ff25783ddfa53d08fa559bf6cf789bb3794e78f41c5c7e43f8c34ced5032d9 , build time : Wed, 03 Jun 2026 10:03:48 UTC

python3-xml-3.14.5-1.ph5.x86_64.rpm | size : 108K , sha256 : ca65599bad01a0c8b9d2f2f5fdf3cc9ebe6262003db68a90ef6f94cd11ff9aa5 , build time : Wed, 03 Jun 2026 10:03:48 UTC

linux-esx-6.1.175-1.ph5.x86_64.rpm | size : 17M , sha256 : 8a098f01ccf39e7a361dfd4ca333cb7d87366eb9cf25accd282d27f6ef2a3fbd , build time : Wed, 03 Jun 2026 08:32:53 UTC

linux-esx-devel-6.1.175-1.ph5.x86_64.rpm | size : 12M , sha256 : 93962d6a6399e6369d8da983932e200e74d8b3c94bd77bc58c24ec6c0e1e5061 , build time : Wed, 03 Jun 2026 08:32:53 UTC

linux-esx-docs-6.1.175-1.ph5.x86_64.rpm | size : 9.3M , sha256 : f2fc5e18b91cbacf084033ba0758d6bcd33b153d14ec2375a8c4748177b70a5f , build time : Wed, 03 Jun 2026 08:32:53 UTC

linux-esx-drivers-intel-i40e-2.22.18-10.0601175001.ph5.x86_64.rpm | size : 232K , sha256 : 2f6b81127dc457e6583c750ca56542f52a5012398c9c434962399f0b3b6d509b , build time : Wed, 03 Jun 2026 09:09:02 UTC

linux-esx-drivers-intel-i40e-docs-2.22.18-10.0601175001.ph5.x86_64.rpm | size : 12K , sha256 : 5947e08d9438227d6f44312cfc12a8039fa07cdb630cbf04faa623f443282601 , build time : Wed, 03 Jun 2026 09:09:02 UTC

linux-esx-drivers-intel-iavf-4.9.5-9.0601175001.ph5.x86_64.rpm | size : 96K , sha256 : 5d115d3972edffd04c8046a9bd382935a2e49077d0cecf31931aa787c2667c76 , build time : Wed, 03 Jun 2026 09:08:56 UTC

linux-esx-drivers-intel-iavf-docs-4.9.5-9.0601175001.ph5.x86_64.rpm | size : 12K , sha256 : b29a0d26a57c2ddae07df9547d71ccf6092bcbbc19a5b65e39ec299580fad1d0 , build time : Wed, 03 Jun 2026 09:08:56 UTC

linux-esx-drivers-intel-ice-1.13.7-9.0601175001.ph5.x86_64.rpm | size : 456K , sha256 : cb4ef9cb29016e9a6fffd843c0c9305637e4f3a51e869e05a00d706a232f3d98 , build time : Wed, 03 Jun 2026 09:09:08 UTC

linux-esx-drivers-intel-ice-docs-1.13.7-9.0601175001.ph5.x86_64.rpm | size : 12K , sha256 : 5df66a9bcb20c1b41359e52c717036843724b79b7eb77ce8ad03aac5257a6c7f , build time : Wed, 03 Jun 2026 09:09:08 UTC

python3-pip-26.1.1-1.ph5.noarch.rpm | size : 2.6M , sha256 : eef7db5bbd4f9c0c6b19d5c4921ac44126f983a21e06ea2af2e057e424e1b547 , build time : Wed, 03 Jun 2026 10:44:04 UTC

python3-pip-wheel-26.1.1-1.ph5.noarch.rpm | size : 1.7M , sha256 : 6466c872d2068b7d05f611c233ffd8b0f4546d3473a588150cc55810a5cc4ea0 , build time : Wed, 03 Jun 2026 10:44:04 UTC
