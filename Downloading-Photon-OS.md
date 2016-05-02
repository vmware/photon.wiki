This document covers installing the Photon OS from an ISO when using VMware vSphere and creating a Photon OS environment by importing the Photon OS OVA.

For the 1.0 Release Candidate, the Full ISO and OVA packages are available for download. The full ISO contains everything needed to install all flavors of Photon OS and, with that, you can install either the minimal or full installation. 

Installing Minimal gives you everything needed to run Linux containers in a Photon OS environment and very little that you don’t need; installing Full gives more packages for more general Linux usage.

The other packaging footprint is the OVA. The OVA is a pre-installed Photon OS Minimal instance ready to be imported into vSphere, Workstation or Fusion. The OVA format allows us to make fixed certain properties of the Photon OS environment and, because of that, optimize the hardware that’s initialized by the kernel and presented within the virtual machine. 

Choose the download that’s right for you and click one of the links below.

| Download | sha1 checksum | md5 checksum |
| --- | --- | --- |
| [Full ISO](https://bintray.com/artifact/download/vmware/photon/photon-1.0-a6f0f63.iso) | aff58f10855db6f9f5fae62641816044dd459ffa | b735e1c6074a38944261d44208228961 |
| [OVA](https://bintray.com/artifact/download/vmware/photon/photon-custom-1.0-a6f0f63-RC.ova) | ac782ded6cab8b20d24b274a5f5748f62fdc9b72 | d576ec4e5b3c2f4fa3958878b9c1f208 |

Technically, there are additional ways that you could create a Photon OS instance on vSphere – either making the ISO from source that’s been cloned from the [GitHub Photon OS repository](https://github.com/vmware/photon), using the [instructions](https://github.com/vmware/photon/blob/master/docs/build-photon.md) found on the GitHub repo, using the [scripted installation](https://github.com/vmware/photon/blob/master/docs/kickstart.md), or [boot Photon OS over a network](https://github.com/vmware/photon/blob/master/docs/PXE-boot.md), using PXE. These options are beyond the scope of this document. If you’re interested in these methods, follow the links provided above. 