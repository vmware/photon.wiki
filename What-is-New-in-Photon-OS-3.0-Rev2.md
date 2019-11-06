# **What is New in Photon OS 3.0 Rev2** :

    Photon OS 3.0 Rev2 introduces RPM Ostree Install, Trusted Platform Module Support (TPM), installer improvements, PMD role management Improvements and critical updates to OSS packages including linux kernel, systemd and glibc. This topic summarizes what's new and different in Photon OS 3.0 Rev2

## **Features** : 

    * Deployment using RPM OStree
    * Network configuration support through Installer
    * LVM support for root partition
    * Trusted Platform Module Support (TPM)
    * Ability to run installer from multiple media such as USB, CDROM, kickstart etc. on a wider range of storage 
      devices.

## **Package and Binary Maintenance** : 

        * Cloud-ready images for rapid deployment on Microsoft Azure (new), Google Compute Engine (GCE), Amazon Elastic Compute Cloud (EC2), and VMware products (vSphere, Fusion, and Workstation)

        * Critical updates to following base OS packages

                o Linux kernel 4.19
                o Glibc 2.28
                o systemd 239
                o Python3 3.7
                o Openjdk : 1.8.0.232, 1.11.0.28, 1.10.0.23
                o Openssl : 1.0.2t, 1.1.1d
                o Cloud-init: 19.1

        * Critical updates for most packages available in the repo.

        * Ability to support multiple versions of the same package (e.g. go-1.9, go-1.10, go-1.11, go-1.13 ).

        * New packages including Ostree, tpm2-tss, tpm2-tools, tpm2-abrmd and others

## **Notes** : 
        
        Openjdk 1.10 has hit end of life and is being shipped for serving the sole purpose of acting as a build dependency. No future updates - security or otherwise will be done to openjdk10 package.

## **Known issues** : 

        • OVA will not deploy on Workstation 14 but will work on later and earlier versions.
        • Not all packages in the x86_64 repo are available for ARM64. Notable ones include powershell and dotnet 
          libraries.