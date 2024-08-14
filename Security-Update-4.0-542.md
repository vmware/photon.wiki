



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-4.0-0542
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2024-01-08
  
Affected Release: 4.0

## Details
  
Updates of ['libssh', 'bluez', 'python3-paramiko', 'net-snmp'] packages of Photon OS have been released.
## Affected Packages

### Important
  
net-snmp - ['[CVE-2020-15862](https://nvd.nist.gov/vuln/detail/CVE-2020-15862)']

### Moderate
  
libssh - ['[CVE-2023-6918](https://nvd.nist.gov/vuln/detail/CVE-2023-6918)', '[CVE-2023-48795](https://nvd.nist.gov/vuln/detail/CVE-2023-48795)']
  
bluez - ['[CVE-2023-45866](https://nvd.nist.gov/vuln/detail/CVE-2023-45866)']
  
python3-paramiko - ['[CVE-2023-48795](https://nvd.nist.gov/vuln/detail/CVE-2023-48795)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
libssh-0.10.6-1.ph4.x86_64.rpm | size : 212K , sha256 : e669f0bf1d4ba2b9c95cda7d6f2c1714c29dec2dbfa69517a3d95f83ae793060 , build time : Mon, 08 Jan 2024 16:33:31 UTC
  
libssh-config-0.10.6-1.ph4.noarch.rpm | size : 8.0K , sha256 : e47934f1f54c5390ff11b3f1c466a85a0728b9db2c6eeb443280be51ab8752a0 , build time : Mon, 08 Jan 2024 16:33:31 UTC
  
libssh-devel-0.10.6-1.ph4.x86_64.rpm | size : 40K , sha256 : 528841b68561353bc1653c3a25931561043d71ed3ebe8ea99d9a36ab9d84aad4 , build time : Mon, 08 Jan 2024 16:33:31 UTC
  
bluez-5.65-5.ph4.x86_64.rpm | size : 1.5M , sha256 : cba38ec9956a286c631909eda4e28877aa71315c12ed92676371af6c11df3655 , build time : Mon, 08 Jan 2024 16:33:30 UTC
  
bluez-devel-5.65-5.ph4.x86_64.rpm | size : 36K , sha256 : 0fa86024105e50074b8f545c2e6161b5205c7e703ada1d83cb94dea4fb68ffb6 , build time : Mon, 08 Jan 2024 16:33:30 UTC
  
python3-paramiko-2.10.3-5.ph4.noarch.rpm | size : 284K , sha256 : e02335f7776725d6d432af33bb75a9414b16910c3abd1c10a9d594f321f4f7e1 , build time : Mon, 08 Jan 2024 16:33:25 UTC
  
net-snmp-5.8-12.ph4.x86_64.rpm | size : 2.1M , sha256 : 5efd2bf0797d42e119dbb234a6b214162a4e358432ce41e64c064788493e1ac7 , build time : Mon, 08 Jan 2024 16:33:29 UTC
  
net-snmp-devel-5.8-12.ph4.x86_64.rpm | size : 660K , sha256 : d6c80f4ff20fd685688b6fdb8cb973985a5611b77e508ffdfecf36c7c06213d9 , build time : Mon, 08 Jan 2024 16:33:29 UTC
  
net-snmp-perl-5.8-12.ph4.x86_64.rpm | size : 132K , sha256 : 8b4c9ba530f0ca73ef2545540230d989b59d5acc61ffca83177cd1b42a7367b7 , build time : Mon, 08 Jan 2024 16:33:29 UTC
