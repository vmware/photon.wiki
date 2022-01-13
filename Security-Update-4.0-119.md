



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-0119
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2021-10-27
  
Affected Release: 4.0

## Details
  
Updates of ['strongswan', 'redis', 'mysql'] packages of Photon OS have been released.
## Affected Packages

### Important
  
strongswan - ['[CVE-2021-41991](https://nvd.nist.gov/vuln/detail/CVE-2021-41991)', 
'[CVE-2021-41990](https://nvd.nist.gov/vuln/detail/CVE-2021-41990)']
  
redis - ['[CVE-2021-32762](https://nvd.nist.gov/vuln/detail/CVE-2021-32762)', 
'[CVE-2021-32675](https://nvd.nist.gov/vuln/detail/CVE-2021-32675)', 
'[CVE-2021-32626](https://nvd.nist.gov/vuln/detail/CVE-2021-32626)', 
'[CVE-2021-32628](https://nvd.nist.gov/vuln/detail/CVE-2021-32628)', 
'[CVE-2021-32627](https://nvd.nist.gov/vuln/detail/CVE-2021-32627)', 
'[CVE-2021-32687](https://nvd.nist.gov/vuln/detail/CVE-2021-32687)', 
'[CVE-2021-41099](https://nvd.nist.gov/vuln/detail/CVE-2021-41099)']
  
mysql - ['[CVE-2021-35610](https://nvd.nist.gov/vuln/detail/CVE-2021-35610)']

### Moderate
  
mysql - ['[CVE-2021-35624](https://nvd.nist.gov/vuln/detail/CVE-2021-35624)', 
'[CVE-2021-35621](https://nvd.nist.gov/vuln/detail/CVE-2021-35621)', 
'[CVE-2021-2471](https://nvd.nist.gov/vuln/detail/CVE-2021-2471)', 
'[CVE-2021-35643](https://nvd.nist.gov/vuln/detail/CVE-2021-35643)', 
'[CVE-2021-35635](https://nvd.nist.gov/vuln/detail/CVE-2021-35635)', 
'[CVE-2021-35632](https://nvd.nist.gov/vuln/detail/CVE-2021-35632)', 
'[CVE-2021-35546](https://nvd.nist.gov/vuln/detail/CVE-2021-35546)', 
'[CVE-2021-35612](https://nvd.nist.gov/vuln/detail/CVE-2021-35612)', 
'[CVE-2021-35644](https://nvd.nist.gov/vuln/detail/CVE-2021-35644)', 
'[CVE-2021-35622](https://nvd.nist.gov/vuln/detail/CVE-2021-35622)', 
'[CVE-2021-35630](https://nvd.nist.gov/vuln/detail/CVE-2021-35630)', 
'[CVE-2021-35647](https://nvd.nist.gov/vuln/detail/CVE-2021-35647)', 
'[CVE-2021-35642](https://nvd.nist.gov/vuln/detail/CVE-2021-35642)', 
'[CVE-2021-35628](https://nvd.nist.gov/vuln/detail/CVE-2021-35628)', 
'[CVE-2021-35626](https://nvd.nist.gov/vuln/detail/CVE-2021-35626)', 
'[CVE-2021-35631](https://nvd.nist.gov/vuln/detail/CVE-2021-35631)', 
'[CVE-2021-35597](https://nvd.nist.gov/vuln/detail/CVE-2021-35597)', 
'[CVE-2021-35638](https://nvd.nist.gov/vuln/detail/CVE-2021-35638)', 
'[CVE-2021-35627](https://nvd.nist.gov/vuln/detail/CVE-2021-35627)', 
'[CVE-2021-35648](https://nvd.nist.gov/vuln/detail/CVE-2021-35648)', 
'[CVE-2021-35636](https://nvd.nist.gov/vuln/detail/CVE-2021-35636)', 
'[CVE-2021-35637](https://nvd.nist.gov/vuln/detail/CVE-2021-35637)', 
'[CVE-2021-35646](https://nvd.nist.gov/vuln/detail/CVE-2021-35646)', 
'[CVE-2021-35645](https://nvd.nist.gov/vuln/detail/CVE-2021-35645)', 
'[CVE-2021-2479](https://nvd.nist.gov/vuln/detail/CVE-2021-2479)', 
'[CVE-2021-35634](https://nvd.nist.gov/vuln/detail/CVE-2021-35634)', 
'[CVE-2021-2478](https://nvd.nist.gov/vuln/detail/CVE-2021-2478)', 
'[CVE-2021-35641](https://nvd.nist.gov/vuln/detail/CVE-2021-35641)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
strongswan-5.9.0-3.ph4.x86_64.rpm | size : 1012K , sha256 : 
804178af97ebec0b0ac31dcf4cffe58d18c627976bead1d5472544743c8207b7 , build time : Wed, 27 Oct 2021 16:25:39 UTC
  
redis-6.0.16-1.ph4.x86_64.rpm | size : 1.2M , sha256 : d409b62b00959da72d075f9d4181df98ce2b5619d47d4bacb66a5df2b6521a92 
, build time : Wed, 27 Oct 2021 16:25:39 UTC
  
mysql-8.0.27-1.ph4.aarch64.rpm | size : 35M , sha256 : c4cfd079e2e92085b6ab7197c00fa13c1267c0904aff1b734250c9f33379af98 
, build time : Wed, 27 Oct 2021 16:41:45 UTC
  
mysql-devel-8.0.27-1.ph4.aarch64.rpm | size : 2.0M , sha256 : 
85eab248ee9ef635b19b4d160f0f999e4b34225f0ea666be361cddd7dc92787a , build time : Wed, 27 Oct 2021 16:41:45 UTC
  
mysql-8.0.27-1.ph4.aarch64.rpm | size : 35M , sha256 : c4cfd079e2e92085b6ab7197c00fa13c1267c0904aff1b734250c9f33379af98 
, build time : Wed, 27 Oct 2021 16:41:45 UTC
  
mysql-devel-8.0.27-1.ph4.aarch64.rpm | size : 2.0M , sha256 : 
85eab248ee9ef635b19b4d160f0f999e4b34225f0ea666be361cddd7dc92787a , build time : Wed, 27 Oct 2021 16:41:45 UTC
