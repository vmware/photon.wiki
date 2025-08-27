



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2025-5.0-0537
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2025-06-23
  
Affected Release: 5.0

## Details
  
Updates of ['apache-tomcat10', 'cpio', 'kafka', 'apache-tomcat9', 'wireshark'] packages of Photon OS have been released.
## Affected Packages

### Important
  
apache-tomcat10 - ['[CVE-2025-49125](https://nvd.nist.gov/vuln/detail/CVE-2025-49125)', '[CVE-2025-49124](https://nvd.nist.gov/vuln/detail/CVE-2025-49124)', '[CVE-2025-48988](https://nvd.nist.gov/vuln/detail/CVE-2025-48988)']
  
kafka - ['[CVE-2025-27817](https://nvd.nist.gov/vuln/detail/CVE-2025-27817)', '[CVE-2025-27818](https://nvd.nist.gov/vuln/detail/CVE-2025-27818)']
  
apache-tomcat9 - ['[CVE-2025-49125](https://nvd.nist.gov/vuln/detail/CVE-2025-49125)', '[CVE-2025-49124](https://nvd.nist.gov/vuln/detail/CVE-2025-49124)', '[CVE-2025-48988](https://nvd.nist.gov/vuln/detail/CVE-2025-48988)']
  
wireshark - ['[CVE-2025-5601](https://nvd.nist.gov/vuln/detail/CVE-2025-5601)']

### Moderate
  
apache-tomcat10 - ['[CVE-2025-46701](https://nvd.nist.gov/vuln/detail/CVE-2025-46701)']
  
cpio - ['[CVE-2023-7207](https://nvd.nist.gov/vuln/detail/CVE-2023-7207)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
apache-tomcat10-10.1.42-1.ph5.noarch.rpm | size : 11M , sha256 : c2438cfe8abc97d448cc6bdd8f91194cf9bd403c0fa47b91fd2b80bced731f29 , build time : Mon, 23 Jun 2025 07:21:21 UTC
  
apache-tomcat10-webapps-10.1.42-1.ph5.noarch.rpm | size : 104K , sha256 : ef73665bbb3f4ee63ae3720fc86aaeebb805fb91527fb821575ecbe5025ae758 , build time : Mon, 23 Jun 2025 07:21:21 UTC
  
cpio-2.13-11.ph5.x86_64.rpm | size : 120K , sha256 : 3d055cacd8495433ca69a5b65a2936a8f618c951463523c978e17a9a2a299a97 , build time : Mon, 23 Jun 2025 07:06:05 UTC
  
cpio-lang-2.13-11.ph5.x86_64.rpm | size : 156K , sha256 : ec72afa9ea1bce9ea3f344e346de10804263bc638c8e7ab99402b0543a0be2d9 , build time : Mon, 23 Jun 2025 07:06:05 UTC
  
kafka-3.9.1-1.ph5.x86_64.rpm | size : 119M , sha256 : 97aa4002895224956e870433d933a681569928f2e772293f1bc9ea37a255cdba , build time : Mon, 23 Jun 2025 07:22:29 UTC
  
apache-tomcat9-9.0.106-1.ph5.noarch.rpm | size : 9.1M , sha256 : 3f853263e456854b5bc118d5b9742fa1b596e31470ca8308386b88483f113db6 , build time : Mon, 23 Jun 2025 07:21:21 UTC
  
apache-tomcat9-webapps-9.0.106-1.ph5.noarch.rpm | size : 104K , sha256 : ccd400847aaebace5fe494a0b80e22ff125462d6b52996f946fe362b97fb00b1 , build time : Mon, 23 Jun 2025 07:21:21 UTC
  
wireshark-4.2.12-1.ph5.x86_64.rpm | size : 29M , sha256 : 3f5bc944b9b7d0822576914868e8e372762a253f072188328685cdcaa6f9b63e , build time : Mon, 23 Jun 2025 07:22:27 UTC
  
wireshark-devel-4.2.12-1.ph5.x86_64.rpm | size : 116K , sha256 : f058d59a0cfc13e99a822e40f34f7a667c135825be0f00886669e9665418cf3c , build time : Mon, 23 Jun 2025 07:22:27 UTC
