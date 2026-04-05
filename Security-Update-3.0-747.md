



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-3.0-0747
  
Type            : Security
  
Severity        : ['Important', 'Moderate', 'Low']
  
Issue date      : 2024-04-08
  
Affected Release: 3.0

## Details
  
Updates of ['bluez', 'linux-rt', 'util-linux', 'linux-aws', 'linux-esx', 'linux-secure', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Important
  
bluez - ['[CVE-2023-44431](https://nvd.nist.gov/vuln/detail/CVE-2023-44431)']

### Moderate
  
bluez - ['[CVE-2023-51589](https://nvd.nist.gov/vuln/detail/CVE-2023-51589)', '[CVE-2023-51592](https://nvd.nist.gov/vuln/detail/CVE-2023-51592)', '[CVE-2023-51580](https://nvd.nist.gov/vuln/detail/CVE-2023-51580)', '[CVE-2023-51596](https://nvd.nist.gov/vuln/detail/CVE-2023-51596)']
  
linux-rt - ['[CVE-2024-26642](https://nvd.nist.gov/vuln/detail/CVE-2024-26642)']
  
linux-aws - ['[CVE-2024-26642](https://nvd.nist.gov/vuln/detail/CVE-2024-26642)']
  
linux-esx - ['[CVE-2024-26642](https://nvd.nist.gov/vuln/detail/CVE-2024-26642)']
  
linux-secure - ['[CVE-2024-26642](https://nvd.nist.gov/vuln/detail/CVE-2024-26642)']
  
linux - ['[CVE-2024-26642](https://nvd.nist.gov/vuln/detail/CVE-2024-26642)']

### Low
  
linux-rt - ['[CVE-2023-52620](https://nvd.nist.gov/vuln/detail/CVE-2023-52620)']
  
util-linux - ['[CVE-2024-28085](https://nvd.nist.gov/vuln/detail/CVE-2024-28085)']
  
linux-aws - ['[CVE-2023-52620](https://nvd.nist.gov/vuln/detail/CVE-2023-52620)']
  
linux-esx - ['[CVE-2023-52620](https://nvd.nist.gov/vuln/detail/CVE-2023-52620)']
  
linux-secure - ['[CVE-2023-52620](https://nvd.nist.gov/vuln/detail/CVE-2023-52620)']
  
linux - ['[CVE-2023-52620](https://nvd.nist.gov/vuln/detail/CVE-2023-52620)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-rt', 'linux-aws', 'linux-esx', 'linux-secure', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
bluez-5.71-1.ph3.x86_64.rpm | size : 2.8M , sha256 : 69e3f49e740d7a50bfcdfe5f1cc81a3cfd52964d56ee944979c85dd450104973 , build time : Sat, 06 Apr 2024 14:23:12 UTC
  
bluez-devel-5.71-1.ph3.x86_64.rpm | size : 40K , sha256 : 1f78adee912da26e1e3851d3cb98e52aabb914ba1c37a9f102dccf2e7c78e6f2 , build time : Sat, 06 Apr 2024 14:23:12 UTC
  
bluez-tools-0.2.0.20140808-3.ph3.x86_64.rpm | size : 348K , sha256 : 3cd1cd28903e8847782d89ba4f28e921de311e6a80119949b6ed11f5c4f601a3 , build time : Sat, 06 Apr 2024 14:25:40 UTC
  
util-linux-2.32.1-6.ph3.x86_64.rpm | size : 2.4M , sha256 : d03325aac17e52909f74fc21ed0bb3cdfe9b2c7f0df7891b10f37f227bcc9f80 , build time : Sat, 06 Apr 2024 14:22:16 UTC
  
util-linux-devel-2.32.1-6.ph3.x86_64.rpm | size : 52K , sha256 : f5b78cfff13ecde64f24f0de8aed15299e17cf5df05f748d4e3bc8f8d5a51092 , build time : Sat, 06 Apr 2024 14:22:16 UTC
  
util-linux-lang-2.32.1-6.ph3.x86_64.rpm | size : 2.2M , sha256 : acb1634f71a7c7a75283144177fcf0f1552fc233b92eb85f573b2b98a9eedeb8 , build time : Sat, 06 Apr 2024 14:22:16 UTC
  
util-linux-libs-2.32.1-6.ph3.x86_64.rpm | size : 344K , sha256 : 8d9aaf83a8e2a6e89ee07eb2b624c66cf561c4175278eada206fd8f39a0dedd1 , build time : Sat, 06 Apr 2024 14:22:16 UTC
