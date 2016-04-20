#_This page needs to be updated for our Release Candidate release_
Most of the contents are generally applicable, but some items have changed slightly. We're working through the catalog of changes. If you see something that's terribly out of sorts or incorrect, kindly either make the edit or raise an issue. Thanks - the Photon OS Team

# What is Photon OS?
Photon OS is a tech preview of an open source, Linux container host runtime optimized for vSphere. Photon OS is extensible, lightweight, and supports the most common container formats including Docker, Rocket (rkt) and Garden.
Photon OS includes a small footprint, yum-compatible, package-based lifecycle management system – called “tdnf”- and, alternatively, supports an rpm-ostree image-based system versioning.
When used with development tools and environments such as VMware Fusion, VMware Workstation, HashiCorp (Vagrant and Atlas) and production runtime environment (vSphere, vCloud Air), Photon OS allows seamless migration of container based apps from development to production.  

# Introduction
This document explains how to get started using Photon OS as a runtime environment for Linux containers by running Photon OS as a virtual machine on VMware vSphere.  This guide will provide step-by-step instructions on downloading Photon OS, provide details of the various install options and provide a walkthrough of installing the full Photon OS distribution. 

Once Photon OS is installed, this guide will also provide instructions on how to demonstrate how simple it can be to deploy a containerized application with Docker and will highlight the installation of a web server simply by running one command!

# Photon OS Install - Prerequisites
In order to install and start using Photon OS with VMware vSphere the following pre-requisites must be satisfied: 
* VMware vSphere 5.5 or VMware vSphere 6.0 installed 
* ESXi host with recommended 2GB of free RAM
* ESXi host with recommended 2GB of free disk space
* Photon ISO

