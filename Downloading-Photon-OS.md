For Version 1.0, Photon OS is available in a few different pre-packaged, binary formats:
* ISO Image
* OVA
* Amazon AMI
* Google GCE Image

The full ISO contains everything needed to install either the minimal or full installation of Photon OS. The bootable ISO has a manual installer or can be used with PXE/kickstart environments for automated installations.

The OVA is a pre-installed minimal environment, customized for VMware hypervisor environments. These customizations include a highly sanitized and optimized kernel to give improved boot and runtime performance for containers and Linux applications. Since an OVA is a complete virtual machine definition, we've made available a Photon OS OVA that has virtual hardware version 10 and another OVA that has virtual hardware version 11; this will allow for compatibility with several versions of VMware platforms or allow for the latest and greatest virtual hardware enhancements. 

The Amazon AMI is a pre-packaged and tested version of Photon OS made ready to deploy in your Amazon EC2 cloud environment. Previously, we'd published documentation on how to create an Amazon compatible instance, but, now we've done the work for you. 

Simililarly, the Google GCE image is ready to deploy in your Google Compute Engine Environment, with all modifications and package requirements for running Photon OS in GCE.
The Photon OS image for the Microsoft Azure cloud will be published shortly. 

Choose the download that’s right for you and click one of the links below.

| Download | Size | sha1 checksum | sha256 checksum | md5 checksum |
| --- | --- | --- | --- | --- |
| [Full ISO](https://bintray.com/artifact/download/vmware/photon/photon-1.0-13c08b6.iso) | 2.1GB | a3acb6922c93e2b0cdc186abd5352bb0e61b986b | a3af07afc94c1f640d118edb6ddbdfc9a22edd1b55d37bae12141db64c937762 | 60225fb97e6a702864795743db197335 |
| [OVA with virtual hardware v10](https://bintray.com/artifact/download/vmware/photon/photon-custom-hw10-1.0-13c08b6-GA.ova) | 199.8MB | 91760496427b277942fb9492fd48938cfc374edd | 9399b9b333ec230cf05d011e0050ce0f1993ca93b5ed5893cf08bc2431f368a7 | d8d02667a869c973ef7aa5c25d207748 |
| [OVA with virtual hardware v11](https://bintray.com/artifact/download/vmware/photon/photon-custom-hw11-1.0-13c08b6-GA.ova) | 199.8MB | 2cd6e4ff31f901f1b97aca279404d7ddaf42f44d | 1d4dbb7b9cd79a6c31c09068a3411c5cf481d1256fa4f2d06c53da12a479521b | d30309abb4bec167d8c79daee6045dd4 |
| [Amazon AMI] (https://bintray.com/artifact/download/vmware/photon/photon-ami-1.0-13c08b6.tar.gz) | 148.5MB | e111281baabe82beaafcb6a3e17e6aec86c4acf6 | 818f624076526f16c4c6c5b0af3a70daa97710aa9fb47ec99c589f037a23f0b8 | 0d2b86deca6d29323dc4877cf05c6bcc |
| [Google GCE] (https://bintray.com/artifact/download/vmware/photon/photon-gce-1.0-13c08b6.tar.gz) | 411.7MB | 6d0e6f52379fedeb22b744aabaf681e8cc5e4fbe | 29c4484df0b49659066fdd0e834eb87fdeffc9cc92c4998d1bfe879dd14335d6 | af9d0e8e44c4d0a031b694885acde540 |

There are a few other ways that you could create a Photon OS instance – either making the ISO from source that’s been cloned from the [GitHub Photon OS repository](https://github.com/vmware/photon), using the [instructions](https://github.com/vmware/photon/blob/master/docs/build-photon.md) found on the GitHub repo, using the [scripted installation](https://github.com/vmware/photon/blob/master/docs/kickstart.md), or [boot Photon OS over a network](https://github.com/vmware/photon/blob/master/docs/PXE-boot.md), using PXE. These options are beyond the scope of this document. If you’re interested in these methods, follow the links provided above. 