



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-4.0-0592
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2024-04-17
  
Affected Release: 4.0

## Details
  
Updates of ['libvirt', 'ruby', 'linux-rt', 'openssl', 'linux-aws', 'linux', 'wireshark', 'suricata', 'linux-secure'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
ruby - ['[CVE-2021-41816](https://nvd.nist.gov/vuln/detail/CVE-2021-41816)']

### Important
  
linux-rt - ['[CVE-2024-26643](https://nvd.nist.gov/vuln/detail/CVE-2024-26643)']
  
openssl - ['[CVE-2024-2511](https://nvd.nist.gov/vuln/detail/CVE-2024-2511)']
  
linux-aws - ['[CVE-2024-26643](https://nvd.nist.gov/vuln/detail/CVE-2024-26643)']
  
linux - ['[CVE-2024-26643](https://nvd.nist.gov/vuln/detail/CVE-2024-26643)']
  
wireshark - ['[CVE-2024-2955](https://nvd.nist.gov/vuln/detail/CVE-2024-2955)']
  
suricata - ['[CVE-2024-28870](https://nvd.nist.gov/vuln/detail/CVE-2024-28870)']
  
linux-secure - ['[CVE-2024-26643](https://nvd.nist.gov/vuln/detail/CVE-2024-26643)']

### Moderate
  
libvirt - ['[CVE-2024-2496](https://nvd.nist.gov/vuln/detail/CVE-2024-2496)', '[CVE-2024-2494](https://nvd.nist.gov/vuln/detail/CVE-2024-2494)']
  
ruby - ['[CVE-2023-36617](https://nvd.nist.gov/vuln/detail/CVE-2023-36617)', '[CVE-2023-28755](https://nvd.nist.gov/vuln/detail/CVE-2023-28755)']
  
linux-rt - ['[CVE-2023-1192](https://nvd.nist.gov/vuln/detail/CVE-2023-1192)']
  
linux-aws - ['[CVE-2023-1192](https://nvd.nist.gov/vuln/detail/CVE-2023-1192)']
  
linux - ['[CVE-2023-1192](https://nvd.nist.gov/vuln/detail/CVE-2023-1192)']
  
linux-secure - ['[CVE-2023-1192](https://nvd.nist.gov/vuln/detail/CVE-2023-1192)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-rt', 'linux-aws', 'linux', 'linux-secure'] after updating, a reboot is required for taking effect.
## Updated Packages Information
