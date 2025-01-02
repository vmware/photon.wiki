



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-4.0-0592
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2024-04-17
  
Affected Release: 4.0

## Details
  
Updates of ['suricata', 'wireshark', 'ruby', 'linux-aws', 'openssl', 'linux-rt', 'linux-secure', 'linux', 'libvirt'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
ruby - ['[CVE-2021-41816](https://nvd.nist.gov/vuln/detail/CVE-2021-41816)']

### Important
  
suricata - ['[CVE-2024-28870](https://nvd.nist.gov/vuln/detail/CVE-2024-28870)']
  
wireshark - ['[CVE-2024-2955](https://nvd.nist.gov/vuln/detail/CVE-2024-2955)']
  
linux-aws - ['[CVE-2024-26643](https://nvd.nist.gov/vuln/detail/CVE-2024-26643)']
  
openssl - ['[CVE-2024-2511](https://nvd.nist.gov/vuln/detail/CVE-2024-2511)']
  
linux-rt - ['[CVE-2024-26643](https://nvd.nist.gov/vuln/detail/CVE-2024-26643)']
  
linux-secure - ['[CVE-2024-26643](https://nvd.nist.gov/vuln/detail/CVE-2024-26643)']
  
linux - ['[CVE-2024-26643](https://nvd.nist.gov/vuln/detail/CVE-2024-26643)']

### Moderate
  
ruby - ['[CVE-2023-28755](https://nvd.nist.gov/vuln/detail/CVE-2023-28755)', '[CVE-2023-36617](https://nvd.nist.gov/vuln/detail/CVE-2023-36617)']
  
linux-aws - ['[CVE-2023-1192](https://nvd.nist.gov/vuln/detail/CVE-2023-1192)']
  
linux-rt - ['[CVE-2023-1192](https://nvd.nist.gov/vuln/detail/CVE-2023-1192)']
  
linux-secure - ['[CVE-2023-1192](https://nvd.nist.gov/vuln/detail/CVE-2023-1192)']
  
linux - ['[CVE-2023-1192](https://nvd.nist.gov/vuln/detail/CVE-2023-1192)']
  
libvirt - ['[CVE-2024-2496](https://nvd.nist.gov/vuln/detail/CVE-2024-2496)', '[CVE-2024-2494](https://nvd.nist.gov/vuln/detail/CVE-2024-2494)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-aws', 'linux-rt', 'linux-secure', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
