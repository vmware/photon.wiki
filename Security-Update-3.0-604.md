



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-3.0-0604
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2023-06-27
  
Affected Release: 3.0

## Details
  
Updates of ['docker-compose', 'binutils'] packages of Photon OS have been released.
## Affected Packages

### Important
  
docker-compose - ['[CVE-2023-28642](https://nvd.nist.gov/vuln/detail/CVE-2023-28642)', '[CVE-2023-25173](https://nvd.nist.gov/vuln/detail/CVE-2023-25173)', '[CVE-2023-27561](https://nvd.nist.gov/vuln/detail/CVE-2023-27561)', '[CVE-2019-19921](https://nvd.nist.gov/vuln/detail/CVE-2019-19921)']
  
binutils - ['[CVE-2022-47696](https://nvd.nist.gov/vuln/detail/CVE-2022-47696)', '[CVE-2022-47673](https://nvd.nist.gov/vuln/detail/CVE-2022-47673)', '[CVE-2023-25584](https://nvd.nist.gov/vuln/detail/CVE-2023-25584)']

### Moderate
  
docker-compose - ['[CVE-2023-25153](https://nvd.nist.gov/vuln/detail/CVE-2023-25153)', '[CVE-2022-23471](https://nvd.nist.gov/vuln/detail/CVE-2022-23471)', '[CVE-2023-25809](https://nvd.nist.gov/vuln/detail/CVE-2023-25809)']
  
binutils - ['[CVE-2023-25585](https://nvd.nist.gov/vuln/detail/CVE-2023-25585)', '[CVE-2023-25588](https://nvd.nist.gov/vuln/detail/CVE-2023-25588)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
docker-compose-2.19.0-1.ph3.x86_64.rpm | size : 17M , sha256 : 542aea6b45a3aae724c998c5ba7ee85cda294ebb0e7bf7fab9f8b1b13f6b50dd , build time : Mon, 26 Jun 2023 21:52:52 UTC
  
binutils-2.32-8.ph3.x86_64.rpm | size : 7.8M , sha256 : 7e36616010327b9aa18229136e768c67438e4faeda230eca4b274e31bd1f42ca , build time : Mon, 26 Jun 2023 21:51:23 UTC
  
binutils-devel-2.32-8.ph3.x86_64.rpm | size : 936K , sha256 : 3302a8c41b70b8d857a06a7a9ff6368dc92fdf63c744a3d494a79f852230d49f , build time : Mon, 26 Jun 2023 21:51:23 UTC
  
binutils-libs-2.32-8.ph3.x86_64.rpm | size : 632K , sha256 : 0bba8bcebde9818218a0a110dedc744b74b5a056d7d9c1c90ee657baf7450942 , build time : Mon, 26 Jun 2023 21:51:23 UTC