This guide is based on the VMware vSphere 6.  Our recommendation is to always use the latest version; although, vSphere 5.5 onwards should work as advertised. Keep in mind, that Photon is being released, initially, as a tech preview – as such, should you encounter any issues, please let us know on Twitter @VMwarePhoton or on our [github project page](https://github.com/vmware/photon).

# Downloading Photon OS
This document covers installing the Photon OS from an ISO when using VMware vSphere and creating a Photon OS environment by importing the Photon OS OVA.

We’ve made some changes to the way we package Photon OS. In the initial release, we had only a single ISO – a “one size fits all” approach. We responded to customer feedback and have added a “Minimal ISO” and an OVA. The full ISO contains everything needed to install all flavors of the Photon OS – if you don’t know where to start, grab the Full ISO. The Minimal ISO is much smaller and will create only the “Minimal” installation profile; Minimal has everything you need to run Linux containers in a Photon OS environment and nothing you don’t. The other packaging footprint for Tech Preview 2 is the OVA. The OVA is a pre-installed Photon OS instance ready to be imported into vSphere, Workstation or Fusion. The OVA format allows us to make fixed certain properties of the Photon OS environment and, because of that, optimize the hardware that’s initialized by the kernel and presented within the virtual machine. 

Choose the download that’s right for you and click one of the links below.

* Photon OS, Tech Preview 2 – [Full ISO](https://dl.bintray.com/vmware/photon/iso/1.0TP2/x86_64/photon-1.0TP2.iso)
* Photon OS, Tech Preview 2 – [Minimal ISO](https://dl.bintray.com/vmware/photon/iso/1.0TP2/x86_64/photon-minimal-1.0TP2.iso)
* Photon OS, Tech Preview 2 - [OVA](https://dl.bintray.com/vmware/photon/ova/1.0TP2/x86_64/photon-1.0TP2.ova)

Technically, there are additional ways that you could create a Photon OS instance on vSphere – either making the ISO from source that’s been cloned from the [GitHub Photon OS repository](https://github.com/vmware/photon), using the [instructions](https://github.com/vmware/photon/blob/master/docs/build-photon.md) found on the GitHub repo, using the [scripted installation](https://github.com/vmware/photon/blob/master/docs/kickstart.md) feature added in Tech Preview 2, or [boot Photon OS over a network](https://github.com/vmware/photon/blob/master/docs/PXE-boot.md), using PXE. These options are beyond the scope of this document. If you’re interested in these methods, follow the links provided above. 

# Installing Photon OS on vSphere

## Creating a Photon OS VM by Importing the OVA
Using the OVA is a fast and easy way to create a Photon OS VM. Once you’ve downloaded the OVA, log in to your vSphere environment and, from the “Actions” pull-down menu, select, “Deploy OVF Template …” On the popup window, point vSphere to the OVA file that you’ve downloaded. 

![vsphere1](https://cloud.githubusercontent.com/assets/11306358/9568101/1fc05610-4f06-11e5-912c-0009be3ef065.jpg)

Click the “Next” button at the bottom of the window and vSphere will upload and validate your OVA. Depending on bandwidth, this operation might take a while. 
After validating the image, vSphere will present a summary of the details of the OVA. Click the “Next” button to proceed to selecting a location to store the imported Photon OS instance.

Click “Finish”

At this point, you’ve got a Photon OS instance ready to go; but, before you power on that Photon OS instance, consider first converting this VM into a template. By converting this imported VM to a template, you have a master Photon OS instance that can be combined with vSphere Guest Customization to enable rapid provisioning of Photon OS instances. 

The OVA contains a default password of "changeme" for the root account that must be changed upon initial login. 
 
## Installing Photon OS on VMware vSphere from an ISO Image	
Once the ISO image has been uploaded to a datastore that is attached to the host on which you’ll create the Photon OS virtual machine, start the installation process by creating a new virtual machine.
When creating a new VM, the first thing you’ll need to specify is the compatibility of that VM with ESXi versions. Select a compatibility level for your VM, as shown below. Photon OS shouldn’t require any particular compatibility, but VMware recommends that you choose the latest available option for your release of vSphere.

![vsphere2](https://cloud.githubusercontent.com/assets/11306358/9568103/200be058-4f06-11e5-876c-8d3645abb638.jpg)

When prompted for Guest OS Family, choose “Linux” and, for Guest OS Version, choose “Other 3.x Linux (64-bit)”. 

![vsphere3](https://cloud.githubusercontent.com/assets/11306358/9568111/21ae2920-4f06-11e5-97e6-3be30cea894b.jpg)

The recommended virtual hardware settings for your Photon VM are heavily dependent upon container load you intend to run within Photon OS – more containers and/or more intensive containers will require you to adjust these settings for your application load. At a minimum, we recommend 2 vCPU, 1024MB memory, 20GB hard disk.  Any unwanted devices should be removed.  Be sure to mount the Photon OS ISO on the CD/DVD Drive and put a check in the box next to, “Connect At Power On.”

![vsphere4](https://cloud.githubusercontent.com/assets/11306358/9568107/2089147e-4f06-11e5-9549-908b8ab21a86.jpg)

To summarize, these are the settings we recommend as a starting point for your Photon OS container runtime host:
Thin provisioned, hardware compatibility: ESXi 6.0 and later (VM version 11)

Power on the Photon OS virtual machine and, within a few seconds, the Photon Installer Boot Menu will appear.  Download and install the Remote Console if you do not have it already, otherwise click Launch Remote Console to interact with the installer.

![vsphere5](https://cloud.githubusercontent.com/assets/11306358/9568105/20589cd6-4f06-11e5-8b6c-88974382317d.jpg)

Once connected to the remote console, select “Install” to proceed.

![vsphere6](https://cloud.githubusercontent.com/assets/11306358/9568102/20033584-4f06-11e5-8e58-cc75d9bb5e89.jpg)

After you accept the EULA, the Installer will detect one disk, which should be the 20GB volume configured as part of the virtual machine creation. Select the disk and press enter.  You will be prompted to confirm it is okay to erase the entire disk, select “Yes” to accept and proceed with the installation.

![vsphere7](https://cloud.githubusercontent.com/assets/11306358/9568104/2043ea16-4f06-11e5-9b8f-48f6037501da.jpg)

You will now be presented with five installation options:

![vsphere8](https://cloud.githubusercontent.com/assets/11306358/9568106/207e4fc6-4f06-11e5-9e4a-3d113c7b5049.jpg)

Each install option provides a different runtime environment, depending on your requirements:
* Photon Micro: Photon Micro is a completely stripped down version of Photon that can serve as an application container, but doesn’t have sufficient packages for hosting containers. This version is only suited for running an application as a container. Due to the extremely limited set of packages installed, this might be considered the most secure version. 

* Photon Minimal: Photon Minimum is a very lightweight version of the container host runtime that is best suited for container management and hosting. There is sufficient packaging and functionality to allow most common operations around modifying existing containers, as well as being a highly performant and full-featured runtime. 

* Photon Full: Photon Full includes several additional packages to enhance the authoring and packaging of containerized applications and/or system customization. For simply running containers, Photon Full will be overkill. Use Photon Full for developing and packaging the application that will be run as a container, as well as authoring the container, itself. For testing and validation purposes, Photon Full will include all components necessary to run containers. 

* Photon OSTree Host: This installation profile creates a Photon OS instance that will source its packages from a central rpm-ostree server and continue to have the library and state of packages managed by the definition that is maintained on the central rpm-ostree server. Use Photon OStree Hosts when you are interested in experimenting with the concept of a centrally authored and maintained OS version. This concept of treating the OS as a versioned, atomic entity can simplify lifecycle and security management at scale. 

* Photon OSTree Server: This installation profile will create the server instance that will host the filesystem tree and managed definitions for rpm-ostree managed hosts created with the “Photon OSTree Host” installation profile. Most environments should need only one Photon OSTree Server instance to manage the state of the Photon OSTree Hosts. Use Photon OSTree Server when you are establishing a new repository and management node for Photon OS hosts.  

For the purposes of this how-to guide, select option 2, “Photon Minimal.”  Once this selection is highlighted, press the Enter key on your keyboard.

You will now be prompted for a hostname. Photon OS will prepopulate a randomly generated, unique hostname; you can either use this suggestion or enter your own hostname, as shown in the screenshot below:

![vsphere9](https://cloud.githubusercontent.com/assets/11306358/9568108/20a8348a-4f06-11e5-9826-fcf992fb6635.jpg)

After selecting a hostname and pressing “Enter,” you will be prompted to first enter and, then, confirm the system root password. If you have trouble with unintentional repeated characters in the Remote Console follow KB 196 (http://kb.vmware.com/kb/196) for a setting to apply to the virtual machine.

*Note: Photon OS will not permit commonly used dictionary words to be set as a root password.*

After confirming the password, the installation process should begin.

Installation times will vary based on system hardware and installation options, but most installations complete in less than one minute. Once the install is complete you will get a confirmation prompt on the screen stating “Congratulations, Photon has been installed in xx secs, Press any key to continue to boot…”  - Press any key and the virtual machine will reboot into Photon OS.

![vsphere10](https://cloud.githubusercontent.com/assets/11306358/9568109/20c1ea88-4f06-11e5-94f1-e62f5544ddcf.jpg)

As the initial boot process begins, you will see the Photon splash screen before you are taken to a login prompt.

![vsphere11](https://cloud.githubusercontent.com/assets/11306358/9568110/20d90fba-4f06-11e5-9314-26aab8b13750.jpg)

At the login prompt, enter “root” as the username and provide the password chosen during the installation. 

You have now successfully setup Photon OS and are ready to use your container runtime environment.
 
#Installing a Containerized Application to Help Demonstrate Capability
Now that you have your container runtime environment up and running, you may be wondering, “what can I do now?” A command prompt is not the most exciting!  To help to demonstrate the ease in which you can deploy a containerized application, we will showcase how you can quickly get a Web Server up and running.

For this example, we will use the popular open source Web Server Nginx. The Nginx application has a customized VMware package and published as a dockerfile and can be downloaded, directly, through the Docker module from the Docker Hub.

To run Docker from the command prompt, enter the command below to initialize the docker engine:

`systemctl start docker`

To ensure docker daemon service runs on every subsequent VM reboot, enter:

`systemctl enable docker`

Now the docker daemon service is running, it is a simple task to “pull” and start the Nginx Web Server container from Docker Hub.  To do this, enter the following command:

`docker run -d -p 80:80 vmwarecna/nginx`

This will then pull the Nginx Web Server files and appropriate dependent containers to ensure this containerized application can run.  You will see a screenshot similar to below, as the container and dependencies are downloaded and the container is prepared to run: 

![vsphere12](https://cloud.githubusercontent.com/assets/11306358/9568112/21aeeedc-4f06-11e5-9feb-280e4a8f2d5b.jpg)

Once “docker run” process is completed, you will be returned to the command prompt.  You now have a fully active website up and running through typing just a single command within Photon OS using containers.
To test that your Web Server is active, we need to get the IP address of the Photon OS Virtual Machine. To get the IP address, enter the following command ifconfig. This will now display a list of adapters connected to the virtual machine.  Typically, the web server daemon will be bound on “eth0.”  

Start a browser on your host machine and enter the IP address of your Photon OS Virtual Machine.  The following screen will appear and that will show that your web server is active:

![vsphere13](https://cloud.githubusercontent.com/assets/11306358/9568113/21b1990c-4f06-11e5-9136-afe1e45bd105.jpg)

You can now run any other containerized application from Docker Hub or your own containerized application within Photon OS.

**We hope you enjoy using Photon OS as much as we enjoy creating it!**
