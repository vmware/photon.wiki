# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2021-3.0-0193    
Type : Security   
Severity : ['Important', 'Moderate']    
Issued on : 2021-02-12   
Affected Versions : Photon OS 3.0    
   
## Details   
An update of {'linux-rt', 'linux', 'linux-aws', 'linux-secure', 'linux-esx'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
linux-rt - ['[CVE-2021-3347](https://nvd.nist.gov/vuln/detail/CVE-2021-3347)', '[CVE-2021-3348](https://nvd.nist.gov/vuln/detail/CVE-2021-3348)']    
linux - ['[CVE-2021-3347](https://nvd.nist.gov/vuln/detail/CVE-2021-3347)', '[CVE-2021-3348](https://nvd.nist.gov/vuln/detail/CVE-2021-3348)']    
linux-aws - ['[CVE-2021-3347](https://nvd.nist.gov/vuln/detail/CVE-2021-3347)', '[CVE-2021-3348](https://nvd.nist.gov/vuln/detail/CVE-2021-3348)']    
linux-secure - ['[CVE-2021-3347](https://nvd.nist.gov/vuln/detail/CVE-2021-3347)', '[CVE-2021-3348](https://nvd.nist.gov/vuln/detail/CVE-2021-3348)']    
linux-esx - ['[CVE-2021-3347](https://nvd.nist.gov/vuln/detail/CVE-2021-3347)', '[CVE-2021-3348](https://nvd.nist.gov/vuln/detail/CVE-2021-3348)']    
### Moderate    
linux-rt - ['[CVE-2020-36158](https://nvd.nist.gov/vuln/detail/CVE-2020-36158)', '[CVE-2020-27825](https://nvd.nist.gov/vuln/detail/CVE-2020-27825)', '[CVE-2021-3178](https://nvd.nist.gov/vuln/detail/CVE-2021-3178)']   
linux - ['[CVE-2020-36158](https://nvd.nist.gov/vuln/detail/CVE-2020-36158)', '[CVE-2020-27825](https://nvd.nist.gov/vuln/detail/CVE-2020-27825)', '[CVE-2021-3178](https://nvd.nist.gov/vuln/detail/CVE-2021-3178)']   
linux-aws - ['[CVE-2020-36158](https://nvd.nist.gov/vuln/detail/CVE-2020-36158)', '[CVE-2020-27825](https://nvd.nist.gov/vuln/detail/CVE-2020-27825)', '[CVE-2021-3178](https://nvd.nist.gov/vuln/detail/CVE-2021-3178)']   
linux-secure - ['[CVE-2020-36158](https://nvd.nist.gov/vuln/detail/CVE-2020-36158)', '[CVE-2020-27825](https://nvd.nist.gov/vuln/detail/CVE-2020-27825)', '[CVE-2021-3178](https://nvd.nist.gov/vuln/detail/CVE-2021-3178)']   
linux-esx - ['[CVE-2020-36158](https://nvd.nist.gov/vuln/detail/CVE-2020-36158)', '[CVE-2020-27825](https://nvd.nist.gov/vuln/detail/CVE-2020-27825)', '[CVE-2021-3178](https://nvd.nist.gov/vuln/detail/CVE-2021-3178)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux-rt', 'linux', 'linux-aws', 'glibc', 'linux-secure', 'linux-esx'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-api-headers-4.19.174-1.ph3.noarch.rpm , sha256 : 66da163cdb12109e01e4b35bae11bbfbe41794871630a5e379f3af61382d8564 , size : 1.4M , build_date : Thu, 11 Feb 2021 14:52:57 PST    
linux-4.19.174-2.ph3.x86_64.rpm , sha256 : 5ce95dbefa8b482a386fc842eef7b52c42dcba867f0bf0f04a4fe5a1c168d016 , size : 22M , build_date : Thu, 11 Feb 2021 16:33:37 PST    
linux-aws-4.19.174-1.ph3.x86_64.rpm , sha256 : f44a494516aee9928721915732ee9525486eec0b734dc67c093a166d54dffd9d , size : 17M , build_date : Thu, 11 Feb 2021 15:38:00 PST    
linux-aws-devel-4.19.174-1.ph3.x86_64.rpm , sha256 : 51d0ec01a5fb6b499be4102455a73dc622e646eba458f81e221293428cabec10 , size : 16M , build_date : Thu, 11 Feb 2021 15:38:00 PST    
linux-aws-docs-4.19.174-1.ph3.x86_64.rpm , sha256 : 9ca9ab6477400687df9780e5a60d18bd284a057618dc4066a2ef248793893290 , size : 8.2M , build_date : Thu, 11 Feb 2021 15:38:00 PST    
linux-aws-drivers-gpu-4.19.174-1.ph3.x86_64.rpm , sha256 : 1aa23bb0073c96f62e12134f1416e2963e297d23de10e032b842cd606f34662c , size : 1.5M , build_date : Thu, 11 Feb 2021 15:38:00 PST    
linux-aws-hmacgen-4.19.174-1.ph3.x86_64.rpm , sha256 : b00034aab1184a1c4ffe90a492f8f04cef4244888b3e1ca2a5e5de8b9e02b22b , size : 21K , build_date : Thu, 11 Feb 2021 15:38:00 PST    
linux-aws-oprofile-4.19.174-1.ph3.x86_64.rpm , sha256 : a63aa079157d26d11277c83d3278c36849b0b9fa90c827700dbb670c2778efeb , size : 36K , build_date : Thu, 11 Feb 2021 15:38:00 PST    
linux-aws-sound-4.19.174-1.ph3.x86_64.rpm , sha256 : 88f2d0e61587c780e09ae404af748e12bb8a08f1b3824db8711a8df5bd322849 , size : 244K , build_date : Thu, 11 Feb 2021 15:38:00 PST    
linux-devel-4.19.174-2.ph3.x86_64.rpm , sha256 : 120a24ede3d9d4d492c2c590c9c628e99331e7b3b1c10bfa3b9a00213baeb50b , size : 13M , build_date : Thu, 11 Feb 2021 15:42:02 PST    
linux-docs-4.19.174-2.ph3.x86_64.rpm , sha256 : 834e34ac88baad01f622d8fd2e69a97b7eb09e2ad7171c5c364021b464c80300 , size : 8.3M , build_date : Thu, 11 Feb 2021 15:42:02 PST    
linux-drivers-gpu-4.19.174-2.ph3.x86_64.rpm , sha256 : f5b8b908041a055f1ebff75228bd318cfbff56f43cfbf1cef596146bc6fcdf2f , size : 1.5M , build_date : Thu, 11 Feb 2021 15:42:02 PST    
linux-drivers-intel-sgx-4.19.174-2.ph3.x86_64.rpm , sha256 : 396e5a6b44163d42a4b8138bd4b36b22135af43f48ea7f083337ad8846c8a6e2 , size : 49K , build_date : Thu, 11 Feb 2021 15:42:02 PST    
linux-drivers-sound-4.19.174-2.ph3.x86_64.rpm , sha256 : 53d8f1c6dac2b29959376fbbfea099f927237e3a161c41c432d790ad04f35209 , size : 541K , build_date : Thu, 11 Feb 2021 15:42:02 PST    
linux-esx-4.19.174-2.ph3.x86_64.rpm , sha256 : d9a61b45ea3e034c7d6fd6dafbed7754111ee962f7e8012229dbc7f989af4caf , size : 11M , build_date : Thu, 11 Feb 2021 15:34:19 PST    
linux-esx-devel-4.19.174-2.ph3.x86_64.rpm , sha256 : 65fea4cd7d38f17225d963f675158cc1a64b68f2b3322fcd098cda501c535748 , size : 12M , build_date : Thu, 11 Feb 2021 15:34:19 PST    
linux-esx-docs-4.19.174-2.ph3.x86_64.rpm , sha256 : b5b34cb471eadefc640f85e69055f196e133965be71b57e8a3bffd3b286d6839 , size : 8.2M , build_date : Thu, 11 Feb 2021 15:34:19 PST    
linux-esx-hmacgen-4.19.174-2.ph3.x86_64.rpm , sha256 : fbe49dc3b42e1849561888118ef0dea431acd065dbc1b27f27b3f17a8fbe9d29 , size : 36K , build_date : Thu, 11 Feb 2021 15:34:19 PST    
linux-hmacgen-4.19.174-2.ph3.x86_64.rpm , sha256 : c236f24059c01d5073b632e26cee477660786b6d52e78f46772d9e6b64e928e3 , size : 39K , build_date : Thu, 11 Feb 2021 15:42:02 PST    
linux-oprofile-4.19.174-2.ph3.x86_64.rpm , sha256 : 8bb7ad7590aacddb8b46e7e217f161245be29389041e652be0704fed13009b07 , size : 54K , build_date : Thu, 11 Feb 2021 15:42:02 PST    
linux-python3-perf-4.19.174-2.ph3.x86_64.rpm , sha256 : 7e0795e9ed93e5819fa23a67d919e5d52bea890e10883daa751a885b1dcd19bd , size : 161K , build_date : Thu, 11 Feb 2021 15:42:02 PST    
linux-rt-4.19.174-1.ph3.x86_64.rpm , sha256 : bfa3bc651ddddf4701dcd0f3dd992635d6467bd0396e9df32585fc37fd400d85 , size : 21M , build_date : Thu, 11 Feb 2021 16:34:21 PST    
linux-rt-devel-4.19.174-1.ph3.x86_64.rpm , sha256 : d0cce085b3cc1624be60bea51a231916e12c10675cc5bf55ea399c969d5d64b5 , size : 13M , build_date : Thu, 11 Feb 2021 15:37:12 PST    
linux-rt-docs-4.19.174-1.ph3.x86_64.rpm , sha256 : 09918c60ae9361add0193114780aac4e871fd689ff219c77b09e94ec96bf758d , size : 8.2M , build_date : Thu, 11 Feb 2021 15:37:12 PST    
linux-secure-4.19.174-1.ph3.x86_64.rpm , sha256 : ed322070e2b595813999913960dfb5b262e0ba8e8934749a7817d03cf65869c3 , size : 23M , build_date : Thu, 11 Feb 2021 16:33:02 PST    
linux-secure-devel-4.19.174-1.ph3.x86_64.rpm , sha256 : f6d7bf2c412d78c9bbc5f56d650da55b44db797e969c068173f341e912f981ad , size : 13M , build_date : Thu, 11 Feb 2021 15:36:47 PST    
linux-secure-docs-4.19.174-1.ph3.x86_64.rpm , sha256 : e35cb2f563da9197449b29a770dba2efbdc9b97f56722d10e2c0006825cde620 , size : 8.2M , build_date : Thu, 11 Feb 2021 15:36:47 PST    
linux-secure-hmacgen-4.19.174-1.ph3.x86_64.rpm , sha256 : 6ca47f31188dc3e94a2c7c9343876abc0c3f343eb4602a332512f16c7246d7f3 , size : 28K , build_date : Thu, 11 Feb 2021 15:36:47 PST    
linux-secure-lkcm-4.19.174-1.ph3.x86_64.rpm , sha256 : 820d5fc114905fdf7a4eaf3bcdc944ce863aaab6ef781f74088abbf64b9d82af , size : 30K , build_date : Thu, 11 Feb 2021 15:36:47 PST    
linux-tools-4.19.174-2.ph3.x86_64.rpm , sha256 : eeba2f2d0d4aebd7d67fc3807bb065c9df9f48232164bc75ee93d9e651fff9e4 , size : 9.8M , build_date : Thu, 11 Feb 2021 15:42:02 PST    
