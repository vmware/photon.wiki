



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-90-0857

Type            : Security

Severity        : ['Critical', 'Important', 'Moderate']

Issue date      : 2026-05-27

Affected Release: 5.0-90

## Details

Updates of ['glibc', 'grub2', 'linux', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Critical

glibc - ['[CVE-2026-5450](https://nvd.nist.gov/vuln/detail/CVE-2026-5450)']

### Important

glibc - ['[CVE-2026-5928](https://nvd.nist.gov/vuln/detail/CVE-2026-5928)']

linux - ['[CVE-2026-43503](https://nvd.nist.gov/vuln/detail/CVE-2026-43503)', '[CVE-2026-46174](https://nvd.nist.gov/vuln/detail/CVE-2026-46174)', '[CVE-2026-46300](https://nvd.nist.gov/vuln/detail/CVE-2026-46300)']

linux-esx - ['[CVE-2026-43503](https://nvd.nist.gov/vuln/detail/CVE-2026-43503)', '[CVE-2026-46174](https://nvd.nist.gov/vuln/detail/CVE-2026-46174)', '[CVE-2026-46300](https://nvd.nist.gov/vuln/detail/CVE-2026-46300)']

### Moderate

grub2 - ['[CVE-2025-54770](https://nvd.nist.gov/vuln/detail/CVE-2025-54770)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['glibc', 'linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information

glibc-2.36-23.1.2.ph5.x86_64.rpm | size : 1.9M , sha256 : 0360ec137e4ca077006dd127b29fc98a892d0e55709215e835edde77f1c45f29 , build time : Wed, 27 May 2026 07:54:37 UTC

glibc-devel-2.36-23.1.2.ph5.x86_64.rpm | size : 2.0M , sha256 : 1de1c60d1dd871199325c5d0e1fb0d5ba531e2991cb3e58d29f83556f2a50508 , build time : Wed, 27 May 2026 07:54:37 UTC

glibc-i18n-2.36-23.1.2.ph5.x86_64.rpm | size : 3.3M , sha256 : 1527cf0d6ef0f2f23acc603e0d4c071c1e0742bdcea587b2e8c7c768b3256144 , build time : Wed, 27 May 2026 07:54:37 UTC

glibc-iconv-2.36-23.1.2.ph5.x86_64.rpm | size : 1.5M , sha256 : 877435812f4187618fbbdc6d29fbb39c448646f15349c35a26c75e0c732d20d5 , build time : Wed, 27 May 2026 07:54:37 UTC

glibc-lang-2.36-23.1.2.ph5.x86_64.rpm | size : 708K , sha256 : 8abdf14dbfd72360d3ef023eceb82d252bb2beee80b44fbd850855128d6476bc , build time : Wed, 27 May 2026 07:54:37 UTC

glibc-libs-2.36-23.1.2.ph5.x86_64.rpm | size : 1.7M , sha256 : e831904ebb58f9a5e1118bf87a1a4f4bae1eedba17222e68a754c0aed87fa9e8 , build time : Wed, 27 May 2026 07:54:37 UTC

glibc-nscd-2.36-23.1.2.ph5.x86_64.rpm | size : 84K , sha256 : 61f35449f65cf3591c2d51ff63800e20c7d21a5c09a679d1836f61f820e7bd0a , build time : Wed, 27 May 2026 07:54:37 UTC

glibc-tools-2.36-23.1.2.ph5.x86_64.rpm | size : 344K , sha256 : 46dda0948304427fc5c3f529fbacf6b98a0a77b1fa8de4d5bd18001bdaae1454 , build time : Wed, 27 May 2026 07:54:37 UTC

grub2-2.12-6.ph5.x86_64.rpm | size : 2.4M , sha256 : 304b7e3cd1f65c189afc7a9a5eb2d6fa3575d4ec30bfd052ac4bd8eafd19ce90 , build time : Wed, 27 May 2026 08:31:32 UTC

grub2-efi-2.12-6.ph5.x86_64.rpm | size : 1.1M , sha256 : 60724a0b04ce80de45d35a5f2246b765173e44837a85ef8875a452c42e1ca885 , build time : Wed, 27 May 2026 08:31:32 UTC

grub2-efi-image-2.12-6.ph5.x86_64.rpm | size : 396K , sha256 : fb725fa375ba9f726b648d66780a96a57062e547b54e1132ccca7e3f6867c77e , build time : Wed, 27 May 2026 08:31:32 UTC

grub2-emu-2.12-6.ph5.x86_64.rpm | size : 816K , sha256 : a27d316b5656e6a578504174ccf2b56b4b47dc7b8da253a4ee99bc34e73b38ef , build time : Wed, 27 May 2026 08:31:32 UTC

grub2-lang-2.12-6.ph5.x86_64.rpm | size : 856K , sha256 : bd01fc602ebac94b973ba658ea39e88dbe340da91e92aac7e3ce8433f842d54b , build time : Wed, 27 May 2026 08:31:32 UTC

grub2-pc-2.12-6.ph5.x86_64.rpm | size : 976K , sha256 : 84694a5e9c6df50e17a860709a5973a6befe0913b6cff11b30cae37e83c4624f , build time : Wed, 27 May 2026 08:31:32 UTC

linux-6.1.174-1.ph5.x86_64.rpm | size : 46M , sha256 : d65adc5decd406f89d0ace1707bc9c97b5ab8f0a703345899a31a681ff98d09a , build time : Wed, 27 May 2026 08:32:06 UTC

linux-devel-6.1.174-1.ph5.x86_64.rpm | size : 13M , sha256 : 95538b892571d860a084c08f330b022aa3355c899a7aaba9f1b04e4a9d85a095 , build time : Wed, 27 May 2026 08:32:06 UTC

linux-docs-6.1.174-1.ph5.x86_64.rpm | size : 9.3M , sha256 : e2787b9dfec72429c11d91aefa11eed3954787acc4c340f0e08ad787187601bb , build time : Wed, 27 May 2026 08:32:06 UTC

linux-drivers-gpu-6.1.174-1.ph5.x86_64.rpm | size : 5.2M , sha256 : efa601a743a2d9b16be284220fb6a43c6d332e231acc8d38e9c224e030c74e3d , build time : Wed, 27 May 2026 08:32:06 UTC

linux-drivers-sound-6.1.174-1.ph5.x86_64.rpm | size : 1016K , sha256 : 1412bc0af904597cd3055c125c8aab27bd14c5c919cd48c36ee8ae04a46d8820 , build time : Wed, 27 May 2026 08:32:06 UTC

linux-esx-6.1.174-1.ph5.x86_64.rpm | size : 17M , sha256 : 761fb1127b366fa2ed6557e6f4dffa6ef1c64647e572cac8b4f6f96cd9817f05 , build time : Wed, 27 May 2026 08:26:40 UTC

linux-esx-devel-6.1.174-1.ph5.x86_64.rpm | size : 12M , sha256 : 2c2b7b084b662baf4ec49944abdaedb5353a2d41ce778007240ff1f933d76da4 , build time : Wed, 27 May 2026 08:26:40 UTC

linux-esx-docs-6.1.174-1.ph5.x86_64.rpm | size : 9.3M , sha256 : d42d9a89a1612447b7fc4516752e4456fcc4920593e091ddd4fa3db58974203c , build time : Wed, 27 May 2026 08:26:40 UTC
