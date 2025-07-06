



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-4.0-0497
  
Type            : Security
  
Severity        : ['Critical', 'Moderate', 'Low']
  
Issue date      : 2023-10-25
  
Affected Release: 4.0

## Details
  
Updates of ['redis', 'zlib', 'libtiff'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
zlib - ['[CVE-2023-45853](https://nvd.nist.gov/vuln/detail/CVE-2023-45853)']

### Moderate
  
libtiff - ['[CVE-2023-41175](https://nvd.nist.gov/vuln/detail/CVE-2023-41175)', '[CVE-2023-40745](https://nvd.nist.gov/vuln/detail/CVE-2023-40745)']

### Low
  
redis - ['[CVE-2023-45145](https://nvd.nist.gov/vuln/detail/CVE-2023-45145)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
redis-7.0.14-1.ph4.x86_64.rpm | size : 1.4M , sha256 : 9fb4c9a4c4f735c5af59883477d1d3f328925378c524300e5d149dbb7f9fb5b3 , build time : Wed, 25 Oct 2023 16:32:19 UTC
  
zlib-1.2.11-6.ph4.x86_64.rpm | size : 64K , sha256 : 6138dc893961c0dd467b86c0c9e6e4b4dda1152882409eaa52ec79541700edaf , build time : Wed, 25 Oct 2023 16:31:55 UTC
  
zlib-devel-1.2.11-6.ph4.x86_64.rpm | size : 96K , sha256 : 03947e1aaccbe45fba09117828ed463d3030d81f65d90ae9810948a57f86a430 , build time : Wed, 25 Oct 2023 16:31:55 UTC
  
libtiff-4.5.1-2.ph4.x86_64.rpm | size : 380K , sha256 : a9640a0475333613e39d58ee3e86856c409ef08ca51c9a662ee748ae88e79987 , build time : Wed, 25 Oct 2023 16:32:16 UTC
  
libtiff-devel-4.5.1-2.ph4.x86_64.rpm | size : 152K , sha256 : bbc91d952e4223a18524af6521844499cad1b39a1b68329d4c2d3f19c4fba33c , build time : Wed, 25 Oct 2023 16:32:16 UTC
