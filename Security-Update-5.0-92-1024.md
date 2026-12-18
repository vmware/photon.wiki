



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-92-1024

Type            : Security

Severity        : ['Critical', 'Important', 'Moderate', 'Low']

Issue date      : 2026-10-07

Affected Release: 5.0-92

## Details

Updates of ['iperf', 'httpd', 'openssl'] packages of Photon OS have been released.
## Affected Packages

### Critical

iperf - ['[CVE-2026-101283](https://nvd.nist.gov/vuln/detail/CVE-2026-101283)', '[CVE-2026-101276](https://nvd.nist.gov/vuln/detail/CVE-2026-101276)']

httpd - ['[CVE-2026-56154](https://nvd.nist.gov/vuln/detail/CVE-2026-56154)', '[CVE-2026-57941](https://nvd.nist.gov/vuln/detail/CVE-2026-57941)']

### Important

iperf - ['[CVE-2026-71217](https://nvd.nist.gov/vuln/detail/CVE-2026-71217)']

httpd - ['[CVE-2026-47360](https://nvd.nist.gov/vuln/detail/CVE-2026-47360)', '[CVE-2026-48005](https://nvd.nist.gov/vuln/detail/CVE-2026-48005)', '[CVE-2026-46729](https://nvd.nist.gov/vuln/detail/CVE-2026-46729)', '[CVE-2026-63686](https://nvd.nist.gov/vuln/detail/CVE-2026-63686)', '[CVE-2026-73637](https://nvd.nist.gov/vuln/detail/CVE-2026-73637)', '[CVE-2026-56153](https://nvd.nist.gov/vuln/detail/CVE-2026-56153)', '[CVE-2026-63718](https://nvd.nist.gov/vuln/detail/CVE-2026-63718)', '[CVE-2026-63045](https://nvd.nist.gov/vuln/detail/CVE-2026-63045)', '[CVE-2026-59685](https://nvd.nist.gov/vuln/detail/CVE-2026-59685)']

openssl - ['[CVE-2026-84784](https://nvd.nist.gov/vuln/detail/CVE-2026-84784)', '[BDSA-2026-35496](https://nvd.nist.gov/vuln/detail/BDSA-2026-35496)', '[CVE-2026-72897](https://nvd.nist.gov/vuln/detail/CVE-2026-72897)']

### Moderate

httpd - ['[CVE-2026-42528](https://nvd.nist.gov/vuln/detail/CVE-2026-42528)']

openssl - ['[BDSA-2026-35489](https://nvd.nist.gov/vuln/detail/BDSA-2026-35489)']

### Low

httpd - ['[CVE-2026-42356](https://nvd.nist.gov/vuln/detail/CVE-2026-42356)']

## Solution

Update the affected packages (tdnf update package)

## Updated Packages Information

iperf-3.22-1.ph5.x86_64.rpm | size : 152K , sha256 : 18361433afe4b510f4728cd93ebee0b54641f9873f0ed5ab3c057ec36e2aae91 , build time : Wed, 07 Oct 2026 07:53:31 UTC

iperf-doc-3.22-1.ph5.x86_64.rpm | size : 20K , sha256 : 062cb199d61a15a407e44715e5db7875b487924e2abd406548430242d102705b , build time : Wed, 07 Oct 2026 07:53:31 UTC

httpd-2.4.69-1.ph5.x86_64.rpm | size : 1.7M , sha256 : d0e6f161cea7166b616ea84eb1c713c0b0c088b774b606af18cb9fc261b63bfc , build time : Wed, 07 Oct 2026 07:53:31 UTC

httpd-devel-2.4.69-1.ph5.x86_64.rpm | size : 180K , sha256 : 12a0beef305963ffc1c2c8560b89d26f8e8343d4b7f4fc6e5ea3c9edc4efa827 , build time : Wed, 07 Oct 2026 07:53:31 UTC

httpd-docs-2.4.69-1.ph5.x86_64.rpm | size : 4.2M , sha256 : 35849f94c6aae8532af300a09b7da1338585925dde985bf5cac4f43b6ffdc886 , build time : Wed, 07 Oct 2026 07:53:31 UTC

httpd-tools-2.4.69-1.ph5.x86_64.rpm | size : 24K , sha256 : 84e7583e6344bfe114720a0099549bd8a43d59808badf90186f0d87a67f17445 , build time : Wed, 07 Oct 2026 07:53:31 UTC

openssl-3.5.9-0.1.ph5.x86_64.rpm | size : 388K , sha256 : 3386eba4bf9afb8f6e9f578957995bd51eafb266dd02b4f691840afce7c7c715 , build time : Wed, 07 Oct 2026 07:49:15 UTC

openssl-c_rehash-3.5.9-0.1.ph5.x86_64.rpm | size : 20K , sha256 : 3a294da4380f93953b6f45b5edf113cec720df7b698d372aff225c966dd77d10 , build time : Wed, 07 Oct 2026 07:49:15 UTC

openssl-devel-3.5.9-0.1.ph5.x86_64.rpm | size : 5.4M , sha256 : 2332b227be659cb9e94932a05001853f8d30613b511a57da760ca3f695b7bf82 , build time : Wed, 07 Oct 2026 07:49:15 UTC

openssl-docs-3.5.9-0.1.ph5.x86_64.rpm | size : 2.3M , sha256 : a0d743d017474c4e10b8841016110096a034b99ecbc3a7498a7ebe648475658e , build time : Wed, 07 Oct 2026 07:49:15 UTC

openssl-libs-3.5.9-0.1.ph5.x86_64.rpm | size : 2.4M , sha256 : 931022d969b90613e487a64218c288f21018580569b550d70792954e479c976b , build time : Wed, 07 Oct 2026 07:49:15 UTC

openssl-perl-3.5.9-0.1.ph5.x86_64.rpm | size : 24K , sha256 : 2581fb437b5b1fbdc9c9b722e021f60b1dfb73c2fff7610964ab4a447174937f , build time : Wed, 07 Oct 2026 07:49:15 UTC
