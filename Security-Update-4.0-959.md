



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2026-4.0-0959
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate', 'Low']
  
Issue date      : 2026-02-09
  
Affected Release: 4.0

## Details
  
Updates of ['linux', 'libtiff', 'ImageMagick'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
ImageMagick - ['[CVE-2026-23876](https://nvd.nist.gov/vuln/detail/CVE-2026-23876)', '[CVE-2026-22770](https://nvd.nist.gov/vuln/detail/CVE-2026-22770)']

### Important
  
linux - ['[CVE-2025-68231](https://nvd.nist.gov/vuln/detail/CVE-2025-68231)']
  
ImageMagick - ['[CVE-2026-23952](https://nvd.nist.gov/vuln/detail/CVE-2026-23952)']

### Moderate
  
ImageMagick - ['[CVE-2026-23874](https://nvd.nist.gov/vuln/detail/CVE-2026-23874)']

### Low
  
libtiff - ['[CVE-2024-13978](https://nvd.nist.gov/vuln/detail/CVE-2024-13978)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-5.10.248-1.ph4.x86_64.rpm | size : 32M , sha256 : b277b458ee3ac8f0a12ba60dbc5bc3bf83fb26b6badbbd7af5ad99d62c4ffcb4 , build time : Mon, 09 Feb 2026 15:43:59 UTC
  
linux-devel-5.10.248-1.ph4.x86_64.rpm | size : 12M , sha256 : a94e782d04c210c9d78c153c4cda63e8c21f57c6c53f3196bdabc98c0f96aee2 , build time : Mon, 09 Feb 2026 14:48:59 UTC
  
linux-docs-5.10.248-1.ph4.x86_64.rpm | size : 7.9M , sha256 : 84a0ee107fa3c98d86194ec68591720fa254e4ca2e6bfd43cce64742dd482195 , build time : Mon, 09 Feb 2026 14:48:59 UTC
  
linux-drivers-gpu-5.10.248-1.ph4.x86_64.rpm | size : 3.8M , sha256 : ec9536d2b1ec8fefa174ef6578591907b51b0622a7b4c1a248d9968e6f0f3b9d , build time : Mon, 09 Feb 2026 14:48:59 UTC
  
linux-drivers-intel-sgx-5.10.248-1.ph4.x86_64.rpm | size : 76K , sha256 : 27db05266ff6c6bebdef2e5247f924a92557c8dbb1694b98a115834a6be5bf14 , build time : Mon, 09 Feb 2026 14:48:59 UTC
  
linux-drivers-sound-5.10.248-1.ph4.x86_64.rpm | size : 680K , sha256 : 98b6b6599fec7cd5e5e32403efa2d3b0a1520d69540937a3753740e233d78811 , build time : Mon, 09 Feb 2026 14:48:59 UTC
  
linux-esx-5.10.248-1.ph4.x86_64.rpm | size : 14M , sha256 : 4bed88cfb88aeba81a8c41361c560dedd1faf0c2a001a2de58f72b1b5caf7a00 , build time : Mon, 09 Feb 2026 15:49:30 UTC
  
linux-esx-devel-5.10.248-1.ph4.x86_64.rpm | size : 11M , sha256 : 625e8797bd087cedfcc25849eeaa2e4b596ea8573d4cd438238b3cdffb04982d , build time : Mon, 09 Feb 2026 14:48:57 UTC
  
linux-esx-docs-5.10.248-1.ph4.x86_64.rpm | size : 7.9M , sha256 : b21b46ed20c4da81957d99298585855b3c5d0d2b22ef7206b7214488f6633212 , build time : Mon, 09 Feb 2026 14:48:57 UTC
  
linux-oprofile-5.10.248-1.ph4.x86_64.rpm | size : 84K , sha256 : f98175bb5810e4e0f94884858ff88479495a4b476f9afd1f2ffcd6c2440d3f75 , build time : Mon, 09 Feb 2026 14:48:59 UTC
  
linux-python3-perf-5.10.248-1.ph4.x86_64.rpm | size : 188K , sha256 : bd42126f470c9fddf4e532480b95ddb9c9c79d3591d23cde14417049228ed176 , build time : Mon, 09 Feb 2026 14:48:59 UTC
  
linux-secure-5.10.248-1.ph4.x86_64.rpm | size : 26M , sha256 : 87047f2f0363b08fe67e467f7ca62631a7f959e6a38e9d69f186ead0d4ec2d1b , build time : Mon, 09 Feb 2026 15:43:12 UTC
  
linux-secure-devel-5.10.248-1.ph4.x86_64.rpm | size : 12M , sha256 : 9694840bc35bd48ae425971906dfa781e1336672564ff35f75007d8790e8a36d , build time : Mon, 09 Feb 2026 14:48:57 UTC
  
linux-secure-docs-5.10.248-1.ph4.x86_64.rpm | size : 7.9M , sha256 : f8a3d3b1332986eb80bf11f2f5d2de27105babbacfecb8a692bd713e4a6fdf31 , build time : Mon, 09 Feb 2026 14:48:57 UTC
  
linux-tools-5.10.248-1.ph4.x86_64.rpm | size : 1.7M , sha256 : 335451e59b13bf73b4d35f5bda19d104719839a86b5d6201fe6294d47f301ffe , build time : Mon, 09 Feb 2026 14:48:59 UTC
  
libtiff-4.5.1-10.ph4.x86_64.rpm | size : 380K , sha256 : 0269a39ff56d6b10583f169ffe0cfb37b7f436969fec068fa51960b14dfb466c , build time : Mon, 09 Feb 2026 14:48:51 UTC
  
libtiff-devel-4.5.1-10.ph4.x86_64.rpm | size : 856K , sha256 : 4fedaaa511b9e0faacca7d14912d4faccab9033dbbfd5211a994c937f6b90da5 , build time : Mon, 09 Feb 2026 14:48:51 UTC
  
ImageMagick-7.1.2.13-1.ph4.x86_64.rpm | size : 64K , sha256 : ae11af58348b78c0948fa72ad89065407704ac7271a4eb69285f9b4aa4864382 , build time : Mon, 09 Feb 2026 14:48:51 UTC
  
ImageMagick-c++-7.1.2.13-1.ph4.x86_64.rpm | size : 184K , sha256 : ee66121cc797ce1ac98c1f0e293b24cfb5a5f9c075e2c24c2d29b3b4c2232d10 , build time : Mon, 09 Feb 2026 14:48:51 UTC
  
ImageMagick-c++-devel-7.1.2.13-1.ph4.x86_64.rpm | size : 64K , sha256 : f144915a427a6ee98d597da44108d629756453c0771521b05913d9f1311d14a5 , build time : Mon, 09 Feb 2026 14:48:51 UTC
  
ImageMagick-devel-7.1.2.13-1.ph4.x86_64.rpm | size : 92K , sha256 : 1b11f05a9b929fddf405b7c31b642c2e5b60bc6d4e67279ff2beed2e890ffa38 , build time : Mon, 09 Feb 2026 14:48:51 UTC
  
ImageMagick-doc-7.1.2.13-1.ph4.x86_64.rpm | size : 5.9M , sha256 : db1b9d2fd11d263d96b40a06de239decd3bb7b01aee3548971de7d37ae4807c7 , build time : Mon, 09 Feb 2026 14:48:51 UTC
  
ImageMagick-libs-7.1.2.13-1.ph4.x86_64.rpm | size : 1.8M , sha256 : b2778161f0020adeba72178fae6e510dacc54641c40378d8ff0b1ade1a8dc4a9 , build time : Mon, 09 Feb 2026 14:48:51 UTC
