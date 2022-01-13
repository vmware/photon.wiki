



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-0127
  
Type            : Security
  
Severity        : ['Critical']
  
Issue date      : 2021-11-11
  
Affected Release: 4.0

## Details
  
Updates of ['linux-rt', 'linux-secure', 'linux-aws', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
linux-rt - ['[CVE-2021-43267](https://nvd.nist.gov/vuln/detail/CVE-2021-43267)']
  
linux-secure - ['[CVE-2021-43267](https://nvd.nist.gov/vuln/detail/CVE-2021-43267)']
  
linux-aws - ['[CVE-2021-43267](https://nvd.nist.gov/vuln/detail/CVE-2021-43267)']
  
linux - ['[CVE-2021-43267](https://nvd.nist.gov/vuln/detail/CVE-2021-43267)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-rt', 'linux-secure', 'linux-aws', 'linux'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
linux-rt-5.10.78-1.ph4.x86_64.rpm | size : 28M , sha256 : 
fe9df337c3c823e236d2f9869efec085ca6b67f7637d75a219ded67ea5716b29 , build time : Thu, 11 Nov 2021 04:45:14 UTC
  
linux-rt-docs-5.10.78-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
645f573e487ae799762227478b8dda74223859308f7c3b9bf2e50a96a0796383 , build time : Thu, 11 Nov 2021 02:53:51 UTC
  
linux-rt-devel-5.10.78-1.ph4.x86_64.rpm | size : 12M , sha256 : 
720962558719a667728877e9a6a47410b1893c7996babe206f10fe43c4f5e4d2 , build time : Thu, 11 Nov 2021 02:53:51 UTC
  
linux-secure-5.10.78-1.ph4.x86_64.rpm | size : 26M , sha256 : 
b69510f9fa2dabb9ebebb91f74cb288b5020fc7bc6b27ff0b30a96711380b00c , build time : Thu, 11 Nov 2021 04:45:18 UTC
  
linux-secure-docs-5.10.78-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
27880d4292d16826e90e41de42ecdeb9ca579fd99907a6bc8fa7ab5b578b039c , build time : Thu, 11 Nov 2021 02:53:26 UTC
  
linux-secure-devel-5.10.78-1.ph4.x86_64.rpm | size : 12M , sha256 : 
bedd07a3dc22519e90d0988413d6d14657426b18c8da03c77777b82cb4374237 , build time : Thu, 11 Nov 2021 02:53:26 UTC
  
linux-aws-5.10.78-1.ph4.x86_64.rpm | size : 23M , sha256 : 
9febba15831248a3dc147785a576b3e459c3488cdcab86ef1c0b692c648911cf , build time : Thu, 11 Nov 2021 02:53:42 UTC
  
linux-aws-docs-5.10.78-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
b6c949bf84f53c9db7765d18221205fc94886249f6d08f6ab138eb3abcb2a39c , build time : Thu, 11 Nov 2021 02:53:42 UTC
  
linux-aws-devel-5.10.78-1.ph4.x86_64.rpm | size : 12M , sha256 : 
c0779b8dfa7ed23445036311c00f86510141aa8050001578461d6ba74bb6af90 , build time : Thu, 11 Nov 2021 02:53:42 UTC
  
linux-aws-drivers-gpu-5.10.78-1.ph4.x86_64.rpm | size : 2.2M , sha256 : 
0391080606e1fd790e5997c5757fd4e1761308a73225538a049b330bbf25f22a , build time : Thu, 11 Nov 2021 02:53:42 UTC
  
linux-aws-sound-5.10.78-1.ph4.x86_64.rpm | size : 252K , sha256 : 
746658eba28fc6e3f5799d01443bf7743aa42957fb9acb03595c220e88014ab1 , build time : Thu, 11 Nov 2021 02:53:42 UTC
  
linux-aws-oprofile-5.10.78-1.ph4.x86_64.rpm | size : 40K , sha256 : 
8b6262d49a754f09bfbf9a54e39c58d94390a299048dce65afcd85c618c458ac , build time : Thu, 11 Nov 2021 02:53:42 UTC
  
linux-python3-perf-5.10.78-1.ph4.aarch64.rpm | size : 172K , sha256 : 
9be74c273546b490739441067f7b136de8e508d849fff8ae5054eb0b87880b33 , build time : Thu, 11 Nov 2021 02:54:06 UTC
  
linux-docs-5.10.78-1.ph4.aarch64.rpm | size : 7.8M , sha256 : 
68d6a45cf51ea49774810d299b56d3bcea51cfca11f8a9b8c45615eccce86fd9 , build time : Thu, 11 Nov 2021 02:54:06 UTC
  
linux-devel-5.10.78-1.ph4.aarch64.rpm | size : 11M , sha256 : 
e6a62c02d52fc95fbec4d34e59b85dc13af084d8482cd844846d92f4f1ea9ef4 , build time : Thu, 11 Nov 2021 02:54:06 UTC
  
linux-drivers-gpu-5.10.78-1.ph4.x86_64.rpm | size : 3.5M , sha256 : 
7b8be2914a44c3404e79c7d31dfb138a5bedcb1847620ec86bb8a6c988017d37 , build time : Thu, 11 Nov 2021 02:53:45 UTC
  
linux-drivers-sound-5.10.78-1.ph4.aarch64.rpm | size : 436K , sha256 : 
c5073afa1f89926377b4579fbcac7b3fbdae44b62fc88bbcdfa62bee34657a5f , build time : Thu, 11 Nov 2021 02:54:06 UTC
  
linux-drivers-intel-sgx-5.10.78-1.ph4.x86_64.rpm | size : 52K , sha256 : 
99a426b875a511a3767f1271b84f2ed486cc1651468a6e8edae928376977fe0c , build time : Thu, 11 Nov 2021 02:53:45 UTC
  
linux-oprofile-5.10.78-1.ph4.x86_64.rpm | size : 60K , sha256 : 
79ded55252941260a5a515b99cdd369647ef6f8100a0e29285d0ab9c5107bf5c , build time : Thu, 11 Nov 2021 02:53:45 UTC
  
linux-tools-5.10.78-1.ph4.aarch64.rpm | size : 1.4M , sha256 : 
f7de26070cbbc9f2fa469fe78cc9a3799ff464e2bab339eca6c6611b8fe7e8fb , build time : Thu, 11 Nov 2021 02:54:06 UTC
  
linux-python3-perf-5.10.78-1.ph4.x86_64.rpm | size : 172K , sha256 : 
ddaf91573570d6641fb5a050c2021effceeb8b9a35abc008e4c717cd6cbce4da , build time : Thu, 11 Nov 2021 02:53:45 UTC
